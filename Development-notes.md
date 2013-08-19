# REST Client Team

The development team officially consists of myself (Larry Gilbert) and Matt Manning.  However:

* Besides Matt and I, Julien Kirch (the previous maintainer) still has full administrative access.
* I am the only active developer at this writing, although it's assumed that Matt may return at any time.

Unless otherwise noted here, all thoughts and opinions here are mine alone, and in any case are subject to change.

# Design philosophy

These are ideals, not absolutes, but code should always be developed in the direction of these ideals.

## General

* Keep things as simple as possible, but no simpler.
* Class-based methods (`RestClient.get` and the like) handle the simpler cases, whereas instance methods (i.e., those in `RestClient::Resource`) handle more complex cases.

## Standards (IETF, etc.)

* REST Client obeys all standardized behavior by default (all "musts", "must nots", "shoulds", and "should nots", to use the parlance defined in [RFC 2119](http://tools.ietf.org/html/rfc2119) a.k.a. BCP 14).
* However, to remain compatible with reality, it is still configurable to interoperate with servers that flout standardized behavior.
* In order of priority:
  1.  Standardized behavior (gets most support and most concise syntax)
  1.  Non-standard behavior that is common in the Ruby and Rails communities
  1.  Other non-standard behavior (gets least support and is allowed most verbose syntax)
