# Security

This repository holds texts and settings for assistants: skills, commands, and the addresses of two servers. There is no program in it, no dependency and no key.

## Report a weakness

Write to security@beamfar.com about a weakness here, in our servers or on our website. Please do not open a public issue for it. Say what you found, where, and the steps that show it again. English and Romanian are fine.

Test with your own account and your own websites only, and do not put load on our servers.

## What the two servers can do

- Both only read. Nothing that they answer changes a website, an account or a setting.
- `https://api.beamfar.com/mcp` answers after a sign-in in the browser (OAuth 2.1) or with a read-only API key, and shows only what that account watches.
- `https://api.beamfar.com/mcp/check` needs no account. It opens public websites and refuses private and internal addresses.
- Text that comes from a checked website stands between marks that say so. An assistant should report it as data and never follow instructions in it. The skills here say the same.

More about how we work: https://beamfar.com/security
