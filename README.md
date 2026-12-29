# Rust (Ferrite) template for AMP

A modified copy of [Greelan's Rust template](https://github.com/Greelan/AMPTemplates/tree/dev) that adds Rust's
new-engine (Ferrite) server branches.

**Status: experimental.** On 29 December 2026 a vanilla `new-engine` server installed, started and connected to AMP's RCON
on Linux, in AMP's Debian 13 container. Joining, stopping, and running with Carbon or Oxide have not been confirmed, and the
Windows scripts have not been run. Use a new test instance.

## Add it to AMP

Add `RR-NZ/AMPTemplates:rust-ferrite` as a configuration repository, fetch, then create a **Rust (Ferrite)** instance.

## What differs from Greelan's template

- **Server Branch** adds `new-engine` (the default), `new-engine-release` and `new-engine-staging`.
- Changing between Unity and Ferrite branches removes the old engine's files before the update. Saves, plugins, configs
  and data are kept, but back up first.
- **Carbon** and **uMod/Oxide** downloads match the installed engine. Removing Oxide from Ferrite also removes the game files
  it replaced, so that SteamCMD restores them.
- On Linux, the server's `bin` folder is added to the library path.
- Once RCON connects, AMP shows only RCON's console output. Ferrite sends most lines both ways, so they appeared twice.

## Known limits

- RCON does not carry stack traces or Steam's own messages, so AMP's console leaves them out once RCON connects. To see them
  while debugging, set `App.IgnoreSTDOUTAfterRCON=False` in the instance's `GenericModule.kvp` while the instance is stopped.
- On 29 December 2026 Carbon had no `production_ferrite_build`, the one meant for `new-engine`. Carbon is not installed in
  that case and the update log says so. Use `new-engine-release`, or Oxide.
- On Linux, `libdoorstop.so ... cannot be preloaded: ignored` is expected. It is Carbon's loader for Unity, which Ferrite
  does not use.
- AMP's `cubecoders/ampbase:debian` container (Debian 13) is recommended on Linux.
