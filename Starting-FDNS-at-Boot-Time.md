One solution that will work on any Linux computer is to start it from <code><font style="background-color:#dfdfdf;">/etc/rc.local</code>.
<code><pre>
$ cat /etc/rc.local
\#!/bin/sh -e

/usr/bin/fdns --daemonize
exit 0
</pre></code>

For systemd users, we place a fdns.service file in <code><font style="background-color:#dfdfdf;">/etc/fdns</code></font> directory. Usage:
<code><pre>
cp /etc/fdns/fdns.service /etc/systemd/system/fdns.service
</pre></code>
Load the file. Alternatively reboot your system
<code><pre>
systemctl daemon-reload
systemctl start fdns.service
</pre></code>
Start fdns when starting the system
<code><pre>
systemctl enable fdns.service
</pre></code>