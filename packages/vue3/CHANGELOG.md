# @fronts/vue3

## 2.0.0-next.1

### Minor Changes

- 84bc146: Add asynchronous resolution-aware container planning, pass resolved deployments into container preparation, and expose planners through the React and Vue host adapters.

### Patch Changes

- 7ab63b9: Abort pending asynchronous Vue configuration immediately so owned mount targets are rolled back even when configuration never settles.
- 3ba9b99: Stop Vue mounting and remove adapter-owned targets when application configuration is cancelled.
- 0b0ef2c: Compose configured Vue error handlers while preserving Fronts render readiness rejection and observer isolation.
- f0e32a8: Treat Vue update props consistently as own data fields when removing stale reactive keys.
- 67acda6: Isolate Vue remote host readiness and error observers so their exceptions cannot create unhandled promise rejections or alter remote state.
- fe31dd0: Store reactive Vue application props in a null-prototype object so update data cannot replace its prototype.
- 0461fa9: Normalize arbitrary Host rejection values without letting unstringifiable values break remote application error state.
- 4df353c: Settle Vue render readiness before invoking the optional error observer so observer failures cannot replace the application failure.
- f918f72: Remove Vue-owned Shadow DOM mount wrappers even when framework unmounting reports an error.
- 655f88a: Reset remote hooks to idle when their target disappears so exposed state matches teardown and later targets remount cleanly.
- b6af423: Clean failed Vue mount resources while preserving the external Fronts container target.
- 8088141: Remove the owned Shadow DOM wrapper when insertion fails after partially appending it.
- b239ff0: Wait for the previous remote application teardown before mounting a replacement from the Vue host
  composable.
- 1d21b4e: Publish the first complete Fronts 2.0 application runtime alpha, including the framework-neutral
  protocol and host, Module Federation 2 adapter, React and Vue 3 adapters, isolation containers,
  production replacement controls, observability, and examples.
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
