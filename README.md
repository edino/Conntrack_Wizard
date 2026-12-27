# Conntrack_Wizard

Asks what you want to see in the Linux connection tracking table, runs `conntrack`, and saves the answer to a file.

| Script | State |
|---|---|
| `conntrack_wizard.py` | the one to use |
| `conntrack_wizard_color.py` | a colored version, unfinished: it leaves out the dash before the option (`conntrack L`, not `conntrack -L`) |

## Use

Needs Python 3, the `conntrack` tool, and administrator rights.

```bash
curl -sLo /tmp/conntrack_wizard.py https://raw.githubusercontent.com/edino/Conntrack_Wizard/main/conntrack_wizard.py
sudo python3 /tmp/conntrack_wizard.py
```

It asks for:

1. **The command:** `L` list, `G` find an entry, `E` live events, `C` count, `S` statistics, and `D`, `R`, `I`, `U`, `F`.
   **`D` deletes entries and `F` empties the whole table**, which can interrupt connections.
2. **Source and destination IPv4 address:** press Enter to skip either.
3. **The folder for the result:** `/var` if you press Enter.
4. **Whether to show the result** on the screen too.

The result goes to `conntrack_src-<ip>_dst-<ip>.conntrackcap` in that folder, and a log to `conntrack_wizard.log` in the current folder.

## License

GPL-3.0, see [LICENSE](LICENSE).
