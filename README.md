# from VMware to Azure Local – Jean-Loup & Azure

The migration of virtual machines from VMware to Azure On-Premises via the Azure Migrate tool was recently announced in preview. This new feature from Microsoft represents a significant step forward in automated migrations to the hybrid cloud. This new feature of Azure Migrate therefore allows organizations to transfer their on-premises workloads to Azure On-Premises infrastructure while minimizing interruptions.

![](images/5d509cc419a5.jpg)

For some time now, there have been other external solutions on the market that offer the migration of virtual machines hosted on VMware to an Azure Local cluster:

Azure therefore makes it easier for us by integrating it into Azure Migrate. Speaking of Azure Migrate, a first article in the form of an exercise is available right [here](https://jlou.eu/azure-migrate-vous-aide-a-migrer-%f0%9f%98%81/). It allows you to test the migration of Hyper-V virtual machines to Azure:

Overall, here are some of the main benefits of using Azure Migrate:

- **No preparation required**: The migration does not require the installation of agents on virtual machines hosted under Hyper-V or VMware.
- **Control via Azure portal**: Users can manage and track all stages of their migration directly from the Azure portal.
- **Local data flow**: Data remains on-premises during migration, reducing latency risks.
- **Minimum downtime**: The solution allows VMs to be migrated with minimal impact on current operations.

> Today, we are excited to announce the public preview of the Azure Migrate feature to migrate virtual machines from VMware to Azure Local, a significant enhancement to our cloud migration capabilities that seamlessly extends to the edge, consistent with our Adaptive Cloud approach.
> 
> [Microsoft Tech Community](https://techcommunity.microsoft.com/blog/AzureStackBlog/public-preview-of-azure-migrate-from-vmware-to-azure-stack-hci/4256382?wt.mc_id=MVP_315088)

The screen below shows us the section dedicated to migrating resources to Azure Local:

![](images/e25f148bbbec.png)

### How is the VMware -> Azure Local migration going?

The main stages of a migration to Azure Local are very similar to those to Azure. Some steps and necessary components differ slightly:

- A project must always be created via Azure Migrate from the Azure portal
- 2 appliances (VMware and Azure Local) must be created and configured
  - A virtual appliance running on VMware servers
  - A second virtual appliance running on the Azure Local cluster

![](images/b3da86cdfe0d.png)

Here are the main phases of the Azure Migrate migration process:

| **Migration phase** | **Description** |
| --- | --- |
| **1. Preparation** | Prepare to migrate by completing the prerequisites. Deploy and configure your Azure Local cluster. Create an Azure Migrate project and an Azure storage account. |
| **2. Discovery** | Create and configure an Azure Migrate source appliance on VMware to discover your servers. |
| **3. Replication** | Configure the target appliance on Azure Local and select the VMs to replicate. |
| **4. Migration and verification** | Migrate the VMs to Azure Local and verify their proper functioning after migration. |

### What operating systems are supported?

For this migration to work, only certain OS versions are currently supported:

| Component | Supported operating systems |
| --- | --- |
| Source VMware environment | VMware vCenter Server version 8.0VMware vCenter Server version 7.0VMware vCenter Server version 6.7VMware vCenter Server version 6.5 |
| VMware Appliance | Windows Server 2022 |
| Target Azure On-Premises environment | Azure Local, version 23H2 |
| Azure On-Premises Appliance | Windows Server 2022 |
| Guest virtual machine (Windows) | Windows Server 2022Windows Server 2019Windows Server 2016Windows Server 2012 R2Windows Server 2008 R2\* |
| Guest virtual machine (Linux) | Red Hat Linux 6.x, 7.xUbuntu Server and Pro. 18.xCentOS 7.xSUSE Linux Enterprise 12.xDebian 9.x |

Microsoft lists all the requirements to consider this migration right [here](https://learn.microsoft.com/fr-fr/azure-stack/hci/migrate/migrate-vmware-requirements?wt.mc_id=MVP_315088).

### Can I create my Azure Migrate project in all Azure geographies?

Currently, your Azure Migrate project metadata can only be stored in one of the following Azure geographies for migrations to Azure Local:

| Geographies | Regions |
| --- | --- |
| Asia-Pacific | Southeast Asia, East Asia |
| Europe | Northern Europe – Western Europe |
| United States | US Central, US West2 |

Now all we have to do is test it all out 😎💪- **[Step 0 – Reminder of prerequisites](#Etape-0)**
- **[Step I – VMware Configuration](#Etape-I)**
- **[Step II – Azure Local Configuration](#Etape-II)**
- **[Step III – VMware Migration -> Azure Local](#Etape-III)**
- **[Step IV – Post-migration actions](#Etape-IV)**

<a id="Etape-0"></a>
## Step 0 – Reminder of prerequisites:

Prerequisites are necessary to complete this exercise dedicated to migrating a virtual machine hosted on VMware to Azure Local via Azure Migrate. For all this, we need:

- A Microsoft tenant
- An active Azure subscription
- An operational Azure Local environment
- An operational VMware environment

Let's start by creating the project on Azure Migrate, then configuring the appliance on the VMware environment.

<a id="Etape-I"></a>
## Step I – VMware Configuration:

![](images/392431699e43.png)

<a id="block-6e0e04b1-dd48-4404-8a3d-7f2f0768074b"></a>
To do this, search for the Azure Migrate service using the search bar in your [Azure portal](https://portal.azure.com/):

![](images/0b0da58f11d6.png)

Select the following menu, then click here to create your migration project:

![](images/6a28be823631.png)

Enter the various information for your project taking into account the [geographies](https://learn.microsoft.com/en-us/azure-stack/hci/migrate/migrate-vmware-requirements?wt.mc_id=MVP_315088#supported-geographies) supporting this migration scenario, then click on **Create**:

![](images/2c260af89b81.png)

Once the project has been created, click here to install an appliance on the VMware environment:

![](images/b5a2582a0bde.png)

Set the migration target to be on Azure Local, then the source to be VMware:

![](images/97497b5142c5.png)

Name your VMware appliance, then click here to generate an association key (between the appliance and your Azure Migrate project):

![](images/ee43b1e43e4f.png)

Once the key is generated, copy it into your notepad:

![](images/25d8d25ce32b.png)

Start downloading your appliance so that you can use it later on your VMware environment:

![](images/9d60e0a951f7.png)

To access it more easily on vSphere, you can create a public storage account:

![](images/8ffe687f6479.png)

In this storage account, create a blob container:

![](images/b0a3d31df51c.png)

Once the appliance image is downloaded locally, use the **azcopy** tool to upload your OVA image to your blob storage account:

![](images/1d5e4ee6ce08.png)

Check for the presence of the OVA image on your storage account, then click on it:

![](images/0c806251840b.png)

Retrieve the blob URL of your publicly accessible OVA image:

![](images/9a1e035bb5c4.png)

From your vSphere console, click here to create a new virtual machine via the OVF template function:

![](images/a0d278fce7e4.png)

Paste the URL of your OVA image, then click Next:

![](images/0852ca98bbbf.png)

Confirm your confidence by clicking **Yes**:

![](images/9bbb38b4ba8a.png)

Name your appliance virtual machine and its folder, then click **Next**:

![](images/0e9346978e57.png)

Select the appropriate VMware compute resource, check the Start after creation box, and then click **Next**:

![](images/85d068360108.png)

Verify all information including the OS used by the VMware appliance, then click **Next**:

![](images/a7f0a111e445.png)

Set the correct VMware storage resource, then click **Next**:

![](images/1dac18421caa.png)

Choose the appropriate VMware virtual network, then click **Next**:

![](images/3b107ff96409.png)

Review all information before creating the virtual machine, then click **Finish**:

![](images/0eaa61ee75c2.png)

Notice the creation of 2 tasks, then wait a few minutes:

- vSphere VMware repatriates the OVA image,
- vSphere created the appliance virtual machine

![](images/1a2ceef637b8.png)

Once the VM is created, install the VMware tools:

![](images/40262f2ef127.png)

Click **Update**:

![](images/aab6e473fba0.png)

Once the VM is started, open its web console:

![](images/399c0237eb59.png)

Wait for Windows Server preparation to complete:

![](images/9147cc9497f1.png)

Accept the**Terms and Conditions**:

![](images/54f811948c15.png)

Configure the administrator account password **(US keyboard)**, then click **Finalize**:

![](images/ac84016b8aef.png)

Log in with the password configured just before:

![](images/f05a27099da3.png)

Wait a few minutes to see the internet browser automatically open:

![](images/3e83a0abf7df.png)

Accept the Azure Migrate **Terms and Conditions**:

![](images/4630d159e8a9.png)

Let the connection between your VMware appliance and Azure be made:

![](images/a3edcca351c1.png)

Paste your Azure Migrate project key, then click **Verify**:

![](images/c863d9c229c4.png)

Once verified, wait a few minutes to see any updates to the VMware appliance:

![](images/2b13278e4b71.png)

Refresh the page as needed if the system asks you to do so:

![](images/ba0f609019b3.png)

Sign in with your **Azure account**:

![](images/9cf42f1da232.png)Click here to use the Azure PowerShell authentication mechanism for the VMware appliance:

![](images/4dbc9d8321ad.png)

Paste the code given previously, then click **Next**:

![](images/2a5ea81d61f6.png)

Choose the Azure account with the correct **RBAC** rights:

![](images/dc66bcd4d2d0.png)

Click **Continue** to authorize Azure authentication:

![](images/6edde809c48b.png)

Close the internet browser window:

![](images/a25ecdd198e3.png)

Wait a few minutes while the VMware appliance is enrolled in Azure Migrate:

![](images/b07514cfb7ee.png)

As indicated, recover the **VMware Virtual Disk Development Kit** application from an internet source, copy the folder, then click on **Check**:

![](images/66e2df4ce2d9.png)

So that the VMware appliance can discover the virtual machines running on vCenter, click here to add the credentials:

![](images/a1cc161a27a4.png)

Click here to add information about VMware-hosted VMs to analyze:

![](images/68b653f53810.png)

Verify that validation was successful:

![](images/ecf38b520f76.png)

As we do not need to perform any analysis of particular applications, disable this function:

![](images/73e2729f50b8.png)

Click here to start discovering virtual machines on VMware:

![](images/4106b346b199.png)

But, before returning to Azure, don't forget to fill in and validate the credentials of your Azure Local cluster:

![](images/e3aee091f4d8.png)

The discovery is complete and the results are available on Azure:

![](images/e6200e933908.png)

Return to the Azure portal to refresh your Azure Migrate project page:

![](images/fa03d65c4874.png)

A few refreshes later, VMware servers are starting to appear:

![](images/2c92cf2753be.png)

The VMware configuration is now complete, we will be able to concentrate on the second part of the configuration dedicated to Azure Local.

<a id="Etape-II"></a>
## Step II – Azure On-Premises Configuration:

![](images/2d72753dd775.png)

Still on your Azure Migrate project, click on the **Replicate** button:

![](images/2c92cf2753be.png)

Complete the following information, then click **Continue**:

- Select the type of service: Servers or virtual machines (VM)
- Select the destination: Azure Local
- Select source: VMware vSphere
- For the Azure Migrate appliance: the appliance created on your vCenter

![](images/583de7faee98.png)

Complete your Azure Local cluster information, then click **Next**:

![](images/40c44d86ee12.png)

Provide a name for the Azure Local appliance, generate the key, then copy the key to a notepad:

![](images/4ca1797b50da.png)

Download the **ZIP** file from your Azure Local appliance:

![](images/e87e9bf355bf.png)

Using Hyper-V Manager, create a new VM running Windows Server 2022, with 80 GB (min) of disk storage, 16 GB (min) of memory and 8 vCPUs on one of your Azure Local nodes, then start it:

![](images/2cf05846cdaa.png)

Once authenticated in administrator mode on this Azure Local appliance, copy and paste the downloaded **zip** file.

As an administrator, run the following **PowerShell** script from the extracted files to install the Azure Local appliance:

```
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
.\AzureMigrateInstaller.ps1
```

![](images/2f2de8acce84.png)

Choose option 4:

![](images/5eec06ea579c.png)

Choose option 1:

![](images/fdc5aa74dbb0.png)

Choose option 1:

![](images/faab7473b3bc.png)

Confirm your action with Y:

![](images/84fc923fb2a9.png)

Wait a few minutes for the treatment to end:

![](images/fc1af3157028.png)

Confirm your action with option A:

![](images/485fdfa989a2.png)

Confirm your action with N:

![](images/d6d18d22cf1d.png)

Restart the VM, log in again with the same administrator account, open **Azure Migrate Target Appliance Configuration Manage**r from the desktop shortcut, then paste the previously copied key:

![](images/d21e4f53fe47.png)

Wait a few minutes for the Azure Local appliance to be enrolled in your Azure Migrate project, then authenticate via Azure PowerShell:

![](images/abef33681b1f.png)

After the Azure Local appliance is registered, under **Manage Azure Local cluster information**, select **Add cluster information**, and then click **Configure**:

![](images/1169bd9da6c6.png)

Wait **a few minutes** for the configuration to complete:

![](images/2a8bc8cbcf1a.png)

Return to the Azure Migrate project from the Azure portal, then click here:

![](images/cd031ac9ef76.png)

Notice the Azure Local appliance appears, then click **Next**:

![](images/7bbb14d0a29a.png)

Choose the virtual machine to migrate to your Azure On-Premises cluster, then click **Next**:

![](images/7bb9710eec1a.png)

Set the network and storage configuration for your migrated virtual machine, then click **Next**:

![](images/8470752cee36.png)

Configure the number of vCPUs and RAM, then click **Next**:

![](images/7bb93ff93fa9.png)

Select the disks you want to replicate, then click **Next**:

![](images/ff5bb34ebc4c.png)

In this last tab, make sure all values are correct, then select **Replicate**:

![](images/14710a8d9d3e.png)

Stay on this page until the process is complete **(this may take 5-10 minutes)**. If you leave this page, the replication-related objects will not be fully created, causing replication and, subsequently, migration to fail.

![](images/6f38da830377.png)

The following 2 Azure notifications should then be displayed:

![](images/e227d6411c21.png)

Back on your Azure Migrate project, you can monitor your replication from the following menu:

![](images/ab7f7f499338.png)

A section dedicated to Azure Local is available and displays replications, operations and events, click here for more details on the current replication:

![](images/c71345e90642.png)

The different replication steps follow:

![](images/5fc0cd85ba8c.png)

The progress via a percentage is even visible:

![](images/15156bedc33c.png)

The final data synchronization phase comes next:

![](images/54cb4bee734c.png)

The next step will consist of migrating our VM to Azure Local.

<a id="Etape-III"></a>
## Step III – VMware Migration -> Azure Local:

![](images/a30fba17f9d9.png)

Once replication is complete, the virtual machine replicated to Azure Local can be seen by clicking here:

![](images/346a44b71d63.png)

Then click on the status of the virtual machine indicating that the migration is ready:

![](images/1473a3900257.png)

Trigger the migration to Azure Local by clicking here:

![](images/1ab81ddb31ba.png)

The following Azure notification then appears:

![](images/4809255870a0.png)

The scheduled failover job is visible in the following menu:

![](images/c765e4d43e58.png)

The different stages of migration to Azure Local follow:

![](images/050816757612.png)

Refresh this window several times to see the success of the process:

![](images/8c10454cc07c.png)

Notice the migrated virtual machine appears on the Azure page for your Azure Local cluster, then click on it:

![](images/57dacff4ae03.png)

Copy the private IP address of this new virtual machine created under Azure Local:

![](images/bef3e23b7a4e.png)

<a id="Etape-IV"></a>
## Step IV – Post-migration actions

In my scenario, I used an Azure Virtual Desktop connection hosted on my Azure Local cluster:

![](images/6f51b9304b77.png)

Once on your Azure On-Premises network, open an RDP connection to the IP address of your migrated virtual machine:

![](images/df6ca2889bcf.png)

Enter the local administrator credentials, then click **OK**:

![](images/5fd407b1095f.png)

Note the successful Windows logon on your migrated virtual machine:

![](images/5d358329b2aa.png)

If the migration seems successful, return to your Azure Migrate project to declare the migration to Azure Local as complete:

![](images/f35c53dd48b7.png)

Confirm your choice of stopping replication by clicking on **Yes**:

![](images/8a5618caf688.png)

The following Azure notification then appears:

![](images/f7de91025d28.png)

Acting **Complete Migration** will only clean up the replication by removing the work of removing the protected item – this will not affect your migrated VM.After the migrated resource is deleted, it is also deleted from the Replications view. You will also see the VM migration job disappear from the Replications view:

![](images/8925f0683a04.png)

Return to the virtual machine under Azure Local to finalize the integration of this VM into the Azure Local hypervisor:

![](images/8e9e4bd45ad7.png)

We therefore need to activate guest management for the migrated virtual machine by attaching the ISO to it.

To do this, connect to an Azure On-Premises server, then run the following CLI command in a PowerShell window on the migrated VM for which the guest agent should be enabled:

```
az stack-hci-vm update --name $vmName --resource-group $rgName --enable-vm-config-agent true
```

![](images/01e23c755952.png)

View the agent installer information:

![](images/fc1b2babc5bf.png)

Install the Guest Agent ISO on the migrated VM as follows:

```
$d=Get-Volume -FileSystemLabel mocguestagentprov;$p=Join-Path ($d.DriveLetter+':\') 'install.ps1';powershell $p
```

![](images/cfbc61d0790e.png)

Enable guest management after the guest agent has been installed as follows:

```
az stack-hci-vm update --name $vmName --resource-group $rgName --enable-agent true
```

![](images/737b0257f197.png)

This last step unfortunately did not work for me, as the status of the guest management still indicates:

![](images/8a5d23b69f66.png)

The subject is still under discussion on the forum [Microsoft Tech Community](https://techcommunity.microsoft.com/blog/AzureStackBlog/public-preview-of-azure-migrate-from-vmware-to-azure-stack-hci/4256382/replies/4295482?wt.mc_id=MVP_315088):

![](images/60d39fb405ae.png)

There is no doubt that the problem will be corrected shortly! A troubleshooting page has also been created by Microsoft right [here](https://learn.microsoft.com/fr-fr/azure-stack/hci/migrate/migrate-troubleshoot?wt.mc_id=MVP_315088), as well as a [FAQ](https://learn.microsoft.com/fr-fr/azure-stack/hci/migrate/migrate-faq?wt.mc_id=MVP_315088).

###  Conclusion

By choosing to migrate from VMware to Azure Local, companies are embarking on a strategic transformation that combines flexibility and modernity.

This transition not only consolidates local resources with the power of Azure, but also reduces operational costs and simplifies the management of hybrid infrastructures.