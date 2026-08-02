markdown
# 🖥️ Fixing a Broken HDMI/EDID Connector on Linux Mint

![Linux](https://img.shields.io/badge/Linux-Mint%2022.3-87CF3E?style=flat-square&logo=linuxmint&logoColor=white)
![Kernel](https://img.shields.io/badge/Kernel-i915%2FIntel-blue?style=flat-square&logo=linux&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Status](https://img.shields.io/badge/Status-Resolved-success?style=flat-square)

> Diagnóstico y solución de un monitor externo que Linux se negaba a reconocer — aunque **funcionaba perfecto**.

---

## 📋 El síntoma

Conecto un monitor externo por HDMI a mi netbook (Intel i5-1035G1, Linux Mint 22.3 Cinnamon) y:

- `xrandr` dice que `HDMI-1` está **`disconnected`**.
- La imagen igual aparece en el monitor.
- Cualquier app en pantalla completa termina renderizada en la pantalla chica del netbook, sin importar dónde esté la ventana.

Un clásico caso de "el sistema no me cree lo que estoy viendo con mis propios ojos".

---

## 🔍 Fase 1 — Diagnóstico: EDID roto

El primer sospechoso: el **EDID** (los datos que el monitor le manda a la compu para identificarse: resolución, fabricante, modos soportados).

```bash
dmesg -w
```

**Hallazgo:**

EDID block 0 is all zeroes


El puerto detecta el *hotplug* (que algo se conectó) pero no logra leer los datos del monitor. Se descartó el cable probando con dos unidades distintas — mismo resultado. Confirmado: el problema es de comunicación EDID, no físico.

---

## 🛠️ Fase 2 — Bypass de EDID con xrandr

Si el sistema no puede *leer* el modo de video, se lo **inyectamos a mano**:

```bash
# Crear un modo de video custom (1920x1080 @ 60Hz)
xrandr --newmode "1920x1080_60.00" 173.00 1920 2048 2248 2576 1080 1083 1088 1120 -hsync +vsync

# Asociarlo al conector HDMI
xrandr --addmode HDMI-1 "1920x1080_60.00"

# Activarlo, extendiendo el escritorio a la derecha del netbook
xrandr --output HDMI-1 --mode "1920x1080_60.00" --right-of eDP-1 --primary
```

| Flag | Qué hace |
|---|---|
| `--right-of eDP-1` | Extiende el escritorio (monitor a la derecha del netbook) en vez de superponerlos |
| `--primary` | Marca el monitor externo como pantalla principal |

### Automatización

Para no correrlo a mano cada vez, se armó un script + entrada de autostart:

~/.config/autostart-scripts/fix-hdmi.sh ← el script de arriba
~/.config/autostart/fix-hdmi.desktop ← lo dispara al iniciar sesión en Cinnamon


✅ **Resultado parcial:** el monitor ya se veía bien y con la resolución correcta.

---

## 🕳️ Fase 3 — El bug que xrandr no explicaba

Con todo aparentemente resuelto, apareció un segundo síntoma más esquivo: las ventanas en **pantalla completa** (Brave, reproductores de video) ignoraban el monitor externo y se renderizaban con el tamaño de la pantalla del netbook — aunque `xrandr` mostraba el layout perfecto.

> `xrandr` reporta lo que **vos** configuraste. Pero Cinnamon/Muffin (el gestor de ventanas) puede estar mirando otra fuente de verdad: el **estado real del conector a nivel de kernel**.

### Investigando con debugfs (driver i915/Intel)

```bash
sudo cat /sys/kernel/debug/dri/1/i915_display_info | grep -A 5 "HDMI"
```

**Hallazgo clave:**

[CONNECTOR:278:HDMI-A-1]: status: disconnected


Ahí estaba: por más que `xrandr` mostrara todo andando, el **kernel** seguía convencido de que el conector estaba desconectado. Cinnamon le creía al kernel, no a `xrandr`.

---

## ✅ Fase 4 — Forzando el estado a nivel de kernel

```bash
sudo bash -c 'echo on > /sys/kernel/debug/dri/1/HDMI-A-1/force'
```

Seguido de un reinicio del entorno gráfico (sin cerrar sesión):

Ctrl + Alt + Esc # atajo de Cinnamon para recargar el gestor de ventanas


**Resultado:** pantalla completa funcionando correctamente en el monitor externo. 🎉

---

## 🔒 Fase 5 — Haciéndolo permanente

El archivo de `debugfs` es virtual: se resetea en cada reinicio. Para persistirlo, un servicio de `systemd` que lo aplica **antes** de que arranque el entorno gráfico:

```bash
sudo nano /etc/systemd/system/force-hdmi.service
```

```ini
[Unit]
Description=Forzar conector HDMI-A-1 como conectado
Before=display-manager.service
DefaultDependencies=no

[Service]
Type=oneshot
ExecStart=/bin/bash -c 'echo on > /sys/kernel/debug/dri/1/HDMI-A-1/force'
RemainAfterExit=yes

[Install]
WantedBy=sysinit.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable force-hdmi.service
```

El `Before=display-manager.service` es la parte crítica: el conector tiene que quedar forzado **antes** de que Xorg/Cinnamon lean su estado, o el fix no sirve de nada.

---

## 🧠 Lo que me llevo de este troubleshooting

1. **`xrandr` no es la única fuente de verdad.** Podés forzar un modo ahí y aun así tener un componente del sistema (el gestor de ventanas) mirando el estado real del kernel para otras decisiones.
2. **`debugfs` (`/sys/kernel/debug/dri/`) permite inspeccionar y forzar el estado real de los conectores** a nivel de driver — mucho más bajo nivel que cualquier herramienta gráfica.
3. **El orden de arranque importa.** Un fix que funciona "en caliente" puede no servir de nada si se aplica después de que el componente que lo necesita ya arrancó — de ahí el `Before=display-manager.service`.

---

## 🗂️ Estructura del repo

.
├── README.md
├── fix-hdmi.sh # Script de xrandr (autostart de Cinnamon)
├── fix-hdmi.desktop # Entrada de autostart
└── force-hdmi.service # Servicio systemd (fix a nivel de kernel)


---

*Aplicando la misma solución a una TV con el mismo síntoma de EDID roto — actualización próximamente.*
