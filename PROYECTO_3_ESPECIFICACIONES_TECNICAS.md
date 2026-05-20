# ESPECIFICACIONES TÉCNICAS - PROYECTO 3

## Serie de Videotutoriales Educativos en Formato Vertical

---

## 1. ESPECIFICACIONES DE CAPTURA (RODAJE)

### 1.1 Cámara Principal

**Sony A6400 o Equivalente:**
- Resolución: 4K UHD (3840 x 2160) @ 24p
- Sensor: APS-C CMOS
- Estabilización: Electrónica (SteadyShot)
- ISO: 100-25600 (para interiores/bajos luz)
- Dynamic Range: S-Log3 (si captura en Log)

**Alternativas Aceptables:**
- GoPro Hero 11 (compacta, estable)
- DJI Osmo Action 4
- Smartphone profesional (iPhone Pro Max con estabilizador)

### 1.2 Ópticas

**Para Formato Vertical (9:16):**
- Lente primario: 24mm f/1.8 (Sigma o Sony)
- Macro: 35mm f/2.8 (para close-ups de artefactos)
- Gran angular: 16-35mm f/4 (para locaciones)

### 1.3 Audio

**Captura de Audio:**
- Micrófono inalámbrico: Rode Wireless GO II
- Micrófono de solapa (lavalier): Rode Lavalier
- Micrófono ambiental: Rode NTG3+
- Frecuencia de muestreo: 48 kHz
- Profundidad: 24-bit

**Equipo Portátil:**
- Zoom H5 recorder (por si acaso)
- Baterías extras
- Cables redundantes

### 1.4 Iluminación

**Kit Portátil:**
- 2x LED bicolor (NEEWER 660 o similar)
- 2x Soft boxes 40cm
- 1x Reflector 5-en-1
- Tripode para luces
- Baterías extras

### 1.5 Estabilización

- Trípode compacto (Manfrotto Befree)
- Gimbal para smartphone (DJI OM7)
- Monopod flexible
- Estabilizador en cámara (electrónico nativo)

---

## 2. FORMATOS Y CODIFICACIÓN

### 2.1 Especificación de Formato VERTICAL

**Estándar de Aspectos:**
```
Para TikTok, Instagram Reels, YouTube Shorts:
├─ Resolución: 1080 x 1920 (Full HD vertical)
├─ Aspecto: 9:16 (vertical)
├─ Frame rate: 24p (cine) o 25p (broadcast)
└─ Profundidad de color: 8-bit (mínimo)

Alternativa 4K (si futuro-proof):
├─ Resolución: 2160 x 3840 (4K vertical)
├─ Aspecto: 9:16
└─ Frame rate: 24p/25p
```

### 2.2 Formato de Grabación en Set

**Recomendado:**
- Formato contenedor: MOV (QuickTime)
- Codéc: H.264 (XAVC-S) o ProRes 422 (si cámara soporta)
- Bitrate: 100+ Mbps
- Color space: Rec. 709 (para móviles)

### 2.3 Masters de Distribución

| Plataforma | Resolución | Bitrate | Codec |
|-----------|-----------|---------|-------|
| TikTok | 1080x1920 | 5-8 Mbps | H.264 MP4 |
| Instagram Reels | 1080x1920 | 5-8 Mbps | H.264 MP4 |
| YouTube Shorts | 1080x1920 | 8-10 Mbps | H.264 MP4 |
| Master Archival | 2160x3840 | 30+ Mbps | ProRes 422 |
| Web (backup) | 1080x1920 | 3-5 Mbps | H.264 MP4 |

---

## 3. ESPECIFICACIONES DE POSTPRODUCCIÓN

### 3.1 Edición

**Software:**
- Adobe Premiere Pro 2025+
- Resolución de trabajo: 1080x1920
- Frame rate: 24p (sincronizado)
- Color profundidad: 32-bit float

**Estructura de Proyecto:**
```
Secuencia
├─ Video: 1080x1920 (9:16 vertical)
├─ Frame rate: 24p
├─ Audio: 2 canales estéreo + mono (alternativa)
└─ Color space: Rec. 709
```

### 3.2 Edición Visual

**Duración por Video:** 45-60 segundos

**Estructura General:**
```
0-2s:   Intro/Hook (impacto visual máximo)
2-15s:  Presentación de tema
15-40s: Contenido principal (demostración, explicación)
40-55s: Conclusión/Call-to-action
55-60s: Créditos/follow (si aplica)
```

**Transiciones:**
- Cortes limpios (predominante)
- Dissolves suaves (1-2 por video)
- Zoom/pan dinámicos (4-6 por video)
- Efectos: Mínimos (enfasis en contenido)

