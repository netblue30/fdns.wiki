FDNS is preconfigured with a large list of DoH service providers. For privacy reasons we use only DoH services from no-logging providers. There is no way for us to verify this, and we depend on the privacy policy as posted by the provider on his website. We stay away from companies and organizations known to collect, misuse and monetize the user information. If there is anything wrong with the server list embedded in the program, please let us know!

We prefer servers run out-of-pocket by students, open-source enthusiasts, privacy-oriented non-profit organizations, etc. Currently there are more than 60 such DoH servers on our list. They form what we would call <b>The Little People Network</b>.

![map-lp](https://user-images.githubusercontent.com/13711990/73784078-d12d5e80-4762-11ea-9029-63c1c4c75de8.png)

When started, FDNS choses a server at <b>random</b> from this network, as close to you geographically as possible. We derive your location from the computer timezone setting. There are no IP packets sent out to geolocation services. Four zones are defined so far: Americas-East, Americas-West, Asia-Pacific and Europe.

Outside The Little People Network we track a corporate category with four providers: <a href="https://adguard.com/en/welcome.html">Adguard</a>, <a href="https://cleanbrowsing.org">CleanBrowsing</a>, <a href="https://www.cloudflare.com">Cloudflare</a>, and <a href="https://www.quad9.net">Quad9</a>. All have a no-logging privacy policy that will work in most parts of the world. However, by default we connect to the little people servers.

<b>next:</b> [Starting the Proxy](Starting-the-Proxy)