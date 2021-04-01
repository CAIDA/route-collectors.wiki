# Route Collection MetaData

This page describes what meta-data to collect for route collector projects. The purpose of the meta-data is to make it easier to find and use appropriate data for a given use-case, as well as providing context in case of interesting signals in the data we collect.

As a first step we'll try collecting the data about a route collector project, its route collectors, and its peers at a single point in time. This serves real-time, or near-realtime use cases. We'll look at attributes that don't change very often, so delivery mechanisms like version controlled files, could be used to track changes, as well as provide some historic data, going forward.

Publishing this data at API end-points, or as file(s) with typical change frequency of once a day.

## Data to collect

### Route Collectors
For the route collector machines the route collector projects are in control, data doesn't change very often, so there is low admin cost in having a rich data model here.

specific meta data:
* peering_lans: what peering LANs is this collector at. A route collector is at 0, 1 (the common case?), or multiple peering LANs. It makes sense that the list of peering LANs is included in the per-route-collector metadata.
    key: peering_lans
    value: a list of peering LANs, specified as IP prefixes, as well as a string description (either from ix-f or peeringDB?). Other IDs can be looked up from these as well (ix-f and peeringDB have their specific schema and IDs for these, but we can always look these up starting from the IP prefix)

* multihop. An attribute that indicates if this route collector collects multihop data. Doesn't mean all the peers are multihop, just that the route collector *can* take multihop peers. A collector that has this attribute set, and also has a non-empty 'peering_lans' can collect data from both multihop and local peers.
    key: multihop
    value: true/false

* geographic_scope.  Attribute that indicates what 'service region' this collector has for multihop peers. For instance: RIS has a LACNIC region multihop, and a global multihop (RRC00).
    key: geographic_scope
    value: string. "global", "LACNIC region", etc.

### Route Collector peers
There are 2 important dimensions here:
* Information we have to ask from our peers, ie. what is their intent to send us ( #TODO# what's this called? needs intuitive name )
 This is info we get from our peers by asking. This data may go stale slowly, so providing info on when this meta-data was provided, and last checked is important to figure out the accuracy. I envision we check accuracy about once a year, at which point we update a 'last_checked' attribute for the meta-data for a specific peer.
* Information we can infer from the data we collect, ie. what is this peer actually sending (inferred_metadata)

We will focus our meta-data collection on the information we have to ask from our peers. Sometimes this is ambiguous. As an example: We can try to infer from the data if we receive a full feed or not, but that does not capture the intend of the configuration. If we ask our peers what they intend to send us, we can even develop services for when there is a mismatch between inferred and intended status of a peer

Meta-data that we intend to capture initially:
* geographic location of the peer. Especially important for multihop route collectors, but also for large IX-fabrics (NL-IX) or route collectors at multiple IX fabrics in multiple locations ( RRC21 in Paris and Marseille ).
   * specific key: "geographic_location"
   * specific values: providing this at city-level granularity, with strings that are unambiguous and easy on the casual user, but geolocatable if one would want to ( cityname,country-2letter iso code , or cityname, state, country-2letter iso code ).
Example use case: If one or more peers show an interesting signal, this attribute would provide information on where this signal came from geographically.

* feed type. This one is very useful and requested often. But also hard to both get right and keep simple. It's useful to at least disambiguate between people wanting to send the full Internet BGP table. Specifically the term 'full table' is ambiguous. I could either be 'all the routes this router has' or 'all of the DFZ' (this can be different for instance if you peer widely, but also set a default to an upstream). So here is a couple of suggestions:
   * specific key: "feed_type"
   * specific values:
        * 'full_dfz' : peer intends to send all the BGP best paths, for the entire DFZ
        * 'all' : all the BGP routes this router has
        * 'cone' : peer intends to send only it's own routes + customer routes (if there are any)
        * 'route_server': peer sends routing table for a route_server (typically deployed at an IXP)
        * 'other': peer intends to send something else from the above. ( we can put in a 'feed_type_note' field, so peer can explain what is being sent ) 

(RIS wil start with collecting these 2 'geographic_location' and 'feed_type')

## Dissemination Format

Data format:
Proposal: use json (RIPEstat RIS meta as well as CAIDA bgpreader APIs are both json based)

For metadata about route collectors:
 * Use the specific route collector name as the key (RIS: rrc00, etc. RV: ... , ie. this is the same as bgpreader)

For metadata about a specific peer:
 * Use the peer IP as key. This has the downside of having to re-key if we'd collect data from a peer where all info stays the same, but peer IP changes, for instance if peering LANs renumber. Is not expected to happen often.

For metadata about specific datafile:
 *