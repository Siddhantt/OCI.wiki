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

Since the configuration file does not exist, the CLI prompts to create a new configuration file.

<img width="934" height="395" alt="8" src="https://github.com/user-attachments/assets/c93d9358-7be7-49fe-ac8a-2cb3f65ce49b" />

Enter:

```text
y
```

### Step 2: Enter configuration details

<img width="816" height="273" alt="image" src="https://github.com/user-attachments/assets/cad98966-ca1e-4e1a-a10a-6d830c2801da" />


### Step 3: Generate API signing key pair

When prompted:

```text
Do you want to generate a new API Signing RSA key pair?
```

Enter:

```text
Y
```
<img width="955" height="295" alt="image" src="https://github.com/user-attachments/assets/4ddd9b3e-0ee0-4a0d-9a33-08845b7a64fa" />


The configuration wizard generates:

- oci_api_key.pem – Private key.
- oci_api_key_public.pem – Public key.

The configuration file is also created.

### Step 4: Verify generated files

```bash
cd /home/opc/.oci
ls -lrth
```
<img width="550" height="73" alt="image" src="https://github.com/user-attachments/assets/361eaec7-a118-4320-983d-c96185843795" />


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
<img width="566" height="90" alt="image" src="https://github.com/user-attachments/assets/ebddeee1-b082-402a-abce-2398993cf476" />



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

<img width="1530" height="419" alt="image" src="https://github.com/user-attachments/assets/6e975130-51c4-4dd7-bb30-01fe254049aa" />


### Step 2: Open the user account

Under User management, select your OCI user.

<img width="1530" height="726" alt="11" src="https://github.com/user-attachments/assets/3fbbdfaf-1528-4fba-82dc-b48a8102fbf6" />

### Step 3: Navigate to API Keys

Click the API Keys tab.

<img width="1045" height="123" alt="image" src="https://github.com/user-attachments/assets/fd53f57a-d8b8-49f5-97d0-e072a2ca0975" />

### Step 4: Add API Key

Click Add API Key.

<img width="1042" height="242" alt="image" src="https://github.com/user-attachments/assets/40b07e58-592f-48ff-ab06-5926c079de2f" />


### Step 5: Select public key option

Choose:

Paste a public key

<img width="468" height="161" alt="image" src="https://github.com/user-attachments/assets/92853c3e-5759-47c3-9071-5c8c510fc53d" />


### Step 6: Copy the public key

On the Compute instance, execute:

```bash
cat oci_api_key_public.pem
```

<img width="919" height="182" alt="10" src="https://github.com/user-attachments/assets/3c68f8a1-c047-4682-8267-79cbe502afb2" />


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

<img width="618" height="596" alt="14" src="https://github.com/user-attachments/assets/03686be0-ab24-403a-9d52-7e943057e882" />


### Step 7: Verify registration

OCI displays the configuration file preview containing the API key fingerprint.

A success notification confirms that the API key has been registered.

<img width="606" height="600" alt="15" src="https://github.com/user-attachments/assets/9cac63d2-8828-4d35-b1e7-d1502bda4f1b" />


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
<img width="1345" height="162" alt="16" src="https://github.com/user-attachments/assets/12d4a178-9c04-4cf4-85c4-aead43b56ab0" />


## 9. Upload TAR Archive to Object Storage

Once OCI CLI authentication is configured, upload the archive to the Object Storage bucket.

### Step 1: Execute upload command

```bash
oci os object put -bn bucket-20261119-1944 --file scripts24112026.tar
```
<img width="839" height="235" alt="17" src="https://github.com/user-attachments/assets/3ac264ea-13ee-4aee-86c7-a2fe8e7a7dd3" />

The upload operation completes successfully.

## 10. Verify Object in OCI Console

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
<img width="758" height="643" alt="18" src="https://github.com/user-attachments/assets/9993092a-64b3-441f-8208-d42d78c3ce95" />

The object should appear in the bucket listing.

This confirms successful upload from the OCI Compute instance to Object Storage.
