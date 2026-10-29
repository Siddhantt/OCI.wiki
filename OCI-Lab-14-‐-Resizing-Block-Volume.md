# Step 1 – Navigate to Block Volumes

Login to the OCI Console.

Navigate to Storage → Block Storage → Block Volumes.

Select the required compartment.

Click on the Block Volume named hubc_bv.

<img width="1242" height="720" alt="1" src="https://github.com/user-attachments/assets/931e71f8-b80d-4b8a-83a9-7bf1988f2774" />




# Step 2 – Edit Block Volume Capacity

On the Block Volume details page, click Edit.

Navigate to the Volume Size and Performance section.

Change the volume size from 50 GB to 60 GB.

Keep the performance setting as Balanced.

Click Update.

<img width="1239" height="712" alt="2" src="https://github.com/user-attachments/assets/222602fa-16cd-4d85-8110-d21369ef81ef" />


# Step 3 – Copy Rescan Commands

After clicking Update, OCI displays a notification containing the rescan commands.

Review the Resize Block Volume notification.

Copy the applicable rescan commands.

Keep the commands available for execution in the PuTTY terminal.

<img width="451" height="269" alt="3" src="https://github.com/user-attachments/assets/800d06a7-5eb4-4986-8160-fa1b2c46b9ee" />

# Step 4 – Verify Block Volume Size Using lsblk

After the volume expansion, login to the Linux instance using PuTTY.

Run the following command:

lsblk

<img width="604" height="251" alt="1" src="https://github.com/user-attachments/assets/5ff9bad5-1242-4e6c-9cf6-c6c6c766c520" />


The output shows that the Block Volume /dev/sdb has increased to 60 GB.

However, the partition /dev/sdb1 is still 50 GB.

The Logical Volume vg_u01-lv_u01 is also still 50 GB.

This means that the additional 10 GB is available at the disk level but has not yet been allocated to the partition and LVM.

# Step 5 – Verify the Physical Disk Size

To verify the size of the Block Volume directly, run:

lsblk -ap /dev/sdb | head -2

<img width="651" height="47" alt="2" src="https://github.com/user-attachments/assets/50521563-fe4c-47f0-8633-d14cd2ce32f3" />


# Step 6 – Verify Filesystem Capacity Using df -h

Run the following command:

df -h

<img width="626" height="212" alt="3" src="https://github.com/user-attachments/assets/d8e49e38-8891-4af9-b068-2ad95856db6d" />

# Step 7 – Check the Existing Partition Size

After verifying that the OCI Block Volume has been expanded, we need to check the current partition size.

Command

sudo parted /dev/sdb print

<img width="558" height="154" alt="4" src="https://github.com/user-attachments/assets/f18da196-912e-4f29-8d5f-740a4575152b" />

# Step 8 – Extend the Partition Using growpart

To extend the existing partition and utilize the available disk space, execute the following command.

Command

sudo growpart /dev/sdb 1

<img width="751" height="91" alt="5" src="https://github.com/user-attachments/assets/cba7244c-7bab-4596-afec-e509ed6c7148" />


# Step 9 – Verify the Partition Expansion

After executing growpart, we need to verify whether the partition has been successfully expanded.

Command

sudo parted /dev/sdb print

<img width="558" height="148" alt="6" src="https://github.com/user-attachments/assets/6f24e77c-08d7-44c1-804f-a65bb56741a3" />?

# Step 10 – Verify Partition and Logical Volume Size

After expanding the partition, we need to verify whether Linux recognizes the updated partition size and check the current Logical Volume configuration.

Command

lsblk

<img width="494" height="183" alt="7" src="https://github.com/user-attachments/assets/ea04a3e8-2f4b-41f9-8c72-97a0b908bf1b" />

# Step 11 – Display Logical Volume Information

Before extending the Logical Volume, we need to check its current configuration.

Command

sudo lvdisplay -am /dev/mapper/vg_u01-lv_u01

<img width="804" height="414" alt="8" src="https://github.com/user-attachments/assets/8cffc693-ece4-4072-8f44-cebbba7e6945" />

# Step 12 – Resize the Physical Volume

After expanding the partition, we need to update the Physical Volume so that LVM recognizes the additional storage capacity.

Command

sudo pvresize /dev/sdb1

<img width="558" height="60" alt="image" src="https://github.com/user-attachments/assets/5db03331-2323-4e1e-a318-ddcf76eaf452" />

# Step 13 – Verify Physical Volume Information

After resizing the Physical Volume, we need to verify the updated capacity and available Physical Extents.

Command

sudo pvdisplay /dev/sdb1

<img width="523" height="146" alt="image" src="https://github.com/user-attachments/assets/324c6b1e-2941-4809-9709-865d80b8712f" />

# Step 14 – Verify Volume Group Information

After resizing the Physical Volume, we need to verify the Volume Group and check how much additional storage is available.

Command

sudo vgdisplay vg_u01

<img width="744" height="374" alt="10" src="https://github.com/user-attachments/assets/e99fa1e9-5cda-48c1-bcff-07f1903c8703" />

# Step 15 – Verify Filesystem Capacity Before Expansion

Before extending the Logical Volume, we need to check the current filesystem capacity.

Command

df -h

<img width="623" height="234" alt="11" src="https://github.com/user-attachments/assets/8390f9c9-375c-42f7-921a-959e581c2635" />

# Step 16 – Verify Logical Volume Before Expansion

Before extending the Logical Volume, we need to verify its current size and storage mapping.

Command

lsblk

<img width="512" height="162" alt="image" src="https://github.com/user-attachments/assets/2cb59fc2-e346-448c-b368-07991f4e738e" />

# Step 17 – Extend the Logical Volume

Now we need to allocate the available free space from the Volume Group to the Logical Volume.

Command

sudo lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01

<img width="522" height="76" alt="image" src="https://github.com/user-attachments/assets/37f2320f-698c-4df3-8591-496905a576cb" />
<img width="660" height="33" alt="image" src="https://github.com/user-attachments/assets/b359c489-9915-43d7-986a-52463f9080e3" />

# Step 18 – Verify Logical Volume Expansion

After extending the Logical Volume, verify the storage structure.

Command

lsblk

<img width="512" height="137" alt="image" src="https://github.com/user-attachments/assets/41e66b54-8b18-4eb5-8e8b-0ec69c2da7d2" />

# Step 19 – Verify Filesystem Before Resizing

Before resizing the filesystem, check the current filesystem capacity.

Command

df -h

<img width="619" height="208" alt="14" src="https://github.com/user-attachments/assets/48ecd2c3-9131-4855-af9f-26cf3287654e" />

# Step 20 – Resize the Filesystem

To expand the filesystem and utilize the additional Logical Volume capacity, execute the following command.

Command

sudo resize2fs /dev/mapper/vg_u01-lv_u01

<img width="550" height="83" alt="image" src="https://github.com/user-attachments/assets/5f032087-396b-47d3-b03b-0eae087c138f" />

# Step 21 – Verify Final Filesystem Capacity

After resizing the filesystem, verify the updated capacity.

Command

df -h

<img width="541" height="175" alt="image" src="https://github.com/user-attachments/assets/5f78a3b7-ab0a-438d-a496-e29fdbf097ee" />

# Step 22 – Final Storage Verification

To verify the complete storage structure, execute:

Command

lsblk

<img width="557" height="142" alt="image" src="https://github.com/user-attachments/assets/01fb590e-572f-4d5f-8a1e-7d1fa6c9827d" />





