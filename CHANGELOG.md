# Registro de cambios - CID 201-B

Registro acumulativo de hitos y entregas. Cada cierre se anota aquí; no se
crean archivos `HITO-##.md`. Las versiones publicadas no se sobrescriben.

**Estado actual:** v0.19.1 (`CID201B_19_1.html`), **203/203 pruebas, 954
comprobaciones, 0 fallos**. Copia publicada `CIDmulatorCID201B.html`
sincronizada.

## 2026-12-13 - v0.19.1: `LIG 7002` limpia la UAB conectada

- D15: con la UAB conectada, `LIG` (`7002`) aplica la misma limpieza general
  que `ABLGE` sobre el `AC`, el `RE` y `IE`, además de borrar la interrupción
  pendiente y poner `EN = 0`. Con la UAB desconectada conserva el estado
  interno del periférico y solo limpia la pendiente y `EN`.
- Creado `CID201B_19_1.html` v0.19.1 a partir de `_19`; `_19`, `_18` y `_17`
  no se modifican. Ayuda interna actualizada: se documenta el alcance de
  `LIG` y se corrige la nota de `6553`, que la fuente actualizada ya rotula
  `ABDFL`.
- Grupo `14-uab.js` ampliado a **38 pruebas y 154 comprobaciones**; banco
  completo en **203/203 pruebas, 954 comprobaciones, 0 fallos**.
- Fuente histórica: corregidos los rangos del entero simple, el entero doble y
  el flotante de triple precisión con notación explícita y límites completos.
- Actualizados `README.md`, `TEST/README.md`, `TODO.md`, `PLAN-UAB.md` y este
  registro. La fase 3 sigue solo analizada y documentada, sin implementar.

## 2026-12-13 - Revisión de la fuente histórica de la UAB

- Se revisó la sección «Unidad Aritmética Binaria» de `DOChistorico/CID201B.md`
  tras su actualización. La tabla ahora rotula `6553` como `ABDFL`, precisa que
  `ABDVF` no realiza la operación si el divisor es cero y amplía las
  descripciones de `ABPPI`, `ABLGE`, `ABLRE`, `ABIAO` y `ABMAD`.
- Confirmado contra la implementación: `ABDFL`, el aborto de `ABDVF` con
  divisor cero, `ABPPI` como VEA a sí misma, `ABLGE` con `IE ← 0` y `ABLRE`
  conservando el formato. No se cambió el código ni la versión publicada.
- `ABIAO` y `ABMAD` siguen diferidas: la nueva redacción no fija qué
  intercambia `ABIAO` ni de dónde toma `ABMAD` la dirección. `LIG 7002`
  queda como `PENDIENTE-DOC` (L14).
- `PLAN-UAB.md`: actualizadas L2, L6/L7, L13/L14, D2, D5, el análisis de fase 3
  y el anexo A. `TODO.md`: nota de la fuente actualizada.

## 2026-12-13 - UAB fase 2 completa: flotantes y conversiones

- Implementados `6550`-`6556`: `ABSFL`, `ABRFL`, `ABMFL`, `ABDFL`, `ABDVF`,
  `ABPEN` y `ABNOR`. El flotante de 36 bits sigue D4: mantisa en los bits
  35-8 (signo en 35, magnitud en 34-8) y exponente en los bits 7-0 (signo en
  7, magnitud en 6-0), ambos signo-magnitud. En memoria ocupa tres palabras,
  la baja en la dirección del operando, y detecta el cruce de módulo con el
  bit 6 de `RE`.
- D13: los resultados se truncan hacia cero a 27 bits. El overflow enciende
  el bit 0, carga la trampa y deja el `AC` intacto; el underflow enciende el
  bit 4, deja `AC = 0` y no es error ni trampa. Formato erróneo, flotante no
  normalizado y división por cero abortan sin tocar el `AC`. `ABDFL` deposita
  sin validar la normalización.
- D14: `ABPEN` trunca la parte entera hacia cero y, si no cabe en 24 bits,
  avisa y envuelve; `ABNOR` normaliza un entero de 36 bits truncando los bits
  bajos, sin overflow posible (`E ≤ 36`).
- Grupo `15-uab-flotantes.js` con **31 pruebas y 109 comprobaciones**; banco
  completo en **201/201 pruebas, 942 comprobaciones, 0 fallos**.
- Actualizados la ayuda interna, `README.md`, `TEST/README.md`, `TODO.md`,
  `PLAN-UAB.md` (D13/D14 y cierre de la fase 2) y este registro. La fase 3
  queda solo analizada y documentada, sin implementar.

## 2026-12-13 - UAB fase 1 completa: doble precisión

- Implementados `6544`-`6547`: `ABSEN`, `ABREN`, `ABMEM` y `ABDEM` con
  enteros de 24 bits en complemento a dos. La palabra baja va en la dirección
  del operando y la alta en la siguiente; el signo es el bit 11 de la alta.
