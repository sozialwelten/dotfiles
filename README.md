# dotfiles

Einstellungen für vim und ein Abgleich für das Wörterbuch von Brave, gemeinsam für zwei Rechner mit Debian und Ubuntu.

| Datei | Inhalt |
|---|---|
| `vimrc` | vim-Einstellungen. Plugins über [vim-plug](https://github.com/junegunn/vim-plug): Farbschema skull-vim, Dateibaum NERDTree, Suche mit fzf, Statuszeile vim-airline, Git mit vim-fugitive und vim-gitgutter, vim-commentary (Kommentieren mit `gc`), vim-surround, auto-pairs, Syntax mit vim-polyglot und python-syntax, Prüfung mit ALE |
| `woerterbuch` | gleicht das eigene Wörterbuch der Rechtschreibprüfung von Brave mit einer Wortliste in der Nextcloud ab, ausführlich in `man woerterbuch` |
| `einrichten` | setzt `~/.vimrc` als Verknüpfung auf `vimrc` in diesem Repo, verknüpft `woerterbuch` nach `~/bin` und seine Manpage nach `~/.local/share/man/man1`, installiert vim-plug, falls es fehlt, und im Terminal die Plugins |

## Einrichtung

    git clone git@github.com:sozialwelten/dotfiles.git ~/Arbeitsmappe_Lokal/Code/dotfiles
    ~/Arbeitsmappe_Lokal/Code/dotfiles/einrichten

Liegt schon eine eigene `~/.vimrc` da, ersetzt `einrichten` sie nur, wenn sie mit der im Repo übereinstimmt. Weicht sie ab, wird sie als `~/.vimrc.vorher-DATUM` gesichert. Weil `~/.vimrc` auf das Repo zeigt, gilt eine Änderung an `vimrc` sofort und lässt sich mit Git auf den anderen Rechner bringen.

vim-plug lädt `einrichten` von GitHub, die Plugins lädt vim-plug beim ersten `vim +PlugInstall +qall`. Das Plugin fzf holt dabei sein eigenes Programm. Nötig ist ein vollständiges vim, `vim.tiny` lädt keine Plugins.

## Wörterbuch

Brave speichert eigene Wörter in `Custom Dictionary.txt` im Profilordner, mit einer MD5-Prüfsumme am Ende. `woerterbuch` vereinigt diese Wörter mit einer Wortliste außerhalb des Repos, deren Pfad die Umgebungsvariable `WOERTERBUCH` nennt, und schreibt das Ergebnis in beide Dateien zurück. Die Liste gleicht der Nextcloud-Client zwischen den Rechnern ab, deshalb kommen die Wörter aller Rechner zusammen, wenn `woerterbuch` auf jedem aufgerufen wird. Brave muss dabei geschlossen sein. Die Liste liegt bewusst außerhalb des Repos, weil ein persönliches Wörterbuch nicht in ein öffentliches Repo gehört. `.gitignore` schließt `persdict.dat` und `woerterbuch.txt` zusätzlich aus.

Shell-Aliase stehen nicht in diesem Repo, weil sie persönliche Pfade enthalten. Aus demselben Grund hat `woerterbuch` keinen Vorgabewert für die Liste: `WOERTERBUCH` gehört in eine persönliche Alias-Datei. Eine frühere NixOS-Konfiguration und alte Aliase liegen in der Git-Geschichte, zuletzt in Commit `73a02aa`.

## Lizenz

GPL-3.0-or-later, Lizenztext in `LICENSE`. Die Plugins gehören nicht zum Repo und stehen unter ihren eigenen Lizenzen.
