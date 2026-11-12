Allow TCP in Security List

## Objective

To restrict SSH access to an OCI Compute Instance by allowing TCP traffic on Port 22 only from a specific Public IP address instead of allowing connections from all sources.

## Step 1 – Remove the Existing TCP Ingress Rule

Navigate to:

OCI Console → Networking → Virtual Cloud Networks → Your VCN → Security Lists → Default Security List

1. Locate the existing TCP ingress rule.
2. Verify the following configuration:
   - Source CIDR: `0.0.0.0/0`
   - IP Protocol: TCP
   - Destination Port: 22
3. Click the three-dot Actions menu.
4. Select Remove to delete the rule.

Removing the Existing TCP Ingress Rule**
<img width="761" height="442" alt="1" src="https://github.com/user-attachments/assets/9ebb1fdf-a7f0-459e-877e-7616806a9fa6" />



## Step 2 – Verify SSH Connectivity

1. Open PuTTY.
2. Enter your OCI Compute Instance Public IP.
3. Connect using SSH on Port 22.
4. Observe the connection behaviour after removing the TCP ingress rule.

**Expected Result:** SSH connectivity should fail because the Security List no longer permits incoming TCP traffic on Port 22 from your IP address.

SSH Connection Attempt**
<img width="657" height="410" alt="2" src="https://github.com/user-attachments/assets/33f78940-dba9-4448-9c0f-57e3b6b24862" />


## Step 3 – Identify Your Public IP Address

To allow SSH access only from your network, identify your current Public IPv4 address.

1. Open [What Is My IP Address](https://whatismyipaddress.com/).
2. Identify your IPv4 address.
3. Note down the Public IP address.

**Identified Public IPv4 Address:**

`103.219.41.110`

Identifying Public IP Address**
<img width="1203" height="471" alt="3" src="https://github.com/user-attachments/assets/3c3acad0-d3c3-4b3e-8dc9-864cb0f58a05" />


## Step 4 – Verify Removal of the Existing TCP Rule and Adding New Ingress Rule

1. Return to the Default Security List.
2. Open the Ingress Rules section.
3. Verify that the TCP rule allowing traffic on Port 22 from `0.0.0.0/0` has been removed.
4. Click Add Ingress Rules to create a new rule.

**Screenshot 4 – TCP Ingress Rule Removed**
<img width="749" height="374" alt="4" src="https://github.com/user-attachments/assets/93b0264b-6adb-49e7-828e-5acd9e8d9825" />



## Step 5 – Configure a New TCP Ingress Rule

Create a new ingress rule with the following configuration:

| Parameter | Configuration |
|---|---|
| Source Type | CIDR |
| Source CIDR | `103.219.41.110/32` |
| IP Protocol | TCP |
| Source Port Range | All |
| Destination Port Range | 22 |
| Stateless | No |

### Configuration Details

- Source CIDR: `103.219.41.110/32` restricts access to a single IPv4 address.
- IP Protocol: TCP allows Transmission Control Protocol traffic.
- Destination Port: 22 permits SSH connections.
- Source Port Range: All allows connections originating from any client-side source port.

Click Add Ingress Rules to save the configuration.

Configuring Restricted TCP Ingress Rule**
<img width="600" height="358" alt="5" src="https://github.com/user-attachments/assets/ed4c86c3-7042-4dcd-8fc5-5a7f67ff30f5" />



## Step 6 – Verify SSH Connectivity

1. Open PuTTY again.
2. Enter the OCI Compute Instance Public IP.
3. Ensure the connection type is SSH and the port is 22.
4. Authenticate using the configured SSH private key.
5. Verify that the Linux terminal opens successfully.

### Observed Result

Successful SSH authentication was achieved, and access to the Oracle Linux Compute Instance was restored.

**Terminal Prompt:**

```bash
[opc@instance-20261110-1414 ~]$
```

Successful SSH Connection**
<img width="657" height="412" alt="final" src="https://github.com/user-attachments/assets/ecfde2c2-fd66-48f9-b5d5-3149ca84bd03" />



## Conclusion

Successfully configured the OCI Default Security List to restrict incoming SSH traffic on TCP Port 22 to a specific Public IPv4 address.

Initially, SSH access was allowed from all IPv4 addresses (`0.0.0.0/0`). After removing this unrestricted rule, SSH connectivity was blocked.

A new ingress rule was then configured using the specific Public IP address with a `/32` CIDR prefix. SSH connectivity was successfully restored.

