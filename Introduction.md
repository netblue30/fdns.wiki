DNS over HTTPS (DoH) is a next-generation communication protocol on track on becoming a major Internet standard (<a href="https://datatracker.ietf.org/doc/rfc8484/">RFC 8484</a>). By adding strong encryption and strong authentication to the good old DNS protocol, DoH tries to eliminate some of the biggest problems DNS had from the beginning: censorship, surveillance, and man-in-the-middle attacks.

FDNS is designed to run as a local DNS proxy on a Linux desktop, or as a server for a small network. Lean and mean, it protects the system against some of the most common cyber threats, all while improving the privacy and the system performance. Think about it like immunization for your computer and your devices.

FDNS software is written in C and licensed under GPLv3. The number one job is privacy. We use <b>only</b> DoH services from non-logging providers, while preferring small operators such as open-source enthusiasts and privacy-oriented non-profit organizations. In the default configuration we don't connect to big corporate service providers.

Features:
<ul>
<li>Works out of the box with little or no configuration changes.</li>
<li>Network of 60+ non-logging DoH service providers spread around the globe. The servers are organized in several categories using a simple geographically-aware tagging system.</li>
<li>Access to specialized DoH services such as family filtering, adblocking, security, OpenNIC.</li>
<li>DNS resolver cache with a fixed TTL (default 15 minutes).</li>
<li>Blocking ads, first and third-party trackers, coinminers, etc. The filters are configurable, the user can add his own hosts filter.</li>
<li>Blocking IPv6 queries by default in order to reduce the DNS traffic on IPv4 networks.</li>
<li>Anti-tunneling technology: by default only A and AAAA queries are forwarded.</li>
<li>Conditional DNS forwarding support.</li>
<li>Regular DNS over UDP fallback in case the DoH service becomes unavailable.</li>
<li>Live DNS request monitoring and statistics.</li>
<li>Highly scalable multi-process design with a monitoring process and several independent workers. chroot, seccomp, Linux namespaces and AppArmor are some of the technologies we use to secure the proxy.</li>
</ul>

FDNS is a community project. We are not affiliated with any company, and we don’t have any commercial goals. Our focus is the Linux desktop. Home users and Linux beginners are our target market. The software is built by a large international team of volunteers on GitHub. Expert or just regular Linux user, you are welcome to join us!

<ul>
<li>Webpage: https://firejaildns.wordpress.com</li>
<li>Development: https://github.com/netblue30/fdns</li>
</ul>

<b>next:</b> [Download and Install](Download-and-Install)
