## Unit Testing
... it does not exist 🥺

The way we envisioned testing, however, was to have it mirror the format of our technical architecture

TODO: add ideas that we've had about testing


## Testing Pipeline
We've had a testing pipeline for most our development in Spring 2020, but we've removed it with [#164](https://github.com/calblueprint/peoplepower-web/pull/164) because the unit tests depended on some fictitious records in Airtable.

The way to set it up, however, would be to create a workflows folder in the .github folder at root. Within the workflows folder, create a file called `core.yml` that looks like:

```
name: Core workflow   # TODO: replace with name for this workflow
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v1
      - uses: borales/actions-yarn@v2.0.0
        with:
          cmd: install # will run `yarn install` command
      - uses: borales/actions-yarn@v2.0.0
        env:
          REACT_APP_AIRTABLE_API_KEY: ${{ secrets.REACT_APP_AIRTABLE_API_KEY }}
        with:
          cmd: test # will run `yarn test` command
```

The tests should live in `src/__tests__`. How you want to structure tests within that folder is completely up to your discretion, but we recommend mirroring the structure of your `src` folder. The test files should be named `{some name}.spec.js`, and they can be run locally with `yarn test. 

To put all of what was said above in a more graphical form, what we had was:

```
-- peoplepower-web
  -- .github
      -- workflows
          - core.yml
  -- src
      -- __tests__
          -- lib
              - airtable.spec.js
              - request.spec.js

```