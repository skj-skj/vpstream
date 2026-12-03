# CHANGELOG

<!-- version list -->

## v0.22.4 (2026-12-03)

### Bug Fixes

- IPhone in a call: Full screen keeps the tiles, a muted mic is let go so the film is not turned
  down ([#43](https://github.com/skj-skj/vpstream/pull/43),
  [`c908f4c`](https://github.com/skj-skj/vpstream/commit/c908f4c7f786846e4f8dcd7d18ac77bd7dbb35c8))


## v0.22.3 (2026-12-02)

### Bug Fixes

- Install ffmpeg suggests apt autoremove for the old ffmpeg's leftover libraries
  ([#42](https://github.com/skj-skj/vpstream/pull/42),
  [`62393bc`](https://github.com/skj-skj/vpstream/commit/62393bc4cc9b705a5f20c0b80fb547f2047fac62))


## v0.22.2 (2026-12-01)

### Bug Fixes

- IPhone call sound: taps start the others' sound, the mic and camera are asked for together
  ([#41](https://github.com/skj-skj/vpstream/pull/41),
  [`ff20f86`](https://github.com/skj-skj/vpstream/commit/ff20f86481072115367e42b32267de6a4ce50ea5))


## v0.22.1 (2026-11-28)

### Bug Fixes

- Tapping Mic with no mic asks for it again, and says why it failed
  ([#40](https://github.com/skj-skj/vpstream/pull/40),
  [`5725de6`](https://github.com/skj-skj/vpstream/commit/5725de6d200792accf70f657bfdb69415ba084e2))


## v0.22.0 (2026-11-28)

### Features

- A video call while watching together, in the touch player
  ([`3fe4db2`](https://github.com/skj-skj/vpstream/commit/3fe4db2d07dbe4af3b90d4ca8e53ee996030401a))


## v0.21.1 (2026-11-28)

### Bug Fixes

- Watching alone, a stall no longer brings up the controls
  ([#38](https://github.com/skj-skj/vpstream/pull/38),
  [`3f85767`](https://github.com/skj-skj/vpstream/commit/3f85767cc7cd065289d141f2d7ccbb30b689ca9b))


## v0.21.0 (2026-11-27)

### Features

- A touch player for phones and laptops, with viewer names when watching together
  ([#37](https://github.com/skj-skj/vpstream/pull/37),
  [`3841834`](https://github.com/skj-skj/vpstream/commit/384183449b400b08b5208ea2a80f8ecd976128ed))

### Testing

- Wait for the LAN dashboard's close message, not the cleared address
  ([#36](https://github.com/skj-skj/vpstream/pull/36),
  [`bf0789f`](https://github.com/skj-skj/vpstream/commit/bf0789f571a5f2efdeed2c3b6c6031735d4babe0))


## v0.20.0 (2026-11-27)

### Features

- Subtitle size in browser mode, sized by the video's height
  ([#35](https://github.com/skj-skj/vpstream/pull/35),
  [`e7c7498`](https://github.com/skj-skj/vpstream/commit/e7c7498e7f6cf8a6989bd64fe25880d44367238f))


## v0.19.0 (2026-11-26)

### Features

- Watch together on Linux ([#34](https://github.com/skj-skj/vpstream/pull/34),
  [`ca58178`](https://github.com/skj-skj/vpstream/commit/ca58178be4cc0ea7de25945c4788663efb6b9a4a))


## v0.18.0 (2026-11-22)

### Features

- Watch together mode in browser mode (Termux) ([#33](https://github.com/skj-skj/vpstream/pull/33),
  [`1319e8b`](https://github.com/skj-skj/vpstream/commit/1319e8befc6e0bcbae838e458349cffb6938f88f))


## v0.17.1 (2026-11-19)

### Bug Fixes

- A shorter README, with Linux, Termux and Windows sections
  ([#32](https://github.com/skj-skj/vpstream/pull/32),
  [`8528ad0`](https://github.com/skj-skj/vpstream/commit/8528ad0729b4e356ee5e8657fd0251f0e5cb8de0))


## v0.17.0 (2026-11-19)

### Features

- Added Windows support ([#31](https://github.com/skj-skj/vpstream/pull/31),
  [`4fb730a`](https://github.com/skj-skj/vpstream/commit/4fb730a810bfdab1a6038d6b109efa169524a4b8))


## v0.16.1 (2026-11-17)

### Bug Fixes

- Caddy asks the gate at most 16 requests at once on Linux too
  ([#30](https://github.com/skj-skj/vpstream/pull/30),
  [`a5df78c`](https://github.com/skj-skj/vpstream/commit/a5df78ca369d5a8627bd0822e5ac57ce444e3097))


## v0.16.0 (2026-11-17)

### Features

- Local network mode and Termux support ([#29](https://github.com/skj-skj/vpstream/pull/29),
  [`e8e27f3`](https://github.com/skj-skj/vpstream/commit/e8e27f31416b73ad23b5f3c240d8f8fa95c68ee8))


## v0.15.2 (2026-11-17)

### Performance Improvements

- Release the code-quality pass of #28
  ([`537e296`](https://github.com/skj-skj/vpstream/commit/537e296fc0979a7bd12c6e06a9a0bbc9c735fe47))

### Refactoring

- Code-quality pass (shared helpers, show.py, faster tests, batched getfacl)
  ([#28](https://github.com/skj-skj/vpstream/pull/28),
  [`cc3ba90`](https://github.com/skj-skj/vpstream/commit/cc3ba90f3121816769bf0410b29fb6210d7b8f1b))


## v0.15.1 (2026-11-16)

### Bug Fixes

- Guess limit per IPv6 network, a dashboard authority for this host only, no control characters on
  the terminal ([#27](https://github.com/skj-skj/vpstream/pull/27),
  [`4a85bcb`](https://github.com/skj-skj/vpstream/commit/4a85bcb75904e0c3fb0999bd6f43b988fd664889))


## v0.15.0 (2026-11-16)

### Features

- Clean-install check, README in step with the CLI, uninstall --purge removes ffmpeg
  ([#26](https://github.com/skj-skj/vpstream/pull/26),
  [`6ccc0a7`](https://github.com/skj-skj/vpstream/commit/6ccc0a73cf3d12ccb037db12fb75032b52c45ded))


## v0.14.0 (2026-11-15)

### Features

- Optional HTTPS for streams with a Let's Encrypt IP certificate
  ([#25](https://github.com/skj-skj/vpstream/pull/25),
  [`fc1c8b1`](https://github.com/skj-skj/vpstream/commit/fc1c8b1f9b24953fae8df496209136508166c177))


## v0.13.2 (2026-11-15)

### Bug Fixes

- Start a browser stream of a prepared video without read access
  ([#24](https://github.com/skj-skj/vpstream/pull/24),
  [`858fbdd`](https://github.com/skj-skj/vpstream/commit/858fbdde50a09731ed9bcb9ee07b062a902a8928))


## v0.13.1 (2026-11-14)

### Bug Fixes

- Selftest on hosts with a global IPv6 address and a group-writable umask
  ([#23](https://github.com/skj-skj/vpstream/pull/23),
  [`c839e48`](https://github.com/skj-skj/vpstream/commit/c839e486b8ef4f37a3fbf482fedda18d73e19194))


## v0.13.0 (2026-11-14)

### Features

- Public dashboard over HTTPS with a password (--no-tailscale)
  ([#22](https://github.com/skj-skj/vpstream/pull/22),
  [`33fd9e8`](https://github.com/skj-skj/vpstream/commit/33fd9e8a630fa5b2dc1d82f77eec3422582cd569))


## v0.12.0 (2026-11-12)

### Features

- Full screen in the player, with a button and the f key
  ([#21](https://github.com/skj-skj/vpstream/pull/21),
  [`085fada`](https://github.com/skj-skj/vpstream/commit/085fada0522e85746c700a731d378657e0b78e34))


## v0.11.0 (2026-11-12)

### Features

- Client control in browser mode: approval cookie, viewer reports and commands
  ([#20](https://github.com/skj-skj/vpstream/pull/20),
  [`367b270`](https://github.com/skj-skj/vpstream/commit/367b270848d3a9f9438d632f06ef3826916b94fd))


## v0.10.1 (2026-11-12)

### Bug Fixes

- A prepared video whose file cannot be looked at is kept, not stale
  ([#19](https://github.com/skj-skj/vpstream/pull/19),
  [`6389c4f`](https://github.com/skj-skj/vpstream/commit/6389c4fe0939a9661c025a63e39fe9dc72cfc17e))


## v0.10.0 (2026-11-11)

### Features

- A dashboard that works on a phone: tabs, cards, progress and codes
  ([#18](https://github.com/skj-skj/vpstream/pull/18),
  [`06731cb`](https://github.com/skj-skj/vpstream/commit/06731cbe1c9a6ded8bba0d020615becb1649d390))


## v0.9.1 (2026-11-11)

### Bug Fixes

- Name the init segment of a burned-in version, so browsers can load it
  ([#17](https://github.com/skj-skj/vpstream/pull/17),
  [`c952b74`](https://github.com/skj-skj/vpstream/commit/c952b74e5512a5f1e6158bc33619ce69074239fb))


## v0.9.0 (2026-11-11)

### Features

- Browser mode with prepared HLS versions, prepare, ls and track-info
  ([#16](https://github.com/skj-skj/vpstream/pull/16),
  [`a0176ae`](https://github.com/skj-skj/vpstream/commit/a0176ae2bc1225fdcc63f5fb7305be10317d6704))


## v0.8.4 (2026-11-11)

### Bug Fixes

- Serve MKV files with a full seek index, so VLC resumes them quickly
  ([#15](https://github.com/skj-skj/vpstream/pull/15),
  [`3749019`](https://github.com/skj-skj/vpstream/commit/3749019b7316f31b0a596ed7a4b81f39e1894183))


## v0.8.3 (2026-11-11)

### Bug Fixes

- Count the bytes each viewer got from the kernel, not only from Caddy's log
  ([#14](https://github.com/skj-skj/vpstream/pull/14),
  [`8605f3c`](https://github.com/skj-skj/vpstream/commit/8605f3c8e7383fed5fa60e1e2fdab41c467295c3))


## v0.8.2 (2026-11-11)

### Bug Fixes

- Remove the ACL mask that setfacl leaves when the last entry is taken back
  ([#13](https://github.com/skj-skj/vpstream/pull/13),
  [`6663dc3`](https://github.com/skj-skj/vpstream/commit/6663dc384699b79e8e06a862e96bc9ff338ab63d))


## v0.8.1 (2026-11-11)

### Bug Fixes

- Vpstream start gives the service access to the caller's own videos
  ([#12](https://github.com/skj-skj/vpstream/pull/12),
  [`47935f5`](https://github.com/skj-skj/vpstream/commit/47935f5f80ebea18cf4da555d5a0424d3620e572))


## v0.8.0 (2026-11-11)

### Features

- Stream a file or a folder in direct mode, behind the gate
  ([#11](https://github.com/skj-skj/vpstream/pull/11),
  [`48597c0`](https://github.com/skj-skj/vpstream/commit/48597c0825d6852cf7720bde54fa7f772fcc5e97))


## v0.7.1 (2026-11-10)

### Bug Fixes

- Close what was opened, refuse a second daemon, and the other review findings
  ([#10](https://github.com/skj-skj/vpstream/pull/10),
  [`6fc696c`](https://github.com/skj-skj/vpstream/commit/6fc696cb1ff0cd475eeaa34db58a47077f750cc6))


## v0.7.0 (2026-11-10)

### Features

- Publish the dashboard with tailscale serve instead of a ufw rule
  ([#9](https://github.com/skj-skj/vpstream/pull/9),
  [`cff1037`](https://github.com/skj-skj/vpstream/commit/cff1037c07ad0680c542830f54970ff44a5812d0))


## v0.6.0 (2026-11-10)

### Features

- Add vpstream init and uninstall ([#8](https://github.com/skj-skj/vpstream/pull/8),
  [`e33dab4`](https://github.com/skj-skj/vpstream/commit/e33dab4e3963ce01c28e7095918757a7b4beffe5))


## v0.5.0 (2026-11-10)

### Features

- Add the firewall helper and close the stream port when the daemon starts
  ([#7](https://github.com/skj-skj/vpstream/pull/7),
  [`1584aa2`](https://github.com/skj-skj/vpstream/commit/1584aa2b4581cd915b03514ffc52a172bc2ca487))


## v0.4.0 (2026-11-10)

### Features

- Add the daemon with its unix-socket CLI and Tailscale-only dashboard port
  ([#6](https://github.com/skj-skj/vpstream/pull/6),
  [`acdef5e`](https://github.com/skj-skj/vpstream/commit/acdef5ec4f27005cf00c419e22040d34b297c2a8))


## v0.3.0 (2026-11-10)

### Features

- Add vpstream doctor and the configuration file ([#5](https://github.com/skj-skj/vpstream/pull/5),
  [`364af62`](https://github.com/skj-skj/vpstream/commit/364af6266dbaee33c960a6cc0a856c28e33d40a8))


## v0.2.1 (2026-11-10)

### Bug Fixes

- Install fallback fonts for burned-in subtitles ([#4](https://github.com/skj-skj/vpstream/pull/4),
  [`edc367d`](https://github.com/skj-skj/vpstream/commit/edc367d79ac70e990145162921282a691d33cabd))


## v0.2.0 (2026-11-09)

### Features

- Add vpstream install ffmpeg and vpstream update ffmpeg
  ([#3](https://github.com/skj-skj/vpstream/pull/3),
  [`ae667aa`](https://github.com/skj-skj/vpstream/commit/ae667aa105a9f9cd1248d851003893903a990ea6))


## v0.1.1 (2026-11-09)

### Bug Fixes

- Read mkvmerge WebVTT subtitles and keep image subtitles after a seek
  ([#2](https://github.com/skj-skj/vpstream/pull/2),
  [`d664e7f`](https://github.com/skj-skj/vpstream/commit/d664e7fa3170558cd22af4ad74a85e02f866bdc6))


## v0.1.0 (2026-11-09)

- Initial Release
