# TRASPASO: todo el trabajo hecho y cómo seguirlo

Escrito el 13 de diciembre de 2026 por Claude para Alfonso Alcaide Cornejo (`aalcaide45cy`).
Está pensado para que **otra cuenta de Claude** lo lea entero y continúe el trabajo al pie de la letra.
Los datos salen del repo, de los documentos de `docs/` y de las notas del proyecto. Lo que no se pudo
comprobar hoy está marcado como **(sin comprobar)**.

---

## 0. Instrucciones para el próximo Claude (empieza aquí)

Alfonso te dirá algo como "sigue el trabajo del último md". Haz esto, en orden:

1. **Lee este archivo entero**, luego `docs/PLAN_MEJORA.md` (plan general de Juego Indefinido) y, si
   toca la hamburguesería, `/mnt/project-files/PLAN_HAMBURGUESERIA.md` y el `README.md` del zip más nuevo.
2. **Habla en español sencillo.** Alfonso es principiante con GitHub y no programa. Explica qué haces
   y por qué, sin jerga. Los documentos y comentarios del código también van en español.
3. **Lee la memoria del proyecto** (`/channel_private/MEMORY.md` y los ficheros que enlaza). Trátala
   como notas útiles, no como verdad absoluta: comprueba lo que pueda haber cambiado.
4. **Pregunta a Alfonso qué juego toca hoy** si no lo dice: *Juego Indefinido* (3D, mundo grande) o
   *Burger Bedlam* (hamburguesería). Son dos juegos distintos con carpetas distintas (sección 1).
5. **Antes de tocar nada, comprueba el estado real de GitHub** (sección 2). Esta lista es de la fecha
   de arriba y puede haber cambiado.
6. **Trabaja y prueba tú mismo** (Godot corre en la nube, sección 5). No entregues sin probar.
7. **Adjunta capturas** de lo que cambies (sección 4, regla 5).
8. **Al terminar**: sube a GitHub (push permitido), actualiza la memoria con lo que un Claude nuevo
   tendría que preguntar otra vez, y resume en pocas líneas qué hiciste y qué falta.

Reglas que no se discuten: Godot 4.7 con **GDScript, sin .NET**; objetivo **Steam**; todo automático y
sincronizado con GitHub; no publicar nada fuera del proyecto sin permiso; no tocar la configuración
de permisos ni borrar nada sin pedirlo.

---

## 1. Dónde se trabaja (carpetas y sitios)

| Qué | Dónde | Notas |
|---|---|---|
| **Juego Indefinido** (repo) | https://github.com/aalcaide45cy/JuegoIndefinido | Único repo al que el proyecto tiene acceso de escritura. |
| Juego Indefinido en el PC de Alfonso | `M:\apps\JuegoIndefinido\juego-indefinido` | Carpeta aprobada para el proyecto (es la predeterminada). |
| **Burger Bedlam** (hamburguesería) en el PC | `M:\apps\burger-bedlam` | Carpeta aprobada. **No está en GitHub**: solo vive aquí y en los zips `burger-bedlam-hitoN.zip`. |
| Carpeta compartida del proyecto | `/mnt/project-files/` (ponerle `/` al final) | Capturas, zips, planes y docs. Es red: no buscar en toda la carpeta, no subcarpetas nuevas con la herramienta de adjuntar, y esperar ~10 s antes de releer lo que acabas de escribir. |
| Copia de trabajo en la nube | `/home/user/...` | Se pierde en unos 30 días. Lo que no esté en GitHub o en `/mnt/project-files/` se puede perder. |

Qué hay en `/mnt/project-files/`:

- `PLAN_MEJORA.md` (copia del plan general), `PLAN_HAMBURGUESERIA.md` (diseño de la hamburguesería,
  21 secciones), `MAGIA.md`, `MUNDO_NOCTURNO_STATS_BANDAS.md`, `ADDONS_RECOMENDADOS.md`,
  `FAB_ASSETS_RECOMENDADOS.md`, `UNREAL_ASSETS.md`, `LISTA.txt` (índice de las capturas del mundo).
