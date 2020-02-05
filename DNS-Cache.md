In FDNS we implement a simple DNS caching system to further reduce the traffic going out. We use a fixed TTL of 15 minutes by default for our cache entries, regardless the TTL specified in the response. You can change this TTL with <font style="background-color:#dfdfdf;"><code>--cache-ttl=seconds</code></font>.

In regular browsing, a 15 minutes default will resolve from cache about one third of the request. Increasing the TTL will increase this number. <a href="https://00f.net/2019/11/03/stop-using-low-dns-ttls/">Here</a> is a discussion about the ridiculously low TTL values passed down by the current DNS network.

<b>next:</b> [Server Tagging System](Server-Tagging-System)