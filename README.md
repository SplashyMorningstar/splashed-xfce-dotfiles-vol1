# Splashed XFCE Dotfiles — Vol. 1

Respaldo en crudo de mi escritorio XFCE. Sin scripts: clonar y copiar.

## Contenido

| Carpeta | Destino |
| --- | --- |
| `config/` | `~/.config/` |
| `local-share/` | `~/.local/share/` |
| `themes/` | `~/.themes/` |
| `icons/` | `~/.icons/` |
| `wallpapers/` | `~/Wallpapers/` |

Incluye el tema `Celestial-Sea-Dark`, iconos `Green-Blue`, cursor
`Orbian-2.0-Evergreen`, el panel inferior con docklike, 4 escritorios,
atajos y wallpapers.

## Restaurar

```bash
git clone https://github.com/SplashyMorningstar/splashed-xfce-dotfiles-vol1.git
cd splashed-xfce-dotfiles-vol1

# Ajustar las rutas guardadas (/home/user) a tu usuario actual
grep -rIl '/home/user' config local-share | xargs -r sed -i "s#/home/user#$HOME#g"

# Si ya tienes configuración, guárdala antes:
# cp -a ~/.config ~/.config.bak

mkdir -p ~/.themes ~/.icons ~/Wallpapers

cp -a config/.       ~/.config/
cp -a local-share/.  ~/.local/share/
cp -a themes/.       ~/.themes/
cp -a icons/.        ~/.icons/
cp -a wallpapers/.   ~/Wallpapers/
```

Cierra sesión y vuelve a entrar, o recarga:

```bash
xfce4-panel -r && xfdesktop --reload && xfwm4 --replace
```

## Notas

- El panel necesita `xfce4-docklike-plugin` (Arch/CachyOS:
  `xfce4-docklike-plugin-git`).
- `icons/Green-Blue` es la mayor parte del repo (~335 MB).
- Los lanzadores de Aurora y Yapfast apuntan a `~/.local/bin/`, pero los
  AppImage no están incluidos.
- Las posiciones de los iconos se guardan por monitor; en otra pantalla
  pueden cambiar.
