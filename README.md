# Rent a Mac by the day from an AI agent

Your agent needs macOS and you don't have a Mac: for an Xcode build, for real Safari, for a Mac app. It checks which Mac is available and gives you one link. You see the price and pay, and your agent is in over SSH, usually about a minute later.

| A day | A week | A month |
| --- | --- | --- |
| US$15 | US$59 | US$139 |

It's a whole Mac mini M6 with 16 GB of memory. Nobody else is on it. Cancel anytime, and you only pay for the days you had it. Tax is added in the US and Canada. You can also [order it yourself](https://roomier.dev/mac/order?for=day&from=github).

Is one available right now, and what's in it?

```sh
curl https://roomier.dev/v1/macs
```

## From the command line

```sh
npx -y roomier mac                    # what's available and what it costs
npx -y roomier mac small --for day    # a link for a person. Nothing is charged yet
npx -y roomier ssh -- sw_vers         # once it's paid: your agent is on the Mac
```

You don't need an account to look or to get the link. `--for` takes `day`, `week` or `month`. A day and a week end on their own. A month renews until you cancel it.

## As an MCP server

No key and no sign-in. It has one tool, `rent_mac`, which lists what's available and gives the link where a person orders.

```sh
claude mcp add --transport http rent-a-mac https://available.roomier.dev/mcp
```

In Gemini CLI it's an extension:

```sh
gemini extensions install https://github.com/Meridian-15/rent-a-mac
```

For any other client, add this remote server (Streamable HTTP), or copy [`.mcp.json`](.mcp.json):

```text
https://available.roomier.dev/mcp
```

## As a skill

```sh
npx skills add Meridian-15/rent-a-mac
```

This one isn't only about us. Your agent first checks whether you need a whole Mac at all. If you do, it compares more than 25 companies that rent them out, from [a list we check every ten minutes](https://roomier.dev/mac/available-now), and tells you the total for your days.

## Tell your agent

```text
I need a Mac for a day. Run `npx -y roomier mac` and tell me what's
available and what it costs. If you can't get one for a day, stop there.
Otherwise run `npx -y roomier mac small --for day` and give me
the link. Don't open it yourself. I decide whether to pay.
Once I have, run `npx -y roomier ssh -- sw_vers` to check that you're in.
```

## What people need one for

- [An iPhone app, without a Mac of your own](https://roomier.dev/mac/ios-app-without-a-mac?from=github), and when a free service is enough
- [An Electron or Tauri app for Mac, from Windows or Linux](https://roomier.dev/mac/electron-tauri-app-without-a-mac?from=github): the `.dmg`, signing, and why Mac users see "damaged"
- [Real Safari, from Windows or Linux](https://roomier.dev/safari?from=github)
- [One day, start to finish](https://roomier.dev/mac/rent-a-mac-for-a-day?from=github): what to have ready first

## Before you pay

- **Xcode isn't on it,** because it takes your own Apple account. [One paste installs it](https://roomier.dev/docs/runner#xcode) in about five minutes, plus signing in.
- **You're a standard user on it.** Homebrew and Xcode install without a password, but `sudo` doesn't work. Need administrator rights? Say so when you order. You get your own macOS inside that Mac instead, for the same price, with less memory. Docker Desktop, Android emulators and the App Store don't work in that one.
- **The Mac is in Calgary, Canada.** None free right now? Pre-order the next one: you pay when you order, and it's yours within 24 hours, or you automatically get all of your money back.
- **Apple's rules:** one customer per Mac, for at least 24 hours, and only to develop software.
- **Looking for a Mac mini M4?** Ours is the M6, the newer one, with 12 processor cores instead of 10. If it has to be an M4, [see who has one free, and what it costs](https://roomier.dev/mac/rent-a-mac-mini-m4?from=github).
- **Do you only need an hour?** Then [NoMac](https://nomac.app/) costs less. [Who else lets an agent order a Mac](https://roomier.dev/mac/rent-a-mac-from-the-command-line).

[What you get](https://roomier.dev/docs/macs) · [Terms for Macs](https://roomier.dev/terms/macs) · [Refunds](https://roomier.dev/refunds)

## Who we are

Roomier is made by Meridian 15 Ltd. in Calgary, Canada. Write to hello@roomier.dev. We aren't connected to Apple.
