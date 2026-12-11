<div align="center">
  <img src="wallpapers/wallhaven-zp2o2g.png" alt="Fondo de escritorio incluido en el repo" width="100%"/>
</div>

<h1 align="center">Splashed XFCE Dotfiles — Vol. 1</h1>

<p align="center">
Mi rice de XFCE: tema, iconos, cursor, panel, atajos y wallpapers.<br/>
Solo archivos de configuración, sin scripts ni instaladores.
</p>

---

## 📑 Índice

- [Qué incluye](#qué-incluye)
- [Tema](#tema)
- [Iconos](#iconos)
- [Cursor](#cursor)
- [Panel](#panel)
- [Ventanas y escritorios](#ventanas-y-escritorios)
- [Terminal](#terminal)
- [Atajos](#atajos)
- [Wallpapers](#wallpapers)
- [Créditos](#créditos)

---

## 🧩 Qué incluye

| Componente | Configuración |
| --- | --- |
| Tema GTK | `Celestial-Sea-Dark` (incluye variantes Aliz, Azul, Pueril y Sea) |
| Iconos | `Green-Blue` |
| Cursor | `Orbian-2.0-Evergreen` |
| Panel | XFCE inferior con docklike, Whisker Menu, reloj, audio y CPU |
| Terminal | Kitty con JetBrainsMono Nerd Font |
| Navegador | LibreWolf por defecto |
| Wallpapers | 3 fondos en 3840×2160 |

---

## 🎨 Tema

El tema activo es `Celestial-Sea-Dark`. En `themes/` están también las variantes completas `Celestial-Aliz`, `Celestial-Azul` y `Celestial-Pueril`, en versiones normal, Light, Dark, hdpi y xhdpi.

Incluye estilos para GTK 2/3/4, xfwm4, metacity, openbox, plank, unity, cinnamon, gnome-shell y labwc.

## 🖼️ Iconos

`Green-Blue` es el tema de iconos completo, con todos sus tamaños y el set de cursores. Es la parte más pesada del repo (~335 MB).

## 🖱️ Cursor

`Orbian-2.0-Evergreen`, incluido en `icons/`, con sus tamaños y variantes.

## 🧱 Panel

El panel está abajo, mide 34 px y usa modo oscuro. Plugins, de izquierda a derecha: Whisker Menu, docklike, separadores, cpugraph, control de volumen, reloj, power manager y acciones.

El dock tiene fijadas: LibreWolf, Vesktop, Feishin, Kitty y Thunar. La configuración está en `config/xfce4/panel/docklike-23.rc`.

## 🪟 Ventanas y escritorios

- 4 escritorios.
- Título de ventana centrado y ancho completo.
- Botones `O|SHMC` (menú, ocultar, minimizar, maximizar, cerrar).
- `xfwm4` con el tema `Default`, que toma los colores de Celestial-Sea-Dark.

## 💻 Terminal

Kitty con JetBrainsMono Nerd Font a 9 pt, opacidad 0.8, tabs tipo powerline y `Ctrl+Insert`/`Shift+Insert` para copiar y pegar.

## ⌨️ Atajos

| Atajo | Acción |
| --- | --- |
| `Alt+F1` | Menú de aplicaciones |
| `Alt+F2` / `Alt+F3` / `Super+R` | Buscar aplicaciones (Appfinder) |
| `Ctrl+Alt+T` | Terminal (Kitty) |
| `Ctrl+Alt+F` / `Super+E` | Thunar |
| `Ctrl+Alt+L` | Bloquear sesión |
| `Ctrl+Alt+Supr` | Cerrar sesión |
| `Ctrl+Shift+Esc` | Monitor de sistema |
| `Ctrl+Alt+Esc` | xkill |
| `Impr Pant` | Captura de pantalla |
| `Alt+Impr Pant` | Captura de la ventana activa |
| `Shift+Impr Pant` | Captura de una región |
| `Super+P` | Configuración de pantallas |
| `Alt+Super+S` | Lector de pantalla Orca |

Los atajos completos están en `config/xfce4/xfconf/xfce-perchannel-xml/xfce4-keyboard-shortcuts.xml`.

## 🖼️ Wallpapers

Tres fondos 4K de [Wallhaven](https://wallhaven.cc):

- `wallhaven-zp2o2g.png` (el activo)
- `wallhaven-qr5g5d.jpg`
- `wallhaven-qr5ld5.jpg`

---

## 🙏 Créditos

- Wallpapers: [Wallhaven](https://wallhaven.cc).
- Fuente: [JetBrainsMono Nerd Font](https://github.com/ryanoasis/nerd-fonts).
- Tema, iconos y cursor: incluidos en este repo; los créditos originales pertenecen a sus autores.
