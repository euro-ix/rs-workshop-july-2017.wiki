Welcome to the Route Server July 2017 Wiki!

Here are the topics we'll be working on:

- Route validation
- Enhance BGPerf++ to support gobgp -> Do scalability measurements bird vs. gobgp
- Additional features for LG Alice 

## Route validation
- Basic filtering
  - IP bogon
  - ASN path bogons
  - Netmask length
  - AS path length
  - Next AS = Peer AS
  - Prefix != peering LAN (or another specific prefix in a custom list)
  - Nexthop = peer
- RPKI
- IrrDB

## Enhance BGPerf++ to support gobgp -> Do scalability measurements bird vs. gobgp

## Additional features for LG Alice
- Alice? who the bleep is Alice?
- Installing and configuring Alice-LG/Birdwatcher/BIRD
- Looking at the API
- What more do we need a looking glass to do?
  - Show specific details gotten from the bird.conf?
  - Writable API? (Huge security risk obviously)
  - Emit events / Provide Webhooks
  - Make fancy AS path graphs?
  - Peering DB links?
- What other BGP-Daemons should be supported besides BIRD?
  - Quagga-watcher?
  - GoBGP-watcher?
  - Cisco/Juniper/Brocade/-watcher?
  - Can we write a PoC for another daemon?
- What cool stuff can we use the API for?
  - Slack/Hipchat/IRC tools?
  - Order a Pizza whenever a specific route is filtered by a specific peer?
  - Make easy downloadable tools for peers?
    - Alert whenever Alice sees a peer is sending filtered routes?
    - Phone apps?

