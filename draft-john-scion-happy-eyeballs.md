---
title: "SCION in Happy Eyeballs Version 3"
abbrev: "SCION Happy Eyeballs"
category: exp
docname: draft-john-scion-happy-eyeballs-latest
submissiontype: independent
number:
date:
v: 3
keyword:
  - Happy Eyeballs
  - SCION
  - QUIC
  - path-aware networking

venue:
  github: "netsys-lab/draft-scion-happy-eyeballs"

author:
  - fullname: Tony John
    initials: T.
    surname: John
    organization: OVGU Magdeburg
    email: tony.john@ovgu.de
  - fullname: Jelte van Bommel
    initials: J.
    surname: van Bommel
    organization: ETH Zurich
    email: jelte.vanbommel@inf.ethz.ch
  - fullname: Tilmann Zäschke
    asciiFullname: Tilmann Zaeschke
    initials: T.
    surname: Zäschke
    asciiSurname: Zaeschke
    organization: ETH Zurich
    email: tilmann.zaeschke@inf.ethz.ch
  - fullname: Lars-Christian Schulz
    initials: L.
    surname: Schulz
    organization: OVGU Magdeburg
    email: lschulz@ovgu.de
  - fullname: Nicola Rustignoli
    initials: N.
    surname: Rustignoli
    organization: SCION Association
    email: nic@scion.org

normative:
  RFC6724:
  RFC9000:
  RFC9460:
  I-D.ietf-happy-happyeyeballs-v3:
  I-D.dekater-scion-dataplane:
  I-D.dekater-scion-controlplane:
  I-D.john-scion-svcb:

informative:
  RFC9001:
  RFC7942:
  RFC9217:
  RFC9849:
  RFC10069:
  SCION-HEV3:
    title: "scion-hev3: Go client library for SCION and IP endpoints, commit 42ce221"
    target: https://github.com/netsys-lab/scion-hev3/tree/42ce22174cd262c92d91082d06c531890342c382
    author:
      - org: netsys-lab
    date: 2026-12
  SCION-V0.15.2:
    title: "SCION reference implementation, release v0.15.2"
    target: https://github.com/scionproto/scion/releases/tag/v0.15.2
    author:
      - org: SCION Association
    date: 2026-11

--- abstract

Happy Eyeballs Version 3 (HEv3) lets a client try several endpoints to establish a connection. With SCION (Scalability, Control, and Isolation On Next-generation networks), a path-aware network architecture, a client can also try several paths to the same endpoint. This document specifies an experiment in which an HEv3 client treats SCION addresses, published in DNS Service Binding (SVCB) and HTTPS records, as a third address family alongside IPv6 and IPv4. The client can try up to 10 paths per SCION endpoint, each as an independent connection attempt started a short delay after the previous one. The experiment evaluates how often a further path restores connectivity, how much extra handshake traffic it generates, and how preferring SCION affects the time to connect over IP.

--- middle

# Introduction

SCION (Scalability, Control, and Isolation On Next-generation networks) {{I-D.dekater-scion-controlplane}} {{I-D.dekater-scion-dataplane}} is a path-aware inter-domain network architecture {{RFC9217}}. A source endpoint looks up paths to the destination Autonomous System (AS) and puts the chosen path into each packet. {{I-D.john-scion-svcb}} defines the "scion" SvcParamKey, which publishes the SCION addresses of a service endpoint in DNS Service Binding (SVCB) and HTTPS records {{RFC9460}}. Happy Eyeballs Version 3 (HEv3) {{I-D.ietf-happy-happyeyeballs-v3}} does not consider SCION addresses.

HEv3 uses the choice of addresses that a service offers. SCION adds a second choice, the choice of paths. A client usually knows several paths to one SCION address, and these paths can cross different ASes and links. A client that attempts a SCION address on a single path falls back to IP when that path fails, even if other paths to that address work.

This document lets an HEv3 client use both choices. A SCION address is one more endpoint in the HEv3 list of endpoints. When its turn comes, the client attempts it on a few paths that differ from each other, a short delay apart, each as a separate connection ({{attempts}}). The attempts on further paths do not restart the timer that HEv3 sets for the next endpoint.

