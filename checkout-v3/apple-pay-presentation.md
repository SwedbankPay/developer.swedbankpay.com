---
title: Apple Pay
permalink: /:path/apple-pay-presentation/
hide_from_sidebar: true
description: |
  What is Apple Pay, and what has to be done before you can offer it as a
  payment method?
menu_order: 700
---
<script>
  async function downloadDomainFile() {
    const pageUrl = 'https://ecom.dev.payex.com/.well-known/apple-developer-merchantid-domain-association';
    const fileName = 'apple-developer-merchantid-domain-association';

    try {
      // Fetch the webpage content
      const response = await fetch(pageUrl);
      if (!response.ok) {
        throw new Error(`Failed to fetch webpage: ${response.statusText}`);
      }
      const text = await response.text();

      // Create a blob with the webpage content
      const blob = new Blob([text], { type: 'text/plain' }); // Set type to 'text/plain' to avoid extensions

      // Create a temporary link element
      const link = document.createElement('a');
      link.href = URL.createObjectURL(blob);
      link.download = fileName; // No extension added

      // Trigger the download
      document.body.appendChild(link);
      link.click();

      // Clean up
      document.body.removeChild(link);
      URL.revokeObjectURL(link.href);
    } catch (error) {
      console.error('Error saving the webpage:', error);
      alert('Failed to save the webpage. Please try again later.');
    }
  }
</script>

<section class="panel panel-brand">
 <header>
 <h3 class="panel-title">Looking to streamline payments for your customers?</h3>
 <p class="panel-sub-title"></p>
 </header>
 <div class="panel-body">
<div>
 With Apple Pay, you can offer a fast, secure, and seamless checkout experience that customers love.
 </div>
 <br/>
 <ul>
 <li>Speed: Pay instantly with one touch – even from WEB via a QR code that opens Apple Pay on your own device.</li>
 <li>Security: Built-in encryption and biometric authentication (Face ID or Touch ID) ensure every payment is safe. Your customer’s card details are never shared.</li>
 <li>Wide Reach: Apple Pay works online, in apps, and in stores, making it easier for customers to pay wherever they are.</li>
 <li>Higher Conversions: Customers are more likely to complete purchases with quick, frictionless checkouts.</li>
 <li>Active Users: 500 million active users worldwide.</li>
 </ul>
 </div>
</section>

## Domain Verification

<div class="alert alert-informative">
    <i class="swepay-icon-info-circle-filled" aria-hidden="true"></i>
    <p>Seamless View integration only</p>
</div>

Before we can enable Apple Pay for you, you need to complete a domain
verification if you are using a [Seamless View integration][display-ui]{:target="_blank"}.

This is done to confirm that the website where you are using Apple Pay belongs
to you. You need to verify all domains – both top-level and subdomains – where
you plan on displaying the Apple Pay button and process payments. It is a
security measure used to prevent fraud, ensure compliance and for merchant
identification.

The domain verification is required for **all** Seamless View integrations, also
Mobile SDK solutions.

It is not needed for **native** iOS SDK Apple Pay integrations, but you need to
[contact our integration team](mailto:ecomintegration@swedbankpay.com) for
assistance in the setup process.

No actions are necessary for Redirect integrations as it is on Swedbank Pay's
domain, making it our responsibility that the domain file is present and active.

