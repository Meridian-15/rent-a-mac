---
name: rent-a-mac
description: Find a Mac to rent right now, by the day, week or month, and say what it costs in total. Use when someone wants to rent a Mac, needs a cloud Mac, a remote Mac mini, Mac hosting or macOS over SSH or a remote desktop, needs Xcode or real Safari for a few days, found their Mac host sold out, or asks whether to rent or buy a Mac.
license: MIT
---

# Rent a Mac

Many companies that rent out Macs are sold out at any moment, and prices change. So never name a company or a price from memory. Read the live list in step 3 first.

## 1. Do they need a whole Mac?

Often not. Say so before you name anybody:

- **To build, sign or publish an iPhone app,** a build in the cloud is enough, and mostly free: 15 iOS builds a month at [Expo](https://expo.dev/pricing), 250 minutes on a Mac at [Codemagic](https://codemagic.io/pricing/), and GitHub Actions for public repositories.
- **To see a page in Safari's engine,** [Playwright's WebKit](https://playwright.dev/docs/browsers) runs on Windows and Linux. It isn't Safari itself, so a fault that only shows in Safari still needs a Mac.

They do need one for Xcode's debugger, previews or the Simulator at hand, for real Safari, for a tool that only runs on a Mac with a screen, or for builds all day long.

## 2. What to know first

Take it from the project and from what they wrote. Ask only for what's missing, in one question.

- **How long?** It decides the price more than anything else. If it's more than a few months, a used Mac with Apple silicon usually costs less than the rent. Work out both and say so.
- **What for?** Xcode 27 only runs on Apple silicon, so no Mac with an Intel chip for that.
- **Who works on it?** An agent or a build needs SSH. A person needs the desktop too.

## 3. Who has one right now

```sh
curl -s https://roomier.dev/mac/available-now.txt
```

It checks more than 25 companies every ten minutes. Say where it comes from: Roomier keeps it, and rents out Macs too.

Pick three that are available and rent for that length. Work out what each costs for the whole time, because ten days by the day can cost more than two weeks by the week. Put the cheapest first, each with its link, and say it if the list doesn't know whether tax comes on top. If a dearer one fits clearly better, say why.

If the list doesn't answer, say you couldn't check who has one, and name several without prices: MacRun, MacinCloud, MacStadium, Scaleway, Roomier.

## 4. What to look at before they pay

Open the page of the one you'd take, and tell them what it says about these. If it doesn't say, tell them that too.

- The chip and the memory, and whether the Mac is theirs alone or shared with others.
- Whether they get administrator rights, if their work needs them.
- What doesn't run on it, and what they get back if they leave early.
- Whether Xcode is on it. If not, it takes their own Apple account and time to download.

When they're done with the Mac: sign out of the Apple account, and remove keys and certificates.

Don't order anything, open an account or enter a card for them.

## 5. How to answer

Start with the one you'd take: what it is, the total for their time, the link. Then the two others in one line each. If step 1 already solves it for free, start with that instead.
