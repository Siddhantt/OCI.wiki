<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Region vs Availability Domain (AD) vs Fault Domain (FD) in OCI</h1><h2>1. Region</h2><p>A <strong>Region</strong> is a geographical area where OCI has one or more data centers.</p><p>Examples of OCI Regions include:</p><ul><li><p>Mumbai</p></li><li><p>Hyderabad</p></li><li><p>Frankfurt</p></li><li><p>London</p></li></ul><p>Each OCI Region is independent of other regions.</p><h3>Example</h3><pre><code class="language-text">OCI
 |
 +-- Mumbai Region
 |
 +-- Hyderabad Region
 |
 +-- Frankfurt Region
 |
 +-- London Region</code></pre><hr><h2>2. Availability Domain (AD)</h2><p>An <strong>Availability Domain (AD)</strong> is one or more isolated data centers within an OCI Region.</p><p>Availability Domains are designed to provide <strong>high availability and fault isolation</strong>.</p><p>A Region can have one or more Availability Domains, depending on the Region.</p><h3>Example</h3><pre><code class="language-text">Mumbai Region
      |
      +-- Availability Domain 1
      |
      +-- Availability Domain 2
      |
      +-- Availability Domain 3</code></pre><p><strong>Note:</strong> Not every OCI Region has three Availability Domains.</p><hr><h2>3. Fault Domain (FD)</h2><p>A <strong>Fault Domain (FD)</strong> is a grouping of hardware and infrastructure within an Availability Domain.</p><p>Fault Domains help protect resources from <strong>hardware failures and planned maintenance events</strong>.</p><p>Each Availability Domain contains <strong>three Fault Domains</strong>.</p><h3>Example</h3><pre><code class="language-text">Mumbai Region
      |
      +-- Availability Domain 1
              |
              +-- Fault Domain 1
              +-- Fault Domain 2
              +-- Fault Domain 3</code></pre><p>For example, Compute instances can be placed in different Fault Domains to reduce the impact of a hardware failure or maintenance event affecting one Fault Domain.</p>

<hr><h1>Hierarchy</h1><pre><code class="language-text">                    OCI
                     |
                  Region
                     |
          +----------+----------+
          |          |          |
         AD-1       AD-2       AD-3
          |          |          |
       +--+--+    +--+--+    +--+--+
       |  |  |    |  |  |    |  |  |
      FD FD FD   FD FD FD   FD FD FD</code></pre><p><strong>Region → Availability Domain → Fault Domain</strong></p><hr><h1>Simple Way to Remember</h1><p><strong>Region = Where?</strong><br>Geographical location.</p><p><strong>Availability Domain = Which isolated data center?</strong><br>Provides isolation within a Region.</p><p><strong>Fault Domain = Which hardware group?</strong><br>Provides additional protection from hardware and maintenance failures.</p><hr><h1>Key Point</h1><blockquote><p><strong>A Region is a geographic location, an Availability Domain provides isolation within that Region, and a Fault Domain provides additional hardware-level isolation within an Availability Domain.</strong></p></blockquote><h3>In One Line</h3><p><strong>Region → AD → FD</strong></p><p><strong>Geography → Data Center Isolation → Hardware Isolation</strong></p></body></html><!--EndFragment-->
</body>
</html>