# Runbook primera parte: Despliegue de Entorno de Descarga Multimedia (WSL + yt-dlp)

Este documento describe el proceso para configurar un entorno Linux dentro de Windows para la descarga y post‑procesamiento de audio y vídeo de alta fidelidad, optimizado para reproducción en dispositivos móviles y almacenamiento directo en el sistema de archivos NTFS.

Este documento está escrito en Markdown. Asegúrate de que la extensión del archivo es .md y que lo visualizas en VS Code con la vista Ctrl+Shift+V. Para instalar:
```powershell
winget install -e --id Microsoft.VisualStudioCode
code --install-extension yzhang.markdown-all-in-one
code --install-extension shd101wyy.markdown-preview-enhanced
```
---

## 1. Instalación de la Infraestructura (WSL)

### Obtención e Instalación
La instalación se realiza directamente desde la terminal de Windows. No requiere descarga de instaladores externos.

1. **Habilitar e Instalar:** Abrir PowerShell como Administrador y ejecutar:
```powershell
wsl --install
```
*Nota: Este comando habilita las características de virtualización necesarias e instala la distribución por defecto (si deseas Debian específicamente, se usa `wsl --install -d Debian`).*

2. **Configuración Inicial:**
- Reiniciar el sistema tras la instalación (obligatorio).
- Buscar y abrir **Debian** desde el menú de inicio de Windows.
- Definir un nombre de usuario (ej. `user`) y una contraseña (necesaria para sudo).

3. **Acceso y Sesión:**
Para las siguientes configuraciones, asegúrate siempre de abrir la aplicación **Debian** directamente. Esto te situará automáticamente en el `home` de tu usuario (`/home/user`), donde residirán tus configuraciones y enlaces.


---

## 2. Preparación del Sistema Linux (WSL)

Una vez dentro de la terminal de Linux, ejecuta los siguientes comandos para actualizar el sistema e instalar las dependencias necesarias para procesar multimedia y resolver desafíos de red.

### Actualización de Repositorios y Paquetes
```bash
sudo apt update && sudo apt upgrade -y
```
### Instalación de Dependencias (Audio, Vídeo y JS)
- **FFmpeg:** Motor para procesar y unir flujos de audio/vídeo.
- **Python3:** Intérprete necesario para ejecutar la herramienta.
- **Node.js:** Runtime de JavaScript necesario para descifrar firmas de YouTube y evitar bloqueos.

```bash
sudo apt install ffmpeg python3 nodejs -y
```
---

## 3. Configuración de Interoperabilidad (Enlace Blando)

Para evitar errores de rutas y facilitar el acceso, creamos un enlace blando (symlink) que conecta tu carpeta personal de Linux con las descargas de Windows.

```bash
ln -s /mnt/c/Users/Rodrigo/Downloads ~/descargas_win
```
---

## 4. Instalación de la Herramienta (yt-dlp)

Instalamos el binario directamente desde su repositorio oficial en GitHub para asegurar la máxima compatibilidad.

### Descarga del binario ejecutable
```bash
sudo apt install wget -y

sudo wget https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -O /usr/local/bin/yt-dlp
```
### Asignación de permisos de ejecución
```bash
sudo chmod a+rx /usr/local/bin/yt-dlp
```
---

## 5. Protocolos de Descarga (Comandos Maestros)

> **Nota de ruta:** Todos los archivos se enviarán al enlace blando `~/descargas_win`, que apunta directamente a tu carpeta de Descargas en Windows.

### SECCIÓN AUDIO

*Extracción MP3 + Metadatos + Carátula de alta fidelidad.*

**Opción A: Audio Individual**

*(Ignora playlists si la URL es mixta)*
```bash
yt-dlp --js-runtimes node --no-playlist --sleep-interval 1 --user-agent "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" -x --audio-format mp3 --audio-quality 0 --embed-metadata --embed-thumbnail -o "~/descargas_win/%(title)s.%(ext)s" "URL_AQUÍ"
```

**Opción B: Playlist de Audio**

*(Descarga la lista completa de pistas públicas)*
```bash
yt-dlp --js-runtimes node --yes-playlist --sleep-interval 1 --user-agent "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" -x --audio-format mp3 --audio-quality 0 --embed-metadata --embed-thumbnail -o "~/descargas_win/%(title)s.%(ext)s" "URL_AQUÍ"
```

---

### SECCIÓN VÍDEO

