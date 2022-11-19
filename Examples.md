### Migrate existing users

Call the dedicated users method once somewhere, e.g. snippet:

````php
var_dump($kirby->users()->migrateStripeCustomers()); // TO SEE THE NUMBER OF MIGRATIONS
````

> For every kirby user, a stripe user will be created, so (personal) information is shared with stripe, e.g. email address.

### Create a stripe user

Stripe users are created automatically via hook after a successful user creation/registration. Check out the [Kirby Add-on Userkit](https://github.com/kreativ-anders/kirby-userkit) to allow self-registration and updates to kirby users.
The logic applies to users' email changes and user deletion as well.

### Add a stripe checkout button

1. Create a URL for a dedicated tier:

````php
$url = $kirby->user()->getStripeCheckoutURL(option('kreativ-anders.memberkit.tiers')[1]['name']); // Basic tier
````
You can also call the method with a hardcoded string:
````php
$url = $kirby->user()->getStripeCheckoutURL('Premium'); // Premium tier
````

> The URL is handled via a route and returns a JSON with the required stripe session ID.

2. Add the stripe checkout button (via snippet):
For styling or additional logic (with your JavaScript) you can pass an id, classes, and a text - whatever you want.

````php
snippet('stripe-checkout-button', [ 'id'      => 'basic-checkout-button'
                                   ,'classes' => ''
                                   ,'text'    => 'Basic Checkout'
                                   ,'url'     => $url]);
````

The snippet also includes the required JavaScript to initialize the checkout and redirect to Stripe itself. 

> Just be careful not to add the same id twice!

### Successful subscription checkout

In case the stripe checkout was successful, stripe redirects to a hidden URL (captured via another route internally) that handles the user update procedure, e.g., payment status or set the subscribed tier name. Afterward, the redirect to **YOUR** individual succuss page ([set in config.php](#set-cancelsuccess-urls)) is triggered. In case the user return via cancel command on stripe checkout, the user will be immediately redirected to **YOUR** individual cancel page (set in config.php as well).

### Manage stripe subscription

Changes regarding payment interval, subscription upgrades/downgrades, or even cancelation is **all covered** within the [Stripe Customer Portal](https://stripe.com/blog/billing-customer-portal). The only thing you have to do is showing the link to the portal somewhere somehow:

````php
$portal_url = $kirby->user()->getStripePortalURL();
$portal = '(link: ' . $portal_url . ' text: Stripe Portal URL target: _blank)';
echo kirbytext($portal);
````

### Change subscription

> Yeah, well ... Let´s get back to the [previous section about managing subscriptions](#manage-stripe-subscription).

### Cancel subscription

> Same! [Stripe Customer Portal](https://stripe.com/blog/billing-customer-portal) rules all of it!

For debug purposes only it is possible to cancel a subscription by simply redirecting to an URL.

````php
$cancel_url = $kirby->user()->getStripeCancelURL();
$cancel = '(link: ' . $cancel_url . ' text: Stripe Cancel URL)';
echo kirbytext($cancel);
````

### Show/Hide functions or content based on subscribed tier

Use the following condition somewhere in your templates or snippets:

````php
<?php if ($kirby->user() && $kirby->user()->isAllowed(option('kreativ-anders.memberkit.tiers')[1]['name'])): ?>
<p>
  Basic visible
</p>
<?php endif ?>
````

> The example code above would be the "safe" version of passing the correct tier name, but the following is more user-friendly...

````php
<?php if ($kirby->user() && $kirby->user()->isAllowed('Premium')): ?>
<p>
  Premium visible
</p>
<?php endif ?>
````

If you are using a construction with multiple pricing intervals for the same tier, make sure to use the first occurrence of your version for the comparison!

> Remember: The 2D-array of your tiers needs to be in an ascending sequence!

For illustration we assume an user with the tier **Premium - Monthly** (Look at the [creative (crazy) tier example above](#creative-crazy-example)):
````php
<?php if ($kirby->user() && $kirby->user()->isAllowed('Premium - Monthly')): ?>
<p>
  The user will see the content since the tier is matching exactly!
</p>
<?php endif ?>

<?php if ($kirby->user() && $kirby->user()->isAllowed('Premium - Biannual')): ?>
<p>
  The user will NOT see the content, since "Premium - Biannual" is greater than "Premium - Monthly" 
  from an order perspective. So make sure to always use the lower tier name for comparison to ensure all Premium users independent from their payment interval will able to see/use the content/functionality behind!
</p>
<?php endif ?>
````

### Overall snippet

Place this snippet somewhere in your template, e.g. intro.php.

````php
if ($kirby->user()) {

  $checkout_url = $kirby->user()->getStripeCheckoutURL(option('kreativ-anders.memberkit.tiers')[1]['name']); // Basic Tier
  $checkout = '(link: ' . $checkout_url . ' text: Stripe Checkout Callback-URL (Tier 1) = ' . $checkout_url . 'target: _blank)';
  echo kirbytext($checkout);

  echo "<br/>";
  echo "Checkout Button (Tier 1) = ";

  snippet('stripe-checkout-button', [ 'id'      => 'basic-checkout-button'
                                   ,'classes' => ''
                                   ,'text'    => 'Basic Checkout'
                                   ,'url'     => $checkout_url]);

  echo "<br/><br/>";
  echo "Stripe Customer Subscription Debug = ";
  echo "<pre>";

  $customer = $kirby->user()->retrieveStripeCustomer();
  $subscription = $customer->subscriptions['data'];
  var_dump($subscription);

  echo "</pre>";
  echo "<br/>";  
  
  $portal_url = $kirby->user()->getStripePortalURL();
  $portal = '(link: ' . $portal_url . ' text: Stripe Customer Portal URL = ' . $portal_url . ' target: _blank)';
  echo kirbytext($portal);

  echo "<br/>"; 

  // $cancel_url = $kirby->user()->getStripeCancelURL();
  // $cancel = '(link: ' . $cancel_url . ' text: Stripe Customer Subscription Cancel URL = ' . $cancel_url . ')';
  // echo kirbytext($cancel);

}
````