# quote101 — dónde va esto

Lo escribe la sesión de Claude Code que trabaja el repo. Lo más nuevo arriba.
**Lo que dice «medido» se midió aquí; lo demás dice de dónde sale.**

---

# 17-dic-2026 · PDF del cliente con plano, sin desglose de precios

**Medido aquí: `pruebas/el-desglose.spec.mjs`, 7 de 7 (dos nuevas para el modo
«plano»). Batería completa 178, pasan 178 (el único rojo era `exceljs` sin
instalar en el contenedor; con la dependencia puesta, 5 de 5 en el Excel del
cliente).**

Mike: «Quiero un PDF para cliente, pero que dé el total del producto y abajo
sólo el croquis del plano y los componentes enlistados pero sin desglose de
componentes.»

## Qué había

El botón **«PDF cliente con condiciones»** y, pegada a él, la casilla
**«Desglosar componentes»**: marcada, el PDF trae la tabla de precios por
componente de cada mueble y las páginas del plano; sin marcar, sólo los muebles
con su precio, subtotal, IVA y total. Dos comportamientos, un botón más una
casilla.

## Qué quedó: un tercer modo, en su propio botón

`exportClientePDF` ahora toma un `modo`:
- **sin argumento** → sigue la casilla, como siempre (desglose o simple);
- **`"plano"`** (el botón nuevo **«PDF cliente con plano»**) → el total de cada
  mueble (nombre, imagen, $/u × cant. = subtotal), y **abajo el croquis del
  plano con sus círculos numerados y la lista de componentes** (módulo y
  descripción, sin precios), pero **sin la tabla de precios por componente**.

El resto del PDF del cliente no cambia: materiales, Resumen/Total, el anexo de
condiciones y la firma. El resumen económico sale **idéntico** al desglosado:
se quita la tabla, no el dinero (lo verifica una de las pruebas nuevas).

Se hizo **botón nuevo**, no una tercera posición de la casilla, para no tocar
los dos comportamientos de siempre ni lo que se guarda en la cotización. El
botón no mueve la casilla (otra prueba nueva lo fija).

Un detalle: el botón de siempre pasaba a React el evento como primer argumento;
ahora que `exportClientePDF` lee un `modo`, se envolvió en `() =>
exportClientePDF()` para que el evento no se cuele como modo.

---

# 27-nov-2026 · El Excel del cliente: la propuesta del PDF, con desglose

**Medido aquí: `pruebas/el-excel-del-cliente.spec.mjs`, 5 de 5. Batería
completa 180, pasan 180 en el corredor. Publicado y medido allá: todo verde
(run 46087562696).**

Mike: «necesito poder exportar un excel de la versión del pdf del cliente, con
formato de imagen corporativa de taller101», y al aclarar: «pero el excel lo
necesito con el desglose, no solo con el total».

## Qué había y qué faltaba

Ya existía **«Excel arq»**, y de hecho ya traía la imagen corporativa: logo,
folio, saludo, resumen y firma. Pero es una versión **aplanada** — un renglón
por mueble, con todos sus componentes amontonados en una celda como texto— y
le faltaban los materiales, el desglose con precio por componente, los planos
y las condiciones de contratación.

Mike decidió por botones: **botón nuevo**, dejando el «Excel arq» como estaba,
porque alguien puede estar mandándolo así.

## Qué quedó: «Excel cliente», tres hojas

- **Propuesta** — cabecera azul con logotipo, folio, fecha y contacto; saludo;
  materiales y acabados; cada mueble con su cantidad e importe y **debajo el
  desglose numerado** (el mismo número que lleva en el plano) con módulo,
  descripción, precio unitario, cantidad y subtotal; resumen con subtotal,
  descuento, IVA y total; vigencia y firma.
- **Planos** — el plano de cada mueble con los círculos numerados **quemados
  encima** y la lista de qué es cada número.
- **Condiciones** — las diez condiciones en texto limpio y el bloque de
  aceptación con sus dos firmas.

Sin desglose marcado no va la hoja de planos: sus números remitirían a una
tabla que no está.

## Dos decisiones de implementación que conviene no deshacer

1. **Valores, no fórmulas.** El dinero sale de `preciosHoja` —la misma función
   que pinta la hoja y el PDF— y se redondea igual que allá. Una fórmula
   recalcularía con los decimales que el PDF no enseña y los dos documentos
   dirían números distintos sobre la misma cotización. Aun así son números de
   verdad con formato de pesos, sumables en Excel, y en Fira Sans.
2. **Los círculos van en un canvas.** `planoConCirculos` dibuja el plano y sus
   marcas en un lienzo y se incrusta el resultado como una sola imagen: una
   hoja de cálculo no sabe poner una etiqueta flotante sobre una foto.

## Las condiciones salieron del PDF a una constante

`CONDICIONES_101` y `CONDICIONES_INTRO`, arriba junto a `EMPRESA_DOC`. Antes
vivían escritas dentro de `exportClientePDF`; con dos documentos copiándolas
se habrían ido secando cada una por su lado. El PDF ya las lee de ahí, y el
Excel las pasa a texto plano con `textoLlano`.

## La prueba, y una lección que costó una publicación en rojo

