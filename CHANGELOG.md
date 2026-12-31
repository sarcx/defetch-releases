# Changelog

## v0.57.0 — 2026-12-31

- Show the shared folder's path in a smaller font

## v0.56.0 — 2026-12-31

- Add an Add to Stremio button to the TV app's settings

## v0.55.0 — 2026-12-30

- Keep a torrent's title when an old peer lists it

## v0.54.0 — 2026-12-30

- Find torrent files by the .torrent's own name

## v0.53.0 — 2026-12-30

- Read the shared files in the background at start

## v0.52.0 — 2026-12-30

- Stop a download picked by mistake, on the TV and with the stop command

## v0.51.0 — 2026-12-28

- Show the shared folder in the TV app's settings

## v0.50.0 — 2026-12-27

- Find or ask for a relay on a computer's first start

## v0.49.0 — 2026-12-19

- Keep the media server on the same port across restarts

## v0.48.0 — 2026-12-19

- Show download progress on the file and a Downloads folder in the media server

## v0.47.0 — 2026-12-18

- Mark files in a format the TV cannot decode in hardware

## v0.46.0 — 2026-12-13

- Recognise more episode names and frame what the remote is on

## v0.45.0 — 2026-12-13

- Recognise more ways of naming episodes

## v0.44.0 — 2026-12-13

- Match a series by any year it ran

## v0.43.0 — 2026-12-13

- Make the focused button on the TV stand out

## v0.42.0 — 2026-12-12

- Recognise spelled-out episodes and dubbed series

## v0.41.0 — 2026-12-12

- Recognise series named with a franchise ahead

## v0.40.0 — 2026-12-12

- Add quick jumps to the top and end of the TV's grid

## v0.39.0 — 2026-12-12

- Show only upright posters in the TV's file grid

## v0.38.0 — 2026-12-12

- Show the TV's files as a grid of boxes

## v0.37.0 — 2026-12-12

- Move cinema mode and downloads at once to Settings

## v0.36.0 — 2026-12-12

- Add a switch for the media server

## v0.35.0 — 2026-12-12

- Let players on the TV find downloads by themselves

## v0.34.0 — 2026-12-12

- Ship one TV app per kind of chip

## v0.33.0 — 2026-12-12

- Share downloads with other players over WebDAV

## v0.32.0 — 2026-12-06

- Open the TV app on the file list

## v0.31.0 — 2026-12-06

- Save TV downloads where other apps can see them

## v0.30.0 — 2026-12-05

- Download a whole collection, a few files at a time

## v0.29.0 — 2026-12-05

- Share each peer's film lookups with its file list

## v0.28.0 — 2026-12-05

- Show films with poster and details in cinema mode

## v0.27.0 — 2026-11-29

- Refresh the shared files in the background, gently

## v0.26.0 — 2026-11-29

- Show series in Stremio, one entry each

## v0.25.0 — 2026-11-29

- List the Stremio catalog's films by their IMDb id

## v0.24.0 — 2026-11-29

- Show film posters in the Stremio catalog

## v0.23.0 — 2026-11-28

- Give the TV app cinema mode, on by default

## v0.22.0 — 2026-11-28

- Browse and download the swarm's files on the TV

## v0.21.1 — 2026-11-28

- Keep the TV app's relay setting across restarts
- Build the macOS binary on macOS 15

## v0.21.0 — 2026-10-27

- Add an Upgrade button to the Android TV app

## v0.20.0 — 2026-10-27

- Suggest the relay of a peer on the same network

## v0.19.0 — 2026-10-27

- Publish the Android TV app with each release
- Add an Android TV app that runs defetch for Stremio
- Add a Stremio add-on that plays films from the swarm
- Fix upgrades failing twice in a row on Windows

## v0.18.0 — 2026-10-07

- Find the swarm again without --relay or --peer

## v0.17.0 — 2026-10-07

- Hide developer notices unless they are asked for

## v0.16.0 — 2026-10-07

