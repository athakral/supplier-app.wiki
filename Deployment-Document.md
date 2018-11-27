# Prerequisites

## Verify ubuntu 18.04 x64, git (anyversion above 2.17.1, should work)

```bash
$ echo "Ubuntu Release" ; lsb_release -rs; echo "Processor Architecture"; uname -i; git --version 
```
![os-check](uploads/os-check-18-11-22_974_704.png)

The following steps would install docker, docker-compose, az (Azure CLI), Kubernetes CLI, and helm


# Install and verify docker 

1.  Update the `apt` package index:

    ```bash
    $ sudo apt-get update
    ```

2.  Install packages to allow `apt` to use a repository over HTTPS:

    ```bash
    $ sudo apt-get install \
        apt-transport-https \
        ca-certificates \
        curl \
        software-properties-common
    ```

3.  Add Docker's official GPG key:

    ```bash
    $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    ```

4.  Verify that you now have the key with the fingerprint
    `9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88`, by searching for the
    last 8 characters of the fingerprint.

    ```bash
    $ sudo apt-key fingerprint 0EBFCD88
    ```
    output should be 

    ```bash

    pub   4096R/0EBFCD88 2017-02-22
          Key fingerprint = 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
    uid                  Docker Release (CE deb) <docker@docker.com>
    sub   4096R/F273FCD8 2017-02-22
    ```
5. Add Docker's Repository 

    ```bash
    $ sudo add-apt-repository \
       "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
       $(lsb_release -cs) \
       stable"
    ```

6.  Update the `apt` package index.

    ```bash
    $ sudo apt-get update
    ```

7.  Install the _latest version_ of Docker CE

    ```bash
    $ sudo apt-get install docker-ce
    ```

8.  Verify that Docker CE is installed correctly by running the `hello-world`
    image.

    ```bash
    $ sudo docker run hello-world
    ```
    output should be following

    ![docker-verification](uploads/docker-verification-18-11-22_974_704.png)


# Verify that docker can run as non-root user  


1.  Create the `docker` group.

    ```bash
    $ sudo groupadd docker
    ```

2.  Add your user to the `docker` group.

    ```bash
    $ sudo usermod -aG docker $USER
    ```

3.  Log out and log back in so that your group membership is re-evaluated.

    If testing on a virtual machine, it may be necessary to restart the virtual machine for changes to take effect.

    On a desktop Linux environment such as ubuntu, log out of your session completely and then log back in.

4.  Verify that you can run `docker` commands without `sudo`.

    ```bash
    $ docker run hello-world
    ```

    output should be like following

    ![docker-non-root-verify](uploads/docker-non-root-verify-18-11-22_974_704.png)


# Install Docker Compose


