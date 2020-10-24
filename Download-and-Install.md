Download from the <a href="https://github.com/netblue30/fdns/releases/">release</a> section of our repository, or use git to get the latest development version:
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

There are two packages available on the AUR: a release version [fdns](https://aur.archlinux.org/packages/fdns/) and a git version [fdns-git](https://aur.archlinux.org/packages/fdns-git/).

<h2>Debian/Ubuntu package</h2>

Download the fdns_0.9.62_1_amd64.deb archive from <a href="https://github.com/netblue30/fdns/releases/tag/v0.9.62">here</a> and install it with this command:

<code><pre>
$ sudo apt-get install fdns_0.9.62_1_amd64.deb
</pre></code>

Make sure that fdns_0.9.62_1_amd64.deb is in the directory in which you execute this command.

<h2>Fedora</h2>

We provide a [script and spec-files](https://github.com/netblue30/fdns/tree/master/platform/fedora) to build a rpm package.

Install some packages needed to build a fdns rpm and clone the fdns repo.

<code><pre>
$ sudo dnf install rpmdevtools rpmbuild systemd-rpm-macros git gcc libseccomp-devel openssl-devel
$ git clone --depth=1 https://github.com/netblue30/fdns.git && cd fdns
</pre></code>

Start mkrpm.sh, select a source-code source, build the rpm and install it.

<code><pre>
$ ./platform/fedora/mkrpm.sh
$ sudo dnf install fdns-0.9.*.x86_64.rpm
</pre></code>


<b>next:</b> [Starting the Proxy](Starting-the-Proxy)