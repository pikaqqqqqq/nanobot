## feat(feishu): add topic-aware reply for thread groups

### Problem

Feishu supports **topic groups** (话题群) where each topic is an independent thread rooted at a specific message. Currently, nanobot's Feishu channel does not extract or propagate the `root_id` from incoming messages, so replies are sent to the main chat instead of the correct topic thread. This causes replies to appear misplaced.

### Solution

This PR makes the Feishu channel topic-aware with three changes:

1. **Extract `root_id` on receive** — When a message arrives from a topic thread, the Feishu event carries a `root_id` field (the root message ID of that thread). We now extract it and include it in the message metadata.

2. **Reply within the thread on send** — When sending a response, if the inbound message had a `root_id`, we use the Feishu Reply Message API (`POST /im/v1/messages/{message_id}/reply`) instead of the Create Message API. This ensures the reply appears inside the correct topic thread.

3. **Thread-scoped sessions** — Messages from the same topic thread now share a session key (`feishu:{chat_id}:{root_id}`), so conversations in different topics maintain separate context and don't interfere with each other.

### Changes

- `nanobot/channels/feishu.py`:
  - Added `_reply_message_sync()` method that uses the lark-oapi SDK's `ReplyMessageRequest` to reply to a specific message
  - Modified `_on_message()` to extract `root_id` from the message event and pass it through metadata; also sets a thread-scoped `session_key` for topic groups
  - Modified `send()` to check for `root_id` in metadata and route through the reply API when present, using a helper `_send_or_reply()` closure for all message types (text, image, file, interactive cards)

### Compatibility

- **Non-topic groups**: No behavior change. When `root_id` is absent (regular groups or DMs), messages are sent via the existing Create Message API as before.
- **No schema changes**: The `root_id` flows through the existing `metadata` dict on `InboundMessage`/`OutboundMessage`, requiring no changes to the event dataclasses or other channels.
