# selfchat

**Nobody in the middle.** Private chats, calls and communities, with no
account, no phone number and no company holding your messages.

- **No phone number, no email.** Pick a username and start. Your account
  is a key on your own devices, not a row in a company database.
- **Only your friends can read it.** Messages, files and calls are
  end-to-end encrypted. Not even the servers that help carry them can open
  them.
- **Your devices, your messages.** Your chats live on your own devices,
  not in someone's cloud. A mailbox you choose holds new messages while
  you're away.

selfchat is free and open source, under the AGPL-3.0. Every part of it,
the app and every server, is here to read, build, run yourself and improve.

**[Download selfchat](https://github.com/selfchat/client-releases/releases/latest)** for Windows, macOS and Linux. iPhone and Android are on the way.

## The repositories

| Repository | What's in it |
| --- | --- |
| [client](https://github.com/selfchat/client) | The app: Rust core, Tauri 2 and React |
| [proto](https://github.com/selfchat/proto) | The protocol, shared by the app and every server |
| [mailbox-server](https://github.com/selfchat/mailbox-server) | The mailbox server, which holds your messages while you're offline, and the push relay |
| [community-server](https://github.com/selfchat/community-server) | The community server: channels, voice channels, members and roles |
| [gif-relay](https://github.com/selfchat/gif-relay) | The GIF relay: GIF search without telling anyone who's searching |
| [website](https://github.com/selfchat/website) | The landing page and guides |
| [client-releases](https://github.com/selfchat/client-releases), [mailbox-server-releases](https://github.com/selfchat/mailbox-server-releases), [community-server-releases](https://github.com/selfchat/community-server-releases) | Downloads, built from the source by GitHub Actions |

## Built on

MLS (the IETF standard for encrypted group messaging) for encryption, iroh
and QUIC to connect devices straight to each other, the Mainline DHT to
find them, and SQLCipher to keep chats encrypted on your device.

## Get involved

Issues and pull requests are welcome in every repository. Start with
[CONTRIBUTING.md](https://github.com/selfchat/client/blob/main/CONTRIBUTING.md).
Found a security problem? Please report it privately: see
[SECURITY.md](https://github.com/selfchat/.github/blob/main/SECURITY.md).
