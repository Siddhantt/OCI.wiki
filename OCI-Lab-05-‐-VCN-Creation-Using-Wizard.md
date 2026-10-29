# OCI - How to Create a VCN Using VCN Wizard

## 1. Open the Navigation Menu

1. Log in to the **OCI Console**.
2. Click  the **Hamburger Menu** in the top-left corner.
<img width="1531" height="734" alt="1" src="https://github.com/user-attachments/assets/7004ee1a-168d-4c30-845a-8be653743b88" />


---

## 2. Open Virtual Cloud Networks

1. Under **Networking**, select **Virtual cloud networks**.
2. The **Virtual Cloud Networks** page opens.
3. Click **Actions**.
4. Select **Start VCN Wizard**.

<img width="1534" height="732" alt="2" src="https://github.com/user-attachments/assets/95ae1fe9-31e9-4bd0-b201-95e6534fe0d3" />

<img width="765" height="776" alt="3" src="https://github.com/user-attachments/assets/197febfc-7584-4a20-a4a6-c08060cbc9b5" />

---

## 3. Select VCN Wizard Option

The **Start VCN Wizard** page provides two options:

- **Create VCN with Internet Connectivity**
- **Add Internet Connectivity and Site-to-Site VPN to a VCN**

Select:

**Create VCN with Internet Connectivity**
Then click **Start VCN Wizard**.

<img width="762" height="736" alt="4" src="https://github.com/user-attachments/assets/9e2f1615-2ae4-4e12-8249-abd72a1092b8" />

---

## 4. Configure the VCN

### 4.1 Basic Information

Under **Basic information**, enter:

- **VCN name:** `flipkart_vcn`
- **Compartment:** `flipkart_network`

Under **Configure VCN**:

- **VCN IPv4 CIDR block:** `10.0.0.0/16`
- **Enable IPv6 in this VCN:** Disabled
- **Use DNS hostnames in this VCN:** Enabled
<img width="760" height="494" alt="4 1" src="https://github.com/user-attachments/assets/419275c4-7e3a-4f7b-b670-464175671343" />

---

### 4.2 Configure Subnets

Under **Configure public subnet**:

- **IPv4 CIDR block:** `10.0.0.0/24`

Under **Configure private subnet**:

- **IPv4 CIDR block:** `10.0.1.0/24`

Click **Next**.

<img width="765" height="734" alt="4 2" src="https://github.com/user-attachments/assets/5f46e55d-1a2d-4182-97bb-7d0151eeed17" />

---

### 4.3 Review and Create

The **Review and create** section displays the VCN configuration.

### Oracle VCN

- **Name:** `flipkart_vcn`
- **Compartment:** `flipkart_network`
- **IPv4 CIDR block:** `10.0.0.0/16`
- **DNS label:** `flipkartvcn`
- **DNS domain name:** `flipkartvcn.oraclevcn.com`

Review the configuration and click **Create**.

<img width="764" height="739" alt="4 3" src="https://github.com/user-attachments/assets/0224c52f-d92b-4b28-aa2a-064de91e5325" />
---


### 4.4 VCN Creation

The VCN Wizard creates the following components:

- **Public subnet:** `public subnet-flipkart_vcn`
- **Private subnet:** `private subnet-flipkart_vcn`
- **Internet gateway:** `Internet gateway-flipkart_vcn`
- **NAT gateway:** `NAT gateway-flipkart_vcn`
- **Service gateway:** `Service gateway-flipkart_vcn`
- **Route table for private subnet:** `route table for private subnet-flipkart_vcn`
- **Security list for private subnet:** `security list for private subnet-flipkart_vcn`

It also updates:

- **Default route table for `flipkart_vcn`**
- **Route table for private subnet**
- **Private subnet**

After all operations show **100%** and **Done**, click **View VCN**.

<img width="762" height="730" alt="4 4" src="https://github.com/user-attachments/assets/6995a365-ae17-4977-848f-c415a79d60e2" />

---

## 5. View the Created VCN

The created VCN is displayed as:

**`flipkart_vcn`**

### VCN Information

- **Compartment:** `flipkart_network`
- **Created:** Oct 05, 2026, 17:34:53 UTC
- **IPv4 CIDR Block:** `10.0.0.0/16`
- **IPv6 Prefix:** `—`
- **Oracle-allocated IPv6 Prefix:** `—`
- **BYOIP IPv6 Prefixes:** `—`
- **ULA IPv6 Prefixes:** `—`
- **DNS Resolver:** `flipkart_vcn`
- **Default Route Table:** `default route table for flipkart_vcn`
- **DNS Domain Name:** `flipkartvcn.oraclevcn.com`

<img width="766" height="733" alt="5" src="https://github.com/user-attachments/assets/b10502e4-7b86-419a-89e7-17c08ea368cc" />