**Gráficos y Títulos:**
- Fuente: Inter, Helvetica (sans-serif, moderno)
- Tamaño: 24-36pt (legible en móvil)
- Color: Blanco con borde negro (contraste)
- Duración: 2-3 segundos (no abrupto)
- Animación: Entrada suave, salida rápida

### 3.3 Color Correction & Grading

**Software:** DaVinci Resolve (Free o Studio)

**Especificaciones:**
```
Color Space: Rec. 709 (broadcast/móvil)
Gamma: 2.4
Highlights: Recuperación si es necesario
Midtones: Saturation natural +5-10 puntos
Sombras: Lift suave para preservar detalle
Contraste: +10-15 puntos (cinematic)
Temperatura: Corrección según locación
```

**Look por Tema:**
- **Machu Picchu:** Tonos cálidos, greens naturales
- **Textiles:** Colores vibrantes, saturación +15
- **Quipu:** Tonos neutros, foco en detalles
- **Gastronomía:** Warmth, food colors enhanced
- **Cerámica:** Colores tierra, texturas realzadas
- **Ruta del Inca:** Greens y earth tones naturales
- **Leyendas:** Mood cinematográfico, colores suaves
- **Barranco:** Vibrantes (street art), colores urbanos

### 3.4 Audio & Sonorización

**Especificaciones:**
```
Frecuencia: 48 kHz
Profundidad: 24-bit
Pistas:
├─ Diálogo (voz en off): -12dB base
├─ Ambiental (mercados, locaciones): -18dB
├─ Música de fondo: -15dB
├─ SFX (efectos): -20dB
└─ Foley (pasos, movimientos): -22dB

Mezcla Master:
├─ Stereo estéreo normalizado
├─ Loudness: -23 LUFS (EBU R128)
├─ Peak: -1.0 dBFS máximo
└─ Dynamic range: Preservado (no over-compressed)
```

**Música:**
- Royalty-free (Epidemic Sound, Artlist, AudioJungle)
- Duración flexible (adaptable a 45-60s)
- Géneros: Ambient, world music, cinematic
- BPM: Varía según tema (120 BPM promedio)

**Narración/Diálogo:**
- Locutor profesional (si presupuesto) O Solano
- Tono: Educativo pero entretenido
- Velocidad: Clara (120-140 palabras/minuto)
- Grabación: Estudio o ambiente limpio

### 3.5 Subtítulos

**Formato:**
- Archivo: SRT (SubRip)
- Encoding: UTF-8
- Idiomas: Español (nativo) + Inglés (traducción)
- Repositioning: Para formato vertical

**Especificaciones:**
```
Fuente: Arial, sans-serif, 18-20pt
Color: Blanco (#FFFFFF) con borde negro
Posición: Centro-inferior (safe area)
Fondo: Caja semi-transparente (opcional)
Duración: Sincronizada con audio
```

---

## 4. ESPECIFICACIONES DE DISTRIBUCIÓN

### 4.1 Por Plataforma

#### TIKTOK
```
Resolución: 1080 x 1920 (9:16)
Frame rate: 24p - 60p (aceptados)
Formato: MP4, MOV, WebM
Bitrate: 2,500 - 4,000 kbps
Codéc: H.264 o H.265
Tamaño máximo: 287.6 MB
Duración: 15 segundos mínimo (sin límite práctico)
Audio: AAC, 48 kHz mínimo
```

#### INSTAGRAM REELS
```
Resolución: 1080 x 1920 (9:16) RECOMENDADO
Frame rate: 24p - 60p
Formato: MP4, MOV
Bitrate: 5-8 Mbps
Audio: AAC-LC, 128-256 kbps
Duración: 15 segundos - 90 segundos
Tamaño máximo: 4 GB
```

#### YOUTUBE SHORTS
```
Resolución: 1080 x 1920 (9:16) O más alto
Frame rate: 24p - 60p
Formato: MP4, MOV, AVI, WebM
Bitrate: Variable (YouTube transcodifica)
Duración: 15 - 60 segundos
Tamaño máximo: 256 GB (por archivo)
Audio: AAC, 128-256 kbps, 48 kHz
```

### 4.2 Proceso de Exportación

**Paso 1: Master de Edición**
```
Exportar desde Premiere Pro:
├─ Formato: ProRes 422 HQ (para archival)
├─ Resolución: 1080x1920
├─ Frame rate: 24p
└─ Tamaño: ~5-8 GB por video
```

