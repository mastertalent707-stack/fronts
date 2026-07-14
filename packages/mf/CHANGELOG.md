# @fronts/mf

## 2.0.0-next.1

### Patch Changes

- 20bc8f3: Validate requests before Module Federation registration, map registration errors, and stop before
  load or preload when registration cancels the operation.
- 93bab06: Snapshot Module Federation sources and pass mutable remote copies to the official runtime so its
  normalization cannot rewrite resolved deployment data.
- a11aa88: Reject ambiguous Module Federation remote definitions that provide both entry and version instead of exactly one deployment locator.
- 5c0706b: Require the Module Federation remote definition itself to be an own source property.
- aa2b2b3: Reject inherited Module Federation source fields that would be dropped before runtime registration.
- bbd174d: Reject reuse of a Module Federation remote name for a different source or resolved version on the same runtime instance unless force replacement is explicit.
- 1d21b4e: Publish the first complete Fronts 2.0 application runtime alpha, including the framework-neutral
  protocol and host, Module Federation 2 adapter, React and Vue 3 adapters, isolation containers,
  production replacement controls, observability, and examples.
- 8877f6d: Add correlated host operation contexts to resolver, loader, and container extension boundaries.
- 1f6252b: Validate Module Federation exposes before remote registration in preload operations, matching load behavior.
- e74981b: Reject malformed Module Federation remote and adapter fields before they reach official runtime
  branching and preload logic.
- Updated dependencies [e06b8da]
- Updated dependencies [bcd3df0]
- Updated dependencies [c3fe275]
- Updated dependencies [bc80dfb]
- Updated dependencies [7522487]
- Updated dependencies [221f1e5]
- Updated dependencies [a74c397]
- Updated dependencies [f48a1c8]
- Updated dependencies [44457b0]
- Updated dependencies [2069f8c]
- Updated dependencies [5a57541]
- Updated dependencies [2ca3604]
- Updated dependencies [a0ed61f]
- Updated dependencies [9aa4fac]
- Updated dependencies [b0f28b5]
- Updated dependencies [d641651]
- Updated dependencies [cdb3121]
- Updated dependencies [b2ec9e4]
- Updated dependencies [93189ef]
- Updated dependencies [71d3bc6]
- Updated dependencies [08db35a]
- Updated dependencies [be3ab20]
- Updated dependencies [7f8372b]
- Updated dependencies [e399e31]
- Updated dependencies [a13a774]
- Updated dependencies [61243c1]
- Updated dependencies [0b09d48]
- Updated dependencies [79a9f8e]
- Updated dependencies [51312fb]
- Updated dependencies [23f1c69]
- Updated dependencies [84bc146]
- Updated dependencies [501bca0]
- Updated dependencies [91ef583]
- Updated dependencies [928aca2]
- Updated dependencies [7d2037c]
- Updated dependencies [378a834]
- Updated dependencies [a47bf1e]
- Updated dependencies [25b86ce]
- Updated dependencies [1c62868]
- Updated dependencies [e50dc9b]
- Updated dependencies [6d837e4]
- Updated dependencies [912f0a8]
- Updated dependencies [49c3290]
- Updated dependencies [1a41921]
- Updated dependencies [1f8d692]
- Updated dependencies [aa725ec]
- Updated dependencies [9ffd0d5]
- Updated dependencies [7983536]
- Updated dependencies [35a067b]
- Updated dependencies [65b8c89]
- Updated dependencies [284d964]
- Updated dependencies [e1f2cda]
- Updated dependencies [623c1d5]
- Updated dependencies [82fb033]
- Updated dependencies [e89650d]
- Updated dependencies [d881ac8]
- Updated dependencies [2848fac]
- Updated dependencies [6554730]
- Updated dependencies [d41af74]
- Updated dependencies [1d21b4e]
- Updated dependencies [8877f6d]
- Updated dependencies [ec6d921]
- Updated dependencies [f6d88ed]
- Updated dependencies [31585fa]
- Updated dependencies [fb05f23]
- Updated dependencies [ac27826]
- Updated dependencies [d44288b]
- Updated dependencies [48147e0]
- Updated dependencies [1a0758a]
- Updated dependencies [c519dde]
- Updated dependencies [23c2584]
- Updated dependencies [ea3277c]
- Updated dependencies [e2275e4]
- Updated dependencies [2d69442]
- Updated dependencies [3d47d4b]
- Updated dependencies [fc5086a]
- Updated dependencies [2afdec0]
  - @fronts/core@2.0.0-next.1
