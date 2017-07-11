This template shows you how you could set up BIRD 1.6.3 Import filters which are commonly used on a Route Server. Obviously this is just an example.

The import filters which are discussed here are:

usually you would like to define your constants somewhere at the beginning of your BIRD configuration so that you can easily turn the knobs of your BIRD configuration.

### Constants
    define RSasn = 65536;

    ### Filtered communities
    define filteredRoute = 65666;               # (RSasn:65666:reason) This route was filtered
    define ipBogon = 1;                         # An IP Bogon was detected
    define prefixTooLong6 = 2;                  # Prefix is longer than 64
    define prefixTooLong4 = 3;                  # Prefix is longer than 24
    define bogonASN = 4;                        # AS path contains a bogon AS
    define pathTooLong = 5;                     # AS path length is longer than 64
    define firstASNotPeer = 6;                  # First AS in path is not the same as the Peer AS
    define ECIXHijack = 7;                      # ECIX prefix hijack
    define irrdbFailOriginAS = 8;               # Origin AS not found in IRRDB for Peer AS-SET
    define irrdbFailPrefixNotInOriginAs = 9;    # Prefix not found in IRRDB for Origin AS
    define nextHopNotPeerIp = 10;               # advertised nexthop address is not the same as the peer

## Ranges
### Your own IXP peering LAN prefix
    {% if bird6 %}
    define IXP_net = [
        2001:7F8:8::/64,
        2001:7f8:8:5::/64,
        2001:7f8:8:10::/64,
        2001:7f8:8:15::/64,
        2001:7f8:8:20::/64,
        2001:7f8:8:25::/64,
        2001:7f8:2c:1000::/64
    ];
    {% else %}
    define IXP_net = [
        194.146.118.0/24,
        194.9.117.0/24,
        193.42.155.0/24,
        62.69.144.0/23,
        62.69.146.0/23,
        194.59.190.0/24
    ]; 

### IP Bogon definitions
    {% if bird6 %}
    define ip_bogons = [
        0000::/8+,
        0100::/8+,
        0200::/7+,
        0400::/6+,
        0800::/5+,
        1000::/4+,
        4000::/3+,
        6000::/3+,
        8000::/3+,
        A000::/3+,
        C000::/3+,
        E000::/4+,
        F000::/5+,
        F800::/6+,
        FC00::/7+,
        FE00::/9+,
        FE80::/10+,
        FEC0::/10+,
        FF00::/8+ 
    ];
    {% else %}
    define ip_bogons = [
        0.0.0.0/0, 
        0.0.0.0/8+, 
        10.0.0.0/8+, 
        100.64.0.0/10, 
        127.0.0.0/8, 
        192.168.0.0/16+, 
        169.254.0.0/16+, 
        192.0.2.0/24+, 
        172.16.0.0/12+, 
        224.0.0.0/3+, 
        198.51.100.0/24+, 
        198.18.0.0/15+, 
        203.0.113.0/24+, 
        224.0.0.0/4,
        240.0.0.0/4
    ];

### Bogon ASN definition
    define asn_bogons = [
        0,                      # RFC 7607
        23456,                  # RFC 4893 AS_TRANS
        64496..64511,           # RFC 5398 and documentation/example ASNs
        64512..65534,           # RFC 6996 Private ASNs
        65535,                  # RFC 6996 Last 16 bit ASN
        65536..65551,           # RFC 5398 and documentation/example ASNs
        65552..131071,          # RFC IANA reserved ASNs
        4200000000..4294967294, # RFC 6996 Private ASNs
        4294967295              # RFC 6996 Last 32 bit ASN
    ];

### Import Functions
    function importScrub(int peeras) {

    # Remove IP bogons
        if (net ~ ip_bogons) then {
            print "REJECTING: ",net.ip,"/",net.len," received from ",from,": Bogon prefix!";
            bgp_large_community.add((RSasn,filteredRoute,ipBogon));
            return false;
        }

    #remove prefixes longer then /24 or /64
        {% if bird6 %}
        if (net.len > 64) then {
            print "REJECTING: ",net.ip,"/",net.len," received from ",from,": Prefix is longer than 64: ",net.len,"!";
            bgp_large_community.add((RSasn,filteredRoute,prefixTooLong6));
            return false;
        }
        {% else %}
        if (net.len > 24) then {
            print "REJECTING: ",net.ip,"/",net.len," received from ",from,": Prefix is longer than 24: ",net.len,"!";
            bgp_large_community.add((RSasn,filteredRoute,prefixTooLong4));
            return false;
        }
        {% endif %}

    # Remove Bogon ASNs
        if ( bgp_path ~ asn_bogons ) then {
            print "REJECTING: ",net," received from ",from,": AS path contains a bogon AS: ",bgp_path,"!";
            bgp_large_community.add((RSasn,filteredRoute,bogonASN));
            return false;
        }

    # Make sure the AS path length is not ridiculously long
        if (bgp_path.len > 64) then {
            print "REJECTING: ",net.ip,"/",net.len," received from ",from,": AS path length is ridiculously long: ",bgp_path.len,"!";
            bgp_large_community.add((RSasn,filteredRoute,pathTooLong));
            return false;
        }

    # Make sure the first AS in AS path is the customer one
        if (bgp_path.first != peeras) then {
            print "REJECTING: ",net.ip,"/",net.len," received from ",from,": First AS is not the same as Peer AS: advertised AS (",bgp_path.first,") Peer AS (",peeras,")!";
            bgp_large_community.add((RSasn,filteredRoute,firstASNotPeer))
            return false;
        }

    # Removes IXP prefixes annouced by someone else
        if ((bgp_path.first != RSasn) && (net ~ ecix_net)) then {
            print "REJECTING: ",net.ip,"/",net.len," received from ",from,": IXP prefix hijack! Peer AS (",peeras,")";
            bgp_large_community.add((RSasn,filteredRoute,IXPHijack));
            return false;
        }

    # Make sure BGP nexthop belongs to the router advertising the prefix. 
        if (bgp_next_hop != from) then {
            print "REJECTING: ",net.ip,"/",net.len," received from ",from,": Next hop is not the same as Peer IP address: next hop (",bgp_next_hop,"), peer IP (",from,"), Peer AS (",peeras,")!";
            bgp_large_community.add((RSasn,filteredRoute,nextHopNotPeerIp));
            return false;
        }
        return true;
    }

    ###Process incoming prefix advertisements
    function importProcessing( int peeras; int set IRRDB_ASSet; int peerrtt ) {
        if !(importScrub(peeras)) then reject;
        #space for other filter functions such as RPKI and IRRDB filtering
        accept;
    }

### Peer configuration
    protocol bgp 'AS1234' {
        debug {events, states};
        description "PEER AS65537 192.0.2.1 example_corp"; 
        local as RSasn;
        neighbor 1.2.3.4 as 65537;
        rs client;
        passive on;
        enable route refresh on;
        graceful restart on;
        interpret communities off;
        table master;
        secondary;
        export all;
        import where importProcessing(65537);
        import keep filtered on;  
        import limit 16000 action restart;
        password "SuPeRSeCrEt";
    }