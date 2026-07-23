> **⏸️ STALLED** — This wiki has been superseded by version-controlled documentation in the repo. See [docs/](https://github.com/guumaster/dotfiles/tree/master/docs) for the current guides. This page is kept for historical reference only.

## Installation list

- Prepare your bare repo for config storage [instructions](https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/)

- Install Powerline fonts
  - sudo apt-get install powerline
  - add powerline fonts [instructions](https://github.com/powerline/fonts)
  - add more nerd fonts [instructions](https://github.com/ryanoasis/nerd-fonts)
    - use get nerd fonts [here](https://github.com/getnf/getnf)

- Warning with UTF weird error on powerline characters
  - edit  `/usr/share/powerline/config_files/themes/powerline.json` and change segment_data > time > before > to "⏱ " instead of "⌚ " (some chars are wider and cause reload)

- Install git diff-so-fancy [instructions](https://github.com/so-fancy/diff-so-fancy/)

- Install dircolors script [here](https://github.com/trapd00r/LS_COLORS)

- Install gitignore.io [instructions](https://github.com/joeblau/gitignore.io)

- Install more fonts [top-programming](https://github.com/hbin/top-programming-fonts)

- install [todotxt-cli](http://todotxt.com/)

## Zsh
- Install oh-my-zsh
  - Go to [ohmyzsh](http://ohmyz.sh/)
- Change default shell to zsh
  - `chsh -s $(which zsh)`
- Install Powerlevel10k
   - go to [Powerlevel10k](https://github.com/romkatv/powerlevel10k)
-configure p10k console with `p10k configure`
- Install antigen [instructions](https://github.com/zsh-users/antigen)

## FzF

Install fzf by cloning the repo (don't use apt, it doesn't work well):
```
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install
```

## Tmux & tmuxinator
- Change tmux to use zsh
  - add to `.tmux.conf` this line: `set-option -g default-shell $SHELL`
- Change gnome-terminal to run `tmux`
  - open terminal > preferences > profiles > edit > command > mark "Run custom command instead of my shell" and write `tmux`

- Install tmux plugin manager
  - https://github.com/tmux-plugins/tpm

- Config tmux with powerline
  - source "{repository_root}/powerline/bindings/tmux/powerline.conf" ([instructions](https://github.com/powerline/powerline/blob/develop/docs/source/usage/other.rst))

## (Neo)Vim with plugins

- Install NeoVim [Instructions](https://github.com/neovim/neovim/wiki/Installing-Neovim)
  - add python module for plugins: `pip3 install neovim`
- Install VimPlug [Instructions](https://github.com/junegunn/vim-plug)
  - WARNING: copy config to ./config/nvim after downloading.

- Install vim-airline
  - Add `Plug 'vim-airline/vim-airline'`
  - let g:airline_powerline_fonts = 1

- Install instant-markdown-d for vimplugin `npm i -g instant-markdown-d`

```
Plug 'junegunn/vim-easy-align'
Plug 'junegunn/vim-github-dashboard'

Plug 'vim-airline/vim-airline'
Plug 'tpope/vim-fugitive'
Plug 'SirVer/ultisnips'
Plug 'honza/vim-snippets'
Plug 'w0rp/ale'
Plug 'scrooloose/nerdtree', { 'on':  'NERDTreeToggle' }
Plug 'Xuyuanp/nerdtree-git-plugin', { 'on':  'NERDTreeToggle' }

" nerdtree toggle
map <C-n> :NERDTreeToggle<CR>
```

## External monitors

If you have an external monitor. This worked for me:

- Set your display mode as desired using `Settings > Devices > Displays`
- Open a terminal window by pressing CtrlAltT and then type:
- `sudo cp ~/.config/monitors.xml /var/lib/gdm3/.config`
- Reboot the computer
