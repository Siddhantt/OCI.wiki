## Bucket Creation
### Step 1: Navigate to Object Storage

1. Log in to the OCI Console.
2. Open the navigation menu.
3. Select **Storage**.
4. Under Object Storage & Archive Storage, select **Buckets**.

<img width="761" height="541" alt="1" src="https://github.com/user-attachments/assets/540ae8b2-f2ef-4164-9041-8ce420fa8325" />


### Step 2: Select the Compartment

1. Navigate to the Buckets page.
2. Select the appropriate compartment from the compartment filter.
3. Select `hub_compute_storage_compartment`.
4. Click **Create bucket**.
<img width="762" height="730" alt="2" src="https://github.com/user-attachments/assets/8c432136-28d0-4728-bb10-584e85fd13d6" />


### Step 3: Configure Bucket Name

Enter the bucket name:

`bucket-20261119-1944`

<img width="638" height="41" alt="3" src="https://github.com/user-attachments/assets/f6867bb4-d509-4d5d-9fec-d25ff91d242c" />



### Step 4: Configure Bucket Scope

OCI provides two bucket scope options:

**1. Namespace**

- The bucket name must be unique within the Object Storage namespace.
- Other tenancies can have buckets with the same name in their own namespaces.

**2. Region**

- The bucket name must be unique across the entire region.
- No other tenancy can have a bucket with the same name in that region.


**Selection:** Namespace

<img width="642" height="178" alt="4" src="https://github.com/user-attachments/assets/a4f3b7fd-493a-411c-aec5-28692aeba659" />

### Step 5: Configure Default Storage Tier

OCI provides two storage tiers:

**1. Standard**

- Designed for frequently accessed data.
- Suitable for application files, documents, and frequently used backups.

**2. Archive**

- Designed for data that is rarely accessed.
- Suitable for long-term retention and archival data.
- Data retrieval requires restoring archived objects.

**Selection:** Standard

<img width="641" height="155" alt="5" src="https://github.com/user-attachments/assets/4824dbf4-0bf1-431a-a07a-cc615abcd699" />



### Step 6: Enable Auto-Tiering

Auto-Tiering automatically moves eligible objects that are infrequently accessed from the Standard storage tier to a less expensive storage tier.

**Configuration:** Enabled

<img width="637" height="66" alt="6" src="https://github.com/user-attachments/assets/67b1c286-c106-4730-8e96-ce3887c400c2" />



### Step 7: Enable Object Versioning

Object Versioning maintains multiple versions of an object within a bucket.

**Configuration:** Enabled

<img width="757" height="72" alt="10" src="https://github.com/user-attachments/assets/3bd76a1f-e276-408d-92fb-786abc6f0ca6" />


### Step 8: Create the Bucket

1. Review all the configured settings.
2. Review the remaining configuration options.
3. Keep the default settings where no additional configuration is required.
4. Click **Create**.
<img width="230" height="45" alt="create button" src="https://github.com/user-attachments/assets/18e13f1c-9a60-45bb-86bd-e124ec61417e" />


After successful creation, the bucket will appear in the OCI Object Storage Buckets list.

## Uploading Objects
### Step 1: Open the Created Bucket

1. Navigate to **Storage → Buckets**.
2. Select the previously created bucket:
   
   `bucket-20261119-1944`

3. Open the **Objects** tab.
4. Click **Upload objects**.

<img width="759" height="734" alt="12" src="https://github.com/user-attachments/assets/8155840a-18ed-4741-ab5f-61f7449d792c" />

### Step 2: Configure Object Name Prefix

In the Upload Objects window, enter the Object Name Prefix:

`backup_images`

The Object Name Prefix helps organize uploaded objects by adding a common prefix to their object names.

For this lab, the prefix is:

`backup_images`

<img width="741" height="235" alt="13" src="https://github.com/user-attachments/assets/693fca04-20bc-4ba1-a821-34b704120a96" />



### Step 3: Select Files from Your Computer

1. Under the **Select files** section, click **Drop a file or select one**.
2. Browse your local computer.
3. Select the file you want to upload.

**File selected:** `final.png`

**File size:** 164.5 KiB

The selected file will appear under the File Upload section.



### Step 4: Configure Storage Tier

Select the storage tier for the uploaded object.

OCI provides the following storage tiers:

**1. Standard**
- Suitable for frequently accessed objects.
- Provides immediate access to stored data.

**2. Infrequent Access**
- Suitable for data accessed less frequently.
- Offers lower storage costs with additional retrieval costs.

**3. Archive**
- Suitable for rarely accessed data.
- Requires restoring archived objects before accessing them.

**Selection:** Standard

<img width="641" height="158" alt="14" src="https://github.com/user-attachments/assets/6d9f1394-6497-47e6-8e17-8f961ff9301e" />