- Suma, resta y multiplicación envuelven el resultado a 24 bits y encienden
  overflow si no cabe; `ABDEM` avisa pero deposita los 24 bits bajos, igual
  que `ABDES`. La lectura y el depósito de dos palabras detectan el cruce de
  módulo y encienden `RE` bit 6 sin cambiar el `RCD` de la CPU.
- El formato flotante sigue dando error de contradicción y no altera la
  memoria ni el `AC`. La trampa se carga con los cinco bits de la instrucción.
- Grupo `14-uab.js` ampliado a **36 pruebas y 142 comprobaciones**; banco
  completo en **170/170 pruebas, 833 comprobaciones, 0 fallos**.
- Actualizados la ayuda interna, `README.md`, `TEST/README.md`, `TODO.md` y
  este registro. Los flotantes quedan para la fase 2.

## 2026-12-13 - Consul 260: pulsado visual de teclas desde la computadora

- Al imprimir datos enviados por la CPU (`TAP`), el Consul 260 hunde durante
  150 ms la tecla que corresponde al carácter: letras, dígitos, espacio,
  tabulador, retorno de carro, avance de línea y retroceso. Usa una clase
  `cpu-pressed` independiente de la pulsación física y del ratón, y un
  temporizador por tecla para no cortar pulsaciones rápidas.
- La escritura local (`ttSendChar`) no dispara este efecto: la tecla ya se
  hunde al pulsarla. El cambio se limita a la ruta de salida de la CPU.
- La comprobación es manual en el navegador; el banco sigue en **159/159
  pruebas, 789 comprobaciones, 0 fallos**. Actualizados la ayuda interna,
  `README.md` y `TEST/README.md`.

## 2026-12-13 - UAB fase 1A: núcleo, enteros simples y control

- La UAB arranca conectada (`S.uabPresent = true`) y se conecta o
  desconecta con un botón **UAB** en la barra de estado, situado a la derecha
  del botón del CODEC. El botón no muestra `ON`/`OFF`: su aspecto pulsado
  indica que está conectada. No tiene panel propio. También se retiraron de la
  barra los campos «Estado» y «Modo de ejecución», incluidos sus valores.
- Estado propio de la UAB: `AC` de 36 bits (`BigInt`), `RE` de 12 bits,
  bloqueo de trampa y operación pendiente. Apagar o reiniciar la CPU no borra
  ese estado.
- Nuevo ciclo `CUAB`: lee la dirección del operando en la palabra siguiente,
  ejecuta la operación y avanza el `CP` dos posiciones. `doCM()` no programa
  el ciclo siguiente cuando `handleIO()` deja `CUAB`.
- Implementados los enteros de simple precisión `6540`-`6543` (`ABSES`,
  `ABRES`, `ABMES`, `ABDES`), con extensión de signo, envoltura a 12 bits,
  overflow y el caso de `ABDES` fuera de rango.
- Implementado el control `6557`, `6560`-`6570` y `6572`-`6576`: `ABPPI`,
  `ABLAC`, `ABSNE`, saltos condicionales, `ABLGE`, `ABTRE`, `ABLRE`, `ABCIN`,
  `ABDIN` y `ABNOP`. `ABLRE` conserva el bit de formato; `ABLGE` limpia todo,
  desactiva `IE` y no borra la interrupción pendiente.
- `6544`-`6556` (doble y flotantes) se reconocen y consumen su parámetro como
  no-op documentado. `ABIAO` y `ABMAD` quedan diferidos y no se anuncian como
  implementados.
- El cruce de un operando multi-palabra enciende el bit 6 de `RE` y no cambia
  el `RCD` de la CPU. Los bits 0-3 encienden el indicador de error y cargan la
  trampa; el underflow (4) deja `AC` a cero sin indicador ni trampa.
- Con la UAB conectada, `6551`/`6552`/`6554` son de la UAB y el punto Y queda
  disponible al desconectarla. Sin `ENLACE`, las instrucciones `65xx` se
  ignoran.
- Nuevo grupo `14-uab.js`: **25 pruebas y 98 comprobaciones**. El arnés
  guarda y restaura `UAB` y admite `BigInt` en los mensajes.
- Actualizados la ayuda interna, `README.md`, `TEST/README.md` y el plan.
  Total del banco: **159/159 pruebas, 789 comprobaciones, 0 fallos**.

## 2026-12-13 - Decisiones de la UAB

- Aprobadas D1 (conmutador con la UAB conectada inicialmente), D3 (entero
  doble con palabra baja primero y signo en el bit 11 de la alta) y D4
  (mantisa en los 28 bits altos, exponente en los 8 bajos, ambos
  signo-magnitud).
