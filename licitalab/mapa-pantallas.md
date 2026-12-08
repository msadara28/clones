# LicitaLAB · Mapa de pantallas

Inventario de lo que se vio en `app.licitalab.cl` el 08-12-2026, navegando con la cuenta de Manoj
(plan sin PRO). Sirve como referencia para copiar ideas al Radar. No incluye datos de contacto
de funcionarios ni cifras internas de la cuenta.

## Menú principal (barra izquierda)

| Ícono | Sección | Dirección | Qué tiene |
|---|---|---|---|
| Casa | Inicio | `/` | Feed de eventos con pestañas y filtros (ver abajo) |
| Lupa | Búsqueda | `/search` | Lista de oportunidades con puntaje de coincidencia |
| Σ | Negocios | `/management/overview` | Mis negocios, Postulaciones, Órdenes de compra, Calendario, Documentos, Catálogo de productos |
| Barras | Analítica | `/reports/...` | Proveedor, Comprador, Productos, Mercado, Convenio marco, Término de contratos, Competidores, Equipo, Precios de mi catálogo, Personalizado |
| Rayo | Automatizaciones | `/automation/workflows` | Reglas «cuando pase X, si se cumple Y, haz Z» e Integraciones |
| Engranaje | Configuración | `/settings/...` | Perfil, Notificaciones, Búsqueda (líneas de negocio y palabras clave), Etiquetas, Usuarios, Declaración Jurada, Plantillas de IA, Suscripción |
| Personas | Red | `/network` | Directorio de proveedores para consorcios o subcontratos |
| Botón morado flotante | Agente LicitaLAB | (panel) | Chat con IA que sabe qué licitación estás viendo |

## Inicio (feed)

- Saludo con fecha.
- Pestañas: **Todo · Negocios · Competencia · Gestión**, y a la derecha **Para mí / Organización**.
- Buscador dentro del feed, filtro **Tipo de evento**, **Sin leer (99+) / Todas**, «Marcar todas como leídas».
- Tipos de evento:
  - Negocios: cambio de estado, ganado/perdido, cambio de fecha, nuevo documento, pregunta en el foro,
    apertura de ofertas publicada, orden de compra recibida, oportunidad seguida, postulación exitosa.
  - Competencia: **competidor ganó/perdió**, **competidor recibió OC**.
  - Gestión: asignación, mención en comentario, nuevo comentario.
- Cada fila: ícono por tipo, título, ID y nombre, «hace 6 h», casilla para marcar leído.

## Búsqueda (`/search`)

- Columna izquierda: **Mis resultados** (Recomendadas, Todos), **Mis vistas** guardadas (Publicadas hoy,
  No leídas, Descartadas, vistas propias) y **Búsqueda libre** en Mercado Público.
- Tabla: puntaje (% de coincidencia con estrella), nombre, ID con botón copiar, etiqueta de tipo
  («Ágil 1°», «LE», «LR»), organismo y región, monto, cierre con cuenta regresiva en rojo bajo 24 h
  («Cierra en 23h»). Punto rojo = no leída. Fila rosada = no leída.
- Al pasar el mouse por una fila: **Seguir · Asignar responsable · Descartar · Detalle**.
- Botones: «+ Filtro» (Tipo, Ver/Otros, Líneas de negocio, Organismo, Región, Fechas, Monto disponible,
  Cantidad de ítems, Score, Ordenar por), **Aplicar y guardar vista**, Columnas (elegir columnas),
  Descargar (Excel).
- Al abrir una ficha desde la lista aparece **«‹ Anterior · 1 de 619 · Siguiente ›»** para revisar
  una tras otra sin volver a la lista.

## Ficha de una licitación (`/management/tender/{ID}`)

Encabezado fijo: ID, tipo (B2, LE, Ágil 1°), estado oficial (Cerrada, Publicada, Adjudicada), estado
propio (No postulada, Ganada, Sin seguir), **puntaje % con estrella**, nombre, organismo, **«Índice de
reclamos: Alto»** (enlace al perfil del comprador), botón Comentarios, **Responsable: Asignar**,
botón «Seguir» o «Analizar», menú ⋮ (Completar con IA, Etiquetar, Enviar por correo, Ver en Mercado
Público, Marcar como no leída, Dejar de seguir, Descartar).

