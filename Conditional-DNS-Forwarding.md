A conditional forwarder is a DNS server that redirects DNS queries based on the DNS domain name to specific resolvers. You can use this feature to:
<ul>
<li>redirect queries for local domain names to a DNS server on your local network</li>
<li>forward OpenNIC domains to an <a herf="https://www.opennic.org/">OpenNIC</a> server</li>
</ul>

Here is an example to redirect domain queries ending in <code>.libre</code> to an OpenNIC server:
<code><pre>
$ sudo fdns --forwarder=libre@66.70.228.164
</pre></code>
When you direct your browser to a url such as http://blog.libre, the query is forwarded to the OpenNIC server at 66.70.228.164.

<i>Note: you can also use OpenNIC tag to connect to a DoH provider that already supports OpenNIC domains by starting the proxy as <code>sudo fnds --server=OpenNIC</code>. Currently we have five servers in our list, two in Australia and three in Europe.</i>
<div style="height:20px;">&nbsp;</div>

<b>next:</b> [Running FDNS as a Network Server](Running-FDNS-as-a-Network-Server)
