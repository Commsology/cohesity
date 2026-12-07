# Create RHEL and Windows test VMs on OpenShift Virtualization

Create a RHEL 9 VM and a Windows Server 2022 VM on a ROVS cluster, each with 20 GiB of random data on a data disk and a SHA-256 manifest.

By the end of this tutorial you will have:

- a namespace, `cohesity-test`, that holds only your test VMs;
- a RHEL 9 VM, `test-rhel9`, with 20 GiB of random data in `/data/random` and a manifest;
- a Windows Server 2022 VM, `test-win2k22`, with 20 GiB of random data on `T:` and a manifest;
- the commands that read each VM's data and logs without a console.

Backup tests protect these VMs. The manifests prove a restore.

![In the namespace cohesity-test on the ROVS cluster, the VM test-rhel9 has a root disk and a 30 GiB data disk with the serial testdata, and the VM test-win2k22 has a root disk cloned from a golden image, a 30 GiB data disk and a sysprep volume. The jump server creates both through the cluster API.](images/create-test-vms-on-openshift-virtualization.drawio.svg)

[Download the editable diagram](images/create-test-vms-on-openshift-virtualization.drawio.svg). Bold labels are created in this tutorial. Grey labels were built before.

1. Step 1 creates the namespace.
2. Step 2 creates the RHEL VM.
3. Step 3 reads the RHEL VM's data disk and manifest.
4. Step 4 creates the Windows VM.
5. Steps 5 and 6 read the Windows VM's data disk and compute its manifest.

## Before you begin

- You are logged in to the jump server, and `oc` reaches the cluster. [Reach an OpenShift Virtualization cluster from a jump server](reach-an-openshift-virtualization-cluster-from-a-jump-server.md) does both, and it creates the key pair `~/.ssh/vmkey` on the jump server.
- The cluster has a RHEL 9 golden image, `openshift-virtualization-os-images/rhel9`, and a sysprepped Windows Server 2022 golden image as a DataSource, `<windows_image_namespace>/<windows_image_name>`, that is `Ready` and 20 GiB. Put the namespace and name of your own Windows golden image there. Windows Server 2022 Datacenter Evaluation is the edition of the example image.
- The storage class `ocs-storagecluster-ceph-rbd-virtualization` exists.
- You have a VM definition file, `vms.yaml`, for each VM. Step 2 and step 4 say what each one defines.

The steps use these placeholders:

- `<JUMP_VSI_PUBLIC_KEY>` is the content of `~/.ssh/vmkey.pub` on the jump server.
- `<WIN_ADMIN_PASSWORD>` is the Administrator password that you set for the Windows VM. Keep it in a local file.
- `<PID>` is the process ID that `guest-exec` returns in step 5.

## Terms used in this tutorial

- **Namespace:** a separate area in the cluster. The cluster has other users, so every write goes in your own namespace.
- **DataVolume and DataSource:** a DataVolume is a disk that the Containerized Data Importer (CDI) fills. A DataSource names a golden image that a DataVolume can clone from.
- **Instance type `u1.large`:** a preset size of CPU and memory for a VM.
- **cloud-init:** the first-boot configuration for a Linux VM. It is held here in a Secret.
- **Sysprep and `unattend.xml`:** Windows tools that prepare an image and answer the first-boot questions without a screen.
- **Guest agent:** a service in the VM that lets the host run commands in it. For RHEL it is `qemu-guest-agent`.
- **`virtctl ssh`:** logs in to a VM through the cluster, without a route to the VM's IP address.
- **vTPM:** a virtual trusted platform module. The Windows preference adds a persistent vTPM, so CDI also creates a small PVC for its state.
- **Manifest:** a list of every file with its SHA-256 checksum.

## Step 1: Create the namespace

Check the cluster, then create a namespace for the test VMs and label it with its owner and purpose. The check stops the command if `oc` points at the wrong cluster.

```bash
[ "$(oc config current-context | cut -d/ -f1)" = <CLUSTER_NAME> ] || exit 9
oc create ns cohesity-test && oc label ns cohesity-test owner=<OWNER> purpose=cohesity-test
```

