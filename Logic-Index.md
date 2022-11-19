**Kirby Logic** | **Abstract** |  **Comment**
:---- | :---- | :----
Options | | Jump to [config.php in Get Started](#configphp) or check [options.php](https://github.com/kreativ-anders/kirby-memberkit/blob/main/options.php)
Hooks | [user.create:after](https://getkirby.com/docs/reference/plugins/hooks/user-create-after), [user.delete:after](https://getkirby.com/docs/reference/plugins/hooks/user-delete-after), [user.changeEmail:after](https://getkirby.com/docs/reference/plugins/hooks/user-changeemail-after), [route:before](https://getkirby.com/docs/reference/plugins/hooks/route-before)
User methods | getStripeCancelURL(), getStripeWebhookURL(), getStripeCheckoutURL(), getStripePortalURL(), retrieveStripeCustomer(), mergeStripeCustomer(), isAllowed($tier) | Check [userMethods.php](https://github.com/kreativ-anders/kirby-memberkit/blob/main/userMethods.php)
Users methods | migrateStripeCustomers()| Check [usersMethods.php](https://github.com/kreativ-anders/kirby-memberkit/blob/main/usersMethods.php)
Site methods | updateStripeSubscriptionWebhook($subscription), cancelStripeSubscriptionWebhook($subscription), updateStripeEmailWebhook($customer) | Check [siteMethods.php](https://github.com/kreativ-anders/kirby-memberkit/blob/main/siteMethods.php)
Routes | | Check [routes.php](https://github.com/kreativ-anders/kirby-memberkit/blob/main/routes.php) 

#### Why no (Kirby) API?
Kirby API is very restrictive, which is good on one hand. But, on the other hand, it requires the user to have **panel access** permission what is IMHO not in your favor. So using routes is so for the workaround for certain tasks. This also applies to stripe webhooks. API calls to Kirby need to be authenticated which does not comply with stripe webhooks calls.