# 🚬 CigCounter

Contador diario de cigarrillos para el celular. Tocás un botón cada vez que fumás
y la app te muestra cómo vas hoy comparado con ayer.

**Todo se guarda en el propio teléfono.** No hay cuentas, tokens ni sincronización:
la app funciona sin internet una vez instalada.

## Cómo funciona

- **Fumé uno:** registra el cigarrillo con su hora exacta. **Deshacer** quita el último.
- **Hoy vs. ayer:** el número grande se pone verde si vas con menos cigarrillos que
  ayer a igual tiempo transcurrido, y rojo si vas con más.
- **☀️ Me desperté:** un toque registra la hora de despertar (tocalo de nuevo para
  corregirla). La comparación con ayer se mide desde que despertaste cada día, así
  que despertar a las 7 un día y a las 10 otro no distorsiona nada. Si falta la hora
  de alguno de los dos días, compara desde las 5:00 para ambos.
- **Día de 5:00 a 5:00:** un cigarrillo a las 00:15 cuenta en el día anterior.
- **Tarjetas:** meta de hoy (ayer − 1), tiempo promedio entre cigarrillos hoy y el
  promedio de los últimos 7 días.
- **Historial:** tocá un día para ver la hora de cada cigarrillo y el tiempo entre uno y otro.

## Instalar en el teléfono

Abrí la URL de la app en el navegador del celular y elegí **Agregar a pantalla de
inicio**. Desde ahí se abre como una app más.

> La app se entrega desde GitHub Pages, pero solo para descargarla/actualizarla: tus
> datos nunca salen del teléfono.

## Cuidado con los datos

Como los registros viven solo en el teléfono, **se pierden si borrás los datos del
navegador o desinstalás la app**. En ⚙️ → **Guardar una copia de mis datos** se genera
un archivo `cigcounter-AAAA-MM-DD.json` (cigarrillos y horas de despertar) que podés
mandarte por mail o guardar en Archivos/Drive.

## Archivos de datos históricos

`data/cigarettes.csv` (y `data/wakeups.csv`, si existe) son los registros que se
sincronizaron con GitHub **antes** de dejar la sincronización. Ya no se actualizan,
pero quedan como respaldo de ese período.