**Paso 2: Versión de Distribución**
```
Convertir a H.264 MP4:
├─ Resolución: 1080x1920
├─ Bitrate: 8 Mbps (variable)
├─ Frame rate: 24p
├─ Codec: H.264
├─ Audio: AAC, 192 kbps, 48 kHz
└─ Tamaño: ~150-300 MB por video
```

**Paso 3: Optimización por Plataforma**
```
TikTok: 8 Mbps, H.264 MP4 (1080x1920)
Instagram: 6-8 Mbps, H.264 MP4 (1080x1920)
YouTube: 8 Mbps, H.264 MP4 (1080x1920)
Web: 3-5 Mbps, H.264 MP4 (1080x1920)
```

---

## 5. ALMACENAMIENTO Y BACKUP

### 5.1 Sistema de Almacenamiento

```
Working Storage (Edición):
├─ SSD NVMe: 500GB mínimo
├─ Velocidad: 2,000+ MB/s
└─ Uso: Caché de proyecto, renders

Media Storage (Rushes):
├─ External HDD: 2TB
├─ RAID-1 si presupuesto
├─ Conexión: USB 3.1
└─ Contiene: 40+ horas de rushes

Archive Storage (Master):
├─ External HDD: 1TB (ProRes masters)
├─ Copia secundaria: Cloud (Google Drive, AWS)
└─ Almacenamiento offline seguro

Cloud Backup:
├─ Google Drive: ProRes masters
├─ AWS S3 (si presupuesto)
└─ Sync: Mensual
```

### 5.2 Protocolo 3-2-1

```
3 COPIAS de archivos críticos:
├─ Copia 1: SSD de edición (working)
├─ Copia 2: HDD externo (backup)
└─ Copia 3: Cloud (Google Drive)

2 MEDIOS DIFERENTES:
├─ Medio 1: SSD (rápido)
└─ Medio 2: HDD (económico)

1 COPIA OFFSITE:
└─ Cloud: Geográficamente diferente
```

---

## 6. SOFTWARE REQUERIDO

| Software | Versión | Uso |
|----------|---------|-----|
| Adobe Premiere Pro | 2025+ | Edición principal |
| DaVinci Resolve | 19.x+ | Color grading |
| Adobe Audition | 2025+ | Audio final |
| After Effects | 2025+ | Gráficos/motion |
| Figma/Canva | Online | Diseño de thumbnails |
| FFmpeg | Latest | Conversión de formatos |

---

## 7. CHECKLIST TÉCNICO PRE-LANZAMIENTO

### Video
- [ ] 8 videos editados en Premiere Pro
- [ ] Color correction completada (DaVinci)
- [ ] Audio mezcla final en -23 LUFS
- [ ] Subtítulos SRT verificados (ES/EN)
- [ ] Gráficos e infografías integrados
- [ ] Exportación en múltiples formatos
- [ ] Verificación de calidad en plataformas

### Distribución
- [ ] Títulos y captions listos (8 sets)
- [ ] Hashtags optimizados por video
- [ ] Thumbnails diseñados
- [ ] Links en bio actualizados
- [ ] Encuestas/polls preparadas (Stories)
- [ ] Behind-the-scenes compilados
- [ ] Colaboraciones confirmadas

### Infraestructura
- [ ] Cuentas de redes creadas/verificadas
- [ ] Community management tools configuradas
- [ ] Analytics conectados (Meta, TikTok, YouTube)
- [ ] Email notifications set up
- [ ] Calendario editorial programado
- [ ] Responder templates preparados

### Legal/Admin
- [ ] Derechos de música confirmados
- [ ] Permisos de locación archivados
- [ ] Consentimientos de participantes guardados
- [ ] Créditos verificados
- [ ] Copyright notices incluidos

---

## 8. TABLA RÁPIDA DE REFERENCIA

| Parámetro | Especificación |
|-----------|----------------|
| **Cámara** | Sony A6400 4K |
| **Resolución Grabación** | 3840x2160 @ 24p |
| **Resolución Distribución** | 1080x1920 @ 24p (vertical) |
| **Aspecto** | 9:16 (vertical) |
| **Codéc Distribución** | H.264 MP4 |
| **Bitrate Distribución** | 5-8 Mbps |
| **Audio** | 48 kHz, 24-bit |
| **Loudness Master** | -23 LUFS (EBU R128) |
| **Subtítulos** | SRT UTF-8 (ES/EN) |
| **Duración Video** | 45-60 segundos |
| **Almacenamiento** | 3-2-1 Rule (backup) |
| **Color Space** | Rec. 709 (móvil) |

---

**Documento preparado por:** Renzo Hernán Solano Onetti  
**Última actualización:** 2025  
**Responsable Técnico:** Productor  
**Versión:** 1.0
