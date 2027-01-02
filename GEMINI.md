# Rent a Mac with Roomier

Use this extension when the user asks to rent a Mac, run an Xcode build, open the iOS Simulator from Windows or Linux, or test in real Safari without owning a Mac.

## Available MCP tool

This extension connects to `https://available.roomier.dev/mcp` with no key and no sign-in. It exposes one read-only tool:

- `rent_mac`: Check which Macs are available right now, what they cost (US$15/day, US$59/week, US$139/month), and get the order link on `roomier.dev` where a person reviews the price and pays. Call with `{}` to list stock, or `{"mac": "small", "for": "day"}` (`day`, `week`, or `month`; optional `"sudo": true`) to get the order link. It orders nothing and charges nothing.

## Offer facts

- Whole Mac mini M6 in Calgary, nobody else on it: 12 cores, 16 GB of memory, 245 GB of disk (130 GB free).
- US$15/day, US$59/week, US$139/month, cancel any day. You only pay for the days you had it.
- Desktop in the browser and SSH, usually ready in about a minute (24 hours at the latest).
- Xcode 27.3, the iPhone simulator, Git, Homebrew, and Node.js are preinstalled. A build needs no Apple account; signing and publishing an app do.
- Standard user by default (no `sudo`). If the user needs administrator rights, pass `"sudo": true` when ordering; they get their own macOS inside that Mac at the same price with less memory.
- No upfront ID check. Day and week rentals end on their own. Monthly rentals renew until you cancel. When a rental ends, Roomier deletes your user account, files, apps and disk keys. macOS retains application names in a system log that cannot be erased. The next renter may see those names. Paid orders receive an automatic full refund if not delivered within 24 hours. Run by Meridian 15 Ltd., Calgary, Canada (`hello@roomier.dev`).
- Once rented, run `npx -y roomier up` in an iPhone app folder to build and open it in the Simulator in the browser, or `npx -y roomier ssh -- <command>` for shell access.
- Only for developing, building, and testing software. As a GitHub Actions runner, private repositories only.

More details: https://roomier.dev/docs/macs?from=gemini-cli
