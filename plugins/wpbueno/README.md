# WPBueno

Connects Antigravity to [WPBueno](https://wpbueno.com), which looks after WordPress and WooCommerce
sites. Ask about your sites' health, uptime, security findings, plugins and SEO, and have Bueno draft
text and image edits or new posts and pages from your existing templates. Every change opens in a
live preview; nothing reaches your site until you apply it, from the assistant or in WPBueno, and
every applied change can be undone.

**How assistants edit:** the assistant reads the page (`list_content`, `get_page`) and makes exact
edits itself (`replace_text`, `replace_image`, `add_image`, `create_post`, `create_page`), using no
WPBueno credits; BuenoBot (`create_change`) is the fallback for vague requests. In Claude Code the
`wordpress-editing` skill carries these steps.

**Needs** a WPBueno account (the Starter plan is free) with at least one connected site. After
installing, open `/mcp`, select `wpbueno_wpbueno` and choose **Authenticate** to sign in to WPBueno.

Setup guide and tool list: <https://app.wpbueno.com/mcp/docs> · Privacy:
<https://wpbueno.com/privacy> · Terms: <https://wpbueno.com/terms> · Support: hello@wpbueno.com
