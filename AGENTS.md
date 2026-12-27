# OpenWrt Extra Menu

Adds a "3rd Party" menu to LuCI, the OpenWrt router web page, with an editor for the links. This repository is public.

## Before you change something

- Target: OpenWrt 24.x. Check LuCI details against the OpenWrt documentation for that version.
- `install.sh` runs on the router with `/bin/sh` (BusyBox), not bash. Check it with `sh -n install.sh`.
- `luci/controller/thirdparty.lua` holds the menu and saving. The two pages are in `luci/view/thirdparty/`.
- The menu file is `/etc/thirdparty_menu.conf`, one link per line: `id|Label|Port|Path|Embed`. Keep that format so existing menus still load. The installer must never overwrite an existing one.
- Text typed into the editor ends up in router files and pages. Check and escape it.
- If files are added or moved, update `install.sh` and the Uninstall steps in `README.md` together.
- There are no automatic tests. Say what still needs a check on a real router.

## Owner's rules

- Do only what was asked. If you see another problem, report it and leave it alone.
- Never guess. Find the real cause and check official docs for the exact version or hardware in use. Say what you are not sure about.
- Do not repeat a fix that already failed.
- Say "fixed" or "tested" only after you ran it. Say plainly what you did not test.
- Do the work yourself. Ask the owner only for sign-ins, payments, hands-on hardware or a real choice. When he must do a step, check first that it still needs doing, then give a direct link to the exact page and short numbered steps.
- Never put passwords, keys, tokens or personal details in this repository.
- Keep reports short and in plain English. No filler.
