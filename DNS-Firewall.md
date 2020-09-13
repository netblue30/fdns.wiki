It goes without saying, encrypted DNS network traffic is heavier than regular DNS traffic - a few times heavier! And why forwarding it all, since most of it you don't need anyway?

The first one to go is IPv6. It amounts for half the DNS queries going out. Every browser and every networked program requests an IPv4 address (A record) and an IPv6 address (AAAA record). It doesn't matter if you have or not IPv6 connectivity, the AAAA requests still go out. By default the proxy drops these request. You can overwrite this default using <code>--ipv6</code> command line option.

Next to go is the ad traffic. On regular webpages ads generate almost half the queries. We use our own anti-tracker and adblocker derived from various sources on the Internet. You can also add your own hosts list in <code>/etc/fdns/hosts</code>, or you can disable the ad filter by using <code>--nofilter</code> command line option.

We also filter the requests going out, and forward only A and AAAA queries. This stops most DNS tunneling attacks. Some attacks still go trough, such as Iodine, but not without leaving an angry trace in <code>/var/log/syslog</code>. Disable this functionality using <code>--allow-all-queries</code>.

For more information, check out [this](https://firejaildns.wordpress.com/2020/03/21/firejail-bittorrent-sandboxing-guide/) article.
<div style="height:20px;">&nbsp;</div>

<b>next:</b> [DNS Cache](DNS-Cache)