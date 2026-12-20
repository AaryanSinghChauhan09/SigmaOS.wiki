# SigmaOS-adium

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

Provides instant messaging functionality including chat protocols, contact management, message history, and multi-protocol support.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-adium

## API surface

- enum `ChatProtocol`
- enum `ContactStatus`
- enum `MessageType`
- enum `MessageStatus`
- struct `ChatContact`
- struct `ChatMessage`
- struct `Attachment`
- struct `ChatConversation`
- enum `ConversationType`
- struct `ChatAccount`
- struct `InstantMessagingService`
- struct `IMStatistics`
- fn `new()`
- fn `initialize()`
- fn `add_account()`
- fn `remove_account()`
- fn `get_account()`
- fn `get_all_accounts()`
- fn `connect_account()`
- fn `disconnect_account()`
- fn `add_contact()`
- fn `remove_contact()`
- fn `get_contact()`
- fn `get_contact_mut()`
- fn `get_all_contacts()`
- fn `get_online_contacts()`
- fn `update_contact_status()`
- fn `block_contact()`
- fn `unblock_contact()`
- fn `create_conversation()`
- fn `get_conversation()`
- fn `get_conversation_mut()`
- fn `get_all_conversations()`
- fn `send_message()`
- fn `get_message()`
- fn `get_all_messages()`
- fn `get_messages_by_conversation()`
- fn `mark_message_read()`
- fn `mark_message_delivered()`
- fn `search_contacts()`
