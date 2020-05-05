![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/cff98282-9d32-423a-aabf-53b1b4f56b7b/Frame_3.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200504%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200504T044758Z&X-Amz-Expires=86400&X-Amz-Signature=69efbf954089fcfa96ca01b8bef9bfe6d9c956ce6ae60c63e95000e36017c4aa&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Frame_3.png%22)

_Last updated: May 4, 2020_

- For a summary of completed/incompleted features as of May 4, 2020, see [Product Roadmap (Summary)](https://github.com/calblueprint/peoplepower-web/wiki/Product-Roadmap-(Summary)).
- For a list of great starting points for development, see [Starting Points](https://github.com/calblueprint/peoplepower-web/wiki/Starting-points-(development))
- [Acknowledgements/Knowledge Owners](https://github.com/calblueprint/peoplepower-web/wiki/Acknowledgements)
## Quickstart
- For peoplepower-web, see the README [here](https://github.com/calblueprint/peoplepower-web)
- For peoplepower-node, see the README [here](https://github.com/calblueprint/peoplepower-node)

## Pending Documentation
- [Charts](https://github.com/calblueprint/peoplepower-web/wiki/Charts)
- [Technical Architecture: peoplepower-node](https://github.com/calblueprint/peoplepower-web/wiki/Technical-Architecture)
- [Schema Generator](https://github.com/calblueprint/peoplepower-web/wiki/Airtable-Schema-Generator)
- [Airlock - Genenrating a Public/Private key pair](https://github.com/calblueprint/peoplepower-web/wiki/Airlock)
- [Redux](https://github.com/calblueprint/peoplepower-web/wiki/Redux)
- [Routing](https://github.com/calblueprint/peoplepower-web/wiki/Routing)
- [Testing - peoplepower-node](https://github.com/calblueprint/peoplepower-web/wiki/Testing)
- [Starting points for development - Divesting](https://github.com/calblueprint/peoplepower-web/wiki/Starting-points-(Development))
- [Bill Generation - configuring the job scheduler](https://github.com/calblueprint/peoplepower-web/wiki/Bill-Generation)
- [Performing Common Tasks](https://github.com/calblueprint/peoplepower-web/wiki/Performing-Common-Tasks)

## Branches
- `master`: complete version of the web-app
- `pp-web-base`: basic version of the web-app (does not use Airlock) - note that the same credentials (username, password) that would work for `master` would not work here, as this version of the web-app expects unhashed passwords

## Engineering Documentation
- [Troubleshooting](https://github.com/calblueprint/peoplepower-web/wiki/Troubleshooting)
- [Documentation on Features](https://github.com/calblueprint/peoplepower-web/wiki/Features)    // Feature-specific Documentation broken down by Feature
- [Project Structure](https://github.com/calblueprint/peoplepower-web/wiki/Project-Structure)
- Dependencies Documentation (see 2 sections below)
- [Bill Generation](https://github.com/calblueprint/peoplepower-web/wiki/Bill-Generation)
- [Technical Architecture](https://github.com/calblueprint/peoplepower-web/wiki/Technical-Architecture) of peoplepower-web and peoplepower-node
- [Routing](https://github.com/calblueprint/peoplepower-web/wiki/Routing)
- [Charts](https://github.com/calblueprint/peoplepower-web/wiki/Charts)
- [Testing](https://github.com/calblueprint/peoplepower-web/wiki/Testing)

## Design Documentation
_These are external links to Notion pages_
- [Figma Guide](https://www.notion.so/Figma-Documentation-f062543f297746ea94a6c11f7cc08763)
- [Files (Figma)](https://www.figma.com/file/jPJ59YeB2EXNMpjPHKtm5B/People-Power-Solar-Cooperative)
- [User Testing Feedback (we couldn't get to)](https://www.notion.so/Unaddressed-User-Testing-Feedback-bce13f1bbe7e45489f1d67a711ad2d27)
- [Design status breakdown by Screen](https://www.notion.so/Handoff-Checklist-0c064876ff2a496ba38ed8476ad4a9a5)

## Dependencies
1. The 'Air Suite'
   - [Airtable](https://github.com/calblueprint/peoplepower-web/wiki/Airtable)
   - [Airlock](https://github.com/calblueprint/peoplepower-web/wiki/Airlock)
   - [Airtable Schema Generator](https://github.com/calblueprint/peoplepower-web/wiki/Airtable-Schema-Generator)
2. [Paypal](https://github.com/calblueprint/peoplepower-web/wiki/Paypal)
3. [HighCharts](https://github.com/calblueprint/peoplepower-web/wiki/Charts)
4. [Redux](https://github.com/calblueprint/peoplepower-web/wiki/Redux)

## Notes
- Project News is referred to as Community in the codebase. So the Project News screen is the `Community.js` component, the css for that is `community.css` etc.
- The Owner table is poorly and confusingly named. See the tooltip on the Airtable base for more information.
- The app only works on Chrome for now because of an Airlock issue
- The CSS naming conventions is not the best right now, and there might be some intentional or unintentional style collision.
- `pp-web-base` is intended to be a mirror of `master`, identical in every way (and functional) except without Airlock. This has been mostly true, but there have been a couple of missing commits here and there. note that the same credentials (username, password) that would work for `master` would not work here, as this version of the web-app expects unhashed passwords


## Useful skills for someone to continue development
Required:
- Familiar with JavaScript
- Familiar with React

Bonus:
- Familiar with Redux (not necessary, as we are using a lot of the Redux APIs)
- Familiar with Airtable (not required, as our documentation aims to cover most of our use cases)
