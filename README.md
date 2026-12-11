<div align="center">

<img src="Assets/Square150x150Logo.scale-200.png" alt="Vibra Logo" width="110" height="110" />

# Vibra

**Tu música de YouTube Music, en Windows 11 y en Android.**  
Rápida, fluida, con Automix inteligente, letras palabra por palabra, modo ambiente y música que pasa de un dispositivo a otro.

[![Windows](https://img.shields.io/badge/Windows_11-0078D4?style=for-the-badge&logo=windows11&logoColor=white)](https://github.com/vbr-builds/vbr-dist-7k9x/releases/latest)
[![Android](https://img.shields.io/badge/Android_8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#-android-80-o-superior)
[![Licencia](https://img.shields.io/badge/Licencia-GPL--3.0-2ea44f?style=for-the-badge)](#-licencia-y-créditos)

<br />

**🖥️ Windows 11 (x64) · versión 0.14.0**  
[![Descargar Instalador](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Descargar_Instalador_(Setup.exe)-FF5A52?style=for-the-badge)](https://github.com/vbr-builds/vbr-dist-7k9x/releases/latest/download/Vibra-Setup-0.14.0.exe)
&nbsp;&nbsp;
[![Descargar Portable](https://img.shields.io/badge/%F0%9F%93%A6_Versi%C3%B3n_Portable_(.zip)-2D333B?style=for-the-badge)](https://github.com/vbr-builds/vbr-dist-7k9x/releases/latest/download/Vibra-0.14.0-win-x64.zip)

**📱 Android 8.0 o superior · versión 0.19.0**  
[![Descargar APK](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Descargar_APK_(Android)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/vbr-builds/vbr-dist-7k9x/releases/download/android-v0.19.0/Vibra-0.19.0.apk)

</div>

---

## ✨ ¿Qué hace especial a Vibra?

> Todo lo de esta lista existe en Windows y en Android, salvo lo marcado con 🖥️ (solo Windows) o 📱 (solo Android).

### 🎚️ Audio hecho para disfrutar
* **Automix inteligente con igualación de BPM:** Analiza la curva de energía, el volumen real y el tempo (BPM) de cada canción en segundo plano. Salta silencios iniciales y finales, detecta cuándo cae la energía en *outros* largos, alinea los tiempos entre pistas de ritmo cercano y nivela el volumen. La barra de tiempo marca dónde se mezcla con la siguiente y una pastilla muestra el BPM mientras suena la mezcla.
* **Formato exclusivo `.vbr` para modo sin conexión:** Las descargas y la caché se guardan en el contenedor propio `.vbr`, que solo Vibra sabe abrir y que se decodifica en memoria RAM al vuelo. Es un formato propio para que otros reproductores no lean los archivos, no un cifrado de seguridad. Un `.vbr` de Windows suena en Android y al revés.
* **Crossfade suave:** Fundido de potencia constante (curva seno/coseno) sin caídas de volumen entre pistas ni cortes en audífonos Bluetooth.
* **Ecualizador de 10 bandas:** Ajustes predefinidos (Rock, Pop, Bajo, Clásica…) que se escuchan al instante, con las mismas bandas en las dos apps.
* **Calidad adaptable:** Elige la calidad del audio según estés en Wi-Fi o en datos móviles. 🖥️ En Windows también hay modo **Automática**, y la pantalla de reproducción muestra el códec y los kbps reales.
* **Saltar silencio y repetir A-B:** Vibra salta el silencio del inicio y del final de las canciones aunque la mezcla esté apagada, y puedes repetir una sección de la canción (A-B) desde el menú de la canción o del modo ambiente.
* **SponsorBlock:** salta las partes de los videos que no son música (introducciones habladas, escenas, finales) con datos de la comunidad. Un aviso te deja volver. Se puede apagar en Ajustes.
* **Temporizador de apagado:** Programa que la música pare sola.
* 🖥️ **Velocidad de reproducción** de `0.75×` a `2×`.

### 🎨 Diseño y personalización
* **Interfaz propia en cada sistema:** 🖥️ Windows 11 con Mica y Fluent; 📱 Android con Material 3 y una barra inferior de cristal con la portada en un disco que muestra el progreso.
* **Temas y apariencia:** 5 temas (Vibra Dinámico, AMOLED puro, Zafiro nocturno, Cristal claro y Personalizado con 12 acentos), nivel de cristal, estilo de la barra de progreso, tipografía (la que elijas se aplica a toda la app), fondo vivo y reducción de movimiento. Puedes compartir un tema con un código o un QR.
* 📱 **5 iconos de la app** para elegir, y **widget** en la pantalla de inicio con lo que suena y sus controles.
* **Pantalla *Reproduciendo ahora*:**
  * **Letras sincronizadas** con relleno progresivo palabra por palabra estilo karaoke (vía LRCLIB, NetEase, YouTube Music y TTML de amll). Haz clic en cualquier verso para saltar a ese segundo exacto, y tradúcelas si quieres. También puedes ver **la pronunciación** bajo cada línea en letras latinas (japonés, coreano, chino en pinyin y ruso), calculada en tu dispositivo.
  * **Tinte ambiental dinámico** extraído del color dominante de la portada y portada viva que reacciona al pausar y al cambiar de canción.
  * **Navegación directa a Álbum y Artista**, con páginas que abren con la imagen a toda pantalla.
* **Modo ambiente con escenas:** convierte la pantalla en un reproductor de ambiente con *Letras en vivo*, *Hi-Fi* (con medidores VU de cada canal), *Vinilo y reloj*, *Póster editorial*, *Fiesta* (para el Jam) y *Noche*. Cada escena tiene sus propios controles, que aparecen al tocar y se ocultan solos.
* 🖥️ **Mini-reproductor flotante (*CompactOverlay*)** con `Ctrl+M`, **controles en la barra de tareas**, icono en la bandeja, atajos globales y **estado de Discord** con lo que escuchas (opcional).
* 📱 **Android Auto y controles del sistema:** me gusta, aleatorio y repetir desde el coche o la pantalla de bloqueo.

### 🎶 Tu música, a tu manera
* **Cola estilo Spotify + Radio inteligente:**
  * Al elegir una canción desde **Buscar**, suena al instante y alimenta automáticamente la cola con la radio de su mismo género y estilo.
  * **"Añadir a la cola"** coloca tus canciones justo a continuación de la que está sonando, respetando el orden en que las elegiste.
  * **Grupo "Agregadas por ti":** lo que añades con *Reproducir a continuación* o *Añadir a la cola* queda en su propio grupo al inicio de la cola, también con aleatorio, control remoto y Jam.
  * **Radio variada:** la radio de una canción no repite la misma cola cada vez y no pone dos canciones seguidas del mismo artista.
  * **Aleatorio inteligente (`✦`):** Mezcla tu cola e intercala sugerencias afines cada pocas canciones.
  * **Repetir uno automático:** si repites la misma canción 3 veces con *Anterior*, Vibra activa *Repetir una*.
* 📱 **Gestos en las listas:** elige qué hace deslizar una canción a la derecha o a la izquierda (siguiente, cola, favorito, descargar).
* **Reconocer canción:** desde Buscar, identifica lo que suena (🖥️ en tu PC, en otras apps; 📱 cerca de ti, con el micrófono mientras escucha) y la reproduce, la pone a continuación o la agrega a la cola.
* **Descargas sin conexión:** Guarda canciones individuales, álbumes o playlists completas para escucharlas sin internet.
* **Estadísticas, mapa de estilos y Match:** mira cuánto escuchas, tus artistas y tu mapa de estilos, y compáralo con un amigo (QR o enlace) para ver qué tan compatibles son.
* **Memoria de sesión:** Si cierras la app, al volver recuerda tu cola, la canción, el segundo exacto y el volumen.
* **Cuenta de Google (100% opcional y cifrada):**
  * Adapta el Inicio y las radios a tus gustos, importa tus *"Me gusta"* y sincroniza los corazones que marques.
  * **Tus playlists de YouTube Music** aparecen en Vibra y las que creas aquí se añaden a tu cuenta como privadas, con sincronización en los dos sentidos.
  * Tus cookies de sesión se guardan cifradas: 🖥️ con **Windows DPAPI** (solo tu usuario de Windows puede leerlas) y 📱 con el **almacén de claves de Android**.

### 📡 Entre tus dispositivos, sin servidores
* **Continuity:** vincula tus equipos una sola vez con un código de 6 dígitos y pasa la música de uno a otro con su cola, la canción y el segundo exacto. Favoritos, recientes y estadísticas se sincronizan por la red local.
* **Control remoto (como Spotify Connect):** desde *Reproducir en* controla otro Vibra (PC, celular o tableta) mientras la música sigue sonando allí: play/pausa, siguiente, anterior, posición, volumen y cola.
* **Jam:** una sesión compartida en tu red local, sin cuentas. Tus amigos entran con un QR, un enlace o eligiéndote en la lista; tú aceptas a cada uno, decides si pueden controlar o solo añadir a la cola, y ves quién agregó cada canción. Si no hay internet, el anfitrión puede compartir sus descargas. 📱 En Android el anfitrión también puede abrir una red Wi-Fi solo local para el Jam.
* **Reproducir en aparatos DLNA:** envía la música a bocinas y televisores compatibles de tu red.

---

## ⌨️ Atajos de teclado (Windows)

| Atajo | Acción |
| :--- | :--- |
| `Espacio` o `Ctrl + Espacio` | Reproducir / Pausar |
| `Ctrl + →` / `Ctrl + ←` | Canción siguiente / Canción anterior |
| `Ctrl + ↑` / `Ctrl + ↓` | Subir / Bajar volumen |
| `Ctrl + F` | Ir al buscador |
| `Ctrl + L` | Abrir / cerrar Letras |
| `Ctrl + Q` | Abrir / cerrar Cola de reproducción |
| `Ctrl + M` | Activar / salir del Mini-reproductor flotante (*Siempre visible*) |
| `Esc` | Cerrar la vista *Reproduciendo ahora* o salir del Mini-reproductor |
| `Ctrl + Alt + P`, `→`, `←`, `↑`, `↓`, `L` | Atajos globales (funcionan con Vibra en segundo plano): Play/Pausa, Siguiente, Anterior, Volumen y Me gusta |
| `Teclas multimedia de Windows` | Play/Pausa, Siguiente, Anterior y controles en pantalla de bloqueo |

---

## 🚀 Instalación y actualizaciones

### 🖥️ Windows 11 (x64)
1. **Con instalador (Recomendado):**
   * Descarga y abre [**`Vibra-Setup-0.14.0.exe`**](https://github.com/vbr-builds/vbr-dist-7k9x/releases/latest).
   * Instala sin pedir permisos de administrador, crea los accesos directos y conserva siempre tu biblioteca y sesión al actualizar.
2. **Portable:** descarga el `.zip`, descomprímelo en una carpeta y abre el ejecutable de Vibra.
3. **Actualizaciones dentro de la app:** cuando salga una versión nueva, Vibra te avisará con una barra en la parte superior (*"Actualizar ahora"*) o desde **Acerca de → Buscar actualizaciones**. Antes de instalar comprueba la firma de la descarga; si no es válida, la borra y no la ejecuta.

> [!TIP]
> **¿Aparece el aviso *"Windows protegió su PC"* (SmartScreen)?**  
> Al ser un proyecto independiente sin certificado comercial de pago, Windows puede mostrar este aviso la primera vez. Solo haz clic en **«Más información»** y luego en **«Ejecutar de todas formas»** (o haz clic derecho en el instalador → *Propiedades* → marca *Desbloquear* antes de abrirlo).

### 📱 Android 8.0 o superior
1. Descarga [**`Vibra-0.19.0.apk`**](https://github.com/vbr-builds/vbr-dist-7k9x/releases/download/android-v0.19.0/Vibra-0.19.0.apk) desde tu teléfono y ábrelo.
2. Si Android te lo pide, permite **instalar apps de orígenes desconocidos** para el navegador o el gestor de archivos que usaste (se pide una sola vez).
3. **Actualizaciones dentro de la app:** en **Ajustes → Acerca de** Vibra busca y descarga la versión nueva, verifica su firma y te pide confirmar la instalación. Android te pedirá el permiso para instalar la primera vez que actualices.

> [!NOTE]
> Los APK de Android están en la lista de [Releases](https://github.com/vbr-builds/vbr-dist-7k9x/releases) con el título *Android X.Y.Z*. La etiqueta *Latest* de GitHub siempre marca la versión de Windows.

---

## 🔒 Privacidad

* **Todo queda en tu dispositivo:** Tu biblioteca, historial, estadísticas, caché de audio y sesión viven solo en tu equipo (🖥️ `%LOCALAPPDATA%\Vibra`; 📱 el almacenamiento privado de la app). Vibra no tiene servidores propios.
* **Sin telemetría ni rastreadores:** Las apps solo se conectan a YouTube Music, a los proveedores públicos de letras (LRCLIB / NetEase), al traductor de Google (solo si traduces una letra: se envía únicamente el texto de esa letra), a SponsorBlock (se pregunta con un fragmento de un hash del video, nunca con el video completo), al servicio de Shazam (solo si usas *Reconocer canción*: se envía únicamente una huella del sonido, no el audio) y a GitHub Releases para comprobar si hay una actualización.
* **Cuenta de Google opcional:** si inicias sesión, tu sesión se guarda cifrada (Windows DPAPI en PC, almacén de claves de Android en el teléfono).
* **Jam y Continuity solo usan tu red local:** no pasan por internet ni por servidores. Los mensajes entre dispositivos vinculados van firmados con una clave compartida que se acuerda al vincular y nunca viaja por la red; esa clave se guarda cifrada. Los amigos de un Jam solo ven la sesión: nunca tus favoritos, historial ni estadísticas.
* **Control de tus datos en Android:** **Ajustes → Privacidad y permisos** muestra el estado de cada permiso, la lista de lo que Vibra conecta y deja borrar el historial de búsqueda, recientes, estadísticas, mapa de estilos y registro de errores. No se pide ningún permiso al abrir la app.
* 🖥️ **Qué usa Vibra de Windows:** detección de llamadas por la actividad del micrófono (sin escuchar) y el estado de Discord, ambos opcionales; **Ajustes → Privacidad** los muestra.

---

## 📄 Licencia y créditos

Distribuido bajo licencia **GPL-3.0**.  
Windows: reimplementación nativa en C# / WinUI 3 (.NET 8). Android: Kotlin y Jetpack Compose. Inspirada en la idea original de [Convx](https://github.com/cosmictaserdev-creator/Convx) para Android.

*Proyecto independiente, no afiliado a YouTube ni a Google.*
