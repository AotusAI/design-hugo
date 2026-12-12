---
name: Hugo design rules
description: Hugo design edit rules. Use when editing Hugo source from Design Mode or for design changes in that stack.
trigger: manual
---
# Hugo: Design Mode edit rules

Hugo. Layouts live in layouts/ (baseof.html, single.html, list.html, partials/, shortcodes/); a theme's layouts are overridden by copying them to the site's layouts/.
Change classes in the Go template markup; keep {{ }} actions, .Params and partial calls intact.
Page text is Markdown content in content/: edit it there, not in layouts.