La prueba abre el `.xlsx` de verdad y compara **el Excel contra el PDF recién
impreso de la misma cotización**: cada precio unitario, cada subtotal de
componente y cada renglón del resumen tienen que coincidir. Dos documentos que
cuadran distinto es peor que no tener el segundo, porque nadie se entera hasta
que el cliente compara.

**La lección:** la primera versión leía el archivo con un guion de Python y
`openpyxl`. Pasaba aquí y se cayó en el corredor (run 46087024054), que no lo
trae: 4 rojas y no se publicó nada. Se reescribió con la misma `exceljs` que
la app ya carga, que entró como dependencia de desarrollo para servirle al
navegador la MISMA versión que baja de cdnjs — una prueba que necesita
internet no prueba nada el día que la red falle. **Regla: una prueba se
escribe contra lo que el corredor garantiza, no contra lo que este contenedor
tenga instalado.**

## El guardián de los lienzos hizo su trabajo

`fotos.spec` prohíbe que aparezca un segundo lugar que cree un canvas, para
que nadie reescriba el encogido de fotos. Cachó `planoConCirculos`. Se
registró **con nombre**, como ya estaba `leerPlano`, en vez de subirle el
número: la prohibición sigue en pie.

---

# 25-nov-2026 · La laca 2K cobra en puertas de closet, puertas de gabinete, entrepaños y postes (G112)

Mike, con captura de un mueble con dos «Puerta abatible» en laca a $150: «estoy
colocando puertas de closet con laca 2k y salen solo $150. Revisa que lleve los
mismos escalones de lo demás. Y revisa todos los acabados con laca 2k». Las
tablas PP (puertas de closet), PPG (puertas de gabinete), PE (entrepaños) y PPO
(postes) no tenían renglón de laca: `getP` devolvía 0 (los $150 eran la
jaladera), `getPPG` caía al prelaminado ($775) y `getE`/`getPO` daban 0. PF
(frentes de gabinete y de cajón) y PL (lambrín) sí la traían y están bien.

Mike, con botones: «Como frentes de gabinete». `lacaDesdePremium()`: laca =
chapa premium de esa tabla × (PF «1puerta» laca ÷ premium), hoy 1900/1800 =
1.0556, a decenas. Si se cambia la tabla de frentes, se mueve con ella; si una
tabla trae su propia `laca2k`, manda. Hoy: abatible 18 mm $4,750, corrediza
$6,600, plegable $6,860, puerta de gabinete $2,270, entrepaño 50-60 18 mm
$1,430, poste 50-60 18 mm $1,770. Ojo: en PF el frente de CAJÓN en laca ($900)
está abajo de premium ($1,200) y en PL la laca ($3,800) abajo de premium
($4,100); son valores de tabla que Mike edita y no se tocaron.

Los componentes que ya estaban en una cotización guardan su precio: se
recalculan al cambiar el frente del mueble o al volver a agregarlos.

Medido: `pruebas/la-laca-cobra-en-todo.spec.mjs` (6) y la suite entera 175/175.

---

# 18-nov-2026 · Netlify, fuera: `cotizador-t101.netlify.app` ya no existe

Mike decidió desocupar Netlify y el chat borró los seis sitios de la suite con
la API de Netlify (204 en cada uno). Medido: `cotizador-t101.netlify.app` y
`cotizador-t101-old.netlify.app` contestan 404. Se quita `netlify.toml` y
`scripts/medir.mjs` deja de avisar «PENDIENTE»: en producción ahora **falla**
si una dirección vieja contesta otra cosa que 404, 410 o nombre que no
resuelve (alguien habría vuelto a crear el sitio, y sin `netlify.toml`
serviría la raíz del repositorio).

# 18-nov-2026 · G115: los renglones van a la suite con su precio

**Medido aquí: `pruebas/los-renglones-van-a-la-suite.spec.mjs`, 4 de 4. Batería
completa 169 de 169.**

Mike, 18-nov: «Vamos a separar la contabilidad. Ya no va a ir ligada a los
ítems. Los precios de los proyectos se harán por aparte.» Con botones:
«Conceptos de cobro con opción a importar de las cotizaciones del proyecto de
quote» y «Un concepto por renglón». La suite (contrato 0.105.0) importa en
dash101 un concepto por renglón con el precio que quote deja escrito.

## Lo que hace
`renglonesParaLaSuite(q)` (junto a `preciosHoja`) calcula, de la versión
vigente, `[{linea, nombre, cantidad, precio_unitario}]`: el precio de la hoja
por pieza, en centavos, sin IVA y con el descuento repartido, **el mismo con el
que se aprueba** (`lineasParaAprobar`). `suiteDB.guardar` lo manda en
`datos.renglones` en cada POST/PATCH de la cotización.

## Lo que hay que saber
- No entra en la huella del espejo: se recalcula cuando la cotización se
  guarda, no hace que se guarde. Una cotización que no se ha tocado desde el
  18-nov no trae renglones; dash101 dice «ábrela en quote y haz cualquier
  cambio». Las aprobadas antes se importan del precio de sus piezas (API).
- Si el cálculo truena, manda `undefined` y el guardado sigue.

