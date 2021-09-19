## Introduction
This is a guide to setup the foundation for a progressive web application. For now, it is based on boilerplate generated using [ngX-Rocket](https://ngx-rocket.github.io/).

![Angular ngX-Rocket](https://cdn-images-1.medium.com/fit/t/1600/480/1*QgP_pACLW9I6_kniCPdHAw.jpeg)

### Why Angular?
Personally, I find the following to be the deciding factors in why I choose Angular as a framework
* Speed of development
* Opinionated and proven practices
* Great tooling
* Higher scalability than any other framework

## Tools
* CI/CD setup using [GitHub Actions](https://github.com/features/actions)
* Unit testing using [Jest](https://github.com/facebook/jest)
* E2E testing using [Puppeteer](https://github.com/puppeteer/puppeteer)
* Code linting and formatting using [ESLint](https://github.com/eslint/eslint), [Prettier](https://github.com/prettier/prettier) & [Stylelint](Stylelint)
* Commit linting using [commitlint](https://github.com/conventional-changelog/commitlint)
* Semantic versioning & changelogs using [Standard Version](https://github.com/conventional-changelog/standard-version)
* [npm scripts](https://docs.npmjs.com/cli/v7/using-npm/scripts) for convenience (package.json)
* [Optional] State management using [NgRx](https://github.com/ngrx/platform)
* [Optional] Database, backend & more using [AngularFire](https://github.com/angular/angularfire) and its integration with [NgRx](https://github.com/ngrx/platform)
* [Optional] [WebStorm](https://www.jetbrains.com/webstorm/) environment setup

## Generate App
Install [ngX-Rocket](https://ngx-rocket.github.io/)
```bash
npm install -g generator-ngx-rocket
```
Generate the app
```bash
ngx new
```
_When asked, select configuration only as per the application's needs. Try not to select extra boilerplate code that you may never use._

## Preliminary Refactoring
### Fix `jest.config.js`
_Check my PR [generator-ngx-rocket/#610](https://github.com/ngx-rocket/generator-ngx-rocket/pull/610)_
1. Install `ts-jest` as a dev dependency
```bash
npm install ts-jest --save-dev
```
2. To make sure jest auto generates module paths from `tsconfig.json`, replace the `moduleNameMapper` key in `module.exports` of `jest.config.js` with the one shown below and also add the require imports at the top of the file. Make sure the path to your `tsconfig.json` is correct.  

```typescript
// https://github.com/thymikee/jest-preset-angular#brief-explanation-of-config
const { pathsToModuleNameMapper } = require('ts-jest/utils');
// In the following statement, replace `./tsconfig` with the path to your `tsconfig` file
// which contains the path mapping (ie the `compilerOptions.paths` option):
const { compilerOptions } = require('./tsconfig');

module.exports = {
  ...
  moduleNameMapper: pathsToModuleNameMapper(compilerOptions.paths, { prefix: '<rootDir>/' }),
  ...
};
```

### Configure Prettier as an ESLint Rule
_I personally prefer this as it makes prettier issues detectable as linting errors/warnings._
1. Referring to the [recommended configuration](https://github.com/prettier/eslint-plugin-prettier#recommended-configuration) in the official readme; first, install `eslint-config-prettier` as a dev dependency
```bash
npm install --save-dev eslint-config-prettier
```
2. Then you need to add `plugin:prettier/recommended` as the last extension in your `.eslintrc`
```json
{
  "extends": ["plugin:prettier/recommended"]
}
```
3. Create a new file `.prettierrc` if not already present in the root directory and set the following rules. Make sure you set the correct extension for the CSS preprocessor (if any) for your app, if it's not `*.scss`
```json
{ 
  "singleQuote": true,
  "cursorOffset": -1,
  "trailingComma": "none",
  "overrides": [
    {
      "files": "*.scss",
      "options": {
        "singleQuote": false
      }
    },
    {
      "files": "*.component.html",
      "options": {
        "parser": "angular"
      }
    },
    {
      "files": "*.html",
      "options": {
        "parser": "html"
      }
    }
  ]
}
```
4. Remove the Prettier configuration from `package.json` (if present) as we want to use `.prettierrc` instead