# dotfiles

GNU Stow でホームディレクトリに展開する dotfiles。トップレベルがそのまま
**パッケージ名** で、各パッケージの中身が `$HOME` からの相対パスになっている。

```
dotfiles/                  ← stow ディレクトリ（target は既定で親 = $HOME）
├── ag/.agignore
├── alacritty/.config/alacritty/alacritty.toml
├── bash/.bashrc
├── editorconfig/.editorconfig
├── efm-langserver/.config/efm-langserver/config.yaml
├── foot/.config/foot/foot.ini
├── fusuma/.config/fusuma/config.yml
├── ghostty/.config/ghostty/config.ghostty
├── git/.gitconfig .gitconfig-wsl
├── goneovim/.goneovim/setting.toml
├── nushell/.config/nushell/{config.nu,env.nu}
├── nvim/.config/nvim/...
├── nyaovim/.config/nyaovim/nyaovimrc.html
├── oni/.config/oni/config.tsx
├── ruby/.rubocop.yml
├── starship/.config/starship.toml
├── tmux/.tmux.conf .tmux-powerlinerc
├── wezterm/.config/wezterm/...
├── windows/.hyper.js .nyagos profiles.json   ← %USERPROFILE% 用（Linux では stow しない）
├── xonsh/.xonshrc
├── xorg/.Xmodmap
└── yazi/.config/yazi/{init.lua,yazi.toml,keymap.toml,theme.toml,package.toml}
```

リポジトリ自身のファイル（`README.md`, `.gitignore`）はステイショナリなので
ルート直下に置いたまま。stow は `*.md` / `.gitignore` 等を無視する。

## 使い方

`~/dotfiles` で実行する（target は自動で `$HOME`）。

```sh
cd ~/dotfiles

# 展開（リンク作成）
stow -v nvim foot nushell

# 引っ込める（リンク削除）
stow -D -v nvim

# 既存リンクを貼り直す（追加/削除をまとめて反映）
stow -R -v nvim

# 何が起きるかだけ確認
stow -n -v nvim
```

複数ホストで同じパッケージを差分管理したくなったら `--no-folding`
（ディレクトリを畳まず 1 ファイル 1 リンクにする）が使える。

### yazi は stow 後に依存を取得する

`plugins/` と `flavors/` は追跡せず、`package.toml` を唯一の情報源として
`ya pkg install` で再生成する。`init.lua` がプラグインを `require` するので、
**stow しただけでは yazi は起動しない**（`Error: Lua runtime failed`）。

```sh
cd ~/dotfiles && stow -v yazi
ya pkg install            # 依存: starship.yazi, bottom.yazi, tokyonight-moon flavor
```

プラグインを増やすときは `ya pkg add <owner>/<repo>` を使う。`package.toml` だけが
更新されるので、取得物はコミットされない。

### Windows 側（.hyper.js / .nyagos / profiles.json）

`windows/` は `%USERPROFILE%` のレイアウトを模しているので、target を明示する:

```sh
stow --target=/mnt/c/Users/knt41 windows
```

## 現在のステータス（このマシン: Omarchy / Arch）

stow してある（リンク済み）:

- `nvim` → `~/.config/nvim`
- `foot` → `~/.config/foot`
- `nushell` → `~/.config/nushell/{config.nu,env.nu}`（history 類は実ファイルのまま）

stow できるが未適用（ホームに実ファイルが無いので安全）:

`ag` `efm-langserver` `fusuma` `ghostty` `git` `goneovim` `nyaovim` `oni`
`ruby` `tmux` `wezterm` `xonsh` `xorg` `yazi` `editorconfig`

衝突中（ホーム側の実ファイルがリポジトリより新しいので stow しない）:

| パッケージ | 衝突 | 理由 |
|---|---|---|
| `bash` | `~/.bashrc` | Omarchy の env-bootstrap 入り（リポジトリ版は Windows/WSL 時代のもの） |
| `alacritty` | `~/.config/alacritty/alacritty.toml` | ホーム側は Omarchy テーマ import + Maple Mono NF、リポジトリ版は `nu.exe` 指定の旧版 |
| `starship` | `~/.config/starship.toml` | ホーム側が独自カスタム（リポジトリ版は別物） |

採用してよいと判断したら、ホーム側を取り込む `--adopt` が使える
（**ホーム側の内容でリポジトリが上書きされる**ので注意）:

```sh
stow --adopt -v alacritty && git -C ~/dotfiles diff   # 差分を確認してから commit
```
