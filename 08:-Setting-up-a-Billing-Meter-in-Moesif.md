Once you have the Stripe integration active in Moesif, you can begin to set up your billing meter. Billing meters created in Moesif do two things: track usage based on specific criteria and report that usage to the billing provider. Moesif allows you to set up very simple and very complex billing meters with relative ease.

To create the Billing Meter, in Moesif you will navigate to the Billing Meter screen. You can do this from the left-side menu by clicking the **Billing Meters** menu item. Once on the **Billing Meters** screen, you’ll then click **Add Billing Meter** in the top-right corner of the screen.

The next screen to appear will be the **Create Billing Meter** screen where you can create and input the criteria for your Billing Meter.

Fields on this screen include:

- **Billing Meter Name**
  - This is the Moesif internal name of your new Billing Meter

- **Billing Provider**
  - In this dropdown, you can choose the billing provider you want to send your usage metrics.

- **Product**
  - Here you can choose which product that you’ve set up in Stripe your usage metrics should be tied to.

- **Price**
  - In the last field in the Billing Provider settings for the Billing Meter, you will choose which price you want to tie your usage metrics to.

- **Filters**
  - Under the Filters configuration, you will configure your billing criteria to only include requests that fit certain criteria.

- **Metrics**
  - Here you can choose which metric you would like to bill on. Available options include:

    - **Volume > Event Count**
      - This will increment usage for every event that fits the criteria outlined in the Filter criteria.

    - **Uniques > Users**
      - This will increment usage whenever a unique user sends a request that fits the Filter criteria. For every unique user, the count will be incremented by 1 regardless of the event count for that user.

    - **Uniques > Sessions/API Keys**
      - This will increment usage whenever a unique session or API key is used to send a request that fits the Filter criteria. For every unique session or API key, the count will be incremented by 1 regardless of the event count for that particular session or API key.

> There are other options under **Metrics**, including customer metrics, as well but the above 4 tend to be the most applicable to usage-based billing.

As an example, you can create a Billing Meter that will filter traffic for a single endpoint and where requests received a successful `HTTP 200` response. We will use the **Event Count** metric to make sure that every request is added to the tally and sent to the billing provider.

Once your meter is set, click **Create**. This will create and activate the Billing Meter. After the meter is created, you will be prompted to do a **Meter Test**. The **Meter Test** will check connectivity with Stripe and that the meter is reporting usage as expected to the correct subscription. For now, we will forego the **Meter Test** and run it manually when we have the ability to create subscriptions and API keys. From here, we will continue to set up the necessary components to get the Moesif Developer Portal operational.