- Aprobadas D2 (mapa de `RE`), D6 (resultado ante error), D7 (`IE` e
  interrupciones) y D8 (ciclo de vida). El underflow (bit 4) deja el `AC` de
  la UAB a cero, pero no enciende el indicador de error ni carga la trampa;
  solo los bits 0-3 son errores.
- D2 fija: 0 overflow, 1 división por cero, 2 flotante no normalizado,
  3 contradicción de formato, 4 underflow, 5 formato (0 entero, 1 flotante),
  6 cambio de `RCD` por cruce de módulo, 7-11 trampa con los 5 bits derechos
  de la instrucción.
- El cruce de un operando multi-palabra cambia el campo del dato de forma
  automática dentro de la UAB; el `RCD` de la CPU no cambia. El cruce 7→0
  envuelve a `0000`.
- `6553` se documenta como `ABDFL` (depósito flotante), no como el `ABSFL`
  duplicado del listado histórico.
- `DOCwork/PLAN-UAB.md` actualizado con las decisiones, las pruebas de
  underflow y los anexos de `RE` y del formato flotante.
- Sin cambios en el emulador: sigue v0.17.0, 134/134 (691).

## 2026-12-06 - Plan de desarrollo de la UAB

- Se redacta `DOCwork/PLAN-UAB.md`: alcance, base documental, decisiones
  abiertas, arquitectura, fases, pruebas, documentación, Git, riesgos y
  estimación.
- Decisiones abiertas principales: colisión `6551`/`6552`/`6554` entre el
  punto Y y `ABRFL`/`ABMFL`/`ABDVF`; orden de palabras de doble precisión;
  codificación del flotante de 36 bits. `ABIAO` y `ABMAD` quedan diferidos
  por falta de semántica documentada.
- `FALTA ALIMENTACIÓN` y `OPERACIÓN ESPECIAL` siguen fuera de alcance.
- Sin cambios en el emulador: sigue v0.17.0, 134/134 (691).

## 2026-12-06 - Verificación de los 64 autoíndices

- La prueba de módulos se amplió a las **64 celdas** (`0010`–`0017` × 8
  módulos): 128 comprobaciones que verifican el incremento y el destino dentro
  del campo de cada módulo.
- Confirmado contra `DOChistorico/CID201B.md`: ocho autoíndices por módulo,
  64 en total.
- Grupo `13-autoindices.js`: **11 pruebas y 173 comprobaciones**.
- Sin cambios en el emulador: sigue v0.17.0.
- Total del banco: **134/134 pruebas, 691 comprobaciones, 0 fallos**.

## 2026-11-21 - Pruebas de autoíndices

- Nuevo grupo `13-autoindices.js`: **11 pruebas y 61 comprobaciones** sobre
  `0010`–`0017`. Cubre acceso directo sin incremento, pre-incremento solo
  indirecto, envoltura de 12 bits, los ocho índices del módulo 0, límites
  `0007`/`0020`/`0210`, un índice por cada módulo, `VEA(I)` con `RCI`,
  `VAS(I)` con origen `RCI` y destino `RNI`, `SUM I`, `ISC I` (índice y
  operando) e `ISC` directo.
- Sin cambios en el emulador: sigue v0.17.0.
- Total del banco: **134/134 pruebas, 579 comprobaciones, 0 fallos**.

## 2026-11-19 - Consolidación documental

- `CHANGELOG.md` pasa a ser el único historial de hitos y entregas.
- Se completó la historia anterior a v0.11.0 con la información conservada de
  `CID201B_10.html`, el snapshot `[9fOKOKOK]` y `ANALISIS-v10.md`.
- Se retiraron las enumeraciones de hitos de `TODO.md`, `TEST/README.md` y los
  análisis; queda el estado actual y el historial en este documento.
- Se eliminaron los archivos `DOCwork/HITO-11.md` a `DOCwork/HITO-17.md`.
- Sin cambios en el emulador: se mantiene v0.17.0, 123/123 (518).

## v0.17.0 - `CID201B_17.html` (2026-11-16)

**Direccionamiento corregido, ayuda, contador de visitas y REC**

- Nuevo `CID201B_17.html`; `CID201B_16.html` queda intacto.
- **Puente indirecto corregido a 5 + 7**: página (5 bits, 0–31) + offset
  (7 bits). El campo (3 bits) no viaja en el puente: se toma de `RCD` para
  datos, de `RCI` para `VEA(I)` y de `RNI` para `VAS(I)`. La dirección absoluta
  de 15 bits se forma fuera del puente. El manual de 1978 (p. 11) dice «Puente
  RP + RI2»; la partición 3+2+7 era una inferencia editorial errónea. Se toma
  como referencia el esquema de la PDP-8/I.
- **`VAS(I)` es la única instrucción que consume `RNI`**: guarda el campo de
  origen en `RVI` (`RVI ← RCI`) y pasa `RNI` a `RCI`. **`VEA(I)`** salta dentro
  del campo actual sin tocar `RNI` ni `RVI`. **`VPP`** (`7700`) restaura `RCI`
  desde `RVI` y ejecuta `VEA(I) 0000`. El ciclo normal de instrucción no
  modifica `RNI`; `CCIN` lo prepara para la próxima `VAS(I)`.
