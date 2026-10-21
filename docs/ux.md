# Mint player & admin UX

## Finding Mint

- Run `/mint` (permission `mint.gui`, default true).
- In survival/adventure, a glowing book appears in the crafting result slot when empty — click it to open the same GUI.
- Creative mode cannot inject that book; Mint sends a one-time tip suggesting `/mint` instead.
- First join (and first GUI open) can show a short discovery tip. Disable with `gui.discovery-tip.enabled: false` in `config.yml`.

## Personal vs server toggles

| Action | Who | Effect |
| --- | --- | --- |
| Left-click a module | Players with `mint.toggle.<key>` (default true) | Personal preference only |
| Shift-click a module | `mint.admin.global` | Flips `modules.<key>.enabled` in config (server-wide) |
| Server-scoped modules | Admins only | Always use the global path |

Locked items show why: **Disabled by server** or **Missing permission**. Admins still see server-disabled modules so they can shift-click to re-enable.

Kill a module for everyone with `modules.<key>.enabled: false` or `/mint admin global <module> off`. Narrow player access with LuckPerms by denying `mint.toggle.*` / `mint.module.*` and granting specific keys.

## GUI backends

- Default: chest inventory (`gui.backend: chest`).
- Alternate: Paper Dialog browser (`gui.backend: dialog`). If Dialog fails or is unavailable, Mint falls back to the chest GUI.
- `/mint admin gui` always opens the chest browser in admin mode (shift-click global + profile apply).

## Search, favorites, reset

- Toolbar search filters by display name or config key (chat prompt, or Dialog when available). Shift-click clears.
- Favorites are stored per player under `plugins/Mint/player-ux/`.
- Last category and layout preference persist there too.
- **Reset my toggles** restores personal defaults without changing server `enabled` flags.

## Admin surfaces

- `/mint help` lists player and admin commands.
- `/mint admin modules [page]` — categorized, paginated list.
- `/mint admin gui` — module browser with admin tools.
- `/mint admin profile …` — CLI presets; admin GUI **Apply profile** confirms before load.
- Toggling another player requires `mint.admin` (not only `mint.toggle`).

## Config keys for new modules

Keep existing `modules.*` keys stable. New modules should use kebab-case keys and add matching entries under `gui.module-icons` in `gui.yml`. Player-facing copy lives in `lang.yml` (MiniMessage); layout/icons stay in `gui.yml`.
