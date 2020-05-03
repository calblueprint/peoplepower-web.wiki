![Diagram](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/120fe36d-a0ac-4941-be2e-f66fc5457fa3/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200503%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200503T003605Z&X-Amz-Expires=86400&X-Amz-Signature=e10101d8b598704c81cb27901fafc77b728207374a122087b1061d794908f0d7&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

Bill generation is a process that lives in the backend of our web app that generates bills for subscribers. It runs on a node server hosted on Heroku. It is made up of three main steps: Bill Creation, PDF Generation, and Approval

## Bill Creation

The bill creation step is initiated by a super admin from the super admin dashboard. The super admin will see a button for each solar project that exists, clicking the button will send a request with the ID of the solar project to the backend, which will start generating bills for all subscribers under that solar project. 

After that the following happens in order for each subscriber within the solar project: 
### 1. Get Latest PG&E Bill

Every Subscriber user has a Utility API Meter ID associated with their account. The server uses this and pulls the latest PG&E bill from the Utility API. 

Endpoint Docs: https://utilityapi.com/docs/api/bills/list
URL Format: `https://utilityapi.com/api/v2/bills?meters=${meterId}&limit=1&order=latest_first`;

It then uses this bill to calculate the following values:
- Start and End Date
- Net PGE Usage
- EBCE Rebate
- PG&E Charges
- EBCE Charges
- Would Be Costs


**Possible Error Cases**: 
- The server compares the start and end date against the previous bill for this subscriber. If they line up, the process aborts smoothly and sends the admin an email
- If the structure of the bills returned by Utility API changes, this process will fail

### 2. Get Enphase Data for Billing Period

Next, the server queries the Enphase API for the production data produced by the solar system over the time frame of the subscriber's bill. 

Endpoint Docs: `https://developer.enphase.com/docs#api-systems`
URL Format: `https://api.enphaseenergy.com/api/v2/systems/${systemId}/energy_lifetime?${queryParameters}`
Query Parameters for the URL include: Enphase API Key, Enphase User ID, Production Type (all), Start Date, and End Date

The information it gets back is for the _entire_ project group. It then uses a special resolver function to convert the object it receives from the API to an array of KwH data points for _just_ the current subscriber. These resolver functions are hardcoded into the server and need to be updated whenever there is a new subscriber.

Once the server knows day-to-day production values for the subscriber, it saves them into two variables: a string with the day-to-day values separated by commas (used for generating the chart on page 1 of the bill), and an integer summing up the total for the month (used for calculating charges).
 
**Possible Error Cases:**
- If there isn't a resolver for a subscriber, the server will abort bill generation and send the admin an email
- If the date range is empty or does not have enough data, the server will also abort bill generation

### 3. Calculating Bill Charges

Finally, the server downloads the subscriber's rate schedule and computes three key values for the bill: 

**Estimated Rebate:** `-1 * Net PGE Usage * Rebate Rate`
**Current Charges:** `Total System Production * People Power Rate`
**Amount Due:** `Current Charges + Previous Bill Balance - Estimated Rebate`

Then it creates the bill on airtable and kicks off the PDF Generation process
