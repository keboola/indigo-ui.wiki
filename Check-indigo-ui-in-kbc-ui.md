
## Option 1

The process is much simpler now. You only need to build indigo-ui library.

- in `indigo-ui` run `yarn build-lib`

After this everything is prepared (same process applies for publishing to npm).

1. in `kbc-ui` run `yarn remove @keboola/indigo-ui` (this should remove version from npm)
2. in `kbc-ui` run `yarn add file://../indigo-ui` (alter this path if you need)

to make step 2. faster you can completely remove `node_modules` in `indigo-ui`

## Option 2

Use [`yarn link`](https://yarnpkg.com/lang/en/docs/cli/link/).