### Step 5: Review Upload Configuration

1. Click **Next**.
2. Review the selected file and upload configuration.
3. Verify the following details:

| Configuration | Value |
|---|---|
| File Name | final.png |
| File Size | 164.46 KiB |
| Storage Tier | Standard |
| Additional Checksum | None |
| Object Name Prefix | backup_images |

4. Verify that the selected file is correct.
5. Click **Upload objects**.

<img width="761" height="704" alt="18" src="https://github.com/user-attachments/assets/dabf1ef7-6540-495c-8610-9318c4a0db24" />

### Step 6: Upload Object

OCI will start uploading the selected file to Object Storage.

Wait until the upload progress reaches 100%.

**Upload Status:** Done

The file `final.png` has been successfully uploaded to the Object Storage bucket.

<img width="762" height="732" alt="19" src="https://github.com/user-attachments/assets/70565833-bbeb-41a9-a914-ee74d6d18b4f" />


### Step 7: Verify Uploaded Object

1. Close the upload window.
2. Navigate back to the bucket's **Objects** tab.
3. Check the uploaded object in the object listing.
4. Verify its name, size, and storage tier.

The uploaded object should now be available inside the bucket.

## Pre-Authenticated-Request

### Step 1: Navigate to Pre-Authenticated Requests

1. Log in to the OCI Console.
2. Navigate to **Storage → Buckets**.
3. Open the previously created bucket:

   `bucket-20261119-1944`

4. Select the **Management** tab.
5. Locate the **Pre-Authenticated Requests** section.
6. Click **Create pre-authenticated request**.

<img width="758" height="482" alt="20" src="https://github.com/user-attachments/assets/f0ecc72b-03c7-45b1-ac0c-3d76d05df021" />


### Step 2: Enter Request Name

Enter the name of the Pre-Authenticated Request:

`par-sample-bucket`

The name helps identify and manage the created request.

<img width="608" height="138" alt="image" src="https://github.com/user-attachments/assets/9d904ccc-ad9e-4abd-95bf-83b1dc5b21d2" />

### Step 3: Select Pre-Authenticated Request Target

OCI provides three target options:

**1. Bucket**
- Creates a PAR that applies to all objects in the bucket.
- Provides access to objects within the selected bucket.

**2. Object**
- Creates a PAR that applies to a specific object.
- Provides access to an individual object.

**3. Objects with Prefix**
- Creates a PAR that applies to all objects with a specific prefix.
- Useful for sharing a group of related objects.

**Selection:** Object

<img width="594" height="126" alt="image" src="https://github.com/user-attachments/assets/e64e4aa8-80df-4dd0-af1a-40e75eb13cf2" />


### Step 4: Configure Object Name

Since the selected target is Object, enter the object name:

`example_compute_storage`

This specifies the individual object for which the PAR will be generated.

<img width="585" height="47" alt="image" src="https://github.com/user-attachments/assets/1625ef08-3b3c-41c4-8c69-7dd6d3878804" />


### Step 5: Configure Access Type

OCI provides three access types:

**1. Permit object reads**
- Allows users to read or download the specified object.
- Does not allow users to modify the object.

**2. Permit object writes**
- Allows users to upload or modify objects, subject to the selected target and operation.

**3. Permit object reads and writes**
- Allows both reading and writing operations.

**Selection:** Permit object reads

This allows users to access the specified object without providing write permissions.

<img width="555" height="81" alt="image" src="https://github.com/user-attachments/assets/73e5cd56-8e13-42fe-8591-dad0b64ed9eb" />


### Step 6: Configure Expiration Date and Time

Set the expiration date and time for the Pre-Authenticated Request.

**Expiration Date:** 11/26/2026

**Expiration Time:** 15:00 UTC

The PAR remains valid until its configured expiration, unless revoked earlier.

<img width="584" height="87" alt="image" src="https://github.com/user-attachments/assets/1c47eca2-a632-4192-9196-a304627a596e" />

### Step 7: Create Pre-Authenticated Request

1. Review the configured details.
2. Verify the request name.
3. Verify the selected object.
4. Verify the access type.
5. Verify the expiration date and time.
6. Click **Create pre-authenticated request**.

<img width="602" height="102" alt="image" src="https://github.com/user-attachments/assets/fd102790-6b0c-49cf-99f1-9046158c2b3a" />

### Retrieve the Pre-Authenticated Request URL

After successful creation, OCI displays the Pre-Authenticated Request Details page.

<img width="610" height="683" alt="22" src="https://github.com/user-attachments/assets/c6c269ee-eda9-4e97-9b64-b5ee71a0203a" />

## Create Lifecycle Policy Rules

