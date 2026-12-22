<div align="center">
  <h1>KASSET — Play Your Side</h1>
  <p><strong>TU MÚSICA. TU ESPACIO.</strong> Reproductor Hi-Fi para Android y Web/PWA basado en el ecosistema e integraciones completas de <strong>Melo v1.6.0</strong> con identidad analógica/cassette de <strong>KASSET</strong>: <strong>YouTube Music</strong>, <strong>Spotify</strong>, <strong>Add-ons / Muzo / JioSaavn</strong>, <strong>Podcasts</strong>, <strong>Audiolibros LibriVox</strong>, <strong>EQ de 10 bandas ISO real</strong>, letras de <strong>6 proveedores</strong>, <strong>Apple Motion Artwork &amp; Canvas HLS/MP4</strong> y salas <strong>Together con NTP</strong>.</p>

  <p>
    <a href="https://github.com/elferdi2024-ship-it/kasset-releases/releases/download/android-latest/KASSET-android.apk"><strong>⬇ Descargar APK Android (v1.6.3)</strong></a> ·
    <a href="https://github.com/elferdi2024-ship-it/kasset-releases/releases/latest"><strong>Ver Notas de Release</strong></a> ·
    <a href="https://kasset.party"><strong>Abrir Web / PWA (kasset.party)</strong></a>
  </p>
</div>

---

## Descarga e Instalación en Android

1. Tocá [**Descargar APK Android (v1.6.3)**](https://github.com/elferdi2024-ship-it/kasset-releases/releases/download/android-latest/KASSET-android.apk) desde tu teléfono.
2. Abrí el archivo `KASSET-android.apk` descargado.
3. Si Android solicita permiso para instalar apps desde tu navegador o gestor de archivos, habilitá **Permitir desde esta fuente** y confirmá **Instalar**.
4. Listo: reproducción con pantalla apagada, controles en pantalla de bloqueo, escaneo automático de música local (`MediaStore`), descargas offline in-app y actualizador automático.

---

## Novedades Destacadas (`v1.6.3` · `versionCode 22`)

- **Ecosistema completo Melo `v1.6.0`**: Spotify, YouTube Music, Add-ons HTTP compatibles, Muzo (`FLAC 24-bit` + `shareYouTubeIds`), JioSaavn (`AAC 320 kbps`), Scrobbling (**Last.fm**, **Libre.fm**, **Sonosphere.fm** y **ListenBrainz** con cola offline Outbox) y **Discord Rich Presence** con vista previa en vivo.
- **Audio DSP real & EQ de 10 bandas ISO**: `31Hz–16kHz`, ±15 dB, bypass ON/OFF y los 10 presets de Melo (`EqualizerPreset.kt`) cableados directamente en Web Audio (`BiquadFilterNode`).
- **Letras de 6 proveedores & Apple Motion Canvas**: **`lrc.red`** (Apple TTML por ISRC) + `BetterLyrics` + `LyricsPlus` (6 espejos) + `Unison` → `LRCLIB` → **`KuGou`**, más carátulas animadas de **Apple Music** (`editorialVideo`) / Tidal / Comunidad con soporte **HLS (`hls.js`)** y fallback MP4.
- **Together global con reloj NTP `ServerClock`**: modal unificado con código QR `/together/:code`, transferencia de host, cola con autoría, selección de menor RTT e histéresis de drift (`DriftTracker`).
- **Podcasts, Audiolibros LibriVox & Páginas de Detalle**: `/podcasts` (YTM), `/audiobooks` (LibriVox / Internet Archive con progreso guardado), `/stats` (Listening Stats), `/artist/:name`, `/album/:name` y `ArtistPickerSheet`.
- **Descargas offline in-app, Radios reales YTM & 4 Looks**: bóveda IndexedDB con formato/bitrate/tamaño/fecha, estilos reales de Radio YTM en la cola, Settings Hub con vistas previas en vivo y temas **`Melo`**, **`Apple`**, **`Google Material 3`** y **`Brutalist`**.

---

## Usar sin Instalar (Web / PWA)

Podés usar **KASSET** directamente desde Chrome, Safari, Edge o Firefox e instalarlo como PWA con caché offline desde [**https://kasset.party**](https://kasset.party).