- `burger-bedlam-hito2.zip` ... `hito11.zip` (también `hito9b`, `hito9c`, `hito10b`): **el código completo
  de Burger Bedlam en cada entrega**. El más nuevo es `burger-bedlam-hito11.zip`.
- Cientos de capturas `.jpg/.png` numeradas (ciudad, vehículos, menús, armas, asaltos...).
- Subcarpetas: `docs/` (ASSETS_Y_SONIDOS.md), `multijugador/` (MULTIJUGADOR.md), `recetas/`, `ui-rediseno/`,
  `asset-library/`, `uploads/`.
- Este archivo: `/mnt/project-files/TRASPASO.md` (copia de `docs/TRASPASO.md`).

Cómo recuperar Burger Bedlam en la nube: `mkdir /home/user/burger && cd /home/user/burger && unzip
/mnt/project-files/burger-bedlam-hito11.zip`. Allí `project.godot` ya está listo para abrir.

---

## 2. Estado real de GitHub (comprobado el 13-12-2026)

La rama por defecto del repo es `claude/project-thread-s1xxaq` (el prototipo 0.1). `main` es el
prototipo viejo; **nada de lo nuevo está unido a `main`**. Hay 45 PR, casi todos abiertos y encadenados.

### La rama buena: PR 42 (`claude/project-thread-q6xo1q` → `main`)
**Une en una sola rama las 12 ramas más recientes** (todo lo de los PR 26 a 38) y añade el plan de
mejora, controles, sonido, autoguardado, nombre definitivo y magia. Está abierto, **"clean"** (sin
choques) y **sin unir**. Es la base de todo el trabajo nuevo.

### Los PR que cuelgan de la rama del PR 42

| PR | Qué es | Estado |
|---|---|---|
| **40** | Física y destrucción del escenario (farolas, bancos, muebles se tumban y rompen) | Abierto |
| **41** | Armas y heridas: zonas del cuerpo, desmembramiento, ragdoll, atropellos | Abierto |
| **43** | Coches con física real, daños, tráfico natural (IDM) | Abierto, **"dirty": tiene choques con la rama base; hay que resolverlos** |
| **44** | IA de personajes (árbol de comportamiento, pelear, esquivar, ropa). Está apilado sobre el 41 (base `claude/project-thread-y36vzu`) | Abierto |
| **45** | Rediseño completo de la interfaz | Abierto, "clean" |

### PR viejos
Los PR **1 a 39** son la cadena antigua (cada uno apilado sobre otro). **Su contenido ya está dentro
del PR 42**, así que se pueden cerrar sin unir, pero **solo cuando Alfonso lo diga**. Los PR 4 a 11
aparecen "merged" porque se unieron dentro de la rama de la cadena, no a `main`.

### Este informe
Va por la rama `claude/project-thread-0tkpmu` (parte de la rama del PR 42) y su propio PR contra esa rama.

### Orden recomendado para unir (lo decide y hace Alfonso, o te lo pide)
1. PR 42 a `main` (después de que juegue 30 min en su PC y las pruebas estén en verde).
2. Cambiar la base de los PR 40, 41, 43, 45 a `main` (o rehacerlos) y unirlos **de uno en uno**:
   41 → 44 → 40 → 43 (resolver choques) → 45. Tras cada uno, pasar las pruebas (`tests/LEEME.md`).
3. Cerrar los PR 1 a 39 sin unir.

---

## 3. Qué se ha hecho

### 3.1 Juego Indefinido (Godot 4.7, 3D, mundo grande)

Concepto: **"vivir la vida"** en un mundo low poly con magia. Referencia de estilo dicha por Alfonso:
**"un GTA 5 en low poly"**. Primera persona (V cambia a tercera), tono oscuro, día y noche, hierba ficticia
"Hoja de Bruma" (siempre ficticia, para evitar clasificación por drogas). Nació como "Elixir Clandestino"
(herborista que hace pociones prohibidas); el nombre **definitivo desde el 24-11-2026 es "Juego Indefinido"**.