- **Protección ternaria y solo indirecta**: `CAMPO` y `ZONA` son patrones de
  3 bits (`1` exige 1, `0` exige 0, `~` no importa). Se aplica únicamente a
  `ISC`, `DEL` y `VAS` indirectos, como indica el manual (p. 14). La zona del
  puente es `(b >> 9) & 7`; el campo de `VAS(I)` es el nuevo `RNI`/`RCI`. Se
  elimina la comprobación directa de `ISC`/`DEL`.
- **Ayuda interna**: orden **Uso, Repertorio, Protección, UAB, Periféricos**.
  Se corrigieron las explicaciones del puente, `CCIN`, `VAS(I)`, `VEA(I)`,
  `VPP` y la protección. La UAB sigue documentada como **no implementada**.
- **Contador de visitas y visitantes** Vercount en el pie de la página, con el
  mismo patrón que el emulador de la CID 201-A. Es la única petición externa;
  sin red, el contador queda en «Loading» y el emulador funciona igual.
- **Demo «Última Página»** corregida: `7751` pasa de `5202` (`VEA 7602`) a
  `5712` (`VEA I 7712`). El slot `7712` lo escribe cada `VAS display` con la
  dirección de retorno; no es un puente fijo.
- **REC corregido**: antes terminaba con `VEA 7714`, sin ejecutar `VAS 7712`, y
  `end` borraba `RECstate`. La primera pulsación leía `[7600] = 7140`, pero la
  segunda tomaba `RegNum = 7140` como dirección y leía `[7140] = 7500`. Ahora
  REC prepara `AC = RegNum`, llama al display con `VAS 7712` y vuelve a `init`
  (no a `end`), conservando `RECstate`. Secuencia verificada:
  `7600 → 7140 → 5210 → 7140`.
- **Variables de ALM**: `ALMdir` y `ALMstate` pasan de `7663`/`7664` a
  `7772`/`7773` para dejar sitio a la llamada `VAS display` de REC.
- **Teclas del CODEC programables**: las teclas solo encienden su indicador
  (`ID` para dígitos, `IS`, `IF`, `IB`, `IA`, `IR`); el programa los consulta
  con `SID`…`SIR` y los limpia con `LID`…`LIR`. La corrección de REC está en el
  monitor, no en `codecPressControl`, que sigue limitándose a encender `IR`.
- Fuente, `.lst`, `.len1`, `.lstb` y listado regenerados con `asm201b.py`; las
  128 palabras del `.lstb` coinciden con la demo precargada.

**Pruebas y documentación**

- Banco ampliado a **123/123 pruebas, 518 comprobaciones**, sin errores de
  consola. Grupos reescritos o ampliados: `02-puente.js` (14 pruebas, 46
  comprobaciones), `04-proteccion.js` (12, 36), `05-limites-errores.js`
  (9, 56), `06-estado-entrada-salida.js` (10, 21) y `07-codec.js` (15, 97).
- Nuevas pruebas de REC: continuación desde `7600`, REC como primera operación
  sin `[7712]` previo y reinicio de la secuencia con `BOR`.
- En `_16` y `_15` pasan 98/123: fallan las 25 pruebas del modelo 5+7, la
  protección ternaria, el límite de 32 páginas, el cambio de módulo con
  `CCIN`/`VAS(I)` y cuatro del monitor «Última Página».
- `TEST/emulador-core.js` regenerado con `_17` y `_16`; el archivo por defecto
  del banco es `_17`.
- Documentación corregida: `README.md`, `DOChistorico/CID201B.md`,
  `DOChistorico/CID201B.extract.txt`, `DOCwork/ANALISIS-direccionamiento-201B.md`,
  `DOCwork/TODO.md` y `TEST/README.md`.
- Título: v0.17.0.
- `CIDmulatorCID201B.html` (copia publicada) actualizado a la v0.17.0; es
  idéntico por SHA-256 a `CID201B_17.html`
  (`1069AA722406B9CF3F62A4F8726E62B9C12B5061028A382CA7C0A02CB7F4D880`).
- **Revisión dentro de la misma entrega:** REC se corrigió en `_17` sin crear
  `_18`; `_16` y las versiones anteriores quedaron intactas. La copia publicada
  se resincronizó después de la corrección y también dio 123/123 (518), sin
  errores de consola.
- Verificación manual por HTTP: título, pestañas de ayuda, contador de visitas,
  REC consecutivo y consola sin errores. Vercount no respondió y quedó en
  «Loading», sin afectar al emulador.

**PENDIENTE-DOC**

