# Prerequisites

## Verify ubuntu 18.04 x64, git (anyversion above 2.17.1, should work)

```bash
$ echo "Ubuntu Release" ; lsb_release -rs; echo "Processor Architecture"; uname -i; git --version 
```
![os-check](uploads/os-check-18-11-22_974_704.png)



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



#  Test multi-container deployment on local machine

1. Clone application's source code

    ```bash
    $ git clone git@gitlab.com:awesome-dj/supplier-app.git

    ```
2. Checkout the branch

    ```bash
    $ git checkout -b moved-to-alpine 

    ```
3. Run docker-compose

    ```bash
    $ docker-compse up

    ```
    go to http://localhost:3200/login and you should see following up and running

    ![localhost-3200](uploads/localhost-3200.png)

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


# Create an Azure Container Registry 

To create an Azure Container Registry, you first need a resource group. An Azure resource group is a logical container into which Azure resources are deployed and managed.

1. Create a resource group with the [az group create](https://docs.microsoft.com/en-us/cli/azure/group?view=azure-cli-latest#az-group-create) command. In the following example, a resource group named *supplier-app-resource-group* is created in the *westeurope* region: 

    ```bash
    $ az group create --name supplier-app-resource-group --location westeurope  
    ```

    ![azure-res-group](uploads/azure-res-group-18-11-23_974_704.png)

2. Create an Azure Container Registry instance with the [az acr create](https://docs.microsoft.com/en-us/cli/azure/acr?view=azure-cli-latest#az-acr-create) command and provide your own registry name. The registry name must be unique within Azure, and contain 5-50 alphanumeric characters. In the rest of this document, supplierAppContainerRegistry is the container registry name. The *Basic* SKU is a cost-optimized entry point for development purposes that provides a balance of storage and throughput.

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
