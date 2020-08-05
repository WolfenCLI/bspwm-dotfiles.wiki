This wiki is made to explain where every directory and file goes.  
* `config` => `~/.config`
* `local` => `~/.local`
* `vim` => Just a folder to not completely hide .vimrc from `ls -l`

All the installation scripts in one block:
```
sudo eopkg update-repo
sudo eopkg upgrade
sudo eopkg install bspwm picom nitrogen polybar xbacklight mpd xkeyboard-config i3lock font-awesome-ttf flameshot
sudo eopkg install libx11-devel git
git clone https://git.suckless.org/wmname
cd wmname
sudo make clean install
rm -rf wmname
cd ~/git
git clone https://github.com/WolfenCLI/bspwm-dotfiles.git
cd bspwm-dotfiles
ln -s $PWD/config/bspwm ~/.config/
ln -s $PWD/config/alacritty ~/.config/
ln -s $PWD/config/polybar ~/.config/
ln -s $PWD/config/rofi ~/.config/
ln -s $PWD/config/sxhkd ~/.config/
ln -s $PWD/vim/.vimrc ~/
ln -s $PWD/local/bin ~/.local/
echo 'export PATH="$PATH:$HOME/.local/bin"' >> ~/.profile
cd
git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
```
Touchpad:
```
cd ~/git/bspwm-dotfiles
sudo ln -s $PWD/70-synaptics.conf /etc/X11/xorg.conf.d/70-touchpad-settings.conf
```

#### TODO
Make a script to automate installation