Por sistema (rama del PR 42, salvo lo que se diga):

- **Base**: inventario de 63 casillas, tienda, dinero (limpio y negro, con blanqueo), vida, nivel y
  habilidades, panel admin (F1), guardado en varias ranuras con `.bak`, logros, panel de ajustes del mundo.
- **Recetas y efectos**: caldero con 7.296 recetas generadas, efectos temporales, médico y convalecencia.
- **Negocios y economía**: inmobiliaria, concesionario, alquileres, licencias, mercado, cartera, clientes.
  Datos en `scripts/datos/negocios.gd`. Equilibrada en un repaso (ver `docs/DISENO.md`, `docs/MEJORAS.md`).
- **Mundo grande 10 x 10 km** cargado por trozos de 128 m (origen en la plaza), ~119-135 asentamientos
  (ciudades, pueblos, aldeas) con 6 estilos, montañas hasta ~550 m con carreteras y quitamiedos, túneles,
  clima, música y ambiente por zona y hora. Docs: `docs/MUNDO_GRANDE.md`, `docs/CIUDADES.md`,
  `docs/PLAN_CIUDADES_VIVAS.md`.
- **Ciudades vivas**: peatones, tráfico, semáforos, cebras, ceder el paso, atropellos, modo volar, aviones y
  helicópteros, plaza con fuente y parques, ciudades variadas (casco antiguo, giros suaves).
- **Interiores**: todas las casas y edificios son visitables, con escaleras, pisos, servicios y estilos
  variados; negocios con interior (restaurante, bar, cafetería, panadería, taberna, taller).
- **Oficios y variedad**: 10 oficios (peluquería con catálogo de peinados, barbería, etc.). Docs:
  `docs/OFICIOS_Y_VARIEDAD.md`.
- **Policía, taxi y gasolineras**: estrellas de búsqueda, refuerzos, detención. `docs/POLICIA_TAXI_GASOLINERAS.md`.
- **Asaltos a casas**: forzar, ruido, botín, vecinos que despiertan y atacan. `docs/ASALTOS.md`.
- **Combate**: 16 armas, sangre, charcos, gritos. **PR 41** añade zonas del cuerpo, desmembramiento y
  ragdoll (ver 3.3 de reglas técnicas).
- **Vehículos**: 15+ modelos (también helicóptero, avioneta, tráiler y remolques). **PR 43** les da física
  real, suspensión, daños y tráfico IDM.
- **Mundo nocturno, estadísticas y bandas**: diseño en `docs/MUNDO_NOCTURNO_STATS_BANDAS.md`, parte hecha
  (fases 0-5 y parte de la 7).
- **Estilo low poly e interfaces**: tema común; **PR 45** lo rehace del todo (tema Inter, pestañas,
  buscador, mando; ver `docs/INTERFAZ.md` en ese PR).
- **Chat, mapa grande** (se ve dónde estás y hacia dónde miras), **panel admin para aparecer cualquier cosa**,
  menú de gráficos con presets.
- **Magia (jugable en el PR 42)**: 4 escuelas, 12 hechizos, maná, se aprende usándola, es ilegal (la policía
  y la gente la ven). F lanzar, Q cambiar, K grimorio. Doc: `docs/MAGIA.md`.
- **Controles y sonido**: reasignar teclas, mando completo, volúmenes (bus "Efectos"), autoguardado cada 5 min.
- **Steam (preparación)**: `export_presets.cfg` (Windows y Linux), `docs/STEAM.md` con la lista de pasos.
- **Multijugador**: solo diseño (`/mnt/project-files/multijugador/MULTIJUGADOR.md`).
- **Assets**: Quaternius y Kenney (CC0), apuntados en `CREDITS.md`. La biblioteca Fab de Alfonso no se usa aún.
  Addons recomendados (MIT): Drop-In Ragdoll y LimboAI, **sin integrar** (ver `ADDONS_RECOMENDADOS.md`).

### 3.2 Burger Bedlam (hamburguesería, segundo juego, empezó el 24-11-2026)

