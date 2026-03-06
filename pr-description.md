## fix(feishu): use bot user_id for mention matching instead of name

### Problem

The Feishu channel currently has no mention-based group message filtering. In group chats, the bot processes **all** messages regardless of whether it was @mentioned, which is inconsistent with other channels (Discord, Matrix) that support `group_policy: "mention"`.

More critically, if mention detection were to be added using the bot's display name, it would be unreliable — Feishu allows group admins and members to set custom aliases for bots within a group, causing name-based matching to silently break.

### Solution

1. **Added `group_policy` to `FeishuConfig`** (default: `"mention"`)
   - `"mention"`: Only respond to group messages where the bot is @mentioned (default, consistent with other channels)
   - `"open"`: Respond to all group messages

2. **Fetch bot's `open_id` at startup** via `/open-apis/bot/v3/info` API
   - The `open_id` is a stable identifier that doesn't change when the bot's nickname is customized in a group

3. **Mention detection using `open_id`** (primary) with name fallback
   - Primary: Match `mention.id.open_id` against the bot's `open_id` — reliable, immune to nickname changes
   - Fallback: Match `mention.name` against the bot's name — for backward compatibility if `open_id` fetch fails

4. **DM (direct message) behavior unchanged** — the policy only applies to `chat_type == "group"`

### How Feishu mentions work

When a user @mentions someone in Feishu, the message event includes a `mentions` array:

```json
{
  "mentions": [
    {
      "key": "@_user_1",
      "id": {
        "open_id": "ou_xxxxxxx",
        "union_id": "on_xxxxxxx",
        "user_id": "xxxxxxx"
      },
      "name": "BotName",
      "tenant_key": "xxxxxxx"
    }
  ]
}
```

This PR matches against `mention.id.open_id` instead of `mention.name`, making the detection robust against:
- Group-specific bot nickname changes
- Bot name updates in the Feishu admin console
- Locale-specific name rendering

### Testing

- Verified module imports successfully
- Config schema accepts both `"mention"` and `"open"` values
- Default behavior (`group_policy: "mention"`) requires @mention in groups
- Setting `group_policy: "open"` processes all group messages (previous behavior)
- DMs are always processed regardless of policy

### Files changed

- `nanobot/config/schema.py` — Added `group_policy` field to `FeishuConfig`
- `nanobot/channels/feishu.py` — Added bot info fetching, mention detection, and group policy filtering