- Sigue sin confirmar si `RFD` debe desplazarse con `RDP` al ejecutar `TAR`.
- La UAB y los periféricos de alta velocidad siguen sin implementarse.

## v0.16.0 - `CID201B_16.html` (2026-11-16)

**Ayuda interna con pestañas y protección visible**

- Nuevo `CID201B_16.html`; `CID201B_15.html` queda intacto.
- La ayuda interna se organiza en cinco pestañas: **Uso**, **Protección**,
  **UAB**, **Periféricos** y **Repertorio**. Solo una sección está visible a la
  vez; cada pestaña tiene `role="tab"` y su panel `role="tabpanel"`.
- Las secciones de protección, periféricos y repertorio se movieron a su
  pestaña, sin duplicar contenido.
- La pestaña **Protección** documenta el alcance (`ISC`, `DEL`, `VAS`
  indirecto), la tabla de posiciones `1 / ~ / 0` (solo `0` prohíbe; `~` es la
  intermedia) y el campo `PROT` de la barra de estado:
  `PROT: PERM CAM: 1~0 ZON: 111`.
- Nueva pestaña **UAB**: describe el bloque `65xx`, el Registro de Estado y los
  formatos, con el aviso destacado de que **no está implementada**.
- Nueva pestaña **Repertorio**: conserva las tablas de IRM,
  microinstrucciones, puente y E/S.

**Pruebas y documentación**

- Nuevo grupo `12-ayuda-proteccion.js`: 2 pruebas y 6 comprobaciones sobre
  `protPosChar()` y el resumen `CAMPO`/`ZONA`.
- Resultado en `_16`: **115/115 pruebas, 460 comprobaciones**, sin errores de
  consola. `_15` también pasa 115/115 porque la función probada ya existía; en
  `_14` pasan 103/115 (442); en `_13`, 94/115 (372); en `_12`, 84/115 (340);
  en `_11`, 77/115 (318).
- `TEST/emulador-core.js` regenerado con `_16` y `_15`; el archivo por defecto
  del banco es `_16`.
- `TEST/README.md` y `DOCwork/TODO.md` actualizados.
- `README.md` actualizado: badges v0.16.0 y 115/115, archivo activo `_16`,
  descripción de las pestañas, campo `PROT` y decisiones del hito.
- Título: v0.16.0.
- `CIDmulatorCID201B.html` (copia publicada) actualizado a la v0.16.0; es
  idéntico por SHA-256 a `CID201B_16.html`.

**PENDIENTE-DOC**

- Sigue sin confirmar si `RFD` debe desplazarse con `RDP` al ejecutar `TAR`.

## v0.15.0 - `CID201B_15.html` (2026-11-16)

**Saltos combinados, `SEC`/`PUE` y mapa de memoria editable**

- Nuevo `CID201B_15.html`; `CID201B_14.html` queda intacto.
- **`SEC` (`7206`)** ahora salta con `EN == 0`. La tabla anterior decía
  `EN <> 0`, una errata que repetía la condición de `SED`. Corregido también en
  `DOChistorico/CID201B.md`.
- **`PUE` (`7520`)** pone `EN = 1`. Antes caía en la rama de `CEN` porque el
  código contiene el bit `0o020`; la comprobación exacta se movió antes.
- **Saltos combinados.** El grupo 1 (`72xx`/`73xx`) usa un decodificador por
  bits: `SED`/`SAC`/`SAN` se combinan por **OR** y `SEC`/`SAD`/`SAP` por
  **AND**. El bit `0o002` selecciona el grupo AND; `SLT` (`7202`) es el AND
  vacío y salta siempre. Los grupos OR y AND no se mezclan. Nuevos ejemplos
  documentados: `7230` (AC ≤ 0), `7214` (EN ≠ 0 o AC = 0), `7216` (EN = 0 y
  AC ≠ 0) y `7330` (LAC + salto).
- **`ALT`**: sin cambios de código. Se documenta que la tecla del CODEC produce
  **Alto Dinámico (`AD`)** y la instrucción `ALT` (`7201`) produce **Alto de
  Programa (`AP`)**.
- **Mapa de memoria editable.** Clic en el valor octal para editar; se aceptan
  de 1 a 4 dígitos del 0 al 7. `Enter` guarda y avanza; `Tab` guarda y avanza;
  `Esc` cancela. Un valor inválido se marca en rojo y no se escribe. Al final
  de un módulo el editor pasa al siguiente. Exige alimentación y, si la máquina
  ejecuta, la detiene en `AD`. Nuevas funciones `parseMMValue()` y
  `mmCommitCell()`.
- **Ayuda interna** corregida: `ENTRADA A/B/C` = *Shift*, *Hola Mundo* y
  monitor; *Eco* fuera de la tecla C; explicación de `AD`/`AP`; tabla con
  `SEC`, `SAD`, `SAP`, `LEN`, `PUE` y `POE`; combinaciones OR/AND; mapa
  editable y texto de `ALTO`.

