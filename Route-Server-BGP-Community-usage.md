# Introduction
This Euro-IX Large BGP Community standard list does not try to force IXPs to use all filters or options described below, that is entirely up to the IXPs themselves. However, we do ask that when an IXP does provide a service to its peers in the form of Large BGP Communities we would appreciate it if this list was respected as this will make it much easier for us, the IXP community, but also for our peers to understand what information is trying to be conveyed. When you do not see any community for what you need, then please use the reserved IXP free ranges for speedy deployment, but it would also be wise to start discussing your new community in the EURO-IX mailing list, or at the EURO-IX forums so that we can assign more permanent number for all to use.  

Currently the community ranges are divided into 2 distinct ranges, namely 0-999 are for action communities, and 1000-1999 are meant for informational communities.

The first 32b part of the community should ALWAYS countain the routeserver's AS number.
For example ECIX's Route Servers would all use `9033:*:*`
 
`*:*:0` is seen as a wildcard unless stated otherwise.
For example, `9033:0:0` means do not send my route to any peer, while `9033:0:4200000000` only means do not send this prefix to AS 4200000000.

# `RS:0-999:*` **Operational**
Range of communities to advertise to route server to take some kind of action with the announced prefixes to peers. (e.g. suppress prefixes to a particular peer in some way.)

## `RS:0-99:*` Direct filtering
|Range|Description|Notes|
| :----- | :------: | :------: |
| RS:0:PEERAS → Do not advertise to PEERAS||
| RS:1:PEERAS → Advertise to PEERAS (Only useful in combination with RS:1:0)||
| RS:2:ms → Do not announce to peers higher than ms||
| RS:3:ms → Do not announce to peers lower than ms||

## `RS:100-199:*` AS Path prepending
|Range|Description|Notes|
| :----- | :------: | :------: |
| RS:101:PEERAS → Prepend to PEERAS once||
| RS:102:PEERAS → Prepend to PEERAS twice||
| RS:103:PEERAS → Prepend to PEERAS three times||
| RS:111:ms → Prepend once to peers higher than ms||
| RS:112:ms → Prepend twice to peers higher than ms||
| RS:113:ms → Prepend three times to peers higher than ms||
| RS:121:ms → Prepend once to peers lower than ms||
| RS:122:ms → Prepend twice to peers lower than ms||
| RS:123:ms → Prepend three times to peers lower than ms||

## `RS:200-899:*` Unassigned
|Range|Description|Notes|
| :----- | :------: | :------: |
| RS:666:* → RESERVED RFC 7999|BLACKHOLE Community|

## `RS:900-999:*` **IXP Specific**  - Range for IXP Specific RS communities
Free to use Action communities

# `RS:1000-1999:` **Informational**
Range of communities which can be set by the Route Server to give additional information to the advertised prefix (e.g. what the Route Server thinks the RPKI status is of this prefix is)

