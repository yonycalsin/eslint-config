# eslint-config-react

## Installation

```bash
# Using npm
npm install --save org/eslint-config-typescript org/eslint-config-react

# Using yarn
yarn add org/eslint-config-typescript org/eslint-config-react
```

## Usage

> eslintrc.js

```jsonc
{
  "root": true,
  "extends": ["org/typescript", "org/react"],
  "parserOptions": {
    "project": "./tsconfig.json",
  },
}
```
