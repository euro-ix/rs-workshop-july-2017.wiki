Welcome to the Route Server July 2017 Wiki!

Here are the topics we'll be working on:

- Route validation
- Enhance BGPerf++ to support gobgp -> Do scalability measurements bird vs. gobgp
- Additional features for LG Alice 


## Route validation
- Basic filtering
  - IP bogon
  - ASN path bogons
  - netmask length
  - AS path length
  - Next AS = Peer AS
  - prefiX != peering lan
  - nexthop = peer
- RPKI
- IRRDB

## Enhance BGPerf++ to support gobgp -> Do scalability measurements bird vs. gobgp

## Additional features for LG Alice
- Alice? who the bleep is Alice?
- Installing and configuring Alice-LG/Birdwatcher/BIRD
- Looking at the API
- What more do we need a looking glass to do?
  - writeable API?
  - make fancy AS path graphs?
  - peering DB links?
- what other BGP-Daemons should be supported besides BIRD?
  - Quagga-watcher?
  - GoBGP-watcher?
  - Cisco/Juniper/Brocade/-watcher?
  - Can we write a PoC for another daemon?
- What cool stuff can we use the API for?
  - slack/hipchat/IRC tools?
  - order a Pizza whenever a specific route is filtered by a specific peer
  - make easy downloadable tools for peers?
    - alert whenever Alice sees a peer is sending filtered routes?i
    - phone app?

