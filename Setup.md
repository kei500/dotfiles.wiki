# Install Ricty
以下で font をインストール後，ターミナルの設定から「Ricty Discord for Powerline」を選択する。
```bash
brew tap sanemat/font
brew install ricty --with-powerline
cp -f /usr/local/opt/ricty/share/fonts/Ricty*.ttf ~/Library/Fonts/
fc-cache -vf
```