Simulador de hamburguesería en **primera persona** con objetos reales (referencia: Fast Food Simulator),
Godot 4.7, GDScript, low poly, clientes con caras muy expresivas. Nombre provisional "Burger Bedlam".
Código en `M:\apps\burger-bedlam` y en los zips (~9.000 líneas de GDScript en `scripts/`).

| Hito | Qué trae |
|---|---|
| 1 | Local de 2 mesas, clientes con cara expresiva, plancha (la carne cambia de color), montaje, cobro con estrellas y propina, resumen del día |
| 2 | Menú ampliado (perrito, patatas, bebidas), freidora, rodillo, máquina de bebidas, almacén con existencias, pedido de ingredientes, precios ajustables |
| 3 | Primera persona: WASD, ratón, clic izq. coger/soltar/usar, clic der. espátula |
| 4 | Paredes, techo y mobiliario KayKit Restaurant Bits (CC0), menú de pausa, guardado en `user://partida.json` |
| 5 | Comida, cajas, salsas, neveras de acero, suelo de baldosas, cielo e iluminación |
| 6 | Abrir/cerrar el local (tecla H), reloj y calendario, horario semanal con festivos (`scripts/gestion.gd`) |
| 7 | Modelos Kenney (CC0): coches, camión de reparto, caja registradora, plantas |
| 8 | Coches con cristales transparentes y conductor sentado, camión apoyado en el suelo |
| 9 / 9b / 9c | Modo construcción (tecla B, `scripts/construccion.gd`): muebles con huecos, paredes con techo, pintura, suelos, terreno, ambiente = propina. Apuntado asistido al soltar objetos |
| 10 / 10b | Empezar desde un solar (3.000 €), equipo construible, campana obligatoria, aparatos (tecla F, 16 nuevos, factura de luz, humo), personal (cajero, cocinero, reponedor), cadena de locales, inventario de 5 huecos, ayuda F1 |
| 11 | Menú principal, mapa del barrio con 8 solares en 7 zonas (`scripts/mapa.gd`), objetos revisados con fotos (espátula al derecho, vaso visible) |

**Hito 11 es lo último entregado** (zip `burger-bedlam-hito11.zip`). El código **no está en GitHub**.
Propuesto como siguiente por el hilo anterior: cobrar en caja (tarjeta y cambio), envolver y embolsar, salsas a mano.
Del plan original (`PLAN_HAMBURGUESERIA.md`) siguen por hacer: helados, caducidad de ingredientes, tipos de
cliente especiales, eventos, reseñas, logros, mejoras de máquinas por niveles, ventilación afinada, accesibilidad,
sonido y preparación para Steam.

---

## 4. Preferencias y reglas de trabajo de Alfonso

1. **Idioma y tono**: español sencillo y preciso. Resumen primero, sin jerga.
2. **Todo automático y sincronizado con GitHub**: puedes hacer push. Rama de trabajo de cada hilo:
   la que indique el sistema (`claude/project-thread-xxxxxx`). No empujar a otras ramas sin permiso.
3. **Un PR por tema, contra la rama de integración** (`claude/project-thread-q6xo1q`, o `main` cuando
   se una el 42). **Nunca encadenar PR** (eso causó los 40 PR atascados).
4. **Probar antes de entregar**: pruebas automáticas en la nube y, en Burger Bedlam, **entrada real**
   (eventos de ratón reales, no solo llamar a funciones). Alfonso dijo: "estas cosas debes de comprobarlas todas".
5. **Adjuntar capturas** siempre. Cópialas a `/mnt/project-files/` (sin subcarpetas con la herramienta de
   adjuntar; la herramienta da error 429 si vas muy rápido).
6. **Estilo visual**: todo low poly, tipo "GTA 5 low poly". Assets solo CC0 o licencia compatible con venta;
   apuntar cada uno en `CREDITS.md`.
