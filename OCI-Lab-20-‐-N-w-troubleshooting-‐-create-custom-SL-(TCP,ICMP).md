# Create Security List

## Objective
To create a custom Security List in Oracle Cloud Infrastructure (OCI) and associate it with a Public Subnet to control inbound (Ingress) and outbound (Egress) network traffic.

## Step 1 – Create Security List

### Navigation
`Navigation Menu → Networking → Virtual Cloud Networks → VCN Name (hub-vcn) → Security → Create Security List`

1. Navigate to the **Security** section of the `hub-vcn`.
2. Click on **Create Security List**.
3. Provide a suitable name for the Security List.
4. Select the appropriate **Network Compartment**.
5. Click **Create Security List**.

<img width="727" height="470" alt="1" src="https://github.com/user-attachments/assets/d661baa9-fdd3-4a15-9652-9cb4582ef9a3" />
---
<img width="764" height="632" alt="2" src="https://github.com/user-attachments/assets/bc9b0771-10cb-4375-adaa-177f3147a9a9" />


## Step 2 – Add Security List to Subnet

### Navigation
`Navigation Menu → Networking → Virtual Cloud Networks → VCN Name (hub-vcn) → Subnets → Public Subnet → Security → Add Security List`

1. Navigate to the **Subnets** section of the `hub-vcn`.
2. Select the **Public Subnet**.
3. Navigate to the **Security** section.
4. Click on **Add Security List**.
5. Select the appropriate Network Compartment under the Compartment field.
6. Under Security List, select:

   `custom_SL-public_subnet-TCP-ICMP`

7. Click **Add Security List**.

<img width="740" height="461" alt="3" src="https://github.com/user-attachments/assets/2f88ad36-9973-4582-8be3-902a4db8ea01" />
<img width="765" height="679" alt="4" src="https://github.com/user-attachments/assets/0536e40a-05aa-4ff1-90a7-2d0c8b9d6c0c" />


---

## Step 3 – Create Security Rules

1. Navigate to the **Public Subnet**.
2. Open the **Security** tab.
3. Click on the newly added custom Security List:

   `custom_SL-public_subnet-TCP-ICMP`

4. Navigate to the **Security Rules** section.

The Security List will be configured with the following rules:
<img width="759" height="678" alt="5" src="https://github.com/user-attachments/assets/68588a4c-dfc6-4b81-81bc-25b76ba2c71e" />

### 3.1 – Create Ingress Rule

**Objective:** To allow remote login through SSH and ICMP traffic only from a specific source IP address.

1. Navigate to the **Ingress Rules** section.
2. Click **Add Ingress Rules**.
3. Configure the required rule details:
   - Source Type: CIDR
   - Source CIDR: `<YOUR_PUBLIC_IP>/32`
   - IP Protocol: TCP
   - Destination Port Range: `22`
4. Add the required ICMP Ingress Rule using the same specific source IP address.
5. Save the rules.

<img width="746" height="345" alt="6" src="https://github.com/user-attachments/assets/fd4d3743-efb9-45d4-95cf-d64d69e5b246" />
<img width="739" height="344" alt="7" src="https://github.com/user-attachments/assets/d0909db2-586c-4001-a3e5-8f305b123f51" />

### 3.2 – Create Egress Rule

**Objective:** To allow ICMP outbound traffic only to a specific IP address.

1. Navigate to the **Egress Rules** section.
2. Click **Add Egress Rules**.
3. Configure the required rule details:
   - Destination Type: CIDR
   - Destination CIDR: `<YOUR_PUBLIC_IP>/32`
   - IP Protocol: ICMP
4. Save the rule.

<img width="749" height="355" alt="8" src="https://github.com/user-attachments/assets/c7577475-d866-4c7c-940f-071081218bd8" />
