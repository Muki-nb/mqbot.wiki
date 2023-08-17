仍在搭建中~
# Bot Event
- 内容请参考 [go-cqhttp](https://docs.go-cqhttp.org/event)
- 监听子事件时同样会上报父事件。
例如：同时监听`message.group`和`message`时，每当收到群消息，二者都会响应。
- 事件名遵循 `post_type.second_type.sub_type` 的命名规则。
- 该wiki**仅列出常用事件**，其他详细事件请自行通过 [go-cqhttp](https://docs.go-cqhttp.org/event) 查询。

---

- [Bot Event](#bot-event)
  - [`message`](#message)
    - [`message.group`](#messagegroup)
    - [`message.private`](#messageprivate)
  - [`notice`](#notice)
    - [`notice.friend_recall`](#noticefriend_recall)
    - [`notice.group_recall`](#noticegroup_recall)
    - [`notice.group_increase`](#noticegroup_increase)
    - [`notice.group_decrease`](#noticegroup_decrease)
    - [`notice.friend_add`](#noticefriend_add)
    - [`notice.notify.poke`](#noticenotifypoke)
  - [`request`](#request)
    - [`request.friend`](#requestfriend)
    - [`request.group`](#requestgroup)
      - [`request.group.add`](#requestgroupadd)
      - [`request.group.invite`](#requestgroupinvite)

## `message`
消息事件。
### `message.group`
群消息。
### `message.private`
私聊消息。

---

## `notice`
通知事件。
### `notice.friend_recall`
私聊撤回。

### `notice.group_recall`
群撤回。

### `notice.group_increase`
群成员增加。

### `notice.group_decrease`
群成员减少。

### `notice.friend_add`
好友添加。
**注意：是通知而非好友添加请求。** 如需处理好友添加请查看 [request.friend](#requestfriend)

### `notice.notify.poke`
戳一戳。
可根据是否存在`sender_id`或`group_id`判别**私聊**或**群聊**戳一戳。

---

## `request`

### `request.friend`
好友添加通知。
自动同意添加好友可以使用：
```js
bot.on("request.friend",data => {
    bot.setFriendAddRequest(data.flag);
});
```
### `request.group`
加群通知。
自动同意可以使用：
```js
bot.on("request.group",data => {
    bot.setGroupAddRequest(data.flag,data.sub_type);
});
```
下面分别为申请和邀请的子事件。

#### `request.group.add`
申请加群通知。
自动同意可以使用：
```js
bot.on("request.group.add",data => {
    bot.setGroupAddRequest(data.flag,"add");
});
```
自动拒绝可以使用：
```js
bot.on("request.group.add",data => {
    bot.setGroupAddRequest(data.flag,"add",false,"理由");
});
```

#### `request.group.invite`
邀请加群通知。
自动同意可以使用：
```js
bot.on("request.group.invite",data => {
    bot.setGroupAddRequest(data.flag,"invite");
});
```
自动拒绝可以使用：
```js
bot.on("request.group.invite",data => {
    bot.setGroupAddRequest(data.flag,"invite",false,"理由");
});
```
