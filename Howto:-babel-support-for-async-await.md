1. `$ npm install -D babel-plugin-transform-runtime`

2. In `.babelrc` or `brunch-config.js`'s `babel` part, add the runtime plugin: 
```
{
  "plugins": [
    ["transform-runtime", {
      "polyfill": false,
      "regenerator": true
    }]
  ]
}
```