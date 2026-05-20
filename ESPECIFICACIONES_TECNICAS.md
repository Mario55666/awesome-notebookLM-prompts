# ESPECIFICACIONES TÉCNICAS - DOCUMENTAL IDENTIDADES CULTURALES

## Documento de Referencia Técnica para Producción y Distribución

---

## 1. ESPECIFICACIONES DE CAPTURA (RODAJE)

### 1.1 Cámara Principal

**Modelo:** Sony FX30 (recomendado) O equivalente 4K

```
ESPECIFICACIONES SONY FX30:
├─ Resolución: 4K UHD (3840 x 2160) @ 24p, 25p, 30p
├─ Codéc: XAVC-S (H.264)
├─ Bitrate: 200 Mbps / 100 Mbps
├─ Sensor: Full-frame (35mm) CMOS Exmor RS
├─ Tamaño sensor: 35.86 x 20.36 mm
├─ Factor de zoom: 28-135 mm (en Full-frame)
├─ Sistema óptico: SONY G Master lens
├─ Estabilización: OpticalSteadyShot interno
├─ ISO nativo: 100-32000 (expandible a 102400)
├─ Dynamic Range: S-Log3 / BT.2020
└─ Almacenamiento: Tarjetas de doble XQD
```

**Alternativas Aceptables:**
- Canon EOS R6 Mark II (con módulo RF)
- Nikon Z9
- Panasonic S1H
- RED Komodo (si presupuesto lo permite)

### 1.2 Ópticas

**Kit Principal (3-4 lentes):**

| Lente | Focal | Apertura | Caso de Uso |
|-------|-------|----------|-----------|
| Sony 28-135 f/4 | 28-135mm | f/4 | Lente estándar, versatilidad |
| Samyang 35mm | 35mm | f/1.4 | Entrevistas, bokeh |
| Sigma 24-70mm | 24-70mm | f/2.8 | Cobertura general, B-roll |
| Sony 70-200mm | 70-200mm | f/2.8 | Tomas de distancia, detalle |

**Filtros Obligatorios:**
- ND variable (densidad neutra ajustable)
- Polarizador circular
- UV protector
- Matte box + follow focus (si presupuesto aplica)

### 1.3 Audio - Captura

**Equipo Principal:**

| Equipo | Modelo | Especificación |
|--------|--------|----------------|
| Micrófono inalámbrico | Sennheiser EW 100 Series | Frecuencia: 516-558 MHz |
| Micrófono de mano | Sennheiser MD42 | Cardiode, dinámico |
| Micrófono de solapa (lavalier) | Sennheiser ME2 | Omnidireccional |
| Recorder portátil | Zoom H4n Pro | 4 canales, 24-bit/96kHz |
| Interfaz audio | Focusrite Scarlett 2i4 | USB 2.0, low latency |

**Especificaciones de Grabación:**
- Frecuencia de muestreo: 48 kHz (estándar para video profesional)
- Profundidad de bits: 24-bit (mínimo 16-bit)
- Compresión: Mínima (PCM sin comprimir preferiblemente)
- Niveles: -12dB a -6dB pico (headroom)
- Monitoreo: Auriculares de referencia (Audio-Technica, Shure)

### 1.4 Accesorios de Soporte

```
Estabilización:
├─ Tripode profesional (Manfrotto 645 O equivalente)
├─ Cabezal fluido (velocidad variable)
├─ Dolly/slider (Ikan Flo O similar)
├─ Stabilizer/gimbal (DJI RS4 O Movi Pro)
└─ Monopod para flexibilidad

Iluminación (Para ambiente controlado):
├─ 3x Kits LED bicolor (4x LEDGO 1200 Pro each)
├─ 4x Soft boxes 1x1m
├─ Stands de luz (Avenger C-stand 40")
├─ Flags y reflectores (5 en 1)
└─ Gels / Filtros de color

Otros:
├─ Monitor externo (Atomos Shinobi 5.1")
├─ SSD externo (almacenamiento portátil)
├─ Generador (si no hay acceso a electricidad)
└─ Cables / adapters redundantes
```

---

## 2. FORMATOS Y CODIFICACIÓN

### 2.1 Formato de Grabación en Set

