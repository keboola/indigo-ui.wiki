In `indigo-ui` run `yarn build-lib`.

Then select one of the options bellow.

## Option 1 (preferred)

Use [`yarn link`](https://yarnpkg.com/lang/en/docs/cli/link/).

Steps:

1. (indigo-ui) `yarn link`
2. (indigo-ui) `cd ../kbc-ui` (alter this path if you need)
3. (kbc-ui) `yarn link "@keboola/indigo-ui"`

## Option 2

This is similar to Optioon 1, but without symlinks. 

1. (kbc-ui) `yarn remove @keboola/indigo-ui` (this should remove version from npm)
2. (kbc-ui) `yarn add file://../indigo-ui` (alter this path if you need)

to make step 2. faster you can completely remove `node_modules` in `indigo-ui`
