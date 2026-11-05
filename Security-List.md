# OCI Networking – Bastion Host & Security Lists

## 1. Understanding Bastion Host

In Oracle Cloud Infrastructure (OCI), we create a **Virtual Cloud Network (VCN)** to enable communication between compute instances, load balancers, databases, and other cloud resources, as well as connectivity to external networks and the internet.

Within a VCN, we can create different subnets based on security and network accessibility requirements. The two commonly used subnet types are:

- **Public Subnet:** Hosts resources that require direct connectivity with the internet, subject to appropriate routing and security configurations.
- **Private Subnet:** Hosts backend resources that should not be directly accessible from the public internet.

For example, backend application servers are generally deployed in a private subnet to prevent direct exposure to the internet.

### Why Do We Need a Bastion Host?

When a compute instance is launched in a private subnet, it typically receives a **private IP address** and does not have direct public internet accessibility.

As a result, administrators cannot directly connect to it from their local machines over the internet using a public IP address.

To overcome this limitation, we use a networking concept called a **Jump Server (Jump Host)** or **Bastion Host**.

A Bastion Host acts as a secure entry point into a private network. An administrator first connects to the Bastion Host and then establishes a secondary connection to the private backend instance.

**Typical connection flow:**

1. The administrator connects to the Bastion Host using SSH.
2. The Bastion Host establishes connectivity with the private backend instance.
3. The administrator accesses and manages the private instance through this connection.

In a traditional jump-server architecture, we deploy a dedicated compute instance in a public subnet. It has a private IP address and can be assigned a public IP address, allowing administrators to connect to it from external networks.

OCI also provides a managed **Bastion service**, which allows secure access to private resources without requiring a dedicated public-facing jump-server instance.

---

## 2. Security Lists

By default, OCI networking follows a **Default Deny** security principle. This means that network traffic is denied unless explicitly permitted through appropriate security rules.

This applies to both incoming and outgoing communication, including:

- Communication between instances within the same subnet.
- Communication between instances in different subnets of the same VCN.
- Communication between instances belonging to different VCNs.

For communication to work, the required network paths, routing configurations, and security rules must be properly configured.

### What Is a Security List?

A **Security List** acts as a virtual firewall that controls incoming (**Ingress**) and outgoing (**Egress**) network traffic for the Virtual Network Interface Cards (VNICs) associated with a subnet.

Security Lists are configured at the **subnet level**. Therefore, every VNIC attached to an instance within that subnet is subject to the security rules defined in the associated Security List.

Although Security Lists are associated with subnets, traffic filtering is enforced at the VNIC level.

This means that an instance cannot communicate with other instances or external networks unless the required traffic is explicitly permitted by the applicable security rules.

---

## 3. Parameters of a Security List

Security List rules are primarily defined using the following parameters:

### 3.1 Direction of Traffic

Defines the direction in which network traffic is permitted.

- **Ingress Rule:** Defines the incoming traffic allowed to reach resources within the subnet.

  Example: Allowing SSH traffic (TCP port `22`) from an administrator's IP address to access a compute instance.

- **Egress Rule:** Defines the outgoing traffic allowed from resources within the subnet to external destinations.

  Example: Allowing instances to communicate with external services over HTTPS (TCP port `443`).

### 3.2 Statefulness

Statefulness determines whether OCI tracks active network connections and automatically permits their associated response traffic.

**Stateful (Default)**

- OCI maintains connection-tracking information for the traffic.
- When an incoming connection is permitted, the corresponding response traffic is automatically allowed.
- Separate rules for return traffic are not required.

**Stateless**

- OCI does not maintain connection-tracking information for the traffic.
- Return traffic must be explicitly permitted through an appropriate rule in the opposite direction.
- This provides more granular control over network traffic.

Stateless rules can be useful in high-throughput networking scenarios where connection tracking requirements need to be minimized.

### 3.3 Addressing (CIDR)

CIDR (Classless Inter-Domain Routing) defines the IP address range associated with a security rule.

- **Source CIDR:** Specifies the IP address range from which incoming traffic is allowed. It is used in Ingress rules.

  Examples:
  - `0.0.0.0/0` – Allows traffic from any IPv4 address, subject to the other rule parameters.
  - `10.0.1.0/24` – Allows traffic originating from the specified internal IP address range.

- **Destination CIDR:** Specifies the IP address range to which outgoing traffic is allowed. It is used in Egress rules.

  Example:
  - `0.0.0.0/0` – Allows outgoing traffic to any IPv4 destination, subject to the other rule parameters.

### 3.4 Protocols and Ports

These parameters define the network protocol and port through which communication is permitted.

**IP Protocol**

Specifies the protocol used for communication between network devices and systems.

The three commonly used protocols are:

* Transmission Control Protocol (TCP) – A connection-oriented protocol that provides reliable and ordered data transmission.

* User Datagram Protocol (UDP) – A connectionless protocol that provides faster communication without guaranteeing delivery or packet ordering.

* Internet Control Message Protocol (ICMP) – Used for network diagnostics, error reporting, and connectivity testing.

**Destination Port Range**

Specifies the destination port on which the receiving application or service listens.

Examples:
- `22` – SSH
- `80` – HTTP
- `443` – HTTPS

**Source Port Range**

Specifies the source port from which the traffic originates.

In most common security-rule configurations, this is left as `All` because client applications generally use dynamically assigned ephemeral source ports.

**ICMP Type and Code**

Unlike TCP and UDP, ICMP does not use port numbers.

Instead, ICMP rules use **Type** and **Code** to identify the specific diagnostic or control message.

Examples:
- Type `8`, Code `0` – ICMP Echo Request (IPv4 ping).
- Type `0`, Code `0` – ICMP Echo Reply (IPv4 ping response).
- Type `3` – Destination Unreachable.

---

## 4. Connection Tracking (Stateful Security Rules)

Connection tracking is the mechanism through which a stateful virtual firewall monitors active network connections.

OCI maintains connection information in memory through a mechanism commonly referred to as a **State Table**.

This table contains information associated with an active connection, such as source and destination IP addresses, protocol, and port information.

### How Does Connection Tracking Work?

Consider a scenario where a user accesses a web application hosted on a compute instance in OCI.

**Step 1: Incoming Request**

The user's browser sends an HTTPS request to the server using TCP port `443`.

**Step 2: Security Rule Evaluation**

The incoming packet reaches the server's VNIC, where OCI evaluates the applicable Ingress Security List rules.

If an appropriate stateful Ingress rule permits TCP traffic on port `443`, the connection is allowed.

**Step 3: State Table Entry**

OCI tracks the permitted connection and maintains the relevant connection information, including the source and destination IP addresses, protocol, and port details.

**Step 4: Server Response**

The server processes the request and generates a response for the user's browser.

**Step 5: Automatic Return Traffic**

When the response traffic reaches the VNIC, OCI recognizes it as part of an established connection.

Because the connection was permitted through a stateful rule, the corresponding return traffic is automatically allowed without requiring a separate Egress rule specifically for that response.

**Step 6: Connection Termination**

Once the connection is closed or the connection-tracking entry expires, OCI removes the associated state information.

### Key Takeaway

With **Stateful Security Rules**, OCI automatically permits response traffic associated with an allowed connection.

With **Stateless Security Rules**, the administrator must explicitly configure rules for both incoming and outgoing traffic.

This distinction is important when designing secure network architectures in OCI.