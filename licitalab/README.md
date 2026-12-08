# LicitaLAB → qué copiar al Radar de Licitaciones

Revisión hecha el 08-12-2026 recorriendo `app.licitalab.cl` con la cuenta de Manoj (plan sin PRO)
y comparando con el código del Radar (`radar-licitaciones`, versión `4d1a99f`).
El inventario completo de pantallas está en [mapa-pantallas.md](mapa-pantallas.md).

En LicitaLAB no se guardó ni se cambió nada: no se generaron requisitos con IA, no se creó ninguna
automatización y no se tocó la configuración.

## En corto

El Radar ya está más adelante que LicitaLAB en todo lo que pasa **después** de elegir una licitación:
lectura de bases con cita de archivo y página, semáforo, cotización, anexos rellenos, revisión de la
oferta, EN71, garantías, entregas, cobro y recurso de reposición. LicitaLAB no tiene nada de eso.

Donde LicitaLAB es mejor es en **decidir rápido y a qué precio**:

1. Muestra en la misma ficha, por ítem, **el rango de precio en que ganan los demás** («la mitad de los
   ganadores ofertó entre $3.787 y $4.500») y el **negocio adjudicado más parecido** como referencia.
2. Muestra **cómo es el comprador**: índice de reclamos (paga mal o no), cuánta competencia hay en sus
   compras y cuántas veces compró ese producto.
3. Se revisan las oportunidades **una tras otra** con «Siguiente», con las palabras clave resaltadas.
4. **Avisa lo que hace la competencia** (ganó, recibió una orden de compra) y los **contratos que están
   por vencer** (renovaciones).

Esas cuatro cosas son las que conviene copiar primero. Casi todas salen de datos que el Radar ya
descarga (Historia de 5 años, detalle de la API, entregas), sin gastar ticket extra ni IA.

## Lista priorizada

Tamaño: **chica** = una sesión corta · **media** = una sesión completa · **grande** = varias sesiones.

