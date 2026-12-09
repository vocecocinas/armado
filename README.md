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

## Laqueado (cabina de laqueado)

- `laqueado.html#<PROYECTO>-<TIPO>` abre el plano de laqueado de un tipo: `DOS` (dos caras), `UNA` (una cara) o `FRANJA` (una cara + franja atrás). Un QR por tipo (ej. `#AQAF-DOS`).
- Sin tipo (`#AQAF`) muestra los tipos que tiene el proyecto (los que no tienen piezas no aparecen, ej. `#DAIANA` no tiene franja).
- Los datos están en `laqueado/<proyecto>.json` (ej. `laqueado/aqaf.json`): cada pieza con su número P del despiece, medidas, cantos que se laquean y el dibujo de cada cara (amarillo = se laquea).
- P-DC-C (DAIANA COCINA): `#DAIANA-DOS`, `#DAIANA-UNA` y `#DAIANA-FRANJA` (`laqueado/daiana.json`).
- Opcional en el JSON: `color` (ej. `"color": "REALIST BEIGE"`) se muestra bien grande arriba de cada página. P-DC-C se laquea en Realist Beige.
