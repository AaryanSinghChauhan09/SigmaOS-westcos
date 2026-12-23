# SigmaOS-westcos

> SigmaOS component manager for WestCOS smart-card driver

Package/config manager for the WestCOS smart-card middleware
(`openct`/`opensc-tool` stack): installs the driver package, deploys
`openct.conf`, and provides status/lifecycle helpers — same pattern as the
other `sigmaos-*` app-manager components.

## Details

- **Kind:** shell script (`sigmaos-westcos` in `bin/`)
- **Language:** bash (POSIX-sh where possible)
- **Maturity:** Implemented — `test.sh`: syntax + metadata + isolated-HOME
  lifecycle checks
- **License:** GPL-3.0-or-later

## Build & Test

```sh
bash -n bin/sigmaos-westcos
test.sh
```

## Usage

```sh
sigmaos-westcos <install|deploy|status|remove|config|path>
```

Installs `openct` via sigmaos-pacman/pacman/apt (whichever exists), seeds
`config/openct.conf` into the config dir, and reports driver status.

## See Also

- [SigmaOS-crypto](https://github.com/AaryanSinghChauhan09/SigmaOS-crypto)
- [SigmaOS-system-certificate-store](https://github.com/AaryanSinghChauhan09/SigmaOS-system-certificate-store)
