# SigmaOS-adium

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This repository is currently a minimal no_std component identity scaffold. Its library exposes a Component named SigmaOS-adium.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-adium

## API surface

- struct `ChatContact`
- struct `ChatMessage`
- struct `Attachment`
- struct `ChatConversation`
- struct `ChatAccount`
- struct `InstantMessagingService`
- struct `IMStatistics`
- struct `IMExport`
- enum `ChatProtocol`
- enum `ContactStatus`
- enum `MessageType`
- enum `MessageStatus`
- enum `ConversationType`
- fn `add_account()`
- fn `add_contact()`
- fn `block_contact()`
- fn `connect_account()`
- fn `create_conversation()`
- fn `disconnect_account()`
- fn `export_data()`
- fn `get_account()`
- fn `get_all_accounts()`
- fn `get_all_contacts()`
- fn `get_all_conversations()`
- fn `get_all_messages()`
- fn `get_contact()`
- fn `get_contact_mut()`
- fn `get_conversation()`
- fn `get_conversation_mut()`
- fn `get_message()`
- fn `get_messages_by_conversation()`
- fn `get_online_contacts()`
- fn `get_statistics()`
- fn `import_data()`
- fn `initialize()`
- fn `mark_message_delivered()`
- fn `mark_message_read()`
- fn `new()`
