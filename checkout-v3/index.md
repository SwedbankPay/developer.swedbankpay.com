---
section: Online Payments
sidebar_icon: shopping_cart
title: Introduction
description: |
  **A brief introduction to implementing Online Payments.**
menu_order: 1
card_list:
- title: One-Time Payments
  description: |
    Kick things off with our basic implementation for all payment methods.
  url:  /checkout-v3/get-started
- title: Recurring Payments
  description: <p>Start getting that steady cash flow with our subscription services.</p><span class="badge badge-default">Card</span>
  url: /checkout-v3/get-started/recurring
- title: One-Click Payments
  description: <p>Save your customer's details and make their checkout faster.</p><span class="badge badge-default">Card</span>
               <span class="badge badge-default">Invoice</span>
               <span class="badge badge-default">Swish</span>
               <span class="badge badge-default">Trustly</span>
               <span class="badge badge-default">Vipps</span>
  url: /checkout-v3/get-started/one-click
---

<section class="panel panel-brand">
 <header>
 <h3 class="panel-title">Why Swedbank Pay?</h3>
 <p class="panel-sub-title"></p>
 </header>
 <div class="panel-body pb-0">
 <ul>
 <li>Get all your payment needs from one provider</li>
 <li>Manage all digital sales channels through one platform</li>
 <li>Customize your payment menu</li>
 <li>Ensure ease of use for everyone with the latest accessibility standards (WCAG)</li>
 <li>Simplify your financial management with one payout and one report</li>
 <li>Enjoy uninterrupted service</li>
 <li>Get started quickly</li>
 </ul>
 </div>
</section>

There are three ways of implementing our Online Payment, depending on what
suits you best. The **native implementation**, which goes directly towards our
APIs, **modules** (WooCommerce) or **SDKs** (*.NET* or *PHP* for web, *iOS* and
*Android* for mobile apps).

The modules and SDKs have their [own section][modules-sdks], which is where you
need to go if you are planning on using them. A bit less flexible than the
native API option, but a lower threshold to get going.

If you are looking for the native implementation, we have everything you need in
this section. We recommend [getting started here][get-started].

### API Platform Use Cases

{% include card-list.html card_list=page.card_list col_class="col-lg-4" %}

### Availability

This implementation is available in Danish `da-DK`, English `en-US`, Estonian
`et-EE`, Finnish `fi-FI`, French `fr-FR`, German `de-DE`, Latvian `lv-LV`,
Lithuanian `lt-LT`, Norwegian `nb-NO`, Polish `pl-PL`, Russian `ru-RU`, Spanish
`es-ES` and Swedish `sv-SE`. You can choose the contents of your payment UI from
the following payment methods, depending on which countries you are operating
in – the Nordic countries (Denmark, Finland, Norway and Sweden) or the Baltic
countries (Estonia, Latvia and Lithuania).

#### Browser and Operating System Limitations

We support all major browsers, including (but not limited to) Microsoft Edge,
Firefox, Google Chrome, and Safari. The same applies to mobile operating systems
such as Android and iOS.

Minimum Supported Versions:

*   iOS: 15.0 or newer

*   Internet Explorer: Not supported (all versions)

*   iOS versions older than 15.0 are not supported and may not be able to load our
payment UI.

If a payer is using an unsupported iOS version or browser, they must
update to a newer version or switch to a supported browser. If their device
cannot be updated to a supported iOS version, they will need to use another
device.

{% include alert.html type="informative" icon="info" header="Requirements and
Recommendations" body="We have gathered useful integration recommendations for
the specific payment methods. Some of the digital wallets - Apple Pay, Click to
Pay and Google Pay&trade; - also require you to take additional steps before we
can activate them for you. Please follow the link(s) in the table below to read
more." %}

{:.table .table-plain}

|        | Payment Method | Region                                    |
| :--------------------------: | :--------------: | :---------------------------------------- |
| ![Apple Pay][apple-pay-logo]     | [Apple Pay][apple-pay]           |  ![EarthIcon][earth-icon]    |
| ![Card][card-icon]               | [Card][card]                     |  ![EarthIcon][earth-icon]    |
| ![Click to Pay][c2p-logo]        | [Click to Pay][click-to-pay]     |  ![EarthIcon][earth-icon]    |
| ![Google Pay][google-pay-logo]   | [Google Pay][google-pay]&trade;  |  ![EarthIcon][earth-icon]    |
| ![MobilePay][mobilepay-logo]     | [MobilePay][mobilepay]           | {% flag dk %} {% flag fi %}  |
| ![PayEx][payex-logo]             | Installment Account              | {% flag se %} {% flag no %}  |
| ![PayEx][payex-logo]             | Invoice                          | {% flag se %} {% flag no %}  |
| ![PayEx][payex-logo]             | Monthly Payments                 | {% flag se %}                |
| ![Pay by Bank][pbb-logo]         | [Pay by Bank][pbb]               | {% flag ee %} {% flag lv %} {% flag lt %} |
| ![Swish][swish-logo]             | [Swish][swish]                   | {% flag se %}                |
| ![Trustly][trustly-logo]         | [Trustly][trustly]               | {% flag se %} {% flag fi %}  |
| ![Vipps][vipps-logo]             | [Vipps][vipps]                   | {% flag no %}                |

[apple-pay]: /checkout-v3/apple-pay-presentation
[apple-pay-logo]:/assets/img/applepay-logo.svg
[card]: /checkout-v3/card-presentation
[click-to-pay]: /checkout-v3/click-to-pay-presentation
[c2p-logo]:/assets/img/clicktopay-logo.svg
[card-icon]: /assets/img/new-card-icon.svg
[earth-icon]: /assets/img/globe-icon.png
[google-pay]: /checkout-v3/google-pay-presentation
[google-pay-logo]: /assets/img/googlepay-logo.svg
[mobilepay-logo]: /assets/img/icon-mobilepay-simple.svg
[mobilepay]: /checkout-v3/mobilepay-presentation
[payex-logo]: /assets/img/payex.svg
[pbb]: /checkout-v3/pay-by-bank-presentation
[pbb-logo]: /assets/img/icon-pay-by-bank-simple.svg
[vipps-logo]: /assets/img/icon-vipps-simple.svg
[swish-logo]: /assets/img/icon-swish-simple.svg
[trustly-logo]: /assets/img/icon-trustly-new.svg
[trustly]: /checkout-v3/trustly-presentation
[get-started]: /checkout-v3/get-started/
[modules-sdks]: /checkout-v3/modules-sdks/
[vipps]: /checkout-v3/vipps-presentation
[swish]: /checkout-v3/swish-presentation
