CONTROL

RFC 1997
RS:RS → Advertise to all (obsolete?)
0:PEERAS → Do not advertise to PEERAS
RS:PEERAS → Advertise to PEERAS
0:RS → Do not advertise
65535:666 → BLACKHOLE
65535:65281 → Well-known NO-EXPORT (RFC7947 2.2: pass through)
65535:65282 → Well-known NO-ADVERTISE (RFC7947 2.2: pass through)
65001:0 → Prepend to all once (PEERAS)
65002:0 → Prepend to all twice (PEERAS)
65003:0 → Prepend to all three times (PEERAS)
65001:PEERAS → Prepend to PEERAS once
65002:PEERAS → Prepend to PEERAS twice
65003:PEERAS → Prepend to PEERAS three times
65020:RTT → Do not send to peers with RTT higher than ms
65021:RTT → Prepend once to peers with RTT higher than ms
65022:RTT → Prepend twice to peers with RTT higher than ms
65023:RTT → Prepend three times to peers with RTT higher than ms
65030:RTT → Do not send to peers with RTT lower than ms
65031:RTT → Prepend once to peers with RTT lower than ms
65032:RTT → Prepend twice to peers with RTT lower than ms
65033:RTT → Prepend three times to peers with RTT lower than ms

Extended
rt:RS:RS → Advertise to all (obsolete?)
rt:0:PEERAS → Do not advertise to PEERAS
rt:RS:PEERAS → Advertise to PEERAS
rt:0:RS → Do not advertise

Large
RS:1:0 → Advertise to all
RS:0:peer-as → Do not advertise to PEERAS
RS:1:peer-as → Advertise to PEERAS
RS:0:0 → Do not advertise

Example: RS:1:peer-as only makes sense in combination with RS:1:0 (→ Announce to anyone except peer-as)