- Add a cinema mode that lists only movies

## v0.15.1 — 2026-10-07

- Add helper to label files with their torrent

## v0.15.0 — 2026-09-14

- Reach peers directly over IPv6
- Keep the status line and peer list honest

## v0.14.2 — 2026-09-13

- Keep the remembered directory beside the program

## v0.14.1 — 2026-09-13

- Build expected settings paths with path.join

## v0.13.6 — 2026-09-13

- Show estimated time left in download status

## v0.13.5 — 2026-09-13

- Restart into the new version after upgrading

## v0.13.4 — 2026-09-12

- Track requests per block, not per piece

## v0.13.3 — 2026-09-12

- Only pass on torrents with a live swarm

## v0.13.2 — 2026-09-04

- Announce a file only once it is really there

## v0.13.0 — 2026-08-19

- Download BitTorrent files where they will live
- Fetch a torrent from the peer that advertised it
- Let pruning survive a draft with no tag

## v0.12.3 — 2026-08-19

- Wait for published files, not verified pieces

## v0.12.0 — 2026-08-19

- Download files from the BitTorrent swarm

## v0.11.0 — 2026-08-19

- Share torrent contents across the swarm

## v0.10.1 — 2026-08-19

- Show torrent contents that no peer holds yet

## v0.10.0 — 2026-08-19

- Read .torrent files beside the shared data
- Bump checkout and setup-node from v5 to v7
- Bump checkout and setup-node to v5
- Strip whitespace from the release token everywhere
- Publish release assets without Actions storage

## v0.9.0 — 2026-08-18

- Add NAT traversal so peers can leave the relay
- Make every shared directory removable
- Add multiple shared directories to shared command
- Show shared folder path in shared command
- Rename share command to shared
- Remove get command in favor of files picker
- Add background downloads with live status view
- Retain CI build artifacts for one day

## v0.8.5 — 2026-07-23

- Extract commit-message cleanup into cleanMessage helper

## v0.8.4 — 2026-07-22

- Fix interactive file picker by resuming stdin

## v0.8.3 — 2026-07-22

- Add fallback when commit generator returns a bump line

## v0.8.2 — 2026-07-22

- Trim whitespace from the releases token so CI can push docs

## v0.8.1 — 2026-07-22

- Publish release docs to the public releases repo

## v0.8.0 — 2026-07-22

- Add interactive file picker for the files command

## v0.7.0 — 2026-07-22

- Remove announce command and require peer slug

## v0.6.0 — 2026-07-22

- Add human-readable slug label for peers

## v0.5.9 — 2026-07-22

- Show a progress bar while upgrading

## v0.5.8 — 2026-07-22

- Poll for updates every minute using conditional GET

## v0.5.7 — 2026-07-22

- Add CLAUDE.md and note auto-generated commit msgs

## v0.5.6 — 2026-07-22

- Add one-command release script

## v0.5.5 — 2026-07-22

- Show peer count instead of chunks in progress bar

## v0.5.4 — 2026-07-22

- Show a download progress bar with speed

## v0.5.3 — 2026-07-22

- Show an update notice in the status line

## v0.5.2 — 2026-07-22

- Show human-readable file sizes in the files list

## v0.5.1 — 2026-07-19

- Evict relay peers on tunnel close and stop re-gossip
- Drop Intel Mac build from the release workflow

## v0.5.0 — 2026-07-19

- Add upgrade command pulling from public releases repo

## v0.4.0 — 2026-07-19

- Reject peerId collisions and add ephemeral ids

## v0.3.0 — 2026-07-19

- Add relay tunneling for peers behind NAT
- Add tests for config, handlers, and end-to-end transfer

## v0.2.0 — 2026-06-10

- Add updated-dev command
- Add status line
- Add command version
- Make test command Windows-friendly

## v0.1.0 — 2026-05-25

- Add release workflow building binaries on tag push
- Initial defetch: serverless P2P file-sharing CLI