{% include alert.html type="informative" icon="info" header="Baltic merchants"
body="Use the
[Baltic domain file](https://www.swedbankpay.com/siteassets/support/apple-developer-merchantid-domain-association.zip)
instead, unzip it and follow the rest of the steps below." %}

{% capture downloadDomainFile %}
{: .p .pl-3 .pr-3  }
You need a copy of our domain file.

*   Make sure you do not change, edit or manipulate the file in any way, shape or form.
*   The file should have **NO EXTENSION**, meaning there should not be any ".txt", ".doc", ".mp4" or any other extension to the file.

<button class="btn btn-tertiary ml-3 w-100" type="button" onclick="downloadDomainFile()">
  <span>Download our domain file</span>
  <i class="at-download-arrow-down ml-2" aria-hidden="true"></i>
</button>
{% endcapture %}
{% include accordion-table.html content=downloadDomainFile header_text='1. Download our domain file' header_expand_css='font-weight-normal' %}

{% capture uploadDomainFile %}
{: .p .pl-3 .pr-3  }
Upload the file to the following web path: `https://[DOMAIN-NAME]/.well-known/apple-developer-merchantid-domain-association`

*   Replace `[DOMAIN-NAME]` with your own domain.
*   If your website is https://www.example.com, then the site would be `https://www.example.com/.well-known/apple-developer-merchantid-domain-association`. Remember to use the fully qualified domain name (in this case www.example.com instead of example.com).
*   If you want to activate Apple Pay on multiple domains, for example `https://ecom.payex.com` and `https://developer.swedbankpay.com`, you need to upload the file to all of the unique domains.

{: .p .pl-3 .pr-3  }
If you're presenting Seamless View payments in a custom **plain web view** implementation, you need to make sure that the provided `baseURL` in the call to `loadHTMLString(_:baseURL:)` is set to the same domain as where you host the file. If not, it may fail to validate, making it so payments with Apple Pay may not function.

{: .p .pl-3 .pr-3  }
For questions about uploading the file and making it available, please contact your domain administrator or provider for further instructions and assistance.
{% endcapture %}
{% include accordion-table.html content=uploadDomainFile header_text='2. Upload the file to your domain' header_expand_css='font-weight-normal' %}

{% capture verifyDomainFile %}
{: .p .pl-3 .pr-3  }
Verify that the file has been uploaded correctly by opening the site. You should see a series of letters and numbers.

*   You can compare it to our own verification file, found on <a target="_blank" href="https://ecom.payex.com/.well-known/apple-developer-merchantid-domain-association">this site</a>.
*   If done correctly, they should look identical.
*   The verification file is a hex string that contains a **JSON**. If the file is modified or the file is saved in a different format, this may cause the validation to fail.
{% endcapture %}
{% include accordion-table.html content=verifyDomainFile header_text='3. Verify the upload' header_expand_css='font-weight-normal' %}

{% capture contactUs %}
{: .p .pl-3 .pr-3  }
Once you have completed the steps above, please notify your integration contact to activate Apple Pay, and specify the domain on which you performed the configuration. If you don’t have a contact person, reach out to our
[support team](mailto:support.psp@swedbankpay.se).
{% endcapture %}
{% include accordion-table.html content=contactUs header_text='4. Contact us for activation' header_expand_css='font-weight-normal' %}

{% capture iosSdk %}
{: .p .pl-3 .pr-3  }
If you're using our **iOS SDK**, make sure that the `webViewBaseURL` is set to the same domain as where you host the file.

{: .p .pl-3 .pr-3  }
If you're presenting Seamless View payments in a custom **plain web view** implementation in your iOS application, you need to make sure that the provided `baseURL` in the call to `loadHTMLString(_:baseURL:)` is set to the same domain as where you host the file. If not, it may fail to validate, making it so payments with Apple Pay may not function.

{: .p .pl-3 .pr-3  }
You also need to make sure that Apple Pay scripts are allowed to be loaded and executed in the web view (relevant if you're implementing `WKNavigationDelegate` and your own `webView(_:decidePolicyFor:decisionHandler:)` implementation).
{% endcapture %}
{% include accordion-table.html content=iosSdk header_text='Note: iOS SDK' header_expand_css='font-weight-normal' %}

## Apple Pay Terms And Conditions

Apple requires Swedbank Pay to identify whether and when you have accessed the
Apple Pay Platform Web Merchant Terms and Conditions, and to record whether you
have accepted and agreed to them.

We also need to require you to periodically incorporate updates or amendments to
the terms of the Apple Pay Web Terms and Conditions, Apple Pay Web Guidelines,
Apple Pay HI Guidelines, Apple Pay Best Practices Guide, or Apple Marketing
Guidelines.

Unless you have already accepted as part of signing your agreement with
Swedbank Pay, we can provide the following links for digital signature in
[Sweden][apple-pay-tc-sign-sweden]{:target="_blank"} and
[Norway][apple-pay-tc-sign-norway]{:target="_blank"}.

If you are unable to sign the Apple Pay Web Terms and Conditions in Swedish or
Norwegian digitally, please use the
[**supplementary agreement template**][apple-pay-sup-agreement] (click to
download) in English, and e-mail it to **agreement@swedbankpay.com** together
with **Name**, **Organizational** and **Customer number**. Your acceptance is
needed before we can activate Apple Pay for you.

**Merchants in Estonia, Latvia or Lithuania** don't need to sign anything
separately. By starting to use Apple Pay, you accept the Apple Pay Platform Web
Merchant Terms and Conditions as part of the Swedbank terms and conditions for
your agreement, point 20.3.2 (Specific provisions relating to the use of wallet
solutions or digital payment solutions). You can find the terms on
[swedbank.ee][apple-pay-tc-baltic]{:target="_blank"}.

## Supported Devices

Apple Pay is available on Apple devices like iPads, iPhones, Apple Watches,
Apple Vision Pro and Mac models with a compatible iOS and browser.

For other browsers than Safari, non-Apple devices or Apple devices which are too
old to process Apple Pay transactions, a QR code will appear on-screen so the
payment can be completed on a supported device.

The easiest way to keep up with currently supported devices is by
[visiting Apple directly][apple-pay-support]{:target="_blank"}.

{% include iterator.html prev_href="/checkout-v3/"
                         prev_title="Back to Introduction" %}

[apple-pay-tc-baltic]: https://www.swedbank.ee/business/useful/important/legislation
[apple-pay-sup-agreement]: /assets/documents/supplementary-agreement-ecommerce.docx
[apple-pay-tc-sign-sweden]: https://signup.swedbankpay.com/se/applepay
[apple-pay-tc-sign-norway]: https://signup.swedbankpay.com/no/applepay
[apple-pay-support]: https://support.apple.com/en-us/102896
[display-ui]: /checkout-v3/get-started/display-ui
