> Before diving deep, become familiar with [Stripe Checkout](https://stripe.com/de/payments/checkout), check the respective Docs of [Stripe Checkout](https://stripe.com/docs/payments/checkout) and check out [Stripe Customer Portal](https://stripe.com/docs/billing/subscriptions/customer-portal).

### Stripe Dashboard

* [Create Products on Stripe](https://dashboard.stripe.com/products)
  * Add **prices** to the product(s)
* [Configure Stripe Customer Portal](https://dashboard.stripe.com/settings/billing/portal)
* [Set up an endpoint for Stripe Webhooks](https://dashboard.stripe.com/webhooks)
  * The (default) URL looks like "https://YOUR-DOMAIN.TLD/stripe-checkout/webhook" (See [Overwrite stripe URL slug (optional)](#overwrite-stripe-url-slug-optional) to change "stripe-checkout".)

### config.php

#### Set stripe API keys
````php
'kreativ-anders.memberkit.secretKey'     => 'sk_test_xxxx',
'kreativ-anders.memberkit.publicKey'     => 'pk_test_xxxx',
````
#### Overwrite stripe URL slug (optional)
This setting is just an additional layer to create collision-free routes/URLs like "https://YOUR-DOMAIN.TLD/stripe-checkout/portal"
````php
'kreativ-anders.memberkit.stripeURLSlug' => 'stripe-checkout',
````
#### Set cancel/success URLs
Those pages do not exist! You need to create them by yourself. This is a great opportunity to welcome users after they successfully subscribed to a tier or show them help when they canceled the stripe checkout process.
````php
'kreativ-anders.memberkit.successURL'    => 'https://YOUR-DOMAIN.TLD/success',
'kreativ-anders.memberkit.cancelURL'     => 'https://YOUR-DOMAIN.TLD/cancel',
````
#### Set stripe webhook secret
To keep everything (securely) in sync it is important to set a webhook secret. 
````php
'kreativ-anders.memberkit.webhookSecret' => 'whsec_xxx',
````

#### Set subscription tiers
The subscription tier is a 2D-array and needs to be in an ordered sequence. This means the lowest tier is first (Free) and the highest tier in the end (Premium). The first index is always the entry/default tier after registration/cancelation. 

> Due to consistency the tier on index 0 holds a price, but it is never checked, so keep it null. Again, all the following tiers need to be greater than the previous one, e.g., FREE --> BASIC --> PREMIUM --> SUPER DELUXE.

You also have to maintain **all** price API-IDs (payment intervals) within one product that have been created within stripe dashboard. This enables you to create mutliple payment intervals that look like the following in the config.php:

##### Basic Example
````php
'kreativ-anders.memberkit.tiers'         => [
  [ 'name'  => 'Free'
   ,'price' => null],
  [ 'name'  => 'Basic'
   ,'price' => 'price_xxxx'],
  [ 'name'  => 'Premium'
   ,'price' => 'price_yyyy'],
],
````
##### Creative (Crazy) Example

> I hope nobody will ever dare to do something like the following!

````php
'kreativ-anders.memberkit.tiers'         => [
    [ 'name'  => 'Free'
     ,'price' => null],
    [ 'name'  => 'Basic - Daily'
     ,'price' => 'price_xxxabc'],
    [ 'name'  => 'Basic - Weekly'
     ,'price' => 'price_xxxdef'],
    [ 'name'  => 'Premium - Monthly'
     ,'price' => 'price_yyyghi'],
    [ 'name'  => 'Premium - Biannual'
     ,'price' => 'price_yyyjkl'],
    [ 'name'  => 'Deluxe - Yearly'
     ,'price' => 'price_zzzmno'],
    [ 'name'  => 'Deluxe - Custom'
     ,'price' => 'price_yyyopq'],
  ],
````