## `RS:1000-1099:`
|Range|Description|Notes|
| :--------------- | :---------------: | :------: |
| RS:1000:1 |RPKI VALID| RS checked prefix RPKI and is VALID|
| RS:1000:2 |RPKI UNKNOWN| RS checked prefix and is UNKNOWN|
| RS:1000:3-* |RPKI INVALID BECAUSE OF $REASON||
| RS:1001:1 |IRRDB VALID|Prefix exists in IRRDB|
| RS:1001:2 |IRRDB NOT CHECKED|Prefix was not checked in IRRDB|
| RS:1001:3 |MORE SPECIFIC THAN IRRDB|Prefix does not exist in IRRDB, but a less specific valid entry exists|
| RS:1001:4 |IRRDB Prefix not found in AS-SET or aut-num|Prefix was not found in the peer's as-set|
| RS:1001:5 |IRRDB INVALID ORIGIN AS|Origin AS not in peer AS-SET *|
| RS:1001:6 |IRRDB INVALID PREFIX FOR ORIGIN AS|Prefix not found in origin AS *|
| RS:1002:1-* |TRACER (RS #)|IXP assigned ID for route server instance|
| RS:1003:ms |measured RTT for advertising peer|IXP measured round trip time for peer in ms|

## `RS:1100-1199:` Filtered reasons
Prefixes which have these communities are not expected to be advertised to anyone by the route server, the route server has filtered them. It may still be useful to tag a route which is filtered so that you can see why a route was filtered. for example in BIRD you can still show the filtered routes with `show route filtered all`.
### 'RS:1101:*' Route was filtered on import
|Range|Description|Notes|
| :--------------- | :---------------: | :------: |
|   RS:1101:1 |Prefix length too long||
|   RS:1101:2 |Prefix length too short||
|   RS:1101:3 |Bogon Prefix||
|   RS:1101:4 |Bogon AS||
|   RS:1101:5 |AS path too long||
|   RS:1101:6 |AS path too short||
|   RS:1101:7 |as-path.first != peeras||
|   RS:1101:8 |next hop IP != peer IP||
### 'RS:1101:*' Route was filtered on export
|   RS:1102:1 |Advertising peer declines prefix|Advertising peer does not want you to receive prefix|
|   RS:1102:2 |You declined prefix from advertising peer|You do not want to receive prefix from advertising peer|

## `RS:1200-1299:` Geolocation for advertising peer
|Range|Description|Notes|
| :--------------- | :---------------: | :------: |
|   RS:1201:<ISO COUNTRY CODE>||
|   RS:1202:<PEERINGDB DATACENTER ID>||
|   RS:1203:<REMOTE PEERING YES/NO>|0 1|
|   RS:1204:<REGION CODE>| UN M.49 Region code - Considered but use case limited?|

## `RS:1300-1399:` Anycast
|Range|Description|Notes|
| :--------------- | :---------------: | :------: |
|   RS:1301:1 Prefix is Anycast||

## `RS:1400-1499:` Traffic/Network type of peer
|Range|Description|Notes|
| :--------------- | :---------------: | :------: |
|RS:1400-1499 Traffic/Network type of peer||
|   RS:1400:1 Traffic mostly inbound||
|   RS:1400:2 Traffic mostly outbound||
|   RS:1400:3 Traffic balanced||

|RS:1500-1599 BGP capabilities||
|Range|Description|Notes|
| :--------------- | :---------------: | :------: |
|   RS:1500:* 4B ASN, Flowspec, addpath, ...||

|RS:1500-1599 Peer port information ||
|Range|Description|Notes|
| :--------------- | :---------------: | :------: |
|   RS:1600-1699 Port speed||

## `RS:1900-1999:*` **IXP Specific**  - Range for IXP Specific RS informational communities
Free to use informational communities




***

### Currently used communities
| Action | RFC 1997 | RFC 4360 | RFC 8092 | Notes |
| :----- | :------: | :------: | :------: | :-----:
| Advertise to all (obsolete?)| RSAS:RSAS | rt:RSAS:RSAS | RSAS:1:0
| Do not advertise to PEERAS | 0:PEERAS | rt:0:PEERAS | RSAS:0:PEERAS
| Advertise to PEERAS | RSAS:PEERAS | rt:RSAS:PEERAS | RSAS:1:PEERAS
| Do not advertise to any peer | 0:RSAS | rt:0:RSAS | RSAS:0:0
| Well-known NO-EXPORT | 65535:65281 | / | / | RFC7947 2.2: pass through
| Well-known NO-ADVERTISE | 65535:65282 | / | / | RFC7947 2.2: pass through
| BLACKHOLE | 65535:666
| | | |
| Prepend once (to all) | 65001:0
| Prepend twice (to all) | 65002:0
| Prepend three times (to all) | 65003:0
| Prepend to PEERAS once | 65001:PEERAS
| Prepend to PEERAS twice | 65002:PEERAS
| Prepend to PEERAS three times | 65003:PEERAS
| Do not send to peers with RTT higher than ms | 65020:RTT
| Prepend once to peers with RTT higher than ms | 65021:RTT
| Prepend twice to peers with RTT higher than ms | 65022:RTT
| Prepend three times to peers with RTT higher than ms | 65023:RTT
| Do not send to peers with RTT lower than ms | 65030:RTT
| Prepend once to peers with RTT lower than ms | 65031:RTT
| Prepend twice to peers with RTT lower than ms | 65032:RTT
| Prepend three times to peers with RTT lower than ms | 65033:RTT