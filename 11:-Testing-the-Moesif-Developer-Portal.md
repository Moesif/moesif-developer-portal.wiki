Testing out all of the moving parts of the Developer Portal is crucial to making sure everything is working as intended. A lot is going on across multiple platforms so it makes sense to double-check that nothing was missed during the setup process.

To start, navigate to your developer portal in the browser, and at the Home Screen of the Developer Portal click the **Sign Up** button in the top right. On the form that appears, create your user, select a product, and complete the checkout process, and then you should land in the **Dashboard** screen of the Developer Portal. At this point, you can confirm a few things that apply to your setup:

### Auth0

In **Auth0**, on the **User Management > Users** screen, you should see your newly created user present, tracked by their email.

### Okta

In the **Okta** console, on the **Directory > People** screen, you should see your newly created user present, tracked by their email.

### Stripe

In **Stripe**, on the **Customers** screen, you should also be able to see your newly created user as well, tracked by their email. If you click on the customer, you should also be able to see their subscription. The subscription should match the one selected in the sign-up flow in the Developer Portal

### Kong

In **Kong**, under **Consumers**, you should also see your new user added. For this entry, you should also see the **custom_id** field with the Stripe customer ID as well (will resemble `cus_123abc`).

### AWS

#### Documentation Coming Soon

### Tyk

After you create a key in the next step, head to the **Tyk Dashboard**, under **System Management > Keys** you should see a new key created. You should see the **Alias / Key Hash Value** associated with a Stripe customer ID (will resemble `cus_123abc`).