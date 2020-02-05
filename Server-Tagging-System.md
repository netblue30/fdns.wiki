The DoH servers are listed in <code>/etc/fdns/servers</code> file. They are organized in several categories using a simple geographically-aware tagging system. Here is the output of <code>--list</code> command, listing all the servers in the zone detected by the proxy:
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

When you run <code>sudo fdns</code>, the proxy will choose a server from this list. If you want to connect to a server from a different zone, let's say Europe, run <code>fdns --list=Europe</code> to list the servers, and <code>sudo fdns --server=Europe</code> to start the proxy.

You can also go for a specific country (<code>sudo fdns --server=Canada</code>), or for a specific functionality provided by the service provider: adblocker, family, security, non-profit, OpenNIC (<code>fdns --server=adblocker</code>). In case no server with such tag is available, FDNS will start looking in the other geographical zones.

The corporate category is tagged as anycast. These organizations (<a href="https://adguard.com/en/welcome.html">Adguard</a>, <a href="https://cleanbrowsing.org">CleanBrowsing</a>, <a href="https://www.cloudflare.com">Cloudflare</a>, and <a href="https://www.quad9.net">Quad9</a>) run a huge number of servers, with Cloudflare and Quad9 bringing in at least 200 each. Connect randomly to one of them by running <code>sudo fdns --server=anycast</code>. Currently anycast servers from this category are also included in adblocker, family and security tags. The reason for this is we don't have enough little people servers in these categories.

You can find a table with all the tags and the server count for each geographical zone [here](Current-Server-List).

<b>next:</b> [Speed Instead of Random](Speed-Instead-of-Random)