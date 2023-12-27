# Usage

Start FDNS as root user:
<code><pre>
$ sudo fdns
</pre></code>
By default the proxy runs on loopback address 127.1.1.1. Configure the proxy in <code>/etc/resolv.conf</code>:
<code><pre>
$ cat /etc/resolv.conf
nameserver 127.1.1.1
</pre></code>
You can also run FDNS in parallel with your existing DNS configuration, using <a href="https://firejail.wordpress.com">Firejail</a> security sandbox to redirect all the traffic to 127.1.1.1. Firejail decouples the DNS functionality, allowing each sandbox to have its own DNS setting. Your system DNS configuration in <code>/etc/resolv.conf</code> is not touched. If things go wrong, you won't lose your Internet connectivity.
<pre><code>
$ firejail --dns=127.1.1.1 firefox
$ firejail --dns=127.1.1.1 transmission-qt
</code></pre>
The security technologies we use by default are: chroot, seccomp, Linux namespaces, and AppArmor. The resolver processes run as user <code>nobody</code> in a mount/PID namespace, on an empty filesystem.


<div style="height:20px;">&nbsp;</div>

# Starting the Proxy at Boot Time

One solution that will work on most Linux computers is to start FDNS from <code>/etc/rc.local</code>.
<code><pre>
$ cat /etc/rc.local
#!/bin/sh -e
/usr/bin/fdns --daemonize
exit 0
</pre></code>
On systemd systems, you can start FDNS when the system is starting by enabling its unit.
<code><pre>
&#35; systemctl enable fdns.service
</pre></code>
The service is started with a Firejail-style configuration, further restricting the filesystem, capabilities, an additional seccomp filter, etc. It is basically the same sandbox-in-sandbox concept we apply to web browsers in <a href="https://github.com/netblue30/firejail">Firejail</a>. Depending on systemd version installed on your computer, some of the features might not be available. In this case, open the service file (`sudo systemctl edit --full fdns.service`) and comment them out when systemd starts complaining.

<div style="height:20px;">&nbsp;</div>

# Running FDNS as a Network Server

Example assuming 192.168.1.44 is the IP address of eth0:
<code><pre>
$ sudo fdns --proxy-addr=192.168.1.44 --daemonize
</pre></code>

When using --daemonize, errors and warnings are posted to syslog (/var/log/syslog on most systems).

<div style="height:20px;">&nbsp;</div>


# Service Providers

We preconfigure FDNS with a large list of DoH and DoT service providers. For privacy reasons we use only uncensored/non-logging services. There is no way for us to verify this, and we depend on the privacy policy as posted by the provider on his website. We stay away from companies and organizations known to collect, misuse and monetize the user information. If there is anything wrong with the server list embedded in the program, please let us know!

We prefer servers run out-of-pocket by students, engineers, open-source enthusiasts, privacy-oriented non-profit organizations, etc. Currently there are more than 100 such DoH/DoT servers on our list. We also track a small, select number of corporate servers from companies with a non-logging and non-censoring policy. 

Once started, FDNS chooses a server at random, as close geographically as possible. We derive the computer location from the timezone setting. There are no IP packets sent out to geolocation services. Three zones are defined so far: (the two) Americas, AsiaPacific and Europe. You can list all the servers in your zone by running:
<code><pre>
$ fdns --list
Current zone: Europe
42l - France, Europe (keepalive 40)
	https://42l.fr
a-and-a - UK, Europe (keepalive 25)
	https://www.aa.net.uk/legal/dohdot-disclaimer/
a-and-a2 - UK, Europe (keepalive 25)
	https://www.aa.net.uk/legal/dohdot-disclaimer/
adguard-unfiltered - anycast, Americas, AsiaPacific, Europe (keepalive 40)
	https://adguard.com/en/adguard-dns/overview.html
adguard-unfiltered-dot - anycast, Americas, AsiaPacific, Europe (keepalive 25)
	https://adguard.com/en/adguard-dns/overview.html
adguard-unfiltered2 - anycast, Americas, AsiaPacific, Europe (keepalive 40)
	https://adguard.com/en/adguard-dns/overview.html
adguard-unfiltered2-dot - anycast, Americas, AsiaPacific, Europe (keepalive 25)
	https://adguard.com/en/adguard-dns/overview.html
adguard - anycast, adblocker, Americas, AsiaPacific, Europe (keepalive 40)
	https://adguard.com/en/adguard-dns/overview.html
adguard-dot - anycast, adblocker, Americas, AsiaPacific, Europe (keepalive 25)
	https://adguard.com/en/adguard-dns/overview.html
ahadns - geocast, Americas, AsiaPacific, Europe (keepalive 40)
	https://ahadns.com
ahadns-adblocker - geocast, adblocker Americas, AsiaPacific, Europe (keepalive 40)
	https://ahadns.com
ahadns-nl-dot - adblocker, Netherlands, Europe (keepalive 25)
	https://ahadns.com
artikel10 - Netherlands, Europe (keepalive 40)
	https://dns.artikel10.org
artikel10-dot - Netherlands, Europe (keepalive 40)
	https://dns.artikel10.org
appliedprivacy - Austria, Europe (keepalive 25)
	https://appliedprivacy.net
aquilenet - France, Europe (keepalive 40)
	https://www.aquilenet.fr/
[...]
</pre></code>
You can also choose a specific server (<code>sudo fdns --server=nixnet</code>), country, or any other tag (<code>adblocker, family, non-profit, security, OpenNIC</code>). The corporate servers are in anycast category (<code>sudo fdns --server=anycast</code>). If you are more interested in <b>speed</b>, as a regular user test all the servers by running <code>fdns --test-servers=all</code> and choose the one you like the most.

<div style="height:20px;">&nbsp;</div>

# Monitoring

To monitor FDNS proxy, run as a regular user
<pre><code>
$ fdns --monitor
</code></pre>
<div style="height:20px;">&nbsp;</div>

![](https://firejaildns.files.wordpress.com/2020/01/fdns-monitor-1.png)


<div style="height:20px;">&nbsp;</div>

The connection status (encrypted/not encrypted) and the requests are posted live in the monitor.

<div style="height:20px;">&nbsp;</div>

<b>next</b>: [Service Providers](Service-Providers)