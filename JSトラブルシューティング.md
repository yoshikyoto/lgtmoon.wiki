# ビルドでエラーがが出た

下記のエラーがでた

```sh
$ yarn run release
yarn run v1.13.0
$ npm run build && npm run deploy
npm WARN lifecycle The node binary used for scripts is /var/folders/ck/_ct6_wln2033x50wytv83jk9k99l8s/T/yarn--1561831695071-0.31788874368838793/node but npm is using /usr/local/Cellar/node/11.10.1/bin/node itself. Use the `--scripts-prepend-node-path` option to include the path for the node binary npm was executed with.

> frontend@0.1.0 build /Users/yoshiyuki_sakamoto/lgtmoon/frontend
> vue-cli-service build


⠦  Building for production...Unhandled rejection Error: original.line and original.column are not numbers -- you probably meant to omit the original mapping entirely and only map the generated position. If so, pass null for the original mapping instead of an object with empty or null values.
    at SourceMapGenerator_validateMapping [as _validateMapping] (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/source-map/lib/source-map-generator.js:276:15)
    at SourceMapGenerator_addMapping [as addMapping] (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/source-map/lib/source-map-generator.js:110:12)
    at /Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/source-map/lib/source-map-generator.js:72:17
    at Array.forEach (<anonymous>)
    at BasicSourceMapConsumer.SourceMapConsumer_eachMapping [as eachMapping] (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/source-map/lib/source-map-consumer.js:157:14)
    at Function.SourceMapGenerator_fromSourceMap [as fromSourceMap] (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/source-map/lib/source-map-generator.js:48:24)
    at SourceMapSource.node (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/webpack-sources/lib/SourceMapSource.js:32:35)
    at SourceMapSource.proto.sourceAndMap (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/webpack-sources/lib/SourceAndMapMixin.js:30:18)
    at getTaskForFile (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/webpack/lib/SourceMapDevToolPlugin.js:37:30)
    at files.forEach (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/webpack/lib/SourceMapDevToolPlugin.js:136:20)
    at Array.forEach (<anonymous>)
    at compilation.hooks.afterOptimizeChunkAssets.tap (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/webpack/lib/SourceMapDevToolPlugin.js:130:12)
    at SyncHook.eval [as call] (eval at create (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/tapable/lib/HookCodeFactory.js:19:10), <anonymous>:7:1)
    at SyncHook.lazyCompileHook (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/tapable/lib/Hook.js:154:20)
    at hooks.optimizeChunkAssets.callAsync.err (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/webpack/lib/Compilation.js:1313:42)
    at _err0 (eval at create (/Users/yoshiyuki_sakamoto/lgtmoon/frontend/node_modules/tapable/lib/HookCodeFactory.js:33:10), <anonymous>:11:1)
```