`<CLUSTER_NAME>` is the cluster name from the previous tutorial. `<OWNER>` is your name. `oc get ns cohesity-test --show-labels` shows both labels.

## Step 2: Create the RHEL 9 VM

The VM uses the golden image `rhel9`, the instance type `u1.large`, a 30 GiB root disk and a 30 GiB blank data disk with the serial `testdata`. Both disks are on `ocs-storagecluster-ceph-rbd-virtualization`. The data disk holds XFS directly, with no LVM. In `vms.yaml`, the VM `test-rhel9` has two `dataVolumeTemplates`: `test-rhel9-root`, whose `sourceRef` is the DataSource `rhel9`, and `test-rhel9-data`, a blank 30Gi disk.

The cloud-init user data in the Secret holds three things: the public key of the jump server, the data script `mkdata.sh` (base64), and commands that format the data disk, mount it and run the script. It also sets the SELinux domain `virt_qemu_ga_t` permissive, which IBM's documentation names as the fix for the `guest-fsfreeze-freeze` error. IBM's page names the boolean `virt_qemu_ga_read_nonsecurity_files`. This tutorial used the permissive domain.

```yaml
#cloud-config
ssh_authorized_keys:
  - <JUMP_VSI_PUBLIC_KEY>
write_files:
  - path: /root/mkdata.sh
    permissions: "0700"
    encoding: b64
    content: <BASE64 OF mkdata.sh>
runcmd:
  - mkfs.xfs -L testdata /dev/disk/by-id/virtio-testdata
  - mkdir -p /data
  - echo 'LABEL=testdata /data xfs defaults,nofail 0 0' >> /etc/fstab
  - mount /data
  - semanage permissive -a virt_qemu_ga_t
  - systemctl restart qemu-guest-agent
  - nohup /root/mkdata.sh > /dev/null 2>&1 &
```

`mkdata.sh` writes 20 files of 1 GiB from `/dev/urandom` into `/data/random`, then writes a SHA-256 manifest and a copy of it.

```bash
mkdir -p /data/random && cd /data/random
for i in $(seq -w 1 20); do dd if=/dev/urandom of=r$i.bin bs=1M count=1024 status=none; done
cd /data && find random -type f -exec sha256sum {} + | sort -k2 > /data/manifest-1.sha256
cp /data/manifest-1.sha256 /data/manifest.sha256; sync
```

Create the Secret from the user data file and apply the VM.

```bash
oc create secret generic test-rhel9-cloudinit -n cohesity-test --from-file=userdata=rhel-userdata.yaml
oc apply -n cohesity-test -f vms.yaml
```

All DataVolumes were `Succeeded` within 65 seconds. The VM instance was `Running` shortly after, and its condition `LiveMigratable` was `True`.

## Step 3: Read the RHEL VM's data

Log in from the jump server with `virtctl ssh` and read the log, the manifest and the disk use. `cloud-user` is the VM's login. The two `--local-ssh-opts` options skip the host key check for a VM that is new each time.

```bash
virtctl ssh -n cohesity-test -i ~/.ssh/vmkey --local-ssh-opts="-o StrictHostKeyChecking=no" --local-ssh-opts="-o UserKnownHostsFile=/dev/null" \
  cloud-user@vm/test-rhel9 -c 'sudo cat /root/mkdata.log; df -h /data; wc -l /data/manifest.sha256'
```

The VM runs RHEL 9.8. The data took 52 seconds to write, and `/data` showed 21 GiB used. The manifest has 20 lines.

## Step 4: Create the Windows VM

The VM clones the sysprepped golden image. The clone is a standalone DataVolume in your namespace. A clone made from a `dataVolumeTemplate` failed with `UnauthorizedDataVolumeCreate`, because it runs as the namespace's `default` service account, which may not read the source namespace.

The sysprep Secret holds three files, which appear on a CD in the guest:

