RFC 1997
RS:RS → Advertise to all (obsolete?)
0:PEERAS → Do not advertise to PEERAS
RS:PEERAS → Advertise to PEERAS
0:RS → Do not advertise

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