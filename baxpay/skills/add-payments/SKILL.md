---
name: add-payments
description: Adds BaxPay payments to a shop, a site or an app, then tries them in the sandbox. Use when the user wants to take payments with BaxPay, or writes code for a BaxPay checkout, payment link, refund or webhook.
---

# Add BaxPay payments

The BaxPay tools read the guides and try payments with test cards. When they are not there, the same guides are on the web, listed at https://docs.baxpay.com/llms.txt: use them as documentation, and tell the user that nothing was tried in the sandbox.

## 1. Look at the project

Find its language and framework, where an order and its total are kept, and how it reads its settings.

- A WooCommerce or PrestaShop shop needs no code: BaxPay has a plugin for each. Read the guide `plugins`, and stop here.
- Decide with the user only what the project can't tell you, such as when an order counts as paid.

## 2. Read before writing

For the orders of a shop, read the guide `checkouts`: `read_guide` with the `page` `checkouts`. For a payment without an order, `payment-links`. Then `webhooks`, and the page of the library for the project's language: `search_docs` finds it. A library is a help, not a need: the guides show the plain calls too. Start from the samples of the guides: they are run against the real API. Don't write a field or an address from memory.

## 3. Write the code

- **The key stays on the server**, in an environment variable. So do BaxPay's address and the webhook secret: nothing else changes for real payments. Never put the key in a page, a mobile app or a file that is committed. Never ask the user to paste it in the conversation.
- **Don't open or search the file that holds the key**, such as `.env`: what you read is in the conversation, and a search tool shows the whole line, with the key in it. For the names of its settings only, run this command in the terminal, as it is: `grep -o '^[A-Z0-9_]*' .env`. Let the program read the file, for example with `node --env-file=.env server.js`.
- **The total comes from the order on the server**, never from the browser. Check the unit in the guide: checkouts and refunds take whole cents.
- **Send an `Idempotency-Key`** with every call that creates something, and keep it with the order. After a timeout, send the same call with the same key. Two orders never share one, and an order number is not enough: numbers start again with a new database. Save a random value with each order, and add it to what makes the key: the guide's sample uses the order's number and content alone.
- **An order is paid when BaxPay says so to your server**: the event `checkout.paid`, or the checkout read with the key. Its status is `PAID`, and its amount, currency and order number are the ones of the order. A customer who comes back to `successUrl` proves nothing.
- **Money can arrive after closing**: a checkout that is `CANCELED` or `EXPIRED` with a `payment` in it. Handle `checkout.paid_after_close` too: ship the order, or refund it.
- **Check the signature of every webhook** on the raw body, before reading it. The same event can come twice: ship once.

## 4. Try it

Run the project's own code against the sandbox. The tools show that BaxPay works, not that this code does.

1. Have the project create a checkout. Find it with `find_payments`: its amount and order number are the ones of the order.
2. Have its card declined: `pay_test_payment` with the `outcome` `declined`. The order must stay unpaid.
3. Pay it: `outcome` `paid`. The order must become paid, once.
4. When the project gives money back, refund a part. The key needs « Can refund payments » turned on in the developer portal.

BaxPay can't send a webhook to a computer that is not on the internet. If the project runs there, say that webhooks were not tried end to end, and test the code that receives them with a body that you sign as the guide shows, with a secret made up for the test.

The account can hold other tests and other people's endpoints: only touch what this project made.

## 5. Tell the user

Say what was tried and what was not. For real payments, the user does these steps in the developer portal, then in the settings of the server: a live key, and the webhook address of the live site with its own secret. BaxPay's address becomes `https://api.baxpay.com/v1`.