*Máxima Calidad + Contenedor MKV + Audio Hi-Fi.*

**Opción C: Vídeo Individual**

*(Descarga el mejor flujo de vídeo y audio disponible)*
```bash
yt-dlp --js-runtimes node --no-playlist --sleep-interval 1 --user-agent "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" -f "bestvideo+bestaudio/best" --merge-output-format mkv -o "~/descargas_win/%(title)s.%(ext)s" "URL_AQUÍ"
```

**Opción D: Playlist de Vídeo**

*(Descarga todos los vídeos de la lista en formato MKV)*
```bash
yt-dlp --js-runtimes node --yes-playlist --sleep-interval 1 --user-agent "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" -f "bestvideo+bestaudio/best" --merge-output-format mkv -o "~/descargas_win/%(title)s.%(ext)s" "URL_AQUÍ"
```
---

## 6. Automatización y Atajos (Alias)

Para evitar la escritura manual de comandos extensos y reducir errores de sintaxis, se han configurado alias semánticos en el archivo de configuración de la shell (`~/.bashrc`).

### Configuración de los Alias
En la terminal de Debian ejecutar:
```bash
echo "alias bajar-audio='yt-dlp --js-runtimes node --no-playlist -x --audio-format mp3 --audio-quality 0 --embed-metadata --embed-thumbnail -o \"~/descargas_win/%(title)s.%(ext)s\"'" >> ~/.bashrc

echo "alias bajar-audio-lista='yt-dlp --js-runtimes node --yes-playlist -x --audio-format mp3 --audio-quality 0 --embed-metadata --embed-thumbnail -o \"~/descargas_win/%(title)s.%(ext)s\"'" >> ~/.bashrc

echo "alias bajar-video='yt-dlp --js-runtimes node --no-playlist -f \"bestvideo+bestaudio/best\" --merge-output-format mkv -o \"~/descargas_win/%(title)s.%(ext)s\"'" >> ~/.bashrc

echo "alias bajar-video-lista='yt-dlp --js-runtimes node --yes-playlist -f \"bestvideo+bestaudio/best\" --merge-output-format mkv -o \"~/descargas_win/%(title)s.%(ext)s\"'" >> ~/.bashrc

source ~/.bashrc
```


### Guía de Uso de los Alias

Una vez configurados, el flujo de trabajo se simplifica drásticamente. El uso de **comillas dobles** en la URL es obligatorio para evitar que Linux malinterprete caracteres especiales (como `&` o `?`).

| Escenario | Comando a ejecutar |
| :--- | :--- |
| **Una sola canción** | `bajar-audio "URL_DEL_VIDEO"` |
| **Playlist de canciones** | `bajar-audio-lista "URL_DE_LA_LISTA"` |
| **Un solo vídeo** | `bajar-video "URL_DEL_VIDEO"` |
| **Playlist de vídeos** | `bajar-video-lista "URL_DE_LA_LISTA"` |

---

## 7. Notas y Buenas Prácticas

- **Optimización de Disco:** Ejecuta periódicamente comandos de mantenimiento sobre el archivo .vhdx si el espacio en Windows se ve comprometido.
- **Node.js:** Mantener Node.js actualizado para asegurar que el descifrado de firmas de YouTube no quede obsoleto.
- **Rutas:** Al usar comillas en la ruta de salida, asegúrate de que el shell expanda correctamente la tilde (~) o utiliza la ruta absoluta.

---

## 8. Mantenimiento y Troubleshooting

### Resetear contraseña de Linux
Si olvidas la contraseña de sudo, abre PowerShell y ejecuta:
```powershell
wsl -u root
```
```bash
passwd rodrigo
```
### Actualizar la herramienta
Si YouTube cambia sus protocolos, actualiza el binario:
```bash
sudo yt-dlp -U
```
### Error de "No supported JavaScript runtime"
Asegúrate de tener instalado Node.js (node -v). Si el error persiste, utiliza explícitamente el parámetro --js-runtimes node.

---

## 9. Glosario Técnico de Parámetros

Esta sección detalla la lógica detrás de cada modificador utilizado en los protocolos de descarga para facilitar ajustes futuros.

