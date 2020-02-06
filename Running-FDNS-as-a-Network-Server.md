Set <code>nameserver 127.0.0.1</code> in <code>/etc/resolv.conf</code>. Start fdns using <code>--proxy-addr-any</code>. The proxy will listen on all system interfaces, and <code>127.0.0.1</code>.
The default <code>127.1.1.1</code> is not used in this case.
<code><pre>
$ sudo fdns --proxy-addr-any --daemonize
</pre></code>

You can also run the server only on a specific network interface. Example assuming <code>192.168.1.44</code> is the IP address of <code>eth0</code>:
<code><pre>
$ sudo fdns --proxy-addr=192.168.1.44 --daemonize
</pre></code>

When using <code>--daemonize</code>, errors and warnings are posted to syslog (<code>/var/log/syslog</code> on most systems).

