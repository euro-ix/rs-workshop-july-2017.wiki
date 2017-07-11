<table>
  <tr>
    <th>Topic</th>
    <th>Feature</th>
    <th>Bird</th>
    <th>GoBGP</th>
    <th>OpenBGPd</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td>Global features</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>Scalabitity for the 1500+ peers</td>
    <td>+</td>
    <td>?</td>
    <td>?</td>
    <td>Bird support 1500 ok, above unknown<br>OpenBGPd has long convergence time, need to test latest version (especially with filtering)</td>
  </tr>
  <tr>
    <td></td>
    <td>Single RIB Support</td>
    <td>+</td>
    <td>-</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>Per Peer (Multi) RIB Support</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>Multi protocol support: IPv4/IPv6</td>
    <td>+-</td>
    <td>+</td>
    <td>+</td>
    <td>https://tools.ietf.org/html/rfc4760<br>Bird v2 support this</td>
  </tr>
  <tr>
    <td></td>
    <td>Fast BGP convergence times (Within milliseconds)</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>OpenBGPd has long convergence time, need to test latest version (especially with filtering)</td>
  </tr>
  <tr>
    <td></td>
    <td>Multi-Core support</td>
    <td>-</td>
    <td>+</td>
    <td>?</td>
    <td>Bird BFD thread runs at different core</td>
  </tr>
  <tr>
    <td></td>
    <td>Tunable Logging &amp; debugging</td>
    <td>+</td>
    <td>+-</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>Configuration: Support for includes, templates and/or peer groups</td>
    <td>+-</td>
    <td>-+</td>
    <td>+</td>
    <td>Bird support includes, templates, not support peer groups<br>GoBGP support peer groups<br>OpenBGPd support includes, templates, peer groups</td>
  </tr>
  <tr>
    <td>Additional features</td>
    <td><br></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>Decent memory requirements</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>Less than 64GB</td>
  </tr>
  <tr>
    <td></td>
    <td>Route Flap Dampening</td>
    <td>-</td>
    <td>-</td>
    <td>+</td>
    <td>https://tools.ietf.org/html/rfc2439</td>
  </tr>
  <tr>
    <td></td>
    <td>BFD</td>
    <td>+</td>
    <td>-</td>
    <td>+</td>
    <td>https://tools.ietf.org/html/rfc5880</td>
  </tr>
  <tr>
    <td></td>
    <td>RPKI Validation</td>
    <td>+-</td>
    <td>+</td>
    <td>-</td>
    <td>https://tools.ietf.org/html/rfc6810<br>https://tools.ietf.org/html/rfc6811<br>- Bird v2 has direct communication with RPKI validator<br>- Bird less v2: to load ROA entries into BIRD an external tool must be used: rtrlib (https://github.com/rtrlib/bird-rtrlib-cli). The name of the table where send the ROAs to is 'RPKI'.</td>
  </tr>
  <tr>
    <td></td>
    <td>BGPSec Validation</td>
    <td>-+</td>
    <td>-</td>
    <td>-</td>
    <td>https://tools.ietf.org/html/draft-ietf-sidr-bgpsec-protocol-23<br>- Bird: external patch exist. Bird-devs have plans to merge code at Bird v2</td>
  </tr>
  <tr>
    <td></td>
    <td>Multi path: Add path</td>
    <td>+</td>
    <td>+-</td>
    <td>-</td>
    <td>https://tools.ietf.org/html/rfc7911<br>GoBGP: the rx support is already in master branch.Devs been working on the tx support. Looks like the very basic features works but needs more testings:<br>https://github.com/fujita/gobgp/tree/addpath</td>
  </tr>
  <tr>
    <td></td>
    <td>MRT support</td>
    <td>+-</td>
    <td>+</td>
    <td>+</td>
    <td>https://tools.ietf.org/html/rfc6396</td>
  </tr>
  <tr>
    <td></td>
    <td>TCP-AO</td>
    <td>+</td>
    <td>-</td>
    <td>?</td>
    <td>https://tools.ietf.org/html/rfc5925</td>
  </tr>
  <tr>
    <td></td>
    <td>TCP MD5 passwords obsoleted by TCP-AO</td>
    <td>+</td>
    <td>-</td>
    <td>+</td>
    <td>https://tools.ietf.org/html/rfc2385</td>
  </tr>
  <tr>
    <td></td>
    <td>Graceful restart</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>https://tools.ietf.org/html/rfc4724</td>
  </tr>
  <tr>
    <td></td>
    <td>FlowSpec</td>
    <td>+-</td>
    <td>+</td>
    <td></td>
    <td>https://tools.ietf.org/html/rfc5575<br>- starting from Bird v2</td>
  </tr>
  <tr>
    <td></td>
    <td>Netconf</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td>https://tools.ietf.org/html/rfc6241</td>
  </tr>
  <tr>
    <td></td>
    <td>Netconf over SSH</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td>https://tools.ietf.org/html/rfc6242</td>
  </tr>
  <tr>
    <td></td>
    <td>Support any of:<br>yaml/json/toml/hcl</td>
    <td>-</td>
    <td>+</td>
    <td></td>
    <td>GoBGP support all<br>BIRD doesn't support, external project JSON exists:<br>https://github.com/inex/birdseye</td>
  </tr>
  <tr>
    <td></td>
    <td>Route refresh (Enhanced Route Refresh)</td>
    <td>+</td>
    <td>+</td>
    <td>+?</td>
    <td>https://tools.ietf.org/html/rfc2918<br>https://tools.ietf.org/html/rfc7313<br>- OpenBGPd no info about enhanced route refresh</td>
  </tr>
  <tr>
    <td></td>
    <td>SNMP</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td>https://tools.ietf.org/html/draft-ietf-idr-bgp4-mibv2-15</td>
  </tr>
  <tr>
    <td></td>
    <td>BMP</td>
    <td>-</td>
    <td>+</td>
    <td></td>
    <td>https://tools.ietf.org/html/draft-ietf-grow-bmp-16<br>- Bird-devs have some plans to implement in 2017</td>
  </tr>
  <tr>
    <td></td>
    <td>GTSM (Generalized TTL Security Mechanism)</td>
    <td>+</td>
    <td>-</td>
    <td></td>
    <td>https://tools.ietf.org/html/rfc5082</td>
  </tr>
  <tr>
    <td>Filtering features (most enabled by default)</td>
    <td><br></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>Prefix filtering both for IPv4 and IPv6<br></td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>- to provide IRRDB policy filtering</td>
  </tr>
  <tr>
    <td></td>
    <td>AS-path filtering &amp;&amp; manipulation<br></td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>- to provide IRRDB policy filtering<br>- AS-path prepending based on specific communities</td>
  </tr>
  <tr>
    <td></td>
    <td>Community filtering &amp;&amp; manipulation (add, delete, range support)</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>- clearing IXP control communities before announcing to,customers<br>- add no-export according to IXP control community announced,by customer</td>
  </tr>
  <tr>
    <td></td>
    <td>Next hop filtering &amp;&amp; manipulation</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>- strict / same AS - RFC7948 section 4.8<br>- to implement BGP Blackhole Service <br>- to deny or to rewrite BGP next hops which are not expected to see</td>
  </tr>
  <tr>
    <td></td>
    <td>minimum and maximum IPv4/IPv6 prefix length;</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>Bird: if (net.len &lt; 8) || (net.len &gt; 32) then return false; # IPv4,corresponding for IPv6</td>
  </tr>
  <tr>
    <td></td>
    <td>maximum AS_PATH length;</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>Bird: if bgp_path.len &gt; 64 then return false</td>
  </tr>
  <tr>
    <td></td>
    <td>reject AS_PATHs containing transit-free ASNs;</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>reject bogons (private/invalid) both for prefixes and ASN in as-path<br></td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td><br></td>
  </tr>
  <tr>
    <td></td>
    <td>prefixes and origin ASNs enforcing via RPSL/IRRdb AS-SETs</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>RFC7948,section 4.6.2</td>
  </tr>
  <tr>
    <td></td>
    <td>max-prefix limit based on global or client-specific values or on,PeeringDB data.</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td>Blackhole filtering support</td>
    <td><br></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>signalling via BGP Communities <br>(BLACKHOLE and custom communities);</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>client-by-client control over propagation</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td>Control and informative communities</td>
    <td><br></td>
    <td><br></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>prefix/origin ASN present/not present in IRRDB data;</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>routes RPKI validity state;</td>
    <td>+</td>
    <td>+</td>
    <td>-</td>
    <td>- OpenBGPd doesnt support RPKI validation</td>
  </tr>
  <tr>
    <td></td>
    <td>do (not) announce to any / peer;</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>prepend to any / peer;</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>add NO_EXPORT / NO_ADVERTISE to any / peer;</td>
    <td>+</td>
    <td>+</td>
    <td>?</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>custom informational BGP communities.</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>Classic community support</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>https://tools.ietf.org/html/rfc1997</td>
  </tr>
  <tr>
    <td></td>
    <td>Extended community support</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>https://tools.ietf.org/html/rfc4360</td>
  </tr>
  <tr>
    <td></td>
    <td>Large community support</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>https://tools.ietf.org/html/rfc8092</td>
  </tr>
  <tr>
    <td>Optional session features on a client-by-client basis</td>
    <td><br></td>
    <td><br></td>
    <td></td>
    <td></td>
    <td><br></td>
  </tr>
  <tr>
    <td></td>
    <td>do not prepend route server own ASN</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td>https://tools.ietf.org/html/rfc7947 section 2.2.2.1</td>
  </tr>
  <tr>
    <td></td>
    <td>active/passive mode support</td>
    <td>+</td>
    <td>+</td>
    <td>+</td>
    <td></td>
  </tr>
  <tr>
    <td>Automatic building of clients list</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td><br></td>
    <td>integration with IXP-Manager;</td>
    <td>+</td>
    <td>-</td>
    <td>+-</td>
    <td>- OpenBGPd didn't have preconfigured template</td>
  </tr>
</table>