7. **Reglas de rendimiento** (no romperlas):
   - `Construir.material()` da materiales **compartidos**; si algo cambia de color en juego, pedir antes
     `Construir.material_propio(nodo)`.
   - Las mallas sin script se **fusionan** al arrancar (por edificio y por celda de 16 m). Lo que deba moverse
     tiene que colgar de un nodo con script.
   - Luces de `Construir.luz` van al grupo `luces_lod` (se apagan lejos). Física e IA solo cerca del jugador.
   - Objetos que se muevan o rompan: crearlos con `ObjetoFisico`, no en `ConstructorMalla`.
8. **Reglas de personajes** (PR 41/44): las armas llaman a `Cuerpo.impactar(...)`; al morir, cada personaje
   debe llamar a `Cuerpo.al_morir(self, modelo, dir, fuerza)`. Conservar esas llamadas al tocar personajes.
9. **Interfaz** (PR 45): ventanas nuevas con `marco(titulo, sub, tam)`; nunca un `ScrollContainer`
   expandible dentro de `panel_centrado()`.
10. **Datos en un solo sitio**: números y precios en `scripts/datos/`, no repartidos en el código.
11. **Memoria del proyecto**: guarda en `/channel_private/` lo que otro Claude tendría que volver a preguntar.
12. **Modelos de Claude**: el modelo "sonnet" no está disponible para crear hilos; omitir `model`.
13. **Contenido violento / drogas**: opción para apagar la sangre, hierbas ficticias, aviso de contenido.

---

## 5. Cómo se prueba en la nube (Godot funciona aquí)

```bash
# 1. Bajar Godot (si no está): Godot_v4.7.1-stable_linux.x86_64.zip de
#    github.com/godotengine/godot/releases (o godot-builds). Descomprimir y llamar al binario `godot`.
godot --headless --path . --import                         # primera vez y al cambiar de rama (~23 s)
godot --headless --path . res://tests/prueba_magia.tscn     # una prueba; acaba en "RESULTADO: TODO BIEN" o "FALLO:"
xvfb-run -a -s "-screen 0 1920x1080x24" godot --path . --resolution 1920x1080 \
  --rendering-driver opengl3 res://tests/captura_magia.tscn -- /carpeta   # capturas
```

- Lista completa de pruebas y capturas: `tests/LEEME.md` (hay ~60 escenas de prueba).
- Pruebas largas (conducción completa, captura de todos los menús ~8 min) mejor en segundo plano.
- **Regla de repetición**: si algo falla, vuelve a lanzar **solo lo que falló**; no repitas toda la suite sin motivo.
- Burger Bedlam: `godot --path . -- --auto --shots=/tmp/capturas` (robot que juega, ~15 min, lanzar en segundo
  plano). Opciones útiles: `--obra`, `--solar`, `--clicreal`, `--real`, `--inventario`, `--apuntar`,
  `--orientacion`, `--menu_test`, `--ratonmenus`, `--foto_al_cargar=NOMBRE`. Prueba de coches: `tests/coches.tscn`.
  - Menús: probar con `--ratonmenus` **sin** `--auto`; `--menu_test` sin `--auto` y sin `partida.json`.
  - Tras tocar modelos, sacar fotos del objeto en mano, encimera y suelo (`--auto --orientacion`) y mirarlas.
- Red de la nube: solo ciertos sitios. Kenney sí se baja con `git clone --sparse https://github.com/shorepine/kenney`
  (kenney.nl, itch.io y quaternius.com están bloqueados desde la nube).
- Cómo entregar Burger Bedlam al PC de Alfonso: zip `burger-bedlam-hitoN.zip` copiado a su carpeta y
  descomprimido en `M:\apps\burger-bedlam` (con las herramientas de dispositivo, tras pedir acceso).

---

## 6. Pendientes y siguientes pasos (en orden)

### A. Lo que tiene que hacer Alfonso (Claude se lo recuerda y le guía)
1. **Revisar y unir el PR 42** en GitHub (Merge pull request). Es lo más importante y desbloquea todo.
2. **Desactivar a mano** las tareas programadas de Windows "Sincronizar con GitHub" y "GestorVentas
   vigilante": abren ventanas de PowerShell. (Programador de tareas de Windows → desactivar.)
