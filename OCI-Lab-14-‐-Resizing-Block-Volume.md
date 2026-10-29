Step 1 – Navigate to Block Volumes

Login to the OCI Console.

Navigate to Storage → Block Storage → Block Volumes.

Select the required compartment.

Click on the Block Volume named hubc_bv.

<img width="1242" height="720" alt="1" src="https://github.com/user-attachments/assets/931e71f8-b80d-4b8a-83a9-7bf1988f2774" />




Step 2 – Edit Block Volume Capacity

On the Block Volume details page, click Edit.

Navigate to the Volume Size and Performance section.

Change the volume size from 50 GB to 60 GB.

Keep the performance setting as Balanced.

Click Update.

<img width="1239" height="712" alt="2" src="https://github.com/user-attachments/assets/222602fa-16cd-4d85-8110-d21369ef81ef" />


Step 3 – Copy Rescan Commands

After clicking Update, OCI displays a notification containing the rescan commands.

Review the Resize Block Volume notification.

Copy the applicable rescan commands.

Keep the commands available for execution in the PuTTY terminal.

<img width="451" height="269" alt="3" src="https://github.com/user-attachments/assets/800d06a7-5eb4-4986-8160-fa1b2c46b9ee" />

Step 4 – Verify Block Volume Size Using lsblk

After the volume expansion, login to the Linux instance using PuTTY.

Run the following command:

lsblk

<img width="604" height="251" alt="1" src="https://github.com/user-attachments/assets/5ff9bad5-1242-4e6c-9cf6-c6c6c766c520" />


The output shows that the Block Volume /dev/sdb has increased to 60 GB.

However, the partition /dev/sdb1 is still 50 GB.

The Logical Volume vg_u01-lv_u01 is also still 50 GB.

This means that the additional 10 GB is available at the disk level but has not yet been allocated to the partition and LVM.

Step 5 – Verify the Physical Disk Size

To verify the size of the Block Volume directly, run:

lsblk -ap /dev/sdb | head -2

<img width="651" height="47" alt="2" src="https://github.com/user-attachments/assets/50521563-fe4c-47f0-8633-d14cd2ce32f3" />


Step 6 – Verify Filesystem Capacity Using df -h

Run the following command:

df -h

<img width="626" height="212" alt="3" src="https://github.com/user-attachments/assets/d8e49e38-8891-4af9-b068-2ad95856db6d" />

Step 7 – Check the Existing Partition Size

After verifying that the OCI Block Volume has been expanded, we need to check the current partition size.

Command

sudo parted /dev/sdb print

<img width="558" height="154" alt="4" src="https://github.com/user-attachments/assets/f18da196-912e-4f29-8d5f-740a4575152b" />

Step 8 – Extend the Partition Using growpart

To extend the existing partition and utilize the available disk space, execute the following command.

Command

sudo growpart /dev/sdb 1

<img width="751" height="91" alt="5" src="https://github.com/user-attachments/assets/cba7244c-7bab-4596-afec-e509ed6c7148" />


Step 9 – Verify the Partition Expansion

After executing growpart, we need to verify whether the partition has been successfully expanded.

Command

sudo parted /dev/sdb print

<img width="558" height="148" alt="6" src="https://github.com/user-attachments/assets/6f24e77c-08d7-44c1-804f-a65bb56741a3" />

