Problema con el HDMI Y un monitor en linux

Al conectar un monitor externo por HDMI a una netbook (i5-1035G1, Linux Mint 22.3 Cinnamon), aparecían dos síntomas encadenados:

HDMI-1 figuraba como disconnected en xrandr pese a estar físicamente conectado, con error EDID block 0 is all zeroes en dmesg (EDID roto/no legible).
Incluso forzando el modo con xrandr, las apps en pantalla completa (Brave, etc.) se renderizaban en la pantalla del netbook en vez del monitor externo.
Paso a paso

1. Diagnóstico inicial (EDID roto)

bash
dmesg -w

→ detectó EDID block 0 is all zeroes. Se descartó el cable probando con dos distintos.

2. Forzar modo de video con xrandr (bypass de EDID)

bash
xrandr --newmode "1920x1080_60.00" 173.00 1920 2048 2248 2576 1080 1083 1088 1120 -hsync +vsync
xrandr --addmode HDMI-1 "1920x1080_60.00"
xrandr --output HDMI-1 --mode "1920x1080_60.00" --right-of eDP-1 --primary

--right-of eDP-1 extiende el escritorio en vez de superponer pantallas; --primary marca el monitor externo como principal.

3. Automatización con autostart
Script guardado en ~/.config/autostart-scripts/fix-hdmi.sh + .desktop en ~/.config/autostart/ para que Cinnamon lo corra al iniciar sesión.

4. Segundo bug: fullscreen se iba a la pantalla equivocada
Diagnóstico con debugfs de i915:

bash
sudo cat /sys/kernel/debug/dri/1/i915_display_info | grep -A 5 "HDMI"

→ reveló que a nivel de kernel el conector HDMI-A-1 seguía en estado disconnected, aunque xrandr mostraba todo bien. Cinnamon/Muffin usa ese estado real del kernel (no solo lo que xrandr reporta) para decidir dónde poner el fullscreen.

5. Fix a nivel de kernel

bash
sudo bash -c 'echo on > /sys/kernel/debug/dri/1/HDMI-A-1/force'

Seguido de reinicio de Cinnamon (Ctrl+Alt+Esc).

6. Persistencia con systemd
Servicio /etc/systemd/system/force-hdmi.service con Before=display-manager.service para forzar el conector antes de que arranque el entorno gráfico:

ini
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

Este segundo hallazgo (el fix a nivel kernel vía debugfs) le suma bastante valor técnico al repo — no es algo que se resuelve con la solución típica de "forzar con xrandr" que encontrás en cualquier foro.
