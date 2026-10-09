### What Is an OCI Compute Instance?

An Instance in Oracle Cloud Infrastructure (OCI) is a compute resource that provides CPU, memory, networking, and storage to run applications and workloads.

In simple words:

An OCI instance is a cloud computer that runs inside Oracle Cloud. It can be a Virtual Machine (VM) or a Bare Metal server.

When you create an instance, you typically choose:

* Image: The operating system, such as Oracle Linux, Ubuntu, or Windows.

* Shape: The CPU and memory configuration allocated to the instance.

* VCN/Subnet: The virtual network and subnet where the instance will reside.

* Boot Volume: The disk containing the operating system and files required to start the instance.

* SSH Key: Used to securely authenticate and connect to a Linux instance.

* IP Address: Used for network communication within the private network or, when configured, over the internet.

**Step 1: Navigate to Compute Instances**

Open the OCI Console navigation menu and select Compute. Under the Compute section, click Instances to access the compute instance management page.

<img width="1535" height="511" alt="1" src="https://github.com/user-attachments/assets/3704bb0f-d1e2-4d30-877b-e31a837f17cf" />


**Step 2: Select the Target Compartment**

On the Instances page, open the compartment filter and select flipkart_compute under the flipkart_comp compartment.

This ensures that the compute instance is created and managed within the intended compartment.

<img width="1535" height="728" alt="2" src="https://github.com/user-attachments/assets/1741dff4-7de3-450f-8807-abb082e9ceab" />


**Step 3: Initiate Instance Creation**

After selecting the flipkart_compute compartment, click Create instance to open the instance configuration wizard.

The Instances page currently displays no existing instances in the selected compartment.
<img width="1534" height="734" alt="3" src="https://github.com/user-attachments/assets/d812b9f9-99d6-46a8-bc81-5ea6f7aefe1e" />



**Step 4: Configure Basic Information and Placement**

Under Basic information, configure the following details:

Name: instance-20261007-2302

Compartment: flipkart_compute

Availability Domain: AD 1 (Xgbj:AP-MUMBAI-1-AD-1)

The availability domain determines the physical data center location within the selected OCI region where the instance will be hosted.


<img width="1531" height="511" alt="4" src="https://github.com/user-attachments/assets/b6a4ce04-71f7-4519-9f76-ca013ca19d91" />

**Step 5: Configure Advanced Placement Options**

Expand Advanced options and review the capacity type and fault domain settings.

Capacity type: On-demand capacity

Fault domain: FAULT-DOMAIN-1

Cluster placement group: Disabled

On-demand capacity provisions the instance using available shared-host resources. The fault domain setting identifies the fault domain in which the instance will be placed.

<img width="1534" height="709" alt="5" src="https://github.com/user-attachments/assets/b9db8a3f-2193-4a81-8f56-abcbc23bc5fb" />


**Step 6: Select the Operating System Image**

In the Image and shape section, click Change image.

Select Oracle Linux as the operating system family and choose flipkart_compute as the image compartment.

The image selection determines the operating system installed on the instance.

<img width="1531" height="731" alt="6" src="https://github.com/user-attachments/assets/c614c195-f235-4cd7-bc3e-70b4bc7942e8" />


**Step 7: Select the Oracle Linux Image Version**

From the available image list, select Oracle Linux 9.

The selected image is published by Oracle and is displayed as free in the image selection list.

Click Select image to confirm the operating system image.


<img width="1534" height="733" alt="7" src="https://github.com/user-attachments/assets/54f88c3f-45b1-4665-a48e-74e2abc57044" />

**Step 8: Select the Compute Shape**

Click Change shape and select the Virtual machine instance type.

Under Shape series, select AMD and choose VM.Standard.E5.Flex.

The selected shape is a flexible virtual machine shape that allows the compute resources to be configured according to the workload requirements.

<img width="1530" height="727" alt="8" src="https://github.com/user-attachments/assets/83ab9db7-f692-473c-850c-7860f946fde9" />


**Step 9: Configure OCPU and Memory**

Configure the selected flexible shape with the following resources:

Shape: VM.Standard.E5.Flex

OCPUs: 2