3. **Crear un repo privado para Burger Bedlam** en GitHub y añadirlo al proyecto, para poder subir su código.
   Mientras tanto vive solo en el PC y en los zips.
4. Probar 30 min el juego unido en su PC (RTX 4090) y decir qué falla.
5. Decidir lo pendiente de Steam: precio, acceso anticipado o lanzamiento completo (`docs/STEAM.md`).

### B. Juego Indefinido: lo que Claude puede hacer ya
1. **Resolver los choques del PR 43** (coches) con la rama base y pasar `tests/prueba_conduccion.tscn`.
2. **Unir en orden** los PR 41, 44, 40, 43, 45 (sección 2) cuando Alfonso lo apruebe, con pruebas en verde.
3. **Hito H2 "Primera hora"** (`docs/PLAN_MEJORA.md` §6): tutorial de 8 pasos, metas visibles, eventos
   aleatorios, reputación.
4. **Hito H3 "Vivir la vida"**: carrera en 5 rangos, 10 oficios nuevos con minijuego, negocio propio.
5. **Pulido de interfaz** (pendiente del PR 45): teléfono, caldero, casino, médico y minijuegos con
   pestañas y búsqueda.
6. H4 magia más profunda, H5 pulido (estilo unificado, sonido 3D, accesibilidad, LOD), H6 Steam (icono propio,
   cápsulas, logros `ACH_*` en Steamworks, GodotSteam, nube, página, demo para Next Fest).
7. Probar los addons Drop-In Ragdoll y LimboAI, **cada uno en su propio PR**.
8. Riesgos a vigilar: rendimiento al sumar IA + física + gore (medir con `tests/medir_rendimiento.tscn`),
   todo probado solo en una 4090, alcance sin fin (cerrar hitos antes de abrir otros).

### C. Burger Bedlam: siguiente hito (hito 12)
1. Pedir a Alfonso que **cree el repo** (A.3) y subir el código; hasta entonces seguir con zips.
2. **Cobrar en caja**: pago con tarjeta o efectivo y dar cambio.
3. **Envolver y embolsar** el pedido; **salsas a mano**.
4. Seguir el plan: helados, caducidad, clientes especiales, eventos y reseñas, mejoras de máquinas,
   logros, accesibilidad, sonido, preparación para Steam.
5. Cada hito: probar con entrada real, fotos de objetos, capturas, nuevo zip `burger-bedlam-hito12.zip`
   en `/mnt/project-files/`, y actualizar la memoria `juego-hamburgueseria*`.

---

## 7. Mapa rápido de documentos

| Tema | Dónde |
|---|---|
| Plan general y auditoría | `docs/PLAN_MEJORA.md` |
| Diseño, economía, mejoras | `docs/DISENO.md`, `docs/MEJORAS.md`, `PLAN.md` |
| Magia | `docs/MAGIA.md` |
| Steam | `docs/STEAM.md` |
| Pruebas | `tests/LEEME.md` |
| Mundo, ciudades, oficios, asaltos, policía, vehículos | `docs/MUNDO_GRANDE.md`, `CIUDADES.md`, `OFICIOS_Y_VARIEDAD.md`, `ASALTOS.md`, `POLICIA_TAXI_GASOLINERAS.md`, `VEHICULOS_IA.md` |
| Física, vehículos, IA, interfaz (en sus PR 40, 43, 44, 45) | `docs/FISICA_DESTRUCCION.md`, `VEHICULOS_Y_TRAFICO.md`, `IA_PERSONAJES.md`, `INTERFAZ.md` |
| Hamburguesería | `/mnt/project-files/PLAN_HAMBURGUESERIA.md` y `README.md` dentro del zip |
| Créditos de assets | `CREDITS.md` |

---

## 8. Guía paso a paso: configurar la otra cuenta de Claude

Hazlo en este orden. Si un menú se llama distinto en tu pantalla, busca el parecido (las pantallas de Claude cambian).

**Paso 1. Entra con la otra cuenta** en https://claude.ai (la cuenta nueva, no la de ahora).

