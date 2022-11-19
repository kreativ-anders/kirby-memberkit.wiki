### Local

For local tests use the [Stripe CLI](https://stripe.com/docs/stripe-cli). There is also a very handy [Extension for VS Code](https://stripe.com/docs/stripe-vscode) available.

> **Note**
> Authenticate your Stripe CLI with your account. (Make sure you are logged in with your stripe account into the desired app in your default browser.)

````shell
C:/PATH/TO/stripe.exe login
````

> Use the following line of code to listen and forward stripe request to your local environment.

````shell
C:/PATH/TO/stripe.exe listen --forward-to http://YOUR-DOMAIN.TLD/stripe-checkout/webhook --forward-connect-to http://YOUR-DOMAIN.TLD/stripe-checkout/webhook
````
Afterward, the (VS Code) terminal prompts a line like this "Ready! Your webhook signing secret is **whsec_xxxx** (^C to quit)".

**Maintain the secret within your [config.php](#set-stripe-webhook-secret)!**

### Going Live

Head over to [Stripe´s Webhook Dashboard](https://dashboard.stripe.com/webhooks) and add a new endpoint for your application.
The URL should look like "https://YOUR-DOMAIN.TLD/stripe-checkout/webhook".
Finally, add the following events that are handled by this Plug-In:

- customer.subscription.updated
- customer.subscription.deleted
- customer.updated
- invoice.payment_failed