This document covers connection establishment only ({{after-establishment}}). The rules of {{I-D.ietf-happy-happyeyeballs-v3}} apply unless this document says otherwise. This document does not update HEv3. Nothing changes for a client without SCION connectivity ({{scion-endpoints}}).

# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses HEv3 terminology and the definition of a SCION address in {{I-D.john-scion-svcb}}. Other SCION terms are those of {{I-D.dekater-scion-controlplane}} and {{I-D.dekater-scion-dataplane}}. "AS" and "path" refer to a SCION AS and a SCION path, respectively.

ISD-AS:
: The Isolation Domain (ISD) number and SCION AS number that identify a SCION AS.

SCION connectivity:
: The ability to look up paths and to send and receive SCION packets over a chosen path.

SCION endpoint:
: An HEv3 endpoint with a SCION address.

Eligible path:
: A path that meets the expiry and MTU requirements in {{path-lookup}}.

Candidate path:
: An eligible path selected for at most one path attempt to an endpoint ({{path-selection}}).

Path attempt:
: A connection attempt to a SCION endpoint on one candidate path ({{path-attempts}}).

Path Attempt Count:
: The maximum number of candidate paths per SCION endpoint.

Path Attempt Delay:
: The interval after which the next path attempt to the same endpoint is due ({{path-delay}}). The HEv3 Connection Attempt Delay governs attempts to different endpoints.

# Hostname Resolution and Path Lookup {#resolution}

## Sending DNS Queries

When its application protocol has an SVCB mapping, a client with SCION connectivity SHOULD send the SVCB or HTTPS query of Section 4.1 of {{I-D.ietf-happy-happyeyeballs-v3}}, even if it has no IPv4 or IPv6 connectivity, because SCION addresses are published only in these records. This document adds no other DNS queries.

## SCION Endpoints {#scion-endpoints}

Each distinct usable SCION address (Section 3.3.1 of {{I-D.john-scion-svcb}}) of a compatible ServiceMode record yields one SCION endpoint with the record's SvcPriority, port, and other applicable parameters. Its application protocols are those of the record's SVCB ALPN set (Section 7.1 of {{RFC9460}}) whose transport the client can use over SCION (Section 3.3 of {{I-D.john-scion-svcb}}). If there are none, the address yields no endpoint.

A client without SCION connectivity ignores an optional "scion" key. Section 3.3.2 of {{I-D.john-scion-svcb}} defines when a record that lists "scion" in "mandatory" is compatible. A later path lookup failure does not change this.

## Path Lookup {#path-lookup}

When the client creates a SCION endpoint in another AS, it starts a path lookup for that ISD-AS (Section 4 of {{I-D.dekater-scion-controlplane}}). SCION endpoints with the same ISD-AS share one lookup. A lookup can be answered from a cache, such as that of a path service on the client's host (a local path service), before it reaches the Control Service of the client's AS. The limit on path lookups in Section 5.3 of {{I-D.john-scion-svcb}} applies.

A path is eligible if it has not expired and its maximum transmission unit (MTU, Section 3.4 of {{I-D.dekater-scion-controlplane}}) fits the largest SCION packet that the client sends on it before the handshake completes, including SCION and transport headers but not underlay encapsulation. A path expires at the earliest expiration time of its Hop Fields (Section 2.2.2.5 of {{I-D.dekater-scion-controlplane}}). For QUIC, the largest of these packets carries a UDP payload of at least 1200 octets (Section 14.1 of {{RFC9000}}).

A SCION endpoint is ready, and enters the list of endpoints, when its path lookup has returned at least one eligible path. If connection attempts have already started, the endpoint is added as Section 7 of {{I-D.ietf-happy-happyeyeballs-v3}} describes. A SCION endpoint in the client's own AS needs no lookup and is ready at once. Its only path is the empty path (Section 2.4.1 of {{I-D.dekater-scion-dataplane}}). This path has no Hop Fields and so no expiry, and its MTU is that of the client's AS.

