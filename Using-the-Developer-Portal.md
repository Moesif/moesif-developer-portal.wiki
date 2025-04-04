The Developer Portal has been configured, and now it’s time to run and test it. This guide walks you through starting the portal using either Node or Docker, along with steps for testing and verifying its functionality.

## Running with Node

To configure and run the Developer Portal using Node / NPM, you need to set up the relevant environment variables for front-end and back-end communication.

### Backend

This `my-dev-portal-api/.env` file contains the relevant environment variables for the back-end communication.

```shell
FRONT_END_DOMAIN=127.0.0.1:4000
```

### Frontend

This `my-dev-portal/.env` file contains the relevant environment variables for the front-end communication.

```shell
# Frontend portal server
HOST="127.0.0.1"
PORT="4000"

# Portal API server
REACT_APP_DEV_PORTAL_API_SERVER="http://127.0.0.1:3030"
```

Ensure all other configurations are correctly set in their respective `.env` files. Once the `.env` files are configured, follow these steps to start the Developer Portal:

1. **Start the API Application**

   - Navigate to the `/my-dev-portal-api` directory in your terminal.
   - Run the following command:

     ```shell
     node app.js
     ```

   - Keep this terminal running.

2. **Start the Front-End UI Project**

   - Open another terminal at the `/my-dev-portal` directory.
   - Run the following command:

     ```shell
     npm start
     ```

   - Keep this terminal running.

## Running with Docker

You can also run the Developer Portal using Docker. Ensure that Docker and Docker Compose are installed on your system. The following `docker-compose.yml` configuration lists the relevant environment variables, but be sure to include your current configuration:

```yaml
version: '2'
services:
  dev-portal:
    image: moesif/dev-portal
    ports:
      - 4000:4000
    environment:
      - HOST=127.0.0.1
      - PORT=4000
      - REACT_APP_DEV_PORTAL_API_SERVER=http://dev-portal-api:3030

  dev-portal-api:
    image: moesif/dev-portal-api
    ports:
      - 3030:3030
    environment:
      - FRONT_END_DOMAIN=127.0.0.1:4000
```

To start the Developer Portal with Docker:

- Run the following command from the `distribution/docker` directory:

   ```shell
   docker-compose up -d
   ```

## Testing the Developer Portal

Once the Developer Portal is configured and running, thorough testing is essential to ensure functionality across multiple platforms. Follow these steps:

1. Open your browser and navigate to the Developer Portal.
2. At the Home Screen, click the **Sign Up** button in the top-right corner.
3. Fill out the form to create a user.
4. Subscribe to a product of your choice.
5. Complete the checkout process.
6. You should then land on the **Dashboard** screen of the Developer Portal.

![Plans page in the Developer Portal showing API key provisioned](https://github.com/user-attachments/assets/42b8ea4e-b201-4ebc-8a41-62326718d44e "Plans page in the Developer Portal showing API key provisioned")

These steps help ensure that you can provision an API key and attribute API calls to specific users accurately.

## Verifying Functionality

After setup, verify that the newly created user has been propagated to all connected services. Check each service, such as identity, billing, and key provisioning platforms, to confirm proper integration. Refer to the documentation for your specific plugin providers for further details.