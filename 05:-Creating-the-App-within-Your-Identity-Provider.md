### Auth0

With the Moesif Developer Portal you can use Auth0 for controlling access and user management. Of course, the open-source code could be tweaked to support other identity providers as well.

To configure Auth0 to work with the portal, you will need to create an **Auth0 Application**. To do this, log into Auth0, and from the left-side menu click on **Applications** and select **Applications**. From the **Applications** page, click the **Create Application** button.

In the modal that appears, fill in the **Name** field with a value such as `Developer Portal` and select **Single Page Application** as the **Application Type**. After these selections are made, click **Create**.

On the next page that appears, select the **Settings** tab. In the settings tab, scroll down to the **Application URIs** section. In this section you’ll need to add `http://127.0.0.1:4000`, or the URL where your developer portal will be hosted, as an entry for **Allowed Callback URLs**, **Allowed Logout URLs**, and **Allowed Web Origins**.

Once added, scroll to the bottom of the page and click **Save Changes** to save your application’s settings.

---

### Okta

With the Moesif Developer Portal you can use Okta for controlling access and user management. Of course, the open-source code could be tweaked to support other identity providers as well.

To configure Okta to work with the portal, you will need to create an **Okta Application** for the dev portal. To do this, log into Okta, and from the left-side menu click on **Applications** and select **Applications**. From the **Applications** page, click the **Create App Integration** button.

In the modal that appears, Under **Sign-in method** select the **OIDC - OpenID Connect** option. In the **Application type** selection that appears, select **Single-Page Application** and click **Next**.

On the next page that appears, fill in the **App integration name** field with a value such as `Developer Portal`. Under **Grant type**, make sure `Authorization Code` and `Refresh Token` are selected. Then, Under the **Sign-in redirect URIs** section, add in the correct values, if you're running this locally, and example value would be `http://127.0.0.1:4000/login/callback`. You'll also want to add a similar value under the **Sign-in redirect URIs**, like `http://127.0.0.1:4000/`. Lastly, under **Assignments**, select `Skip group assignment for now` (unless you want to set this). Once added, scroll to the bottom of the page and click **Save** to save your application’s settings.