| # | Idea | Qué tiene hoy el Radar | Datos que usa | Tamaño | Prioridad |
|---|---|---|---|---|---|
| 1 | Rango para competir por ítem (mitad central, mediana, último ganador, barras por rango de precio) | Mín/mediana/máx en la Cotización (botón) y franja en Historia → Precios | Historia (ya en la base). Sin ticket ni IA | media | **Alta** |
| 2 | Negocio de referencia: el adjudicado más parecido, con etiquetas de qué tan comparable es | Ediciones anteriores del mismo organismo | Historia. Sin ticket ni IA | media | **Alta** |
| 3 | Tarjeta «Comprador» en la ficha: índice de reclamos, **cuánto nos demoró en pagar**, competencia en sus compras, cuántas veces compró el producto | Página del organismo en Historia (meses, a quién adjudica, monto típico) | Detalle de la API (`CantidadReclamos`, ya descargado), Datos Abiertos, Entregas | media | **Alta** |
| 4 | Revisar una tras otra: «‹ Anterior · 3 de 41 · Siguiente ›» y punto de «no vista» por persona | Lista del Radar y «nuevas hoy» | Ninguno nuevo | chica-media | **Alta** |
| 5 | Resaltar las palabras clave en descripción, ítems y bases; «3 de 28 ítems calzan»; ver solo los que calzan | Tabla simple de ítems y «Por qué apareció en el radar» | Palabras clave ya configuradas | chica | **Alta** |
| 6 | Criterios de evaluación en una barra de colores arriba de la ficha | Matriz dentro del informe | Criterios de la API o la ficha web, o del informe con su cita | chica | Media |
| 7 | Vigilancia de competidores: aviso cuando un competidor confirmado gana o recibe una orden de compra | Detecta y confirma competidores, no avisa sus movimientos | API de órdenes de compra por proveedor (1 consulta por competidor al día) | media | Media-alta |
| 8 | Aviso «se publicó la apertura de ofertas» con la lista de oferentes, antes de la adjudicación | Ya lee esa página pública, pero solo para confirmar nuestra oferta | Página pública de apertura. Sin ticket | chica | Media |
| 9 | Renovaciones por término de contrato | «Por llegar» calcula por repetición anual | `TiempoDuracionContrato` de la API y de Datos Abiertos | media | Media |
| 10 | Reglas de asignación: «si es del organismo X, región Y o palabra Z → proponer a vendedor V» | Asignas tú; Solicitudes muestra la preferencia por organismo | Ninguno nuevo | media | Media (decisión tuya) |
| 11 | Precios del catálogo frente al mercado: cada producto «sobre / en línea / bajo el mercado» | El Cotizador ya está conectado al Radar | Cotizador (precio lista neto, nunca costo) + Historia | grande | Media |
| 12 | «¿Por qué ganó?» con IA en una edición anterior o en la referencia | Revisión del acta (solo las nuestras) y motivos de rechazo | Acta pública + cuadro. IA con citas verificadas | chica-media | Media |
| 13 | Preguntas listas en el chat de la ficha (Estrategia para ganar, Checklist, Análisis de competencia), editables por el Master | Chat con las bases | Ninguno nuevo | chica | Media |
| 14 | Comentarios del equipo en la ficha con @menciones y aviso en la campana | No hay | Ninguno nuevo | media | Media |
| 15 | Video de novedades la primera vez que alguien entra tras una actualización | No hay | Un video (máx. 1:30) | chica | Media |
| 16 | Calendario del mes dentro del Radar, con filtro por vendedor | Google Calendar por persona y Tablero | Ninguno nuevo | chica-media | Baja-media |
| 17 | Bajar en Excel la lista del Radar o de Seleccionadas, eligiendo columnas | Excel en Estudio y Cotización | Ninguno nuevo | chica | Baja |
| 18 | Compras Ágiles: «N cotizaciones recibidas» y fecha del 2.º llamado | Compras Ágiles en el Radar | API Compra Ágil v2 (verificar que lo traiga) | chica | Baja-media |
| 19 | Cuadro de ofertas con 4 cifras arriba (oferentes, ganadora, más alta, diferencia %) y columna «vs. ganador» | Cuadro por ítem con lugar y diferencia | Ninguno nuevo | chica | Baja |
| 20 | Ficha en 4 pestañas (El negocio · Inteligencia · Postulación · Gestión) en vez de una página larga | «Ir a», orden según la etapa y secciones plegadas | Ninguno nuevo | media-grande | Baja |

## Detalle de cada idea

### A. A qué precio ofertar (ideas 1, 2 y 12)

**Qué hace LicitaLAB.** En «Análisis histórico» se elige un ítem y se ve:
- «La mitad de los ganadores ofertó entre $A y $B», la mediana, cuántas adjudicaciones y el último
  ganador con su precio.
- Un gráfico de barras: cuántas adjudicaciones cayeron en cada rango de precio.
- El **negocio de referencia**: el adjudicado más parecido, con etiquetas «✓ Mismo ítem», «✕ LE vs B2»,
  «✕ Otro comprador», y los botones Bases, Ofertas y «✦ Por qué ganó».
- Un selector **«Este comprador / Todo el mercado»**.

**Qué construir en el Radar.**
- En la tabla de Ítems de la ficha y en «La oferta por ítem» de la Cotización, una línea por ítem:
  «Ganan entre $A y $B (mitad central) · mediana $M · N adjudicaciones en 12 meses · último $X,
  {empresa}, {fecha}», con una barrita de rangos y nuestro precio marcado si hay cotización.
- Selector «Este organismo / Todo el mercado».
- Tarjeta «Referencia más parecida» con las etiquetas de comparación (mismo código de producto, mismo tipo
  de licitación, mismo organismo, misma región) y «Usar otra».
- Botón «¿Por qué ganó?» sobre la referencia o cualquier edición anterior: la IA lee el acta pública y el
  cuadro y responde citando; se usa el mismo verificador de citas de la revisión del acta. Costo de
  referencia: la lectura de actas del 28-11-2026 costó US$ 0,39 por 52 licitaciones (dato real).

**Datos.** Historia (Datos Abiertos, 5 años) ya está en la base, con las reglas que descartan precios
de relleno y lotes. La mitad central es el rango entre el percentil 25 y el 75: se rotula «cálculo de la
plataforma» con cuántos datos entraron. Con menos de 5 adjudicaciones: «pocas referencias». Sin datos:
«NO ENCONTRADO» con lo que se buscó.