By default, a client discards the SCION endpoint if its path lookup fails, returns no eligible path, or has not completed within 2 seconds. The client SHOULD still let the lookup complete, so that later connections can use its result.

# Sorting Endpoints {#sorting}

The client groups SCION endpoints as it groups IP endpoints (Sections 5.1 and 5.2 of {{I-D.ietf-happy-happyeyeballs-v3}}).

Within a group, the SCION endpoints form a third address family. Destination Address Selection {{RFC6724}} (Section 5.3 of {{I-D.ietf-happy-happyeyeballs-v3}}) orders the IP endpoints only. A client orders the SCION endpoints among themselves at random, unless local policy sets another order.

By default, SCION is the first address family. The second is the family of the first IP endpoint after Destination Address Selection, and the third is the other IP family. SCION is first because only SCION attempts offer a choice of path, and because a host has SCION connectivity only where the host or its network was set up for SCION. Local policy or the application can put SCION last instead.

The client then interleaves the families (Section 5.3 of {{I-D.ietf-happy-happyeyeballs-v3}}). The list starts with as many endpoints of the first family as the Preferred Address Family Count. After these, it takes one endpoint of each family in turn, beginning with the second family and skipping families that have no endpoints left.

For example, take SCION endpoints S1 and S2, IPv6 endpoints x1 and x2, and IPv4 endpoints y1 and y2, all in one group, with x1 first after Destination Address Selection and a Preferred Address Family Count of 1. The list is then S1, x1, y1, S2, x2, y2.

# Starting Connection Attempts {#starting}

A client that orders SCION first ({{sorting}}) treats a path lookup as HEv3 treats a DNS query for the preferred address family. It applies the conditions of Section 4.2 of {{I-D.ietf-happy-happyeyeballs-v3}} for starting connection attempts as follows:

* SCION is the preferred address family while the client has a SCION endpoint that is ready or waiting for its path lookup.

* A ready SCION endpoint counts as a positive answer for the SCION family. The client then starts connection attempts without waiting for other answers.

* A path lookup in progress is an answer that has not been received. Once the client has a positive answer for an IP address family, it waits for path lookups no longer than the Resolution Delay, counted from the first such answer. A lookup that starts later does not extend this time. The client then starts connection attempts with the IP endpoints.

* If the client discards all its SCION endpoints before the Resolution Delay expires, it stops waiting for path lookups and applies the conditions of HEv3 unchanged.

A client that orders SCION last does not wait for path lookups, and SCION is never its preferred address family. A ready SCION endpoint counts as a positive answer in the conditions of Section 4.2 of {{I-D.ietf-happy-happyeyeballs-v3}}.

# Connection Attempts {#attempts}

A SCION endpoint takes its turn in the list of endpoints as an IP endpoint does. When its turn comes, the client selects candidate paths ({{path-selection}}) and attempts the endpoint on them ({{path-attempts}}).

## Candidate Paths {#path-selection}

When the client attempts a SCION endpoint, it selects the candidate paths from the paths to the endpoint's AS that are eligible at that time. It selects at most as many paths as the Path Attempt Count. A client MAY use a Path Attempt Count of up to 10. It SHOULD NOT use a higher one ({{load}}). If no path is eligible, the client skips the endpoint and attempts the next one at once.

The default selection below measures path length in inter-AS links, including peering links. A link is identified by the ISD-AS and the Interface ID at each of its ends. Two ASes joined by a link on the path form a pair of adjacent ASes. The transit ASes of a path are its ASes other than the first and the last. An AS where two path segments join counts once (Section 2.4.2 of {{I-D.dekater-scion-dataplane}}).

Before selecting, a client SHOULD set aside eligible paths that expire within 5 minutes. SCION needs only coarse time synchronization, with clock offsets of minutes (Section 4.2.2.3 of {{I-D.dekater-scion-dataplane}} and Section 7.3 of {{I-D.dekater-scion-controlplane}}), so a router can treat such a path as expired before the client does. A client MAY also set aside paths on which an attempt failed recently. The client selects a path that it has set aside only after all other eligible paths. In the default selection below, step 1 applies to all eligible paths.

