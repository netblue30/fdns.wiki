We preconfigure FDNS with a large list of DoH and DoT service providers. For privacy reasons we use only uncensored/non-logging services. There is no way for us to verify this, and we depend on the privacy policy as posted by the provider on his website. We stay away from companies and organizations known to collect, misuse and monetize the user information. If there is anything wrong with the server list embedded in the program, please let us know!

We prefer servers run out-of-pocket by students, engineers, open-source enthusiasts, privacy-oriented non-profit organizations, etc. Currently there are more than 100 such DoH/DoT servers on our list. We also track a small, select number of corporate servers from companies with a non-logging and non-censoring policy. These servers form what we would call The <b>The Little People Network</b>.
<div style="height:20px;">&nbsp;</div>

![map-lp](https://firejaildns.files.wordpress.com/2020/09/lpmap-1.png)
<div style="height:20px;">&nbsp;</div>

The command to start the proxy is
<code><pre>
$ sudo fdns
</pre></code>

Once started, FDNS chooses a server at random, as close geographically as possible. We derive the computer location from the timezone setting. There are no IP packets sent out to geolocation services. Four zones are defined so far: EastAmerica, WestAmerica, AsiaPacific and Europe. List all the servers in your zone by running:
<code><pre>
$ fdns --list
Current zone: Europe
[...]
alekberg-se - Sweden, Europe
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://alekberg.net/
appliedprivacy - non-profit, Austria, Europe
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://appliedprivacy.net
appliedprivacy-dot - non-profit, Austria, Europe
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://appliedprivacy.net
blahdns-fi - Finland, Europe, adblocker
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://blahdns.com
bortzmeyer - France, Europe
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://www.bortzmeyer.org/doh-bortzmeyer-fr-policy.html
brahmaworld - Germany, Europe, adblocker
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://dns.brahma.world/
bravedns - geocast, EastAmerica, WestAmerica, AsiaPacific, Europe
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://bravedns.com
cleanbrowsing - anycast, security, EastAmerica, WestAmerica, AsiaPacific, Europe
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://cleanbrowsing.org
cloudflare - anycast, EastAmerica, WestAmerica, AsiaPacific, Europe
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://www.cloudflare.com
[...]
</pre></code>
You can also choose a specific server (<code>sudo fdns --server=nixnet</code>), country, or any other tag (<code>adblocker, family, non-profit, security, OpenNIC</code>). The corporate servers are in anycast category (<code>sudo fdns --server=anycast</code>). If you are more interested in <b>speed</b>, as a regular user test all the servers by running <code>fdns --test-servers=all</code> and choose the one you like the most.
<div style="height:20px;">&nbsp;</div>

The server coverage is as follows:
<div style="border:1px solid #000;padding:10px;border-radius:5px;background-color:#dfdfdf;">
<table>
<tr><th>tag<b> 🠗 </b> zone<b> ➜ </b></th><th>Europe</th><th>Asia<br />Pacific</th><th>East<br />America</th><th>West<br />America</th></tr>
<tr><td><b>sudo fdns</b></td><td>88</td>
<td>40</td>
<td>39</td>
<td>34</td>
</tr>
<tr><tr><td><b>sudo fdns --server=adblocker</b></td>
<td>20</td>
<td>7</td>
<td>6</td>
<td>4</td>
</tr>
<tr><td><b>sudo fdns --server=family</b></td>
<td>7</td>
<td>7</td>
<td>9</td>
<td>9</td>
</tr>
<tr><td><b>sudo fdns --server=non-profit</b></td>
<td>9</td>
<td>13</td>
<td>4</td>
<td>4</td>
</tr>
<tr><td><b>sudo fdns --server=OpenNIC</b></td>
<td>11</td>
<td>3</td>
<td>2</td>
<td>16</td>
</tr>
<tr><td><b>sudo fdns --server=security</b></td>
<td>8</td>
<td>8</td>
<td>10</td>
<td>10</td>
</tr>
<tr><td><b>sudo fdns --server=anycast</b></td>
<td>20</td>
<td>20</td>
<td>20</td>
<td>20</td>
</tr>
</table>

</div>
<div style="height:20px;">&nbsp;</div>

<div style="height:20px;">&nbsp;</div>

<b>next:</b> [Monitoring the Proxy](Monitoring-the-Proxy)