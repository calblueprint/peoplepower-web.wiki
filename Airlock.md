[Airlock](https://github.com/calblueprint/airlock) is the platform solution developed by the Blueprint Integration team that acts as an intermediate server between Airtable and a web-client. Airlock was developed to handle issues of authentication and access control that Airtable does not come out-of-the-box with.

In people-power, Airlock is used as our main mode of interaction with Airtable. It is used for authentication and access control. 

## IMPORTANT: CORS
The peoplepower web-client and server MUST be hosted using the same URL suffix, or Airlock would not work because of CORS issue. This is fixed on Chrome (so hosting it on URLs with different suffixes would work on Chrome, but it would not work on Safari or a couple of other browsers).

To be more explicit, the web-client and server should be of the form {some prefix}.peoplepower.com and {some other prefix}.peoplepower.com respectively.

## Use cases elaborated
For authentication, we make use of Airlock's `base.register`, `base.login` and `base.logout` calls to handle login, sign up, and log out. Under the hood, Airlock handles authentication, hashing of passwords, and issuing of access tokens to browsers automatically for us, which is why code for these 3 things do not exist explicitly in the codebase.

Access control is used so that a user is only able to see as much data as he or she have the permission to do. This is enforced as a set of rules that we define in a file in Airlock (see the Access Resolvers section below for more information). 

## Understanding the code

There are 2 versions of the code: 
1. `master`, which comes with Airlock integrated, and
2. `pp-web-base`, which is a mirror of master without Airlock. **This version has NO access control, and stores password in plaintext, so use with caution. note that the same credentials (username, password) that would work for `master` would not work here, as this version of the web-app expects unhashed passwords and performs a  simple plaintext string comparison.

**In peoplepower-web,** most functionality relevant to Airlock can be found in `/src/lib/airlock/airlock.js`, and here is also where the login, logout and signup functions live. 


`airlock` is instantiated in `airtable.js`. At first glance, this might not look different from a vanilla airtable, and that is by design. But look closely at `Airtable.configure(...)`, and you will see that the endpoint specified is the node server (hosting Airlock), and the apiKey being used is the raw string 'airlock'. This tells us that the Airtable API calls in this web client are making calls to Airlock under the hood. The web-client does not use (and should NOT contain) an Airtable API Key.

**In peoplepower-node,** Airlock is a part of the server. it is instantiated in index.js as follows:

```
new Airlock({
  server: app,     /* the rest of our node server */
  allowedOrigins: [
    Constants.PRODUCTION_WEB_URL,
    ...Constants.DEVELOPMENT_WEB_URLS
  ],    /* a list of origins allowed to interact with Airlock. This  must be explicitly specified due to CORS */
  airtableApiKey: [apiKey],   /* Airtable API Key */ 
  airtableBaseId: Constants.BASE_ID,    /* Airtable Base */ 
  airtableUserTableName: 'Owner',    /* The table containing the users of the app */ 
  airtableUsernameColumn: 'Email',    /* The column name containing the username of the app */ 
  airtablePasswordColumn: 'Password'    /* The column name containing the password of the app */ 
});
```

## Public/Private Key Pair

In order to run Airlock, we need a public/private key pair for the server. These should only be generated once and should **_never_** be committed to git. If they are ever regenerated, all existing sessions for a user will be invalidated and all users will need to log in again. You will also need these keys locally in order to test airlock, these should be shared with developers through secure means. 

### Generating Keys

The commands below will generate a private key and a public key respectively. The contents of `jwt.key` should entirely be pasted into a `PRIVATE_KEY` env variable on the server. Similarly, `jwt.key.pub` should be pasted into the `PUBLIC_KEY` env variable. Locally, these files should be kept in the otherwise empty `config` folder. Even if this folder is empty, it must exist for Airlock to function. 

```
ssh-keygen -t rsa -b 4096 -m PEM -f jwt.key
openssl rsa -in jwt.key -pubout -outform PEM -out jwt.key.pub
```

And that's it! On the client app, the URL of the node server needs to be specified, but otherwise, this is all it takes to get Airlock up and running. We also need to write access control rules because that is not provided by default. This is the subject of the next section:

## Access Resolvers
In peoplepower-node, there is a folder called `resolvers/` with an `index.js` file. This is where the rules for access control are written.

Currently, row (record) level access control is specified in this file. Column (attribute) level access control is still under development as of May 3, 2020.

The way this works is the `index.js` file of `resolvers/` exports a map of key value pairs, where the key is the table name, and the value is either another object or a function that returns a boolean value.

The value is an object when we wan to specify different read and write permissions, in which case we would another key-value store with the key being `read`, and `write` and the value being  the function that returns a boolean value.

This 'function that returns a boolean value' that keeps being mentioned is essentially the rule that is used to evaluate whether a particular row should be return. A row (record) and the authenticated user is passed into this function, and Airlock that evaluates the record based on the authenticated user to return either true (the current authenticated user HAS permission to access this role) or not (he or she does not). Function calls to Airtable through Airlock therefore return a **filtered subset of rows**, only the filtered subset that a particular user has permission to see.


TODO: Documentation on how Airlock is used in People Power
TODO: Talk about the 2 versions of the app