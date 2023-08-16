仍在搭建中~
# Bot Function

- [Bot Function](#bot-function)
  - [Basic](#basic)
    - [`bot.on(eventName,callback)`](#botoneventnamecallback)
  - [Chat](#chat)
    - [`bot.sendGroupMsg(group_id,message,auto_escape?)`](#botsendgroupmsggroup_idmessageauto_escape)
    - [`bot.sendPrivateMsg(user_id,message,auto_escape?)`](#botsendprivatemsguser_idmessageauto_escape)
    - [`bot.reply(data,message,auto_escape?)`](#botreplydatamessageauto_escape)
    - [`bot.deleteMsg(message_id)`](#botdeletemsgmessage_id)
  - [Get](#get)
  - [Set](#set)

## Basic
### `bot.on(eventName,callback)`
监听事件。
|Name|Description|type|Example|
|----|----|----|----|
|eventName|事件名|String|"message":消息事件<br>"notice":通知事件<br>"request":请求事件|
|callback|回调函数|Function|`(data)=>{/*do something*/}`|
```js
bot.on("message",(data)=>{
    //do something...
});
```

## Chat
### `bot.sendGroupMsg(group_id,message,auto_escape?)`
发送群消息。
|Name|Description|type|Default|
|----|----|----|----|
|group_id|群号|Number|
|message|发送的消息|String|
|auto_escape|是否以纯文本发送(不解析CQ码)|Boolean|false|

```js
bot.sendGroupMsg(123456789, "hello world!");
```
该方法将异步返回一个`data`，包含所发送消息的`message_id`。
```js
bot.sendGroupMsg(123456789, "hello world!").then(data => {
    let message_id = data.message_id;
    //do something...
});
```
---
### `bot.sendPrivateMsg(user_id,message,auto_escape?)`
发送私聊消息。
|Name|Description|type|Default|
|----|----|----|----|
|user_id|用户qq号|Number|
|message|发送的消息|String|
|auto_escape|是否以纯文本发送(不解析CQ码)|Boolean|false|

```js
bot.sendPrivateMsg(123456789, "hello world!");
```
该方法将异步返回一个`data`，包含所发送消息的`message_id`。
```js
bot.sendPrivateMsg(123456789, "hello world!").then(data => {
    let message_id = data.message_id;
    //do something...
});
```
---
### `bot.reply(data,message,auto_escape?)`
监听message事件时，使用该方法可以直接对接收到消息的所在群/用户进行回复。
|Name|Description|type|Default|
|----|----|----|----|
|data|监听的数据|Number|
|message|发送的消息|String|
|auto_escape|是否以纯文本发送(不解析CQ码)|Boolean|false|

```js
bot.on("message",(data)=>{
    bot.reply(data,"hello world!");
});
```
该方法将异步返回一个`data`，包含所发送消息的`message_id`。
```js
bot.on("message",(data)=>{
    bot.reply(data,"hello world!").then(data => {
        let message_id = data.message_id;
        //do something...
    });
});
```
---
### `bot.deleteMsg(message_id)`
撤回已发送的消息。
|Name|Description|type|
|----|----|----|
|message_id|所需撤回消息的`message_id`|Number|
```js
bot.deleteMsg(message_id);
```
---

## Get

## Set