Menú lateral de la ficha, en 4 grupos:

| Grupo | Página | Dirección | Contenido |
|---|---|---|---|
| El negocio | Resumen | `/management/tender/{ID}` | «Palabra clave: …» que hizo calzar + interruptor **Resaltar coincidencias**; descripción; monto disponible y ofertado; responsable, RUT, fechas, ubicación, tipo |
| | Cronograma | (misma página) | Tarjetas en línea: Publicación, Cierre de preguntas, Cierre, Adjudicación; cada una «✓ Pasada» o «PRÓXIMA · 10 días»; **«+ Agregar fecha de visita a terreno»** |
| | Ítems y cantidades | (misma página) | «1 de 1 ítems coinciden con tus palabras clave», interruptor «solo los que calzan», vista Lista/Tabla, Exportar ítems; por ítem: **Ver convocatorias similares** y **Ver historial de precios** |
| | Documentos y bases | (misma página) | Tabla con filtro por palabra, casillas, **«Conversar con seleccionados»** (IA), Descargar todo; por documento: IA, Previsualizar, Descargar |
| | Preguntas | (misma página) | Foro de la licitación |
| | Criterios de evaluación | (misma página) | **Barra apilada de colores** con el % de cada criterio y leyenda |
| | Garantías | (misma página) | Plegable |
| Inteligencia | Análisis histórico | `/analysis` | Ver detalle abajo |
| | Análisis de ofertas | `/offer-analysis` | Solo con resultado publicado; ver abajo |
| Postulación | Requisitos | `/review` | Requisitos de las bases identificados por IA (botón «Generar requisitos») |
| | Postulación | `/quote_view` | Espacio de trabajo: responsables, fechas, especificaciones y comentarios |
| Gestión | Historial | `/history` | Actividad de la ficha con filtro por fechas y usuario («visitó este negocio», «envió a seguimiento») |
| | Órdenes de compra | `/purchase_orders` | OC emitidas, filtro por proveedor, Exportar |
| | Comentarios | (panel) | Comentarios del equipo con menciones |

### Análisis histórico (`/analysis`)

- Elegir **ítem analizado** (uno de los ítems de la licitación), filtro por palabra, **Analizar en: Este
  comprador (N) / Todo el mercado (N)**, enlace «¿Qué acota esto?» y panel Filtros (período, estado,
  tipo de licitación, monto, comprador, región).
- **Resumen con IA** (botón): «precio para competir, con quién compites y cómo compra este comprador».
- **Negocio de referencia** = el adjudicado más parecido, con etiquetas de qué tan comparable es
  («✓ Mismo ítem», «✕ LE vs B2», «✕ Otro comprador»), quién ganó y con cuánto, precio unitario
  adjudicado, botones **Bases · Ofertas · ✦ Por qué ganó · Abrir ficha** y «Cambiar referencia».
- **Precio y similares** (todo el mercado, último año): **«La mitad de los ganadores ofertó entre $A y
  $B»** (rango intercuartil), mediana y cantidad de adjudicados, último ganador y su precio, y un
  **gráfico de barras por rango de precio** (escala logarítmica).
- **Negocios similares**: tabla «más parecidos primero» (ítem, organismo, región, fecha, tipo, estado,
  ganador, precio unitario) con «Usar como referencia».
- **Competencia**: «quién suele ganar en similares», N proveedores, por total vendido, «ganó X de Y» con
  barra.
- **Comprador**: índice de reclamos en 5 niveles (Muy bajo → Muy alto), «N reclamos en M OC emitidas, K por
  pago», % con reclamos, reclamos por tipo (irregularidades, pago no oportuno), por modalidad, **cómo
  compra este ítem** (veces, monto, oferentes por negocio) y contactos.

### Análisis de ofertas (`/offer-analysis`)

