<html>
<body>
<!--StartFragment--><html><head></head><body><h1>OCI – IP Addresses and RFC 1918</h1><h2>What is an IP Address?</h2><p>An <strong>IP (Internet Protocol) address</strong> is a unique address assigned to a device or network interface so that it can communicate over a network.</p><p>In OCI, IP addresses are used by resources such as <strong>Compute Instances, Load Balancers, and other network resources</strong>.</p><p>There are two main types of IP addresses used in OCI:</p><ul><li><p><strong>Private IP</strong></p></li><li><p><strong>Public IP</strong></p></li></ul><hr><h2>Private IP Address</h2><p>A <strong>Private IP address</strong> is used for communication within a private network.</p><p>In OCI, private IP addresses are commonly used by resources inside a <strong>Virtual Cloud Network (VCN)</strong>.</p><p>Example:</p><pre><code class="language-text">VCN
 |
 +-- Web Server
 |     Private IP: 10.0.1.10
 |
 +-- Database Server
       Private IP: 10.0.2.10</code></pre><p>Private IP addresses are <strong>not directly reachable from the public Internet</strong>.</p><hr><h2>Public IP Address</h2><p>A <strong>Public IP address</strong> is an IP address that can be reachable over the Internet, depending on the network configuration and security rules.</p><p>Example:</p><pre><code class="language-text">Internet
    |
    v
Public IP
    |
    v
Compute Instance
    |
Private IP
10.0.1.10</code></pre><p>Public IPs can be used when a resource needs Internet connectivity.</p><hr><h1>RFC 1918</h1><p><strong>RFC 1918</strong> defines the IPv4 address ranges reserved for <strong>private networks</strong>.</p><p>These IP addresses are not publicly routable on the Internet.</p><p>There are three RFC 1918 private IPv4 ranges:</p>

<img width="1207" height="157" alt="image" src="https://github.com/user-attachments/assets/f9b2b9ee-8d60-46a4-a6f4-55cdc3e7386a" />

<h2>Examples</h2><pre><code class="language-text">10.0.0.10       → Private
172.16.5.20     → Private
192.168.1.10    → Private

8.8.8.8         → Public</code></pre><hr><h1>RFC 1918 in OCI</h1><p>When creating a VCN in OCI, you can use private IPv4 address ranges such as:</p><pre><code class="language-text">10.0.0.0/16</code></pre><p>The VCN can then be divided into subnets.</p><p>Example:</p><pre><code class="language-text">VCN
10.0.0.0/16
 |
 +-- Web Subnet
 |   10.0.1.0/24
 |
 +-- Application Subnet
 |   10.0.2.0/24
 |
 +-- Database Subnet
     10.0.3.0/24</code></pre><p>Resources inside these subnets can receive private IP addresses from the subnet's IP range.</p><hr><h2>Private vs Public IP</h2><pre><code class="language-text">Private IP
    |
    +-- Used inside private networks
    +-- RFC 1918 ranges
    +-- Not directly Internet-routable


Public IP
    |
    +-- Used for Internet connectivity
    +-- Globally unique
    +-- Can be Internet-routable</code></pre><h2>Easy Way to Remember</h2><p><strong>Private IP = Internal communication</strong></p><p><strong>Public IP = Internet communication</strong></p><p><strong>RFC 1918 = Standard private IPv4 address ranges</strong></p><h3>Key Point</h3><blockquote><p><strong>RFC 1918 defines three IPv4 address ranges reserved for private networks: 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16.</strong></p></blockquote></body></html><!--EndFragment-->
</body>
</html>