**Recomendado:**
- Formato contenedor: MOV (QuickTime)
- Codéc: ProRes 422 HQ (Apple) ó DNxHR HQX (Avid)
- Resolución: 4K DCI (4096 x 2160) ó UHD (3840 x 2160)
- Frame rate: 24p (cine) ó 25p (broadcast PAL)
- Bitrate: 500+ Mbps
- Color space: Rec. 709 / DCI P3

**Alternativa económica:**
- Codéc: H.264 (XAVC-S)
- Bitrate: 100+ Mbps
- (Menos flexible en post, pero más compresión)

### 2.2 Especificaciones de Master (Post-Producción)

**Master Profesional (Archival):**
```
ProRes 422 HQ Master
├─ Resolución: 4K UHD (3840 x 2160)
├─ Frame rate: 23.976p (o 25p)
├─ Color space: Rec. 709
├─ Bitrate: ~1.2 Gbps
├─ Duración: 20-25 minutos
└─ Tamaño archivo: ~180 GB
```

**Masters de Distribución:**

| Formato | Resolución | Bitrate | Tamaño | Caso de Uso |
|---------|-----------|---------|--------|-----------|
| ProRes 422 HQ | 4K UHD | 1.2 Gbps | 180 GB | Archival |
| H.264 High | Full HD | 15 Mbps | 2.8 GB | YouTube Premium |
| H.264 Medium | Full HD | 8 Mbps | 1.5 GB | YouTube standard |
| H.264 Mobile | 720p | 3 Mbps | 560 MB | Mobile/streaming |

### 2.3 Subtítulos - Especificaciones

**Formato SRT (SubRip):**
```
1
00:00:05,000 --> 00:00:10,000
[Sonido ambiental del mercado]

2
00:00:10,500 --> 00:00:15,000
COMERCIANTE: Buenos días, bienvenidos
a nuestro mercado...
```

**Requisitos:**
- Archivo: .srt (SubRip)
- Encoding: UTF-8
- Incluir: Timecodes precisos, traducción exacta
- Idiomas: Español (nativo), Inglés (traducción)
- Revisión: 2 passes mínimo

**Subtítulos grabados ("burned-in"):**
- Fuente: Arial, sans-serif, 20-24 pt
- Color: Blanco con borde negro
- Posición: Zona inferior (safe area)
- Fondo: Caja semi-transparente (si aplica)

---

## 3. ESPECIFICACIONES DE POST-PRODUCCIÓN

### 3.1 Flujo de Edición

**Software Recomendado:**
- **Primario:** Adobe Premiere Pro 2025+
- **Alternativa:** DaVinci Resolve 19.x+
- **Complementario:** After Effects para motion graphics

**Configuración de Proyecto Premiere:**
```
Nuevo Proyecto
├─ Secuencia
│  ├─ Presets: ARRIRAW 4K 23.976p
│  │  (o Sony UHD 23.976p)
│  ├─ Resolución: 3840 x 2160
│  ├─ Frame rate: 23.976p
│  ├─ Aspecto: 16:9
│  ├─ Campos: Progresivo
│  └─ Color depth: 32-bit float
├─ Configuración de Caché
│  ├─ Scratch disk: SSD rápido (mínimo 1TB)
│  ├─ Media cache: Separado
│  └─ Optimizaciones: Mercury Engine
└─ Preferencias
   ├─ Playback: GPU acceleration
   ├─ Cache: 4 GB mínimo
   └─ Timeline: Snapping ON
```

### 3.2 Color Correction & Grading

**Software:** DaVinci Resolve (Studio)

**Especificaciones de Color:**
```
LUT Base (Look Up Table):
├─ Color Space: Log → Rec. 709
├─ Gamma: Linear → 2.4
├─ Primarias:
│  ├─ Sombras: +5-10 puntos (warmth)
│  ├─ Midtones: -5 saturation (naturales)
│  └─ Highlights: -10 puntos (recovery)
├─ Contrast: +15-20 puntos (cinematic)
└─ Saturation general: +5-10 puntos
```

**Workflow:**
1. Balance inicial (YRGB)
2. Corrección de exposición
3. Grading creativo por escena
4. Ajustes de skin tone
5. Conformidad entre clips

### 3.3 Sound Design & Mixing

**Software:** Adobe Audition / Pro Tools

**Especificaciones de Audio:**