**Pruebas y documentación**

- Nuevos grupos `10-saltos-combinados.js` (10 pruebas) y
  `11-mapa-editable.js` (6 pruebas): 16 pruebas y 54 comprobaciones nuevas.
- Resultado en `_15`: **113/113 pruebas, 454 comprobaciones**, sin errores de
  consola. En `_14` pasan 101/113 (436); en `_13`, 92/113 (366); en `_12`,
  82/113 (334); en `_11`, 75/113 (312).
- `TEST/emulador-core.js` regenerado con `_15` y `_14`; el archivo por defecto
  del banco es `_15`.
- `TEST/README.md` y `DOCwork/TODO.md` actualizados.
- `README.md` actualizado: badges v0.15.0 y 113/113, tabla de saltos con grupos
  OR/AND, sección de control del `EN`, mapa editable, limitaciones y
  decisiones de la entrega.
- Título: v0.15.0.
- `CIDmulatorCID201B.html` (copia publicada) actualizado a la v0.15.0; es
  idéntico por SHA-256 a `CID201B_15.html`.

**PENDIENTE-DOC**

- Sigue sin confirmar si `RFD` debe desplazarse con `RDP` al ejecutar `TAR`.

## v0.14.0 - `CID201B_14.html` (2026-11-15)

**Memoria de ferrita, reset y barra de estado**

- Nuevo `CID201B_14.html`; `CID201B_13.html` queda intacto.
- La memoria se comporta como ferrita: apagar y volver a encender **no la
  borra**. `setPower(true)` ya no llama a `loadPrograms()`; las demos de fábrica
  solo se cargan al abrir el emulador.
- Botón de **reset ⟲** en la **extrema izquierda de la barra de estado**, con
  id `btn-soft-reset`. Se deshabilita cuando la máquina está apagada.
- El reset solo actúa con la máquina encendida. Detiene la ejecución, inicializa
  la memoria con las demos de fábrica, limpia todos los registros de CPU,
  punteros, autoíndices, estado de ejecución y estado de la Unidad de Enlace, y
  deja la máquina en **ALTO DINÁMICO (AD)**.
- El reset **conserva la posición y el estado de los interruptores** (SW, DATO e
  INSTRUCCIÓN), la llave, el modo de protección, el modo de ejecución, la
  alimentación de la Unidad de Enlace y los interruptores de falta de
  alimentación e interrupción. No toca el CODEC, el Ricoh ni el Consul.
- Un programa `.lstb` cargado se pierde al pulsar reset; el apagado y encendido,
  en cambio, lo conservan.
- En la barra de estado, a la izquierda de `SW`, aparecen `DATO:` e `INSTR:`
  con el valor de sus tres interruptores (`getSwitchValue3()`), además de los
  campos ya existentes.
- El cargador `.lstb` mantiene el rechazo de la máquina apagada, pero el mensaje
  ya no afirma que el encendido borra la memoria.
- La ayuda interna incluye «Memoria de Ferrita, Encendido y Reset».

**Pruebas y documentación**

- Nuevo grupo `09-ferrita-softreset.js`: 9 pruebas y 89 comprobaciones.
- Resultado en `_14`: **97/97 pruebas, 400 comprobaciones**, sin errores de
  consola. En `_13` fallan solo las 9 pruebas de ferrita y reset de `_14`
  (88/97); en `_12` fallan además las 11 del cargador (77/97); en `_11`, las 7
  del CODEC (70/97).
- Nuevo `TEST/emulador-core.js` con copias de `_14` y `_13`, generado por
  `DOCwork/tools/build_test_core.py`. `CID201B-tests.html` funciona ahora al
  abrirse directamente como `file://`, sin `NetworkError`, y muestra la etiqueta
  «copia incluida». El botón **Ejecutar** se verificó también en ese modo.
- `TEST/README.md` y `DOCwork/TODO.md` actualizados.
- Título: v0.14.0.
- `README.md` reescrito por completo con la estructura y profundidad del README
  de la CID 201-A, usando solo documentación, decisiones e implementación de la
  201-B.
- `CIDmulatorCID201B.html` (copia publicada) actualizado a la v0.14.0; es
  idéntico por SHA-256 a `CID201B_14.html`.

**PENDIENTE-DOC**

- Los pendientes del CODEC siguen sin confirmar: desplazamiento de `RFD` con
  `TAR` y tipo de alto de `ALT` (`AD`, `AP` o ambos).

## v0.13.0 - `CID201B_13.html` (2026-11-15)

**Cargador de programas compilados `.lstb`**

- Nuevo `CID201B_13.html`; `CID201B_12.html` queda intacto.
- El botón de carpeta de la barra inferior abre el selector de archivos y carga
  el programa en memoria. Solo se acepta la extensión `.lstb`; cualquier otra
  se rechaza con un aviso.
