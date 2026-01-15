#!/data/data/com.termux/files/usr/bin/bash
cd "$HOME/storage/shared/zia" || exit 1
git init
git branch -M main
git remote remove origin 2>/dev/null
git remote add origin https://github.com/ziaulhaq120/baileys.git
git add .
git commit -m "upload zia"
git push -u origin main
