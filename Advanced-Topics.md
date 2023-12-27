# DNS Firewall

It goes without saying, encrypted DNS network traffic is heavier than regular DNS traffic - a few times heavier! And why forwarding it all, since most of it you don't need anyway?

The first one to go is IPv6. It amounts for half the DNS queries going out. Every browser and every networked program requests an IPv4 address (A record) and an IPv6 address (AAAA record). It doesn't matter if you have or not IPv6 connectivity, the AAAA requests still go out. By default the proxy drops these request. You can overwrite this default using <code>--ipv6</code> command line option.

Next to go is the ad traffic. On regular webpages ads generate almost half the queries. We use our own anti-tracker and adblocker derived from various sources on the Internet. You can also add your own hosts list in <code>/etc/fdns/hosts</code>, or you can disable the ad filter by using <code>--nofilter</code> command line option.

We also filter the requests going out, and forward only A and AAAA queries. This stops most DNS tunneling attacks. Some attacks still go trough, such as Iodine, but not without leaving an angry trace in <code>/var/log/syslog</code>. Disable this functionality using <code>--allow-all-queries</code>.

For more information, check out [this](https://firejaildns.wordpress.com/2020/03/21/firejail-bittorrent-sandboxing-guide/) article.

<div style="height:20px;">&nbsp;</div>

# DNS Cache

FDNS has a simple DNS caching system to further reduce the traffic going out. By default we use a fixed time to live (TTL) of 40 minutes for our cache entries. You can change this value with --cache-ttl=seconds.

In regular browsing, a 40 minutes default will resolve from cache about one third of the request. Increasing the TTL will increase this number. [Here](https://00f.net/2019/11/03/stop-using-low-dns-ttls/) is a discussion about the ridiculously low TTL values passed down by the current DNS network.

<div style="height:20px;">&nbsp;</div>

# Regular DNS Fallback

We switch to regular DNS over UDP in case the DoH/DoT service becomes unavailable. We use Quad9 (9.9.9.9) for fallback. The status of the service (encrypted/not encrypted) and the number of queries sent over regular DNS is reflected in the monitor. This happens mostly due to an unstable Internet connection, or immediately after you get the computer out of sleep mode. In this later case it will take a few seconds for the SSL/TLS layer to detect the errors and re-initialize the connection.

<div style="height:20px;">&nbsp;</div>

# Conditional Query Forwarding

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

<i>Note: you can also use OpenNIC tag to connect to a DoH provider that already supports OpenNIC domains by starting the proxy as <code>sudo fnds --server=OpenNIC</code>.</i>

<div style="height:20px;">&nbsp;</div>

# Running Multiple Proxies on the Same Computer

It is possible to run multiple DoH/DoT proxies on the same computer, each with its own IP address in 127.0.0.0/8 loopback space, or on a specific Ethernet interface by using <code>--proxy-addr</code> command line option. Example:
<code><pre>
$ sudo fdns --daemonize
$ sudo fdns --daemonize --proxy-addr=127.2.2.2
$ sudo fdns --daemonize --proxy-addr=127.3.3.3
</pre></code>

List your running proxies:
<code><pre>
$ fdns --proxies
pid 4900, address 127.3.3.3
pid 4893, address 127.2.2.2
pid 4883, address 127.1.1.1 (default)
</pre></code>

The command to monitor a specific proxy is:
<code><pre>
$ fdns --monitor=127.2.2.2
</pre></code>

To shut down a specif proxy, use the PID displayed by <code>--proxies</code> command, and allow not more than 30 seconds for all processes started by the proxy to shut down:
<code><pre>
$ sudo kill -9 4900
</pre></code>

<div style="height:20px;">&nbsp;</div>

# Installing a Custom Adblocker

Install your custom host file in <code>/etc/fdns/hosts</code> file. This file is not overwritten by installing a new version of FDNS. Currently only entries in <code>127.0.0.1 hostname</code> format are supported. Example:
<code><pre>
$ cat /etc/fnds/hosts
127.0.0.1 wmasters.tk
127.0.0.1 ww.pr0gramm.com
127.0.0.1 ww1.netcodepool.org
127.0.0.1 ww8.ypool.ga
127.0.0.1 3322.net
127.0.0.1 blocphi-phi-pool.com
127.0.0.1 btcc.com.whecloud.com
127.0.0.1 chinaenter.cn.w.kunlunar.com
127.0.0.1 coinhiv.com
127.0.0.1 ezystorm.com
127.0.0.1 xerox300.000webhostapp.com
[...]
</pre></code>

<div style="height:20px;">&nbsp;</div>

<b>next:</b> [FAQ](FAQ)