- Formato por líneas: dirección y palabra en octal, separadas por coma,
  tabulador o espacios (`7600, 7140`). Se ignoran comentarios que empiezan por
  `;`, `#`, `//` o `/*`.
- Validación completa antes de escribir: dirección octal de hasta 15 bits
  (`77777`), palabra octal de hasta 12 bits (`7777`), duplicados (gana la
  última), página 0 y líneas sin datos. Un archivo inválido no deja la memoria a
  medio cargar.
- Si la máquina está ejecutando, el cargador la detiene primero con alto `AD`;
  después deposita la memoria y la deja en `ALTO`, sin arrancarla.
- El `.lstb` contiene **solo memoria**: no define la dirección de inicio. El
  cargador no modifica `CP`, `RCI`, `RCD`, `RNI` ni `RVI`. Tras cargar, el
  usuario fija el vector con los interruptores, pulsa `CONTINUAR` y luego
  `COMENZAR`.
- Aviso flotante con el número de palabras, el alto automático y las
  instrucciones para fijar el vector.
- Se expone `window.cargarLstbEnMemoria(texto)` para automatización y pruebas.

**Ejemplo y herramienta**

- `EJEMPLOS/MONITOR_Ultima_Pagina_201B.lstb`: monitor «Última Página» con sus
  128 palabras, listo para cargar.
- `CIDcoder/CODE/LEN CID201B/MONITOR_Ultima_Pagina_201B.lstb`: el mismo
  programa junto al fuente y al listado.
- `DOCwork/tools/asm201b.py`: nueva opción `--lstb-out` para generar el
  programa compilado.

**Pruebas y documentación**

- Nuevo grupo `08-lstb.js`: 11 pruebas y 51 comprobaciones.
- Resultado en `_13`: **88/88 pruebas, 311 comprobaciones**, sin errores de
  consola. En `_12` pasan los grupos 00–07 y fallan las 11 pruebas del
  cargador (77/88).
- `TEST/README.md` y `DOCwork/TODO.md` actualizados.
- Título: v0.13.0.

**PENDIENTE-DOC**

- Los pendientes del CODEC siguen sin confirmar: desplazamiento de `RFD` con
  `TAR` y tipo de alto de `ALT` (`AD`, `AP` o ambos).

## Entregables de código (2026-11-14)

Sin cambios en `CID201B_12.html`.

- `CIDcoder/CODE/LEN CID201B/MONITOR_Ultima_Pagina_201B.len1`: fuente
  ensamblador del monitor, con la codificación de la 201-B.
- `CIDcoder/CODE/LEN CID201B/MONITOR_Ultima_Pagina_201B.lst`: listado con
  dirección, palabra, nemotécnico/operando y comentario, al estilo de la
  201-A.
- `CIDcoder/CODE/LEN CID201B/README.md`: alcance, codificación, formato y
  comprobación.
- `DOCwork/tools/asm201b.py`: ensamblador mínimo para regenerar el `.lst` y
  compararlo con el `.len1` extraído.
- Verificación: **128/128 palabras** coinciden con `CID201B_12.html` y con
  `EJEMPLOS/MONITOR_Ultima_Pagina_201B.len1`. El listado de tres columnas
  generado con `--len1-out` es idéntico byte por byte al `.len1` extraído.

## v0.12.0 - `CID201B_12.html` (2026-11-14)

**Consola CODEC**

- `RE` de 4 bits: el teclado guarda el dígito completo (`num & 0xF`), incluidos
  8 y 9; ya no los convierte en 0 y 1.
- `RDP` de 8 posiciones de 4 bits y `RFD` de 8 bits (un punto por posición).
- `TAR`: desplaza `RDP` una posición a la izquierda, inserta `AC & 0xF` por la
  derecha y limpia `AC`. No desplaza `RFD`.
- `TAF`: carga los 8 bits bajos del `AC` en `RFD` (bit 7 → posición 0) y limpia
  el `AC`.
- `POS` pone el signo a 0 (más, `+`) y `PUS` lo pone a 1 (menos, `−`); ninguno
  limpia el `AC`. Se añadió `codecDisplaySign()` para separar el bit del
  carácter que se muestra.
- Ayuda interna y tabla de instrucciones corregidas para la nueva polaridad.

**Demo «Última Página»**

- El monitor octal vuelve a ser funcional: `5`, `7` → `00000057`; el 8 se
  descarta a nivel de programa; `BOR` → `00000005`; `ALM` escribe y avanza;
  `REC` lee `00000006` y luego `00007500`.
- El display usa máscaras de 3 bits más `RD3` en lugar de `RI3`. `RI3`/`RD3`
  rotan a través de `EN`, y la extracción por `RI3` arrastraba bits de acarreo.
- La validación octal comprueba el bit 3 de `RE` (dígito nuevo), no el
  candidato acumulado.
