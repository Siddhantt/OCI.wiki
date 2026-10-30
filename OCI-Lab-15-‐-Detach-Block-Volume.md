# Step 1: Check and Unmount the Block Volume

Before starting the detachment process, check the current disk and filesystem information. This helps identify the attached volume and verify its mount status.

## 1.1 Check Disk Information

Run the following commands in PuTTY:

lsblk
df -h
<img width="2035" height="773" alt="image" src="https://github.com/user-attachments/assets/7021ec36-96e5-46f5-98d2-690471259319" />



## 1.2 Unmount the Filesystem

Make sure no running application or process is using the volume.

Execute the following commands :

sudo umount /u01

<img width="2098" height="750" alt="image" src="https://github.com/user-attachments/assets/9489ad9d-496c-4fdf-b3d1-11f380573ba5" />



## 1.3 Verify the Filesystem Is Unmounted

Execute the following commands again:

lsblk
df -h

<img width="2035" height="773" alt="image" src="https://github.com/user-attachments/assets/46a2fb76-a23d-43cf-a1c2-6bec81c61a93" />






# Step 2: Update the /etc/fstab File


## 2.1 Open the Configuration File

Run:

sudo vi /etc/fstab

Locate the entry corresponding to the Block Volume mounted at /u01.

<img width="1690" height="931" alt="image" src="https://github.com/user-attachments/assets/53db1dd3-bfac-4d86-87c3-396e411c53c6" />



## 2.2 Comment Out the Volume Entry

Comment out the specific entry by adding # at the beginning of the line.

<img width="1705" height="922" alt="image" src="https://github.com/user-attachments/assets/bd866c2c-18db-4441-b49a-d7c74eb37f8a" />


# Step 3: Disconnect the iSCSI Session

After unmounting the filesystem and updating /etc/fstab, disconnect the volume's iSCSI session.

<img width="1390" height="311" alt="image" src="https://github.com/user-attachments/assets/3672dd6d-9b30-41cb-8f20-d3962e4234f2" />



# Step 4: Verify the iSCSI Disconnection

After executing the iSCSI Disconnect commands, verify that the Block Volume is no longer connected to the instance.


Run:

lsblk

Review the output and confirm that the disconnected Block Volume is no longer presented to the instance.

<img width="2035" height="773" alt="image" src="https://github.com/user-attachments/assets/4aed243b-6227-489d-9eda-d6fde3c52a33" />


# Step 5: Detach the Block Volume Through the OCI Console

Once the Linux-side cleanup is complete, perform the final detachment operation through the OCI Console.

## 5.1 Navigate to the Compute Instance

Log in to the OCI Console.

Open the Navigation Menu.

Select Compute.

Select Instances.

Select the instance hub_server1.

Navigate to the Storage section.

Navigation:

Navigation Menu → Compute → Instances → hub_server1 → Storage





## 5.2 Detach the Block Volume

Under the Attached block volumes section:

Identify the Block Volume that you want to detach.

Click the three-dot menu associated with that volume.

Select Detach.

Review the selected volume carefully.

Confirm the detachment operation.

Wait for the detachment process to complete.

Important: Make sure you select the correct Block Volume before confirming the operation.




## 5.3 Verify the Detachment

After the detachment process completes:

Return to the instance's Storage section.

Confirm that the Block Volume is no longer listed under Attached block volumes.

Open the Navigation Menu.

Select Storage → Block Volumes.

Locate the detached Block Volume.

Navigation:

Navigation Menu → Storage → Block Volumes

The Block Volume should remain available in OCI as a detached volume unless it is separately deleted.



