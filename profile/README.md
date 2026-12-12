<div align="center">

# TroqPay

**The global account for companies and people.**

Get paid in dollars and euros, hold USDC and pay anyone in 150+ countries.

[Website](https://troqpay.com) · [Documentation](https://docs.troqpay.com) · [API reference](https://docs.troqpay.com/reference/introduction) · [SDK](https://github.com/troqpay/sdk) · [Help center](https://help.troqpay.com)

</div>

---

TroqPay is a global account with self-custody, for people and companies. Your money doesn't sit with TroqPay: it sits in USDC on the Stellar network, in a wallet that belongs only to you or your company.

## What you can do

- **Get paid in dollars and euros.** US and European account details in your name, for ACH, wire, SWIFT and SEPA transfers.
- **Add reais and pesos.** Add Brazilian reais by Pix and Mexican pesos by SPEI from accounts in your name. It all becomes one USDC balance.
- **Hold USDC, with optional yield.** Keep your money in USDC and choose whether to earn variable yield.
- **Pay anyone in 150+ countries.** Pay bank accounts, Pix keys and Stellar wallets, in dollars or in local currency.

## Build on TroqPay

- **[TypeScript SDK](https://github.com/troqpay/sdk):** `npm install @troqpay/sdk`.
- **[API reference](https://docs.troqpay.com/reference/introduction):** the account, balances, recipients, quotes, payouts and signed webhooks in production, plus deposits in the sandbox. The account owner approves each payout in the TroqPay app.
- **[USDC on Stellar](https://docs.troqpay.com/usdc-on-stellar):** every account has its own Stellar address, so any Stellar app, wallet or exchange can send it USDC with no API key.
- **[Sandbox](https://docs.troqpay.com/guides/quickstart):** test everything on Stellar testnet, with no verification and no TroqPay account.
- **[llms.txt](https://docs.troqpay.com/llms.txt):** product and API context for AI tools.

## Quickstart

```bash
npm install @troqpay/sdk
```

```ts
import { TroqPay } from "@troqpay/sdk";

// Create a sandbox account. The key is shown only once.
const { apiKey } = await TroqPay.createSandboxAccount({ email: "you@example.com" });
const troqpay = new TroqPay({ apiKey });

// Reais arrive by Pix and become USDC. In the sandbox, the Pix pays itself.
const deposit = await troqpay.deposits.create({ rail: "pix", amount: "500.00" });
const received = await troqpay.deposits.waitFor(deposit.id);
console.log(`Received ${received.creditedAmount} USDC`);
```

The full walkthrough, with a payout by SPEI and a signed webhook, is in the [quickstart](https://docs.troqpay.com/guides/quickstart).

## Public repositories

- [`troqpay/sdk`](https://github.com/troqpay/sdk): official TypeScript SDK for the TroqPay API.
- [`troqpay/private-yield`](https://github.com/troqpay/private-yield): private B2B payments on Stellar that keep earning yield, built at HackMeridian 2026 (testnet).
- [`troqpay/.github`](https://github.com/troqpay/.github): organization profile and community health files.

## Links

[Website](https://troqpay.com) · [Help center](https://help.troqpay.com) · [LinkedIn](https://linkedin.com/company/troqpay) · [Instagram](https://instagram.com/troqpay) · [X](https://x.com/troqpay)

---

TroqPay is not a bank: regulated financial services are provided by authorized partners.
