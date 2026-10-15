---
layout: gui-doc
title: "Surface and Overlay"
root_url: https://neurons-me.github.io/
root_title: neurons.me
mepath:
  - text: NRP
    url: https://neurons-me.github.io/NRP/
crumb: "Surface and Overlay"
docs_url: https://neurons-me.github.io/docs/
github_url: https://github.com/neurons-me/neurons-me.github.io/blob/main/docs/NRP/Surface-and-Overlay.md
canonical: https://neurons-me.github.io/NRP/Surface-and-Overlay.html
---

# Surface and Overlay

The `@` operator in an NRP expression overlays a namespace onto a surface.

---

## Concept

Normal internet: you visit `https://wikipedia.com`. One channel. The page serves you.

With Beatle + NRP: you visit `https://wikipedia.com` as normal, and you also open a channel to `me://jabellae @ wikipedia.com`. Two channels coexist.

```txt
Browser HTTP:   https://wikipedia.com/Scarab  (stateless, public)
Beatle NRP:     me://jabellae @ wikipedia.com  (bidirectional, namespaced)
```

You read the Wikipedia article as anyone would. You also have an open `.me` session projected over that surface — annotations, shared context, audience, capabilities — whatever `jabellae`'s namespace exposes there.

---

## Syntax

```txt
namespace @ surface

jabellae @ wikipedia.com
jabellae + alex @ wikipedia.com
(jabellae ∩ team.acme) @ "https://wikipedia.com/Scarab"
```

Quoted surfaces support full URIs:

```txt
jabellae @ "https://wikipedia.com/Scarab"
jabellae @ "https://docs.internal.acme.com/api/v2"
```

Bare surfaces are hostname tokens:

```txt
jabellae @ wikipedia.com
jabellae @ localhost
jabellae @ suis-macbook-air.local
```

---

## Precedence

`@` binds tighter than `∩` and `+`:

```txt
jabellae + alex @ wikipedia.com
  = jabellae + (alex @ wikipedia.com)
```

To overlay a union, use parentheses:

```txt
(jabellae + alex) @ wikipedia.com
```

---

## Ports, schemes and what `@` does not do

- A bare surface is a host, optionally with a port: `jabellae @ localhost`, `jabellae @ localhost:55858`. A scheme, an IPv6
  literal or a path needs the quoted form: `jabellae @ "http://localhost:55858/.me"`.
- The port is part of the **surface** (the page or door the interface is open on). It is not part of the namespace
  (`jabellae`): `jabellae @ localhost:55858` and `jabellae @ localhost:55859` are the same namespace over two surfaces.
- `@` states a **context**. It does not redirect the transport: the requests of `jabellae` do not go to `localhost:55858`
  because of it. Where a request or a signed proof goes is decided by the link's declared transport ([v0.4 draft R6](./v.0.4.0-draft.md)).
- The namespace's path and the surface's path are independent: `jabellae/notes @ "https://example.com/articles/x"` has the
  tree path `/notes` and the web path `/articles/x`; neither is read from the other.
- A client may leave `@ surface` out of what it shows when the surface has been **checked** to be a transport that answers for
  that namespace. That is a relation that was verified, not equality of two names, and it is not proof of authority over the
  namespace (v0.4 draft §3b).

---

## What Surface Means to the Resolver

The surface is a hint to the NRP server about the context of the channel. The server may:

- Use the surface to scope the resolved capabilities (e.g. "what does `jabellae` expose specifically on `wikipedia.com`?")
- Include surface in the audience computation
- Constrain disclosure based on surface policy

The surface value is passed through the `NamespaceChannel.surface` field after resolution.

---

## Surfaces in the Stack

```txt
Surface type       Example
──────────────     ─────────────────────────────
local monad        suis-macbook-air.local
hostname           cleaker.me
full URI           "https://wikipedia.com/Scarab"
service endpoint   "ws://local.netget/nrp"
```

---

## See Also

- [NRP Expression Parser](./NRPExpression-Parser.md)
- [NamespaceChannel](./NamespaceChannel.md)
- [Surface Access Points and Routing](./Surface-Access-Points-and-Routing.md)
- [Namespace Protocol Resolution](./Namespace-Protocol-Resolution.md)
