# dotfiles

Einstellungen für vim, gemeinsam für zwei Rechner mit Debian und Ubuntu.

| Datei | Inhalt |
|---|---|
| `vimrc` | vim-Einstellungen. Plugins über [vim-plug](https://github.com/junegunn/vim-plug): Farbschema skull-vim, Dateibaum NERDTree, Suche mit fzf, Statuszeile vim-airline, Git mit vim-fugitive und vim-gitgutter, vim-commentary (Kommentieren mit `gc`), vim-surround, auto-pairs, Syntax mit vim-polyglot und python-syntax, Prüfung mit ALE |
| `einrichten` | setzt `~/.vimrc` als Verknüpfung auf `vimrc` in diesem Repo, installiert vim-plug, falls es fehlt, und im Terminal die Plugins |
| `persdict.dat` | persönliches Wörterbuch der Rechtschreibprüfung aus Firefox, derzeit auf keinem Rechner eingerichtet |

## Einrichtung

    git clone git@github.com:sozialwelten/dotfiles.git ~/Arbeitsmappe_Lokal/Code/dotfiles
    ~/Arbeitsmappe_Lokal/Code/dotfiles/einrichten

Liegt schon eine eigene `~/.vimrc` da, ersetzt `einrichten` sie nur, wenn sie mit der im Repo übereinstimmt. Weicht sie ab, wird sie als `~/.vimrc.vorher-DATUM` gesichert. Weil `~/.vimrc` auf das Repo zeigt, gilt eine Änderung an `vimrc` sofort und lässt sich mit Git auf den anderen Rechner bringen.

vim-plug lädt `einrichten` von GitHub, die Plugins lädt vim-plug beim ersten `vim +PlugInstall +qall`. Das Plugin fzf holt dabei sein eigenes Programm. Nötig ist ein vollständiges vim, `vim.tiny` lädt keine Plugins.

Shell-Aliase stehen nicht in diesem Repo, weil sie persönliche Pfade enthalten. Eine frühere NixOS-Konfiguration und alte Aliase liegen in der Git-Geschichte, zuletzt in Commit `7ae1010`.

## Lizenz

GPL-3.0-or-later, Lizenztext in `LICENSE`. Die Plugins gehören nicht zum Repo und stehen unter ihren eigenen Lizenzen.