# 21-oct-2026 · G114: el overhead cobra su puerta, y su frente mueve el precio

**Medido aquí: `pruebas/el-overhead-cobra-su-puerta.spec.mjs`, 5 de 5; sobre el
código de antes fallan 4. `el-cajon-y-sus-materiales` y `el-catalogo-de-cost101`
siguen 11 de 11.**

Mike, 21-oct, con captura de una cocina: «cuando cambio el frente (material) de
esos componentes, no me cambia el precio». Eran tres «Overhead 1 puerta» con
SUS materiales, los tres en $3,420.

## Lo que pasaba
`FRENTES_POR_TIPO` decía **0 frentes** para `oh1` y `oh2`. `calcPG` cobra el
interior de la tabla PG más un frente de PF por cada puerta, así que el overhead
salía sólo con su interior ($3,420 en laminado) y la puerta no se cobraba nunca:
cambiar el frente, de la pieza o del mueble, no movía nada. El Gabinete 1
puerta sí la suma ($3,600 + $1,000 en formaica = $4,600).

## Lo que decidió Mike (con botones)
«Sumar su puerta»: `oh1` lleva 1 frente y `oh2` 2, igual que los gabinetes. En
formaica el overhead de una puerta pasa de $3,420 a $4,420. Las tablas no se
tocaron. Las cotizaciones guardadas no cambian solas: un renglón se recalcula
cuando se le tocan los materiales o se arma de nuevo.

Los dos caminos de precio (armarComponentes, que usa también conMateriales, y
la pantalla de componentes para muebles viejos) pasan por `calcPG`: basta la
tabla.

---

# 15-oct-2026 · G113: la caja del cajón sigue a Interiores (y con Traceless ya no es gratis)

**Medido aquí: `pruebas/el-cajon-y-sus-materiales.spec.mjs`, 4 de 4, y las 24
de `el-plano` + el cajón juntas. Batería completa 159, pasan 149: las 10 de
`puerta.spec` se caen en la corrida junta por el arranque de wrangler en este
contenedor y pasan 10 de 10 solas, igual que en G108. Publicado y medido por el
corredor: todo verde.**

Mike, 15-oct, con captura de «EXPO BAÑO A»: «Están mal los costos del traceless
y la laca. Al menos cuando los cambio aquí no funcionan».

## Lo que pasaba, que no era de precios

La caja del cajón se cotizaba con el acabado del **FRENTE**
(`getPC(pf.acabado, …)`). La tabla de cajas, `PC`, sólo tiene prelaminado,
formaica y las tres chapas —una caja no se hace de Traceless ni de Laca 2K—, así
que al poner uno de esos dos **la caja valía CERO, sin ningún aviso**: `getPC`
devuelve `0` cuando no encuentra el material. El cajón de la captura, dos piezas
con uñero, salía en **$1,900** cuando con la caja cobrada son **$7,300**.

Y de paso: el campo «Interiores» del cajón no movía ningún precio, porque no se
usaba.

## Lo que quedó

La **caja sigue a Interiores** y el **frente a Frentes**, en los dos caminos:
`armarComponentes` (el de hoy, que es también el que usa `conMateriales` al
recalcular cuando se cambian los materiales de arriba) y el de la pantalla de
componentes para los muebles viejos sin receta. La etiqueta del cajón dice ahora
las dos cosas: «Caja Formaica · Frente Traceless», porque ahora son dos.

Como Interiores nunca es Traceless ni Laca, `PC` no necesita esos dos renglones
y no se inventó ningún precio.

**Lo que se mueve:** en cajones de materiales mezclados el total cambia. Con
interiores de formaica y frente de chapa premium, la caja pasa de $4,100 a
$3,000: $1,100 menos por cajón. Se le dijo a Mike antes de que decidiera.

## Los precios NO se tocaron, y es decisión de Mike

Se le enseñó, medido, lo que hay hoy sobre formaica: frente de cajón traceless
**+75%** y laca **+125%**; frente de puerta **+50%** y **+90%**; puerta de
gabinete traceless **+29%** y sin laca; lambrín **+67%** y **+81%**. Pidió
primero +15/+20 sólo en frentes, luego +30/+40, y al ver que los cuatro bajaban
cerró con: **«deja estos precios, sólo arregla que sí funcione al cambiar el
material»**. Así quedó.

También quedó dicho, por si alguien lo retoma: en puertas de closet, entrepaños
y ópticos Traceless no tiene precio propio —se calcula como chapa premium menos
5%, otra regla distinta— y Laca 2K ni aparece.

## Una advertencia para quien toque precios aquí

`getPC`, `getPFAcabado`, `getE`, `getP`, `getPO` y `getPPG` **devuelven 0
cuando no encuentran el material**, en silencio. Un acabado nuevo en un
selector, sin su renglón en la tabla, no truena: cotiza gratis. Eso fue este
error y puede repetirse en otra tabla.

## El semáforo, que no se pudo poner

`OPERAR` §2 pide empujar `claude/EN-CURSO.md` a `main` antes de trabajar. En
esta sesión el push directo a `main` contesta **403**; sólo entra por PR y
merge de API. Se trabajó sin semáforo, en una sola pasada, y queda dicho aquí
para que el siguiente no lo intente a ciegas.

