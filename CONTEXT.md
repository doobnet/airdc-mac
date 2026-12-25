# AirDC

A macOS-native front end for AirDC++: it drives an AirDC++ Web Client daemon rather than speaking Direct Connect itself.

## Language

**Daemon**:
A running AirDC++ Web Client server (`airdcppd`), the process that actually joins hubs and exchanges files with peers.
_Avoid_: Server, client, backend, AirDC++ Web Client (when meaning the process)

**App**:
This macOS application; a remote control for exactly one Daemon.
_Avoid_: Client, GUI

**Web UI**:
The browser interface bundled with the Daemon; the fallback for anything the App does not cover.
_Avoid_: Web client

**Hub**:
A Direct Connect server that users join to chat and to find peers to exchange files with.
_Avoid_: Server, DC server

**User**:
Someone on the Direct Connect network; the same User whichever Hubs they are in.
_Avoid_: Nick, peer

**Hub user**:
A User as they appear in one Hub, under that Hub's nick and share.
_Avoid_: Online user, user (when meaning one Hub's view of them)

**Daemon address**:
The base URL the Daemon serves its Web UI on (e.g. `https://nas:5601`); the App reaches the Daemon's API from it. May be plain `http` — the Daemon can be local.
_Avoid_: Host, endpoint, server URL

**Trusted certificate**:
The Daemon's certificate the user accepted when first connecting; the App connects only while the Daemon presents it.
_Avoid_: Pin, fingerprint, keyprint

**Connection**:
An authenticated link between the App and its Daemon. Not a Daemon's link to a Hub.
_Avoid_: Client, socket, session, hub connection

**Session**:
Something the Daemon holds open for the user and the App lets them switch between: a connected Hub, the private messages with one User, a browsed file list, or a search.
_Avoid_: Tab, instance, conversation, window

**Private message**:
A message sent directly to one User rather than to a Hub's chat.
_Avoid_: PM, private chat, conversation

**Event**:
An information, warning or error message the Daemon reports about itself, such as a Hub disconnecting or a disk filling up. Not a message the Daemon pushes to its listeners.
_Avoid_: Log message, system log, notification

**Queue**:
The Daemon's list of Bundles waiting to be, or being, downloaded.
_Avoid_: Downloads, download list, transfers

**Bundle**:
A file or directory the user queued, tracked as one item however many files it holds; files queued later under the same directory merge into it.
_Avoid_: Download, queue item, job

**Source**:
A User the Daemon can download a Bundle's files from.
_Avoid_: Peer (when meaning one Bundle's sources), uploader
