# Changelog

Notable changes to the hosted Planoly MCP server (`https://mcp.planoly.com/mcp`) and this documentation.

## 2026-12-10

- Media tools: until Planoly opens credits, every step quotes at 0 credits and the paid steps count against the workspace's monthly AI edits (10 on the free plan, 75 on a paid one). An ask past the month returns `STEP_NOT_SUPPORTED`. Once credits open, a video's price comes off the balance when it starts and comes back if it fails.
- `edit_media`: `extend` also takes 5:4, 4:3, and 3:2.
- `create_post` keeps every media item on every target. `unpublishedMedia` says what a network leaves out (a Pin posts one item), and `reminderReason` says why a format was saved as a reminder. `create_post_groups_from_media_library_items` reports the same in each draft's `unpublished` and `reminders`.
- Scheduling refuses a post with nothing its network can publish, such as a YouTube post holding only photos.
- `search_instagram_locations` needs an Instagram account connected through its Facebook Page; `search_instagram_products` needs one that granted the catalog permissions.

## 2026-12-08

- 15 new tools — 67 in total. See [docs/tools.md](./docs/tools.md).
  - **Campaigns:** `list_campaigns`, `create_campaign`, `update_campaign`, `delete_campaign`, `set_post_groups_campaign`.
  - **Planner ↔ media library:** `create_post_groups_from_media_library_items`, `move_post_groups_to_media_library`, `move_media_library_items`.
  - **Edit & make media** (paid in credits, quoted first): `edit_media`, `make_video`, `make_reel`, `list_formats`, `make_format`.
  - **Analytics:** `get_facebook_analytics`, `list_facebook_posts`.
- `create_post` takes a `campaignId`; `list_post_groups` filters by `campaignId` and returns each group's campaign.
- Inbox: conversations, search, and replies now cover Facebook Pages (comments and Messenger) and TikTok (comments only), alongside Instagram. Conversations report their `network`.
- Deletes (posts, library items, campaigns, inbox labels, automations) ask the user to confirm in clients that support MCP elicitation.

## 2026-11-01

- 29 new tools — 52 in total. See [docs/tools.md](./docs/tools.md).
  - **Help:** `search_help`, `get_help_article`.
  - **Workspaces & billing:** `list_workspace_members`, `get_account_billing`.
  - **Channels:** `list_pinterest_boards`.
  - **Posts:** `search_instagram_audio` for reel sounds.
  - **Analytics:** `get_tiktok_analytics`, `get_linkedin_analytics`, `get_pinterest_analytics`.
  - **Brand voice:** `get_brand_voice`, `request_brand_voice_build`, `save_brand_voice`, `forget_brand_voice`.
  - **Inbox:** `list_inbox_conversations`, `search_inbox_conversations`, `get_inbox_conversation`, `send_inbox_reply`, `update_inbox_conversation`, `list_saved_replies`, `list_inbox_labels`, `create_inbox_label`, `update_inbox_label`, `delete_inbox_label`.
  - **Instagram automations:** `list_automations`, `get_automation`, `create_automation`, `update_automation`, `set_automation_enabled`, `delete_automation`.
- `create_post` / `update_post`: post formats for Facebook, X, LinkedIn, and Threads; Instagram `excludeFromGrid`, `audio`, and `trialGraduation`; TikTok creator-store link. Results report `willAutoPublish` and a `connectUrl` when reconnecting would enable auto-publishing. Amazon is no longer a target for new posts.
- `list_post_groups`: paging with `cursor`, plus `latestError`, publish warnings, and the live post URL.
- `list_channels`: reports whether each channel can auto-publish, login refresh failures, and Instagram messaging problems.
- `update_media_library_item`: can move entries between folders.
- `create_asset_from_url`: supported sources are now Instagram/Facebook, Planoly media and stock library, Canva, Higgsfield, and DALL·E.
- New error codes: `POST_GROUP_CREATION_LIMIT_REACHED` (free plan monthly allowance), `RATE_LIMIT_REACHED`, `PROVIDER_ERROR`.

## 2026-08-04

- Initial public documentation release.
- Server surface: 23 tools across posting & scheduling, media library & assets, analytics & research, Instagram tagging, and TikTok sounds. See [docs/tools.md](./docs/tools.md).
- Authentication: OAuth 2.1 authorization code + refresh via `https://app.planoly.com/api/auth`, standard MCP discovery.
- Published MCP registry metadata ([server.json](./server.json)).