1.  Run this command to download the latest version of Docker Compose:

    ```bash
    $ sudo curl -L "https://github.com/docker/compose/releases/download/1.23.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    ```

    > Use the latest Compose release number in the download command.
    > The above command is an _example_, and it may become out-of-date. To ensure you have the latest version, check the [Compose repository release page on GitHub](https://github.com/docker/compose/releases)

2.  Apply executable permissions to the binary:

    ```bash
    $ sudo chmod +x /usr/local/bin/docker-compose
    ```
3.  Test the installation.

    ```bash
    $ docker-compose --version
    ```

# Install Azure cli (az) and login into azure 

1. Modify your sources list:

    ```bash
    $ sudo apt-get install apt-transport-https lsb-release software-properties-common -y
    AZ_REPO=$(lsb_release -cs)
    echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" | \
        sudo tee /etc/apt/sources.list.d/azure-cli.list
    ```

2. Get the Microsoft signing key:

   ```bash
   $ sudo apt-key --keyring /etc/apt/trusted.gpg.d/Microsoft.gpg adv \
        --keyserver packages.microsoft.com \
        --recv-keys BC528686B50D79E339D3721CEB3E94ADBE1229CF
   ```

3. Install the CLI:

   ```bash
   $ sudo apt-get update
   $ sudo apt-get install azure-cli
   ```


4. Run the `login` command.

    ```bash
    $ az login
    ```
    Once login is successful you should see following in the command prompt

    ![azure-login](uploads/azure-login-18-11-23_974_704.png)

# Create a resource group

Before we create anything in Azure, you first need a resource group. An Azure resource group is a logical container into which Azure resources are deployed and managed.

Create a resource group with the [az group create](https://docs.microsoft.com/en-us/cli/azure/group?view=azure-cli-latest#az-group-create) command. In the following example, a resource group named *supplier-app-resource-group* is created in the *westeurope* region: 

    ```bash
    $ az group create --name supplier-app-resource-group --location westeurope  
    ```

    ![azure-res-group](uploads/azure-res-group-18-11-23_974_704.png)

# Create production cosmosdb of mongodb kind

Create a file called `createCosmosMongoDb.sh`, change the value of resource group, location and accountName


```bash 
#!/bin/bash

# Set variables for the new MongoDB API account, database, and collection
resourceGroupName='supplier-app-resource-group'
location='westeurope'
accountName='supplier-app-db'


# Create a resource group
az group create \
    --name $resourceGroupName \
    --location $location


# Create a MongoDB API Cosmos DB account with session consistency and multi-master enabled
az cosmosdb create \
    --resource-group $resourceGroupName \
    --name $accountName \
    --kind MongoDB \
    --locations "westeurope"=0 \
    --default-consistency-level "Session" \
    --enable-multiple-write-locations true


# Get the connection string for MongoDB API account
az cosmosdb list-connection-strings \
	--name $accountName \
	--resource-group $resourceGroupName
```

Run the file with following command

```bash
$ ./createCosmosMongoDb.sh
```
It will take sometime to setup the database and return the connection string.

The output of the command would be something like following 


![cosmos-db-create](uploads/cosmos-db-create-18-11-27_1523_790.png)

Save the value of connectionString variable, we will be updating that in production.js in next steps



#  Test multi-container deployment on local machine

1. Clone application's source code

    ```bash
    $ git clone git@gitlab.com:awesome-dj/supplier-app.git

    ```
2. Checkout and create a release the branch

    ```bash
    $ git checkout -b release-somedate

    ```
3. Edit Production.js and update the connection string, with the value of the output we got in the last step.

4. Run docker-compose

    ```bash
    $ docker-compse up

    ```
    go to http://localhost:3200/login and you should see following up and running

    ![localhost-3200](uploads/localhost-3200.png)


# Create an Azure Container Registry 

Create an Azure Container Registry instance with the [az acr create](https://docs.microsoft.com/en-us/cli/azure/acr?view=azure-cli-latest#az-acr-create) command and provide your own registry name. The registry name must be unique within Azure, and contain 5-50 alphanumeric characters. In the rest of this document, supplierAppContainerRegistry is the container registry name. The *Basic* SKU is a cost-optimized entry point for development purposes that provides a balance of storage and throughput.

    ```bash
    $ az acr create --resource-group supplier-app-resource-group --name supplierAppContainerRegistry --sku Basic
    ```
    ![azure-container-registry](uploads/az-container-registry-18-11-23_974_704.png)


## Log in to the container registry

To use the ACR instance, you must first log in. Use the [az acr login](https://docs.microsoft.com/en-us/cli/azure/acr?view=azure-cli-latest#az-acr-login) command and provide the unique name given to the container registry in the previous step.

```bash
$ az acr login --name supplierAppContainerRegistry 
```

![azure-cr-login](uploads/az-cr-login-18-11-23_974_704.png)

## Tag a container image

To see a list of your current local images, use the [docker images](https://docs.docker.com/engine/reference/commandline/images/) command:

```bash
$ docker images
```

![docker-images](uploads/docker-images-18-11-23_1081_704.png)

To use the *supplier-app-api-i*, *supplier-app-ui-i* container images with ACR, the image needs to be tagged with the login server address of your registry. This tag is used for routing when pushing container images to an image registry.

To get the login server address, use the [az acr list](https://docs.microsoft.com/en-us/cli/azure/acr?view=azure-cli-latest#az-acr-list) command and query for the *loginServer* as follows:

```bash
$ az acr list --resource-group supplier-app-resource-group --query "[].{acrLoginServer:loginServer}" --output table
```

![az-cr-login-server](uploads/az-cr-login-server-18-11-23_1117_805.png)

Now, tag your local *supplier-app-api-i*, *supplier-app-ui-i* images with the *acrloginServer* address of the container registry. In this case the *acrloginServer* is supplierappcontainerregistry.azurecr.io.  To indicate the image version, add *:v1* to the end of the image name:

```bash
$ docker tag supplier-app-api-i supplierappcontainerregistry.azurecr.io/supplier-app-api-i:v1 
$ docker tag supplier-app-ui-i supplierappcontainerregistry.azurecr.io/supplier-app-ui-i:v1 
```
To verify the tags are applied, run [docker images](https://docs.docker.com/engine/reference/commandline/images/) again. An image is tagged with the ACR instance address and a version number.

```bash
$ docker images
```

![docker-images-post-tag](uploads/docker-images-post-tag-18-11-23_1599_805.png)

## Login to Azure container registry 

```bash
$ az acr login --name supplierappcontainerregistry
```

## Push images to registry

You can now push the *supplier-app-api-i*, *supplier-app-ui-i* images to your ACR instance. Use [docker push](https://docs.docker.com/engine/reference/commandline/push/) and provide *supplierappcontainerregistry.azurecr.io* address for the image name as follows:

```bash
$ docker push supplierappcontainerregistry.azurecr.io/supplier-app-api-i:v1
$ docker push supplierappcontainerregistry.azurecr.io/supplier-app-ui-i:v1
```

![az-cr-push-images](uploads/az-cr-push-images-18-11-23_1599_805.png)

## List images in registry

To return a list of images that have been pushed to your ACR instance, use the [az acr repository list](https://docs.microsoft.com/en-us/cli/azure/acr/repository?view=azure-cli-latest#az-acr-repository-list) command. Provide your *supplierappcontainerregistry* as follows:

```bash
$ az acr repository list --name supplierappcontainerregistry --output table
```

![az-cr-list-images](uploads/az-cr-list-images-18-11-23_1599_805.png)



## Create a service principal

To allow an AKS cluster to interact with other Azure resources, an Azure Active Directory service principal is used. This service principal can be automatically created by the Azure CLI or portal, or you can pre-create one and assign additional permissions. 

Create a service principal using the [az ad sp create-for-rbac](https://docs.microsoft.com/en-us/cli/azure/ad/sp?view=azure-cli-latest#az-ad-sp-create-for-rbac) command. The `--skip-assignment` parameter limits any additional permissions from being assigned.

```bash
$ az ad sp create-for-rbac --skip-assignment
```

The output is similar to the following example:

![az-create-service-p](uploads/az-create-service-p-18-11-23_1599_805.png)


Make a note of the *appId* and *password*. These values are used in the following steps.


## Configure ACR authentication

To access images stored in ACR, you must grant the AKS service principal the correct rights to pull images from ACR.

First, get the ACR resource ID using [az acr show](https://docs.microsoft.com/en-us/cli/azure/acr?view=azure-cli-latest#az-acr-show). Use *supplier-app-resource-group* as resource group name and *supplierAppContainerRegistry* as ACR name.

```azurecli
$ az acr show --resource-group supplier-app-resource-group --name supplierAppContainerRegistry --query "id" --output tsv
```

![az-query-resource](uploads/az-query-resource-id-18-11-24_1599_805.png)

To grant the correct access for the AKS cluster to use images stored in ACR, create a role assignment using the [az role assignment create](https://docs.microsoft.com/en-us/cli/azure/role/assignment?view=azure-cli-latest#az-role-assignment-create) command. Replace `<appId`> and `<acrId>` with the values gathered in the previous two steps.

```bash
$ az role assignment create --assignee <appId> --scope <acrId> --role Reader
```

for example in this case

```bash
$ az role assignment create --assignee 10a7417e-646e-466a-9c8c-f0d181f858c0 --scope /subscriptions/e5ded6d3-dbc4-46f5-a752-46f23d053e6b/resourceGroups/supplier-app-resource-group/providers/Microsoft.ContainerRegistry/registries/supplierAppContainerRegistry --role Reader
```

![as-role-assignment](uploads/az-role-assignment-create-18-11-24_1599_805.png)


## Create a Kubernetes cluster

AKS clusters can use Kubernetes role-based access controls (RBAC). These controls let you define access to resources based on roles assigned to users. Permissions can be combined if a user is assigned multiple roles, and permissions can be scoped to either a single namespace or across the whole cluster. Kubernetes RBAC is currently in preview for AKS clusters. By default, the Azure CLI automatically enables RBAC when you create an AKS cluster.

Create an AKS cluster using [az aks create](https://docs.microsoft.com/en-us/cli/azure/aks?view=azure-cli-latest#az-aks-create). The following example creates a cluster named *supplier-app-aks-cluster* in the resource group named *supplier-app-resource-group*. Provide your own `<appId>` and `<password>` from the previous step where the service principal was created.

```azurecli
$ az aks create \
    --resource-group supplier-app-resource-group\
    --name supplier-app-aks-cluster\
    --node-count 1 \
    --service-principal <appId> \
    --client-secret <password> \
    --generate-ssh-keys
```

For example in this case

```bash
$ az aks create \
    --resource-group supplier-app-resource-group\
    --name supplier-app-aks-cluster\
    --node-count 1 \
    --service-principal 10a7417e-646e-466a-9c8c-f0d181f858c0 \
    --client-secret ecdaacfa-f968-4396-8db7-f453c5b2aad0 \
    --generate-ssh-keys
```

This will take some time to execute. The output would be like following

```bash

{
  "aadProfile": null,
  "addonProfiles": null,
  "agentPoolProfiles": [
    {
      "count": 1,
      "maxPods": 110,
      "name": "nodepool1",
      "osDiskSizeGb": 30,
      "osType": "Linux",
      "storageProfile": "ManagedDisks",
      "vmSize": "Standard_DS2_v2",
      "vnetSubnetId": null
    }
  ],
  "dnsPrefix": "supplier-a-supplier-app-res-e5ded6",
  "enableRbac": true,
  "fqdn": "supplier-a-supplier-app-res-e5ded6-539d6c7a.hcp.westeurope.azmk8s.io",
  "id": "/subscriptions/e5ded6d3-dbc4-46f5-a752-46f23d053e6b/resourcegroups/supplier-app-resource-group/providers/Microsoft.ContainerService/managedClusters/supplier-app-aks-cluster",
  "kubernetesVersion": "1.9.11",
  "linuxProfile": {
    "adminUsername": "azureuser",
    "ssh": {
      "publicKeys": [
        {
          "keyData": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCjtXxHM1jvf8lkKq4+BgvCgvk8btmVYVFlfbdqkj+hR4qkXFwqmfnc7A9CKhS19Im7jEP4Qfx3+RT/Y+lQSsFGBNBmcThc0//IBLF70soKTBSuhApbxKbB5Y+AkW2ySGmbLSty8Ltxa0XIZcOx7tXmDLN2T4EKtk4c1A0QSJLMu+ZpAvzkwu2G4lE7QkcEso1/JW5eSArSMk4EI/EY/nBNtjSlzpoK/2ULV1g9313Hd7A3zHy/q+197Z6ulDFSY62ARTIFiwQ0Rnj/gn5jiEH5B3WpPDsJV0cimK+UmWlRdtPxfK4D4XlYwkKH3fBejp8r6oT6q9unVDt3dciBKuOn a@thakral.in\n"
        }
      ]
    }
  },
  "location": "westeurope",
  "name": "supplier-app-aks-cluster",
  "networkProfile": {
    "dnsServiceIp": "10.0.0.10",
    "dockerBridgeCidr": "172.17.0.1/16",
    "networkPlugin": "kubenet",
    "networkPolicy": null,
    "podCidr": "10.244.0.0/16",
    "serviceCidr": "10.0.0.0/16"
  },
  "nodeResourceGroup": "MC_supplier-app-resource-group_supplier-app-aks-cluster_westeurope",
  "provisioningState": "Succeeded",
  "resourceGroup": "supplier-app-resource-group",
  "servicePrincipalProfile": {
    "clientId": "10a7417e-646e-466a-9c8c-f0d181f858c0",
    "secret": null
  },
  "tags": null,
  "type": "Microsoft.ContainerService/ManagedClusters"
}

```



## Install the Kubernetes CLI

To connect to the Kubernetes cluster from your local computer, you use [kubectl](https://kubernetes.io/docs/reference/kubectl/), the Kubernetes command-line client.

```bash
$ az aks install-cli
```

You might have to put sudo in front of the above command, It is 54 mb file. So, it might take some time. 

![az-kube-ctl-install](uploads/az-kube-ctl-install-18-11-24_1599_805.png)

## Connect to cluster using kubectl

To configure `kubectl` to connect to your Kubernetes cluster, use [az aks get-credentials](https://docs.microsoft.com/en-us/cli/azure/aks?view=azure-cli-latest#az-aks-get-credentials). The following example gets credentials for the AKS cluster name *supplier-app-aks-cluster* in the *supplier-app-resource-group*:

```bash
$ az aks get-credentials --resource-group supplier-app-resource-group --name supplier-app-aks-cluster 
```

![az-kube-get-cred](uploads/az-kube-get-cred-18-11-24_1599_805.png)

To verify the connection to your cluster, run the [kubectl get nodes](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#get) command:

```
$ kubectl get nodes
```

![az-kube-get-nodes](uploads/az-kube-get-nodes-18-11-24_1599_805.png)



## Deploy the application

To deploy your application, use the [kubectl apply](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#apply) command. This command parses the manifest file and creates the defined Kubernetes objects. Specify the sample manifest file, as shown in the following example:

```bash
$ kubectl apply -f ./kubernetes-manifest.yml
```

The Kubernetes objects are created within the cluster, as shown in the following example:

![az-kube-apply](uploads/az-kube-apply-18-11-24_1599_805.png)

Both applications(ui and api) are now running on your Kubernetes cluster, however they're configured with a service of type `ClusterIP`. As such, the applications aren't accessible from the internet. To make them publicly available, we have to add an ingress controller and route it to the applications.



## Install Helm From Script

Helm has an installer script that will automatically grab the latest version
of the Helm client and [install it locally](https://raw.githubusercontent.com/helm/helm/master/scripts/get).

You can fetch that script, and then execute it locally. It's well documented so
that you can read through it and understand what it is doing before you run it.

```bash
$ curl https://raw.githubusercontent.com/helm/helm/master/scripts/get > get_helm.sh
$ chmod 700 get_helm.sh
$ ./get_helm.sh
```

## Create a service account

Before you can deploy Helm in an RBAC-enabled AKS cluster, you need a service account and role binding for the Tiller service. For more information on securing Helm / Tiller in an RBAC enabled cluster, see [Tiller, Namespaces, and RBAC][tiller-rbac]. If your AKS cluster is not RBAC enabled, skip this step.

Create a file named `helm-rbac.yaml` and copy in the following YAML:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: tiller
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: tiller
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: tiller
    namespace: kube-system
```

Create the service account and role binding with the `kubectl apply` command:

```bash
$ kubectl apply -f helm-rbac.yaml
```



## Setup Helm 

Run following command to setup helm


```bash
helm init --service-account tiller --upgrade
helm repo update
```


## Create an ingress controller

To create the ingress controller, use `Helm` to install *nginx-ingress*. 

```bash
helm install stable/nginx-ingress
```

![az-nginx-helm](uploads/az-helm-nginx-18-11-26_1523_790.png)


## Get the public ip address of nginx

Use the external-ip out of the output of the following command

```bash
$ kubectl get service -l app=nginx-ingress
```

![az-kubectt-external](uploads/az-kubectl-external-ip-18-11-26_1523_790.png) 

## Configure a DNS name label

Following step will make nginx's 404 page accessible with a domain name like supplier-app.westeurope.cloudapp.azure.com

```bash
#!/bin/bash

# Public IP address of your ingress controller
IP="104.40.245.202"

# Name to associate with public IP address
DNSNAME="supplier-app"

# Get the resource-id of the public ip
PUBLICIPID=$(az network public-ip list --query "[?ipAddress!=null]|[?contains(ipAddress, '$IP')].[id]" --output tsv)

# Update public ip address with DNS name
az network public-ip update --ids $PUBLICIPID --dns-name $DNSNAME
```

Configure the dns by providing A record in your domain name registrar's name servers.


## Install cert-manager

To install the cert-manager controller in an RBAC-enabled cluster, use the following `helm install` command:

```bash
$ helm install stable/cert-manager \
    --namespace kube-system \
    --set ingressShim.defaultIssuerName=letsencrypt-prod\
    --set ingressShim.defaultIssuerKind=ClusterIssuer
```


![az-helm-cert-manager](uploads/az-helm-cert-manager-18-11-26_1523_790.png) 

## Create a CA cluster issuer

Save the following yaml as a file, such as `cluster-issuer.yaml`.Update the email address with a valid address from your organization:

```yaml
apiVersion: certmanager.k8s.io/v1alpha1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: a@thakral.in 
    privateKeySecretRef:
      name: letsencrypt-prod
    http01: {}
```

To create the issuer, use the `kubectl apply -f cluster-issuer.yaml` command.

```bash
$ kubectl apply -f cluster-issuer.yaml
```

![kubectl-cluster-issuer](uploads/kubectl-cluster-issuer-18-11-26_1523_790.png) 



## Create a certificate object

Create the certificate resource, such as `certificates.yaml`, with the following example manifest. Update the *dnsNames* and *domains* to the DNS name you created in a previous step. In this example the dnsNames and domains are supplier-app.motvis.com

```yaml
apiVersion: certmanager.k8s.io/v1alpha1
kind: Certificate
metadata:
  name: supplier-app-certificate 
spec:
  secretName: supplier-app-certificate
  dnsNames:
  - supplier-app.motvis.com
  acme:
    config:
    - http01:
        ingressClass: nginx
      domains:
      - supplier-app.motvis.com
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```

To create the certificate resource, use the `kubectl apply -f certificates.yaml` command.

```
$ kubectl apply -f certificates.yaml
```

![kubectl-certificate](uploads/kubectl-certificate-18-11-26_1523_790.png) 



## Create an ingress route

In the following example, traffic to the address `https://supplier-app.motvis.com` is routed to the service named `supplier-app-ui`. Traffic to the address `https://supplier-app.motvis.com/api` is routed to the `supplier-app-api` service. 

Create a file named `supplier-app-ingress.yaml` and copy in the following example YAML.

```yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: supplier-app-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    certmanager.k8s.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  tls:
  - hosts:
    - supplier-app.motvis.com
    secretName: supplier-app-certificate 
  rules:
  - host: supplier-app.motvis.com
    http:
      paths:
      - path: /
        backend:
          serviceName: supplier-app-ui
          servicePort: 3200
      - path: /api
        backend:
          serviceName: supplier-app-api
          servicePort: 3100
```

Create the ingress resource using the `kubectl apply -f supplier-app-ingress.yaml` command.

```bash
$ kubectl apply -f supplier-app-ingress.yaml
```

![supplier-app-https-azure](uploads/supplier-app-https-azure.png) 



