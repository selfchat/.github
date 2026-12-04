# Security

selfchat protects people's private messages, so we take security problems
seriously and are grateful to anyone who reports one.

## Reporting a problem

Please don't open a public issue. Report it privately instead: open the
**Security** tab of the repository it's in (for the app,
[selfchat/client](https://github.com/selfchat/client/security)), choose
**Report a vulnerability**, and tell us:

- what the problem is and what someone could do with it;
- how to reproduce it, and the version you used;
- anything else that helps, such as a fix you'd suggest.

Only the maintainers can see the report. We'll reply there, keep you up to
date while we fix it, and credit you in the advisory when it's published,
unless you'd rather we didn't.

## What's covered

Every selfchat repository: the app, the protocol, the mailbox server and
push relay, the community server, the GIF relay, the website, and the
release builds. Fixes go into the latest release; please update before
reporting.

Some things aren't a security problem in selfchat: a community server's
channel messages aren't end-to-end encrypted, and its owner can read them
(the app says so); and anyone who can use your unlocked device can read
your chats there.
