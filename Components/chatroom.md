# SigmaOS-chatroom

**Engine:** `chat_server`  
**Category:** Network  
**Language:** shell

LAN chat server & client

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-chatroom

## API surface

- enum `ChatError`
- enum `PresenceStatus`
- struct `ChatUser`
- fn `new()`
- enum `MessagePayload`
- struct `ChatMessage`
- fn `text()`
- struct `ChatRoom`
- fn `join()`
- fn `leave()`
- fn `post_message()`
- fn `history()`
- fn `save_to()`
- fn `load_from()`