Without a more specific policy, a client SHOULD select candidate paths as follows ({{design-rationale}}):

1. Paths that traverse the same inter-AS links count as one path. The client keeps the one with the latest expiry.

2. The first candidate path is a shortest path. If there are several, the client chooses one at random.

3. Each further candidate path is the one with the fewest transit ASes shared with the paths already selected. Ties are broken by the fewest shared pairs of adjacent ASes, then the fewest shared inter-AS links, then the shortest path length, and then at random. A transit AS, a pair, or a link counts once, however many selected paths have it.

The candidate paths of a SCION endpoint do not change once the client has started to attempt it. A client MUST NOT send on an expired path. If a candidate path has expired when its path attempt is due, the client skips it, and the next path attempt is due at once. A path attempt in progress fails when its path expires.

## Attempts over Paths {#path-attempts}

Each path attempt uses one candidate path and a separate connection. The client MUST send every packet of a path attempt on its path, even when replies arrive on another path ({{transport}}). In all other respects a path attempt is a connection attempt as in Section 6 of {{I-D.ietf-happy-happyeyeballs-v3}}. In particular, the prohibitions of that section on reusing TLS key shares, QUIC Initial packets, and QUIC connection IDs apply across paths.

### Scheduling the Next Path

The client starts with the first candidate path. While no path attempt has succeeded and candidates remain, the next path attempt is due one Path Attempt Delay after the most recent path attempt to the endpoint started. If the most recent path attempt fails without a reply, for example because of a local error or because its path expired, the next one is due at once, subject to {{pacing}}. A failure reported in a reply, such as a TCP reset, a QUIC CONNECTION_CLOSE frame, or a TLS alert, does not make the next path attempt due earlier, because another path reaches the same server. The failure of an earlier path attempt does not change the schedule. Progress on a path attempt extends the Next Connection Attempt Timer as Section 6.1 of {{I-D.ietf-happy-happyeyeballs-v3}} describes, but not the Path Attempt Delay.

### Computing the Path Attempt Delay {#path-delay}

The Path Attempt Delay that follows a path attempt is derived from a measured round-trip time (RTT), such as a smoothed RTT, of a previous connection to the same ISD-AS, preferably one over the path of that path attempt. With such an RTT, the client SHOULD use the larger of 1.5 times the RTT and the RTT plus 10 milliseconds. Without one, the Path Attempt Delay is 50 milliseconds by default.

The client MUST NOT use a Path Attempt Delay above the Connection Attempt Delay that applies to this endpoint (Section 6 of {{I-D.ietf-happy-happyeyeballs-v3}}).

### Coordinating Path and Endpoint Timers {#pacing}

For the timing of attempts to other endpoints, the path attempts to one SCION endpoint count as one connection attempt, which starts with the first of them:

* If another endpoint follows, the client sets the Next Connection Attempt Timer when it starts the first path attempt. Further path attempts neither restart this timer nor apply the Connection Attempt Delay Multiplier again.

* The connection attempt fails when no path attempt is in progress and no candidate path is left. Section 6 of {{I-D.ietf-happy-happyeyeballs-v3}} applies to this failure, not to the failure of a single path attempt.

The minimum spacing of HEv3 applies to every attempt, including path attempts to one endpoint. The client MUST NOT start a path attempt or a connection attempt within 10 milliseconds of the start of another one that is still in progress (Section 6 of {{I-D.ietf-happy-happyeyeballs-v3}}).

The client starts due attempts in order of their due times. When a path attempt and the next endpoint are due together, the path attempt starts first. For example, with a Path Attempt Count of 10, a Path Attempt Delay of 50 milliseconds, a Connection Attempt Delay of 250 milliseconds, and paths that do not respond, the sixth path attempt and the next endpoint are both due at 250 milliseconds. The sixth path attempt starts at 250 milliseconds and the next endpoint at 260 milliseconds.

