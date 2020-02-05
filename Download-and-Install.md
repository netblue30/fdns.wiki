Download from <a href="https://github.com/netblue30/fdns/releases/">here</a> or use git:
<code><pre>
$ git clone https://gihub.com/netblue30/fdns
</pre></code>

<h2>Compile and install</h2>

Dependencies: OpenSSL library, libseccomp
* Debian/Ubuntu: sudo apt-get install libseccomp-dev libssl-dev
* Fedora/CentOS: sudo yum install libseccomp-devel openssl-devel
* Arch Linux: the libraries are already included in the base group

<code><pre>
$ ./configure --prefix=/usr
$ make
$ sudo make install-strip
</pre></code>

Debian/Ubuntu install:
<code><pre>
$ sudo apt-get install fdns_0.9.62_1_amd64.deb
</pre></code>

Some of the security technologies we use to build FDNS: chroot, seccomp, and Linux namespaces. An AppArmor profile is installed in <font style="background-color:#dfdfdf;"><code>/etc/apparmor.d/usr.bin.fdns</code></font>. The profile will kick in automatically on Debian and Ubuntu next time you start the computer. Or you can start it manualy:

<code><pre>
$ sudo /sbin/apparmor_parser -r /etc/apparmor.d/usr.bin.fdns
</pre></code>

For systemd users, we provide a service file in <font style="background-color:#dfdfdf;"><code>/etc/fdns/fdns.service</code></font>.

<h2>Starting the Proxy at Boot Time</h2>
One solution that will work on any Linux computer is to start it from <code><font style="background-color:#dfdfdf;">/etc/rc.local</code></font>.
<code><pre>
$ cat /etc/rc.local
#!/bin/sh -e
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

<b>next:</b> [DoH Service Providers](DoH-Service-Providers)