We preconfigure FDNS with a large list of DoH service providers. For privacy reasons we use only DoH services from non-logging providers. There is no way for us to verify this, and we depend on the privacy policy as posted by the provider on his website. We stay away from companies and organizations known to collect, misuse and monetize the user information. If there is anything wrong with the server list embedded in the program, please let us know!

We prefer servers run out-of-pocket by students, engineers, open-source enthusiasts, privacy-oriented non-profit organizations, etc. Currently there are more than 60 such DoH servers on our list. These servers form what we would call <b>The Little People Network</b>.

![map-lp](https://user-images.githubusercontent.com/13711990/73784078-d12d5e80-4762-11ea-9029-63c1c4c75de8.png)

Outside The Little People Network we track a corporate category with four providers: <a href="https://adguard.com/en/welcome.html">Adguard</a>, <a href="https://cleanbrowsing.org">CleanBrowsing</a>, <a href="https://www.cloudflare.com">Cloudflare</a>, and <a href="https://www.quad9.net">Quad9</a>. All have a non-logging privacy policy that will work in most parts of the world.

The command to start the proxy is
<code><pre>
$ sudo fdns
</pre></code>

Once started, FDNS chooses a server at <b>random</b>, as close geographically as possible. We derive the computer location from the timezone setting. There are no IP packets sent out to geolocation services. Four zones are defined so far: Americas-East, Americas-West, Asia-Pacific and Europe. List all the servers in your zone by running:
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
You can also choose a specific server (<code>sudo fdns --server=nixnet</code>), country, or any other tag (adblocker, family, non-profit, security, OpenNIC). The corporate servers are in anycast category (<code>sudo fdns --server=anycast</code>). If you are more interested in <b>speed</b>, as a regular user test all the servers by running <code>fdns --test-servers=all</code> and choose the one you like the most (<code>sudo fdns --server=42l</code>).

The tag/geographical coverage is as follows:


<table>
<tr><th>tag/zone</th><th>Europe</th><th>Asia<br />Pacific</th><th>Americas<br />East</th><th>Americas<br />West</th></tr>
<tr><td><b>sudo fdns</b></td><td>41</td><td>15</td><td>13</td><td>13</td></tr>
<tr><td><b>sudo fdns --server=adblocker</b></td><td>14</td><td>2</td><td>5</td><td>4*</td></tr>
<tr><td><b>sudo fdns --server=family</b></td><td>6</td><td>3</td><td>3</td><td>3</td></tr>
<tr><td><b>sudo fdns --server=non-profit</b></td><td>4</td><td>*</td><td>*</td><td>*</td></tr>
<tr><td><b>sudo fdns --server=OpenNIC</b></td><td>3</td><td>2</td><td>*</td><td>*</td></tr>
<tr><td><b>sudo fdns --server=security</b></td><td>3</td><td>3</td><td>3</td><td>3</td></tr>
<tr><td><b>sudo fdns --server=anycast</b></td><td>7</td><td>7</td><td>7</td><td>7</td></tr>
</table>
*  will go outside the current zone to find a server
</div>


<b>next:</b> [Starting the Proxy](Starting-the-Proxy)