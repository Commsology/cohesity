# Reach an OpenShift Virtualization cluster from a jump server

Connect to a Red Hat OpenShift Virtualization Service (ROVS) cluster on IBM Cloud from a jump server in a VPC, when your computer is outside its network zone.

By the end of this tutorial you will have:

- the name, state and worker count of the ROVS cluster, read with the IBM Cloud CLI;
- a jump server in the lab VPC, with a self-contained admin kubeconfig for the cluster's private endpoint;
- `oc`, `jq` and `virtctl` installed on the jump server, with `oc get nodes` listing the workers as `Ready`.

The lab does not build the cluster. It uses an existing ROVS cluster, which other people also use, so every test writes only in its own namespace.

![The jump server cohesity-lab-jump in the subnet cohesity-lab of the VPC cohesity-lab-vpc reaches the API of the ROVS cluster through the private endpoint. The cluster's CBR zone allows the lab VPC. Your computer copies the kubeconfig to the jump server over SSH.](images/reach-an-openshift-virtualization-cluster.drawio.svg)

[Download the editable diagram](images/reach-an-openshift-virtualization-cluster.drawio.svg). Bold labels are created in this tutorial. Grey labels were built before.

1. Step 1 reads the cluster details.
2. Step 2 creates the jump server.
3. Step 3 copies the kubeconfig to the jump server.
4. Step 4 installs the tools.

## Before you begin

- A ROVS cluster exists in eu-de, with the offering `openshift-vs`. This page calls it `<CLUSTER_NAME>`.
- The cluster API is protected by a context-based restriction (CBR) rule, and the CBR zone that the rule uses contains the lab VPC `cohesity-lab-vpc`. Your computer's public IP address is not in that zone.
- The lab subnet, the security group `cohesity-lab-sg` and the SSH key `cohesity-lab` exist. [Create the lab subnet and a private COS path on IBM Cloud](create-the-lab-subnet-and-a-private-cos-path-on-ibm-cloud.md) creates the subnet and group, and [Create a RHEL server with test data for Cohesity backups](create-a-linux-server-with-test-data.md) creates the key.
- You are signed in to `ibmcloud` in region eu-de.

The steps use these placeholders:

- `<CLUSTER_NAME>` is the name of the cluster.
- `$W` is a private work folder on your computer. It holds the kubeconfig files and nothing else.
- `<JUMP_IP>` is the private IP address of the jump server. Step 2 shows it.

## Terms used in this tutorial

- **ROVS:** Red Hat OpenShift Virtualization Service on IBM Cloud, a managed OpenShift cluster for running virtual machines. Its cluster offering is `openshift-vs`.
- **Context-based restrictions (CBR):** rules that allow access to a service only from named network zones. Here a rule protects the cluster API.
- **Kubeconfig:** the file that tells `oc` which cluster to talk to and how to authenticate.
- **Private endpoint:** a cluster API address that is reachable only from the IBM Cloud private network.
- **Jump server:** a server inside the allowed network, from which you run `oc`.
- **`oc` and `virtctl`:** the OpenShift CLI, and the CLI for virtual machines on OpenShift Virtualization.

## Step 1: Read the cluster details

List your clusters and note the name of the ROVS cluster.

```bash
ibmcloud ks cluster ls
```

The output lists the cluster with its ID, its state, which is `normal`, the number of workers, the offering `openshift-vs`, and the location. The example cluster had 3 workers and its location was Frankfurt.

## Why a jump server

`ibmcloud ks cluster config --cluster <CLUSTER_NAME> --admin` writes a kubeconfig for the public endpoint and prints `Added context for <CLUSTER_NAME> to the current kubeconfig file.` The next `oc` command then timed out with `dial tcp <address>:<port>: i/o timeout`, because the CBR rule blocks addresses outside its zone. The zone belongs to the cluster's owners, so this tutorial leaves it as it is and uses a jump server in the allowed VPC.

## Step 2: Create the jump server

Create a small RHEL 9.6 server in the lab subnet. The subnet has a public gateway, which gives it outbound internet access for the tool downloads in step 4. The command also gives the server a general-purpose boot volume that is deleted with the server.

```bash
ibmcloud is subnet cohesity-lab --output json | jq '{pgw:.public_gateway.name}'
ibmcloud is instance-create cohesity-lab-jump cohesity-lab-vpc eu-de-1 cx2-2x4 cohesity-lab \
  --image ibm-redhat-9-6-minimal-amd64-13 --keys cohesity-lab --sgs cohesity-lab-sg \
  --resource-group-name cohesity-lab-rg \
  --boot-volume '{"name":"cohesity-lab-jump-boot","volume":{"name":"cohesity-lab-jump-boot","profile":{"name":"general-purpose"}},"delete_volume_on_instance_delete":true}'
```

The first command prints the gateway name `cohesity-lab-pgw-1`. The server is `running` about a minute after the create call. `ibmcloud is instance cohesity-lab-jump` shows its IP address, which is `<JUMP_IP>`.

## Step 3: Copy a self-contained kubeconfig to the jump server

On your computer, get an admin kubeconfig for the private endpoint. `oc config view --flatten --minify` makes it self-contained. The kubeconfig that `ibmcloud ks cluster config` writes points at certificate files under `$IBMCLOUD_HOME`, so a plain copy does not work on another machine. Copy it over SSH without printing it, and delete the temporary copy.

```bash
export KUBECONFIG=$W/kubeconfig-private
ibmcloud ks cluster config --cluster <CLUSTER_NAME> --admin --endpoint private
oc config view --flatten --minify > $W/kubeconfig-flat && chmod 600 $W/kubeconfig-flat
ssh -i ~/.ssh/cohesity-lab vpcuser@<JUMP_IP> 'mkdir -p ~/.kube && umask 077 && cat > ~/.kube/config' < $W/kubeconfig-flat
ssh -i ~/.ssh/cohesity-lab vpcuser@<JUMP_IP> 'chmod 600 ~/.kube/config'
rm $W/kubeconfig-flat
```

The config command prints the `Added context` line for the private endpoint.

## Step 4: Install the tools and check the connection

Install `oc` and `kubectl` from the OpenShift mirror, and `jq` from the RHEL repositories. The cluster serves `virtctl` itself, so read its download link from the cluster. The tested versions were `oc` 4.21.34, `jq` 1.6 and `virtctl` v1.7.4.

```bash
cd /tmp && curl -sSL -O https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable-4.21/openshift-client-linux.tar.gz
tar xzf openshift-client-linux.tar.gz oc kubectl && sudo mv oc kubectl /usr/local/bin/
sudo dnf -q -y install jq
U=$(oc get consoleclidownloads virtctl-clidownloads-kubevirt-hyperconverged -o jsonpath="{.spec.links[0].href}")
curl -skL -o v.tgz $U && tar xzf v.tgz virtctl && sudo mv virtctl /usr/local/bin/
oc config current-context | cut -d/ -f1
oc get nodes
```

The first `oc` command prints the cluster name. Run it before every write, so that you never change the wrong cluster. `oc get nodes` lists the 3 workers as `Ready`. `virtctl` v1.7.4 takes SSH options as `--local-ssh-opts="-o Option=value"`, not as `-oOption=value`.

Create a key pair on the jump server for the VM logins in the next tutorial. Your lab key never leaves your computer.

```bash
ssh-keygen -t ed25519 -N "" -f ~/.ssh/vmkey
```

## Next steps

Delete the jump server when you finish: `ibmcloud is instance-delete cohesity-lab-jump`.

- [Create RHEL and Windows test VMs on OpenShift Virtualization](create-test-vms-on-openshift-virtualization.md) creates the VMs that backup tests protect.
- [Self-managed Cohesity tutorials](../self-managed/index.md), [IBM Cloud Backup and Recovery tutorials](../brs/index.md) and [Defender tutorials](../defender/index.md) back them up.

## Where these come from

- IBM Cloud Kubernetes Service and OpenShift: [https://cloud.ibm.com/docs/containers](https://cloud.ibm.com/docs/containers)
- Context-based restrictions: [https://cloud.ibm.com/docs/account](https://cloud.ibm.com/docs/account)
