<!-- regenerate: off (set to off if you edit this file) -->

# OAuth Actor Chain Authority Bounds

This is the working area for the individual Internet-Draft, "OAuth Actor Chain Authority Bounds".

Companion profile for authority evidence.  Extends receipts with per-hop recording of the authority values in effect at each hop and cross-hop monotonicity verification: `scope` and `authorization_details` may narrow but not widen across the chain, `aud` and `resource` are recorded and become monotonic when a resource server requires it, and legitimate widening at a hop is an explicit, signed re-authorization naming the dimensions it resets rather than a silent state change.  Gives resource servers and auditors offline-verifiable evidence for the question delegation chains most need answered: did anything expand along the way?

* [Editor's Copy](https://mcguinness.github.io/draft-mcguinness-oauth-actor-authority-bounds/#go.draft-mcguinness-oauth-actor-authority-bounds.html)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-actor-authority-bounds)

It builds on the [OAuth Actor Profile for Delegation](https://github.com/mcguinness/draft-mcguinness-oauth-actor-profile), which the OAuth Working Group has adopted.  This draft's history was moved here from that repository.

## Contributing

See the
[guidelines for contributions](https://github.com/mcguinness/draft-mcguinness-oauth-actor-authority-bounds/blob/main/CONTRIBUTING.md).

The contributing file also has tips on how to make contributions, if you
don't already know how to do that.

## Command Line Usage

Formatted text and HTML versions of the draft can be built using `make`.

```sh
$ make
```

Command line usage requires that you have the necessary software installed.  See
[the instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md).
