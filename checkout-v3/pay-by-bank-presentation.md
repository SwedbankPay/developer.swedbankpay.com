---
title: Pay by Bank
permalink: /:path/pay-by-bank-presentation/
hide_from_sidebar: true
description: |
  The Baltic bank payment option
menu_order: 500
---

<section class="panel panel-brand">
 <header>
 <h3 class="panel-title">Pay directly from the bank – in Estonia, Latvia and Lithuania</h3>
 <p class="panel-sub-title"></p>
 </header>
 <div class="panel-body">
<div>
 Pay by bank (also known as Banklink) lets your customers pay directly from
 their bank account. The payer selects their bank in the payment menu, is
 redirected to their online bank to approve the payment, and is then returned
 to your site.
 </div>
 </div>
</section>

## Availability

Pay by bank is currently available in the Baltic markets only. The banks the
payer can choose from depend on the country of the payment:

{:.table .table-striped}

| Country                | Banks                                                                                     |
| :--------------------- | :---------------------------------------------------------------------------------------- |
| Estonia {% flag ee %}   | Swedbank, SEB, LHV, Coop, Luminor, Citadele, Paysera                                      |
| Latvia {% flag lv %}    | Swedbank, SEB, Luminor, Citadele, Paysera                                                 |
| Lithuania {% flag lt %} | Swedbank, SEB, Luminor, Citadele, Artea bankas, Urbo bankas, Revolut Bank, Paysera        |

## Integration

Pay by bank is part of the payment menu, so no separate integration is needed.
Create the payment order as described in [Payment Request][payment-request],
using the Baltic API hosts listed under [URL Usage][url-usage].

## Reversals

Pay by bank processes reversals **asynchronously**. A reversal request may
return `202 Accepted` instead of `200 OK`, and the final result is delivered
through a callback. Read more under
[Asynchronous Reversals][async-reversals].

## Get Started

To activate Pay by Bank (Banklink), or to get test access, contact your local
Baltic support team in [Estonia](mailto:support-ee@paywerk.co),
[Latvia](mailto:support-lv@paywerk.co) or
[Lithuania](mailto:support-lt@paywerk.co).

{% include iterator.html prev_href="/checkout-v3/"
                         prev_title="Back to Introduction" %}

[payment-request]: /checkout-v3/get-started/payment-request/
[url-usage]: /checkout-v3/get-started/fundamental-principles#url-usage
[async-reversals]: /checkout-v3/features/payment-operations/reversal/#asynchronous-reversals
