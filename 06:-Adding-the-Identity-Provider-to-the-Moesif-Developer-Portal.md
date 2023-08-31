### Auth0

In the `my-dev-portal/.env` file, we will add the correct values for both the `REACT_APP_AUTH0_DOMAIN` and `REACT_APP_AUTH0_CLIENT_ID` entries. In the `.env` file, we will replace the following lines:

```shell
REACT_APP_AUTH0_DOMAIN="yoururl.us.auth0.com"
REACT_APP_AUTH0_CLIENT_ID="your Auth0 client ID"
```

In Auth0, navigate to the **Applications** screen and select the application you are using for the Developer Portal. Under the **Settings** tab, copy the value under **Domain** and add it to the
value under `REACT_APP_AUTH0_DOMAIN` in the `.env` file. Next copy the **Client ID** value and add it as the value for the `REACT_APP_AUTH0_CLIENT_ID` entry in the `.env` file.

Once both values are added, save the file to make sure the updated values are persisted. Next, we will move on to creating our products in Stripe so that they can be used in the Developer Portal.

#### For AWS API Gateway

A few additional steps need to happen in order to get the AWS APi Gateway integration to work. These include adding the Developer Portal API to Auth0 and adding  logic to add additional fields from Stripe to the JWT.

##### Add The Developer Portal API to Auth0

In Auth0, we will also need to add our  Developer Portal API to Auth0. To do this, log into Auth0, and from the left-side menu, select __Applications__ > __APIs__.

Click the Create API button in the top right on the API screen to add the API to Auth0.

We will fill in the following fields:
* __Name__ - Here, we will put a friendly name for the API. For example, you can put in a value like “dev-portal-api”.
* __Identifier__ - In this field, we will put our API endpoint, as recommended by Auth0. For example, you can put in a value like `http://127.0.0.1:3000` or the URL of where your Developer Portal API is hosted.
* __Signing Algorithm__ - This field can be left as the default unless you require something more specific.

Once the fields are filled in, click __Create__.

In the Developer Portal UI projects __.env__ file, we will add the following values:

``` shell
REACT_APP_AUTH0_AUDIENCE="http://127.0.0.1:3030"
```

The value here will be what you put in the __Identifier__ field when you create the API in Auth0. Alternatively, you can retrieve the value by going to the __APIs__ page again, locating your API, and copying the __API Audience__ field.	

##### Add Custom JWT Field Logic to Auth0
Next, we will add the logic to add the Stripe Customer and Subscription ID’s to the Auth0 JWT token. To do this, we will execute the following steps.

* In Auth0, from the left-side menu, navigate to __Actions__ > __Flows__ > __Login__
* In the right-side panel on the __Login Flow__ screen, click __Add Action__ > __Build Custom__
* Name the Custom Action `AddStripeDetailsToClaim`
* Add the code from the __my-dev-portal-authorizer/auth0/AddStripeDetailsToClaim in the code editor.js__ file in the Moesif Developer Portal, overwriting the existing code.
* Once the code is added, click __Save Draft__ and then __Deploy__.
* Back in the __Flows__ screen, drag the __AddStripeDetailsToClaim__ action (in the right-side panel under __Custom__) in between the __Start__ and __Complete__ actions.
* Click __Apply__ to update and activate the flow.

##### Add Auth0 Environment Variables to API Project
Lastly, we need to add in a few additional environment variables to our API project __.env__ file. In Auth0, go to __Applications__ > __APIs__ and select __Auth0 Management API__.

From this screen, we will be able to get the values for the following values in the __my-dev-portal-api__ project’s __.env__ file:


``` shell
AUTH0_DOMAIN="your-domain.us.auth0.com"
AUTH0_CLIENT_ID="yOurAuth0CliENtID"
AUTH0_CLIENT_SECRET="abcd1234efgh5678"
AUTH0_MANAGEMENT_API_AUDIENCE="https://{your-domain.us.auth0.com}/api/v2/"
```

​​for the __AUTH0_MANAGEMENT_API_AUDIENCE__ value, just swap out the `{your-domain.us.auth0.com}` for your domain but leave the `https://` and `/api/v2/` in place.

Once the values are added, save the __.env__ file.

---

### Okta

#### Frontend

In the `my-dev-portal/.env` file, we will add the correct values for both the `REACT_APP_AUTH0_DOMAIN` and `REACT_APP_AUTH0_CLIENT_ID` entries. In the `.env` file, we will replace the following lines:

```shell
REACT_APP_OKTA_ORG_URL="https://yoururl.okta.com/oauth2/default"
REACT_APP_OKTA_CLIENT_ID="Your Okta Client ID"
```

To get these values, in the Okta console, navigate to the **Applications** screen and select the application you are using for the Developer Portal. Copy the **Client ID** value and add it as the value for the `REACT_APP_OKTA_CLIENT_ID` entry in the `.env` file. For the `REACT_APP_OKTA_ORG_URL` you'll use the domain where your Okta app is running and add `/oauth2/default`. IF you're just using a dev instance, the result will be something like `"https://dev-123456.okta.com/oauth2/default`.

Once both values are added, save the file to make sure the updated values are persisted. Next, we will move on to creating our products in Stripe so that they can be used in the Developer Portal.

#### Backend

In the `my-dev-portal-api/.env` file, we will add the correct values for both the `OKTA_DOMAIN`, `OKTA_API_TOKEN`, and `OKTA_APPLICATION_ID` entries. In the `.env` file, we will replace the following lines:

```shell
OKTA_DOMAIN="https://you-okta-url.okta.com/"
OKTA_API_TOKEN="Okta API Token"
OKTA_APPLICATION_ID="Okta App/Client Id"
```

First, fill in the `OKTA_DOMAIN` with the same value we used in the `REACT_APP_OKTA_DOMAIN` in the frontend `.env` but without the `/oauth2/default` route attached. Next, generate an API token (as described [here](https://developer.okta.com/docs/guides/create-an-api-token/main/)), and add the value as the `OKTA_API_TOKEN`. Lastly, add the same **Client ID** value we used in the frontend `.env` to the value for `OKTA_APPLICATION_ID`.

Once all three values are added, save the file to make sure the updated values are persisted. Next, we will move on to creating our products in Stripe so that they can be used in the Developer Portal.