# Ruby-Shell
**Ruby Shell** es una shell Wayland ligera y modular para MangoWC, escrita para Artix y Gentoo con OpenRC. Cubre barra, launcher, OSD, notificaciones y paneles vía `mmsg`, sin depender de un escritorio completo.

# Ruby Shell + MangoWC (Artix Linux / Gentoo)

Documentación de la configuración actual de MangoWC en Artix Linux con OpenRC y del plan para construir **Ruby Shell**, una shell de escritorio Wayland ligera, modular y optimizada para MangoWC.

> **Estado del proyecto: en desarrollo.**
> Ruby Shell todavía no existe como código. La Fase 0 (base limpia) sigue en progreso y se irá documentando aquí a medida que avance.

- **Shell objetivo:** Ruby Shell.
- **Compositor objetivo:** MangoWC (`mangowm-git`).
- **Sistemas soportados:** Artix Linux con OpenRC (principal) y Gentoo con OpenRC (también funciona con MangoWC).

---

## Estado actual

- MangoWC `mangowm-git 0.18.4-1` sobre Wayland/Artix OpenRC.
- Configuración independiente: sin shell externa, sin barra ni launcher de terceros.
- Monitor principal: `eDP-1` a 1920×1080@60.001.
- `mango -p` valida la configuración y `mmsg dispatch reload_config` funciona.
- Alacritty `0.17.0` con tema **Liquid Glass** y opacidad `0.7`.
- Blur, animaciones, gaps, bordes, tags, gestos y keybinds activos.

## Estructura

```text
~/.config/mango/
├── config.conf
├── conf.d/
│   ├── core.conf
│   ├── keybinds.conf
│   ├── personal-appearance.conf
│   └── personal-general.conf
└── README.md
