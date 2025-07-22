# Terminal
- iceberg: http://cocopon.github.io/iceberg.vim/

# install vim
最新バージョンをソースからインストールする
```bash
# 古い vim を消す
sudo yum remove vim

git clone https://github.com/vim/vim.git
cd vim
make
sudo make install
```

# install tmux
## Mac
```bash
brew install tmux
```

## CentOS 7
```bash
sudo yum install http://galaxy4.net/repo/galaxy4-release-7-current.noarch.rpm
sudo yum install tmux
```

# install dein's plugin
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/Shougo/dein-installer.vim/master/installer.sh)"

# 以下いずれも 1 を選択する

# [ DEIN.VIM LOCATION ] 
# 
# 1 cache path (~/.cache/dein)
# 2 local path (~/.local/share/dein)
#
# Select dein.vim location to clone with git (eg. 1 or 2)

# [ CONFIG LOCATION ] 
#
# 1 vim path (~/.vimrc)
# 2 neovim path (~/.config/nvim/init.vim)
#
# Select your editor config location (eg. 1 or 2)

cd
ln -sf dotfiles/vimrc .vimrc # .vimrc が上書きされるのでリンクし直す

vim
:call dein#install()
```

# install zsh to mac
```bash
# user
brew install zsh
# root
echo /usr/local/bin/zsh >> /etc/shells
# user
chsh -s /usr/local/bin/zsh
```

# font for powerline
以下で Ricty をインストール後，ターミナルの設定から「Ricty Discord for Powerline」を選択する。
```bash
brew tap sanemat/font
brew install ricty --with-powerline
cp -f /usr/local/opt/ricty/share/fonts/Ricty*.ttf ~/Library/Fonts/
fc-cache -vf
```

以下で powerline 用の font をインストールする。
```
git clone https://github.com/powerline/fonts.git --depth=1
cd fonts
./install.sh
cd ..
rm -rf fonts
```