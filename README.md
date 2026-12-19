# pmo-extra

Programs for **PMO Linux** that are not needed by the base system: Hyprland, kitty, Firefox, Flatpak, fish, Mesa, fonts
and what they depend on. The base and `pmo` itself: https://github.com/bezdari-txt/pmo

    pmo repo add https://github.com/bezdari-txt/pmo-extra
    pmo sync
    pmo install hyprland kitty

One recipe per package, in `<category>/<name>.pmo`. They may depend on recipes of the base repository.
