# Basic Theory
## What is a route server again?
> TL;DR - An eBGP route reflector
> [https://tools.ietf.org/html/rfc7947](RFC7947) Internet Exchange BGP Route Server
> [https://tools.ietf.org/html/rfc7948](RFC7948) Internet Exchange BGP Route Server Operations

A route server's primary goal is to make peering for your peers easier.

As you probably well know a BGP peering, unlike with other routing protocols, needs to be set up explicitly on both sides. In an IXP environment where new peers join the peering LAN frequently it can become a lot of work for a peer to add new peers one by one.

A route server helps the peers by offering to peer with everyone, collect everyone's routes, and advertise everyone's routes **while keeping the NEXT_HOP attribute unaltered**. 




Sources:


## Why 2 route servers?
## Physical or VM?

# BGP Filtering


# Automated tools
## IXP manager
## arouteserver
## DIY
Python templating

# BGP Daemons
## BIRD
### Hardware

## GoBGP (someone else)
## BGPd (someone else)
## Cisco (someone else)

# Looking glass
## Alice-LG
## Others?

# Thanks
Special thanks to the following people for their help in writing/reviewing this document: 