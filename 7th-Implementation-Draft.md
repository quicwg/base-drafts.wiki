**NB** _As of 2025-06-09 the wiki is archived and these pages are no longer actively maintained._
 _Please see https://github.com/quicwg/quicwg.github.io for a better source of ancilliary information to form QUIC WG documents._

* Record interop results at [here](https://docs.google.com/spreadsheets/d/1D0tW89vOoaScs3IY9RGC0UesWGAwE6xyLk0l4JtvTVg/edit#gid=547947849)

* Update to draft-13 (TLS 1.3-28). Idea here is just to demonstrate the previous functionality with -13. 
  * QUIC TLS Record (Stream 0 DT changes)
  * PN Encryption (from -12) but fixed in -13
  * Include [#1498](https://github.com/quicwg/base-drafts/pull/1498) for a fix to the location of the token fields
  * APPLICATION_CLOSE does not contain the frame type (see [#1528](https://github.com/quicwg/base-drafts/pull/1528))

* Additional -13 features
  * ACK_ECN
  * Symmetric stateless reset

* HQ: Do any HTTP request at all

