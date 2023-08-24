# Basic usage
[Demo](https://github.com/benzookapi/shopify-subscription-sample-app/assets/899580/15f06638-a896-40cc-8e5b-ffc216b669b3)

# Payment error testing with PayPal
[Demo](https://github.com/benzookapi/shopify-subscription-sample-app/assets/899580/5ab4449d-78fb-4aa3-bc43-6d10879817f8)
## Steps
1. Install your app to **LIVE** Shopify store (dev. stores cannot use PayPal).
2. Setup your **LIVE** PayPal business account (for your store payment settings) and personal (for your test buyer).
3. After you make an initial order as subscription, you can see _Automatic Payments_ generated in your buyer PayPal settings.
4. Before you create the following orders with the billing attempt, make inactive the automatic payment for your store above.
5. No following orders are created due to the PayPal payment agree disabled and now you see those errors in Shopify API.
6. **Note that the response of `subscriptionBillingAttemptCreate` mutation has no error code (due to some time lag) like the latest orders so you need to query the billing attempts a few seconds later which has the error information to handle the next action.**