---

# 16-oct-2026 · G112: el catálogo DENTRO del armador de componentes

Mike, 15-oct: «necesito en quote poder agregar desde el catálogo de precios / de
catálogo dentro del armador de componentes». Recado del muro de suite101-api
`2026-10-15-2055-quote101-catalogo-dentro-del-armador.md`, con las dos
decisiones ya tomadas por botones.

- Módulo nuevo **«Del catálogo»** al final de los del armador (`ModCatalogo`,
  `[data-armador="catalogo"]`): pestañas Productos y Precios base
  (`[data-catalogo-pestanas]` adentro), buscador, y al escoger una fila la
  cantidad **a mano en la unidad del catálogo** (pza, m², h; acepta decimales).
- El componente nace con `armarComponentes("catalogo", …)`: módulo «Catálogo» o
  «Precio base», `unitario` = el mismo precio que en el renglón
  (`precioDeCatalogo` para productos; precio con IVA para precios base), y guarda
  `producto_id` / `costo_base_id`, `origen_catalogo` y `unidad`. **Sin
  `sinCargos`**: lleva los cargos de la hoja como cualquier componente.
- La puesta al día con cost101 (G110) **baja a los componentes**: unitario,
  subtotal, `receta.data.precio` y el total del mueble; el aviso cuenta esos
  precios también. En una aprobada nada se toca (`soloVer`).
- Sin cost101 (403 en precios base): la pestaña sale vacía y los productos
  siguen. «Reemplazar por otro…» reconoce los dos módulos nuevos.
- Prueba nueva `pruebas/el-catalogo-en-el-armador.spec.mjs` (3).
  **Medido aquí:** las 3 nuevas y cada archivo por separado en verde; la batería
  completa en esta máquina tropieza por carga (la puerta levanta wrangler) y se
  midió también con `--test-concurrency=2`.

# 8-oct-2026 · G111: el look de cost101 (Mike: «el look and feel de cost101 en toda la suite»)

