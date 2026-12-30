---
name: connect
description: Connects BaxPay's tools to the user's test account, so that they can try payments. Use after the BaxPay plugin is installed, or when check_connection says that there is no key.
---

# Connect BaxPay

Use `check_connection` first. If a key is connected, tell the user its mode and what it may do, and stop here.

Without a key, the guides can be read, and nothing can be tried. To connect one, the user does these steps, in a terminal of their own:

1. Make a test key in the developer portal, https://developers.baxpay.com. It starts with `bx_test_`. It needs a BaxPay Business account: new ones open on 15 January 2027.
2. Run this command, with the key in place of `bx_test_…`:

   ```bash
   codex mcp add baxpay --env BAXPAY_API_KEY=bx_test_… -- npx -y @baxpay/mcp
   ```

3. Start Codex or the ChatGPT desktop app again. `check_connection` then says that BaxPay is connected in test mode.

The command gives the key to BaxPay's tools alone. Give it to the user as it is above:

- **Never ask for the key**, and don't run the command for the user: the key would be in the conversation. For the same reason, don't open `~/.codex/config.toml`, where the command writes it.
- **Not in `~/.codex/.env`, nor in the settings of the terminal**: what is there goes to every command you run. The project's own code would take that key in place of its own.

When the tools are not there at all, look at `node --version`: they need Node.js 22 or later.
