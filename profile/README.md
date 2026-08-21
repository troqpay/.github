<div align="center">

# TroqPay

**Sell locally. Get paid globally.**

Local payments, global operations, and intelligence in one platform.

[Website](https://troqpay.com) · [Documentation](https://docs.troqpay.com) · [App](https://app.troqpay.com) · [SDK](https://github.com/troqpay/sdk) · [Agent plugin](https://github.com/troqpay/agent-plugin)

</div>

---

TroqPay helps companies turn demand in new markets into sales without rebuilding their financial operations country by country. Start with payment links, scale with the API, and keep payments, balances, status, and reconciliation in one place.

## One platform to sell, operate, and grow

| Sell locally | Operate globally | Decide with data |
| --- | --- | --- |
| Accept the payment methods customers already use through hosted checkout, payment links, API, and webhooks. | Send and receive funds across enabled markets, access virtual accounts, and manage digital balances from one operation. | Use Elisa to connect revenue, conversion, costs, and operational signals to clear next steps. |
| Pix in Brazil and SPEI in Mexico. | Global payments in BRL, USD, EUR, ARS, and MXN; virtual accounts in USD and EUR; wallets in USDC and USDT. | Compare markets and offers, find stalled revenue, and understand where to focus next. |

Product and market availability varies by eligibility and partner coverage.

## Built for developers and AI agents

- **[JavaScript/TypeScript SDK](https://github.com/troqpay/sdk)** — create checkouts, retrieve balances, and automate payment flows with [`@troqpay/sdk`](https://www.npmjs.com/package/@troqpay/sdk).
- **[Agent plugin](https://github.com/troqpay/agent-plugin)** — official MCP server and plugin for Codex, Claude, and other MCP clients.
- **[Documentation](https://docs.troqpay.com)** — quickstarts, API reference, checkout flows, webhooks, and integration guides.
- **[LLM-friendly documentation](https://troqpay.com/llms.txt)** — structured product context for AI tools.

## Quickstart

Install the SDK in a backend application:

```bash
npm install @troqpay/sdk
```

```ts
import { Troqpay } from "@troqpay/sdk";

const troqpay = new Troqpay({
  apiKey: process.env.TROQPAY_API_KEY!,
});

const checkout = await troqpay.checkouts.create(
  {
    amount: 12990,
    description: "Pro plan",
    externalId: "order_1001",
    customer: {
      name: "Maria Silva",
      email: "maria@example.com",
    },
  },
  {
    idempotencyKey: "order_1001",
  }
);

console.log(checkout.checkoutUrl);
```

Keep `trq_test_` and `trq_live_` API keys on the server. Never expose them in browser or mobile client code.

## Start building

1. Create an account at [app.troqpay.com](https://app.troqpay.com).
2. Generate a test API key.
3. Follow the [quickstart](https://docs.troqpay.com/quickstart) to receive your first `checkout.paid` webhook.
4. Explore the [API reference](https://docs.troqpay.com/api-reference) and the public repositories below.

## Public repositories

- [`troqpay/sdk`](https://github.com/troqpay/sdk) — official JavaScript and TypeScript SDK.
- [`troqpay/agent-plugin`](https://github.com/troqpay/agent-plugin) — official MCP server and agent plugin.
- [`troqpay/.github`](https://github.com/troqpay/.github) — organization profile and community health files.

## Links

- [Website](https://troqpay.com)
- [Documentation](https://docs.troqpay.com)
- [App](https://app.troqpay.com)
- [LinkedIn](https://linkedin.com/company/troqpay)
- [Instagram](https://instagram.com/troqpay)
- [X](https://x.com/troqpay)

---

TroqPay provides technology infrastructure for payments and digital assets. TroqPay is not a bank. Regulated financial services are provided by duly authorized and regulated partners, where applicable.
