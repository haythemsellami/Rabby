# Monad development SDK

`viem-2.57.18-04a83e04a783.tgz` is the built Viem fork at
[`04a83e04a783932e7aae1bd260d0de7ffa259671`](https://github.com/haythemsellami/viem/commit/04a83e04a783932e7aae1bd260d0de7ffa259671),
used through the `viem-monad` dependency alias. Existing `viem@2.47.6`
imports and the published SimpleKeyring dependency remain unchanged.

SHA-256:

```text
62eca299db65af779640cd2ec1cb2efc3e9d009d613b4a63de805775cfca6d11
```

The archive contains the source, CommonJS/ESM builds, declarations, and upstream
license from Viem's `src` package. It was produced with `npm pack --ignore-scripts`
in the fork's `src` directory after the CJS, ESM, and declaration builds passed.
To regenerate, check out the exact revision, run `pnpm build`, and run
`npm pack --ignore-scripts --pack-destination /path/to/Rabby/vendor` from `src`.
Verify the archive and regenerate the Yarn lockfile when intentionally updating it.

The exact `ox@0.14.65` dependency has a version-scoped exception to Rabby's
15-day release-age gate in `.yarnrc.yml`. Dependency install scripts remain disabled.
This artifact is for the opt-in development integration; it is not a published
Viem release or evidence of network activation.
