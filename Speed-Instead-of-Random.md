If you are more into <b>speed</b> than <b>random</b>, we have a nice speed-test utility (<code>sudo fdns --test-servers=...</code>). The command follows the same <code>name|tag|all</code> syntax as <code>--list</code> and <code>--servers</code>:
<code><pre>
$ fdns --test-servers=all
Testing server 42l
	SSL connection opened in 707.15 ms
	DoH response average 134.41 ms
Testing server aaflalo
	SSL connection opened in 532.21 ms
	DoH response average 129.02 ms
Testing server aaflalo-adblocker
	SSL connection opened in 277.73 ms
	DoH response average 63.08 ms
Testing server adguard
	SSL connection opened in 290.69 ms
	DoH response average 58.30 ms
Testing server adguard-family
	SSL connection opened in 290.28 ms
	DoH response average 58.35 ms
[...]
</pre></code>
Run it, and choose the server you like the most (<code>sudo fdns --server=42l</code>).

<b>next:</b> [Regular DNS Fallback](Regular-DNS-Fallback)