**Paso 2. Conecta GitHub.** Ve a https://claude.ai/connect-github, inicia sesión en GitHub con **`aalcaide45cy`**
y autoriza. Después instala la app de Claude en el repo: https://github.com/apps/claude/installations/select_target
→ elige tu cuenta → "Only select repositories" → **JuegoIndefinido** → Install. (Sin esto Claude no puede subir cambios.)

**Paso 3. Crea un proyecto nuevo** en Claude (sección Proyectos) llamado **JuegoIndefinido**. Añade el repositorio
`aalcaide45cy/JuegoIndefinido` en los ajustes del proyecto (apartado de repositorios).

**Paso 4. Instrucciones del proyecto.** En los ajustes del proyecto pega el texto del apartado **9.2** de este archivo
("Instrucciones del proyecto").

**Paso 5. Sube los documentos clave** a los archivos del proyecto (los tienes en tu carpeta del juego o en GitHub):
`docs/TRASPASO.md` (este archivo), `docs/PLAN_MEJORA.md`, `docs/MAGIA.md`, `docs/STEAM.md`, `PLAN_HAMBURGUESERIA.md`
y el último zip `burger-bedlam-hito11.zip`. Los zips de Burger Bedlam y las capturas viejas están en la carpeta
compartida del proyecto anterior: **descárgalos antes de dejar esa cuenta**, porque la carpeta compartida pertenece
a ese proyecto y la otra cuenta no la verá.

**Paso 6. Da acceso a tus carpetas del PC.** Abre la app de escritorio de Claude (Mac/Windows) con la cuenta nueva,
ve a *Ajustes → Claude Code → Remote Control → Add folder* y añade:
- `M:\apps\JuegoIndefinido\juego-indefinido`
- `M:\apps\burger-bedlam`
Acepta los avisos de aprobación cuando salgan. Para el hilo, pulsa "conectar dispositivo" si Claude lo pide.

**Paso 7. Crea el repo de Burger Bedlam** (recomendado): en GitHub, *New repository* → nombre `burger-bedlam` →
**Private** → Create. Añádelo también al proyecto (Paso 3) y a la app de Claude (Paso 2). Así por fin el
código de la hamburguesería estará en GitHub y no solo en tu PC.

**Paso 8. Desactiva las tareas de Windows** "Sincronizar con GitHub" y "GestorVentas vigilante" (Programador de
tareas → clic derecho → Deshabilitar). Abren PowerShell solo.

**Paso 9. Primer mensaje:** abre un hilo nuevo en el proyecto y pega el prompt del apartado **9.1**. Elige el juego
con el que quieres seguir (Juego Indefinido o Burger Bedlam) en la última línea.

**Paso 10. Comprueba que funciona:** pídele "dime en qué carpetas trabajas y cuál es el estado del PR 42".
Debe nombrar las dos carpetas de `M:\apps\` y decir que el PR 42 está abierto y sin unir. Si no, repite pasos 2 a 6.

---

## 9. Textos para copiar y pegar

### 9.1 Prompt para el primer mensaje (copiar todo lo que hay dentro del recuadro)

```text
Hola. Continúas un trabajo hecho por otra cuenta de Claude. Soy Alfonso Alcaide Cornejo (GitHub: aalcaide45cy),
hablo español y soy principiante con GitHub: explícame todo en español sencillo.

PRIMERO lee, entero y en este orden: docs/TRASPASO.md del repo aalcaide45cy/JuegoIndefinido (rama
claude/project-thread-0tkpmu, o main/PR 42 si ya está unido), y luego docs/PLAN_MEJORA.md. Sigue TRASPASO.md
"al pie de la letra": ahí están las carpetas, el estado real de los PR, lo hecho, mis reglas y los pasos pendientes.

Proyectos (son DOS juegos distintos, Godot 4.7, GDScript, sin .NET, objetivo Steam):
1) Juego Indefinido: 3D low poly "un GTA 5 en low poly", mundo 10x10 km, vivir la vida, magia. Repo
   github.com/aalcaide45cy/JuegoIndefinido. Carpeta en mi PC: M:\apps\JuegoIndefinido\juego-indefinido.
