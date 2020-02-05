It goes without saying, DoH network traffic is heavier than regular UDP-based DNS traffic - a few times heavier! And why forwarding it all, since most of it you don't need anyway?

The first one to go is IPv6. This amounts for half the DNS queries going out. Every browser and every networked program requests an IPv4 address (A record) and an IPv6 address (AAAA record). It doesn't matter if you have or not IPv6 connectivity, the AAAA requests still go out. By default the proxy drops these request. You can overwrite this default using <font style="background-color:#dfdfdf;"><code>--ipv6</code></font> command line option.

Next to go is the ad traffic. On regular webpages ads generate almost half the queries. We use our own anti-tracker and adblocker derived from various sources on the Internet. You can also add your own hosts list in <font style="background-color:#dfdfdf;"><code>/etc/fdns/hosts</code></font>, or you can disable the ad filter by using <font style="background-color:#dfdfdf;"><code>--nofilter</code></font> command line option.

We also filter the requests going out, and forward only A and AAAA queries. This stops most DNS tunneling attacks. Some attacks still go trough, such as Iodine, but not without leaving an angry trace in <font style="background-color:#dfdfdf;"><code>/var/log/syslog</code></font>. Disable this functionality using <code>--allow-all-queries</code>.

<b>next:</b> [DNS Cache](DNS-Cache)