# FEDORA KDE Plasma Desktop POST-INSTALL by @damianodevivo

# 1. Aggiornare il sistema e riavviare

`sudo dnf upgrade --refresh`

*Verifica*: Dopo il riavvio, lanciando `sudo dnf check-update` il terminale non restituisce pacchetti in sospeso.



# 2. Abilitare i repository RPM Fusion (Free e Non-Free)

`sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm`

*Verifica*: Esegui `dnf repolist` e controlla che nell'elenco compaiano le voci `rpmfusion-free` e `rpmfusion-nonfree`.



# 3. Sbloccare l'accelerazione hardware video per la GPU AMD (Ryzen 3400G / Vega 11)

`sudo dnf swap mesa-va-drivers mesa-va-drivers-freeworld`

`sudo dnf swap mesa-vdpau-drivers mesa-vdpau-drivers-freeworld`

*Verifica*: Installa `libva-utils` (`sudo dnf install libva-utils`) e lancia `vainfo` nel terminale: dovresti vedere elencati i profili `VAProfileH264` e `VAProfileHEVC`.



# 4. Abilitare Flathub completo (per app desktop moderne)

`flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo`

*Verifica*: Aprendo GNOME Software o Discover (su KDE) e cercando un'app come Obsidian o Discord, l'origine indicata sarà Flathub.