- El display vuelve fijo a `7602`: el puente 3+2+7 no puede direccionar la
  página 31, donde vive la demo. No se cambió la semántica del núcleo.

**Extracción**

- `EJEMPLOS/MONITOR_Ultima_Pagina_201B.len1`: 128 líneas de la página 31
  completa, con tres columnas separadas por tabulador (dirección octal,
  contenido octal y nemotécnico o valor octal).
- La demo sigue precargada en el emulador; el `.len1` es una extracción.

**Pruebas y documentación**

- Nuevo grupo `07-codec.js`: 12 pruebas y 22 comprobaciones.
- Resultado en `_12`: **77/77 pruebas, 260 comprobaciones**, sin errores de
  consola. En `_11` pasan los grupos 00–06 y fallan las 7 pruebas nuevas del
  CODEC (70/77).
- `TEST/README.md` y `DOCwork/TODO.md` actualizados.
- Título: v0.12.0.

**PENDIENTE-DOC**

- Si `RFD` debe desplazarse junto con `RDP` al ejecutar `TAR`.
- Si la tecla `ALT` del CODEC debe dar alto `AD`, `AP` o ambos; el código
  actual usa `AD`.

## v0.11.0 — `CID201B_11.html` (2026-11-14)

**Núcleo**

- Puente indirecto con la partición documentada **campo(3) + página(2) + offset(7)**.
  El campo del puente manda en la dirección efectiva.
- `RNI`/`CCIN`: `RCI ← RNI` en cada frontera de instrucción; `RNI` por defecto
  sigue el campo actual. `762N` cambia de módulo de verdad.
- `VAS(I)`/`VEA(I)`: `RVI ← RCI` (origen) y `RCI = RNI = campo del puente`.
- `INT1`: `RVI` guarda el campo de origen.
- Protección: zona = 3 bits altos del puente; `ISC`/`DEL` contra `RCD`,
  `VAS(I)` contra `RCI`; zona directa por página destino.
- `doCD()` usa el código de operación de la instrucción efectiva (`VPP`).
- `doCI`/`doCM`: las microinstrucciones y la E/S (`op >= 6`) se ejecutan en `CM`
  sobre la misma instrucción; se retrocede el `CP` y no se decodifican como
  indirectas.
- Eliminada `cidSelfTest` y sus accesos (`?selftest=1`, `Ctrl+Alt+T`, botón y ayuda).
- Banco de pruebas externo en `TEST/`: 65/65 pruebas, 181 aserciones en `_11`;
  `_10` falla 22, lo que detecta las regresiones.
- Terminología: se distingue el **Registro de Enlace (EN)** de la **Unidad de
  Enlace (ENLACE)** en la ayuda, los comentarios y las pruebas.
- Documentación: `DOChistorico/CID201B.md` validado (987 líneas, 44 tablas,
  0 errores) con seis rejillas gráficas eliminadas a mano; cobertura sin
  diferencias inesperadas.
- Ayuda: apartado de direccionamiento indirecto.
- Título: v0.11.0.

**No incluido en v0.11.0** (se completó en entregas posteriores): CODEC
decimal, cinta del Ricoh, Unidad de Enlace y editor de memoria. Siguen
pendientes la UAB `65xx` y los periféricos de alta velocidad.

## Hito 10 — `DONE/CID201B_10.html` (2026-11-03)

Archivo base con título `v0.1.0`; la numeración por hito se regularizó a partir
de `_11`.

- Emulador visualmente completo y ejecutable: palabra de 12 bits, memoria de
  32 K en 8 campos de 32 páginas, consola física con llave y **CENTRAL**,
  **ENLACE**, teletipos **Consul** y **Ricoh**, **CODEC**, mapa de memoria y
  demos *Shift*, *Hola Mundo* y *Última Página*.
- Secuenciador `CI/CM/CD/CO/CV/INT1/INT2`, autoíndices `0010`–`0017` y vectores
  de arranque `7775`–`7777`.
- El análisis de la base (`DOCwork/ANALISIS-v10.md`) detectó defectos de núcleo
  y periféricos: puente indirecto, `RNI`/`CCIN`, zona de protección, máscara de
  dígitos del CODEC, cinta del Ricoh, tecla `BACK` muerta y controles sin
  efecto. Algunos diagnósticos se revisaron después: el puente 5+7 resultó ser
  el modelo correcto en v0.17.0.
- Todavía no existía el banco de pruebas externo; se incorporó en `_11`.

## Hitos 1–9 — información no conservada

No se conservan los archivos ni las notas de estas entregas, así que no se
puede reconstruir su contenido exacto. El único snapshot anterior es
`DONE/CID201B [9fOKOKOK].html` (2026-10-23). La comparación con `_10` muestra
una reescritura amplia (unas 2 000 líneas añadidas y 1 800 eliminadas), pero no
permite separar qué cambió en cada hito. No se añaden detalles no verificados.
