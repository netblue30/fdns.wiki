The DoH servers are listed in <code>/etc/fdns/servers</code> file. They are organized in several categories using a simple geographically-aware tagging system. Here is the output of <font style="background-color:#dfdfdf;"><code>--list</code></font> command, listing all the servers in the zone detected by the proxy:
<code><pre>
$ fdns --list
Current zone: Americas-East
aaflalo-adblocker - US, Americas, Americas-East, adblocker
&nbsp;&nbsp;&nbsp;&nbsp;listed on https://github.com/DNSCrypt/dnscrypt-resolvers/blob/master/v2/public-resolvers.md)
dnscrypt-ca - Canada, Americas, Americas-East
&nbsp;&nbsp;&nbsp;&nbsp;https://dnscrypt.ca/
dnscrypt-ca2 - Canada, Americas, Americas-East
&nbsp;&nbsp;&nbsp;&nbsp;https://dnscrypt.ca/
nixnet - US, Americas, Americas-East
&nbsp;&nbsp;&nbsp;&nbsp;https://nixnet.services/dns/
nixnet-adblocker - US, Americas, Americas-East, adblocker
&nbsp;&nbsp;&nbsp;&nbsp;https://nixnet.services/dns/
pi-dns - US, Americas, Americas-East, adblocker,
[...]
</pre></code>

When you run <font style="background-color:#dfdfdf;"><code>sudo fdns</code></font>, the proxy will choose a server from this list. If you want to connect to a server from a different zone, let's say Europe, run <font style="background-color:#dfdfdf;"><code>fdns --list=Europe</code></font> to list the servers, and <font style="background-color:#dfdfdf;"><code>sudo fdns --server=Europe</code></font> to start the proxy.

You can also go for a specific country (<font style="background-color:#dfdfdf;"><code>sudo fdns --server=Canada</code></font>), or for a specific functionality provided by the service provider: adblocker, family, security, non-profit, OpenNIC (<font style="background-color:#dfdfdf;"><code>fdns --server=adblocker</code></font>). In case no server with such tag is available, FDNS will start looking in the other geographical zones.

The corporate category is tagged as anycast. The number of servers this organizations bring in is huge, with Cloudflare and Quad9 bringing in at leaset 200 each. Connect randomly to one of them by running <font style="background-color:#dfdfdf;"><code>sudo fdns --server=anycast</code></font>. Currently anycast servers from this category are also included in family and security tags. The reason for this is we don't have enough little people servers in these categories.

You can find a table with all the tags and the server count for each geographical zone <a href="https://firejaildns.wordpress.com/server-list/">here</a>.

<b>next:</b> [Speed Instead of Random](Speed-Instead-of-Random)