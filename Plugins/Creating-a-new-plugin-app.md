## Creating a new plugin app

The first step in creating a new plugin for the DAaaS frontend is to create a new Git repository. You will also need the same tooling as for the parent app specified [here](https://github.com/ral-facilities/daaas-frontend/wiki/Setting-up-a-dev-environment#required-tools)

Once you have this then you can run `create react app` to make a new app and push to you new repo.

To make a new react app with Typescript support run:
```
npx create-react-app my-app --typescript
```

## Modifying the app to be a plugin

TODO

## Adding static code analysis
Plugins should use Prettier and ESLint as their static code analysis tools - this provides a standard without having to debate code styles and rules. They can also be enabled as a pre-commit hook that should fix most of the issues automatically.

TODO: harmonise these instructions and try it out (also specify the eslint config here)
```
npm install eslint@5.12.0
npm install --save-dev eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
npm install --save-dev eslint eslint-config-airbnb eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-react
npm install tslint-config-airbnb --save-dev
```
Add `.eslintrc.js` file
```
npm install --save-dev prettier eslint-plugin-prettier eslint-config-prettier
```


