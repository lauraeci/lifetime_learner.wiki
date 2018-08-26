https://portal.azure.com/#@lauraunterguggenbergeroutlo.onmicrosoft.com/resource/subscriptions/05443f89-f13b-4948-8c67-bc330e779927/resourcegroups/eco_group/providers/Microsoft.ContainerService/managedClusters/gameserver/overview

https://portal.azure.com/#@lauraunterguggenbergeroutlo.onmicrosoft.com/resource/subscriptions/05443f89-f13b-4948-8c67-bc330e779927/overview

Install the Azure CLI 2.0
https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest



Kubernetes dashboard









Install Docker and Virtual Box and Docker Machinehttps://hemanshubhojak.com/2016/05/11/settingup-docker-windows-chocolatey.html

To find Shortcuts go to "View Kubernetes Dashboard" Learn how to connect to the Kubernetes Dashboard
In an Admin Power Shell
 `   choco install kubernetes-cli`

    choco install docker To open your Kubernetes dashboard, complete the following steps:








Open Azure CLI version 2.0.27 or later. This will not work in cloud shell and must be running on your local machine. How to install the Azure CLI

`az login --use-device-code`

`az aks install-cli`

`az aks get-credentials --resource-group eco_group --name gameserver`

`az aks browse --resource-group eco_group --name gameserver`



User Hyper V not virtual box
`docker-machine create --driver hyperv vm`
https://rominirani.com/docker-machine-windows-10-hyper-v-troubleshooting-tips-367c1ea73c24


`docker-machine env --shell powershell mydockervm | iex`

Create a windows VM with Hyper V, then import it into Docker
https://stackoverflow.com/questions/35307595/create-docker-image-from-existing-virtual-machine

`tar -cC [folder containing provisioned root fs] . | docker import - [image name]`

`tar -cC  ./ecoservervm_windows . | docker import - . | docker import ecoservervm`

https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/quick-create-virtual-machine






