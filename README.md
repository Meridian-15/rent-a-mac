# Rent a Mac from the CLI or an AI agent

Need a cloud Mac for an Xcode build, the iOS Simulator on Windows, real Safari, or a Mac app? Check what's available from the CLI, over HTTP, or through an MCP server, get one payment link, and connect over SSH or the browser desktop, usually in about a minute.

| A day | A week | A month |
| --- | --- | --- |
| US$15 | US$59 | US$139 |

A whole Mac mini M6 in Calgary that nobody else is on: 12 cores, 16 GB of memory, 245 GB of disk (130 GB free). Cancel anytime, and you only pay for the days you had it. Tax is added in the US and Canada. You can also [order a Mac in your browser](https://roomier.dev/mac/order?for=day&from=github).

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

This skill works even if you never rent from us. Your agent first checks whether a free CI option (Expo, Codemagic, or GitHub Actions) already solves the task. If you do need a whole Mac, it compares 25+ cloud Mac providers from [our live availability list](https://roomier.dev/mac/available-now?from=github) (checked every ten minutes) and calculates the total for your exact duration.

## Prompt for your agent

```text
I need a Mac for a day. Run `npx -y roomier mac` and tell me what's
available and what it costs. If you can't get one for a day, stop there.
Otherwise run `npx -y roomier mac small --for day` and give me
the link. Don't open it yourself. I decide whether to pay.
Once I have, run `npx -y roomier ssh -- sw_vers` to check that you're in.
```

## Guides by task

- [Build an iPhone app without a Mac](https://roomier.dev/mac/ios-app-without-a-mac?from=github), including when free cloud builds are enough
- [Run the iOS Simulator on Windows](https://roomier.dev/mac/ios-simulator-on-windows?from=github)
- [Build and sign an Electron or Tauri Mac app from Windows or Linux](https://roomier.dev/mac/electron-tauri-app-without-a-mac?from=github)
- [Test in real Safari from Windows or Linux](https://roomier.dev/safari?from=github)
- [Rent a Mac for a day: what to have ready first](https://roomier.dev/mac/rent-a-mac-for-a-day?from=github)

## Before you pay

- **Xcode 27.3 and the iPhone simulator are already on it,** ready to build, with Git, Homebrew, and Node.js. A build needs no Apple account. You only need one to sign and publish your app. [Need another version?](https://roomier.dev/docs/runner?from=github#xcode)
- **Standard user, no `sudo`.** Xcode, the iPhone simulator, and Homebrew all work without it. If you need administrator rights, say so when ordering (or pass `--sudo` in the CLI) and you get your own macOS inside that Mac for the same price, with 12 GB of memory and 58 GB free (Docker Desktop, Android emulators, and the App Store don't run in that mode).
- **Location and delivery.** The Mac is in Calgary, Canada, and is usually yours in about a minute, 24 hours at the latest. When all Macs are rented, you can pre-order the next one: yours within 24 hours or an automatic full refund.
- **Apple's rules.** One customer per Mac, at least 24 hours, and only for writing, building, and testing software. As a GitHub Actions runner: private repositories only.
- **Looking for a Mac mini M4?** Ours is the newer M6 (12 cores). If you specifically need an M4, [see who has an M4 available and what it costs](https://roomier.dev/mac/rent-a-mac-mini-m4?from=github).
- **Only need an hour?** [NoMac](https://nomac.app/) bills by the minute and costs less for short sessions. See [other cloud Macs you can rent from the CLI](https://roomier.dev/mac/rent-a-mac-from-the-command-line?from=github).

[Mac docs](https://roomier.dev/docs/macs?from=github) · [Terms for Macs](https://roomier.dev/terms/macs?from=github) · [Refunds](https://roomier.dev/refunds?from=github)

## Who we are

Roomier is made by Meridian 15 Ltd., Calgary, Canada. Contact: hello@roomier.dev. Not affiliated with Apple.