```
Sesión de Mezcla
├─ Frecuencia muestreo: 48 kHz
├─ Profundidad: 24-bit
├─ Pistas:
│  ├─ Dialog (4 pistas)
│  ├─ Foley (2 pistas)
│  ├─ Ambiente (3 pistas)
│  ├─ SFX (4 pistas)
│  ├─ Música (2 pistas estéreo)
│  └─ LFE (subwoofer, opcional)
├─ Loudness (EBU R128):
│  ├─ Integrated: -23 LUFS
│  ├─ Peak: -1.0 dBFS
│  └─ LRA: 1.5 LU mínimo
└─ Master: Stereo + 5.1 Surround (opcional)
```

**Especificaciones de Pistas:**

| Pista | Contenido | Nivel | Equalization |
|-------|----------|-------|--------------|
| Diálogo | Entrevistas, voz | -20dB | LPF 100Hz, HPF 12kHz |
| Música | Banda sonora | -18dB | Mixing creativo |
| Ambiente | Sonido ambiente mercados | -24dB | Natural, EQ mínima |
| Foley | Pasos, movimientos | -22dB | Contexto natural |
| SFX | Efectos especiales | -20dB | Según necesidad |

### 3.4 Motion Graphics & Títulos

**Software:** After Effects / Premiere Pro

**Especificaciones:**

```
Títulos y Gráficos
├─ Fuente: Inter, Lato o similar (sans-serif moderno)
├─ Tamaño: 24-48pt (títulos), 18-32pt (subtítulos)
├─ Color: Blanco (#FFFFFF) sobre fondo
├─ Duración: 3-5 segundos (titles), 2-3 seg (lower third)
├─ Posición: Safe area 20% del borde
├─ Animación: 0.3-0.5s entrada, 0.3s salida
└─ Efectos: Mínimos, mayormente opacidad/escala
```

**Elementos Gráficos:**
- Títulos de inicio/cierre
- Lower thirds con nombre + rol
- Datos/estadísticas en pantalla
- Transiciones entre segmentos
- End cards / créditos finales

---

## 4. ESPECIFICACIONES DE DISTRIBUCIÓN

### 4.1 Exportación para Diferentes Plataformas

#### YouTube

```
Especificaciones YouTube
├─ Resolución: 1920 x 1080 (Full HD) MÍNIMO
│  (Acepta 4K pero requiere más ancho de banda)
├─ Formato: MP4 (H.264)
├─ Bitrate de video: 6-12 Mbps (Full HD recomendado)
├─ Frame rate: 23.976p ó 25p
├─ Audio: AAC-LC, 128-192 kbps, 48 kHz estéreo
├─ Tamaño máximo: 256 GB (por archivo)
├─ Duración máxima: 12 horas
└─ Nota: YouTube transcodifica automáticamente
```

**Configuración FFmpeg para YouTube:**
```bash
ffmpeg -i input.mov \
  -c:v libx264 -preset medium -crf 18 \
  -b:v 8000k -maxrate 10000k -bufsize 20000k \
  -s 1920x1080 -r 23.976 \
  -c:a aac -b:a 192k -ac 2 \
  output_youtube.mp4
```

#### Vimeo

```
Especificaciones Vimeo
├─ Resolución: 1920 x 1080 (Full HD recomendado)
├─ Formato: MP4, MOV, WebM
├─ Bitrate: 8-15 Mbps (variable)
├─ Frame rate: 23.976p - 60p
├─ Audio: 192-256 kbps AAC
├─ Tamaño máximo: 500 MB (plan básico)
└─ Nota: Mejor calidad que YouTube
```

#### Sitio Web Propio

```
Especificaciones Web
├─ Resolución: 1920 x 1080 (primary), 1280 x 720 (fallback)
├─ Formato: MP4 + WebM (multi-codec)
├─ Bitrate: 5 Mbps (adaptativo)
├─ Frame rate: 23.976p
├─ Audio: 128 kbps AAC
├─ Codec: H.264 (mp4), VP9 (webm)
├─ Streaming: HLS (m3u8) adaptativo
├─ DRM: Opcional (si monetización)
└─ CDN: Recomendado (Cloudflare, Akamai)
```

### 4.2 Especificaciones de Archivo Master

**Archival Master (Preservación a largo plazo):**

