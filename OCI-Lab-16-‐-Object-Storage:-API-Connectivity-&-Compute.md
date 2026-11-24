## 1. Create Directory and Sample File

Connect to the OCI Compute instance through SSH.

### Step 1: Create a directory

```bash
mkdir scripts
```

### Step 2: Verify directory creation

```bash
ls -lrth
```

### Step 3: Navigate into the directory

```bash
cd scripts
```

### Step 4: Create a sample file

```bash
touch random.txt
```

### Step 5: Verify file creation

```bash
ls -lrth
```

### Step 6: Return to the home directory

```bash
cd
```

<img width="506" height="152" alt="image" src="https://github.com/user-attachments/assets/a0f8228a-1f3d-478c-94e5-454433ffb1ee" />


## 2. Create TAR Archive

### Step 1: Create an archive of the scripts directory

```bash
tar -cvf scripts24112026.tar scripts
```


### Step 2: Verify archive creation

```bash
ls -lrth
```

The following items should be visible:

- scripts/
- scripts24112026.tar

<img width="497" height="142" alt="image" src="https://github.com/user-attachments/assets/78464e79-50a6-45b2-8166-e2cbfb1003b3" />


## 3. Install Python 3

Python is required for OCI CLI installation.

### Step 1: Install Python

```bash
sudo dnf install python3
```

Confirm installation when prompted:

```text
Is this ok [y/N]: y
```

### Step 2: Verify Python installation

```bash
python3 --version
```
<img width="1535" height="817" alt="2" src="https://github.com/user-attachments/assets/e88e242c-3a63-4fee-9d6c-892682495a19" />
<img width="1535" height="439" alt="3" src="https://github.com/user-attachments/assets/ed1d4e1f-9d4c-4c4f-84f3-39c240b53f97" />

## 4. Install Python PIP

PIP is the Python package installer.

### Step 1: Install PIP

```bash
sudo dnf install python3-pip
```

Confirm installation:

```text
Is this ok [y/N]: y
```

<img width="1535" height="565" alt="4" src="https://github.com/user-attachments/assets/1d95ad20-ecc7-4b17-8a2c-53553d0aab53" />

## 5. Install OCI CLI

OCI CLI allows interaction with OCI services through terminal commands.

### Step 1: Install or upgrade OCI CLI

```bash
python3 -m pip install oci-cli --upgrade
```

Wait for the installation to complete.

### Step 2: Verify OCI CLI installation

```bash
oci --version
```
<img width="1535" height="817" alt="5" src="https://github.com/user-attachments/assets/065070f3-03b6-46da-9213-e4197701189c" />
<img width="1535" height="814" alt="6" src="https://github.com/user-attachments/assets/8523c8b1-6ea1-4a82-9615-dc61a2795668" />
<img width="1535" height="225" alt="7" src="https://github.com/user-attachments/assets/00b5c22e-d8f2-42dd-adb4-ef50de70f2a6" />

## 6. Configure OCI CLI

### Step 1: Start configuration

```bash
oci setup config
```

Since the configuration file does not exist, the CLI prompts to create a new configuration file.

Enter:

```text
y
```

If browser-based configuration is unavailable, continue with browserless configuration.

### Step 2: Enter configuration details

### Step 3: Generate API signing key pair

When prompted:

```text
Do you want to generate a new API Signing RSA key pair?
```

Enter:

```text
Y
```

The configuration wizard generates:

- oci_api_key.pem – Private key.
- oci_api_key_public.pem – Public key.

The configuration file is also created.

### Step 4: Verify generated files

```bash
cd /home/opc/.oci
ls -lrth
```

Expected files:

```text
oci_api_key.pem
oci_api_key_public.pem
config
```

### Step 5: View configuration

```bash
cat config
```

The configuration file contains:

- User OCID.
- Tenancy OCID.
- API key fingerprint.
- Region.
- Private key file path.

## 7. Register API Public Key in OCI Console

The generated public key must be registered with the OCI user.

### Step 1: Navigate to Identity

Open OCI Console.

Navigate to:

Identity & Security → Identity → Domains → Default

### Step 2: Open the user account

Under User management, select your OCI user.

### Step 3: Navigate to API Keys

Click the API Keys tab.

### Step 4: Add API Key

Click Add API Key.

### Step 5: Select public key option

Choose:

Paste a public key

### Step 6: Copy the public key

On the Compute instance, execute:

```bash
cat oci_api_key_public.pem
```

Copy the entire public key, including:

```text
-----BEGIN PUBLIC KEY-----
```

and

```text
-----END PUBLIC KEY-----
```

Paste the key into the OCI Console.

Click Add.

### Step 7: Verify registration

OCI displays the configuration file preview containing the API key fingerprint.

A success notification confirms that the API key has been registered.

## 8. Update OCI CLI Configuration

### Step 1: Navigate to OCI configuration directory

```bash
cd /home/opc/.oci
```

### Step 2: Open configuration file

```bash
vi config
```

Verify the configuration structure:

```ini
[DEFAULT]
user=<USER_OCID>
fingerprint=<API_KEY_FINGERPRINT>
tenancy=<TENANCY_OCID>
region=ap-mumbai-1
key_file=/home/opc/.oci/oci_api_key.pem
```


## 9. Upload TAR Archive to Object Storage

Once OCI CLI authentication is configured, upload the archive to the Object Storage bucket.

### Step 1: Execute upload command

```bash
oci os object put -bn bucket-20261119-1944 --file scripts24112026.tar
```

### Step 2: Verify upload response

After successful execution, OCI CLI displays:

- Upload progress.
- ETag.
- Last modified timestamp.
- Content MD5.

The upload operation completes successfully.

## 12. Verify Object in OCI Console

### Step 1: Navigate to Object Storage

Open OCI Console.

Navigate to:

Storage → Object Storage & Archive Storage → Buckets

### Step 2: Open the bucket

Select:

```text
bucket-20261119-1944
```

### Step 3: Navigate to Objects

Open the Objects tab.

### Step 4: Verify uploaded object

Locate:

```text
scripts24112026.tar
```

The object should appear in the bucket listing.

This confirms successful upload from the OCI Compute instance to Object Storage.
