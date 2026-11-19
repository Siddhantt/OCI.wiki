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