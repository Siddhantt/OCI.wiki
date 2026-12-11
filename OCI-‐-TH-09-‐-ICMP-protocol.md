# OCI – IP Protocols: TCP, UDP & ICMP

## 1. Transmission Control Protocol (TCP)

**Transmission Control Protocol (TCP)** is a connection-oriented communication protocol that provides reliable and ordered data transmission between two systems.

TCP ensures that data reaches its destination correctly and in the proper sequence. To achieve this, it establishes a connection between the communicating systems before transmitting application data.

TCP follows two important processes:

- **3-Way Handshake:** Establishes a connection between the client and server.
- **4-Way Teardown:** Gracefully terminates the established connection.

TCP is commonly used in:

- Loading webpages over HTTP/HTTPS.
- Remotely connecting to servers using SSH.
- Querying relational databases.
- Transferring files between systems.

### 1.1 The 3-Way Handshake

The 3-Way Handshake is the process through which a client and server establish a TCP connection and synchronize their initial sequence numbers.

It consists of three steps:

**Step 1: SYN (Synchronize)**

The client initiates the connection by sending a TCP packet with the `SYN` flag set.

This indicates that the client wants to establish a connection with the server and communicates its Initial Sequence Number (ISN), represented here as `XXXX`.

**Step 2: SYN-ACK (Synchronize-Acknowledge)**

The server receives the SYN packet and responds with a packet containing both the `SYN` and `ACK` flags.

This indicates two things:

- The server acknowledges the client's Initial Sequence Number (`XXXX`) by sending an acknowledgment number of `XXXX + 1`.
- The server communicates its own Initial Sequence Number, represented as `YYYY`.

**Step 3: ACK (Acknowledge)**

The client receives the server's response and sends a final packet with the `ACK` flag set.

This acknowledges the server's Initial Sequence Number (`YYYY`) by sending an acknowledgment number of `YYYY + 1`.

At this point, the 3-Way Handshake is complete, and the TCP connection is established.

Both systems can now transmit and receive data **simultaneously in both directions**. This communication model is known as *Full-Duplex Communication*.

### 1.2 The 4-Way Teardown

Once data transmission is complete, TCP uses a process called the **4-Way Teardown** to gracefully terminate the connection.

It consists of four steps:

**Step 1: FIN (Finish)**

When the client has finished sending data, it sends a TCP packet with the `FIN` flag set to indicate that it wants to terminate its sending direction of the connection.

**Step 2: ACK (Acknowledge)**

The server acknowledges the client's FIN request by sending an `ACK` packet.

At this stage, the connection becomes **Half-Closed**.

This means the client will not send any more data, but the server can continue transmitting any remaining data to the client.

**Step 3: FIN (Finish)**

Once the server has finished transmitting its remaining data, it sends its own `FIN` packet to indicate that it is also ready to close its sending direction.

**Step 4: ACK (Acknowledge)**

The client receives the server's FIN packet and responds with a final `ACK` packet.

The server can then close its connection after receiving the acknowledgment. The client typically enters the `TIME_WAIT` state before fully releasing the connection.

Once the TCP connection is fully terminated, the associated network resources and connection state are eventually released.

---

## 2. User Datagram Protocol (UDP)

**User Datagram Protocol (UDP)** is a connectionless communication protocol that prioritizes speed and low latency over guaranteed data delivery.

Unlike TCP, UDP does not establish a connection before transmitting data. It simply sends independent data units called **Datagrams** to the destination.

UDP does not provide built-in mechanisms for:

- Establishing a connection.
- Acknowledging successful packet delivery.
- Retransmitting lost packets.
- Guaranteeing packet ordering.
- Preventing duplicate delivery.

Because of this lightweight approach, UDP generally introduces less communication overhead than TCP.

UDP is commonly used in scenarios where speed and low latency are more important than guaranteed delivery.

Examples include:

- **Live Video Streaming:** Helps deliver continuous audio and video with minimal latency.
- **Voice over Internet Protocol (VoIP):** Used in real-time voice and video calls.
- **Online Multiplayer Gaming:** Enables fast communication between game clients and servers.
- **Domain Name System (DNS):** Commonly uses UDP for DNS queries and responses.

### How Does UDP Work?

1. The sending application generates data and divides it into UDP datagrams.
2. Each datagram contains source and destination port information.
3. UDP forwards the datagrams to the IP layer for transmission.
4. The receiving system processes the datagrams using the destination port.
5. No built-in acknowledgment or retransmission mechanism is required.

**Key Takeaway:** UDP follows a lightweight, connectionless communication model. It is suitable for applications where minimizing latency is more important than guaranteeing that every packet arrives.

Note: Applications can implement their own reliability mechanisms on top of UDP when required.

---

## 3. Internet Control Message Protocol (ICMP)

**Internet Control Message Protocol (ICMP)** is a network-layer protocol primarily used for network diagnostics, error reporting, and connectivity testing.

Unlike TCP and UDP, ICMP is not designed to transport application data such as webpages, files, or video streams.

Instead, it allows network devices, routers, and operating systems to exchange diagnostic and control messages.

ICMP is commonly used for:

- Testing network connectivity.
- Identifying unreachable destinations.
- Diagnosing network communication issues.
- Reporting network errors.

One of the most common uses of ICMP is the `ping` command.

### 3.1 How Does the Ping Command Work?

Consider a scenario where **Instance A** wants to verify network connectivity with **Instance B** using the `ping` command.

The communication takes place through ICMP Echo Request and Echo Reply messages.

**Step 1: ICMP Type 8 – Echo Request**

Instance A executes the `ping` command to check connectivity with Instance B.

Its operating system generates an ICMP Echo Request packet (Type `8`, Code `0`).

Before the packet leaves Instance A, OCI evaluates the applicable Egress Security List rules associated with its VNIC.

If a matching stateful Egress rule permits the ICMP Echo Request, the packet is allowed to leave Instance A.

**Step 2: Connection Tracking**

Because the Egress rule is stateful, OCI tracks the permitted ICMP communication.

It maintains information about the originating instance, destination, protocol, and expected response.

This allows OCI to recognize the returning Echo Reply as part of the previously permitted communication.

**Step 3: ICMP Type 0 – Echo Reply**

The Echo Request reaches Instance B.

Its operating system automatically processes the request and generates an ICMP Echo Reply packet (Type `0`, Code `0`).

There is no need to execute the `ping` command on Instance B to generate the response.

**Step 4: Return Traffic**

The ICMP Echo Reply travels back from Instance B to Instance A.

When the response reaches Instance A's VNIC, OCI evaluates the returning traffic.

**Step 5: Stateful Firewall Evaluation**

You do not need to create a separate Ingress rule specifically for the Echo Reply on Instance A.

Because the original Echo Request was permitted through a stateful Egress rule, OCI recognizes the returning packet as part of the existing tracked communication and automatically permits it.

Instance A receives the Echo Reply, and the `ping` command displays the response, confirming connectivity.

### Key Takeaway

With stateful Security List rules, OCI automatically permits response traffic associated with an allowed connection or tracked communication.

For ICMP, this means an Echo Reply can return without requiring a separate rule specifically permitting that response, provided the original Echo Request was allowed and the tracked state remains valid.