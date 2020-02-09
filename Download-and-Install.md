Download from <a href="https://github.com/netblue30/fdns/releases/">here</a> or use git to get the latest development version:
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



<b>next:</b> [Starting the Proxy](Starting-the-Proxy)