## Transport Requirements {#transport}

The server can choose a different return path (Section 2.4.4 of {{I-D.dekater-scion-dataplane}}). The client MUST accept otherwise valid replies from the endpoint's SCION address on any path. It MUST present the same server address to the transport regardless of the return path (Section 9 of {{RFC9000}}).

## SCMP Error Messages {#scmp}

When a client receives a SCION Control Message Protocol (SCMP) error message that reports a fault on the path of the most recent path attempt, namely Packet Too Big, External Interface Down, or Internal Connectivity Down (Section 6.5 of {{I-D.dekater-scion-controlplane}}), it MAY start the next path attempt as soon as {{pacing}} allows. The client SHOULD NOT end a path attempt because of an SCMP error message, and the message is not a failure of the path attempt.

## Applications That Require SCION {#scion-required}

An application can require that its connection use SCION. The client then attempts no IP endpoints and waits for path lookups up to the limit of {{path-lookup}}, even after the Resolution Delay has expired.

## After Establishment {#after-establishment}

The procedure of this document ends with one connection on one path. The Path Attempt Count limits the attempts, not the paths that the connection uses afterwards. Finding further paths, keeping them in reserve, moving to another path, and using several paths at once are left to the transport, for example multipath QUIC {{RFC10069}}. This document does not specify that extension over SCION.

# Summary of Configurable Values {#config}

In addition to the values of Section 10 of {{I-D.ietf-happy-happyeyeballs-v3}}, this document defines the following values. As that section allows, a client can use other values within the limits stated in the sections referenced.

* Path Attempt Count ({{path-selection}}): no default; SHOULD NOT exceed 10.

* Path Attempt Delay ({{path-delay}}): derived from a measured round-trip time, or 50 milliseconds without one; at most the Connection Attempt Delay.

* Path expiry margin ({{path-selection}}): 5 minutes.

* Address family order ({{sorting}}): SCION first.

* Time limit for a path lookup ({{path-lookup}}): 2 seconds.

# Experiment Goals {#experiment}

The experiment asks whether further paths improve connection establishment enough to justify the extra handshakes and any delay to IP fallback. The proposed values have not been evaluated with production clients. The experiment runs in clients that enable this procedure and needs no change to servers or networks. It uses QUIC.

The experiment compares Path Attempt Counts of 1, 2, and 10 with SCION first and with SCION last. For each configuration, it reports the fraction of requests that succeed over SCION, succeed over IP, or fail, the time to success, and the round-trip time of the established connection. It examines the following questions.

* **Reachability.** How often does a later path succeed after the first path fails? After attempts on two paths that share no transit AS have failed, how often does a further path succeed? Attempts canceled while still pending have an unknown outcome and are counted separately.
* **Handshake cost.** How many attempts start per successful SCION connection, with and without a known round-trip time? How often does the first path win after another attempt has started? How do these rates differ between the derived delay and the 50-millisecond default?
* **Round-trip time estimates.** How well do declared latencies predict the measured round-trip time?
* **IP fallback.** For connections established over IP, how long does the client take to start the first IP attempt, and to succeed? How often do cached and uncached lookups finish within the Resolution Delay?
* **Shared failures.** How often do paths fail together at each level of AS and link overlap?

The questions on reachability and shared failures concern paths, not clients. Periodic probes of all paths from several ASes over several weeks can answer them. The questions on handshake cost and IP fallback need deployed clients but do not depend on failures. Failures injected in a testbed check the mechanism, not how often paths fail.

If further paths rarely restore connectivity, a count of 1 may suffice. If a further path often succeeds after two paths that share no transit AS have failed, a count above 2 is useful. If the first path often wins after a second attempt has started, a longer delay is worth testing. If declared latencies predict the round-trip time well, a revision can use them when no round-trip time is known. The authors will report results and any recommended values in a revision.

# Security Considerations {#security}

