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


# Mounting Block Volumes

## 1: Create a new partition
Format the disk with fdisk /dev/sdb command, and type m for help.
<img width="1535" height="155" alt="2 - Copy" src="https://github.com/user-attachments/assets/2a592f2f-81c0-404b-a4eb-751ea4105274" />
<img width="1535" height="654" alt="3" src="https://github.com/user-attachments/assets/7db607b0-0972-41fe-a859-9bc878fdbf3b" />

Type n and hit enter to create new partition then it will ask few values leave all to default and just hit enter finaly you will see a message Created a new partition ... then type w and hit enter.

<img width="1535" height="339" alt="4 - Copy" src="https://github.com/user-attachments/assets/d1f276f8-3b5c-4fc4-9cf7-3bb13eb242bd" />

## 2: Create a Physical Volume (PV)

Create PV using pvcreate /dev/sdb1.

<img width="1535" height="55" alt="4 - Copy (2)" src="https://github.com/user-attachments/assets/caa66fc3-920b-4d22-968d-6061ac0168ca" />

Verify using pvdisplay /dev/sdb1.

<img width="1535" height="205" alt="4" src="https://github.com/user-attachments/assets/be1b9de8-eef3-4d2a-a11d-3ffe86c6dee3" />

## 3: Create a Volume Group (VG)

Create VG using vgcreate vg_u01 /dev/sdb1.

<img width="401" height="50" alt="image" src="https://github.com/user-attachments/assets/e00b2cd3-c6af-4f89-8782-685a6b625067" />

Verify VG creation using vgdisplay vg_u01 which also display number of Physical Extent (PE).

<img width="572" height="180" alt="image" src="https://github.com/user-attachments/assets/cecf9b22-22e4-4731-8701-b08d488daa88" />

## 4: Create a Logical Volume (LV) and map it to our Volume Group (VG) using lvcreate -l 12799 -n lv_u01 vg_u01.

<img width="522" height="40" alt="image" src="https://github.com/user-attachments/assets/b3f657e7-5279-45b5-89ee-180757432057" />

To check the size of created LV run lsblk.

<img width="582" height="141" alt="image" src="https://github.com/user-attachments/assets/8490afdd-0426-403b-9ca4-acbf6bf6ef7e" />


ls -l /dev/mapper/vg_u01-lv_u01 is used to display detailed information about the Logical Volume (LV) device file.

<img width="553" height="33" alt="image" src="https://github.com/user-attachments/assets/537e5ab6-0c05-42ab-a32e-f9e75d17d0e4" />

## 5: Format this LV using a file system.

mkfs.ext4 /dev/mapper/vg_u01-lv_u01

<img width="447" height="112" alt="image" src="https://github.com/user-attachments/assets/ebf32cee-9e81-4470-a3f0-f493b43a9d06" />

## 6: Create a directory and mount the ext4 file system LV.

mkdir /u01
lsblk

<img width="387" height="102" alt="image" src="https://github.com/user-attachments/assets/2008ee5f-8e37-4df5-87cf-fa9342f17283" />

mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
df -h

<img width="407" height="118" alt="image" src="https://github.com/user-attachments/assets/459a7550-38ee-45c2-9363-e5ec64e12cfa" />

# Mounting Block Volumes Permanently

<img width="758" height="67" alt="image" src="https://github.com/user-attachments/assets/9c043e32-e058-4578-87f8-336d789c1d85" />

Use mount -a command (or mount --all) to mount all filesystems defined in the system's filesystem table (/etc/fstab) that are not already mounted. To verify reboot the server and use df -h command and see if the BV is automatically mounted or not.
<img width="1535" height="226" alt="7" src="https://github.com/user-attachments/assets/b5d70d15-42d4-46b5-a6e7-4232057ebece" />



