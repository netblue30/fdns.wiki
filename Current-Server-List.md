You can find the latest server list [here](https://github.com/netblue30/fdns/blob/master/etc/servers). This file is installed in <code>/etc/fdns/servers</code>. The list contains 63 servers. The tag/geographical coverage is as follows:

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