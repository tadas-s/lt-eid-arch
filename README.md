# lt-eid Arch Linux paketas

[lt-eid](https://github.com/tadas-s/lt-eid) paketas Arch Linux sistemai,
paruoštas kaip AUR paketas: `makepkg` parsisiunčia lt-eid ir OpenSC išeities
kodą ir sukompiliuoja jį jūsų kompiuteryje.

## Diegimas

    sudo pacman -S --needed base-devel git
    git clone https://github.com/tadas-s/lt-eid-arch.git
    cd lt-eid-arch
    makepkg -sir

`-s` įdiegia reikalingus paketus, `-i` įdiegia patį lt-eid, `-r` po
kompiliavimo pašalina tik kompiliavimui reikalingus paketus.

Tada įjunkite pcscd (jei dar neįjungtas):

    sudo systemctl enable --now pcscd.socket

Ir iš naujo prisijunkite prie darbalaukio (log out / log in).

PIN dialogams reikia grafinės pinentry versijos. Dauguma darbalaukių jau turi
gtk3; jei ne, įdiekite `gcr` (GNOME), `gtk3` arba `kguiaddons` ir
`kwindowsystem` (KDE).

## Atnaujinimas

    cd lt-eid-arch
    git pull
    makepkg -sir