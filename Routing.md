Routing is the term we use to describe what components should be displayed at different URL paths `/dashboard`, `/settings`, etc. The routing in our app is largely handled by a package called [`react-router`](https://github.com/ReactTraining/react-router) which lets us easily map the routes in our app to components. We have, however, built a few components on top of React Router to help us manage authentication and loading. 

Below we list the main components that control routing in our app. 

## `App.js` 

App.js is one of the highest level components in our app, Its main purpose is to describe the routes. 

**`Render`**
The render function describes a route for every page of our app. It utilizes some helper components (described below) like `AuthenticatedRoute` and `PPRoute`, but the props are self-explanatory: 
```
 <AuthenticatedRoute
              credential={Credentials.GENERAL} // General only
              path="/investment"
              component={Investment}
            />
 ```
The following route will tell the app to display the `Investment` component when a user visits peoplepower.com/investment, but only if that user is a General Owner. 

**`ConnectedRouter`** 
We use a ConnectedRouter instead of a regular Router so that our routing information is synced with Redux, should we need to access route information (like what page the user is on) on a screen that is not managed by the router. This functions identically to the normal Router component as described in the react-router docs. 

**`getHomeComponent`**
The only route that is not straight forward is the root route (peoplepower.com/). It depends on whether the user is logged in and what type of user they are. This function checks their credentials and decides which component to display. 

## `PPRoute.js`

PPRoute is a super lightweight wrapper component for the basic Route component. It reads data from redux to make sure that the component is only displayed when the app is not loading data. This component was created so that each component does not individually have to worry about whether the data is ready yet. 

## `AuthenticatedRoute.js`

The AuthenticatedRoute component ensures that the user has the correct credentials to view a page, if they do not, it redirects them to the home page. It takes 2 unique props: `credential` and `onboarding`. All other props are passed on to the route component. It also pulls the owner prop from Redux. 

**`credential` prop**
The credential prop takes in a credential value (exported from `credentials.js`). If a credential is passed in, then the route will only be allowed if the user has that credential. 

**`onboarding` prop**
The onboarding prop is a special version of the credential prop. It's a boolean value that only allows a user to access a page if they are currently onboarding. 

If neither of these props are provided, the route defaults to only allowing users that are signed in. 
