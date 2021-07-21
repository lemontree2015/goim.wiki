### RestApi支持接口如下：（持续更新）

|  接口名 | 接口路由  |
|---|---|
| 服务器在线人数  | /v1/chat/server/online/count  |
| 房间在线人数  | /v1/chat/room/userCount  |
| 用户在线状态  | /v1/user/isOnline  |
| 发送消息  | /v1/chat/message/send  |
|  踢出房间 | /v1/user/leaveChatRoom  |

> 1.服务器在线人数(/v1/chat/server/online/count)

请求方式：GET
请求参数：无
返回数据：

```
{
    "code": 200,
    "data": {
        "GIM Server[0] Service": 1,
        "GIM Server[1] Service": 0
    },
    "msg": "ok"
}
```

> 2.房间在线人数(/v1/chat/room/userCount)

请求方式：POST
请求参数：
| 参数名  | 类型  |
|---|---|
| roomId  | string  |

返回数据：

```
{
    "code": 200,
    "data": {
        "r0001": 0
    },
    "msg": "ok"
}
```

> 3.用户在线状态(/v1/user/isOnline)

请求方式：POST
请求参数：
| 参数名  | 类型  |
|---|---|
| account  | string  |

返回数据：

```
{
    "code": 200,
    "data": true,
    "msg": "ok"
}
```

> 4.发送消息(/v1/chat/message/send)

请求方式：POST
请求参数：
| 参数名  |  类型 |
|---|---|
| msgId  |  string |
| msgType  |  byte |
| content  |  string |
| roomId  |  string |
|  from |  string |
| to  | string  |
| extend  | string  |

返回数据：

```
{
    "code": 200,
    "data": {
        "MsgId": "m10002",
        "MsgType": 22,
        "Content": "消息内容",
        "RoomId": "r0001",
        "From": "test01",
        "To": "test02",
        "Extend": "nothing..."
    },
    "msg": "ok"
}
```
注：MsgType:0 - 9一对一消息，20 - 29聊天室消息 30 - 39全局广播消息(10-19预留群组消息)，发送聊天室消息From用户不在房间消息发送失败无广播消息

> 5.踢出房间(/v1/user/leaveChatRoom)

请求方式：POST
请求参数：
| 参数名  | 类型  |
|---|---|
| account  | string  |
| roomId  | string  |

返回数据：

```
{
    "code": 200,
    "msg": "ok"
}
```
注：更合理的方式在chat_room判断该操作用户是否为房主，就需要在chat_room记录该房间房主，考虑到尽可能通用，判断房主逻辑可在业务端自行判断再调用此接口，此接口在Socket消息通道屏蔽。