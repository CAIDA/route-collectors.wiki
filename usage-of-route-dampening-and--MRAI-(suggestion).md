~~~
 Dear Kc,

 I asked to a PhD student of my group (in cc) and got the following 
 suggestions.

 Best
 XXXX
 --------------------

 Hi,


 Personally, I would like to suggest two fields to be added in the peers 
 metadata, in particular in the "information we have to ask from our 
 peers" dimension:

   * The usage of route-dampening, and
   * The usage of MRAI

 This could be very useful parameters that allows researchers to know if 
 some BGP updates have been filtered out or if the received/collected 
 updates are all the one that that specific peer received.

 About the "inferred_metadata", I understand a complete list is not yet 
 defined. But I would like to suggest, in addition to some simple fields, 
 the presence of this two fields:

   * The IP version the peer is sending routes (v4, v6 or both). This
     because this is not an information that can be deduced from the IP
     address of the peer. There are some BGP extensions that allow a peer
     to send v4 prefixes over a v6 peering (RFC 5549)
   * If a specific peer is connected single-hop or muti-hop to the RRC

 Moreover, specify a file format in natural language could be misleading 
 and can bring to unnecessary long descriptions to avoid 
 misunderstanding. I would suggest to add, at the end of the document, a 
 small draft of a file with fake data so it can be easier to understand.

 Thanks for the opportunity to comment.
~~~