**Medido aquí: pruebas/*.spec.mjs, 144 de 144. Capturas a 1440×900 y 390×844
sin desborde a lo ancho (scrollWidth = ancho de la ventana) y con un revisor de
contraste que no encontró tinta oscura sobre oscuro en inicio, proyecto,
armador, configuración, recibo y alta de cliente.**

- Fondo: el degradado de cost101, en la misma capa fija y quieta de G103.
- Interfaz: vidrio (degradado translúcido, borde .13, radio 20), botones
  redondos (primario blanco, secundario translúcido), campos translúcidos,
  diálogos `rgba(10,32,48,.92)` radio 24, barra oscura. **Sin backdrop-filter**:
  se quitó en G103 y así sigue; por eso la barra va más opaca que la de cost101.
- Los colores claros que la app trae en línea se traducen en UN lugar: el
  bloque «ESTILO DE LA SUITE» del `<style>` principal, con el alcance `.q-app`
  y sin tocar nada dentro de `.hoja` ni `.hoja-velo`.
- **La hoja de cotización y todo lo que se imprime se quedan CLAROS, tal cual**
  (HOJA_CSS no se tocó; tampoco los PDF de ventana aparte).
- Logotipo: en la barra y en entrar.html, el oficial `quote101-claro` (palabra
  blanca, aro #3AA3DC). El de la pantalla de carga sigue azul porque va sobre la
  hoja blanca (Mike, 14-sep).
- entrar.html: mismo degradado, tarjeta de vidrio, títulos en Raleway 600
  (Sansation sólo vive dentro del logotipo).
- Prueba cambiada: el-ambiente pedía la tarjeta del cliente «casi opaca»
  (el blanco de antes); ahora pide vidrio con tinta clara.

# 8-oct-2026 · G110: lo de cost101 lleva cargos y se pone al día hasta aprobar

**Medido aquí: pruebas/*.spec.mjs, 144 de 144 (el-catalogo-de-cost101, 7 de 7).**

Mike, 8-oct, con captura: «cuando se agregan productos de catálogo, también
deben sumar las comisiones adicionales de indirectos, flete, comisión
profesionista, comisión tdc». Lo de G108 (producto de cost101 = precio final,
`sinCargos`) queda sustituido: entra sin IVA y como **base**, igual que lo
escrito a mano.

Y: «Si un precio se actualiza en cost101, ya sea base o de catálogo, se deben
actualizar en quote, pero sólo en costos no autorizados aún. Si una cotización
ya fue autorizada, ya no se actualizan los precios». Al entrar a editar una
cotización **no aprobada**, cada renglón con `producto_id` (cost101) o
`costo_base_id` (cost101-base) toma el precio de hoy, y lo que traía
`sinCargos` lo pierde; la hoja lo avisa («Se pusieron al día N precios… Guarda
para dejarlo así»). Una aprobada es sólo de ver y no se toca: el renglón dice
«cost101 · congelado». OJO: los precios de cost101 ya traen los indirectos y
la utilidad de cost101; ahora encima van los de la hoja (decisión de Mike).

# 8-oct-2026 · G109: el precio base entra a la hoja CON IVA

**Medido aquí: pruebas/el-catalogo-de-cost101.spec.mjs, 5 de 5.**

Mike, 8-oct: «los precios base los necesito ya con IVA». Se le preguntó con
botones y escogió **«Entra $245, con IVA al pie»**: el renglón entra con el
precio tal como está en cost101 (que ya trae IVA) y la hoja le suma el IVA al
pie como a todo. Se le dijo ANTES de escoger que así el IVA de ese renglón se
cobra dos veces (~16 % más). Lo de G108 («entra sin IVA, $245.00 → $211.21»)
queda sustituido. El catálogo enseña los precios base con IVA. Los productos de
cost101 no cambian: siguen entrando sin IVA y como precio final.

# 7-oct-2026 · G108: agregar del catálogo — productos y precios base de cost101

**Medido aquí (pruebas/el-catalogo-de-cost101.spec.mjs: 5 de 5; la batería completa: 142, con las 10 de `puerta.spec` pasando sola —en la corrida completa de este contenedor se cayeron por tiempo de arranque de wrangler, con y sin este cambio no difieren—). Lo hizo el chat de cost101, no Jr.**

Mike, 7-oct: «Quote debe poder leer los precios base y el catálogo de
productos. Hay que implementar en quote la opción de agregar del catálogo, ya
sea de productos o de precios base.» Y con botones, sobre qué precio llega de
cost101: **«Precio cost101 sin IVA»** — con los indirectos y la utilidad de
cost101 adentro; quote101 sólo le suma IVA, no sus indirectos ni comisiones.

## Qué quedó

- «Buscar en catálogo» tiene dos pestañas: **Productos** y **Precios base**
  (`suiteDB.costosBase()`, API 0.81.0). Los borradores de cost101 no salen.
- Un producto de cost101 (trae `estado: 'aprobado'`) entra como **precio
  final**: el renglón lleva `sinCargos: true` y `preciosHoja` no le pone
  indirectos, comisiones, flete ni redondeo. En la caja «Cómo se forma el
  precio» sale aparte («Catálogo cost101»), y la caja sigue cerrando en el
  subtotal. El PDF interno también lo lista.
- Un precio base entra **sin IVA** ($245.00 → $211.21) y **como base**: lleva
  los cargos de la hoja, igual que lo escrito a mano. Es un costo, no un
  precio de venta. *Esto lo decidió el chat, no Mike: si lo quiere distinto,
  es una línea en `agregarPrecioBase`.*
- Un producto de siempre (dash101, sin receta) entra como hasta hoy.
- Una empresa sin cost101: `costos_base` contesta 403 y la pestaña sale
  vacía; el catálogo de productos no se rompe.

# 3-oct-2026 · G106: las comisiones siempre a la vista, y los indirectos también en lo escrito a mano

**Medido aquí (npm run prueba: 123 pruebas, 0 fallas) y en vivo.**

Mike, en «Sanje CC37 - Chapeado Cantos de Puertas Duela»: «otra vez no me
aparece la opción de agregar la comisión del arquitecto ni la comisión de
TDC. Quiero siempre poder activar o desactivar eso. Y considera los
indirectos siempre en la cotización. Desglósalo para mí, para verlo, pero en
el PDF no se exportan nunca. Se distribuye proporcionalmente entre todos.»

## Qué pasaba

La caja «Cómo se forma el precio» (con las casillas de las dos comisiones)
sólo se pintaba cuando había muebles del armador (`hayArmados`). Una
cotización de puros renglones a mano —los requerimientos que la obra deja en
quote101— se quedaba sin casillas. Y desde el 23-sep lo escrito a mano «ya
era el precio al cliente»: sin indirectos ni comisiones.

## Qué quedó

- La caja sale con cualquier renglón. Comisión profesionista y comisión TDC
  siempre se pueden prender o apagar; vienen prendidas.
- Lo escrito a mano es la BASE. Encima van los indirectos (siempre) y las
  comisiones prendidas; el precio al cliente se redondea al peso y se ve
  debajo de lo escrito («al cliente $…»). Ingeniería, embalaje y flete siguen
  siendo del armador. Con los porcentajes de fábrica, 1000 → 1,236.
- El desglose completo está en la caja (base armados, base a mano,
  indirectos, ingeniería, embalaje, flete, comisiones, redondeo), con
  `no-print`. Los PDF del cliente, el Presupuesto y el Excel llevan el precio
  ya repartido en cada renglón y nunca una fila de indirectos ni comisiones.
  El único documento con el desglose es el «PDF interno», que ahora lo toma
  de `preciosHoja` (los mismos números que la hoja; antes traía porcentajes
  escritos a mano y otra cuenta).
- `cargosAMano` viaja en la versión. Una cotización guardada antes del 3-oct
  no lo trae: al VERLA se enseña como se mandó (sin cargos en lo escrito a
  mano, con un aviso en la caja); al EDITARLA entra a la regla de hoy y se
  guarda marcada. Las nuevas nacen con la bandera.
- `totalFinal` (lo que se guarda) es ahora el subtotal de la hoja menos el
  descuento, el mismo número que se ve; antes salía de otra cuenta.

## El flete también (mismo día, #75)

Mike, al verlo: «no veo el desglose del flete en el cotizador». En #74 el
flete (y su casilla) se quedó sólo para cotizaciones con armados. Ahora el
flete se reparte entre TODOS los renglones, los escritos a mano también,
y su casilla sale siempre. El monto es el de siempre
(MAX(mínimo, escalones) sobre la suma de los renglones con cargos y
comisiones, antes del flete). Ingeniería y embalaje siguen siendo sólo del
armador.

## Pruebas

`pruebas/los-cargos-siempre.spec.mjs` (4). Sobre el código viejo fallan las
cuatro. Se ajustaron `la-hoja`, `los-requerimientos` y
`los-items-pendientes`, que medían la regla del 23-sep; las tres y la nueva
leen el número esperado de `pruebas/cargos.mjs`, que repite la cuenta de
`preciosHoja` con los porcentajes de fábrica.

# 16-sep-2026 · Fase 2, primera mitad: la app ya no se entrega sin sesión

**Medido aquí y sobre lo publicado.**

## Qué quedó

`entrar.html` es ahora la única página pública de quote101: la entrada de la
suite 101, igual que en quell101 y roster101 —correo y código de 6 dígitos, PIN
o Google—. A `index.html` sólo se llega con sesión de la suite que además traiga
quote101 entre sus apps.

El candado vive en el **Worker**, no dentro de la app. El Worker se niega a
entregar la app; no la entrega pidiéndole a su JavaScript que se esconda solo.
Lo segundo no es una puerta, es una cortina.

Quien cotiza hoy son Mike y Fer, los dos ya en la suite con todas las apps.
Confirmado con Mike antes de publicar: nadie más cotiza, nadie se quedó fuera.

## ⚠️ Esto NO cerró el hueco de Firestore

Se volvió a medir el 16-sep, y sigue igual que el 12: un documento que no existe
contesta **404**, no 403. La base sigue abierta a lectura para cualquiera sin
identificarse.

La app le habla a Firestore **directo desde el navegador**. Quien le pegue a
Firestore por su cuenta nunca pasa por el Worker, así que este candado no lo
toca. **El hueco se cierra en las fases 3 a 5**, cuando las cotizaciones vivan
en la suite y Firebase se apague. Mientras tanto sigue abierto, y eso está
dicho y decidido (Mike, 12-sep), no olvidado.

## Había una segunda entrada, y casi queda abierta

El candado está en el Worker de Cloudflare. Pero `cotizador-t101.netlify.app`
seguía sirviendo **la misma app** desde la raíz de este repositorio, sin puerta
ninguna, y se rearmaba en cada cambio. El candado se saltaba con sólo usar la
liga vieja.

Lo encontró el aviso de despliegue que Netlify dejó en la solicitud #20. Sin
ese aviso, el día habría quedado reportado como «el cotizador ya no se abre sin
cuenta», que no era cierto.

Ya redirige (`netlify.toml`, 302 y no 301, para poder deshacerlo sin pedirle a
nadie que limpie su navegador), y está **medido desde el corredor**: la
dirección vieja contesta 302, manda a la dirección con puerta, y ahí sí se pide
sesión. Las tres cosas, porque redirigir a una puerta abierta no cierra nada.

**Sigue abierta `cotizador-t101-old.netlify.app`**: es otro sitio de Netlify,
NO lo publica este repositorio, y sirve el cotizador sin puerta. Apagarlo es de
Mike; está avisado.

**Regla:** antes de decir que una app quedó cerrada, hay que preguntarse por
cuántas direcciones se llega. Aquí eran tres.

## La lección que costó una corrida

Las 18 pruebas de mesa pasaron en verde **con el candado sin correr ni una
vez**. `run_worker_first` estaba en `["/s101/*"]`, o sea que lo único que
llegaba al Worker antes que la capa de archivos era la puerta a la suite; la
app la contestaba la capa de archivos, sin pasar por el candado. En pruebas, `/`
contestaba 200 sin sesión.

Lo cachó la medición sobre lo publicado, que es justo lo que el banco advierte
en su encabezado que él no puede ver: **la plataforma**. Ahora el banco sirve
los archivos literales, como Cloudflare, para no volver a taparlo.

Y el segundo, que habría sido peor: con el `html_handling` de fábrica,
`/entrar.html` se redirige a `/entrar`; como `/entrar` no estaba en la lista de
lo abierto, el Worker lo habría mandado de vuelta a `/entrar.html`. Rebote
infinito **en la propia pantalla de entrada**: nadie entra. Se sirve literal y
el Worker mapea `/` él mismo.

**Regla para las fases que siguen:** una puerta que se apoya en la capa de
archivos hay que medirla sobre lo publicado antes de creerle. El banco prueba el
reparto de rutas; la plataforma sólo se prueba allá.

## Lo que sigue

3. **Fase 2, segunda mitad** — guardar en `cotizaciones` de la suite. Antes: el
   folio, en el muro (D4). Hoy lo asigna la app leyendo `reciboCounter` y
   sumándole uno: dos personas cotizando a la vez sacan el mismo.
4. **Fase 3** — `items/exportar` y `items/vender`.
5. **Fase 4** — mudar las 38 cotizaciones viejas, con el cuadre de pesos a
   centavos. 37 de 38 traen decimales: es el punto más peligroso de todo esto.
6. **Fase 5** — corte. Lo apaga Mike (D3).

## Medido

* Mesa de trabajo: 18 pruebas. 9 nuevas del candado (`pruebas/puerta.spec.mjs`),
  la mayoría de lo que NO debe pasar; las 8 de paridad, adaptadas —ahora entran
  de verdad contra la API de pruebas, donde `/auth/codigo` devuelve el código—.
* Publicado: 21 comprobaciones en pruebas y 24 en producción, todas verdes.
  Las tres últimas son la puerta vieja de Netlify, medidas desde el corredor,
  que es el único que alcanza `*.netlify.app`.
* Arreglo de paso: `npm run prueba` estaba roto desde antes —`node --test
  pruebas/` cargaba la CARPETA como módulo y moría con MODULE_NOT_FOUND—, así
  que salía en rojo dijeran lo que dijeran las pruebas.

---

# 12-sep-2026 · Fase 0, y dos cosas que no estaban en el plan

Mike eligió por botones **mudar quote101 a la suite sin parche intermedio**.
Antes de mover nada, esto es lo que hay.

## 1 · La base está abierta a internet

**Medido aquí, sin leer ningún dato de cliente.** Se le pidió a Firestore un
documento **que no existe**, sin identificarse:

```
GET .../documents/app/no-existe-<marca-de-tiempo>   →  404 NOT_FOUND
```

Si las reglas estuvieran cerradas, la respuesta habría sido **403
PERMISSION_DENIED**: negar el permiso antes de decir si el documento existe.
Contestó 404, o sea que la lectura está permitida a cualquiera. Después, ya con
permiso de Mike para sacar el respaldo, la lectura del documento de verdad
devolvió **200 y 3 287 178 bytes**, también sin identificarse.

El 12-sep Mike abrió la consola de Firebase y pegó las reglas: permiten leer
**y escribir** cualquier documento sin identificarse (según la bitácora de
quote101 en Drive; la parte de lectura está medida aquí). La escritura **no se
probó a propósito**: probarla habría tocado datos de verdad.

Qué significa, en concreto:

- cualquiera puede bajarse los 12 clientes con sus proyectos, cotizaciones y
  montos;
- cualquiera puede cambiar `prices` y `config` —IVA, comisiones, flete— y la
  siguiente cotización saldría con esos números sin que nadie lo note;
- cualquiera puede borrar el documento entero de una sola llamada.

La llave está dentro del `index.html` que sirve el sitio, a la vista de quien
mire el código: `const FS_KEY = "AIza…"`. **No se copia aquí ni en ningún otro
lado.** No es un descuido de quien la puso: una llave web de Firebase está
hecha para ser pública, y lo que protege los datos son las reglas. Las reglas
son las que están abiertas.

**Hay respaldo desde hoy.** Está el acta en Drive
(`suite101/quote101/quote101 — acta del respaldo 12-sep-2026`) con las huellas
sha256 y los archivos se le entregaron a Mike. Es una foto del 12-sep, no un
respaldo continuo.

## 2 · Firebase Storage está caído por facturación cerrada

**Medido aquí.** Tanto el bucket como tres enlaces de fotos de verdad:

```
GET https://firebasestorage.googleapis.com/v0/b/cotizador-t101.firebasestorage.app/o/<lo-que-sea>
  → 402  "The billing account for the owning project is disabled in state closed"
```

En el respaldo hay **93 enlaces distintos** a Storage. Los tres que se probaron
dan 402. O sea que **las fotos de los muebles ya no cargan hoy, para nadie**.

Esto no lo rompió la migración y no es de hoy: es la cuenta de facturación del
proyecto de Google, que está cerrada. Es de Mike, no de código.

Consecuencia para la mudanza: las fotos que están en Storage **no se pueden
bajar** mientras la facturación siga cerrada. Las 7 que venían incrustadas
dentro del propio documento (88 KB) sí están en el respaldo.

Las reglas de Storage siguen sin poderse revisar, justamente porque contesta
402 antes de llegar a ellas.

---

## Fase 0 · Lo que el coordinador pidió medir

### Dónde viven hoy las cotizaciones

En **Firestore del proyecto `cotizador-t101`**, y todo cabe en **un solo
documento**: `app/datos`. No es `localStorage`, no es el Firestore de dash101,
no es un archivo.

| | medido el 12-sep |
|---|---|
| Clientes | 12 |
| Proyectos | 22 |
| Cotizaciones | 38 |
| Listas de precios | 11 |
| `reciboCounter` | 7 |
| Creado | 2026-05-04 |
| Última escritura de la app | 2026-09-03 01:49 UTC |
| Tamaño tal como lo entrega Firestore | 3 287 178 bytes |

El importador Firestore → OrgDB de la API **no trae cotizaciones** (lo dice el
arranque del coordinador). O sea que **la fase 4 sí hace falta**: la mudanza de
estas 38 cotizaciones es nuestra.

### Qué es una cotización por dentro

El árbol, medido sobre el respaldo:

```
app/datos
├── config          fleteMin, fleteEscalon, fleteIncremento, iva, embalaje,
│                   indirectos, ingenieria, comisionArq, comisionTDC,
│                   especialesGuardados
├── prices          11 listas: LED_ML, PP, PC, PPG, JALADERAS, PPO, PF, PL,
│                   PE, PG, PCUB
├── reciboCounter   7
├── updatedAt
└── clientes[]      {id, nombre, archivado, proyectos[]}
    └── proyectos[]     {id, nombre, cotizaciones[]}
        └── cotizaciones[]  {id, nombre, versiones[]}
            └── versiones[]     {fecha, muebles[], materiales, totalFinal,
                                 descuento, usaTDC, usaFlete, usaArq, autosave}
                └── muebles[]       {id, nombre, qty, perfil, componentes,
                                     total, imagen, imagenes}
```

**Los precios NO viven en el `index.html`.** Están en `prices`, dentro de la
base. Eso responde una de las preguntas abiertas del §7 del arranque: no son
datos de negocio metidos en el código.

### ⚠️ El dinero está en PESOS CON DECIMALES, y la API exige CENTAVOS ENTEROS

**Es el dato más peligroso de toda la mudanza.** Medido sobre los 38
`totalFinal`:

| | |
|---|---|
| Versiones con total | 38 |
| Mínimo | 5 757.17 |
| Mediana | 182 257.61 |
| Máximo | 1 640 856.07 |
| **Con decimales** | **37 de 38** |

Una cotización mediana de $182 257.61 es una cocina; leída como centavos serían
$1 822.58, que no es nada. Así que son **pesos**. En todo el documento hay
**2 554 números enteros y 447 con decimales**.

La API rechaza cualquier monto no entero con `400 dinero_no_entero` y guarda en
centavos. O sea que la mudanza tiene que **multiplicar por 100 y redondear**, y
ahí es exactamente donde el dinero cambia sin que nadie lo vea. No se hace a
ojo: el importador de la fase 4 tiene que cuadrar, cotización por cotización,
que la suma en centavos dividida entre 100 da el mismo peso que el original, y
reportar cada diferencia. Un centavo de más en 38 cotizaciones es un error que
nadie encuentra después.

### Qué llamadas salen a internet

| Destino | Para qué |
|---|---|
| `firestore.googleapis.com` | la base, por REST (sin SDK: funciona hasta desde `file://`) |
| `firebasestorage.googleapis.com` | las fotos de los muebles — **hoy contesta 402** |
| `cdnjs.cloudflare.com` | `exceljs` y `jspdf` |
| `reactjs.org` | sólo un comentario en el código, no una petición |

**Fuentes propias, cero Google Fonts.** Cumple la regla de la suite.

Las dos librerías de CDN son un pendiente de la mudanza: sin internet, exportar
a Excel y a PDF deja de funcionar, y el Worker debería servirlas él mismo.

### Si arma PDF, y con qué

Sí: **jsPDF**. Excel con **ExcelJS**. Las dos desde cdnjs.

### Si produce o lee `.t101x`

**No.** Cero coincidencias de `t101x` en `index.html`. Queda contestada la
pregunta del arranque: quote101 no está en el camino de nest101/draw101.

### El folio

Lo asigna la propia app leyendo `reciboCounter`, sumándole uno y volviéndolo a
guardar. **Dos personas cotizando a la vez sacan el mismo folio.** La API no
genera folios (lo dice el arranque, §4). Cuando toque la fase 2 hay que
proponerlo en el muro antes de inventarlo en el navegador (D4).

---

## Lo que sigue, y en qué orden

Mike eligió la mudanza directa, sin candado de emergencia intermedio. El
razonamiento que se le dio y que aceptó: ponerle un inicio de sesión de puente
a la app de Firebase es trabajo que se tira en cuanto la mudanza termine, y
Firebase ya se está apagando solo —la facturación cerrada lo dice—.

**Mientras dure la mudanza, la base sigue abierta.** Eso está dicho y decidido,
no olvidado. El respaldo del 12-sep es la red.

1. **Fase 1** — Worker `quote101-staging` y `quote101`, static assets y el
   proxy `/s101/` (D1). Sin cambiar comportamiento.
2. **Fase 2** — entrar por la suite y guardar en `cotizaciones`. Antes: el
   folio, en el muro.
3. **Fase 3** — `items/exportar` y `items/vender`.
4. **Fase 4** — mudar las 38 cotizaciones viejas, con el cuadre de pesos a
   centavos de arriba.
5. **Fase 5** — corte. Lo apaga Mike (D3).

## Lo que NO se midió, y por qué

- **Que la escritura esté abierta.** Se leyó de las reglas que Mike pegó, no se
  probó. Probarlo habría escrito en datos de verdad.
- **Las reglas de Storage.** Contesta 402 antes de llegar a evaluarlas.
- **Si `cotizador-t101-old` lo usa alguien.** Sigue abierto del arranque §7.
- **Si los folios deben continuar la numeración vieja.** Es de Mike.
- **El sitio de Netlify servido.** Desde esta sesión el proxy rechaza
  `*.netlify.app`. Lo que se midió es la base, que es lo que importaba.
