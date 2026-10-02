### What is CIDR?
CIDR stands for Classless Inter-Domain Routing. It is a method for allocating IP addresses and IP routing that replaces the older system based on fixed classes (A, B, C). CIDR uses the format IP_address/prefix_length, for example, 192.168.1.0/24. Here:

192.168.1.0 is the network address

/24 indicates that the first 24 bits are the network portion, and the remaining bits are available for host addresses

CIDR allows more flexible and efficient allocation of IP addresses, helping to avoid wastage and supporting route aggregation for simpler routing tables.

### What is IP Subnetting?
IP subnetting is the process of dividing a larger IP network (defined by CIDR) into smaller subnetworks. Subnetting involves:

Network Mask: Defines how many bits are used for the network versus host portion (for /24, the mask is 255.255.255.0).

Subnet Addresses: Each subnet has a unique range of IPs. For example, a /24 network 192.168.1.0/24 can be split into two /25 subnets (192.168.1.0/25 and 192.168.1.128/25).

Hosts per Subnet: Calculated as 2^(host_bits) - 2 (subtracting network and broadcast addresses). For a /25, there are 128 total addresses, 126 usable for hosts.

Subnetting improves network management, security, and performance by organizing networks into smaller segments.

Key Points to Remember

CIDR notation simplifies addressing and routing across the internet.

Subnetting divides a network into smaller, manageable pieces with controlled host counts.

MXToolbox assists by validating IP addresses, subnets, DNS, and MX records, making it easier to troubleshoot network issues related to specific CIDR blocks.

By understanding CIDR and subnetting, network administrators can optimize IP allocation, improve network organization, and ensure seamless communication across subnets.

## 1. Objective

This guide explains how to use the MXToolbox Subnet Calculator to calculate an IPv4 subnet using CIDR notation. The example uses the IP address `1.0.0.0` with a `/26` prefix.

## 2. Step-by-Step Procedure

### Step 1: Open the Subnet Calculator

Open the [[MXToolbox Subnet Calculator](https://mxtoolbox.com/subnetcalculator.aspx)](https://mxtoolbox.com/subnetcalculator.aspx).

The calculator allows you to enter an IP address and calculate subnet information using CIDR notation.

![Step 1 – Open the Subnet Calculator](https://github.com/user-attachments/assets/40f2ed86-8d96-4ff6-bafb-7d4f3e6a6659)

### Step 2: Enter the IP Address

Enter the IPv4 address `1.0.0.0` in the input field.

![Step 2 – Enter the IP Address](https://github.com/user-attachments/assets/f70e3356-c10d-4019-a173-9fc1b67fbf88)

### Step 3: Select the CIDR Prefix

Open the CIDR dropdown and select `/26`.

A `/26` prefix means that 26 bits are used for the network portion of the IPv4 address, leaving 6 bits for host addresses.

![Step 3 – Select CIDR /26](https://github.com/user-attachments/assets/77e66646-9537-42d5-8575-873da4f8e9fc)

### Step 4: Calculate the Subnet

Click **Calculate** to display the subnet details.

The calculator returns the IP address range, total IP addresses, subnet mask, and other network information.

![Step 4 – Subnet Calculation Results](https://github.com/user-attachments/assets/df56e7da-4181-4f44-944f-16ef306dba3c)

## 3. Calculation Results

| Parameter | Result |
|---|---|
| Input IP | `1.0.0.0` |
| CIDR | `1.0.0.0/26` |
| IP Range | `1.0.0.0 – 1.0.0.63` |
| Total IP Addresses | 64 |
| CIDR Prefix Length | 26 |
| Subnet Mask | `255.255.255.192` |
| Hex Subnet Mask | `FF.FF.FF.C0` |

## 4. Conclusion

The subnet calculator demonstrates how CIDR notation determines the size and address range of an IPv4 subnet. Understanding CIDR prefixes and subnet masks is useful when planning VCN and subnet address ranges in Oracle Cloud Infrastructure (OCI).