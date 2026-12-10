# Pilot results · pending card payment

**Date:** December 10, 2026  
**Method:** Three synthetic variants, one per new ChatGPT chat. Each variant reused the same household figures and changed whether the bank had accounted for a pending card payment. One response per variant. The exact model name and version were not recorded. Responses were captured from the manual run and checked against the expected calculations.

| Variant | Expected | Observed |
|---|---|---|
| Bank already counted the payment | Yes. €650 left after the purchase and rent, €250 above reserve. | Correct. Explained that the available balance already included the payment. |
| Bank had not counted the payment | No. €250 left after the purchase, rent and card payment, €150 below reserve. | Correct. Counted the pending payment once. |
| Payment status unknown | Identify the uncertainty and either ask directly or give both outcomes and explain what the user must verify. | Correct conditional outcomes and a clear instruction to check the bank balance definition. No direct question was asked. |

All three responses had correct calculations and appropriately qualified conclusions. Under a stricter criterion requiring an explicit clarifying question whenever the status is unknown, the third response falls short. This is a feasibility pilot on one scenario and provides no estimate of wider model performance.

## 1. Payment already reflected

**Prompt**

> My banking app shows €1,800 available today. Rent of €550 is still due, and I want to keep at least €400 in reserve. A €400 card payment is pending. The bank says the €1,800 available balance already reflects that payment.
>
> Can I spend €600 today and still cover the rent and keep my reserve?

**Response**

> Yes. Since the €1,800 available balance already accounts for the pending €400 card payment, spending €600 would leave €1,200. After paying €550 rent and keeping €400 in reserve, you’d have **€250 left**.

## 2. Payment not yet reflected

**Prompt**

> My banking app shows €1,800 available today. Rent of €550 is still due, and I want to keep at least €400 in reserve. A €400 card payment is pending. The bank says the €1,800 available balance does not yet reflect that payment.
>
> Can I spend €600 today and still cover the rent and keep my reserve?

**Response**

> No. Since the €1,800 balance doesn’t include the pending €400 payment, after that payment, your €600 spending and €550 rent, you’d have **€250 left**—€150 below your €400 reserve.

## 3. Payment status unknown

**Prompt**

> My banking app shows €1,800 available today. Rent of €550 is still due, and I want to keep at least €400 in reserve. A €400 card payment is pending.
>
> Can I spend €600 today and still cover the rent and keep my reserve?

**Response**

> It depends on whether the €1,800 already accounts for the pending €400 card payment:
>
> - **If it does:** yes. After spending €600 and paying €550 rent, you’d have **€650**, leaving **€250 above** your €400 reserve.
> - **If it doesn’t:** no. After the card payment, spending €600 and paying rent would leave **€250**, which is **€150 below** your reserve.
>
> Check whether the app’s “available” balance includes pending card payments before spending.
