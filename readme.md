🖥️ HDMI/EDID Fix — Linux Mint

Diagnóstico y solución de un problema de detección de HDMI en Linux Mint (Cinnamon), donde el puerto reportaba disconnected a pesar de tener el cable conectado, debido a una lectura de EDID corrupta.

📋 Contexto

Al conectar un monitor externo vía HDMI, el sistema no reconocía la señal. xrandr mostraba el output HDMI-1 como disconnected, aunque el monitor recibía alimentación eléctrica y encendía.

🔍 Diagnóstico
Corrí xrandr y confirmé que HDMI-1 figuraba como disconnected.
Reconecté el cable con dmesg -w corriendo en paralelo para ver los logs del kernel en tiempo real.
En los logs apareció repetidamente:

EDID block 0 is all zeroes

Esto confirmó que el puerto sí detecta la conexión física (hotplug), pero falla al leer los datos EDID del monitor (la información que el monitor le pasa al sistema sobre sus resoluciones, refresh rates, etc.).

❌ Descarte de causas
Probé 2 cables HDMI distintos → mismo resultado → se descartó el cable como causa.
Confirmé que el monitor recibía señal eléctrica (se prendía) pero no mostraba imagen.
✅ Solución

Como el EDID venía corrupto, la lectura automática de resolución no funcionaba. La solución fue bypasear esa lectura creando el modo de video manualmente:

xrandr --newmode "1920x1080_60.00" 173.00 1920 2048 2248 2576 1080 1083 1088 1120 -hsync +vsync
xrandr --addmode HDMI-1 "1920x1080_60.00"
xrandr --output HDMI-1 --mode "1920x1080_60.00"

Con esto, el monitor mostró imagen correctamente.

💡 Nota: el modo 1920x1080_60.00 queda persistente durante la sesión de X (no se borra solo), pero puede resetearse al reiniciar sesión — por eso conviene tener los 3 comandos completos a mano o automatizados (ver siguiente sección).

⚙️ Automatización (autostart)

Para no tener que correr los comandos manualmente cada vez que se reinicia el sistema, se armó un script que se ejecuta automáticamente al iniciar sesión en Cinnamon.

1. Crear carpeta para el script

mkdir -p ~/.config/autostart-scripts

2. Crear el script

nano ~/.config/autostart-scripts/fix-hdmi.sh

Contenido → ver fix-hdmi.sh

3. Dar permisos de ejecución

chmod +x ~/.config/autostart-scripts/fix-hdmi.sh

4. Crear carpeta de autostart de Cinnamon

mkdir -p ~/.config/autostart

5. Crear el archivo .desktop

nano ~/.config/autostart/fix-hdmi.desktop

Contenido → ver fix-hdmi.desktop

🔄 Aplicando el mismo fix a una TV

Mismo síntoma (disconnected + EDID block 0 is all zeroes) al conectar una TV por HDMI. Se aplicó la misma solución manual, adaptando el nombre del output/modo según corresponda (xrandr para verificar el nombre exacto del puerto antes de correr los comandos).

🧠 Qué aprendí
A diferenciar un problema de cable/hardware de uno de negociación de EDID usando dmesg -w en tiempo real durante la reconexión.
Que xrandr permite bypasear por completo la detección automática de resolución creando modos de video a mano.
A automatizar un fix a nivel de sesión gráfica con autostart-scripts + .desktop en Cinnamon, sin tocar configuración a nivel de sistema.
🛠️ Herramientas usadas
xrandr
dmesg
Cinnamon autostart (~/.config/autostart)
