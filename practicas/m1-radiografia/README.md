# Radiografía: previsión de la demanda y distribución de stock en Zara (Inditex)

**Grupo:** Luis Vasquez, Sergio Serrano, Èric Cedran

---

## 1. Problema

- **Organización:** Inditex, grupo textil gallego cuya marca principal es Zara. Su modelo es la "moda rápida": series cortas, poco inventario y colecciones que cambian muy a menudo.
- **Decisión que quiere resolver con datos:** cuántas unidades de cada prenda y de cada talla mandar a cada tienda en cada envío desde sus almacenes centrales en España [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).
- **Qué pasaba antes:**
  - Cada semana, los encargados de tienda recibían "la oferta", una lista de prendas disponibles en el almacén que no indicaba cuántas unidades quedaban [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).
  - Cada encargado pedía por talla según su intuición, y un equipo del almacén recortaba los pedidos cuando no había stock suficiente [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).
  - Como el sueldo de los encargados dependía de las ventas de su tienda, tendían a pedir de más [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).

En una empresa que vive de tener poco stock, esto es un problema: unas tiendas se quedan sin la talla que busca el cliente mientras en otras la ropa se acumula hasta las rebajas.

## 2. Datos

| Dato | Fuente | Familia |
|---|---|---|
| Ventas por prenda, talla y tienda | Cajas (TPV) de cada tienda [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) | Estructurado |
| Inventario en almacén y en cada tienda | Sistemas de stock y lecturas RFID [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf)[[2]](https://www.modaes.com/empresa/inditex-se-actualiza-e-implanta-un-sistema-de-identificacion-de-prendas-por-radiofrecuencia-en-sus-tiendas) | Estructurado |
| Pedidos de los encargados | Peticiones de cada tienda [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) | Estructurado |
| Lecturas RFID de cada prenda | Etiqueta antirrobo con chip RFID [[4]](https://www.cio.com/article/2079746/tyco-en-el-inventario-inteligente-del-inditex.html) | Semiestructurado (etiqueta, lector, hora) |
| Pedidos online | Web y app (hipótesis nuestra) | Estructurado y semiestructurado |

**Las V que más pesan:**

| V | Peso | Justificación |
|---|---|---|
| Volumen | Alto | Cada semana se resolvían unos 15.000 modelos de optimización para repartir unos 6 millones de prendas valoradas en más de 120 M€ [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). |
| Velocidad | Alta | Cada tienda recibe envíos dos veces por semana y las cantidades se calculan a diario, en pocas horas [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). El RFID da el stock de cada tienda al momento [[2]](https://www.modaes.com/empresa/inditex-se-actualiza-e-implanta-un-sistema-de-identificacion-de-prendas-por-radiofrecuencia-en-sus-tiendas). |
| Variedad | Media | Casi todo son tablas de ventas y stock; las lecturas RFID añaden eventos semiestructurados. |
| Veracidad | Alta | Los pedidos de los encargados venían inflados, por eso el modelo los combina con el historial real de ventas [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). |
| Valor | Alto | Ver sección 5. |

## 3. Tecnología

| Capa | Qué hay en este caso |
|---|---|
| Fuentes | TPV de las tiendas, lectores RFID en tiendas y centros logísticos [[2]](https://www.modaes.com/empresa/inditex-se-actualiza-e-implanta-un-sistema-de-identificacion-de-prendas-por-radiofrecuencia-en-sus-tiendas) |
| Ingesta | Consultas al sistema central de Inditex (IBM AS/400) [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). Hoy sería razonable un streaming de eventos (p. ej. Kafka) para las lecturas RFID (hipótesis nuestra). |
| Almacenamiento | Base de datos SQL Server [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) |
| Procesamiento | Modelo de previsión de demanda y modelo de optimización con AMPL y CPLEX, en dos servidores dedicados en A Coruña [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) |
| Análisis | Aplicación con la que unos 60 empleados del almacén revisan, simulan y pueden modificar los envíos propuestos [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) |

El RFID llegó en 2014 a todos los centros logísticos de Zara y a más de 700 tiendas, con el objetivo de cubrir todas las tiendas Zara en 2016 [[2]](https://www.modaes.com/empresa/inditex-se-actualiza-e-implanta-un-sistema-de-identificacion-de-prendas-por-radiofrecuencia-en-sus-tiendas).

## 4. Análisis

- **Descriptivo:** cuadros de mando de ventas, stock y roturas de stock por tienda.
- **Predictivo:** estima cuánto venderá cada talla de cada prenda en cada tienda a partir de las ventas pasadas y los pedidos [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).
- **Prescriptivo:** decide cuántas unidades enviar a cada tienda para maximizar las ventas de toda la red [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).

El valor se crea en el peldaño de la **decisión**. Si en una tienda se agota la talla M de un pantalón, la prenda se retira de la vista aunque queden S y L [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). El modelo lo tiene en cuenta y prioriza completar tallas donde se van a vender.

## 5. Valor

- **Para Inditex:** el nuevo proceso aumentó las ventas entre un 3 % y un 4 %, unos 233 M$ de ingresos adicionales en 2007, con un proyecto que costó menos de 250.000 $ [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). Con el RFID, Inditex llegó a vender más con menos stock [[3]](https://www.modaes.com/empresa/inditex-vende-mas-con-menos-reduce-su-stock-por-segundo-trimestre-consecutivo).
- **Para los clientes:** encuentran su talla con más frecuencia.
- **Para los empleados:** el equipo del almacén pasó de introducir datos a mano a revisar excepciones [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf), y el RFID ahorra tiempo en la trastienda [[6]](https://www.modaes.com/empresa/2016-el-ano-en-que-inditex-se-volvio-techie.html).
- **Medición:** con un experimento controlado: prendas repartidas con el modelo frente a prendas "gemelas" repartidas a la manera antigua [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).

## 6. Riesgos

**Datos personales.** El núcleo del sistema usa ventas y stock agregados por prenda y tienda, que no identifican a nadie. El chip RFID va en la etiqueta antirrobo, que se quita en caja [[4]](https://www.cio.com/article/2079746/tyco-en-el-inventario-inteligente-del-inditex.html), así que no permite seguir a un cliente por la prenda que lleva. Sí hay datos personales en la venta online: aunque se sustituya el nombre por un código, siguen siendo datos seudonimizados, no anónimos. El historial de compras puede incluso revelar categorías especiales, como un embarazo por la compra de ropa premamá.

| Principio del RGPD | Por qué importa aquí |
|---|---|
| Minimización | Para prever ventas no hace falta saber quién compra |
| Limitación de la finalidad | Los datos de un pedido online son para entregarlo, no para perfilar al cliente |
| Integridad y confidencialidad | Una brecha en los datos de clientes online afectaría a millones de personas |

**Sesgos.** El modelo aprende de las ventas pasadas: si una tienda nunca tuvo tallas grandes, no las vendió, y el modelo seguirá sin mandarlas. Así se perjudica a clientes que ya lo tienen difícil para encontrar ropa.

**Errores.** Un fallo provoca roturas de stock o exceso de ropa, rebajas y desperdicio. Por eso una persona del almacén revisa la propuesta y puede cambiarla [[1]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). Como el sistema decide sobre prendas y no sobre personas, no sería de alto riesgo según el Reglamento europeo de IA.

## Nuestra opinión

Nos parece un buen uso del Big Data: genera mucho valor sin necesitar datos personales, y la decisión final sigue en manos de personas. Añadiríamos una revisión periódica de qué tallas recibe cada tienda, para evitar que el modelo deje sin tallas grandes a algunos barrios, y datos del tiempo para afinar la previsión, como sugieren los propios autores. A una empresa con muchas tiendas y stock limitado le recomendaríamos empezar como Zara: con una prueba controlada en parte de la red.

## Fuentes

1. Caro, F., Gallien, J. et al. (2010). *Zara Uses Operations Research to Reengineer Its Global Distribution Process*. Interfaces, 40(1), 71-84. (En inglés.) https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf
2. Modaes. *Inditex se actualiza e implanta un sistema de identificación de prendas por radiofrecuencia en sus tiendas*. https://www.modaes.com/empresa/inditex-se-actualiza-e-implanta-un-sistema-de-identificacion-de-prendas-por-radiofrecuencia-en-sus-tiendas
3. Modaes. *Inditex vende más con menos: reduce su stock por segundo trimestre consecutivo*. https://www.modaes.com/empresa/inditex-vende-mas-con-menos-reduce-su-stock-por-segundo-trimestre-consecutivo
4. CIO España. *Tyco, en el inventario inteligente de Inditex*. https://www.cio.com/article/2079746/tyco-en-el-inventario-inteligente-del-inditex.html
5. Modaes. *2016, el año en que Inditex se volvió 'techie'*. https://www.modaes.com/empresa/2016-el-ano-en-que-inditex-se-volvio-techie.html