- `unattend.xml` sets the computer name to `TEST-WIN2K22`, skips the first-run screens, sets the Administrator password to `<WIN_ADMIN_PASSWORD>`, and in the `specialize` pass runs `cmd /c for %d in (D E F G H) do if exist %d:\setup.cmd call %d:\setup.cmd`.
- `setup.cmd` copies `mkdata.ps1` to `C:\test` and creates a start-up task, running as SYSTEM, that runs it.
- `mkdata.ps1` finds the RAW disk, formats it as `T:` (NTFS, label `testdata`), writes 20 files of 1 GiB from .NET's random generator, and writes the SHA-256 manifest.

In `vms.yaml`, the DataVolume `test-win2k22-root` has the `sourceRef` DataSource `<windows_image_name>` in the namespace `<windows_image_namespace>`, with 30Gi. The VM `test-win2k22` uses `u1.large`, the preference `windows.2k22.virtio`, a data disk template `test-win2k22-data` (blank 30Gi, serial `testdata`), and the sysprep Secret as a SATA CD-ROM.

```bash
oc create secret generic test-win2k22-sysprep -n cohesity-test \
  --from-file=unattend.xml=unattend.xml --from-file=setup.cmd=setup.cmd --from-file=mkdata.ps1=mkdata.ps1
oc apply -n cohesity-test -f vms.yaml
```

Build `unattend.xml` from a template with the password filled in. Keep the file at mode 600 and delete it after you create the Secret. The VM instance was `Running` shortly after the apply, with the host name `TEST-WIN2K22` and a connected guest agent. The preference adds a persistent vTPM, so CDI also created an 11 MiB PVC named `persistent-state-for-test-win2k22-<suffix>`. The data took 51 seconds to write.

## Step 5: Run commands in the Windows VM through the guest agent

Find the `virt-launcher` pod of the VM, send a command to the guest agent with `virsh`, then read the result with the returned process ID. `guest-exec` starts the command and `guest-exec-status` returns its output as base64.

```bash
P=$(oc get pod -n cohesity-test -l vm.kubevirt.io/name=test-win2k22 -o name)
oc exec -n cohesity-test $P -c compute -- virsh qemu-agent-command cohesity-test_test-win2k22 \
  '{"execute":"guest-exec","arguments":{"path":"powershell.exe","arg":["-NoProfile","-Command","Get-Content C:\\test\\mkdata.log"],"capture-output":true}}'
oc exec -n cohesity-test $P -c compute -- virsh qemu-agent-command cohesity-test_test-win2k22 '{"execute":"guest-exec-status","arguments":{"pid":<PID>}}' | jq -r '.return["out-data"] | @base64d'
```

The first command prints `{"return":{"pid":<PID>}}`. The second prints the log text.

## Step 6: Compute the manifest if the hashing is slow

In testing, the manifest step of `mkdata.ps1` took over 2 minutes per file, 4 of 20 files in 10 minutes, although the data had been written in 51 seconds. Windows Defender's real-time scan slowed `Get-FileHash`. Adding the exclusion `Add-MpPreference -ExclusionPath T:\` brought one file down to 7.4 seconds, but the running script stayed slow. What worked was to stop the task, delete the partial manifest, and compute it again with a separate small script started with `Start-Process`. That took about 3 minutes for 20 files.

Read the finished manifest with the method of step 5, and count its lines:

```powershell
(Get-Content T:\manifest-1.sha256).Count
```

The count is 20.

## Next steps

Delete the VMs and the namespace when you finish. This removes their disks:

```bash
oc delete ns cohesity-test
```

- [Self-managed Cohesity tutorials](../self-managed/index.md) back up OpenShift VMs with a Cohesity cluster.
- [IBM Cloud Backup and Recovery tutorials](../brs/index.md) back up these VMs with the service.
- [Defender tutorials](../defender/index.md) back them up with Defender Data Protect.

## Where these come from

- Red Hat OpenShift Virtualization Service on IBM Cloud: [https://cloud.ibm.com/docs/openshift](https://cloud.ibm.com/docs/openshift)
