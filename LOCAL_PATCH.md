# Local Splash image staging change

Base: upstream Splash 1.8.2, commit `dc47951c3e2b778f3acae00dfd598eaa1be59c1b`.

This local source runtime raises the native engine's pending image RGB staging
budget from 256 MiB to 1 GiB per priority group (foreground; normal/background)
and raises the prepared-image LRU cache from 256 MiB to 1 GiB. The installed
model and chat data remain in `~/Library/Application Support/Splash` via
`SPLASH_DATA_DIR`. The signed Splash.app bundle is left untouched; the app is
launched with `SPLASH_RUNTIME` pointing here. A per-user LaunchAgent sets both
variables at login so Dock launches keep using this runtime.

Rollback: boot out and remove
`~/Library/LaunchAgents/com.omid.splash-image-staging-1g-env.plist`, unset
`SPLASH_RUNTIME` and `SPLASH_DATA_DIR` for the current login, then reopen
`/Applications/Splash.app`. The original runtime files were backed up under
`~/LocalLLM/splash-picker-v2/backup/splash-runtime-before-image-staging-*`.

The 1 GiB limit is a cap, not a reservation. Actual allocations grow only as
image transfers are requested. Foreground and normal/background groups each
have a 1 GiB allowance, so concurrent transfers across both groups can use up
to 2 GiB for staging, in addition to the Python image cache.
