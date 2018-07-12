# slots

```js
var value = handlerInput.requestEnvelope.request.intent.slots.key.value;
// or
var slots = handlerInput.requestEnvelope.getSlot();
var value = slots.key;
```

# sessionAttributes

## 取得

```js
var attributes = handlerInput.sessionAttributeManager.getSessionAttributes();
console.log(attributes);
// 例
// {
//   key: "value"
// }
```

## 保存

```js
var attributes = {
  key: "value"
}
handlerInput.sessionAttributeManager.setSessionAttributes(attributes);
```

# dynamoDB

## 設定

lambdaハンドラにて、指定するテーブル名を指定する。
保存、または取得に使用するキーはuserIdを使用。

```js
exports.handler = clova.extensionBuilders.addRequestHandlers(
  LaunchRequestHandler,
  GuideIntentHandler,
  sampleIntentHandler)  
  .setDynamoTableName("tableName") // テーブル名を指定
  .lambda();
```

# 取得

```js
var dynamo = await handlerInput.dynamoManager.getDynamoAttributes(); // 取得
console.log(dynamo);
// 例
// {
//   key: "value"
// }
```

# 保存

```js
var dynamo = {
  key: "value"
}

handlerInput.dynamoManager.setDynamoAttributes(dynamo); // 値をセット
await handlerInput.dynamoManager.saveDynamoAttributes(); // dynamoに保存
```
