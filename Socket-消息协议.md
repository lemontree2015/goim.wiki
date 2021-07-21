## 每条消息包含消息头跟消息体两部分，消息头固定12字节，消息体为各字段值转成二进制流后按顺序写入
![image](http://img1.sscmgroup.com/avatar/17067.png)

** 消息头 **

|  字段名 | 类型  |
|---|---|
| MagicWord  | int(固定值：2147483647)  |
| Version  |  shot |
|  Command |  shot |
| PayloadLength  |  int（消息体字节长度） |

** 消息体 **

| 消息类型  | 请求  | 返回  | 通知  |
|---|---|---|---|
| 用户认证  | AuthRequest  |  AuthResponse | KickOffNotify  |
|  心跳 |  PingRequest | PingResponse  |  无 |
|  进入房间 |  EnterChatRoomRequest | EnterChatRoomResponse  | EnterChatRoomNotify  |
|  房间心跳（可选） |  PingChatRoomRequest | PingChatRoomResponse  |无  |
|  离开房间 |  无 | 无  | EnterChatRoomNotify  |
|  发送消息 |  MessageRequest | MessageResponse  | MessageNotify  |

>  **1.用户认证** 

AuthRequest
|字段名   | 类型     |
|--------|---------|
|Account |string   |
| Token  | string  |
| Timestamp(系统时间：秒)  |  long |
| CustomVersion  |  string |


写入顺序
|  Account | Token  |Timestamp   | CustomVersion  |
|---|---|---|---|


认证结果AuthResponse
| 字段名  | 类型  |
|---|---|
|  Code |  byte |
|  Account |  string |

读取顺序
|  Code |  Account |
|---|---|

多点登陆踢除广播KickOffNotify
|  字段名 | 类型  |
|---|---|
|  Code |  byte |

踢人广播Code值5

> 2.心跳

PingRequest
|  字段名 | 类型  |
|---|---|

PingResponse
| 字段名  | 类型  |
|---|---|
| Code  |  byte |


> 3.进入房间

EnterChatRoomRequest
| 字段名  | 类型  |
|---|---|
| RoomId  |  string |

EnterChatRoomResponse
| 字段名  | 类型  |
|---|---|
| Code  |  byte |
| Users  |  array(ChatUser) |

ChatUser
| 字段名  | 类型  |
|---|---|
| Account  |  string |

> 4.房间心跳

PingChatRoomRequest
|  字段名 | 类型  |
|---|---|
|  RoomId | string  |

PingChatRoomResponse
| 字段名  | 类型  |
|---|---|
| Code  | byte  |

> 5.离开房间

LeaveChatRoomNotify
| 字段名  | 类型  |
|---|---|
| ChatRoomId  | string  |
|  Account | string  |

(chat_room服务器支持配制（service.user.gc.timeout）用户多长时间未活跃踢出房间，增加GC时长或发送房间心跳包PingChatRoomRequest均可为用户在房间保活)


> 6.发送消息

MessageRequest
| 字段名  |  类型 |
|---|---|
| MsgId  |  string |
| MsgType  |  byte |
| Content  |  string |
| RoomId  |  string |
|  From |  string |
| To  | string  |
| Extend  | string  |

Socket方式
将消息体字段值转成字节流，发送至socket通道，写入顺序，该请求方式From自动转成socket通道用户
| MsgId  | MsgType  |  Content | RoomId  | From  | To  |  Extend |
|---|---|---|---|---|---|---|


MessageResponse
| 字段名  | 类型  |
|---|---|
| Code  |  byte |
|  MsgId | string  |
|  MsgType | byte  |
|  Content | string  |

MessageNotify
| 字段名  | 类型  |
|---|---|
| MsgId  | string  |
|  MsgType |  byte |
| Content  |  string |
|  RoomId | string  |
|  From |  string |
|  To |  string |
| SendTime(服务器接收消息请求时间戳:秒)  | long  |
| SendTimeAck(服务器处理消息时间戳:秒)  | long  |
| Extend  |  string |

MsgType:0 - 9一对一消息，20 - 29聊天室消息 30 - 39全局广播消息(10-19预留群组消息)，发送聊天室消息From用户不在房间消息发送失败

注：消息体协议中字段为非基础类型，写入字节流时，前两位写入shot值，代表该字段值字节流长度，参考java_client中协议解析部分