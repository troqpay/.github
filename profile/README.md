<div align="center">

# TroqPay

TroqPay is the global account where your money is truly yours. You get paid by clients around the world, hold USDC or EURC and pay people in other countries, all from a wallet that's only yours. It was born to give people freedom, so any person or business, wherever they are, can earn in a strong currency and take on the world as an equal.

[Website](https://troqpay.com) · [Documentation](https://docs.troqpay.com) · [API reference](https://docs.troqpay.com/reference/introduction) · [SDK](https://github.com/troqpay/sdk) · [Help center](https://help.troqpay.com)

</div>

---

## What you can do

- **Get paid in dollars and euros.** US and European account details in your name, for ACH, wire, SWIFT and SEPA transfers.
- **Add reais and pesos.** Add Brazilian reais by Pix and Mexican pesos by SPEI from accounts in your name. It all becomes one USDC balance.
- **Hold USDC or EURC.** Your balance stays in your own self-custody wallet on the Stellar network. Earning variable yield on USDC is optional.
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
