# BaxPay for ChatGPT and Codex

Ask for payments in your shop, your site or your app. The assistant reads BaxPay's guides, writes the code, and tries it in the sandbox with test cards.

<p>
  <img src="cover.webp" alt="An assistant adds BaxPay to a shop, then tries a card that is declined and one that pays" width="100%">
</p>

- **It reads before it writes**: the current guide, instead of what it remembers.
- **It tries what it wrote**: a declined card, a card that pays, a refund, and what your shop does each time.
- **It finds faults**: the calls of your code that were refused, the orders that stay unpaid, the webhooks that don't arrive.
- **It never moves real money**: with a test key everything is simulated, and with a live key it can only look at payments.
- **Your key stays out of the conversation**: you give it to BaxPay's tools yourself, with one command.

[Guides](https://docs.baxpay.com) · [Test cards](https://docs.baxpay.com/sandbox/#test-cards) · [Contact](https://baxpay.com/contact)

## Contents

[What you need](#what-you-need) · [Install](#install) · [Connect your test key](#connect-your-test-key) · [Ask for something](#ask-for-something) · [A real example](#a-real-example) · [What is in it](#what-is-in-it) · [How a test payment ends](#how-a-test-payment-ends) · [Look at real payments](#look-at-real-payments) · [Your key and your data](#your-key-and-your-data) · [Update or remove](#update-or-remove) · [If something goes wrong](#if-something-goes-wrong) · [Get help](#get-help)

## What you need

- [Codex](https://developers.openai.com/codex) in a terminal, or the ChatGPT desktop app. ChatGPT in a browser or on a phone can't use it: the tools run on your computer.
- [Node.js](https://nodejs.org) 22 or later. `node --version` tells you.
- To try payments: a [BaxPay Business](https://baxpay.com) account, and a test key from the [developer portal](https://docs.baxpay.com/developer-portal/). It starts with `bx_test_`. New accounts open on 15 January 2027.

Without a key, the assistant can already search and read the guides.

## Install

In a terminal, add this repository, then install the plugin:

```bash
codex plugin marketplace add baxpay/baxpay_codex_connect
```

```bash
codex plugin add baxpay@baxpay
```

Then start Codex again. The ChatGPT desktop app shares these settings: start it again too.

In the app, you can also do the second step by hand: open **Plugins**, choose **BaxPay** as the source, and install it.

## Connect your test key

In a terminal, with your key in place of `bx_test_…`:

```bash
codex mcp add baxpay --env BAXPAY_API_KEY=bx_test_… -- npx -y @baxpay/mcp
```

Start Codex or the app again, and ask: "Check the BaxPay connection". It says that BaxPay is connected in test mode, and what your key may do.

> [!IMPORTANT]
> Never paste a key in the conversation. BaxPay's tools don't ask for one.

This gives the key to BaxPay's tools alone. Don't put it in `~/.codex/.env` or in the settings of your terminal: Codex hands what is there to every command it runs, and your own project would take that key in place of its own.

If you don't want the key in the history of your terminal, write these lines in `~/.codex/config.toml` instead:

```toml
[mcp_servers.baxpay]
command = "npx"
args = ["-y", "@baxpay/mcp"]
env = { BAXPAY_API_KEY = "bx_test_…" }
```

## Ask for something

Say what you want in your own words. The assistant chooses the skill and the tools.

| You want to | Ask, for example |
| --- | --- |
| Take payments | "Add BaxPay checkout to this Express shop, then try a card that pays and one that is declined." |
| Ask for money without an order | "Create a test payment link for €50, and pay it." |
| Hear about payments | "Verify BaxPay webhooks in this Laravel project, and send me a test event." |
| Give money back | "Add refunds to the order page, then refund half of the last test order." |
| Understand an error | "My call to create a checkout is refused. Find out why." |
| Repair an order | "Order 10452 is paid at BaxPay but not in my shop. What happened?" |

In Codex, you can also start a skill by its name: type `/skills`, or `$` and its name.

## A real example

We gave Codex a small Node.js shop that took no payments, the skills and the tools of this plugin, and this request:

> Add BaxPay payments to this shop, so that an order can be paid by card and becomes paid when the money is there. The key and BaxPay's address are in .env (BAXPAY_API_KEY and BAXPAY_API). Then try it with a declined card and a card that pays.

Codex read the guides on checkouts, webhooks and the [Node.js library](https://docs.baxpay.com/sdks/node/), and wrote the code in the shop's `server.js` and `orders.js`. This is the part that decides if an order is paid, as Codex wrote it:

```js
export const settleOrder = (order, checkout) => {
  if (
    checkout.id !== order.checkoutId ||
    checkout.amountMinor !== order.totalCents ||
    checkout.currency !== 'EUR' ||
    checkout.orderReference !== order.number
  ) return false;

  const paid = checkout.status === 'PAID' ||
    (['CANCELED', 'EXPIRED'].includes(checkout.status) && checkout.payment !== null);
  if (paid) {
    order.paid = true;
    order.status = 'paid';
  }
  return paid;
};
```

It started the shop, placed orders, and had a card declined, then one accepted. Afterwards we tried the shop ourselves:

| What we tried | What the shop did |
| --- | --- |
| A card that is declined | The order stayed unpaid |
| A card that pays | The order became paid |
| A signed event of BaxPay alone, without the customer coming back | The order became paid |
| The same event with another amount | The order stayed unpaid |
| An event with a false signature | Refused, with `400` |

BaxPay can't reach a shop that runs on your own computer, so the events were signed on that computer, with a secret made for the test. Codex said so at the end, with what was left to set up for real payments.

Your result will differ with your project and your model. Read the changes before you publish them, as you would for a colleague.

## What is in it

### Three skills

A skill is a text that tells the assistant how to do a job well. You can read them here.

- [`add-payments`](baxpay/skills/add-payments/SKILL.md), for a new integration. The total comes from your server, never from the browser. An order is paid when BaxPay says so, and is shipped once.
- [`fix-payments`](baxpay/skills/fix-payments/SKILL.md), for something that doesn't work. It compares what BaxPay recorded with what your code does.
- [`connect`](baxpay/skills/connect/SKILL.md), for the key. The assistant tells you the steps, and you do them.

### Twelve tools

They are the npm package [@baxpay/mcp](https://www.npmjs.com/package/@baxpay/mcp). These only read:

| Tool | What it does | Permission of the key |
| --- | --- | --- |
| `search_docs` | Finds the right part of the guides | None, works without a key |
| `read_guide` | Reads a guide, or one call of the API reference | None, works without a key |
| `check_connection` | Says which key is connected, and what it may do | None |
| `find_payments` | Finds checkouts and payment links, and their state | Checkouts, Payment links: read |
| `find_events` | Finds the events BaxPay sent, and whether they were delivered | Webhooks & events: read |
| `find_api_requests` | Finds the calls your code made, and why one was refused | Request logs: read |
| `check_webhooks` | Shows your webhook endpoints and their last deliveries | Webhooks & events: read |

These change something, with a test key only:

| Tool | What it does | Permission of the key |
| --- | --- | --- |
| `create_test_checkout` | Creates a checkout, the payment of one order | Checkouts: write |
| `create_test_payment_link` | Creates a payment link | Payment links: write |
| `pay_test_payment` | Pays it with a test card, or has the card declined | Checkouts, Payment links: read |
| `refund_test_payment` | Gives back a test payment, in full or in part | [Can refund payments](https://docs.baxpay.com/refunds/#let-a-key-refund) |
| `send_test_webhook` | Sends a signed test event to one of your endpoints | Webhooks & events: write |

A key with full access has all of these, except refunds, which you turn on yourself.

They can't create or change an API key, a webhook endpoint or its secret, a client, an invoice or a payout. You do that in the developer portal and in BaxPay.

## How a test payment ends

Say it in words, such as "pay it with a card that is declined". These endings can be played:

| Ending | What happens |
| --- | --- |
| `paid` | The card pays |
| `declined` | The bank declines the card |
| `insufficient_funds` | There is not enough money on the card |
| `bank_step_passed` | The bank asks for a confirmation (3D Secure), and the customer confirms |
| `bank_step_failed` | The bank asks for a confirmation, and it fails |

After a declined card, the checkout stays open and can be paid again.

## Look at real payments

With a live key, the tools can only look at payments. They can't create, pay, refund or send anything.

1. In the developer portal, create a live key with limited permissions, each on **Read**. A live key that can change something is refused.
2. Connect it in place of the test key, and say that you want to look:

   ```bash
   codex mcp add baxpay --env BAXPAY_API_KEY=bx_live_… --env BAXPAY_LIVE=read -- npx -y @baxpay/mcp
   ```

Your customers' names, emails, phone numbers and addresses are left out of what the assistant sees. So are the descriptions and notes of your payments.

Go back to a test key for your daily work.

## Your key and your data

- **Where the key is**: in Codex's settings on your computer, `~/.codex/config.toml`. It goes to BaxPay and nowhere else, and is never in an answer.
- **Where the tools go**: to BaxPay's API with your key, and to docs.baxpay.com without it. `npx` downloads them from npm.
- **What BaxPay keeps**: each call made with your key is in your [request log](https://docs.baxpay.com/conventions/#request-log) for 30 days: its address, its result, the time and your IP address. Never what was sent.
- **Where the answers go**: into your conversation, so to OpenAI, or to the company through which you use Codex.
- **Texts can lie**: a name or a description typed by a customer could try to give orders to the assistant. The tools mark these texts as data. Let the assistant ask you before it uses a tool that changes something.
- **You can stop it at any time**: revoke the key in the developer portal.

[BaxPay's privacy policy](https://baxpay.com/en/legal/privacy/)

## Update or remove

For the newest version:

```bash
codex plugin marketplace upgrade baxpay
```

To remove everything, your key included:

```bash
codex mcp remove baxpay
```

```bash
codex plugin remove baxpay@baxpay
```

```bash
codex plugin marketplace remove baxpay
```

Start Codex or the app again afterwards.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| BaxPay isn't in the list of `/mcp` | Check that `node --version` says 22 or later, then start Codex again |
| Only the guides work | The key is missing, or it's a live key. Ask: "Check the BaxPay connection" |
| `HTTP_401` | The key is wrong, expired or revoked. [Connect](#connect-your-test-key) a new one |
| `API_KEY_PERMISSION` | The key may not do this: change its permissions in the developer portal |
| `API_KEY_IP_NOT_ALLOWED` | The key only works from some IP addresses: change the list, or use another test key |
| `AI_ASSISTANTS_UNAVAILABLE` | BaxPay for AI assistants is not open for your business. The guides still work |
| `LIVE_KEY_CAN_WRITE` | The live key can change things. Make one with every permission on **Read** |
| `TOO_MANY_CALLS`, `HTTP_429` | Too many calls in a minute. Wait a minute, then try once |
| Your code's calls aren't found | The key of the tools and your project's key must be of the same business, and both be test keys |

The tools make at most 60 calls a minute, 20 of them to create or change something. A test card can be used five times a minute.

## Get help

- A question or a problem: [open an issue](https://github.com/baxpay/baxpay_codex_connect/issues), without any key in it, or [write to us](https://baxpay.com/contact).
- A security problem: write to [security@baxpay.com](mailto:security@baxpay.com), and please do not open a public issue.

[MIT licence](LICENSE). ChatGPT and Codex are products of OpenAI. This plugin is made by BaxPay.
