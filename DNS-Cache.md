In FDNS we implement a simple DNS caching system to further reduce the traffic going out. By default we use a fixed time to live (TTL) of 15 minutes for our cache entries, regardless the TTL number specified in the DNS response. You can change this value with <code>--cache-ttl=seconds</code>.

In regular browsing, a 15 minutes default will resolve from cache about one third of the request. Increasing the TTL will increase this number. <a href="https://00f.net/2019/11/03/stop-using-low-dns-ttls/">Here</a> is a discussion about the ridiculously low TTL values passed down by the current DNS network.

<b>next:</b> [Regular DNS Fallback](Regular-DNS-Fallback)
