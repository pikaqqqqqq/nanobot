## feat(feishu): add group response policy configuration

### Problem

Currently, the Feishu channel responds to **all** messages in group chats, which can be noisy and disruptive. There is no way to configure when the bot should respond in group conversations.

### Solution

Add a configurable `group_policy` for the Feishu channel that controls when the bot responds to group messages. Private (P2P) chats are unaffected and always receive responses.

#### Three modes supported:

| Policy | Behavior |
|--------|----------|
| `mention_only` (default) | Only respond when the bot is @mentioned |
| `all` | Respond to every message in the group |
| `allowlist` | Only respond to messages from specific users |

### Configuration

```yaml
feishu:
  app_id: "cli_xxx"
  app_secret: "xxx"
  group_policy: mention_only    # mention_only | all | allowlist
  group_allowlist: []            # list of user open_ids (for allowlist mode)
```

### Implementation Details

- **`FeishuConfig`** (`nanobot/config/schema.py`): Added `group_policy` (str, default `"mention_only"`) and `group_allowlist` (list[str]) fields.
- **`FeishuChannel`** (`nanobot/channels/feishu.py`):
  - Added `_fetch_bot_open_id()`: Fetches the bot's own `open_id` at startup via the Bot Info API, used for mention detection.
  - Added `_should_respond_in_group()`: Evaluates whether a group message should be processed based on the configured policy.
  - Updated `_on_message()`: Group messages are checked against the policy before processing. Messages that don't match the policy are silently skipped (no reaction, no forwarding to the message bus).
  - The policy check runs **before** the reaction emoji is added, so ignored messages don't get a thumbs-up.

### Backward Compatibility

- The default policy is `mention_only`, which is a safer default than the previous behavior (`all`).
- Users who want the old behavior can set `group_policy: all`.
- No changes to private chat behavior.
