<div align="center">
<h1>Kitsune Theme for Steam</h1>

A personal fork of [SpaceTheme/Steam](https://github.com/SpaceTheme/Steam). Same look, but the code that blocked plugins like LuaTools, manilua and lumea has been removed, so they work normally.

[SpaceTheme Community](https://discord.spacetheme.net) | [Support SpaceTheme](https://kofi.spacetheme.net) | [SpaceTheme Website](https://spacetheme.net)

<sub>All credit and support links go to the original SpaceTheme creators. Please support them.</sub>
</div>

## Install
1. Install [Millennium](https://docs.steambrew.app/users/installing).
2. Add this theme to your Millennium themes, then pick "Kitsune Theme for Steam" in Millennium settings.
3. Restart Steam.

## What is different from SpaceTheme
- The plugin-blocking code is removed, so LuaTools, manilua and lumea work.
- Renamed to "Kitsune Theme" in the titlebar and settings.
- Store and community pages are restyled in translucent black and purple instead of Steam blue, and the Mica blur reaches the friends list (with the Kitsune Mica plugin).
- Everything else follows SpaceTheme upstream.

## Changelog
- v2.6.7 - The HLTB for Steam card on game pages matches the theme (dark glass, purple title, three even columns), and a wishlist price that replaces an older discount (the old one struck above the new one) shows as one green pill instead of two boxes.
- v2.6.6 - The store's "free license added" page (Success! ... registered to your account) matches the theme: no blue header glow, a themed card and a real install button.
- v2.6.5 - Steam's shutting-down box fits again without a scrollbar, the login and shutdown window styles load again, the library Home background is transparent again, and the Easy SteamGrid button is a small discreet chip. The splash no longer hides who is signing in (Steam itself now shows the user only once it has the account data).
- v2.6.4 - Works with the December 2026 Steam client, which renamed every interface class: the whole theme was remapped to the new names. Also fixes the achievements page look, the downloads page (progress bar, lighter sections), the purple selected filters in the library sidebar, the sidebar resize handle and the overlay helpers.
- v2.6.3 - Much lighter library scrolling (the icon font rule no longer re-checks every DOM change), a steady scroll-to-top button, and a play bar that docks at the top without a jump, with a blurred backdrop and brighter labels that stay readable over light banners.
- v2.6.2 - The Millennium settings panel is centered without blurring its text (from upstream PR #244). Disabled toggles keep their dimmed look, unselected betas highlight on hover again, and the properties window layout fix no longer touches Steam settings.
- v2.6.1 - Game properties window in the theme's style: one box per setting instead of two, labels no longer squeezed, and the betas, DLC, controller and privacy tables in translucent black with purple selection. Off toggles are visible again. Fixed the sidebar game list going empty after Steam was minimized or hidden.
- v2.6.0 - Synced with upstream (31 commits, including 659 renamed Steam classes). Store and community pages are now translucent black and purple: wishlist, reviews, points shop, friends, games, badges, discussions, market, activity, buttons and dropdowns. Purple install dialog, readable store search, flat sidebar game list again and a darker downloads header. Audit: removed about 2,100 lines of dead CSS and broken references, fixed the login window classes Steam renamed, and rebound two options that had stopped working.
- v2.5.0 - Synced with upstream: game sidebar on the downloads page, sidebar width now persists, darken sliders for library artwork and banners, and new options for the userpanel settings button, playbar info icons and full width link buttons. The login QR code is readable again, the theme's own loading spinners are gone in favour of Steam's, and the boot logo is dimmed.
- v2.4.1 - Fixed avatars being clipped across the client, removed the stray dash after game names in the sidebar, and restored Steam's own sleep icon for away friends.
- v2.4.0 - Synced with upstream: fixed sidebar width option, gift card button toggle, favourite friends status background, sidebar update indicator, panel resize rewrite and a global avatar status border.
- v2.3.0 - Synced with upstream: Steam/Millennium settings pages reorganised, store wishlist header, collection sortings, startup window and several sidebar fixes.
- v2.2.0 - Synced with upstream (29 commits) and fixed Font Awesome icons breaking with custom fonts.
- v2.1.2 - Fixed the store home banner and discovery card.
- v2.1.1 - Fixed extra empty space under the game list during downloads (old UI).
- v2.1.0 - Added a border-radius slider, plus upstream fixes.
- v2.0.0 - Updated for Millennium 3.x and removed the plugin block.
- v1.2.0 - Removed the plugin block, synced with upstream.
- v1.1.0 - Synced with upstream SpaceTheme.
- v1.0.1 - Cleaned up the old user panel toggle.
- v1.0   - First release.