```
ProRes 422 HQ Master
├─ Resolución: 3840 x 2160 (4K UHD)
├─ Frame rate: 23.976p
├─ Color space: Rec. 709 + XYZ matrices
├─ Duración: ~23 minutos
├─ Bitrate: ~1.2 Gbps
├─ Tamaño estimado: 200-250 GB
├─ Almacenamiento: 2x RAID-6 (backup)
└─ Formato: MOV (QuickTime)
```

**Especificaciones de Archivo Master con Video:**
- Codec: Apple ProRes 422 HQ
- Container: MOV (QuickTime)
- Color Profile: Rec. 709
- Audio Tracks: 4 (Stereo, Mono L, Mono R, 5.1 Mix)
- Timecode: Drop frame 23.976
- Metadata: Embedded (title, copyright, etc.)

---

## 5. ALMACENAMIENTO Y BACKUP

### 5.1 Infraestructura de Almacenamiento

```
Sistema de Almacenamiento Recomendado
├─ Working Storage (Edición)
│  ├─ SSD NVMe: 2TB (caché de proyecto)
│  ├─ Velocidad: 3,000+ MB/s lectura
│  └─ Redundancia: Única
├─ Media Storage (Rushes)
│  ├─ HDD externo: 8-10TB
│  ├─ RAID-1 (espejo)
│  └─ Conexión: USB 3.1 / Thunderbolt
├─ Archive Storage (Backup)
│  ├─ HDD externo: 4TB x 2
│  ├─ Backup mensual de masters
│  └─ Almacenamiento seguro (físico)
└─ Cloud Backup
   ├─ Servicio: AWS S3 / Google Drive
   ├─ Costo: ~$20-50/mes para archivos
   └─ Sync: Semanal de archivos críticos
```

### 5.2 Protocolo de Backup

**3-2-1 Rule:**
- 3 copias de archivos críticos
- 2 medios de almacenamiento diferentes
- 1 copia offsite (nube o remota)

**Calendario de Backup:**
- **Diario:** Working files (incremental)
- **Semanal:** Master files (full)
- **Mensual:** Archive storage (verificación)

**Tareas de Mantenimiento:**
- Verificación de integridad (checksums)
- Test de recuperación trimestral
- Reemplazo de drives según ciclo de vida

---

## 6. CONECTIVIDAD Y RED

### 6.1 Requisistos de Ancho de Banda

**Para Distribución/Upload:**

| Plataforma | Tamaño | Tiempo Upload | Ancho Requerido |
|-----------|--------|---------------|-----------------|
| YouTube (1080p) | 2.8 GB | 1-2 horas | 4-8 Mbps |
| Vimeo (1080p) | 3 GB | 1-2 horas | 5-10 Mbps |
| Sitio web | 2.5 GB | 1 hora | 6-8 Mbps |
| Backup cloud | 200 GB | 24-48 horas | 2-5 Mbps continuous |

### 6.2 Recomendaciones de Conectividad
- **Mínimo:** 10 Mbps para edición remote
- **Recomendado:** 100+ Mbps local area network
- **Para streaming 4K:** 25+ Mbps

---

## 7. ESPECIFICACIONES DE SITIO WEB

### 7.1 Infraestructura Web

```
Hosting & Dominio
├─ Proveedor: AWS / Digital Ocean / Kinsta
├─ Tipo: Managed WordPress hosting
├─ Plan: Mínimo 2GB RAM, 50GB SSD
├─ Uptime SLA: 99.9%
├─ Dominio: .pe (preferido) O .com
└─ SSL: Let's Encrypt (gratuito)
```

### 7.2 Plugins & Herramientas Recomendadas

```
WordPress Stack Recomendado
├─ Builder: Elementor Pro OR Divi
├─ Video Player: JW Player OR Vimeo native
├─ Performance: WP Super Cache OR W3 Total Cache
├─ SEO: Yoast SEO OR Rank Math
├─ Analytics: MonsterInsights (GA4)
├─ Seguridad: Wordfence OR iThemes Security
└─ Backup: UpdraftPlus OR BackWPup
```

### 7.3 Velocidad y Performance

**Benchmarks objetivos:**
- Página inicial: <2 segundos carga
- Página de video: <3 segundos
- Métrica LCP (Largest Contentful Paint): <2.5s
- Métrica CLS (Cumulative Layout Shift): <0.1
- Métrica FID (First Input Delay): <100ms