The security considerations of {{I-D.ietf-happy-happyeyeballs-v3}} and {{I-D.john-scion-svcb}} apply. A client that orders SCION first can attempt a SCION address in its own AS before any IP address ({{path-lookup}}), so the policy on internal targets in Section 5.2 of {{I-D.john-scion-svcb}} is especially relevant to it.

This document relies on SCION path authorization (Section 7.1 of {{I-D.dekater-scion-dataplane}}), which ensures that packets follow paths that the ASes on them authorized, and on TLS to authenticate the server. Attacks on the SCION control plane are out of scope except as they affect path selection.

## Attempts over Several Paths {#several-paths}

An AS on the path of a path attempt, or on a path that the server chooses for its replies, can make that path attempt fail by dropping its packets. It can also race forged Initial packets (Section 21.1.1.3 of {{RFC9000}}) or forge SCMP error messages ({{scmp}}). None of these actions can make a path attempt succeed with a party other than the server, because the client authenticates the server as it does over IP (Section 3.3 of {{I-D.john-scion-svcb}}). By making the other path attempts fail, an AS can make the client use a path through that AS. If the client sets aside paths on which attempts failed recently ({{path-selection}}), the effect carries over to later connections.

An AS on the path of a path attempt can replace the remaining path in the header of its packets with other authorized segments, and restore the original path on replies (Section 7.2.1 of {{I-D.dekater-scion-dataplane}}). The success of a path attempt therefore shows that the server was reached, not that the packets followed the candidate path.

## Path Selection {#selection-security}

The inter-AS links that the default selection counts are declared by the ASes on the path. ASes can announce many parallel links or fake peering links (Section 8.3.4 of {{I-D.dekater-scion-controlplane}}) so that their paths appear short or disjoint from others and are selected. Because the default selection counts transit ASes and pairs of adjacent ASes before links, parallel links between the same two ASes do not make paths appear disjoint.

## Load {#load}

Each attempt costs the client and the server a handshake: a key exchange, connection state, and the first flights of both. An attempt that the client cancels can hold server state until the server abandons the handshake. All attempts to one SCION endpoint come from one client address, so a server that limits the concurrent handshakes of one client address counts each of them and can refuse later ones.

The Path Attempt Count bounds the handshakes that a client races during connection setup. A client whose first path works makes one handshake if the handshake completes within the Path Attempt Delay. Further handshakes come from paths that fail and from handshakes that take longer than the Path Attempt Delay: handshakes over TCP with TLS, QUIC handshakes that need a second round trip or a Retry (Sections 8.1 and 8.1.2 of {{RFC9000}}), and handshakes to distant destinations for which the client knows no round-trip time. When attempts on paths that share no transit AS fail, the fault may be at the client's or the server's uplink, and further attempts are likely to fail as well. The limit of 10 lets a client recover when several paths are broken and bounds the cost to the server. It applies to each SCION endpoint, so a service with several endpoints can receive more attempts during one HEv3 procedure.

## Downgrade {#downgrade}

An attacker that blocks SCION packets or path lookups, or that makes the attempts on all paths fail, can make the client connect over IP and lose the choice of path that SCION provides. The client's own Control Service can do the same by withholding paths, or by delaying its answer beyond the Resolution Delay ({{starting}}). Applications that require SCION exclude IP endpoints ({{scion-required}}).

# Privacy Considerations

Path lookups disclose the destination AS to the Control Service of the client's AS and, for uncached paths, to core ASes (Section 6 of {{I-D.john-scion-svcb}}). Because a client looks up paths when it creates a SCION endpoint ({{path-lookup}}), it discloses the destination AS for endpoints that it does not attempt and for services that it then reaches over IP.

Each path attempt exposes the client's SCION address and first flight to the ASes on its path. Anyone who sees a client's first QUIC Initial packet can derive the keys that protect it (Section 5.2 of {{RFC9001}}), so these ASes can read the TLS ClientHello, including the server name unless Encrypted Client Hello {{RFC9849}} is used. Because the selection prefers paths through different ASes, each further path attempt can expose the connection to ASes that would not otherwise see it, and an AS that delays a path attempt can cause such a further attempt. A Path Attempt Count of 1 limits this exposure to one path for each SCION endpoint. Path attempts to one SCION endpoint carry the same two SCION addresses, so an observer on the paths of more than one of them can link them.

