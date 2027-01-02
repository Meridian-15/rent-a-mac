# Rent a Mac from the CLI or an AI agent

Need a cloud Mac for an Xcode build, the iOS Simulator on Windows, real Safari, or a Mac app? Check what's available from the CLI, over HTTP, or through an MCP server, get one payment link, and connect over SSH or the browser desktop, usually in about a minute.

| A day | A week | A month |
| --- | --- | --- |
| US$15 | US$59 | US$139 |

A whole Mac mini M6 in Calgary, Canada that nobody else is on: 12 cores, 16 GB of memory, 245 GB of disk (130 GB free), with **Xcode 27.3 and the iPhone simulator already installed** (no Apple account needed to build) and **no upfront ID check**. Cancel anytime and pay only for the days you had it. Day and week rentals end on their own. Monthly rentals renew until you cancel. When a rental ends, Roomier deletes your user account, files, apps and disk keys. Paid orders receive an automatic full refund if not delivered within 24 hours. Tax is added in the US and Canada. Run by Meridian 15 Ltd., Calgary, Canada (`hello@roomier.dev`): order in your browser [for a day (US$15)](https://roomier.dev/mac/order?for=day&from=github) or [for a month (US$139)](https://roomier.dev/mac/order?for=month&from=github).

Check live availability and specs with no account:

```sh
curl https://roomier.dev/v1/macs
```

## From the CLI

```sh
npx -y roomier mac                    # check what's available and what it costs
npx -y roomier mac small --for day    # get a payment link for a person; nothing is charged yet
npx -y roomier ssh -- sw_vers         # once paid: run commands on the Mac over SSH
npx -y roomier up                     # build your iOS app on the Mac and open it in the Simulator
```

No account is required to check stock or generate a link. `--for` takes `day`, `week`, or `month`. A day and a week end on their own; a month renews until you cancel.

`npx -y roomier up` copies your Xcode, Expo, React Native, Flutter, or Capacitor project to the rented Mac, builds it there, and opens it in the iOS Simulator inside your browser, from Windows too. See [how iOS Simulator on Windows works](https://roomier.dev/mac/ios-simulator-on-windows?from=github).

## As an MCP server (no key)

One read-only tool, `rent_mac`, checks availability and returns the payment link for a person to approve. No API key and no sign-in:

```sh
claude mcp add --transport http rent-a-mac https://available.roomier.dev/mcp
```

In Gemini CLI it's an extension:

```sh
gemini extensions install https://github.com/Meridian-15/rent-a-mac
```

For Codex, Grok Build or any other Streamable HTTP MCP client, add this URL or copy [`.mcp.json`](.mcp.json):

```text
https://available.roomier.dev/mcp
```

## As a vendor-neutral agent skill

```sh
npx skills add Meridian-15/rent-a-mac
```

This skill works even if you never rent from us. Your agent first checks whether a free CI option (Expo, Codemagic, or GitHub Actions) already solves the task. If you do need a whole Mac, it compares 45 cloud Mac providers (210 prices) from [our live availability list](https://roomier.dev/mac/available-now?from=github) (checked every ten minutes) and [46 hosts on refund, ID, and Xcode policies](https://roomier.dev/mac/cloud-mac-hosts-compared?from=github), and calculates the total for your exact duration.

## Prompt for your agent

```text
I need a Mac for a day. Run `npx -y roomier mac` and tell me what's
available and what it costs. If you can't get one for a day, stop there.
Otherwise run `npx -y roomier mac small --for day` and give me
the link. Don't open it yourself. I decide whether to pay.
Once I have, run `npx -y roomier ssh -- sw_vers` to check that you're in.
```

## Monthly dedicated Mac mini comparison (checked January 1, 2027)

For ongoing iOS CI runners or 24/7 coding agents (Claude Code, Codex). Sorted by monthly price, lowest first, alphabetical on ties; prices from each host's own page or API on January 1, 2027:

| Host | Machine | Monthly | Day / min | Notes |
| --- | --- | --- | --- | --- |
| MacRun | M4, 16 GB | $119/mo | $15/day | No prorated monthly refunds after day 3 |
| MacRun | M6, 16 GB | $139/mo | $15/day | No prorated monthly refunds after day 3 |
| Roomier | M6, 16 GB (Calgary) | US$139/month | US$15/day | Cancel anytime, pay only for days used; Xcode 27.3 preinstalled; no ID check |
| Bookingmac | M4, 16 GB | $140/mo | $5.83/day | 24h minimum; payment fee applies on short rentals |
| Scaleway | M4-S, 16 GB (Paris) | €169/mo | €6/24h (€0.25/hr) | Raised from €149/mo on January 1, 2027 (M4-XL €369/mo) |

Full 45-provider (210-price) table with live 10-minute stock checks: [Mac mini rental prices](https://roomier.dev/mac/mac-mini-rental-prices?from=github) and [who has a Mac free right now](https://roomier.dev/mac/available-now?from=github).

## Guides by task

- [Scaleway Mac mini alternatives and live stock](https://roomier.dev/mac/scaleway-mac-mini-out-of-stock?from=github)
- [GitHub Actions macOS job queued? Five free fixes and live runner waits](https://roomier.dev/mac/github-actions-macos-queued?from=github)
- [Cheapest Mac for Xcode 27: buy an M1 or rent an M6?](https://roomier.dev/mac/cheapest-mac-for-xcode-27?from=github)
- [Dedicated Mac mini as a GitHub Actions runner](https://roomier.dev/mac/mac-mini-as-a-github-runner?from=github)
- [Dedicated Mac mini for Claude Code and coding agents](https://roomier.dev/mac/mac-mini-for-claude-code?from=github)
- [Which cloud Mac can you cancel early?](https://roomier.dev/mac/cancel-cloud-mac-early?from=github)
- [Codex Cloud made your iPhone app? How to build and install it without a Mac](https://roomier.dev/mac/ios-app-without-a-mac?from=github#codex-made-my-iphone-app-how-do-i-get-it-on-my-phone) (with our free MIT SwiftUI GitHub Actions template in [Meridian-15/swiftui-ios-without-a-mac](https://github.com/Meridian-15/swiftui-ios-without-a-mac))
- [Build an iPhone app without a Mac](https://roomier.dev/mac/ios-app-without-a-mac?from=github), including when free cloud builds are enough
- [Run the iOS Simulator on Windows](https://roomier.dev/mac/ios-simulator-on-windows?from=github)
- [Build and sign an Electron or Tauri Mac app from Windows or Linux](https://roomier.dev/mac/electron-tauri-app-without-a-mac?from=github)
- [Best cloud Mac mini hosting: 18 hosts' monthly terms and early cancellation](https://roomier.dev/mac/best-cloud-mac-hosting?from=github)
- [Port a Chrome extension to Safari without a Mac](https://roomier.dev/mac/chrome-extension-to-safari-without-mac?from=github)
- [Test in real Safari from Windows or Linux](https://roomier.dev/safari?from=github)
- [Mac mini M6 vs GitHub Actions macOS runner](https://roomier.dev/mac/mac-mini-m6-vs-github-macos-runner?from=github): 4 to 13x faster across 9 timed steps on three open iOS apps on December 30, 2026 (NetNewsWire clean build 18 s vs 189 s three-run median on `xcode-27`: 139, 189, and 210 s, with a fourth traced run at 129 s; whole script 3 min 9 s vs 35 min 9 s; GitHub's Macs are free in public repos; MIT script in [Meridian-15/ios-build-times](https://github.com/Meridian-15/ios-build-times))
- [46 cloud Mac hosts compared on refunds, ID checks, Xcode, and admin rights](https://roomier.dev/mac/cloud-mac-hosts-compared?from=github)
- [Rent a Mac for a day: what to have ready first](https://roomier.dev/mac/rent-a-mac-for-a-day?from=github)

## Before you pay

- **Xcode 27.3 and the iPhone simulator are already on it,** ready to build, with Git, Homebrew, and Node.js. A build needs no Apple account. You only need one to sign and publish your app. [Need another version?](https://roomier.dev/docs/runner?from=github#xcode)
- **Standard user, no `sudo`.** Xcode 27.3, the iPhone simulator, CocoaPods, fastlane, Flutter, Capacitor, Xcode archiving, temporary-keychain signing over SSH, Homebrew, Android emulators, and Docker (with Colima) all work without `sudo`. Access ends when the rental expires or you cancel early. The system deletes your user account, files, apps and disk keys. It restarts the Mac and verifies removal before the next customer gets access. macOS retains application names in a system log that cannot be erased. The next renter may see those names. If you need administrator rights, say so when ordering (or pass `--sudo` in the CLI) and you get your own macOS inside that Mac for the same price, with less memory (Docker Desktop, Android emulators, and the App Store don't run in that mode).
- **Location and delivery.** The Mac is in Calgary, Canada, and is usually yours in about a minute, 24 hours at the latest. When all Macs are rented, you can pre-order the next one: yours within 24 hours or an automatic full refund.
- **Apple's rules.** One customer per Mac, at least 24 hours, and only for writing, building, and testing software. As a GitHub Actions runner: private repositories only.
- **Looking for a Mac mini M4?** Ours is the newer M6 (12 cores). If you specifically need an M4, [see who has an M4 available and what it costs](https://roomier.dev/mac/rent-a-mac-mini-m4?from=github).
- **Only need an hour?** [NoMac](https://nomac.app/) bills by the minute and costs less for short sessions. See [other cloud Macs you can rent from the CLI](https://roomier.dev/mac/rent-a-mac-from-the-command-line?from=github).

[Mac docs](https://roomier.dev/docs/macs?from=github) · [Terms for Macs](https://roomier.dev/terms/macs?from=github) · [Refunds](https://roomier.dev/refunds?from=github)

## Who we are

Roomier is made by Meridian 15 Ltd., Calgary, Canada. Public MIT build benchmarks live in [Meridian-15/ios-build-times](https://github.com/Meridian-15/ios-build-times), open pricing and queue datasets in [Meridian-15/mac-data](https://github.com/Meridian-15/mac-data), and independent listings on [SuperCI](https://superci.dev/benchmarks/prices), [SaaSHub](https://www.saashub.com/roomier-dev), and [AgentDrawer](https://agentdrawer.com/tools/roomier/). Contact: hello@roomier.dev. Not affiliated with Apple.
