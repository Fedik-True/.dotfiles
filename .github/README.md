# dotfiles

The Windows half of my setup, on an ARM64 laptop. The other half is Arch with Hyprland. Neovim is the same habit on both: no mouse.

| | |
|---|---|
| **Neovim** | LazyVim, Solarized Osaka with a transparent background and my own colours for Python |
| **WezTerm** | half-transparent Acrylic window, PowerShell 7 |
| **PowerShell** | one function, `config`, which is how this repository works |

## My own keys

| Key | What it does |
|---|---|
| `;f` | find a file, hidden ones included |
| `ss` / `sv` | split the window below / to the right |
| `sh` `sj` `sk` `sl` | move between windows |
| `Space v d` | delete without overwriting what I have copied |
| `Space p` | paste the last thing I *copied*, not the last thing I deleted |
| `Esc Esc` | get out of the terminal |

In Python files, typing `"""` gives exactly three quotes, even when the auto-pairing plugin has other ideas.

## How it's stored

It's a bare Git repository over the home folder, so nothing has to be copied or linked:

```powershell
git clone --bare https://github.com/Fedik-True/.dotfiles.git $HOME\.cfg
function config { git --git-dir="$HOME\.cfg" --work-tree="$HOME" @args }
config checkout        # stops if it would overwrite your files
config config status.showUntrackedFiles no
```

Change the name and e-mail in `.gitconfig` before you use it, otherwise you'll be committing as me.

What the rest of the setup looks like (Arch, Hyprland, my keys) is on [my portfolio](https://kukucafrederik.netlify.app/en/#setup).
