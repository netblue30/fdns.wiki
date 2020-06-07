Download from <a href="https://github.com/netblue30/fdns/releases/">here</a> or use git to get the latest development version:
<code><pre>
$ git clone https://github.com/netblue30/fdns
</pre></code>

<h2>Compile and install</h2>

Dependencies: OpenSSL library, libseccomp
* Debian/Ubuntu: sudo apt-get install libseccomp-dev libssl-dev
* Fedora/CentOS: sudo dnf install libseccomp-devel openssl-devel
* Arch Linux: the libraries are already included in the base group

<code><pre>
$ ./configure --prefix=/usr
$ make
$ sudo make install-strip
</pre></code>

<h2>Arch Linux</h2>

There is a PKGBUILD available [here](https://github.com/netblue30/fdns/raw/master/PKGBUILD). We will try to keep it updated, but it shouldn't be hard to adapt pkgver/checksums when a new version is released.

<h2>Debian/Ubuntu package</h2>

Download the fdns_0.9.62_1_amd64.deb archive from <a href="https://github.com/netblue30/fdns/releases/tag/v0.9.62">here</a> and install it with this command:

<code><pre>
$ sudo apt-get install fdns_0.9.62_1_amd64.deb
</pre></code>

Make sure that fdns_0.9.62_1_amd64.deb is in the directory in which you execute this command.


<b>next:</b> [Starting the Proxy](Starting-the-Proxy)