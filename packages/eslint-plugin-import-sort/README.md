# eslint-plugin-import-sort


## Installation

```bash
# Using npm
npm install --save org/eslint-plugin-import-sort@latest

# Using yarn
yarn add org/eslint-plugin-import-sort@latest
```

## Usage

> eslintrc.js

Extending configs

```jsonc
// for react
{
    extends: ['plugin:org/import-sort/react']
}

// for node
{
    extends: ['plugin:org/import-sort/node']
}
```

Using rules

```js
module.exports = {
  plugins: ['org/import-sort'],
  rules: {
    'org/import-sort/typescript-react-imports': 'error',
    'org/import-sort/typescript-react-exports': 'error',
  },
}
```

you can also send the custom modules

```ts
'org/import-sort/typescript-react-imports': ['error', { modules: ["analytics", "screens", "utils] }],
```
