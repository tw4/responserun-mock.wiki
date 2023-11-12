# installation

```
npm install --save-dev responserun-mock
```

## example

```javascript
const { createMaleFirstName, Locale } = require('responserun-mock');

const turkishMaleName = createMaleFirstName(Locale.tr);

console.log(`Random Turkish Male Name: ${turkishMaleName}`);
```
