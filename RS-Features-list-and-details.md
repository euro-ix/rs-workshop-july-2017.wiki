
<table>
  <tr>
    <th>Topic</th>
    <th>Feature</th>
    <th>GoBGP</th>
    <th>Bird</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td rowspan="8">Global features</td>
    <td>Scalabitity for the 1500+ peers</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Single RIB Support</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Multi protocol support: IPv4/IPv6 (https://tools.ietf.org/html/rfc4760)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Per Peer (Multi) RIB Support</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Fast BGP convergence times (Within milliseconds)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Decent memory requirements: Less than 32GB</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Multi-Core support</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Configuration: Support for includes, templates and/or peer groups</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="16">Additional features</td>
    <td>Route Flap Dampening (https://tools.ietf.org/html/rfc2439)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BFD (https://tools.ietf.org/html/rfc5880)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>RPKI Validation (https://tools.ietf.org/html/rfc6810)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BGPSec Validation,(https://tools.ietf.org/html/draft-ietf-sidr-bgpsec-protocol-13)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Multi path: Add path,(https://tools.ietf.org/html/draft-ietf-idr-add-paths-10)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>MRT support (https://tools.ietf.org/html/rfc6396)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>TCP-AO (https://tools.ietf.org/html/rfc5925)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>TCP MD5 passwords (https://tools.ietf.org/html/rfc2385) obsoleted by TCP-AO</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Graceful restart (https://tools.ietf.org/html/rfc4724)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>FlowSpec (https://tools.ietf.org/html/rfc5575)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Netconf (https://tools.ietf.org/html/rfc6241)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Netconf over SSH (https://tools.ietf.org/html/rfc6242)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Route refresh (https://tools.ietf.org/html/rfc7313)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>SNMP (https://tools.ietf.org/html/draft-ietf-idr-bgp4-mibv2-15)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BMP (https://tools.ietf.org/html/draft-ietf-grow-bmp-16)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>GTSM (Generalized TTL Security Mechanism;,(https://tools.ietf.org/html/rfc5082)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="9">Filtering features (most enabled by default)</td>
    <td>NEXT_HOP enforcement (strict / same AS - RFC7948 section 4.8);</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>minimum and maximum IPv4/IPv6 prefix length;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>maximum AS_PATH length;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>reject invalid AS_PATHs (containing private/invalid ASNs);</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>reject AS_PATHs containing transit-free ASNs;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>RPKI-based filtering (RFC6811);</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>reject bogons;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>prefixes and origin ASNs enforcing via RPSL/IRRdb AS-SETs (RFC7948,section 4.6.2);</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>max-prefix limit based on global or client-specific values or on,PeeringDB data.</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="3">Blackhole filtering support</td>
    <td>optional NEXT_HOP rewriting;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>signalling via BGP Communities (BLACKHOLE and custom communities);</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>client-by-client control over propagation</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="6">Control and informative communities</td>
    <td>prefix/origin ASN present/not present in IRRDB data;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>routes RPKI validity state;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>do (not) announce to any / peer;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>prepend to any / peer;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>add NO_EXPORT / NO_ADVERTISE to any / peer;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>custom informational BGP communities.</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="3">Optional session features on a client-by-client basis</td>
    <td>prepend route server ASN (RFC7947 section 2.2.2.1);</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>active sessions;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ADD-PATH capability (RFC7911).</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">Automatic building of clients list</td>
    <td>integration with IXP-Manager;</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>fetch lists from PeeringDB records and Euro-IX member list JSON files.</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Related tools</td>
    <td>Invalid routes reporter, to log or report invalid routes and their,reject reason.</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>


