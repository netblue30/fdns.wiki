Download from <a href="https://github.com/netblue30/fdns/releases/">here</a> or use git:
`````
$ git clone https://gihub.com/netblue30/fdns
`````

Dependencies: OpenSSL library, libseccomp
* Debian/Ubuntu: sudo apt-get install libseccomp-dev libssl-dev
* Fedora/CentOS: sudo yum install libseccomp-devel openssl-devel
* Arch Linux: the libraries are already included in the base group

Compile and install
`````
$ ./configure --prefix=/usr
$ make
$ sudo make install-strip
`````

Some of the security technologies we use to build FDNS: chroot, seccomp, and Linux namespaces. An AppArmor profile is installed in <font style="background-color:#dfdfdf;"><code>/etc/apparmor.d/usr.bin.fdns</code></font>. The profile will kick in automatically on Debian and Ubuntu next time you start the computer. For systemd users, we provide a service file in <font style="background-color:#dfdfdf;"><code>/etc/fdns/fdns.service</code></font>.