### Step 1: Navigate to Lifecycle Policy Rules

1. Log in to the OCI Console.
2. Navigate to **Storage → Buckets**.
3. Open the bucket:

   `bucket-20261119-1944`

4. Select the **Policies** tab.
5. Locate the **Lifecycle policy rules** section.
6. Click **Create rule**.

<img width="757" height="584" alt="23" src="https://github.com/user-attachments/assets/d8cfde19-5a16-4251-8447-d5d508505a74" />

### Step 2: Configure Rule Name

Enter the lifecycle rule name:

`lifecycle-rule-sample-bucket`

The rule name helps identify and manage the lifecycle policy within the bucket.

<img width="605" height="148" alt="image" src="https://github.com/user-attachments/assets/dbe2a531-c757-413f-9f2a-f3879e5968fa" />


### Step 3: Select the Target

**Selection:** Latest Version of Objects

<img width="598" height="168" alt="image" src="https://github.com/user-attachments/assets/e32dd020-d6fd-413b-970c-f1f82a1e5af7" />

### Step 4: Configure Lifecycle Action

Select the lifecycle action:

`Move to archive`

This action automatically moves eligible objects to the Archive storage tier based on the configured rule.

<img width="591" height="52" alt="image" src="https://github.com/user-attachments/assets/113b26ef-ec21-4178-941a-88be7a0e9bb3" />


### Step 5: Configure Number of Days

Enter the number of days:

`30`

This specifies the number of days after which the lifecycle action becomes applicable to eligible objects.

**Configuration:** 30 Days

<img width="582" height="37" alt="image" src="https://github.com/user-attachments/assets/a557618c-d1f7-4e8d-949f-1531d3fabce3" />


### Step 6: Create Lifecycle Rule

1. Review the configured rule name.
2. Verify the selected target.
3. Verify the lifecycle action.
4. Verify the number of days.
5. Click **Create rule**.

After successful creation, the lifecycle rule should appear in the Lifecycle Policy Rules list.

<img width="602" height="98" alt="image" src="https://github.com/user-attachments/assets/2f21a26e-956a-482b-8f39-5313707b887f" />

## Create Retention Rules

### Step 1: Important: Suspend Object Versioning

Before creating a retention rule, check whether Object Versioning is enabled.

**Note:** If a bucket has Object Versioning enabled (`BucketVersioningEnabled`), you cannot create a retention rule.

To suspend Object Versioning:

1. Navigate to **Storage → Buckets**.
2. Open the bucket:

   `bucket-20261119-1944`

3. Navigate to the **Details** tab.
4. Scroll down to the **Features** section.
5. Locate **Object Versioning**.
6. Click **Suspend**.

After suspending Object Versioning, you can proceed with creating the retention rule.

**Note:** If required, Object Versioning can be re-enabled from the same location.

<img width="751" height="691" alt="27" src="https://github.com/user-attachments/assets/4add3046-82de-4d9a-97e5-76c7ad1f12ce" />


### Step 2: Navigate to Retention Rules

1. Log in to the OCI Console.
2. Navigate to **Storage → Buckets**.
3. Open the bucket:

   `bucket-20261119-1944`

4. Navigate to the **Retention Rules** section.
5. Click **Create rule**.

<img width="741" height="329" alt="25" src="https://github.com/user-attachments/assets/1d56f169-4411-478a-951c-b5fc6ecbc6d2" />

### Step 3: Configure Rule Name

Enter the retention rule name:

`retention-rule-sample`

The rule name helps identify and manage the retention rule within the bucket.

<img width="582" height="53" alt="image" src="https://github.com/user-attachments/assets/d45a262b-886e-4049-9068-b14cc7fbba37" />


### Step 4: Select Retention Rule Type

**Selection:** Time-bound

<img width="597" height="116" alt="image" src="https://github.com/user-attachments/assets/8f3c93e5-9327-4f7b-8fb4-58d1bfcba138" />


### Step 5: Configure Retention Duration

Configure the retention duration by specifying the time amount and time unit.

**Retention Time Amount:**

`1`

**Retention Time Unit:**

`Days`

**Configured Retention Duration:** 1 Day

<img width="581" height="97" alt="image" src="https://github.com/user-attachments/assets/c24c95e3-cfc7-4684-9bbf-03e2c9eecfee" />


### Step 6: Create Retention Rule

1. Review the retention rule name.
2. Verify the retention rule type.
3. Verify the retention duration.
4. Review the Retention Rule Lock setting.
5. Click **Create rule**.

After successful creation, the retention rule should appear in the Retention Rules section.

<img width="605" height="81" alt="image" src="https://github.com/user-attachments/assets/7512d1bc-7735-4547-bfe6-c5071f610ef3" />
