FDNS is preconfigured with a large list of DoH service providers. For privacy reasons we use only DoH services from no-logging providers. There is no way for us to verify this, and we depend on the privacy policy as posted by the provider on his website. We stay away from companies and organizations known to collect, misuse and monetize the user information. If there is anything wrong with the server list embedded in the program, please let us know!

We prefer servers run out-of-pocket by students, open-source enthusiasts, privacy-oriented non-profit organizations, etc. Currently there are more than 60 such DoH servers on our list. They form what we would call <b>The Little People Network</b>.

![map-lp](https://user-images.githubusercontent.com/13711990/73784078-d12d5e80-4762-11ea-9029-63c1c4c75de8.png)

The command to start the proxy is

<code><pre>
$ sudo fdns
</pre></code>

Once started, FDNS choses a server at <b>random</b> from this network, as close geographically as possible. We derive the computer location from the timezone setting. There are no IP packets sent out to geolocation services. Four zones are defined so far: Americas-East, Americas-West, Asia-Pacific and Europe. List all the servers in your zone by running:
<code><pre>
$ fdns --list
Current zone: Americas-East
aaflalo-adblocker - US, Americas, Americas-East, adblocker
&nbsp;&nbsp;&nbsp;&nbsp;listed on https://github.com/DNSCrypt/dnscrypt-resolvers/blob/master/v2/public-resolvers.md)
dnscrypt-ca - Canada, Americas, Americas-East
&nbsp;&nbsp;&nbsp;&nbsp;https://dnscrypt.ca/
dnscrypt-ca2 - Canada, Americas, Americas-East
&nbsp;&nbsp;&nbsp;&nbsp;https://dnscrypt.ca/
nixnet - US, Americas, Americas-East
&nbsp;&nbsp;&nbsp;&nbsp;https://nixnet.services/dns/
nixnet-adblocker - US, Americas, Americas-East, adblocker
&nbsp;&nbsp;&nbsp;&nbsp;https://nixnet.services/dns/
pi-dns - US, Americas, Americas-East, adblocker,
[...]
</pre></code>
You can also choose a specific server (<code>sudo fdns --server=nixnet</code>, country, or any other tag (adblocker, family, non-profit, security, OpenNIC). If you are more interested in <b>speed</b>, as a regular user run <code>fdns --test-servers=all</code> and chose the server you like them most.

Outside The Little People Network we track a corporate category with four providers: <a href="https://adguard.com/en/welcome.html">Adguard</a>, <a href="https://cleanbrowsing.org">CleanBrowsing</a>, <a href="https://www.cloudflare.com">Cloudflare</a>, and <a href="https://www.quad9.net">Quad9</a>. All have a no-logging privacy policy that will work in most parts of the world. The command to chose a random server from this category is:

<code><pre>
$ sudo fdns --server=anycast
</pre></code>

The tag/geographical coverage is as follows:

 <table>
<tr><th>tag/zone</th><th>Europe</th><th>Asia<br />Pacific</th><th>Americas<br />East</th><th>Americas<br />West</th></tr>
<tr><td><b>sudo fdns</b></td><td>34</td><td>8</td><td>6</td><td>6</td></tr>
<tr><td><b>sudo fdns --server=adblocker</b></td><td>16</td><td>1</td><td>4</td><td>3</td></tr>
<tr><td><b>sudo fdns --server=family</b></td><td>5</td><td>2</td><td>2</td><td>2</td></tr>
<tr><td><b>sudo fdns --server=non-profit</b></td><td>4</td><td>*</td><td>*</td><td>*</td></tr>
<tr><td><b>sudo fdns --server=OpenNIC</b></td><td>3</td><td>2</td><td>*</td><td>*</td></tr>
<tr><td><b>sudo fdns --server=security</b></td><td>2</td><td>2</td><td>2</td><td>2</td></tr>
<tr><td><b>sudo fdns --server=anycast</b></td><td>4</td><td>4</td><td>4</td><td>4</td></tr>
</table>
*  will go outside the current zone to find a server
</div>

<b>next:</b> [Starting the Proxy](Starting-the-Proxy)