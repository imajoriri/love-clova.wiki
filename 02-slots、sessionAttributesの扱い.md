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
