## Hi there 👋

<!--
**andymethion/andymethion** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

### Zed Editor Configuration

```shell
Remove-Item -Recurse -Force "$env:APPDATA\Zed", "$env:LOCALAPPDATA\Zed"
```

```shell
rm -rf ~/.cache/zed ~/.config/zed ~/.local/share/zed
```

```jsonc
// Zed settings
//
// For information on how to configure Zed, see the Zed
// documentation: https://zed.dev/docs/configuring-zed
//
// To see all of Zed's default settings without changing your
// custom settings, run `zed: open default settings` from the
// command palette (cmd-shift-p / ctrl-shift-p)
{
  "autosave": "on_focus_change",
  "format_on_save": "on",
  "line_ending": "enforce_lf",
  "git_panel": {
    "group_by": "staging",
  },
  "ui_font_size": 16,
  "buffer_font_size": 15,
  "icon_theme": "Catppuccin Mocha",
  "theme": {
    "mode": "system",
    "light": "Catppuccin Latte",
    "dark": "Catppuccin Mocha",
  },
  "telemetry": {
    "diagnostics": false,
    "metrics": false,
    "anthropic_retention": false,
  },
}
```
