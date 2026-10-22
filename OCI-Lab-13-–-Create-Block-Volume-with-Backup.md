# OCI Block Volume Creation and Attachment

## Step 1: Select Block Volumes

Navigate to **Storage → Block Volumes** from the OCI navigation menu.
<img width="760" height="511" alt="2" src="https://github.com/user-attachments/assets/25805f17-046d-48d6-80bd-f71453008ba6" />



## Step 2: Create a Block Volume

Click **Create block volume** on the Block Volumes page.

<img width="766" height="725" alt="3" src="https://github.com/user-attachments/assets/8d034fec-0f3a-4474-b90e-f6814943ed35" />


## Step 3: Enter Volume Details

Enter the volume name and select the compartment.

<img width="758" height="731" alt="4" src="https://github.com/user-attachments/assets/8d26a254-0641-425a-b208-831d767b9207" />


## Step 4: Select Availability Domain

Choose the availability domain.

<img width="762" height="730" alt="5" src="https://github.com/user-attachments/assets/fa5cfa7f-3710-4c69-ac11-d2629a9e6aca" />

## Step 5: Configure Volume Size

Select **Custom** and specify the volume size as **50 GB**.

<img width="756" height="279" alt="6" src="https://github.com/user-attachments/assets/6ded18a3-f2c2-4723-aebb-bfad977f4656" />


## Step 6: Configure Volume Performance

Keep performance-based auto-tuning disabled and select **10 VPUs/GB (Balanced)**. The displayed performance is **3,000 IOPS** and **24 MB/s** throughput.

<img width="1531" height="529" alt="7" src="https://github.com/user-attachments/assets/7d2ed30e-8f22-4004-a703-93788d74c455" />


## Step 7: Configure Backup Policy

Select the required backup policy from the available Oracle-defined policies: **Gold, Silver, or Bronze**. Each policy has its own backup schedule and retention period.

<img width="757" height="728" alt="8" src="https://github.com/user-attachments/assets/067bc416-8d4e-4e06-80ae-78699c0575c7" />

## Step 8: Configure Encryption

Select **Encrypt using Oracle-managed keys** to let Oracle manage the volume's encryption keys.

<img width="757" height="244" alt="8 - Copy" src="https://github.com/user-attachments/assets/147f1dcb-bc11-4269-9393-23344280d04c" />


## Step 9: Create the Block Volume

Click **Create block volume** to create the volume.

<img width="1528" height="51" alt="9" src="https://github.com/user-attachments/assets/4b4188b0-26c3-43c2-b652-0e9b268cb6c0" />


## Step 10: Verify the Block Volume

After creation, the volume appears in the Block Volumes list. Its details page displays the volume status, size, availability domain, and configuration.

<img width="1530" height="653" alt="9 1" src="https://github.com/user-attachments/assets/8840ae4d-7e09-4b12-8bb4-f8cd1669e7eb" />

## Step 11: Check Attached Instances

Open the **Attached instances** tab. Initially, the page displays no attached instances, indicating that the block volume has not yet been attached to a compute instance.

<img width="1530" height="732" alt="9 2" src="https://github.com/user-attachments/assets/c9b75db0-e7b9-4511-a0c4-c065cd0e9919" />


## Step 12: Attach the Block Volume

Click **Attach to instance** to open the attachment configuration form.
Select **iSCSI** as the attachment type and **Read/write** as the access type. 
Choose the  compartment and select the  compute instance.

<img width="1225" height="665" alt="9 3" src="https://github.com/user-attachments/assets/6bf5653b-73fb-4371-a542-bdf12619c683" />

## Step 13: Verify the Attached Block Volume
Review the instance details. 

<img width="1532" height="706" alt="10" src="https://github.com/user-attachments/assets/d9b76eba-59fb-4297-89d6-a4e7398174da" />


# Attach Block Volume to an Instance via PuTTY

## 1: Open PuTTY and check existing volumes in the server using lsblk(list block devices) this displays detailed information about all available storage devices.
<img width="657" height="416" alt="11" src="https://github.com/user-attachments/assets/9939c83c-ab4d-4951-be19-436874c83227" />

## 2: To attach or detach run iSCSI commands in PuTTY terminal and to view iSCSI commands locate the instance in the list of Attached instances for a volume and click on three dots actions menu in the right and click on iSCSI IPv4 commands & information.
<img width="1226" height="687" alt="image" src="https://github.com/user-attachments/assets/26dd683e-beb7-4f6b-87cb-c80c8c0a9eb4" />

## 3: To attach a new block volume to an instance copy iSCSI attach command and paste it into the terminal, then hit enter.
<img width="658" height="414" alt="12" src="https://github.com/user-attachments/assets/bf5e915c-1631-4d15-a864-efb4a1aeb37b" />

## 4: Verify attachment using lsblk command and also run df -h to check if it's mounted and you will see it's not mounted.
<img width="657" height="415" alt="1" src="https://github.com/user-attachments/assets/adc02b58-34e5-45a7-9acd-c9ecfe6060d8" />
<img width="657" height="206" alt="12 1" src="https://github.com/user-attachments/assets/474baf54-950e-4948-882e-08a44293de65" />





