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

<b>next:</b> [Installing a Custom Adblocker](Installing-a-Custom-Adblocker)

