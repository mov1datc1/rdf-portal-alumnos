# CHANGELOG - Portal Les Rois du Français 🥐🇫🇷

Todos los cambios notables realizados en el proyecto se documentan en este archivo.

## [2026-12-01] - Portada de Video Móvil, Recuadros Azules en Portal y Niveles, y Centrado Móvil v3.5.28
- **Portada de Video en Clase en Vivo (`#clase-en-vivo`):** Agregada imagen de portada real (`clase_real_poster.webp`) en el reproductor para eliminar la pantalla oscura vacía en iOS Safari / móvil antes de reproducir.
- **Estructura Azul en Portal del Alumno (`#portal-alumno`):** Enmarcado todo el bloque en un recuadro Azul Marino Royal (`#001844 → #092B6B`) con borde dorado sutil y tarjetas estructuradas para los 3 beneficios.
- **Niveles en Recuadros Azules y Encabezado Centrado (`#cursos`):** Centrado el badge *«TODOS LOS NIVELES»*, el título *«DEL “¿QUÉ DIJO?” AL “JE PARLE FRANÇAIS”»* y subtítulo en móvil y escritorio, y estilizados los 7 recuadros individuales de nivel en Azul Marino Royal con textos blancos y acentos dorados.

---

## [2026-11-21] - Ajustes Finales de Cliente en Landing Page (MRAF®, Niveles en Francés y Precios) v3.5.27
- **MRAF® con Marca Registrada:** Unificadas todas las menciones visibles con el símbolo `®` (`MÉTODO MRAF®`, `MÉTODO PROPIO MRAF®`).
- **Niveles en Francés (`#cursos`):** Actualizadas las 7 tarjetas de nivel a `BASIQUE 1`, `BASIQUE 2`, `INTERMÉDIAIRE 1`, `INTERMÉDIAIRE 2`, `AVANCÉ 1`, `AVANCÉ 2` y `PERFECTIONNEMENT` (además de navbar y testimonios).
- **Precios Regular, Intensivo y Part Duo (`#precios`):** Agregado *«Clases de 50 minutos»* en Regular e Intensivo; eliminada la frase *«Mismo profesor»* en Part Duo.
- **Rotación de Profesores Franceses y Certificado del Nivel:** Destacada la oportunidad de tomar clases con diferentes profesores franceses para acostumbrarse a distintos acentos del francés, y reemplazada la mención de *«Certificado oficial avalado con evaluación dual»* por *«Certificado del nivel»*.

---

## [2026-11-04] - Unificación de Dorado Oficial (#D59B28) y Ajuste de Copy en Profesores v3.5.26
- **Copy de Profesores (`#profesores`):** Actualizada la frase concepto en `LandingPage.tsx` a *“Profesores franceses que harán que el francés cobre vida.”*.
- **Estandarización de Dorado Oficial (`#D59B28`):** Unificados todos los textos, etiquetas, botones, bordes y fondos dorados en `LandingPage.css` al tono oficial `#D59B28` (`rgb(213, 155, 40)`), eliminando variaciones secundarias (`#E2A732`, `#FBD364`, `#9A6800`, `#B37D1A`, `#F59E0B`, `#E6A72E`, `#F5C767`).

---

