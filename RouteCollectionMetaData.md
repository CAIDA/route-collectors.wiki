# Route Collection MetaData

As a first step we'll try collecting the data about a route collector project, it's route collectors, and it's peers at a single point in time. This serves real-time, or near-realtime use cases. We'll look at attributes that don't change very often, so delivery mechanisms like version controlled files, could be used to track changes, as well as provide some historic data, going forward.

Publishing this data at API end-points, or as file(s) with change frequencies of once per day.

## Data to collect

### Route Collectors
For the route collector machines the route collector projects are in control, data doesn't change very often, so there is low cost in having a rich data model here.

specific meta data:
* peering_lans: what peering LANs is this collector at. A route collector is at 0, 1 (the common case?), or multiple peering LANs. It makes sense that the list of peering LANs is included in the per-route-collector metadata.
    key: peering_lans
    value: a list of peering LANs (how do we specify peering LANs, by peeringDB id, ixf ids?, add by name as well as other ID?)

* multihop. An attribute that indicates if this route collector collects multihop data. Doesn't mean all the peers are multihop, just that the route collector *can* take multihop peers. A collector that has this attribute set, could also collect from IXP peering LANs (if 
    key: multihop
    value: true/false

* geographic_scope. An attribute that indicates what 'service region' this collector has. RIS has a LACNIC region multihop, and a global multihop (RRC00)
    key: geographic_scope
    value: string. "global", "LACNIC region", etc.

### Route Collector peers
There are 2 important dimensions here:
* Information we have to ask from our peers, ie. what is their intent to send us ( what's this called? )
 This is info we get from our peers by asking. This data may go stale slowly, so providing info on when this meta-data was provided, and last checked is important to figure out the accuracy.
* Information we can infer from the data we collect, ie. what is this peer actually sending (inferred_metadata)

Specific examples:
* geographic location of the peer. Especially important for multihop route collectors, but also for large IX-fabrics (NL-IX) or route collectors at multiple IX fabrics in multiple locations ( RRC21 in Paris and Marseille ).
   * specific key: "geographic_location"
   * specific values: providing this at city-level granularity, with strings that are unambiguous and easy on the casual user, but geolocatable if one would want to ( cityname,country-2letter iso code , or cityname, state, country-2letter iso code ).
* feed type. It's useful to at least disambiguate between people wanting to send the full Internet BGP table #TODO continue here

(RIS wil start with collecting these 2 'geographic_location' and 'feed_type')



## Dissemination Format

Data format:
Proposal: use json (RIPEstat RIS meta as well as CAIDA bgpreader APIs are both json based)

For metadata about route collectors:
 * Use the specific route collector name as the key (RIS: rrc00, etc. RV: ... , ie. this is the same as bgpreader)

For metadata about a specific peer:
 * Use the peer IP as 

For metadata about specific datafile:
 *