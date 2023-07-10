# Using Node Package Manager
```
yarn add @foxify.trade/options-sdk
```
```
npm i @foxify.trade/options-sdk
```
# Build from source
1. Install dependencies
   ```
   yarn
   ```
1. Generate API code from OpenApi
   ```
   yarn generate-api
   ```
1. Build
   ```
   yarn build
   ```
1. Use (in code you need)
   ```
   import { OptionsSdk } from '<path>/options-sdk/dist/index'
   ```