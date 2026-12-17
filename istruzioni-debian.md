# DEBIAN GNOME POST-INSTALL by @damianodevivo

# 1. Aggiungere utente "standard" a gruppo sudo

In shell minimale tty fai il login come root e scrivi questo comando:
`adduser utente sudo`
dove *utente* è l'utente da aggiungere a gruppo sudo

Riavvia con `reboot now` e da adesso in poi sei root!

# 2. Installare GNOME Tweaks e attivare tasti minimizza e massimizza in finestra

`sudo apt install gnome-tweaks`

In GNOME Tweaks attiva tasti minimizza e massimizza finestra: Windows > Maximize & Minimize ON

# 3. Installare gestore estensioni GNOME

`sudo apt install gnome-shell-extension-manager`

# 4. Installare e configurare fish, gestore plugin fisher con plugin tide@v6 e Nerd Font per icone terminale

## Installare fish e impostarlo come default shell
`sudo apt install fish`

Controllare che fish sia stato automaticamente aggiunto in /etc/shells, se non lo è aggiungerlo manualmente

`chsh -s path_di_fish_shell` --- di solito /usr/bin/fish

## Installare Nerd Font per icone terminale
mkdir -p ~/.local/share/fonts
cd ~/.local/share/fonts
wget https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip
unzip JetBrainsMono.zip
rm JetBrainsMono.zip
fc-cache -fv

## Installare gestore plugin fisher con plugin tide@v6
`curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish | source && fisher install jorgebucaran/fisher` (se curl non è presente nel sistema, installarlo con `sudo apt install curl`)

`fisher install IlanCosman/tide@v6`

Configurare tide a piacimento

# 5. Configurare git

## Dati personali e di sistema
`git config --global user.name "<Nome> <Cognome>"`

`git config --global user.email "<email>"`

`git config --global core.editor <comando>`

`git config --global init.defaultBranch <nome>`

## Collegare git a GitHub tramite chiave SSH
`ssh-keygen -t ed25519`

`cat ~/.ssh/id_ed25519.pub`

https://github.com/settings/ssh/new

# X. Installare tutti i pacchetti e programmi che ti servono
`sudo apt install fastfetch micro htop sl vlc 7zip zip unrar rar \
okular cmus rsync gsmartcontrol gparted dos2unix `

# X. Rimuovere firefox-esr e evolution
`sudo apt remove firefox-esr evolution`
/// DA FINIRE
