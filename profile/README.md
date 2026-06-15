<div align="center">

# TroqPay

**Venda com Pix. Receba em Stablecoin ou BRL.**

Infraestrutura de pagamentos para devs, agentes de IA e quem constrói rápido.

[Site](https://troqpay.com) · [Documentação](https://docs.troqpay.com) · [App](https://app.troqpay.com) · [SDK](https://www.npmjs.com/package/@troqpay/sdk)

</div>

---

A TroqPay deixa você cobrar com Pix a partir do seu próprio backend, acompanhar cada cobrança em tempo real e receber em BRL ou em stablecoin. Saldo, webhooks e saques numa API só.

## O que você encontra aqui

- **SDK JavaScript/TypeScript** ([`@troqpay/sdk`](https://www.npmjs.com/package/@troqpay/sdk)): crie checkouts, leia saldo e trate webhooks com poucas linhas.
- **Plugin para agentes (MCP)**: servidor MCP oficial para o Codex e o Claude integrarem a TroqPay direto no seu fluxo de IA.
- **Documentação**: guias, referência da API e exemplos em [docs.troqpay.com](https://docs.troqpay.com).

## Integre em poucas linhas

```bash
npm install @troqpay/sdk
```

```ts
import { Troqpay } from "@troqpay/sdk";

const troqpay = new Troqpay({ apiKey: process.env.TROQPAY_API_KEY! });

const checkout = await troqpay.checkouts.create(
  {
    amount: 12990, // R$ 129,90, em centavos
    description: "Plano Pro",
    externalId: "order_1001",
    customer: { name: "Maria Silva", email: "maria@example.com" },
  },
  { idempotencyKey: "order_1001" }
);

// Mostre o Pix para quem vai pagar:
console.log(checkout.pix.copyPaste);
console.log(checkout.pix.qrCodeUrl);
```

Quando o pagamento cair, você recebe o evento `checkout.paid` por webhook:

```json
{
  "type": "checkout.paid",
  "data": {
    "checkout": {
      "id": "chk_4a8b3c1d5e6f2a9b0c1d",
      "status": "PAID",
      "amount": 12990,
      "currency": "BRL",
      "externalId": "order_1001"
    }
  }
}
```

Prefere HTTP puro? Funciona igual:

```bash
curl -X POST https://api.troqpay.com/v1/checkouts \
  -H "Authorization: Bearer trq_test_xxx" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: order_1001" \
  -d '{ "amount": 12990, "description": "Plano Pro", "externalId": "order_1001" }'
```

## Comece agora

1. Crie sua conta em [app.troqpay.com](https://app.troqpay.com) e gere uma chave `trq_test_`.
2. Faça o [Quickstart](https://docs.troqpay.com/quickstart): do zero ao primeiro `checkout.paid`.
3. Suba para produção quando estiver pronto. A URL é a mesma; é a chave que define o ambiente.

## Recursos

- 🌐 Site: [troqpay.com](https://troqpay.com)
- 📚 Docs: [docs.troqpay.com](https://docs.troqpay.com)
- 🔑 App: [app.troqpay.com](https://app.troqpay.com)
- 📦 SDK: [@troqpay/sdk](https://www.npmjs.com/package/@troqpay/sdk)

Acompanhe a TroqPay no [Instagram](https://instagram.com/troqpay), no [LinkedIn](https://linkedin.com/company/troqpay) e no [X](https://x.com/troqpay).

---

<div align="center">

**TroqPay** — payment infrastructure for Brazil, built for developers and AI agents.
Accept Pix from your backend, settle in BRL or stablecoin, and reconcile through one API.
See the docs in English-friendly reference at [docs.troqpay.com](https://docs.troqpay.com).

</div>
