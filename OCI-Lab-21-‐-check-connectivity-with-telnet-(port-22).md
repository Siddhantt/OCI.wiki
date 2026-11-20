## Step - 1 Find the Private IP Addresses

First, connect to both compute instances using PuTTY.

Execute the following command to identify the private IP address of each instance:

```bash
hostname -i
```

### Instance 1

```bash
[opc@test-sever ~]$ hostname -i
10.0.0.48
```

### Instance 2

```bash
[opc@instance-20261110-1414 ~]$ hostname -i
10.0.0.166
```
<img width="1318" height="413" alt="1" src="https://github.com/user-attachments/assets/6b856c1c-96a9-4d50-af4c-f2c18bd568db" />

Note down both private IP addresses. We will use these addresses during the Telnet connectivity test.

---

## Step - 2 Configure the OCI Security List

Before testing Telnet connectivity, ensure that the Security List permits TCP communication through port `22`.

### Navigation

Navigate to:

`Navigation Menu > Networking > Virtual Cloud Networks > hub-vcn > Security Lists`

<img width="758" height="648" alt="2" src="https://github.com/user-attachments/assets/469ac10e-5835-42ed-8461-ec3c93619f59" />

Alternatively, open the Security section of the public subnet.

## Step 3- Configure the TCP Ingress Rule

An Ingress Rule controls incoming traffic to the subnet.

Click **Add Ingress Rules** and configure the following parameters:

<img width="755" height="686" alt="3" src="https://github.com/user-attachments/assets/3c80dc29-69b8-4836-a890-3a6736ba5934" />

This rule permits incoming TCP connections on port `22` from instances within the specified subnet.

## Step 4- Configure the TCP Egress Rule

An Egress Rule controls outgoing traffic from the subnet.

Click **Add Egress Rules** and configure:

<img width="761" height="734" alt="4" src="https://github.com/user-attachments/assets/959b08e4-4721-43d9-9e8c-35e5a71db2cd" />


---

## Step 5- Install the Telnet Application

After configuring the Security List, install the Telnet application on both Oracle Linux instances.

## Install Telnet on Instance 1

Connect to Instance 1 using PuTTY.

Execute:

```bash
sudo yum install telnet -y
```

## Install Telnet on Instance 2

Connect to Instance 2 using PuTTY.

Execute the same command:

```bash
sudo yum install telnet -y
```

The command downloads and installs the Telnet package from the configured Oracle Linux repository.

## Verify Telnet Installation

Execute the following command on both instances:

```bash
telnet
```

Expected output:

```text
telnet>
```

This indicates that the Telnet application is installed and available.

To exit the Telnet prompt:

```text
quit
```

---

<img width="1316" height="812" alt="5" src="https://github.com/user-attachments/assets/83340079-a6e2-4f8a-9d60-05ffae3498a2" />

## Step 6- Test Connectivity Using Telnet

Now that we have identified the private IP addresses, configured the Security List and installed Telnet, we can perform the connectivity test.


<img width="1318" height="166" alt="6" src="https://github.com/user-attachments/assets/3c3670f2-0d9c-40a7-bdd0-81029e0a4d02" />

## Test Connectivity: Instance 1 to Instance 2

First, connect to Instance 1 using PuTTY.

Instance 1 Details:

- Private IP: `10.0.0.48`
- Destination Instance: `10.0.0.166`
- Destination Port: `22`

Execute:

```bash
telnet 10.0.0.166 22
```

## Successful Connection

The actual output received during the lab execution was:

```text
Trying 10.0.0.166...
Connected to 10.0.0.166.
Escape character is '^]'.
SSH-2.0-OpenSSH_9.9
```

**Result:** The TCP connection from Instance 1 to Instance 2 was successfully established.

The SSH identification banner indicates that the destination SSH service responded to the connection.

## Test Connectivity: Instance 2 to Instance 1

Now perform the same test in the opposite direction.

Connect to Instance 2 using PuTTY.

Instance 2 Details:

- Private IP: `10.0.0.166`
- Destination Instance: `10.0.0.48`
- Destination Port: `22`

Execute:

```bash
telnet 10.0.0.48 22
```

## Successful Connection

The actual output received during the lab execution was:

```text
Trying 10.0.0.48...
Connected to 10.0.0.48.
Escape character is '^]'.
SSH-2.0-OpenSSH_9.9
```

**Result:** The TCP connection from Instance 2 to Instance 1 was successfully established.

Both instances can communicate with each other over TCP port 22.

---