Path history, including round-trip times and recent failures, is historical data in the sense of Section 5.3 of {{I-D.ietf-happy-happyeyeballs-v3}}. The client MUST partition it as Sections 5.3 and 9 of {{I-D.ietf-happy-happyeyeballs-v3}} require, and clients with different path history eventually converge toward the same behavior, as Section 5.3 requires. A path cache shared with other applications, such as that of a local path service, is outside the client's control. Whether such a cache answers a lookup can reveal destinations that other applications contacted.

# IANA Considerations {#iana}

This document has no IANA actions.

--- back

# Design Rationale {#design-rationale}

## Separate Connections

Each attempt on a path is an ordinary connection, so the rules of HEv3 for success and cancellation apply unchanged, and neither the transport nor the server needs to change. The cost is a handshake and server state for each attempt after the first. Racing paths within one QUIC connection, by copying its datagrams to further paths below the transport, would avoid that cost. That approach does not fit Section 6 of {{I-D.ietf-happy-happyeyeballs-v3}}, under which each attempt is an independent connection. It also hides the copies from congestion control and round-trip time estimation, and lets the server's choice of reply path decide which path completes the handshake.

## Path Overlap

The first path is a shortest path because each AS and each inter-AS link adds delay. A further attempt adds little if its path shares most links with the earlier ones. Overlap is counted from the widest scope of failure to the narrowest: the failure of a transit AS affects every path through it, parallel links between the same pair of adjacent ASes can fail together, and an inter-AS link is the narrowest scope. Section 2.3.3 of {{I-D.dekater-scion-controlplane}} makes a similar distinction, between AS-disjoint and link-disjoint paths, for the selection of path segments during beaconing. Partial overlap is ranked because fully disjoint paths may not exist.

## Path Attempt Delay

An attempt on a working path succeeds after one or two round-trip times for QUIC, and after two for TCP with TLS 1.3. A QUIC handshake takes a second round trip when the server's first flight, with its certificate chain, exceeds what a server sends before it has validated the client's address (Section 8.1 of {{RFC9000}}). A delay of 1.5 round-trip times lets a one-round-trip handshake complete. When the first path does not work, the next attempt starts soon after a reply would have arrived. The added 10 milliseconds cover variation in short round-trip times. A handshake that needs a second round trip causes a second attempt even on a working path.

Paths to one AS often have similar round-trip times, so a round-trip time measured over another path to the AS is a usable estimate. Latencies that ASes declare for their paths (Section 2.2.3 of {{I-D.dekater-scion-controlplane}}) are not used, because they are optional and configured rather than measured.

The default of 50 milliseconds is below the Minimum Connection Attempt Delay of HEv3, which guards against congestion collapse under high packet loss. Section 6 of {{I-D.ietf-happy-happyeyeballs-v3}} permits a lower base delay. Attempts on different paths share links only where the paths overlap, although they always share the client's and the server's access links. HEv3 pairs a short base delay with a multiplier to keep the attempt rate low. This document keeps the delay constant and bounds the attempts with the Path Attempt Count.

## Waiting for Path Lookups

A lookup answered from the cache of a local path service takes a few milliseconds, and one that misses the cache can take seconds. Waiting up to the Resolution Delay, 25 milliseconds by default, adds no parameter and covers most cached lookups when the SVCB or HTTPS answer arrives no later than the first IP answer. When paths are not cached, the first connection can go over IP and later ones over SCION.

# Implementation Status {#implementation-status}

(RFC Editor: Please remove this section before publication.)

This section records the status of known implementations as of December 2026, following {{RFC7942}}.

scion-hev3 {{SCION-HEV3}}:
: A Go research prototype that races QUIC connections over SCION paths, using release v0.15.2 of the SCION reference implementation {{SCION-V0.15.2}}. Contact: Tony John.
