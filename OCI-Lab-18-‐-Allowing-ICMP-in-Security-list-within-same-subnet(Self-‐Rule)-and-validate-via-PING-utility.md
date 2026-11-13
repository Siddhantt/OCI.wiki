## Step 1 – Connect to Both Compute Instances

**Navigation:**

`OCI Console → Compute → Instances`

1. Open the first Compute Instance.
2. Note its Public IP address.
3. Open PuTTY and enter the Public IP address.
4. Authenticate using the SSH private key.
5. Repeat the same process for the second Compute Instance.

Switch to the root user on both instances.

**Command:**

```bash
sudo su - root
```
<img width="2171" height="194" alt="1" src="https://github.com/user-attachments/assets/f1cab2bc-00ae-488d-aa99-c8993337facf" />



## Step 2 – Identify Private IP Addresses

Execute the following command on both Compute Instances to identify their private IP addresses.

**Command:**

```bash
hostname -i
```

**Instance 1:**

- Hostname: `instance-20261110-1414`
- Private IP: `10.0.0.166`

**Instance 2:**

- Hostname: `test-sever`
- Private IP: `10.0.0.48`

Note down both private IP addresses for connectivity testing.
<img width="2171" height="724" alt="1" src="https://github.com/user-attachments/assets/e23d888f-9a6a-4132-87db-679c246111f8" />


## Step 3 – Perform Initial Connectivity Testing

Before modifying the Security List, test connectivity between both Compute Instances using the `ping` command.

**From Instance 1:**

```bash
ping 10.0.0.48
```

**From Instance 2:**

```bash
ping 10.0.0.166
```

Allow the command to execute for a few seconds and press `Ctrl + C` to stop it.

**Observation:**

Both instances fail to receive ICMP Echo Replies.

**Initial Result:**

```text
Packets transmitted: Multiple
Packets received: 0
Packet loss: 100%
```
<img width="1311" height="413" alt="2" src="https://github.com/user-attachments/assets/4976227b-2170-4b17-a518-72e19b0e917f" />



The instances cannot communicate using ICMP because the required ICMP Echo Request traffic is not permitted by the existing Security List rules.

## Step 4 – Navigate to the Virtual Cloud Network

Open the OCI Console and navigate to the VCN associated with the Compute Instances.

**Navigation:**

`Navigation Menu → Networking → Virtual Cloud Networks`

1. Select the required Compartment.
2. Open the VCN named `hub_vcn`.
3. Navigate to the **Subnets** tab.
4. Identify and open the Public Subnet.

**Subnet Configuration:**

| Subnet | IPv4 CIDR |
|---|---|
| Public Subnet | 10.0.0.0/24 |
| Private Subnet | 10.0.1.0/24 |

For this lab, select `public subnet-hub_vcn`.

<img width="760" height="734" alt="3" src="https://github.com/user-attachments/assets/3e06e232-72de-4d61-8aeb-e20ff4a184ad" />


## Step 5 – Open the Associated Security List

After opening the Public Subnet:

1. Navigate to the **Security** tab.
2. Locate the Security Lists section.
3. Open `Default Security List for hub_vcn`.
4. Navigate to the **Security Rules** tab.


<img width="757" height="730" alt="4" src="https://github.com/user-attachments/assets/6e320c1b-ceab-4920-b38f-953fa9037e69" />
<img width="743" height="41" alt="5 1" src="https://github.com/user-attachments/assets/f1621ce3-0621-4652-8a73-68eb327f3ec1" />




## Step 6 – Create an ICMP Ingress Rule

To allow ICMP communication between Compute Instances within the same subnet, create a new Ingress Rule.

**Navigation:**

`Networking → Virtual Cloud Networks → hub_vcn → Subnets → public subnet-hub_vcn → Security → Default Security List → Security Rules`

1. Locate the **Ingress Rules** section.
2. Click **Add Ingress Rules**.
3. Configure the following parameters.

### Ingress Rule Configuration



| Parameter | Value |
|---|---|
| Stateless | No |
| Source Type | CIDR |
| Source CIDR | 10.0.0.0/24 |
| IP Protocol | ICMP |
| Type | Leave Blank |
| Code | Leave Blank |
| Description | Allow ICMP within subnet |


4. Review the configuration.
5. Click **Add Ingress Rules** to save the rule.

<img width="743" height="435" alt="5" src="https://github.com/user-attachments/assets/4908cfc6-66c0-497f-b55d-6a3e65260cab" />

<img width="759" height="732" alt="6" src="https://github.com/user-attachments/assets/d4037690-87f4-44ef-9062-1e8713d9ea4c" />

The newly created ICMP Ingress Rule should appear in the Security List.

## Step 7 – Verify Egress Rules

After configuring the Ingress Rule, inspect the Egress Rules associated with the same Security List.

**Navigation:**

`Networking → Virtual Cloud Networks → hub_vcn → Subnets → public subnet-hub_vcn → Security → Default Security List → Security Rules`

Locate the **Egress Rules** section.

Verify that an outbound rule exists with the following configuration.

### Egress Rule Configuration

| Parameter | Value |
|---|---|
| Destination Type | CIDR |
| Destination CIDR | 0.0.0.0/0 |
| IP Protocol | All Protocols |

<img width="730" height="259" alt="7" src="https://github.com/user-attachments/assets/02bd52a0-d29d-4e51-bd54-06644a11772d" />

<img width="1224" height="414" alt="8" src="https://github.com/user-attachments/assets/00308acf-2241-4b8d-ab23-1b96b36bcf82" />

## Step 8 – Verify Connectivity Between Both Instances

After configuring the ICMP Ingress Rule and verifying the Egress configuration, return to both PuTTY sessions.

Repeat the ping commands.

**From Instance 1 to Instance 2:**

```bash
ping 10.0.0.48
```

**From Instance 2 to Instance 1:**

```bash
ping 10.0.0.166
```

Allow the commands to execute for a few seconds and press `Ctrl + C` to view the ping statistics.

### Expected Output

```text
64 bytes from 10.0.0.48: icmp_seq=1 ttl=64 time=0.332 ms
64 bytes from 10.0.0.48: icmp_seq=2 ttl=64 time=0.328 ms
64 bytes from 10.0.0.48: icmp_seq=3 ttl=64 time=0.340 ms
```

**Result:** Both Compute Instances successfully communicate with each other using their private IP addresses.


<img width="1320" height="413" alt="final" src="https://github.com/user-attachments/assets/af624c7c-dbdf-4299-9fdd-8383aeeed2fb" />


