# Step 1: Check and Unmount the Block Volume

Before starting the detachment process, check the current disk and filesystem information. This helps identify the attached volume and verify its mount status.

## 1.1 Check Disk Information

Run the following commands in PuTTY:

lsblk
df -h



Screenshot



## 1.2 Unmount the Filesystem

Make sure no running application or process is using the volume.


sudo umount /u01

If the filesystem is busy, identify the processes using it:

sudo lsof +f -- /u01

Alternatively:

sudo fuser -vm /u01

Stop or safely close any processes using the filesystem before attempting to unmount it again.

## 1.3 Verify the Filesystem Is Unmounted

Execute the following commands again:

lsblk
df -h

Confirm that /u01 is no longer displayed as a mounted filesystem.

Screenshot



# Step 2: Update the /etc/fstab File


## 2.1 Open the Configuration File

Run:

sudo vi /etc/fstab

Locate the entry corresponding to the Block Volume mounted at /u01.


## 2.2 Comment Out the Volume Entry

Comment out the specific entry by adding # at the beginning of the line.


## 2.3 Save the Changes

In the vi editor:

Press Esc.

Type :wq.

Press Enter.

## 2.4 Verify the Configuration

Run:

cat /etc/fstab


Screenshot



# Step 3: Disconnect the iSCSI Session


## 3.1 Disconnect the iSCSI Target


## 3.2 Remove the Saved iSCSI Node Record

Run:

This removes the saved iSCSI node record from the system.

Important: The IQN and IP address shown above are examples. Use the exact Disconnect commands supplied by OCI for your Block Volume.

Screenshot



# Step 4: Verify the iSCSI Disconnection

After executing the iSCSI Disconnect commands, verify that the Block Volume is no longer connected to the instance.

## 4.1 Check Disk Information

Run:

lsblk

Review the output and confirm that the disconnected Block Volume is no longer presented to the instance.

## 4.2 Check Filesystem Mounts

Run:

df -h


## 4.3 Verify iSCSI Sessions

Run:

sudo iscsiadm -m session

If no active sessions are displayed, the instance has no active iSCSI sessions.

If other Block Volumes are connected through iSCSI, their sessions may still appear. Verify that the specific target associated with the volume being detached is no longer active.

Screenshot



# Step 5: Detach the Block Volume Through the OCI Console

Once the Linux-side cleanup is complete, perform the final detachment operation through the OCI Console.

## 5.1 Navigate to the Compute Instance

Log in to the OCI Console.

Open the Navigation Menu.

Select Compute.

Select Instances.

Select the instance hub-server1.

Navigate to the Storage section.

Navigation:

Navigation Menu → Compute → Instances → hub-server1 → Storage

Screenshot



## 5.2 Detach the Block Volume

Under the Attached block volumes section:

Identify the Block Volume that you want to detach.

Click the three-dot menu associated with that volume.

Select Detach.

Review the selected volume carefully.

Confirm the detachment operation.

Wait for the detachment process to complete.

Important: Make sure you select the correct Block Volume before confirming the operation.

Screenshot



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

Screenshot