**Optimizaciones:**
- Imágenes WebP con fallback JPG
- Lazy loading de contenido
- CDN para contenido estático
- Minificación de CSS/JS

---

## 8. SEGURIDAD Y DERECHOS DE AUTOR

### 8.1 Protección de Contenido

```
Medidas de Seguridad
├─ DRM (Digital Rights Management): Opcional
│  ├─ Widevine (Google)
│  ├─ PlayReady (Microsoft)
│  └─ FairPlay (Apple)
├─ Watermarking: Considerado si monetización
├─ Access Control: IP whitelist / geofencing
└─ Monitoreo: Menciones web, copias no autorizadas
```

### 8.2 Gestión de Derechos

**Elementos a Licenciar:**
- Música (sincronización + mecanografiado)
- Imágenes (stock, si aplica)
- Testimonios/derecho de imagen (participantes)
- Nombres/logotipos comerciantes

**Documentación requerida:**
- Consentimiento informado (participantes)
- Licencias de música (chumbnail)
- Contratos de derecho de autor (equipo)

---

## 9. TABLA DE ESPECIFICACIONES RÁPIDAS

| Parámetro | Especificación | Notas |
|-----------|----------------|-------|
| **CÁMARA** | Sony FX30 4K | O equivalente profesional |
| **GRABACIÓN** | ProRes 422 HQ | En set / edición |
| **FRAME RATE** | 23.976p | Estándar cine |
| **RESOLUCIÓN SET** | 4K UHD (3840x2160) | Captura máxima |
| **AUDIO SET** | 48 kHz, 24-bit | PCM sin comprimir |
| **AUDIO MEZCLA** | -23 LUFS (EBU R128) | Loudness normalizado |
| **COLOR GRADING** | Rec. 709 | Broadcast standard |
| **MASTER FINAL** | ProRes 422 HQ | Archival |
| **DISTRIBUCIÓN** | H.264 MP4 | Múltiples bitrates |
| **YOUTUBE** | 1920x1080, 8 Mbps | O 4K si aplica |
| **VIMEO** | 1920x1080, 10 Mbps | Calidad máxima |
| **WEB** | Adaptativo 480-1080p | HLS streaming |
| **SUBTÍTULOS** | SRT UTF-8 | ES/EN |
| **ALMACENAMIENTO** | 3-2-1 rule | Backup redundante |
| **UPTIME SITIO** | 99.9% SLA | Managed hosting |

---

## 10. LISTA DE VERIFICACIÓN PRE-LANZAMIENTO

```
CHECKLIST TÉCNICO FINAL
├─ VIDEO
│  ├─ □ Master en ProRes HQ finalizado
│  ├─ □ Color grading completado y revisado
│  ├─ □ Exportaciones múltiples de bitrate listos
│  ├─ □ Audio mezcla final en -23 LUFS
│  └─ □ Subtítulos SRT verificados (ES/EN)
├─ WEB
│  ├─ □ Sitio web responsive en 3+ navegadores
│  ├─ □ Video player testeado en devices
│  ├─ □ Performance <2s load time (Lighthouse >80)
│  ├─ □ SSL/HTTPS funcional
│  ├─ □ Analytics GA4 implementado
│  └─ □ Backup automático confirmado
├─ DISTRIBUCIÓN
│  ├─ □ YouTube metadata completo (descripción, tags)
│  ├─ □ Vimeo información y miniaturas
│  ├─ □ Files archivos descargables en web
│  ├─ □ Redes sociales calendarios prepared
│  └─ □ Email templates listos
├─ SEGURIDAD
│  ├─ □ Derechos de autor documentados
│  ├─ □ Consentimientos firmados
│  ├─ □ Licencias de música confirmadas
│  └─ □ Protección de contenido activada
└─ COMUNICACIÓN
   ├─ □ Press release drafted
   ├─ □ Influencer outreach completado
   ├─ □ Horarios de publicación confirmados
   └─ □ Responders designados para comentarios
```

---

**Documento preparado por:** Equipo Técnico  
**Última actualización:** Octubre 2025  
**Responsable Técnico:** DP + Sound Engineer  
**Revisión:** Pre-lanzamiento + 30 días post-lanzamiento
