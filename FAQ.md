## Why is my LuckPerms config.yml not correct?
The optional dependency should ensure that LuckPerms loads first, and so it does. LuckPerms loads *before* my plugin. It seems that LuckPerms is copying my `config.yml` from my `jar` file when it enables. (???????)

The solution right now is to load LuckPerms without my jar present, then put my jar in the `mods` folder.