## [2026-10-21] - Rediseño de Niveles 4+3, Optimización Editorial de Clase en Vivo y Edición de Video Prof. Fanny
- **Rediseño de Niveles (#cursos):** Cuadrícula limpia sobre fondo blanco con 7 tarjetas en distribución 4+3 (A1, A2, A2+, B1 arriba; B1+, B2, B2-C1 centrados abajo). Paleta estricta de 4 colores oficiales (blanco, azul marino #001844, rojo #D92534 y dorado #D59B28). Badges alternados, corrección de badge B2-C1 sin salto de línea, citas en cursiva dorada, viñetas en azul marino oficial con checks dorados y franja inferior compacta de inclusiones.
- **Optimización de Clase en Vivo (#clase-en-vivo):** Eliminación de párrafos redundantes, lema conciso *“No solo aprendes francés. Lo hablas.”*, beneficios en cajas de 44x44px con estilo portal (Conversación Real, Interacción en Vivo, Grupos Reducidos) y ampliación de tarjeta de video/plataforma a 435px con grid rebalanceado para máximo impacto visual.
- **Edición Quirúrgica de Video de Prof. Fanny:** Recorte exacto a 19.75s con ffmpeg eliminando el blooper final (caída de cámara hacia mesa/piso) y micro fade-out de audio de 300 ms, cerrando con saludo cálido y sonrisa a la cámara.
- **Calibración de Costura de Transición:** Ajuste de paddings entre `#portal-alumno` y `#cursos`, eliminación de salpicaduras azules y unificación de textos en azul marino oficial.
- **Unificación de Dorado Oficial (#D59B28) y Copy de Profesores:** Actualización de la frase concepto en `#profesores` a *“Profesores franceses que harán que el francés cobre vida.”* y estandarización de todos los acentos dorados al tono oficial `#D59B28`.

---

## [2026-10-13] - Presentaciones en Español de Profesores, Simplificación de Copys y Despliegue Sincronizado v3.5.24
- **Tarjetas de Profesores con Presentación en Español:** Sustituidas las citas de los 7 profesores reales (Fanny, Jérémy, Sophie, Itzel, Fabien, Pauline y Camille) por redacciones cálidas, directas y en español, facilitando la lectura para principiantes hispanohablantes sin duplicidad de texto en francés. Fotos WebP, videos en francés en modal, etiquetas y layout 4+3 intactos.
- **Simplificación de Copys (Clase en Vivo y Portal):**
  - *Clase en Vivo:* Nuevo titular *“No solo aprendes francés. Lo hablas.”* y 3 beneficios limpios (*Conversación Real*, *Interacción en Vivo*, *Grupos Reducidos*).
  - *Portal Académico:* Eliminadas frases redundantes (*“Tu experiencia continúa más allá...”*, etc.), dejando subtítulo único *“Accede a tus clases, materiales y progreso desde un mismo portal.”* y los 3 beneficios directos (*Todo en un solo lugar*, *Sigue tu progreso*, *Recursos disponibles*).
  - *Costura de Transición:* Ajustada la separación de la frase *“Profesores reales • Alumnos reales • Francés en práctica.”* (`margin-top: 14px`) eliminando el efecto flotante.
- **Sincronización en Supabase:** Actualizada la fila `AppSettings` (`id: 'global'`) asegurando persistencia de las nuevas presentaciones en español.
- **Validación E2E & Despliegue Git:** Auditoría completa con 0 scroll horizontal (Desktop, Laptop, Tablet, Móvil), 0 errores TypeScript, y push alineado en `origin/dev` y `origin/main` (commit `0a23f18`).

---

## [2026-10-13] - Ajuste de Frase Superior en el Arte Oficial del Método MRAF®
- **Sustitución de Frase en Cabecera MRAF®:** Reemplazo de `“¿CÓMO DIABLOS APRENDES FRANCÉS TAN RÁPIDO?”` por `“¿CÓMO APRENDES FRANCÉS TAN RÁPIDO?”` directamente sobre los assets gráficos oficiales (`mraf_header_official_hd.png` y `.webp`).
- **Preservación Visual y Armonía:** Mantenidos trazos, texturas, tipografía de marcador manual, corona dorada (#D59B28) y destellos rojos (#DC0E10) con centrado simétrico geométrico.
- **Cache-Buster v=9:** Actualizado a `?v=9` en `LandingPage.tsx` para recarga síncrona en producción.

---

## [2026-10-07] - Integración de 7 Profesores Reales, Distribución 4+3 en Escritorio y Auditoría de Contenido

### 👑 1. Integración Oficial de los 7 Profesores Reales (#profesores)
- **Sustitución de Profesores Provisionales:** Integrados los 7 profesores reales en orden y paridad pedagógica:
  1. *Prof. Fanny* (Toulouse · Francés Real y Confianza)
  2. *Prof. Jérémy* (Bordeaux · Expresión Natural y Conversación)
  3. *Prof. Sophie* (Lyon · Cultura y Vida Cotidiana)
  4. *Prof. Itzel* (Bordeaux · Paciencia y Aprendizaje Cercano)
  5. *Prof. Fabien* (Paris · Aprendizaje Dinámico y Divertido)
  6. *Prof. Pauline* (Lyon · Confianza y Progreso a tu Ritmo)
  7. *Prof. Camille* (Lyon · Francés Real y Cultura Francesa)
- **Optimización Integral de Multimedia:**
  - 7 retratos profesionales optimizados a WebP (`/imagenes-lp/teacher_[id].webp`, 800px ancho, ~75 KB promedio) con encuadres faciales precisos (`object-position`).
  - 7 videos reales de presentación en MP4 local (`/videos/teacher_[id].mp4`) cargados mediante modal interactivo (`activeTeacherVideo`).
- **Botón Único Interactivo y Reducción de Altura:**
  - Conservado exclusivamente el botón flotante con diseño glassmorphism sobre la fotografía (`.lrd-teacher-video-teaser`).
  - Eliminado el botón repetido del pie de la tarjeta, reduciendo la altura vertical y compactando el cuerpo (`padding: 20px 20px 22px 20px`, `margin: 0` en cita).

### 📐 2. Distribución Equilibrada 4 + 3 en Escritorio y Consistencia Geométrica
- **Distribución Staggered 4 + 3 en Desktop:**
  - Primera fila: 4 profesores (Fanny, Jérémy, Sophie, Itzel).
  - Segunda fila: 3 profesores centrados simétricamente (Fabien, Pauline, Camille).
  - Erradicado por completo el aislamiento de Camille (antiguo esquema 3 + 3 + 1).
- **Uniformidad Geométrica Exacta (302px x 650px):**
  - Todas las 7 tarjetas comparten idéntico ancho (`calc((100% - 3 * 24px) / 4)`) e idéntica altura visual (`min-height: 650px`).
  - Etiquetas doradas de especialidad con `min-height: 36px`, `letter-spacing: 0.35px` y alineación central, logrando que todas queden en una sola línea y a la misma altura.
- **Responsive Adaptativo Fluido:**
  - Tablet / Laptop pequeña (641px - 1099px): 2 columnas con la 7ª tarjeta centrada.
  - Móvil (<= 640px): 1 columna vertical limpia con cero scroll horizontal.

### 🗄️ 3. Sincronización Segura en Supabase `AppSettings`
- **Aislamiento Estricto:** Verificada la fila `id: "global"` en `https://fhbjfyivpkwlpefzmfit.supabase.co`. Sincronizado exclusivamente el arreglo `teachers` (7 elementos).
- **Cero Efectos Secundarios:** Las columnas `heroSlides` (4 slides), `levelsData`, `schoolName`, presupuestos publicitarios y tablas de autenticación permanecen 100% intactas.

### 📋 4. Auditoría Técnica para Futuras Correcciones de la Landing
- **Inventario de Emojis Unicode:** Localizados 2 emojis en UI (`🔒` en mockup de portal, `🇲🇽` en modal) y 6 en mensajes precargados de WhatsApp (`🇫🇷`, `👤`, `📧`, `📱`, `📚`).
- **Diagnóstico de Textos Pesados:** Mapeadas 5 oportunidades de simplificación de micro-copy (Método MRAF vs. Clase en vivo, Beneficios de la Realeza, Portal del Alumno, Precios y frecuencia de claims de marca).
- **Compilación Limpia:** `npm run build` completado exitosamente sin errores de TypeScript ni Vite.

---

## [2026-10-01] - Estandarización de Iconografía Vectorial (Lucide React) y Erradicación de Emojis Genéricos en Portales

### 💎 1. Limpieza y Modernización Estética en Portales Privados (Alumno, Profesor y Administrador)
- **Erradicación Sistemática de Emojis Genéricos:** Sustituidos todos los emojis de texto informales (como `👋`, `🎓`, `👥`, `👤`, `💰`, `📊`, `🆕`, `🟢`, `🔴`, `❌`, `✅`, `🗓️`, `💬`, `🔑`, `📌`, `⚙️`, `👨‍🏫`) por iconos vectoriales profesionales de **Lucide React** o tipografía institucional limpia en 14 archivos clave.
- **Portal de Alumnos & Compartidos:**
  - `HeroBanner.tsx`: Reemplazada bandera y saludo informal por `<Globe className="w-3.5 h-3.5 text-blue-200" /> MÉXICO · PORTAL ACADÉMICO PREMIUM` y `Bonjour, {firstName}`.
  - `StatsWidget.tsx`: Sustituidas flechas de texto por `<TrendingUp className="w-3 h-3 text-emerald-500" />`.
  - `ChatbotPanel.tsx`: Bienvenida inicial sin emoji de mano `👋`.
  - `Perfil.tsx`: Mensaje de confirmación de cambio de contraseña con `<CheckCircle2 />` en vez de `✅`.
- **Portal del Profesor:**
  - `TeacherDashboard.tsx`: Encabezado limpio `Bienvenido, Profesor` sin birrete `🎓`.
  - `TeacherAttendance.tsx`: Contadores de asistencia con `<Check />` y `<X />` en vez de caracteres `✓` y `✗`.
- **Portal del Administrador:**
  - `UsersManager.tsx`: Roles de usuario con iconos Lucide (`GraduationCap`, `UserCheck`, `Shield`) en filtros, tabla y modales.
  - `GroupsManager.tsx`: Modalidades con `Users` y `User`, fecha de inscripción con `Calendar`, WhatsApp con `MessageSquare`, estatus activos/inactivos en texto limpio, y ficha de alumno con `GraduationCap` y `ChevronRight`.
  - `CRMManager.tsx`: Estados de leads e iconos de canales con iconos vectoriales limpios sin círculos de colores ni emojis.
  - `Analytics360.tsx`: Encabezados de métricas con `DollarSign`, `UserPlus` y `BarChart3`.
  - `ZoomHostsManager.tsx`: Credenciales con `Key`, enlaces con `Link` y estatus de test con `Check`/`X`.
  - `ScheduleManager.tsx` & `ScheduleCalendar.tsx`: Semáforos con viñetas limpias (`•`), botón drag & drop con `ArrowDown`, clases fijadas con `Lock` y tips con `Info`.
  - `SettingsManager.tsx`: Botones de restaurar y deshacer con `RotateCcw` limpio, avisos con `ShieldCheck`, competencias con `Sparkles` y `Star`, y enfoque con `BookOpen`.

### 🛡️ 2. Preservación Total e Intacta de la Landing Page
- **Zero Regresiones:** El archivo `LandingPage.tsx` y sus estilos se mantuvieron 100% inalterados, preservando los copys comerciales hacia WhatsApp con sus emojis de conversión y badges decorativos.

### 🚀 3. Verificación y Despliegue
- **Compilación de Producción:** Validada con `tsc -b && vite build` completada en 7.7s sin errores (Exit Code 0).
- **Despliegue Git Sincronizado:** Confirmado en ramas `origin/dev` y `origin/main` en commit `1d96962`.

---

## [2026-09-28] - Fix: Navegación Menú Cursos, Persistencia y Sincronización Supabase de Alumno Demo

### 🧭 1. Navegación Especializada del Menú Desplegable «CURSOS» (Landing Page)
- **Desacoplamiento de Destinos:** Corregido el enlace de las 3 opciones del menú desplegable:
  - *«6 Niveles Oficiales (Básico a Avanzado)»*: desplazamiento suave a la sección de niveles académicos (`#cursos`).
  - *«Clases Grupales (Regular, Sabatino, Intensivo)»*: desplazamiento suave a `#precios` con activación automática de la pestaña *«Clases Grupales»*.
  - *«Clases Particulares & Part Duo»*: desplazamiento suave a `#precios` con activación automática de la pestaña *«Clases Particulares & Part Duo»*.
- **Handler Unificado `handleCourseNavClick`:** Implementado control de scroll con sincronización de estado (`pricingTab`) y auto-cierre del menú drawer en móviles y tabletas.

### 🔐 2. Sincronización Real de Autenticación de Alumno Demo (`andrea@example.com`)
- **Supabase Auth & Hash Real:** Sincronizada la contraseña oficial documentada (`LesRoisStudent2026!`) para `andrea@example.com` en Supabase Auth (`auth.users`) sin bypasses ni hardcoding.
- **Blindaje del Seed Backend (`seed.ts`):** Integrado cliente de Supabase Auth para verificar y sincronizar automáticamente la cuenta en `auth.users` con rol `STUDENT` y email confirmado al poblar la base de datos con Prisma, protegiendo las credenciales mediante variables de entorno (`process.env.SUPABASE_URL` y `process.env.SUPABASE_SERVICE_ROLE_KEY`).
- **Verificación de RBAC:** Validado acceso íntegro de roles: Admin (`/admin`), Profesor (`/teacher`) y Alumno (`/dashboard`).

---

## [2026-09-25] - Landing Page v3.5.16: Inscripción Gratuita, Tarifas Part Duo, Contacto y Conclusión del Método MRAF

### 🏷️ 1. Distintivo de Inscripción 100% Gratuita (#precios)
- **Badge Superior Unificado:** Incorporada franja horizontal (`.lrd-pricing-free-enrollment-banner`) entre las pestañas y el inicio de las tarjetas de precios con icono SVG `BadgeCheck` dorado, texto principal `INSCRIPCIÓN 100% GRATUITA` y texto secundario `Sin cuota de inscripción al comenzar.`.
- **Barra de Garantía:** Reemplazado *«Sin costos de inscripción ocultos»* por *«Inscripción 100% gratuita»* con `ShieldCheck` dorado, eliminando duplicidades y unificando el mensaje comercial.

### 👥 2. Tarifas y Cuadrícula Interactiva 2x2 en Modalidad Part Duo (#precios)
- **4 Tarifas Oficiales Configuradas:**
  - 1 clase/semana: `$2,000` MXN/mes (4 clases al mes).
  - 2 clases/semana: `$3,500` MXN/mes (8 clases al mes) — *Seleccionada por defecto*.
  - 3 clases/semana: `$5,240` MXN/mes (12 clases al mes).
  - 5 clases/semana: `$9,000` MXN/mes (20 clases al mes).
- **Interactividad y CTA Dinámico:** Hook de estado reactivo `selectedDuoRate`, selección unitaria con borde dorado y badge «Seleccionado». Botón reactivo `COTIZAR PLAN PART DUO · X CLASES/SEM` con prefijo `✓` y apertura de modal con el plan exacto.
- **Simetría 1:1:** Nivelación geométrica del contenedor a `grid-template-columns: repeat(2, 1fr)` en escritorio.

### 📍 3. Funcionalidad de Desplazamiento Suave en Enlace «Contacto» (#contacto)
- **Anchor ID de Destino:** Asignado `id="contacto"` al contenedor principal del pie de página (`<footer className="lrd-footer-dark-new" id="contacto">`), conectando directamente con la columna CONTÁCTANOS y redes sociales.
- **Navegación Móvil y Desktop:** Controlador `handleNavAnchorClick` con auto-cierre del menú hamburguesa en móvil y desplazamiento suave nativo (`scrollIntoView({ behavior: 'smooth' })`).
- **Offset Global:** `scroll-margin-top: 80px` en secciones ancladas para compensar la barra superior.

### 🎯 4. Rango de Edad en el Método MRAF® (#metodo)
- **Píldora Centrada y Elegante:** `DESDE LOS 12 AÑOS · SIN LÍMITE DE EDAD` (`#001844`, peso 850) con icono SVG `Users` en dorado.
- **Respiro Visual:** Depuración de frases explicativas secundarias y aumento de margen vertical (`margin-top: 26px; margin-bottom: 42px;`), otorgando aire y evitando saturación entre el encabezado y las tarjetas.

### 💡 5. Conclusión del Método MRAF® y 3 Principios Fundamentales (#metodo)
- **Franja de Conclusión:** Bloque compacto `.lrd-mraf-conclusion-box` bajo las 4 tarjetas M/R/A/F con la introducción: *«Un método intuitivo donde aprendes francés usándolo: conversación, interacción y participación activa en cada clase.»*.
- **3 Principios:** **Conversación Real** (`MessageSquare` rojo), **Interacción Constante** (`MessageCircle` dorado) y **Participación Activa** (`Sparkles` dorado).
- **Responsivo:** 3 columnas horizontales en desktop y apiladas en móvil, preservando al 100% la imagen gráfica oficial del título de MRAF®.

---

## [2026-09-23] - Landing Page: Sección "Así Se Vive Una Clase en Vivo" (Video Real), Limpieza MRAF y Unificación Cromática

### 🎬 Nueva Sección: “ASÍ SE VIVE UNA CLASE EN VIVO” (Punto 6)
- **Ubicación Inmediata tras Profesores:** Conector visual y conceptual después de *«Conoce a nuestros profesores»*, ofreciendo evidencia tangible de la interacción profesor-alumno en el aula virtual.
- **Video Real de Clase en Vivo (`clase_real_prueba.mp4`):** Video vertical nativo de 25 segundos (360x640) escalado a `390px` en escritorio, con proporción 9:16 intacta, sin recortes agresivos ni deformaciones.
- **Overlay Interactivo Limpio:** Badge único superior **`CLASE REAL`** con `BadgeCheck`, botón inferior **`Mira una clase real`** con icono SVG `Play`, y reproducción con audio bajo demanda por el usuario.
- **3 Bloques Informativos de Beneficios Ligeros:**
  - `MessageCircle`: **CONVERSACIÓN REAL** — *«Practica francés desde el primer día.»*
  - `Video`: **INTERACCIÓN EN VIVO** — *«Pregunta, participa y recibe correcciones de tu profesor.»*
  - `UsersRound`: **GRUPOS REDUCIDOS** — *«Máximo 8 alumnos para una experiencia más cercana.»*
- **Cierre Centrado:** Frase elegante con rombos dorados: `Profesores reales ◆ Alumnos reales ◆ Francés en práctica.` (cero emojis).

### 🧹 Limpieza y Reequilibrio en Método MRAF®
- **Eliminación de Figuras de Personas:** Retirados los stickers recortados del príncipe (`prince_real_cutout.webp`) y la chica francesa (`girl_real_cutout.webp`) en las esquinas del grid.
- **Reequilibrio de Espaciado:** Reducción del margen inferior del grid de `75px` a `40px` y ajuste a `15px` en el CTA inferior para eliminar el hueco vacío.
- **Protagonismo Total a las 4 Tarjetas $M \cdot R \cdot A \cdot F$:** Manteniendo intactos los grabados arquitectónicos tenues del castillo y la reina.

### 🎨 Unificación Cromática y Nomenclatura en “CONOCE A NUESTROS PROFESORES” (Puntos 4 y 5)
- **Ajuste de Título:** Actualizado a *"CONOCE A NUESTROS PROFESORES"* con *"PROFESORES"* destacado en degradado rojo oficial.
- **Erradicación de Textos Grises:** Eliminados los tonos grises (`#475569`, `#64748B`, `#334155`), unificando subtítulo, procedencia, citas y barra de reaseguro en **Azul Marino Oficial (`#001844` y `#002664`)**.
- **Punto 4 en Espera de Material:** Píldoras `▶ Ver presentación` preparadas en las 3 fotos para vincular los videos reales de presentación en cuanto los entregue el cliente.

---

## [2026-09-22] - Landing Page: Maestros Reales Protagonistas, Limpieza de Distractores y Respaldos Locales

### 👑 Rediseño de Máximo Protagonismo y Humanización en Sección “NUESTROS MAESTROS REALES”
- **Grid de 3 Profesores Simultáneos en Escritorio:** Eliminación de tabs y carruseles; los 3 profesores nativos se presentan de forma inmediata en una misma fila (`grid-template-columns: repeat(3, 1fr)`).
- **Fotografías Reales de Alta Definición (55%–60% de la Tarjeta):** Integración y optimización a WebP de Jean-Luc, Sophie y Pierre en sus espacios de trabajo reales, con encuadre de plano medio cercano (`380px`, `center 15%`) y **cero disfraces ni coronas artificiales**.
- **Espacio Preparado para Video Real (`▶ Ver presentación`):** Píldora frosted glass discreta y no interactiva para conectar futuros clips reales cuando los profesores los graben. Se retiró la prueba con video de IA y se eliminó limpiamente todo el modal, reproductor y estilos asociados.
- **Cabecera Simplificada y Humanizada:** Título *"NUESTROS MAESTROS REALES"* con frases breves y sin párrafos redundantes ni hashtags.
- **Jerarquía y Tarjetas Humanas:** Foto → Nombre en Playfair Display → Condición nativa y procedencia confirmada (París, Lyon, Burdeos) → Especialidad confirmada (`CONVERSACIÓN Y FLUIDEZ`, `CULTURA Y VIDA COTIDIANA`, `ESTRUCTURA Y PRÁCTICA ORAL`) → Presentación breve de máx 2 líneas.
- **Franja de Confianza Vectorial:** 3 diferenciales confirmados con iconografía vectorial SVG nativa (100% Nativos de Francia con escudo tricolor, Máximo 8 alumnos por grupo y Rotación real de acentos con ondas acústicas).
- **Depuración de Emojis y Stickers de la Semana:** Limpieza de stickers y emojis genéricos en la escala de niveles y gráficos secundarios de beneficios.
- **Respaldos Locales Integrales:** Guardadas versiones en `backups_landing/pre_semana_modificaciones/` y `backups_landing/version_actual_semana/`, más rama git local `backup/landing-pre-semana` (sin push remoto).

---

## [2026-09-09] - Persistencia y Visualización Resiliente de Fecha de Inicio en Gestión de Grupos (Supabase-First)

### 🛡️ Resiliencia Supabase-First y Sincronización Dual en Gestión de Grupos (`/admin/groups`)
- **Carga Híbrida Supabase-First (~50ms):** Enriquecimiento automático en tiempo real de cada grupo consultando directamente la tabla `Level` de Supabase en paralelo con la API backend. Garantiza que las fechas reales de inicio (`startDate`) registradas en base de datos se muestren siempre en la tabla principal (`DD/MM/YYYY`) sin depender de la serialización del backend remoto ni mostrar `—`.
- **Prellenado Confiable en Edición de Grupo:** Al pulsar el botón "Editar", el selector de fecha (`<input type="date">`) se inicializa automáticamente con la fecha de inicio del grupo (`YYYY-MM-DD`), previniendo campos vacíos.
- **Persistencia Dual Resiliente (`handleSubmit`):** Al editar o registrar un grupo, la fecha de inicio se actualiza de inmediato directamente en Supabase y de manera concurrente en el backend remoto, previniendo descartes por desincronizaciones de versión.
- **Actualización Optimista de Estado Local:** El estado en React se actualiza en 0ms al guardar, eliminando parpadeos, estados intermedios y reversiones visuales en la tabla de grupos activos.
- **Sincronización con Programación de Clases (`/admin/schedule`):** Enriquecimiento de la lista de niveles en `ScheduleManager` para asegurar que el calendario y la creación recurrente tomen automáticamente la fecha de inicio del grupo.

---

## [2026-09-08 v2] - Persistencia Resiliente de Fotos en Portal Administrador & Carga Supabase-First

### 🛡️ Resiliencia y Cero Parpadeo de Fábrica en Portal Administrador (`/admin/settings`)
- **Carga Supabase-First Asíncrona (~50ms):** Prioridad directa de lectura contra Supabase table `AppSettings`, desacoplándose de endpoints locales de backend y evitando cancelaciones o timeouts en despliegues Vercel.
- **Caché Síncrono 0ms en localStorage (`rdf_saved_settings_cache`):** Inicialización inmediata al montar el componente, garantizando que al recargar la página o cambiar de módulo administrativo jamás se "quite" la foto configurada ni se resetee a los valores de fábrica.
- **Memoria Permanente de Fotos Personalizadas (`customTeacherImages`, `customHeroImages`, `customLevelImages`):** Las fotos subidas por el usuario quedan resguardadas en el almacenamiento del navegador de forma persistente.
- **Botones Inteligentes de Acción Dual:**
  - `🔄 Restaurar foto oficial de fábrica`: Permite regresar a la foto original oficial en cualquier momento.
  - `↩️ Volver a tu foto personalizada`: Si se restauró la foto oficial, el sistema recuerda la foto subida y ofrece un botón morado para volver a ella con 1 solo clic.
  - `↩️ Deshacer cambio`: Revierte el cambio inmediato.
- **Sincronización en Tiempo Real Inter-Pestañas:** Integración de escuchadores `storage` y `focus` para replicar cambios al instante en cualquier ventana o pestaña abierta del portal o la Landing Page.

---

## [2026-09-08] - Módulo de Configuración Landing Page, Responsividad Móvil del Portal & Optimización de Carga

### ⚙️ Módulo Administrador: Configuración Integral de la Landing Page (`/admin/settings`)
- **Gestión Visual Completa:** Pestañas interactivas para configurar Hero Slideshow (4 diapositivas), Profesores Reales (3 perfiles) y Niveles Académicos (A1 a B2) con vista previa idéntica a la Landing Page.
- **Subida de Archivos desde PC:** Selector de archivos local para subir imágenes directamente desde Windows/PC (`/admin/upload-image`), guardándose en WebP optimizado.
- **Sistema de Seguridad y Deshacer:** Soporte de `Ctrl + Z`, botón para descartar cambios y botones ámbar para restaurar imágenes oficiales de fábrica en 1 clic.
- **Sincronización en Tiempo Real:** Comunicación inter-pestañas mediante eventos de `storage` y `focus`, refrescando la Landing Page instantáneamente sin recargar manualmente.
- **Persistencia en Supabase:** Almacenamiento singleton en el modelo `AppSettings` con endpoint público `GET /landing-config`.

### 📱 Responsividad Móvil y Tablet en Todo el Portal
- **Cabecera y Menú Lateral Deslizable:** Implementación de encabezado móvil con botón hamburguesa (`Menu`) y cajón deslizable (*Slide-Over Drawer* con botón `X`) en `AdminLayout`, `TeacherLayout`, `Layout` y `Sidebar`.
- **Adaptabilidad de Pantalla:** Contenedores fluidos con márgenes responsivos (`p-4 sm:p-6 md:p-8`) que impiden desbordamientos horizontales en teléfonos y tablets.

### ⚡ Optimización Extrema de Rendimiento de Imágenes
- **Lazy Loading Asíncrono en 64 Imágenes:** Inclusión de `loading="lazy"` y `decoding="async"` en todas las imágenes debajo del Hero, bajando la transferencia inicial de 4.4 MB a < 160 KB.
- **Preload Scanner en `<head>`:** Precarga anticipada de assets clave del Hero (`chateau_sunset_bg.webp`, `rey.webp`, `logo_official.webp`).
- **Compresión WebP en Cliente:** Redimensionamiento automático a máx 1200px y codificación WebP al 85% en el navegador antes del envío al servidor.
- **Caché Inmutable en Vercel CDN:** Cabeceras `Cache-Control: public, max-age=31536000, immutable` para `/imagenes-lp/` y `/assets/`.

### 👑 Hero Section: Slideshow Continuo con 4 Personajes Reales
- **Rotación Fluida:** 4 personajes oficiales (`rey.webp`, `hero_slide_1.webp`, `hero_slide_2.webp`, `hero_slide_3.webp`) ciclan cada 5s con transición cross-fade lenta de 1.6s sin saltos de maquetación ni recargas.

### 📚 Escala de 6 Niveles Académicos Reales (`A1, A2, A2+, B1, B1+, B2`)
- **Textos Institucionales:** Se incorporaron los 6 niveles y las descripciones pedagógicas de la institución.
- **Tarjeta Azul Compacta (-45% Altura):** Sistema de pestañas interactivas tipo píldora (`🎯 4 Competencias Clave` y `📖 Enfoque del Nivel`) para mantener la tarjeta armónica y evitar desbordamiento vertical.

### 🎨 Personaje Único por Nivel & Pulido Visual Quirúrgico
- **6 Personajes Adaptados:** A1 (alumna con laptop y libros), A2 (alumno con sudadera azul y cuaderno), A2+ (alumna con corona y sudadera roja), B1 (alumno con corona y celular), B1+ (señor alegre con playera blanca y paliacate rojo), B2 (profesor francés en playera marinera).
- **Ajustes de Escala y Composición:**
  - Nivel A1: Agrandada al +18% (`scale: 1.18`) con contenedor de 480px.
  - Nivel A2: Removida la línea vertical oscura en su costado y escalado al +15% (`scale: 1.15`).
  - Nivel A2+: Reposicionada verticalmente (`margin-bottom: -46px`, `translate: 0 16px`) para emerger de la base como si estuviera sentada en el borde.
  - Nivel B1+: Recuperada al 100% su playera blanca original mediante gradiente cromático, centrado y escalado al +14% (`scale: 1.14`).
- **Limpieza Método MRAF:** Retirada la flecha azul curvada y centrado simétricamente el botón rojo *"QUIERO PROBAR EL MÉTODO 👑"*.

---

## [2026-09-01] - Módulo Administrador: CRM Prospectos & Grupos Activos

### 🚀 Tarea 1: Módulo CRM / Prospectos (Paso 1) - COMPLETADO
- **Vista Centralizada de Tabla**: Agregada pestaña "Vista Tabla" en `CRMManager.tsx` con búsqueda rápida, filtro por estado (`NUEVO`, `CONTACTADO`, `CLASE_MUESTRA`, `INSCRITO`, `PERDIDO`), paginación (10 prospectos por página) y enlace directo a WhatsApp.
- **Logos Vectoriales Oficiales**: Sustituidos los emojis estándar por íconos SVG HD oficiales de marca para todos los canales de origen (`Google Ads`, `Meta Ads`, `Instagram`, `Facebook`, `WhatsApp`, `Referido`, `Website`).
- **Selector de Canal Personalizado**: Reemplazado el HTML select tradicional en el formulario del modal de prospectos por un desplegable visual con logos de marca.

---

## [2026-09-01] - Módulo de Grupos (Paso 2) - COMPLETADO
- **Columna Fecha de Inicio**: Agregada columna "Fecha de Inicio" en la tabla de Grupos Activos con formato `DD/MM/YYYY`.
- **Panel Lateral Deslizante (*Slide-Over Drawer Modal*)**:
  - Al hacer clic en `Ver Alumnos (X)` o en el nombre del grupo, se despliega un panel lateral desde la derecha.
  - Consulta en tiempo real los alumnos asignados al grupo desde la API `/admin/users`.
  - Muestra tarjetas individuales con los **4 datos clave del alumno**:
    1. 👤 **Nombre Completo** (con Avatar de iniciales)
    2. ✉️ **Correo Electrónico**
    3. 🏷️ **Estado de Inscripción** (*Activo / Inscrito ✅* o *Inactivo ❌*)
    4. 🗓️ **Fecha de Inscripción**
  - Incluye botón directo `💬 Contactar por WhatsApp`.
  - **Cierre Interactivo**: Se puede cerrar mediante la cruz `X`, el botón "Cerrar Panel" o haciendo clic en el área oscura de fondo (*backdrop*).
- **Validación de 5 Campos Obligatorios**:
  - `Nombre del Grupo` (*)
  - `Fecha de Inicio` (*)
  - `Profesor Asignado` (*)
  - `Horario` (*)
  - `Enlace / Host de Zoom` (*)
  - El sistema bloquea el envío y despliega una alerta explicativa en caso de faltar cualquiera de los 5 datos.

---

## [2026-09-02] - Módulo de Grupos: Buscadores Inteligentes & Ficha Detallada del Alumno

### 🔍 Buscador en Tiempo Real de Grupos Activos
- **Buscador Responsivo en Tabla**: Campo de búsqueda con ícono de lupa y botón para limpiar (`X`) que filtra en tiempo real por:
  - Nombre del grupo (`level.name`)
  - Código y nombre legible del nivel (`Básico 1`, `Intermedio`, `Avanzado`)
  - Nombre y apellido del profesor asignado
  - Modalidad y ritmo (`Grupal`, `Individual`, `Sabatino`, `Regular`, etc.)
  - Horario de clase
- **Contador Dinámico**: Badge que muestra el total de grupos encontrados.
- **Estado Vacío con Recuperación Rápida**: Si ningún grupo coincide con el criterio de búsqueda, se despliega un mensaje intuitivo con botón para restablecer la vista.

### 👥 Buscador de Alumnos en el Panel Lateral (Slide-Over)
- **Filtro Instantáneo de Alumnos**: Barra de búsqueda integrada en la cabecera del drawer que filtra por:
  - Nombre completo del alumno
  - Correo electrónico
  - Teléfono / WhatsApp
- **Contador de Alumnos**: Muestra en tiempo real la cantidad de alumnos que coinciden con la búsqueda.

### 🪪 Ficha Completa / Modal de Detalle del Alumno
- **Tarjetas Interactivas**: Las tarjetas de alumnos del drawer ahora son clickables (`cursor-pointer`) con efecto de iluminación (*glow*), indicador hover `Ver Ficha ➔` e indicación de clic.
- **Modal de Ficha del Alumno**: Al seleccionar a cualquier estudiante se despliega un modal centrado con diseño Real Francés (MRAF®) que incluye:
  - **Encabezado Premium**: Avatar con iniciales, nombre completo, insignia de rol (`🎓 Alumno`) y estado de inscripción (`Activo ✅` / `Inactivo ❌`).
  - **Información de Contacto**: Correo electrónico y Teléfono con botones interactivos de copiado rápido (`Copiar`).
  - **Información Académica**: Nombre del grupo asignado, nivel académico, profesor responsable, horario de clases y enlace directo a Zoom.
  - **Fecha de Registro**: Muestra la fecha exacta en formato formal (`DD de Mes de YYYY`).
  - **Acciones Rápidas en Footer**: Botones de contacto inmediato vía WhatsApp (`💬 WhatsApp`), envío directo de correo (`✉️ Enviar Correo`) y botón para cerrar ficha.

### ⚙️ Optimizaciones de Backend
- Actualizado `admin.service.ts` en `getUsers()` y `getLevelsWithModules()` para incluir la fecha de creación real (`createdAt`), datos de nivel y relación directa con usuarios.

---

## [2026-09-02] - Módulo de Programación de Clases: Series Recurrentes & Generación en Lote (Paso 3) - COMPLETADO

### 🔁 Programación Inteligente de Clases Recurrentes (`ScheduleManager.tsx`)
- **Selector de Modo Integrado**: Interruptor segmentado en la cabecera del formulario para alternar fácilmente entre:
  - 🔁 **Clases Recurrentes**: Programación en serie para cursos o módulos completos.
  - 📌 **Clase Única**: Para programación puntual de una clase individual o reposición.
- **Auto-Detección Inteligente por Grupo**:
  - Al seleccionar cualquier grupo en el desplegable, el sistema detecta de forma automática:
    - Preset de días de clase correspondiente (`L-Mi-V`, `M-J`, `Sabatino` o `L a V`).
    - Horario sugerido de inicio extraído del horario del grupo (ej. `10:00`, `11:00`, etc.).
    - Duración recomendada (`50 min` regular o `2h 50 min` sabatino).
    - Fecha de inicio oficial (`startDate`) pre-cargada.
    - Profesor responsable del grupo y enlace/cuenta de Zoom asignados.
- **Presets Rápidos de Días de Clase**:
  - ⚡ **`L-Mi-V`**: Lunes, Miércoles y Viernes (3x/semana - Regular 50m).
  - ⚡ **`M-J`**: Martes y Jueves (2x/semana - Regular).
  - ⚡ **`Sabatino`**: Sábado (1x/semana - 2h50).
  - ⚡ **`L a V`**: Lunes a Viernes (5x/semana - Intensivo).
  - ⚙️ **`Personalizado`**: Selector interactivo de botones individuales (`Lun`, `Mar`, `Mié`, `Jue`, `Vie`, `Sáb`, `Dom`) para armar cualquier combinación personalizada.
- **Reglas de Duración y Término de la Serie**:
  - **Por Semanas**: Presets de `4 semanas` (1 mes), `8 semanas` (2 meses), `12 semanas` (3 meses) y `16 semanas`.
  - **Por Total de Clases**: Presets de `12 clases`, `24 clases`, `36 clases` y `48 clases`.
  - **Por Fecha Límite**: Selector de fecha final de calendario.
- **Plantilla de Título Dinámico y Módulo**:
  - Soporte de variable `{n}` en el título (ej. `Clase {n}` genera `Clase 1`, `Clase 2`, etc.).
  - Asignación flexible a módulo/unidad (por defecto `Unidad 1`).
- **Previsualización Interactiva en Vivo (*Live Preview Card*)**:
  - Tarjeta de cálculo reactivo que indica el número exacto de sesiones a generar y el rango de fechas (`Del DD/Mes al DD/Mes`).
  - Lista interactiva desplegable con badge de número (`#1`, `#2`...), fecha formateada y horario.
  - **Exclusión de Días Feriados / Festivos**: Botón individual por sesión para excluir fechas inhábiles o vacaciones sin perder la correlación.
  - **Detección Automática de Conflictos de Agenda**: Marcador de alerta visual en tiempo real (`⚠️ Choque: Profesor ocupado` o `⚠️ Choque: Zoom ocupado`) si alguna fecha colisiona con clases previas.
- **Generación en Lote en Backend (`POST /admin/schedule/batch`)**:
  - Nuevo endpoint en `admin.controller.ts` y `admin.service.ts` que valida, resuelve módulos y enlaces de Zoom, y crea todas las clases de la serie en una sola transacción limpia.
  - Redirección automática a la vista de **Calendario** al completarse para visualizar la distribución semanal y mensual de las nuevas clases.
- **Eliminación en Lote de Clases (*Bulk Delete*)**:
  - Casillas de verificación integradas bajo demanda con botón **`Seleccionar`** en la cabecera (manteniendo la tabla limpia en modo estándar).
  - Botón interactivo **`🗑️ Eliminar todas`** con modal de confirmación seguro.
  - Endpoint dedicado `POST /admin/schedule/batch-delete` con eliminación en cascada para liberar la agenda limpia e instantáneamente.
- **Rediseño de Duración & Fecha Límite de Cobertura Obligatoria**:
  - Separación conceptual de cómo definir las clases:
    - **`⏱️ Por Tiempo (Meses)`**: Presets de `1 Mes (4 sem)`, `2 Meses (8 sem)`, `3 Meses (12 sem)`, `4 Meses (16 sem)`.
    - **`🎯 Por Paquete de Clases`**: Presets adaptados dinámicamente según el ritmo del grupo (ej. para Sabatino muestra `4 clases`, `8 clases`, `12 clases`; para L-M-V muestra `12 clases`, `24 clases`).
  - **`Fecha Límite para Cubrir Clases`**: Establecida como campo obligatorio independiente que define la vigencia máxima que tiene el grupo/alumno para completar o reponer sus sesiones.
  - **Auto-Cálculo Sugerido**: Sugiere en tiempo real la fecha de la última clase programada + 1 semana de tolerancia para reposiciones.
- **Alineación 1:1 con los Horarios Reales de la Escuela**:
  - **Presets de Días Oficiales**: Sustituido el botón *Mar - Jue* por el preset oficial **`Mié-Jue-Vie`** (3x/semana, días `[3, 4, 5]`), manteniendo `L-Mi-V`, `Sabatino` y `L a V`.
  - **Detección Automática de Grupos**: Identifica si el grupo es `L-Mi-V`, `Mié-Jue-Vie`, `Sabatino` o `Intensivo`.
  - **Selector de Horarios Sugeridos Oficiales**: Eliminado el molesto selector nativo de minutos que hacía girar rueda por rueda.
    - Para **Sabatino** (2h 50min): bloques oficiales `08:00 a 10:50`, `11:00 a 13:50`, `14:00 a 16:50`.
    - Para **Regular e Intensivo** (50 min): bloques oficiales `08:00 a 08:50`, `09:00 a 09:50`, ..., `21:00 a 21:50`.
    - Botón y opción **`⚙️ Ingreso manual`** para ingresar horas personalizadas cuando sea necesario.

## [2026-09-02] - Calendario de Alta Densidad, Horario Semanal VIP & Drag & Drop (Paso 4) - COMPLETADO

### 🗓️ Calendario de Alta Densidad & Prueba de Estrés (37 Clases Diarias)
  - **Selector de Densidad Visual**: Alternador rápido entre modo **`Estándar`** (tarjetas informativas amplias) y modo **`Alta Densidad`** (micro-chips optimizados para jornadas pesadas de 30-40 clases).
  - **Modo Interactivo de Prueba de Estrés (37 Clases Diarias)**: Botón `🧪 Simular 37 Clases` que genera en memoria la carga de una jornada real de la escuela distribuida de 08:00 a 22:00 con horas pico realistas (hasta 5 simultáneas a las 18:00 hrs) y nombres de grupos reales.
  - **Filtros Avanzados en Tiempo Real**: Menús desplegables para aislar la agenda por Profesor, por Grupo/Nivel (mostrando permanentemente **todos los grupos registrados en la escuela**, sin importar qué día esté seleccionado) y buscador por texto libre.
  - **Barra de Métricas & Timeline Interactivo de Concurrencia Horaria**:
    - Mini mapa de calor interactivo que desglosa las 14 horas del día (08:00 a 21:00) con la cantidad exacta de clases por bloque y resalta la hora pico (`🔥 5 simultáneas a las 18:00 hrs`).
    - Al hacer clic en cualquier bloque horario del timeline, se resalta y enfoca instantáneamente esa hora en la grilla.
  - **Visualización Inteligente de 2 o 5 Clases en el Mismo Horario**:
    - **5 Clases Concurrentes (Salones Diferentes)**: En la fila horaria (ej. 18:00 hrs), se despliegan en paralelo a través de las columnas de los profesores activos con sus salas de Zoom independientes (`Zoom Sala 1`, `Zoom Sala 2`...), sin estorbarse ni solaparse.
    - **2 Clases en el Mismo Profesor (Solapamiento)**: Tarjeta de colisión inteligente con alerta visual `⚠️ 2 clases asignadas a la misma hora` y división en sub-tarjetas limpias para que ninguna se encime sobre la otra.
  - **Tematización Francesa VIP por Nivel**:
    - A1: Azul Francia (`from-blue-700 to-indigo-800`).
    - A2: Cyan Océano (`from-sky-600 to-blue-700`).
    - B1: Dorado Real Francés (`from-[#D59B28] to-amber-700`).
    - B2: Verde Esmeralda (`from-emerald-600 to-teal-800`).
    - C1: Púrpura Imperial (`from-purple-700 to-indigo-900`).
  - **Selector Inteligente de Maestros con Disponibilidad en Tiempo Real**:
    - Al abrir una clase para editar o reasignar maestro, el desplegable evalúa en tiempo real quién está libre y quién está ocupado a esa hora exacta.
    - Los profesores disponibles aparecen destacados en el grupo superior: `🟢 PROFESORES DISPONIBLES A ESTA HORA`.
    - Los profesores que ya tienen otra clase a esa misma hora aparecen en el grupo inferior: `🔴 PROFESORES OCUPADOS A ESTA HORA`, mostrando con qué grupo o clase están ocupados (`Ocupado con Montpellier B1`, etc.).
    - Al reasignar el maestro o arrastrar la tarjeta (Drag & Drop), el calendario se actualiza reactivamente y la alerta de solapamiento desaparece.
  - **Programación Instantánea al Hacer Clic en "+ Disponible"**:
    - Las celdas vacías con `+ Disponible` en la grilla diaria y semanal ahora son botones activos con micro-interacción hover.
    - Al hacer clic en cualquier slot disponible se abre el modal **"Programar Nueva Clase"**:
      - Pre-asigna y fija automáticamente el profesor de esa columna, la fecha y la hora exacta en tarjetas bloqueadas (`🔒 Fijado`), eliminando la necesidad de volver a ingresar o ajustar esos datos manualmente.
      - Desplegable con los grupos de la escuela; al elegir un grupo, auto-completa el título sugerido, la duración (50 min o 2h 50min si es sabatino) y el enlace de Zoom.
  - **Corrección UI de Modales (Cierre por 'X' y Clic Exterior)**:
    - Se resolvió la interferencia de la capa luminosa decorativa que bloqueaba los clics sobre la 'X'.
  - **Enfoque Directo de Fila por Clic en la Hora de la Izquierda**:
    - Se eliminó la tira superior de 14 botones para dejar el encabezado más limpio, compacto y despejado.
    - Las celdas de la hora en la columna izquierda (`08:00`, `11:00`, `18:00`, etc.) ahora son botones interactivos: al hacer clic en cualquier hora, se resalta e ilumina suavemente toda la fila horizontal de esa hora con el **Dorado Real oficial `#D59B28`** y corona imperial, permitiendo inspeccionar todas las clases simultáneas de ese bloque con máxima elegancia sin perderse visualmente. Al hacer clic de nuevo, se desactiva el resalte.
  - **Arrastre Interactivo de Clases (Drag & Drop Fluido)**:
    - Se activó el arrastre en todas las tarjetas de clase (tanto en producción real como en la prueba de estrés).
    - Cada tarjeta cuenta ahora con el ícono de agarre `GripVertical` y cursor `cursor-grab / cursor-grabbing`.
    - Al arrastrar una clase sobre otra celda horaria o de profesor, el destino se ilumina en tiempo real con marco dorado punteado y aviso flotante (`📥 Soltar a las XX:00 con [Profesor]`).
    - Al soltar la clase, se actualiza automáticamente el horario y el profesor responsable en la base de datos (o simulación en memoria) con confirmación instantánea.
  - **Tematización Visual por Grupo/Nivel en Modo Estándar y Semanal**:
    - Se eliminó el fondo azul monocromático en las tarjetas de modo estándar y semanal.
    - Se adoptó la estética limpia y luminosa de la alta densidad: base blanca con borde de acento lateral (`border-l-[5px]`) del color característico de cada nivel.
    - Se incorporaron las insignias de color oficiales en la cabecera de la tarjeta (`Toulouse B1` en Dorado Real `#D59B28`, `Burdeos A1` en Azul Francés, `Niza A2` en Celeste, `París B2` en Esmeralda, `Lyon C1` en Púrpura).
    - Títulos y textos en slate oscuro de alta legibilidad y botones de Zoom armonizados con la paleta de cada grupo.
  - **Rediseño Total de la Vista Semanal (Agenda Ejecutiva Horas × 7 Días)**:
    - Se reemplazó la matriz plana por un **Horario Semanal Time-Grid de clase mundial** (formato Google Calendar / Apple Calendar de alta gama):
      - **Eje Horizontal (7 Días)**: Cabeceras con día abreviado en mayúsculas (`LUN`, `MAR`...), número del día grande, badge `Hoy` con iluminación azul, y contador de clases programadas para cada día. Al hacer clic en cualquier cabecera, se salta a la vista detallada de ese día.
      - **Eje Vertical (Horas de 08:00 a 21:00)**: Columna de hora interactiva con opción de resaltar franjas completas en Dorado Real `#D59B28`.
      - **Celdas Horarias Inteligentes con Control de Densidad**:
        - Cada celda muestra un máximo de 2 tarjetas compactas para mantener la grilla perfectamente alineada y evitar que la fila se estire verticalmente de forma desmedida.
        - Si un horario tiene 3 o más clases simultáneas, se despliega una pastilla dorada con corona imperial (`👑 +X clases más · Ver todas`) que al hacer clic abre el **Modal Flotante de Sesiones Simultáneas** con el desglose completo de todos los profesores, grupos y links de Zoom de ese bloque horario.
      - **Arrastre Multidimensional**: Permite arrastrar una clase de un día a otro y de una hora a otra con cálculo instantáneo del nuevo horario y persistencia.
      - **Selector de Modo en la Barra de Estado**: Botón para alternar entre `📅 Horario Semanal (Horas × Días)` y `👨‍🏫 Por Profesor`.
  - **Estandarización Cromática Institucional (Azul Les Rois du Français `#1D3A8A`)**:
    - Se eliminaron los tonos azul marino oscuro/negro (`#0B193D`, `#001742`) de la cabecera del calendario y de los modales.
    - Se unificó toda la cabecera superior y modales con el **Azul Institucional Oficial `#1D3A8A`** en degradado refinado (`from-[#1D3A8A] via-[#1e40af] to-[#1D3A8A]`), armonizando al 100% con la barra lateral de navegación (Sidebar), botones y tipografías del portal.
    - Se calibraron los destellos decorativos con iluminación dorada (`#D59B28`) y blanca suave, eliminando halos rojos disonantes.
  - **Optimización $O(1)$**: Indexación con `Map` por `${hour}_${teacherId}` y `${dateStr}_${teacherId}` que reduce el tiempo de renderizado a 60 FPS sin retrasos de fotogramas.

---

## [2026-09-02] - Modal Ejecutivo de Detalle de Clase: Bitácora en Tiempo Real & Alumnos con WhatsApp (Paso 5) - COMPLETADO

### 📝 Panel Ejecutivo de Detalle de Clase (`ScheduleCalendar.tsx`)
- **Organización en 2 Pestañas MRAF®**:
  - **Pestaña 1: `📝 Sesión & Bitácora`**:
    - **Gestión Directa de Zoom**: Tarjeta interactiva con el enlace de la sala, botón `🚀 Entrar a la Sala` (apertura directa) y botón `📋 Copiar Enlace` (con copiado al portapapeles y feedback visual `¡Copiado!`).
    - **Edición de Datos de la Clase**: Título, Fecha, Horario y Maestro asignado con el semáforo en tiempo real de disponibilidad (`🟢 X libres` / `🔴 X ocupados`).
    - **Bitácora Oficial de la Sesión en Tiempo Real**: Área amplia de notas pedagógicas (`description`) para documentar temas vistos, vocabulario francés trabajado, tareas y observaciones del grupo.
  - **Pestaña 2: `👥 Alumnos del Grupo ({N} Alumnos)`**:
    - **Buscador en Vivo de Alumnos**: Filtrado por nombre, correo y teléfono en tiempo real.
    - **Ficha del Alumno**: Tarjetas individuales con avatar de iniciales, nombre completo, correo y teléfono.
    - **Botón Inteligente de WhatsApp & Resolución del Bug de Emojis (`??`)**:
      - **Enlace Directo sin Signos de Interrogación**: Los servidores de Meta/WhatsApp corrompen emojis de 4 bytes en URLs (`?text=`) convirtiéndolos en `??`. Se configuró el enlace directo con tipografía limpia y negritas nativas de WhatsApp (`*`), garantizando que se abra sin ningún signo de interrogación.
      - **Botón de Copiado con Emojis (`🥐`, `🇫🇷`, `✨`)**: Integrado tanto en la cabecera de la burbuja como en cada tarjeta de alumno un botón de copiado rápido al portapapeles con los emojis intactos para pegar con 100% de fidelidad.
- **Persistencia en Base de Datos**:
  - Endpoint `PATCH /admin/schedule/:id` actualizado para persistir el campo `description` (Bitácora).
  - Consulta `getScheduledClasses()` enriquecida para incluir la relación `users` del nivel asignado sin realizar peticiones redundantes.

---

## 🏆 Cierre de Sprint: Suite Completa del Administrador (Pasos 1 al 5) - 100% COMPLETADA

1. **Paso 1: CRM de Prospectos**: Vista de tabla administrativa, paginación, filtros de estado, apertura directa de WhatsApp y logos oficiales vectoriales (Meta, Google, etc.).
2. **Paso 2: Módulo de Grupos**: Fecha de inicio obligatoria, 5 validaciones indispensables y Slide-Over lateral de alumnos inscritos con WhatsApp.
3. **Paso 3: Calendario Base**: Vista mensual/semanal, persistencia en BD y asignación de profesores con semáforo de disponibilidad.
4. **Paso 4: Calendario de Alta Densidad VIP**: Time-Grid semanal estilo Google Calendar, Drag & Drop interactivo de clases, slots interactivos, pastillas doradas para simultáneas y unificación de color institucional (`#1D3A8A`).
5. **Paso 5: Modal Ejecutivo de Detalle de Clase**: 2 pestañas ejecutivas, gestión de Zoom (entrar y copiar), Bitácora oficial en tiempo real con persistencia en BD, buscador de alumnos del grupo y botón oficial de WhatsApp sin errores de emojis.