2) Burger Bedlam: simulador de hamburguesería en primera persona. Carpeta en mi PC: M:\apps\burger-bedlam
   (último hito entregado: 11; el código también está en burger-bedlam-hito11.zip).

Reglas:
- Todo automático y sincronizado con GitHub: puedes hacer push a la rama de trabajo que te asigne el sistema.
  Un PR por tema contra la rama de integración (claude/project-thread-q6xo1q, o main si ya se unió el PR 42).
  Nunca encadenes PR. No cierres ni unas PR sin que yo lo diga.
- Godot corre en la nube: descarga Godot 4.7.1 de github.com/godotengine/godot/releases y prueba con
  --headless y xvfb-run --rendering-driver opengl3 (ver tests/LEEME.md y la sección 5 de TRASPASO.md).
  Prueba SIEMPRE antes de entregar; en Burger Bedlam con entrada real de ratón, y con fotos de cada objeto que toques.
- Adjunta siempre capturas de lo que cambies.
- Respeta las reglas técnicas de TRASPASO.md sección 4 (materiales compartidos, fusión de mallas, Cuerpo.impactar /
  Cuerpo.al_morir, marco() en las ventanas, datos en scripts/datos/).
- Solo assets CC0 o de licencia comercial; apúntalos en CREDITS.md.
- Guarda en la memoria del proyecto lo que otro Claude tendría que volver a preguntarme.
- No cambies permisos ni borres nada sin pedírmelo.

Empieza así: (a) comprueba el estado real de GitHub (PR 42, 40, 41, 43, 44, 45 y las ramas); (b) dime en qué
carpetas trabajas; (c) dime en 5 líneas qué entendiste y cuál es el siguiente paso de la sección 6 de TRASPASO.md;
(d) espera mi OK para empezar. Hoy quiero seguir con: [ESCRIBE AQUÍ: Juego Indefinido / Burger Bedlam / otra cosa].
```

### 9.2 Instrucciones del proyecto (pegar en los ajustes del proyecto)

```text
Alfonso Alcaide Cornejo (aalcaide45cy) hace dos juegos en Godot 4.7 (GDScript, sin .NET) para Steam, programados
por Claude mientras él indica. Habla español y es principiante con GitHub: responde siempre en español sencillo.
Juego 1: Juego Indefinido (3D low poly, "GTA 5 en low poly", mundo 10x10 km, vivir la vida, magia), repo
aalcaide45cy/JuegoIndefinido, carpeta PC M:\apps\JuegoIndefinido\juego-indefinido.
Juego 2: Burger Bedlam (hamburguesería en primera persona), carpeta PC M:\apps\burger-bedlam.
Al empezar cualquier hilo, lee docs/TRASPASO.md del repo y síguelo al pie de la letra.
Reglas: todo automático y sincronizado con GitHub (push permitido a tu rama); un PR por tema, nunca encadenados;
no unir ni cerrar PR sin permiso; probar en la nube con Godot 4.7.1 (xvfb-run, opengl3) antes de entregar; adjuntar
capturas; en Burger Bedlam probar con entrada real y fotos de objetos; respetar las reglas técnicas de TRASPASO.md
sección 4; solo assets CC0; actualizar la memoria del proyecto con lo no obvio.
```

### 9.3 Qué hacer si algo falla
- *"No puedo subir a GitHub"*: repite el Paso 2 (instalar la app de Claude en el repo) y comprueba que el repo está añadido al proyecto.
- *"No veo mi carpeta del PC"*: repite el Paso 6 y que la app de escritorio esté abierta y con la cuenta nueva.
- *"No encuentro los zips o las capturas"*: están en la carpeta compartida del proyecto anterior (`/mnt/project-files/`);
  descárgalos desde allí y sube los importantes a la cuenta nueva.
- *"Godot no arranca en la nube"*: ver sección 5; descargar de nuevo el zip de Godot 4.7.1 y repetir `--import`.
