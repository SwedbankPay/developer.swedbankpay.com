---
title: Google Pay&trade;
permalink: /:path/google-pay-presentation/
hide_from_sidebar: true
description: |
  What is Google Pay&trade;, and what has to be done before you can offer it as
  a payment method?
menu_order: 500
---

{% include alert.html type="informative" icon="info" header="Google Pay&trade;
in apps" body="We do not currently support launching Google Pay&trade; within an
in-app solution. If you want to implement Google Pay&trade; in your web-view
application, you will need to open it in a browser and open the Checkout from
there." %}

<section class="panel panel-brand">
 <header>
 <h3 class="panel-title">Pay Smarter with Google Pay&trade;!</h3>
 <p class="panel-sub-title"></p>
 </header>
 <div class="panel-body">
<div>
 Simplify your checkout experience with Google Pay&trade; — the fast, secure, and
 hassle-free way to pay online, in-store and in apps.
 </div>
 <br/>
 <ul>
 <li>Fast Transactions: Tap, click, or swipe—pay in seconds.</li>
 <li>Secure Payments: Advanced encryption keeps your card details safe.</li>
 <li>Seamless Convenience: Save cards, loyalty programs and tickets all in one place.</li>
 <li>Widely Accepted: Use it anywhere Google Pay is supported..</li>
 </ul>
 </div>
</section>

### Merchant ID

You need to sign up for a **Google Developer Account** and
[create a **business profile** and **payment profile**][google-pay-profile]{:target="_blank"}.

After creating the business profile, you will be able to see your Merchant ID in
the top right corner of the page. We need that ID in order to activate Google
Pay for you.

Be sure to register your domain/package and submit screenshots of your
integration for approval. Login to [Google Pay&trade; & Wallet Console][google-pay-profile]{:target="_blank"}, go to the **Google Pay&trade; API tab** to upload and submit
the screenshots. You should provide visuals for 5 steps of the purchase flow,
e.g. add to cart, checkout, payment and confirmation - where the confirmation
screenshot can be used for both step 4 and 5.

Screenshots 4 and 5 **can** be from Google Pay's test environment, but since you
are integrating through a third party (Swedbank Pay), you won't be able to reach
the Google Pay API Payment screen. In these cases, live purchases in a
production environment is needed. To do that, our setup team needs to activate
Google Pay and be provided with your Google Pay Merchant ID.

For new integrations, setup needs to run acceptance tests before they go live,
and Google Pay can't be activated before these tests are approved. This means
that Google Pay will be a two-stage rocket, as you will have to be live with an
integration before we can activate and finalize the Google Pay registration
process for you.

Screenshot Examples:

*   [Step 1: Selecting Google Pay][screenshot-1]{:target="_blank"}
*   [Step 2: Ready for purchase][screenshot-2]{:target="_blank"}
*   [Step 3: Browsing an item or service][screenshot-3]{:target="_blank"}
*   [Step 4 and 5: Google Pay API payment screen][screenshot-4-5]{:target="_blank"}

Choose "web integration" when you are on the Google Pay API setup flow. If you
are going the **Redirect** implementation route, you need to register
**ecom.payex.com**, and not your own page, as the domain. This is because the
payment is generated from Swedbank Pay, and Google Pay needs to recognize that
as the authorized origin of the request. If you are using the **Seamless**
implementation, enter your own domain url, as this will be the origin.

{% include alert.html type="informative" icon="info" header="Baltic Merchants"
body="Register **swedbank-checkout.swedbankpay.com** instead of
**ecom.payex.com**." %}

Your **Merchant ID** will only work in production environment once Google
complete their review and approve your submitted integration. Unless you have
provided us with your **Merchant ID** as part of signing your agreement with
Swedbank Pay, you can e-mail us it at **agreement@swedbankpay.com** together
with **Name**, **Organizational** and **Customer number**.

### Implementation Paths

{% capture acc-1 %}
{: .p .pl-3 .pr-3  }
<a href="https://developers.google.com/pay/api/android" target="_blank" rel="noopener">
Google Pay Android Developer Documentation
</a>,
<a href="https://developers.google.com/pay/api/android/guides/resources/integration-checklist" target="_blank" rel="noopener">
Google Pay Android Integration Checklist
</a>
and the
<a href="https://pay.google.com/brand-guidelines/android" target="_blank" rel="noopener">
Google Pay Android Brand Guidelines
</a>.
{% endcapture %}
{% include accordion-table.html content=acc-1 header_text='Which Google Pay&trade; documentation and guidelines should android merchants use?' header_expand_css='font-weight-normal' %}
{% capture acc-2 %}
{: .p .pl-3 .pr-3  }
<a href="https://developers.google.com/pay/api/web" target="_blank" rel="noopener">
Google Pay Web Developer Documentation
</a>,
<a href="https://developers.google.com/pay/api/web/guides/resources/integration-checklist" target="_blank" rel="noopener">
Google Pay Web Integration Checklist
</a>
and the
<a href="https://pay.google.com/brand-guidelines/web" target="_blank" rel="noopener">
Google Pay Web Brand Guidelines
</a>.
{% endcapture %}
{% include accordion-table.html content=acc-2 header_text='Which Google Pay&trade; documentation and guidelines should web merchants use?' header_expand_css='font-weight-normal' %}
{% capture acc-3 %}
{: .p .pl-3 .pr-3  }
No additional steps are required. Contact Customer Operations after signing up
with Google, and give them your **Merchant ID** to setup your contract. Once set
up, the option to pay with Google Pay&trade; should appear in your
implementation as long as the end user's device supports it.

{: .p .pl-3 .pr-3  }
Please remember that you must adhere to the Google Pay&trade; API’s
 <a href="https://developers.google.com/pay/acceptable-use-policy"
    target="_blank" rel="noopener">
Acceptable Use Policy
 </a>
and accept the terms defined in the Google Pay&trade; API’s
 <a href="https://developers.google.com/pay/terms"
    target="_blank" rel="noopener">
Terms of Service
 </a>.
{% endcapture %}
{% include accordion-table.html content=acc-3 header_text='Are additional steps needed with regards to the Google Pay&trade; payment button or other components hosted on my website?' header_expand_css='font-weight-normal' %}
{% capture acc-4 %}
{: .p .pl-3 .pr-3  }
No additional steps are required. Contact Customer Operations after signing up
with Google, and give them your **Merchant ID** to setup your contract. Once set
up, the option to pay with Google Pay&trade; should appear in your
implementation as long as the end user's device supports it.

{: .p .pl-3 .pr-3  }
Please remember that you must adhere to the Google Pay&trade; API’s
 <a href="https://developers.google.com/pay/acceptable-use-policy"
    target="_blank" rel="noopener">
Acceptable Use Policy
 </a>
and accept the terms defined in the Google Pay&trade; API’s
 <a href="https://developers.google.com/pay/terms"
    target="_blank" rel="noopener">
Terms of Service
 </a>.
{% endcapture %}
{% include accordion-table.html content=acc-4 header_text='If the Swedbank Pay SDK generates an <a href="https://developers.google.com/pay/api/web/reference/object#IsReadyToPayRequest" target="_blank" rel="noopener">IsReadyToPayRequest</a> or a <a href="https://developers.google.com/pay/api/web/reference/object#PaymentDataRequest" target="_blank" rel="noopener">PaymentDataRequest</a> on behalf of me, do I need to take additional steps before the Google Pay&trade; functionality is available?' header_expand_css='font-weight-normal' %}

### Implementation Details

{% capture acc-1 %}
{: .p .pl-3 .pr-3  }
3DS is enabled by default. You will not handle any payment details or sensitive
data at all during the purchase process. The data is encrypted and sent to our
PCI zone, where we decrypt and handle processing of the cards. You can't
selectively enable/disable what types of authorization methods you receive. We
handle all kinds on our end.
{% endcapture %}
{% include accordion-table.html content=acc-1 header_text='Do Swedbank Pay support 3-D Secure, and will I have to enable it for `PAN_ONLY` credentials myself?' header_expand_css='font-weight-normal' %}
{% capture acc-2 %}
{: .p .pl-3 .pr-3  }
Swedbank Pay will handle both **gateway** and **gatewayMerchantID** internally
during the onboarding, and it is not an issue you need to address. Please note
that **Merchant ID** and **gatewayMerchantID** is not the same. The
**Merchant ID** is given to you in the Google Console. The **gatewayMerchantID**
is the ID given to a you from the gateway.
{% endcapture %}
{% include accordion-table.html content=acc-2 header_text='How do I set the gateway and gatewayMerchantID values?' header_expand_css='font-weight-normal' %}
{% capture acc-3 %}
{: .p .pl-3 .pr-3  }
We accept both `PAN_ONLY` and `CRYPTOGRAM_3DS` cards in all countries
where Google Pay is supported.
{% endcapture %}
{% include accordion-table.html content=acc-3 header_text='Which authorization methods do Swedbank Pay accept?' header_expand_css='font-weight-normal' %}
{% capture acc-4 %}
{: .p .pl-3 .pr-3  }
Any merchant onboarded with Swedbank Pay who’s been given access to
Google Pay&trade; can
 <a href="https://developers.google.com/pay/api/web/guides/resources/payment-data-cryptography#billing-address"
    target="_blank" rel="noopener">
request the payer to provide a billing address
 </a>
in relation to shipping them physical goods. These details are encrypted and
can only be accessed by the merchant that requested the billing details and
are deleted after 30 days.
{% endcapture %}
{% include accordion-table.html content=acc-4 header_text='Are there any requirements regarding the billing address to be submitted by the developer for address verification?' header_expand_css='font-weight-normal' %}
{% capture acc-5 %}
{: .p .pl-3 .pr-3  }
You will not handle any of the customers' payment details. The encrypted
details are passed on to our backend systems, which in turn pass them to our
internal PCI environment for processing. Within the PCI environment, a tokenized
representation of the card is created, which is then used outside of the PCI
environment to ensure the customers details are kept safe.
{% endcapture %}
{% include accordion-table.html content=acc-5 header_text='How do I send Google encrypted payment data and transaction data to Swedbank Pay?' header_expand_css='font-weight-normal' %}

{% include iterator.html prev_href="/checkout-v3/"
                         prev_title="Back to Introduction" %}

[google-pay-profile]: https://pay.google.com/business/console/
[screenshot-1]: /assets/img/screenshot-1.png
[screenshot-2]: /assets/img/screenshot-2.png
[screenshot-3]: /assets/img/screenshot-3.png
[screenshot-4-5]: /assets/img/screenshot-4-5.png
