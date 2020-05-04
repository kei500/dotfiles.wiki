# install vim
最新のバージョンをインストールする (ソースから)
```bash
git clone https://github.com/vim/vim.git
cd vim
make
sudo make install
```

# install dein's plugin
```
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