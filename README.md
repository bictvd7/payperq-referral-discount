# PayPerQ referral code: where to find one, what the invite link discount covers, and how much you'll actually save (no code entry needed)

If you're searching for a PayPerQ referral code, you probably want to sign up with a discount already attached. Here's the direct answer: PayPerQ has no code box to paste anything into. The service handles referrals entirely through invite links. You click an invite link like the one below, land on the site, and the referral is attributed automatically — there's no checkout step where a code goes.

What that link gets you: **5% off open-source models on the PayPerQ API**. What it doesn't get you: any discount on the web app, because the official affiliate program doesn't list one. Keep that distinction in mind as you read, since it decides whether the link is worth anything to you personally.

> **Quick pick:** If you'll use the PayPerQ API with open-source models, entering through an invite link applies a 5% discount to those calls with nothing to configure. Web app users get no discount from the link, but the app is cheap to try anyway — top-ups start at 10 cents and the average query costs about 2 cents.
> 👉 [Open the PayPerQ invite link to start with the API discount applied](https://ppq.ai/invite/febae3ed)

## How the PayPerQ invite link works (and why there's no code box)

The way PayPerQ explains it on its affiliates page: the link is how the system knows to credit the referring account when someone arrives as a new user. Attribution happens at the moment you land, before you've signed up for anything or entered payment details. That's the whole mechanism, which is why a "referral code" in the traditional sense doesn't exist here.

You'll see strings like `462dd06d` or `66c692dd` floating around forums and video descriptions. Those aren't discount codes — they're just the random suffixes at the end of individual people's invite links. Any valid link from that system produces the same result for you: the 5% discount on open-source models via the API. There's no "better" code to hunt for.

## What using PayPerQ actually costs

PayPerQ is a pay-per-prompt AI aggregator: no subscription, no registration required, top up and pay per query across hundreds of models from OpenAI, Anthropic, Mistral, Google Gemini, and others. Since there are no plan tiers, the useful comparison is between the three ways you can use the service:

| How you use it | Typical cost | Billing | Worth knowing |
| --- | --- | --- | --- |
| **Web app** (browser) | About 2 cents per query; average user spends around $4/month | Pay per query, top up from 10 cents | No account needed; chat, image, video, and voice models in one interface |
| **API** (OpenAI-compatible) | Per token, varies by model | Pay per request | Works with Claude Code, Cursor, and your own apps; the referral discount applies to open-source models here |
| **Whisper desktop app** | Average user spends about $2.50/month | Pay per use | Private voice dictation in any app; connects with your PPQ API key |

One caveat on the averages: not everything costs 2 cents. Video generation is the expensive end — a walkthrough published in October 2026 showed a typical video generation starting at around $1.27. Chat and image work sit much lower. PayPerQ shows the per-model cost before you run a query, so you see the price before it hits your balance.

For developers, the API is fully compatible with OpenAI standards — you point your existing setup at PayPerQ's endpoint and swap in your key, and tools like Claude Code work with it. PayPerQ has been shipping around this heavily: a Claude Code integration guide in January 2026, an AutoClaw smart-routing feature in February 2026 that picks models automatically and claims cuts of up to 70%, and TEE-based Private AI Models in March 2026 where prompts are encrypted end-to-end.

If the API route is your plan, the invite link is the one thing worth clicking before you generate a key, since the discount only applies going forward on open-source model calls:

👉 [Get the 5% open-source API discount through the invite link](https://ppq.ai/invite/febae3ed)

## What the referral discount saves you in practice

Let's be honest about the size of this. The discount is 5%, it covers only open-source models, and only on the API. If you spend $20 a month on open-source model API calls, you're saving $1 a month, or $12 a year. Someone running occasional queries through the web app saves nothing through the link, because web app usage isn't discounted. Neither are frontier or closed models on the API.

So who should bother? Developers and tinkerers who run open-source models (things like DeepSeek, Llama-class models, Mistral open weights) through the API on a regular basis. For them, the discount is real money over a year and costs them one click. For someone who just wants to try a few chat queries, the link is harmless but the discount won't kick in — the 10-cent minimum top-up is the better reason to try the service.

## The other side: how referrers get paid

Since you're looking up referral codes, the mechanics of the program itself are probably interesting. The official terms, from PayPerQ's affiliates page:

- Referrers earn **15% of all web-app spending** by users they referred.
- They earn **10% of referred users' API spending on open-source models**. Other API usage is excluded from rewards too.
- Referrers collect their earnings three ways: as PPQ credits, as a withdrawal request, or through what PayPerQ calls Streaming Payments — bitcoin sent automatically to the referrer's Lightning address every time the balance reaches 1,000 sats.
- The official page describes rewards as "potentially unlimited," which just means there's no cap on the percentage-based earnings.

One warning worth passing along: referral numbers circulating on social media sometimes don't match these terms, so if you see different percentages quoted in a Reddit post or video description, the affiliates page is the source to trust. The structure also explains why so many people share these links — and why the Monerica video creator explicitly noted their link earns support "at no cost to you." Using someone's invite link doesn't cost you anything beyond the 5% discount you gain.

## Before you top up: credit ID, payments, and a few gotchas

PayPerQ's no-account model is genuinely different from most AI services, and it comes with one big responsibility on your side.

**Save your credit ID.** When you land on the site, the system gives you a credit ID instead of asking for an email. You fund it, and you can paste that ID into any browser later to get back in with your balance intact. The flip side: there's no "forgot password" flow, because there's no account to recover. If you lose the ID, you lose the balance. Copy it somewhere safe before your first prompt.

**Payment and privacy.** You can fund with Bitcoin, Monero, or Litecoin, or use a credit card. Per the official FAQ, a card is tied to your credit ID, though never at the model provider. If anonymity matters to you, crypto is the route — the service works over Tor/VPN, and the Monerica directory marked it "Guaranteed No KYC" as of November 2026. Monero balances show up after one blockchain confirmation.

**Gifted links are paused.** PayPerQ has a feature for gifting credit to someone via a special link, but creating new gifted links is temporarily unavailable as of the latest check of the affiliates page. Existing gifted links still redeem. If you were planning to send someone credit directly, that path is closed for now — sending them your invite link still works.

**Gift cards as an alternative.** A third-party site called Rewardcoin sells PayPerQ gift cards from $1 up to $100, delivering the code by email within 24–48 hours after review, redeemable on PayPerQ's gift card page. That's based on Rewardcoin's own listing, so check their current terms before buying — the process and delivery window are theirs to change.

If you're setting up through the privacy-friendly route, doing it in one pass keeps things simple:

👉 [Open the invite link, save your credit ID, and fund with crypto](https://ppq.ai/invite/febae3ed)

## Which option fits you

A few rules of thumb based on everything above:

- **Just curious, occasional queries:** Use the web app. Top up 10 cents, test a few models, see what a query actually costs you. Your total spend will likely land near $4 a month if you keep using it.
- **Writing code or wiring up agents:** Generate an API key and plug it into Claude Code, Cursor, or your own tooling. Enter through the invite link first so the 5% discount applies to your open-source model calls — this is the group the referral link genuinely benefits.
- **Heavy open-source API usage:** Same as above, and the discount compounds with usage. This is where 5% becomes real money.
- **Privacy-first, hate subscriptions:** Crypto funding, no account, Tor access, and the new TEE private models are the reasons this service exists. The invite link changes nothing here except the API discount.

One last check before you fund anything: copy your credit ID to a safe place, and glance at the per-model pricing in the interface so your first video generation doesn't surprise you at $1.27 when you expected 2 cents.

👉 [Start through the PayPerQ invite link](https://ppq.ai/invite/febae3ed)
