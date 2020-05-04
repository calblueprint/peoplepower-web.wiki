## Overview
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/bc6afec8-5d0f-4e2c-bd75-315e123aa0b2/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200503%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200503T004858Z&X-Amz-Expires=86400&X-Amz-Signature=446dd864056b24ca5bcc7ded5d630d325d5978bef88fe79f6e56275edadd1db4&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

At a high level, the project consists of a web-client (peoplepower-web) that talks to a node server (peoplepower-node). 

## Interaction
The node server (peoplepower-node) interfaces with Airtable mostly through Airlock (which can be taught of as a part of the node server) but also sometimes directly for a few specific use cases. 

The web client (peoplepower-web) interacts with the node server for all interactions with Airtable. This is either done explicitly (by hitting an endpoint starting with the server's URL explicitly), or through the Airlock API, which nevertheless goes through the server (as Airlock is part of the server).

The sections below will talk more about the technical architecture of both the web client and server.

## peoplepower-web
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/1a07742b-6596-46af-a9dc-3bd6064122b4/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200503%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200503T233440Z&X-Amz-Expires=86400&X-Amz-Signature=a5ab3f3321894a51558e46e61cd144d1e0e264d635dea18fd6d47ac8ab418eaa&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

All interactions with airtable happen through function calls in the `airtable.js` file, which are airtable API function calls that make calls to Airlock under the hood (Airlock uses the same API as Airtable, and to see what  I mean, notice that the Airtable constructor is called with the string `'airlock'` as the key in `airtable.js`.

A layer on top of that is the `request.js` function calls, which are function calls to specific tables. These can be taught of as convenience wrapper functions around the `airtable.js` functions. Lastly, we have utility functions specific to different components and use cases composed of `request.js` functions in `src/lib/utils`. 

In this way, peoplepower-web follows a 'narrow waist' architecture, where each layer  of  abstraction uses a smaller set of common functions beneath it, for code reuse and modularity.

`request.js` and `airtable.js` are `generated methods` using the [airtable schema generator](https://github.com/calblueprint/peoplepower-web/wiki/Schema-Generator), which is a package written by @aivantg that generated these methods automatically based on the schema of the table. The schema generator also provides a few other files (e.g. `schema.js`) with the schema of the airtable tables.

What this means is that you should not edit the `request.js` and `airtable.js` files directly, because these changes would be overwritten when the schema generator is run. In fact, you should not be/need to modify these 
file at all, as these are auto-generated based on your table and should contain everything you need.

###  Current Impementation
In an ideal world, no function outside of `request.js` should call `airtable.js` functions, and no functions outside of util functions should call `request.js` functions. For the most part this is true, but we do violate these conventions here and there. I wanted to explicitly note this down in the documentation, but by and large this is the architectural design we followed.

### The rest of the web-app
The screens that are shown sits on top of this architecture, and the frontend logic basically displays the data returned by the utility functions. In other words, most of the business logic lives in utility  functions, and components only deal with frontend logic + display.

Again, in an ideal world, this abstraction barrier would be 100% adhered to, but we do violate this rule sometimes. By and large (again), this is the architectural design we have tried to follow.

- For a more detailed description of what the rest of the project looks like, see [project structure](https://github.com/calblueprint/peoplepower-web/wiki/Project-Structure).

- For more details about the technical architecture of specific components, see [our feature-specific documentation](https://github.com/calblueprint/peoplepower-web/wiki/Features)

## peoplepower-node

TODO: @aivantg
For more information about the bill generation part of the node server, see [Bill Generation](https://github.com/calblueprint/peoplepower-web/wiki/Bill-Generation)