- Botón **«✦ ¿Por qué ganó?»** (IA).
- Cifras: oferentes, oferta ganadora, oferta más alta, **rango de diferencia (%)**.
- Tabla «ordenadas de menor a mayor»: oferente y RUT, monto ofertado, **vs. ganador ($ y %)** en verde o
  rojo, estado (Adjudicada / No adjudicada); la fila ganadora en verde.

## Negocios

- **Mis negocios** (`/management/overview`): columna con conteos por etapa — En gestión (Sin iniciar,
  Preparando, Postuladas), Resultados (Esperando resultado, Ganadas, Perdidas), Sin participación.
  Vistas **Lista · Agenda · Métricas**, filtro por responsable, columnas, importar y exportar.
  Botón «Analizar» por fila en Resultados.
- Al entrar aparece un aviso **«Conoce el nuevo Mis Negocios»** con un video de 1:31.
- **Calendario**: mes con los cierres de lo que se sigue (colores por tipo), filtro por responsable,
  vista Mes, buscador por ID.
- **Catálogo de productos**: producto, especificaciones, categoría, valor unitario, stock, «disponible
  para postular».

## Analítica (reportes)

- **Equipo** (`/reports/team`): embudo Revisados → Seguidos → Descartados → Postulados → Perdidos → Ganados
  (cantidad o monto, etapas o distribución, variación), «Seguidos por responsable», **Acciones por
  usuario** (revisados, seguidos, postulados, última acción) y **Motivos de descarte** (si se activa que
  pregunte el motivo al descartar).
- **Compradores** (`/reports/buyers`): lista de compradores favoritos; por comprador: reclamos, opiniones,
  oportunidades abiertas, **contratos por renovar**; «Comprador abierto: N de M proveedores le vendieron
  por primera vez»; monto, OC, ticket medio, proveedores nuevos con variación anual; **competitividad**
  (oferentes por proceso, % con un solo oferente, % desiertas, % canceladas, comparado con su sector) y
  lista de compras sin competencia; rubros donde más gasta; proveedores; modalidad; **¿Paga a tiempo?**;
  contacto; detalle de todo lo que publica. Botón «Resumir con IA».
- **Término de contratos** (`/reports/contract-termination`): contratos adjudicados que vencen
  (180 días), cuántos vencen en menos de 90 días, vencimientos por mes, top compradores por monto que
  vence. Filtros solo en PRO.
- **Precios de mi catálogo** (`/reports/catalog-prices`): el catálogo propio contra el precio al que
  compra el Estado: «Mercado que tocas», «Lo que vendiste», tasa de adjudicación, y por producto
  **Sobre el mercado / En línea / Bajo el mercado / Sin comparación**. Botón «Resumir con IA».
- Competidores (`/reports/competitors`): tablero incrustado (no cargó en el plan actual).

## Automatizaciones (`/automation/workflows`)

Formulario en 3 pasos: **Cuándo** (evento: «Nueva orden de compra emitida» o «Nueva oportunidad en mi
búsqueda») → **Condiciones** (monto disponible, RUT del organismo, región, línea de negocio, nombre de
la oportunidad, tipo; varias con «Agregar condición») → **Acciones** (hoy solo «Asignar a miembro»:
la manda a seguimiento a nombre de esa persona, que recibe el aviso). Lista con nombre, cuándo, última
ejecución, ejecuciones y estado (activa o no).

## Agente LicitaLAB (botón morado)

Panel lateral con «Conversaciones pasadas», sugerencias («Resume esta licitación», «¿Qué requisitos y
garantías pide?», «¿A qué precio se ha adjudicado algo similar?»), etiqueta **«Viendo: {ID}»** que se
puede quitar, y **Plantillas** editables (Estrategia para ganar, Checklist de requisitos, Análisis de
competencia).

## Configuración de búsqueda (`/settings/inbox`)

Líneas de negocio en pestañas; por línea: palabras clave con **cuántas veces calzaron**, marcas
«Relevantes / Sin coincidencias / Sugerencias IA», configuración sugerida, palabras negativas y filtro
por categoría de organismo.