Memory: 12 GB

Network bandwidth: 2 Gbps

Maximum VNICs: 2

The screenshot shows burstable performance disabled.

Click Select shape to confirm the compute configuration.

<img width="1526" height="736" alt="9" src="https://github.com/user-attachments/assets/582c1885-31e9-4e22-a9c4-bb8d22a0be3e" />


**Step 10: Continue to the Security Section**

Verify that the selected shape is displayed in the Basic information summary.

The configuration summary shows VM.Standard.E5.Flex, 2 OCPUs, 12 GB memory, and 2 Gbps network bandwidth.

Click Next to proceed to the Security section.


<img width="1526" height="732" alt="10" src="https://github.com/user-attachments/assets/33ede218-f091-4bae-a070-f99e77fcf0ad" />

**Step 11: Configure Security Settings**

Review the security options available for the instance.

The following settings are visible in the screenshot:

Shielded instance: Disabled

Confidential computing: Disabled

These options provide additional security capabilities when enabled and supported by the selected configuration.

Click Next to continue to Networking.


<img width="1529" height="729" alt="11" src="https://github.com/user-attachments/assets/ebe0da05-38ca-4f85-b0ad-b3b74129fdae" />

**Step 12: Configure the Primary VNIC and Network**

Under Networking, configure the primary Virtual Network Interface Card (VNIC).

Select the existing virtual cloud network with the following settings:

VNIC name: Not specified

VCN compartment: flipkart_network

Virtual Cloud Network: flipkart_vcn

Subnet compartment: flipkart_network

Subnet: public subnet-flipkart_vcn (regional)

The VNIC connects the compute instance to the selected VCN and subnet.


<img width="1530" height="732" alt="12" src="https://github.com/user-attachments/assets/6bc6b9f0-1390-4dae-a613-69747fb330de" />



**Step 13: Configure IP Address Assignment**

Review the IP address assignment settings.

Subnet IPv4 prefix: 10.0.0.0/24

Private IPv4 address: Automatically assign private IPv4 address

Public IPv4 address: Automatically assign public IPv4 address enabled

IPv6 address assignment: Disabled

OCI automatically assigns an available private IP address from the selected subnet. The enabled public IPv4 option requests a public IP address for external connectivity, subject to the network configuration.


<img width="1534" height="734" alt="13" src="https://github.com/user-attachments/assets/3473b90b-33db-4c8f-8ab5-f36e80c46f02" />

**Step 14: Generate and Download SSH Keys**

Under Add SSH keys, select Generate a key pair for me.

Download both files:

Private key: Used to authenticate the SSH connection from your client.

Public key: The corresponding public key used for authentication.

Store the private key securely. OCI indicates that it will not be shown again after leaving this configuration step.

Click Next to proceed to Storage.

<img width="1534" height="705" alt="14" src="https://github.com/user-attachments/assets/c6d53f9e-021a-49cb-ad5a-32afc4cef273" />


**Step 15: Review Boot Volume and Block Volume Settings**

Under Storage, review the boot volume configuration.

The screenshot shows:

Custom boot volume size: Disabled

In-transit encryption: Enabled

Customer-managed encryption key: Disabled

Additional block volumes: None attached

The default boot volume size shown is 46.6 GB. The boot volume contains the operating system and files required to start the instance.

Click Next to proceed to Review.

<img width="1528" height="734" alt="15" src="https://github.com/user-attachments/assets/682e5b47-71fd-44e2-a602-e18eac6d044c" />


**Step 16: Review Configuration and Create the Instance**

Review the configuration summary before creating the instance.

The Storage summary confirms that in-transit encryption is enabled and no additional block volumes are attached.

After confirming the settings, click Create to submit the request and start provisioning the compute instance.

<img width="1534" height="733" alt="16" src="https://github.com/user-attachments/assets/866bc57e-f1df-47a0-b66f-69ff855b55a1" />


**Step 17: Verify Successful Instance Creation**

After provisioning, open the instance's Work requests tab.


<img width="1534" height="478" alt="17" src="https://github.com/user-attachments/assets/0b33eab7-bfcb-4cb9-9bc0-22239e627102" />


