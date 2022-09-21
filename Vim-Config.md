# Intro

Vim config

# SYSTEM INFO
* For OSX users:
  * Make sure you are using [iterm2](https://iterm2.com/). This terminal supports true colors, which renders the UI more clearly and is better for your eyes. The default mac terminal does not support true colors.
* Make sure you are using vim version > `8.2`. You should see vim version when you open vim. If not, you need to upgrade:
  * `sudo add-apt-repository ppa:jonathonf/vim`
  * `sudo apt update`
  * `sudo apt install vim`
* Make sure you have the following programs installed:
  * [ripgrep](https://github.com/BurntSushi/ripgrep) - used for fast searching
    * Method 1: `sudo apt-get install ripgrep` - This installs `rg` for all users (YAY!)
      * Run `lsb_release -a` to see what ubuntu version you are on.
    * Method 2: Should [install rust first](https://www.rust-lang.org/tools/install) to get the lastest version of ripgrep via `cargo install ripgrep`
      * Also needs `sudo apt install build-essential` to avoid `linker cc` errors during installation.
      * This only installs `rg` in your userspace, so no other users will have this command.
* Install NodeJS. 
    * Using NVM: Install [nvm](https://github.com/nvm-sh/nvm) then run `nvm i 18` (replace 18 with major version)
    * Ubuntu [Direct NodeJS Installation](https://github.com/nodesource/distributions/blob/master/README.md#installation-instructions)
* Install [bat](https://github.com/sharkdp/bat#from-source) for fzf preview with syntax highlighting. `cargo install --locked bat`

# Steps
1. Install [vim plug](https://github.com/junegunn/vim-plug)
2. Open `~/.vimrc` file. Set paste mode `:set paste`
2. Copy / paste [our vimrc config](https://github.com/garageScript/curriculum/wiki/vimrc) into your `~/.vimrc` file.
3. Save `:w`
3. Reload your new configs by running `:source ~/.vimrc` (alternatively, close and reopen vim)
4. Run `:PlugInstall`
5. Run `:CocInstall coc-tsserver coc-json coc-html coc-css`
6. Run `:CocInstall coc-eslint coc-prettier`
7. Copy the config below to `~/.vim/coc-settings.json`
8. Close vim and reopen!

## Post-setup
1. Add `export FZF_DEFAULT_COMMAND="rg --files --hidden"` to `~/.bashrc` or `~/.zshrc` depending on which shell you are using (`echo $0` will tell you).  
After installing vim plugins, [fzf](https://github.com/junegunn/fzf) would be automatically installed.
You want to configure `fzf` to use [ripgrep](https://github.com/BurntSushi/ripgrep) so it automatically follows your `.gitignore` files. 

# Important Disclaimers
* `leader` key is set to `,` and only usable in normal mode.
* Paste toggle is set to `CTRL-Z`. To paste content without auto indent, type `ctrl-z` to go into paste mode. After pasting, type `ctrl-z` again to go back to nopaste (default) mode.
* Jumping between windows - No need a `CTRL-w` prefix. Just `CTRL-h` to go to left window, `jkl` for the other directions.
* There are no `swp` files. Make sure you `commit` your code frequently (as you should be doing)

# Common usage
* Emmet Plugin
  * Type `h1`. To autocomplete the tag, type `ctrl-Y,` (control y and then ,).
* Leader F - `ctrl-p` to open up file search to navigate between files quickly
  * `ctrl-v` to vertical split the search result
* `,1` to refresh your vimrc and install plugin. No need to open and close!

--- 

`~/.vim/coc-settings.json`
```
{
  "coc.preferences.formatOnSaveFiletypes": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ],
  "tsserver.formatOnType": true,
  "coc.preferences.formatOnType": true,
  "javascript.validate.enable": false
}
```

# Learnings
* Watch [this video about fzf](https://www.youtube.com/watch?v=qgG5Jhi_Els) in it's entirety!