### B. Cómo es el comprador (idea 3)

**Qué hace LicitaLAB.** Al lado del nombre del organismo pone «Índice de reclamos: Alto» y, en la
ficha, una tarjeta con reclamos por tipo (irregularidades, pago no oportuno), compras por modalidad,
cuántas veces compró el producto y contactos. En el reporte de Compradores agrega la competencia: mediana
de oferentes, % con un solo oferente, % desiertas y % canceladas, comparado con su sector.

**Qué construir en el Radar.** Una tarjeta «Comprador» en la ficha (y el mismo dato en la tarjeta del
Radar como etiqueta de color):
- **Reclamos:** la cifra `CantidadReclamos` que Mercado Público ya entrega en el detalle de cada
  licitación (y como columna en Datos Abiertos). La plataforma lo ordena en 5 niveles comparando con los
  demás organismos y lo rotula así. Falta confirmar qué período cubre esa cifra.
- **Cuánto nos demoró en pagar:** sale de Entregas (fecha de factura → fecha de pago) de las órdenes que
  ya le cobramos. Esto LicitaLAB no lo tiene: es experiencia propia de Kuprem y LED KM.
- **Competencia en sus compras:** mediana de oferentes, % con un solo oferente y % desiertas en sus
  licitaciones de nuestros rubros, de la Historia.
- **Cuántas veces compró este producto**, cuándo y a quién (Historia).

**Para qué sirve.** En temporada de Navidad muchos municipios compran lo mismo: saber de antemano cuál
paga tarde o tiene muchos reclamos ayuda a decidir si postular y a qué precio.

### C. Revisar más rápido (ideas 4, 5 y 6)

- **«‹ Anterior · 3 de 41 · Siguiente ›»** arriba de la ficha cuando se abre desde el Radar o
  Seleccionadas, respetando los filtros puestos. El vendedor revisa todas sin volver a la lista.
- **Punto de «no vista»** en las que esa persona todavía no abre, y filtro «Solo las que no he visto».
- **Resaltar coincidencias:** un interruptor que pinta en amarillo las palabras clave en la descripción,
  los ítems y el texto de las bases. Contador «3 de 28 ítems calzan con tus palabras» e interruptor para
  ver solo esos. En licitaciones de juguetes por tramos de edad con 20 o 30 ítems se nota mucho.
- **Barra de criterios de evaluación:** una franja de colores con el % de cada criterio (precio 30 %,
  calidad técnica 30 %, plazo 15 %…) justo bajo el semáforo.

### D. Competencia y renovaciones (ideas 7, 8 y 9)

- **Vigilancia de competidores.** Para cada competidor confirmado en Historia → Competidores: aviso
  «{competidor} recibió una orden de compra de {organismo} por $X» y «{competidor} ganó {licitación}».
  La API de órdenes de compra permite pedir por proveedor y día: con 10 competidores son unas 10 consultas
  diarias de las 10.000 del ticket, dentro de la reserva que ya existe. Va al resumen semanal, no suelto.
- **Apertura de ofertas.** El Radar ya lee la página pública de apertura para confirmar que ofertamos.
  Con la misma lectura se puede avisar «se abrieron las ofertas: ofertaron 5, entre ellos {competidor}»,
  días antes de la adjudicación. Esa página no trae montos.
- **Renovaciones.** La API y Datos Abiertos traen `TiempoDuracionContrato` y su unidad. Con la fecha de
  adjudicación + la duración se estima cuándo vence cada contrato y se suma como segunda fuente en
  Historia → Por llegar («vence el contrato», rotulado estimación). Sirve sobre todo a LED KM
  (suministros de iluminación de varios años).

### E. Equipo (ideas 10, 13, 14, 15 y 16)

- **Reglas de asignación.** LicitaLAB tiene «cuando llegue una oportunidad nueva y el organismo sea X,
  asignar a la persona Y». En el Radar, Solicitudes muestra la preferencia por organismo pero no asigna
  sola (así quedó el 02-12-2026), así que esto se haría como **propuesta** que tú confirmas con un
  clic, salvo que digas que sea automática.