| Parámetro | Función y Justificación Técnica |
| :--- | :--- |
| `--js-runtimes node` | Obliga al motor a usar Node.js para procesar el código JS de la plataforma, evitando bloqueos por firmas digitales. |
| `-f "bestvideo+bestaudio/best"` | Selector de formato. Prioriza la máxima resolución de vídeo y el bitrate más alto de audio antes de fusionarlos. |
| `--merge-output-format mkv` | Indica a FFmpeg que utilice el contenedor Matroska, el más versátil para mantener múltiples pistas y metadatos sin re-codificar. |
| `-x`, `--extract-audio` | Desecha el flujo de vídeo tras la descarga, activando el post-procesador de audio. |
| `--audio-format mp3` | Realiza la transcodificación a MPEG Layer 3, garantizando compatibilidad universal en cualquier reproductor. |
| `--audio-quality 0` | Configura el codificador LAME en modo V0 (Variable Bitrate), obteniendo la mejor relación fidelidad/peso (aprox. 245 kbps). |
| `--embed-metadata` | Inyecta metadatos atómicos (ID3v2). Esencial para que el reproductor reconozca Autor, Título y Álbum. |
| `--embed-thumbnail` | Incrusta la imagen de miniatura en el archivo (AtomicParsley/FFmpeg). Permite la visualización de carátulas en el móvil. |
| `--sleep-interval 1` | Introduce un retardo aleatorio entre descargas de una lista para mimetizar el comportamiento humano y evitar baneos de IP. |
| `--user-agent "..."` | Suplanta la identidad del navegador (Chrome en Windows). Evita que el servidor identifique la conexión como un script automatizado. |
| `--no-playlist` | Fuerza al sistema a procesar exclusivamente el vídeo del enlace, ignorando el resto de la lista si la URL pertenece a un Mix. |
| `--yes-playlist` | Habilita el modo recursivo para descargar todos los elementos vinculados a un ID de lista de reproducción. |
| `-o "~/descargas_win/..."` | Define la plantilla de salida. El uso de `%(title)s` automatiza el nombrado de archivos usando el título original del contenido. |

# Runbook Segunda parte opcional: Gestión de Biblioteca Musical con Beets (Docker + WSL2)

Este documento describe el proceso para configurar y operar un entorno de catalogación profesional mediante Docker en **Windows 11 + WSL2 (Debian/Ubuntu)**.

---

## 1. Instalación de la Infraestructura (Docker Desktop)

1. **Instalación:** Descarga e instala **Docker Desktop** para Windows. Marca la casilla **"Use WSL 2 instead of Hyper-V"**.
2. **WSL Integration:** En Docker Desktop > **Settings** > **Resources** > **WSL Integration**, activa tu distribución (**Debian**).
3. **Verificación:** Abre la terminal de Debian y ejecuta `docker --version`.

---

## 2. Configuración Inicial (Solo una vez)

```bash
mkdir -p ~/beets/config
nano ~/beets/config/config.yaml
```

**Contenido del `config.yaml`:**
```yaml
directory: /music
library: /config/musiclibrary.db
import:
    move: no          # Mantiene el archivo en la ruta original
    write: yes        # Graba los metadatos dentro del archivo
    copy: no          # No crea duplicados
    incremental: no
    languages: es en
plugins: fetchart embedart lastgenre scrub info
embedart:
    auto: yes         # Incrusta la carátula en el audio
fetchart:
    auto: yes         # Descarga carátulas de alta fidelidad
    sources: filesystem coverart albumart amazon google
```

---

## 3. Despliegue del Contenedor

Crea el archivo: `nano ~/beets/docker-compose.yml`

```yaml
services:
  beets:
    image: lscr.io/linuxserver/beets:latest
    container_name: beets
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Madrid
    volumes:
      - ~/beets/config:/config
      - /mnt/c/Users/Rodrigo/Downloads:/downloads  # Entrada
      - /mnt/c/Users/Rodrigo/Music:/music          # Biblioteca
    restart: unless-stopped
```
**Lanzar:** `cd ~/beets && sudo docker compose up -d`

---

## 4. GUÍA RÁPIDA DE CATALOGACIÓN (Copiar y Pegar)

### PASO 1: Importar (Elegir según descarga)

**ESCENARIO A: He bajado UNA canción suelta (Single)**
```bash
sudo docker exec -it beets beet import -A -s /downloads
```

**ESCENARIO B: He bajado un ÁLBUM completo**
```bash
sudo docker exec -it beets beet import -A /downloads
```

### PASO 2: Verificar o Corregir

**COMPROBACIÓN A: Verificar qué se ha guardado (El Chivato)**
```bash
# Si sale una línea con datos, la importación fue un éxito.
sudo docker exec -it beets beet ls -f '$artist - $title (Album: $album) [Art: $art]'
```

