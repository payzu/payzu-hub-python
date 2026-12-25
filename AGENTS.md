# PayZu Conta Hub for Python: guide for AI agents

Official Python SDK for the PayZu Conta Hub API: Pix charges, deposits, withdrawals, Pix keys, internal transfers, statement, disputes and webhooks. It runs on a server: the key never goes to a browser or an app.

## Install

```bash
pip install payzu-hub
```

Python 3.10 or later.

## First call

```python
import os

import payzu_hub

configuration = payzu_hub.Configuration(
    host="https://api.hub.payzu.com.br/api/v1",
    access_token=os.environ["PAYZU_TOKEN"],
)

with payzu_hub.ApiClient(configuration) as client:
    payment = payzu_hub.ChargesApi(client).post_payment(
        idempotency_key="pedido-1234",
        create_payment=payzu_hub.CreatePayment(
            amount=1500,
            method="PIX",
            externalRef="pedido-1234",
            customer=payzu_hub.CreatePaymentCustomer(name="Maria Silva", document="52998224725"),
        ),
    )
    print(payment.id, payment.pix.qr_code_text)
```

- Key: environment variable `PAYZU_TOKEN`. Never write it in the code.
- Production: `https://api.hub.payzu.com.br/api/v1`

## Rules

1. **There is no sandbox.** Every call acts on the real account.
2. **Amounts are integers in cents**: `9990` is R$ 99,90.
3. **Look before paying.** Read the destination with `post_pix_destination` and show the name of who receives.
4. **Send one `Idempotency-Key` per request.** To repeat it, send the same key and the same body: nothing is done twice.
5. **No answer is not a failure.** After a timeout or a 5xx, read the operation before repeating, and repeat only with the same key.
6. **Created is not paid.** Confirm by the webhook or by reading the charge again.
7. **Check the signature of every webhook** before trusting it, on the raw body: https://docs.payzu.com.br/docs/conta-hub/verificar-assinatura.md
8. **Webhook bodies** have one model per event, such as `PaymentPaidWebhook`: decide by `event` and use `eventId` to not process the same event twice.

## Classes

`AuthenticationApi`, `ChargesApi`, `WithdrawalsApi`, `PixApi`, `PixKeysApi`, `InternalTransfersApi`, `DepositsApi`, `AccountApi`, `InfractionsApi`, `WebhooksApi`, `StatusApi`. The folder `docs` has every operation and field.

## Errors

```python
import json

try:
    ...  # chamada
except payzu_hub.ApiException as error:
    print(error.status, json.loads(error.body)["code"])
```

Decide by `code`, not by the message. Support: https://suporte.payzu.com.br

| Code | What to do |
|---|---|
| `WITHDRAW_INSUFFICIENT_BALANCE` | There is not enough balance. |
| `PROVIDER_UNAVAILABLE` | The bank did not answer in time. Repeat only with the same key. |
| `WITHDRAW_SEND_SUSPENDED` | It was registered and may still be sent. Do not ask for it again. |
| `WITHDRAW_ALREADY_REFUSED` | It was refused and the amount is back in the balance. To try again, use another key. |

## Read more

- Documentation: https://docs.payzu.com.br/docs/conta-hub/sobre.md
- Every error code: https://docs.payzu.com.br/docs/conta-hub/catalogo-de-erros.md
- Any page of the documentation as Markdown: add `.md` to its address

## Working on this code

- Everything is generated from the public OpenAPI. Do not edit it.
- This repository receives one release at a time and does not take issues or pull requests.
