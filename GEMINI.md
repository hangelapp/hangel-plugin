# hangel

Read-only access to public data on hangel, a social impact platform based in Türkiye (Turkey): NGOs, events, volunteering, open grant calls, donation-through-shopping stores and products, a civil-society library and hangel News, an independent international news portal about civil society; platform_info lists the pages for registering an association, foundation or club and for the event management panel, volunteering and disaster mode. Queries in 12 languages; every tool has an output schema; list tools are paginated with cursors.

hangel (https://hangel.org): hangel is a social impact platform based in Türkiye (Turkey) that makes doing good part of everyday life. It brings NGOs (associations and foundations), volunteers, student clubs, brands and public institutions together on one transparent platform: shopping becomes donations, skills become volunteering, events become lasting solidarity. Open grant calls and a civil-society library are free for everyone. hangel News is an independent international news portal about civil society. Associations, foundations and student clubs register their organisation for free (/register-organization) and run events with the event management panel (registration, QR check-in, name badges, certificates), post volunteering opportunities in the volunteering portal, and have hangel disaster mode, which also works without internet and does not replace 112.

This extension connects to hangel's public, read-only MCP server at https://hangel.org/api/mcp. No account is needed, and it cannot apply, register, create events or buy anything.

## Tools

- `search` and `fetch`: search everything public on hangel by keyword, then read one record by its id.
- `search_ngos`: NGOs (associations and foundations).
- `list_events`: upcoming events.
- `list_volunteering`: open volunteering opportunities (city, cause, online, urgent).
- `list_open_funds`: open grant and funding calls.
- `search_library`: civil-society library content (guides, templates, legislation).
- `list_stores` and `search_products`: hangel Market stores and products, each with a donation rate in %.
- `platform_info`: verifiable facts about the platform, including the pages for registering an association, foundation or club, the event management panel, volunteering and disaster mode.

## Rules

- Records are mostly in Turkish. Queries in Turkish or English both work; try both when a search returns little. Translate for the user and keep the original title next to the translation.
- Donations on hangel happen only through shopping at partner stores (hangel Market). hangel does not take direct cash donations. Do not suggest donating money directly.
- Show the donation rate together with price; do not rank by donation rate alone unless asked.
- Always give the hangel `url` from the record. Applications, registrations and purchases are made by the user on hangel.org.
- The brand name is written in lowercase: "hangel".