**COMPROBACIÓN B: Forzar actualización (Si Beets dice "No files imported")**
```bash
# Úsalo si el archivo ya estaba en la base de datos pero quieres re-procesarlo.
sudo docker exec -it beets beet import -L -s /downloads
```

---

### 5. Automatización y Atajos (Alias de Catalogación)
Para evitar la escritura de comandos de Docker extensos, se han configurado alias semánticos en el archivo `~/.bashrc`.

**Configuración de los Alias:**
En la terminal de Debian, ejecutar:
```bash
echo "alias catalogar-cancion='sudo docker exec -it beets beet import -A -s /downloads'" >> ~/.bashrc
echo "alias catalogar-lista='sudo docker exec -it beets beet import -A /downloads'" >> ~/.bashrc
source ~/.bashrc
```

**Guía de Uso de los Alias:**
El flujo de trabajo se simplifica al usar estos comandos tras realizar una descarga.

| Escenario | Comando a ejecutar | Función Técnica |
| :--- | :--- | :--- |
| **Una sola canción** | `catalogar-cancion` | Importa en modo Singleton (`-s`). |
| **Álbum / Lista** | `catalogar-lista` | Importa agrupando pistas por álbum. |

---

## 6. Conceptos para no perderse

### ¿Qué hace Beets bajo el capó?
Beets genera una **huella acústica** (AcoustID) del sonido. No se fía del nombre del archivo; "escucha" la canción y la busca en la base de datos para obtener los datos oficiales.

### Glosario de Teclas (Si el comando se detiene):
* **`A` (Apply):** Todo correcto, aplica cambios y descarga carátula.
* **`U` (Use as-is):** No ha encontrado nada bueno, deja el archivo como está.
* **`S` (Skip):** Pasa de esta canción por ahora.
* **`E` (Enter search):** Pulsa `E` y escribe el "Artista Canción" real si Beets no lo encuentra.

---

## 7. Mantenimiento Rápido

* **Ver metadatos técnicos:** `sudo docker exec -it beets beet info [Nombre de la canción]`
* **Borrar base de datos (Reset total):** `sudo docker exec -it beets rm /config/musiclibrary.db`
* **Listar todo lo catalogado:** `sudo docker exec -it beets beet ls`

## PARTE 3: Gestión de la Sesión (Encendido y Apagado)

WSL y Docker consumen recursos significativos de RAM. Sigue este protocolo para liberar tu sistema al terminar.

### 1. Protocolo de Apagado Limpio
Cierra el entorno siguiendo este orden para evitar corrupción de la base de datos:

1. **Detener Contenedores (Debian):**
   ```bash
   cd ~/beets && sudo docker compose stop
   ```
2. **Apagar Instancia WSL (PowerShell de Windows):**
   ```powershell
   wsl --terminate Debian
   ```
   *(O `wsl --shutdown` para apagar todo el motor de Linux).*
3. **Cerrar Docker Desktop:** Clic derecho en el icono de la ballena (bandeja del sistema) > **Quit Docker Desktop**.

### 2. Protocolo de Inicio
1. Abrir **Docker Desktop** en Windows.
2. Abrir la terminal de **Debian**.
3. Iniciar el servicio:
   ```bash
   cd ~/beets && sudo docker compose up -d
   ```
Si aparece el mensaje *unable to get image 'lscr.io/linuxserver/beets:latest': failed to connect to the docker API at unix:///var/run/docker.sock; check if the path is correct and if the daemon is running: dial unix /var/run/docker.sock: connect: no such file or directory* Activar y desactivar Debian en Docker Desktop, Recursos, WSL integration.

Ejecutar y comprobar que existe y los permisos son *srw-rw---- 1 root docker*

```bash
   ls -l /var/run/docker.sock
   ```

Volver a ejecutar:
```bash
  cd ~/beets && sudo docker compose up -d
  ```


## 4. Mantenimiento y Emergencias
* **Comprobación rápida (El Chivato):** `sudo docker exec -it beets beet ls -f '$artist - $title (Album: $album) [Art: $art]'`.
* **Forzar actualización (Botón de pánico):** `sudo docker exec -it beets beet import -L -s /downloads`.
* **Actualizar motor de descarga:** `sudo yt-dlp -U`.
* **Reset total de base de datos:** `sudo docker exec -it beets rm /config/musiclibrary.db`.