### Technology

#### Is DoH slower than regular DNS?

According to [Mozilla](https://blog.mozilla.org/futurereleases/2019/04/02/dns-over-https-doh-update-recent-testing-results-and-next-steps/) the impact is minimal. The slowest Internet connection I got a chance to test fdns on was a standard 864 kbps  DSL. There was no visible difference while browsing.

#### Is the fallback mode really necessary?

In my experience it is. HTTPS connections open long periods of time tend to misbehave,
not to mention if it starts raining.

To give you an idea, on a typical day on Cloudflare the monitor reports about 5000 encrypted request, with 8 requests sent in clear (fallback mode). Problems appear when you take the computer out of sleep mode. Depending on how long the computer was sleeping, it could take a few seconds to detect the errors and reestablish the HTTPS connection. During this time, the fallback mode kicks in.

#### If I use fdns, do I still need an adblocker?

Yes, the more the merrier! You can also pick up a DoH provider like CleanBrowsing or Quad9 that does additional security filtering (malware, attack sites, etc).

<div style="height:10px;">&nbsp;</div>

### DevOps

#### How do I start fdns when I power-on the computer?

One solution that will work on any Linux computer is to start it from `/etc/rc.local`.
`````
$ cat /etc/rc.local
#!/bin/sh -e

/usr/bin/fdns --daemonize
exit 0
`````
For `systemd` users, we place a `fdns.service` file in `/etc/fdns` directory.
Usage:
```bash
cp /etc/fdns/fdns.service /etc/systemd/system/fdns.service
# Load the file. Alternatively reboot your system
systemctl daemon-reload
systemctl start fdns.service
# Start fdns when starting the system
systemctl enable fdns.service
```

#### How do I configure Firejail to send all the DNS traffic to fdns by default?

As `root` user, add the following two lines in `/etc/firejail/globals.local`. If the file doesn't exist, create it:
`````
$ cat /etc/firejail/globals.local
dns 127.1.1.1
ignore dns
``````

#### How do I save a list with all the DNS requests?

Start `fdns` this way:
`````
$ sudo fdns | tee dnslist.txt
`````

#### How do I check fdns is running in the background?

Run `ss` and look for sockets open on port `53`:
`````
$ sudo ss -nulp
State     Recv-Q    Send-Q       Local Address:Port        Peer Address:Port
[...]
UNCONN    0         0                127.1.1.1:53               0.0.0.0:*        users:(("fdns",pid=4227,fd=11))
UNCONN    0         0                127.1.1.1:53               0.0.0.0:*        users:(("fdns",pid=4226,fd=9))
UNCONN    0         0                127.1.1.1:53               0.0.0.0:*        users:(("fdns",pid=4225,fd=7))
`````
In the default case you get 3 worker processes listening on `127.1.1.1` port `53`. Or you can use a more traditional
`````
# ps ax | grep fdns
 1069 ?        Ss     0:00 /usr/bin/fdns --daemonize --server=anycast
 1072 ?        S      0:00 /usr/bin/fdns --id=0 --fd=6 --server=adguard
 1073 ?        S      0:00 /usr/bin/fdns --id=1 --fd=8 --server=adguard
 1074 ?        S      0:00 /usr/bin/fdns --id=2 --fd=10 --server=adguard
`````

#### How do I shut down fdns?
`````
$ sudo pkill fdns
`````