- **Preguntas listas en el chat** de la ficha y 3 sugerencias al abrirlo; las editas tú en Configuración.
- **Comentarios del equipo** en la ficha con @nombre: avisan en la campana a la persona mencionada.
- **Video de novedades:** la primera vez que alguien entra después de una actualización, un recuadro con
  el video corto y «qué cambió». Calza con el video de 1:30 que estás preparando para los vendedores.
- **Calendario del mes** dentro del Radar: cierres, muestras, garantías y plazos, con filtro por vendedor.

### F. Catálogo frente al mercado (idea 11)

LicitaLAB compara cada producto del catálogo con el precio al que compra el Estado y lo marca «sobre el
mercado», «en línea» o «bajo el mercado». El Radar ya conversa con el Cotizador: se agregaría una entrada
en el Cotizador que entregue código, nombre y **precio lista neto** (nunca costo), y el Radar lo compara
con las adjudicaciones de 12 meses del mismo producto. Útil para fijar la lista de precios de temporada.

## Lo que no conviene copiar

- **Búsqueda por «líneas de negocio» y % de coincidencia.** El Radar ya tiene puntaje, palabras con peso
  por empresa, aprendizaje y sugerencias.
- **Requisitos con IA y espacio de postulación.** Los del Radar son más completos (citas verificadas,
  tareas automáticas, anexos rellenos, revisión de la oferta).
- **Análisis de ofertas.** El Cuadro de ofertas del Radar ya va por ítem e indica cuando fuimos más
  baratos que el ganador; solo vale la pena la cabecera de 4 cifras (idea 19).
- **Red de proveedores**, reportes generales de «Mercado» y «Convenio marco»: no ayudan a decidir una
  licitación concreta.
- **Feed completo de la organización.** Avisos ya agrupa por tipo y día, y tienes el resumen del lunes.

## Ojo con los datos

- Todo lo nuevo sigue las reglas del Radar: fuente, fecha de consulta y confianza; «NO ENCONTRADO» con lo
  que se buscó; nada inventado.
- La cifra de reclamos de Mercado Público es un total, sin separar por tipo. LicitaLAB sí separa «pago
  no oportuno» de «irregularidades»; no se encontró de dónde lo saca. El Radar compensa con los días de
  pago reales de Entregas.
- El conector de LicitaLab que ya usa el Radar puede servir de respaldo: su reporte de comprador trae la
  competencia (mediana de oferentes, % con un solo oferente, % desiertas) y los procesos abiertos; su
  análisis de precios trae percentiles 25 y 75; su reporte de proveedor trae nuestro precio contra el del
  ganador donde perdimos. Probado hoy: el reporte de comprador **no** trae reclamos. Como el permiso vence
  cada 7 días, no conviene que sea la fuente principal.
- La vigilancia de competidores gasta ticket: se le pone tope y respeta la reserva diaria.

## Plan sugerido

| Fase | Qué incluye | IA | Ticket extra |
|---|---|---|---|
| 10 · Precio para competir y comprador | Ideas 1, 2, 3, 5 y 6 | No | No |
| 11 · Revisión diaria y equipo | Ideas 4, 8, 13, 14 y 15 | No | No |
| 12 · Competencia y renovaciones | Ideas 7, 9, 10 y 12 | Solo la 12 | Solo la 7 |
| Después | Ideas 11, 16, 17, 18, 19 y 20 | No | No |

Antes de programar cada fase se entrega el diseño (pantallas, datos y supuestos) para tu OK, como dice el
CLAUDE.md del Radar.

## Decisiones que necesito de ti

1. ¿Partimos por la Fase 10 tal como está, o cambias el orden?
2. El índice de reclamos y «cuánto nos demoró en pagar»: ¿los ven los vendedores o solo el Master?
3. Reglas de asignación: ¿solo propuesta que tú confirmas, o asignación automática?
4. Vigilancia de competidores: ¿todos los confirmados o una lista corta que elijas tú?
5. Catálogo frente al mercado: ¿comparamos con el precio lista neto del Cotizador?
