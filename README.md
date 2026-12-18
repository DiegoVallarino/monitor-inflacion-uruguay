[README.md](https://github.com/user-attachments/files/36567702/README.md)
# Monitor de inflación y dólar — Uruguay

Simulador interactivo que proyecta la inflación de Uruguay para los próximos 12 meses según la trayectoria del tipo de cambio que elija el usuario. Separa la inflación que trae el dólar de la que no.

**Ver la página:** `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`

## Qué hace

- **Simulador de escenarios.** Elegís cuánto sube el dólar cada mes, con escenarios armados (estable, suba gradual, apreciación, salto de 5% o shock tipo 2002) o cargando los valores a mano. La página proyecta la inflación mensual y a 12 meses frente al rango meta del BCU (3%–6%), y separa cada mes en tres partes: inflación no cambiaria, aporte del dólar y un extra no lineal cuando la devaluación supera el umbral de crisis.
- **Red de precios con y sin el dólar.** Muestra la red de correlaciones entre 40 grupos del IPC y cómo se desarma el bloque de bienes expuestos cuando se resta el tipo de cambio.
- **Bienes expuestos.** Cuánto sube, solo por el dólar, cada uno de los 13 grupos del IPC más sensibles al tipo de cambio.
- **Lectura del dato del mes.** Cuando el INE publica el IPC, se cargan el dato y las subas del dólar, y la página separa cuánto fue dólar y cuánto fue presión no cambiaria.

## En qué se basa

La herramienta aplica los resultados de:

> Vallarino, D. (2027). Exchange Rates and the Comovement of Consumer Prices: Imported Durables, Large Devaluations and Inflation Monitoring in Uruguay, 1997–2026. *Economic Modelling*, en prensa.
> Datos y código de replicación: https://doi.org/10.17632/ds46tcjtgr.1

Principales hallazgos que usa el simulador:

- Buena parte de los vínculos de la red de precios del IPC uruguayo refleja una exposición común al dólar y no contagio entre precios.
- El traspaso se concentra en 13 grupos (autos, motos, electrodomésticos, computadoras, celulares, televisores, repuestos, juguetes, paquetes turísticos, entre otros) que pesan cerca de 7% de la canasta.
- En tiempos normales, cada 1% de suba del dólar agrega unos 0,09 puntos al IPC en tres meses, y unos 0,77 puntos a los bienes expuestos.
- En grandes devaluaciones el traspaso es no lineal: por encima de 6,3% mensual (estimado con datos de 1997–2010), cada punto adicional se traslada unas cuatro veces más.

## Método

- **Aporte del dólar:** para cada uno de los 79 grupos del IPC se estimó por MCO la respuesta de su inflación a la suba del dólar del mes y de los dos meses anteriores (febrero 2011 – abril 2026). Los grupos se agregan con los ponderadores de la canasta base octubre 2022, que cubren el 92% del IPC.
- **Umbral de crisis:** regresión con umbral (Hansen, 2000) sobre 1997–2010: umbral de 6,3% mensual, coeficiente extra de 0,22, sup-F = 70,7, p = 0,001.
- **Inflación no cambiaria:** ritmo de base elegido por el usuario más una estacionalidad mensual estimada con 2021–2026.
- **Inflación a 12 meses:** se encadena desde el dato oficial de noviembre de 2026 (5,04%).
- **Banda de incertidumbre:** indicativa, supone shocks mensuales independientes con desvío de 0,36 puntos.

## Limitaciones

Es una proyección condicional al escenario elegido, no un pronóstico del dólar ni de la inflación. Mide asociaciones promedio, no el traspaso estructural, y supone que los próximos meses se comportan como 2011–2026. El ritmo de inflación no cambiaria es un supuesto del usuario.

## Cómo actualizarla

Todo está en un solo archivo, `index.html`, sin dependencias que instalar. Para agregar nuevos datos del IPC, editá en el script las líneas que empiezan con:

- `const HM=` — inflación mensual de los últimos 12 meses (%).
- `const H12=` — inflación a 12 meses de esos mismos meses (%).
- `const HL=` y `const PL=` — etiquetas de los meses observados y proyectados.

Después actualizá en el HTML los textos que mencionan el último dato (por ejemplo, "5,04%" y "nov-2026").

## Fuentes de datos

- Instituto Nacional de Estadística (INE): índice de precios del consumo, base octubre 2022, ponderadores y comunicados mensuales de 2026.
- Banco Central del Uruguay (BCU) e INE: tipo de cambio.
- Ministerio de Ganadería, Agricultura y Pesca (MGAP): tipo de cambio interbancario 1997–2001.

## Autor

Diego Vallarino. Las opiniones expresadas son personales y no reflejan necesariamente las del Banco Interamericano de Desarrollo, su Directorio ni los países que representa.
