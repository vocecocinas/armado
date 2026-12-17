# Armado VOCE

Visor 3D de módulos para el taller.

- Cada QR abre `vocecocinas.github.io/armado/#<PROYECTO>-<MÓDULO>` (ej. `#MUFYA-M8`).
- Sin módulo (`#MUFYA`) muestra la lista de módulos del proyecto.
- Los datos de cada proyecto están en su carpeta (`mufya/`), un archivo por módulo.
- P-DA (cliente DA, un solo nesting): lavadero `#DALAV-M1`…`#DALAV-M11` (`dalav/`) y rack TV `#DARTV-M1`…`#DARTV-M7` (`dartv/`). Armados desde la geometría del SKP de cada trabajo; los módulos que van contra la pared del costado se muestran girados para que se vean de frente.

## Mesadas (marmolería)

- `mesada.html#<nombre>` abre la mesada en 3D con las uniones en color (inglete, pulido, recto) y la ficha de cada pieza.
- Los datos están en `mesadas/<nombre>.json` (ej. `mesadas/onyx-black.json`); los números de pieza son los del plano de marmolería.
- Opcionales en el JSON: `espesor` (mm, por defecto 12) y `verMueble: true` para que abra mostrando los muebles (ej. `mesadas/nfe-cocina.json`).
- `colorPiedra` (ej. `"#d8cdbb"`) cambia el color de la piedra para piedras claras. AG-PC Vanitory (Taj Mahal 12 mm, con el vanitory): `mesada.html#agpc-vanitory`.
- P-HC Isla (Abu Dhabi White 12 mm: tapa de 1410 entre las patas, patas de 65 con frentín arriba, faldón de 55, sin mueble): `mesada.html#hc-isla`.

## Laqueado (cabina de laqueado)

- `laqueado.html#<PROYECTO>-<TIPO>` abre el plano de laqueado de un tipo: `DOS` (dos caras), `UNA` (una cara) o `FRANJA` (una cara + franja atrás). Un QR por tipo (ej. `#AQAF-DOS`).
- Sin tipo (`#AQAF`) muestra los tipos que tiene el proyecto (los que no tienen piezas no aparecen, ej. `#DAIANA` no tiene franja).
- Los datos están en `laqueado/<proyecto>.json` (ej. `laqueado/aqaf.json`): cada pieza con su número P del despiece, medidas, cantos que se laquean y el dibujo de cada cara (amarillo = se laquea).
- P-DC-C (DAIANA COCINA): `#DAIANA-DOS`, `#DAIANA-UNA` y `#DAIANA-FRANJA` (`laqueado/daiana.json`).
- Opcional en el JSON: `color` (ej. `"color": "REALIST BEIGE"`) se muestra bien grande arriba de cada página. P-DC-C se laquea en Realist Beige.
- Entrada a la cabina: en cada tarjeta los chicos tocan **ENTRÓ** (o **+1 ENTRÓ** si son varias iguales; **−** corrige) y queda marcado para todos, con fecha, hora y quién marcó (la primera vez el celular pregunta el nombre). Arriba: cuántas entraron de cuántas y "Ver solo las que faltan".
- `laqueado.html#<PROYECTO>-<MÓDULO>` (ej. `#AQAF-M3`) muestra las piezas laqueadas de ese módulo. El visor del módulo (QR de la etiqueta) tiene un botón amarillo "Laqueado: marcar lo que entra a la cabina" que lleva ahí.
- `laqueado.html#<PROYECTO>` muestra el avance por tipo (cuántas entraron de cada uno).
- Lo marcado se guarda en Make: escenario "VOCE - Laqueado (marcar y leer)" (webhook) y data store "VOCE Laqueado - entradas a la cabina" (una fila por tarjeta: proyecto, pieza, cant, total, fecha, quién).
- P-DYJ (cocina Dino y Joana): `#DYJ-DOS`, `#DYJ-UNA` y `#DYJ-FRANJA` (`laqueado/dyj.json`). Dos lacas: gris fósil (amarillo en el dibujo) y blanco donde no se ve (celeste); van en `"colores": {"lq": ..., "lb": ...}` del JSON. Puertas y frentes con la moldura de 3 ya pegada (una tarjeta con los P de las dos piezas); puertas de vidrio con el hueco en gris.
