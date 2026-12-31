---
id: deploy-ibm
title: Apache Pulsar Installation on IBM Kubernetes Cluster through Helm chart
sidebar_label: "IBM Cloud Services"
original_id: deploy-ibm
description: Learn to deploy a Pulsar cluster on IBM cloud.
---

:::warning Network perimeter security required

A Pulsar cluster is not intended to be exposed on the public internet. The security considerations in the current design expect network perimeter security. This requirement can be met by deploying Pulsar in private networks and restricting access to trusted clients and services.

:::

:::tip

Select the Pulsar image version for your deployment in the Helm values. For upgrades, follow the [Helm upgrade guide](helm-upgrade.md).

:::


Deploying a Pulsar cluster on IBM cloud consists of the following steps.

## Step 1: Create VM on IBM Cloud

1. Go to [IBM Cloud]( https://cloud.ibm.com/?cm_sp=freelancer-_-pulsar-iks-_-cta)  and login with your credentials.
2. Search for Virtual Server.
3. Select Virtual Server for Classic.

![VM Creation Image 1](../../../_assets/3f123056a00b00c598116273.webp)

4. Select the type of virtual server as selected "Public" in the image.
  Type the host name, quantity of the machine and billing method.

![VM Creation Image 2](../../../_assets/bb19ab2f9af39c69cb4cf2dc.webp)

5. Select location value according to your region. For example: In below image we have selected Chennai in Asia region.

![VM Creation Image 3](../../../_assets/dbe15d4d88a54d64ffc676cc.webp)

6. Select the profile of virtual machine.

![VM Creation Image 4](../../../_assets/b29ef5fb58c743464e1fe642.webp)

7. Select the operating system and version.

![VM Creation Image 5](../../../_assets/a0f33292fdcfeee090f12747.webp)

8. Select network interface according to use.

![VM Creation Image 6](../../../_assets/75398840847efb7eb52d0a9e.webp)

9. Select the security group.

![VM Creation Image 7](../../../_assets/b2f0894b3141b1385026a321.webp)

10. Leave rest of the things could be default. Click on the "Create" button.

![VM Creation Image 8](../../../_assets/80f811eff6a5c0ba8c0e7603.webp)

11. Check created VM in "Navigation Menu" -> "Resource list" Devices

![VM Creation Image 9](../../../_assets/78033e9dad4a9e48c5acb148.webp)

![VM Creation Image 10](../../../_assets/29fe75e10ed063c0f11d4cfb.webp)

12. Check the detail of VM in overview

![VM Creation Image 11](../../../_assets/4570b031ba97c0800645f44f.webp)

13. Check the devices list, and click on the menu option on the same page.

![VM Creation Image 12](../../../_assets/e1ff33488d82ebbf7094bee0.webp)

## Step 2: Create Kubernetes Cluster on IBM

1. Search for the Kubernetes services

![K8S Creation Image 1](../../../_assets/54af8623cf8b38ea2de24322.webp)

2. Select the plan details to "Standard". Please note "Free" plan has the limited resources, which can not fulfill the Pulsar cluster requirement.

![K8S Creation Image 2](../../../_assets/80b65c6d913be44c76f015c5.webp)

3. Select the infrastructure type we are going with the classic and also select the Kubernetes version .

![K8S Creation Image 3](../../../_assets/45f0fcd8789032903059197c.webp)

4. Select location and resource group. Select single single zone or multi zone as per your need.

![K8S Creation Image 4](../../../_assets/0c20aa9d280b938dd18681f1.webp)

![K8S Creation Image 5](../../../_assets/021642b02dc43b58205ec59e.webp)

5. Select worker pool size and flavor (vCPU, Memory) of the worker.

![K8S Creation Image 6](../../../_assets/3515a04aac5b1564b663e76f.webp)

![K8S Creation Image 7](../../../_assets/e0fe3c5d4bd5d32f72d93dea.webp)

6. Set cluster name as you want.

![K8S Creation Image 8](../../../_assets/88ed66e1052784379d5b50c3.webp)
7. Leave rest of the things as we are selecting as default. You can disable below options. Click on create and wait for provisioning of the cluster.

![K8S Creation Image 9](../../../_assets/c23dced2f6dc2db2ae5520ee.webp)

8. After the cluster is successfully provisioned, connect to the cluster. In order to connect click on the "Action" button then click on "Connect via CLI", it will give you commands, copy that and run in your VM so that we can communicate to cluster through VM. We have to configure VM for communicating to cluster in the next steps will describe how to configure VM for that.

![K8S Creation Image 10](../../../_assets/cd4020729e067e17033f9621.webp)

9. Check the created cluster list by clicking on the clusters options.

![K8S Creation Image 11](../../../_assets/3c1a5225497e199913aa6185.webp)

10. It will show you the list of all the created clusters.

![K8S Creation Image 12](../../../_assets/34bcabfe72771424aceeb733.webp)

## Step 3: Prepare VM for connecting to Kubernetes cluster and deploy Pulsar Helm chart on Kubernetes cluster.

**Prerequisites**
1. Install [IBM Cloud CLI](https://cloud.ibm.com/docs/cli?topic=cli-install-ibmcloud-cli) and connect to Kubernetes master node.

2. Install [IBM Cloud CLI Plugins](https://cloud.ibm.com/docs/containers?topic=containers-cs_cli_install) to connect to IKS (IBM Kubernetes services). This is a required step.

3. Install [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) 1.23 or later versions.
4. Install [Helm](https://helm.sh/docs/intro/install/).

:::note

Please install all the above things before running the below commands

:::

1. First take SSH of your VM with your private key. Run all the below commands one by one.
```bash
   $ ibmcloud login
   $ ibmcloud plugin list
```

Output
![Output of Command img IBMLogin](../../../_assets/6b284d2fdf72eaf2b50e1e28.webp)

2. For connection to the Kubernetes cluster, you will get a command in the Kubernetes cluster section (Kubernetes console) as below.


```bash
    $ibmcloud ks cluster config --cluster ccql163t064kpvg5gg10
```

:::note

This step is showing during creation of Kubernetes Cluster.

:::

![K8S Creation Image 11](../../../_assets/3c1a5225497e199913aa6185.webp)

3. After running the second and third commands shown in the above images, you will get an output as below. You do not need to run the first command because you've already logged in to IBM Cloud.

Output
![Output of Command IKSConnect](../../../_assets/c2d36cf7c6675baba41039a1.png)

> Now we are able to run commands of kubectl.

## Step 4: Verify the deployment
Make sure all the pods of Pulsar are running. Get the service URL and broker URL for publishing and consuming the messages.



> [Installation of Pulsar helm in minikube cluster](https://pulsar.apache.org/docs/getting-started-helm/)  this document is for minikube cluster we are taking reference from that.

1. Add Pulsar chart repo

```bash
$ helm repo add apachepulsar https://pulsar.apache.org/charts
$ helm repo update
$ helm repo list
```

Output
![Output of Command Helmrepo](../../../_assets/3ebf773fca7590c4ea53a419.png)

2. Clone the Pulsar Helm chart repository, go inside the pulsar-helm-chart directory

```bash
git clone https://github.com/apache/pulsar-helm-chart
cd pulsar-helm-chart
```

3. Run the script `prepare_helm_release.sh` to create secrets required for installing the Apache Pulsar Helm chart. The username `pulsar` and password `pulsar` are used for logging into the Grafana dashboard.

:::note

When running the script, you can use `-n` to specify the Kubernetes namespace where the Pulsar Helm chart is installed,`-k`to define the Pulsar Helm release name, and `-c` to create the Kubernetes namespace. For more information about the script, run `./scripts/pulsar/prepare_helm_release.sh --help`.

:::

```bash
 ./scripts/pulsar/prepare_helm_release.sh -n default -k asia -c
```

Output
![Output of Command HelmOutPut](../../../_assets/cef2736c4c45e2f47febf8e1.webp)

4. Use the Pulsar Helm chart to install a Pulsar cluster to Kubernetes.

```bash
helm install --values examples/values-minikube.yaml --set initialize=true asia apachepulsar/pulsar
```

:::note

You need to specify `--set initialize=true` when installing Pulsar the first time. This command installs and starts Apache Pulsar.

:::

Output
![Output of Command HelmInstall](../../../_assets/ee5b94648da712088be5e9f3.png)

5. Check the status of all pods.

```bash
kubectl get pods
```
If all pods start up successfully, you can see that `STATUS` is changed to `Running` or `Completed`.

Output

![Output of Command PodStatus](../../../_assets/7eb4f35b8310e0d9cf71419c.png)

6. Check the status of all services.

```bash
 kubectl get services
```

Output

![Output of Command Services](../../../_assets/be53cf4c099c4df610574984.png)

The output shows both `services URL` and `broker URL`.
Proxy external IPs are the ports changed just now:
- Service URL port is 80.
- Broker URL port is 6650. This is default.
If you execute all the commands successfully, you can use the Pulsar client to connect to  clusters and produce and consume messages through proxy external IPs.
