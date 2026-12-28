# Bas Brands: modelo financiero Juan Bas retail

Modelo en Google Sheets: [Bas Brands retail](https://docs.google.com/spreadsheets/d/1M0xy3x-ibfzV5vDfABJ3DBB1CVfEmKoxfIWgDkjMc8o/edit)

Bas Brands SpA (GBT group + Juan Bas) importa aderezos Juan Bas (mayonesa, ketchup, mostaza) desde la planta Aliex en Lima y los vende directo en Walmart Chile (Líder Hiper y Líder Express) desde abril 2027. Este modelo reemplaza el esquema anterior de licencia a Macan (royalty + fee de marketing).

Horizonte: mensual, noviembre 2026 a marzo 2028 (17 meses). Locale es_CL.

## Hojas

| Hoja | Qué contiene |
|---|---|
| Portada | Índice, convenciones de color y definiciones |
| Parámetros | Todos los supuestos escalares editables (rangos con nombre `p_*` y tarifas Globalship `g_*`) |
| Productos | 21 SKU Aliex: FOB, unidades por caja, capacidad de contenedor, cajas por pallet, PVP, switch Activo y surtido por cadena, mix calculado |
| Supuestos mensuales | Salas activas por cadena, ajuste manual de contenedores (+/−), estacionalidad, degustaciones, marketing digital, fijo Rodrigo Mena, aportes |
| Cadena de valor | FOB → costo en plaza → PVP → precio lista Walmart → acuerdos desagregados → precio neto → margen, por SKU |
| Contenedor | Contenedor 20' mix según el mix de compra; control de cubicaje |
| Demanda | Cálculo automático de contenedores que llegan; por SKU y mes: sell-out, llenado de cañería, sell-in, llegadas, stock, ventas, costo, cajas y pallets |
| Logística | Costo Globalship por ítem de cobro (driver × tarifa UF × UF) |
| EERR | Ventas netas, margen por sabor y formato, gastos por área, EBITDA, factoring, impuesto, resultado neto |
| Flujo de caja | Cobranza/factoring, pagos Aliex (anticipo y saldo), internación, IVA, F29, honorarios líquidos |
| Resumen | KPIs, controles del modelo y gráfico mensual |

## Estructura de las tablas

- Cada bloque tiene su total en la fila de título (arriba) y el detalle debajo. En tablas con encabezado de columnas (Productos, Cadena de valor, Contenedor) el total está en la primera fila bajo el encabezado, congelada.
- Los totales suman filas de la misma hoja. Las filas de detalle pueden traer datos de otras hojas.
- Controles en Resumen (mix, cubicaje, quiebres de stock, cuadratura EERR, caja) deben mostrar "OK".

## Lógica principal

- **Costo en plaza** = FOB USD × factor sobre FOB × tipo de cambio.
- **Precio lista Walmart** = PVP bruto / (1 + IVA) × (1 − margen frontal retail).
- **Ventas netas** = precio lista − acuerdos comerciales (rappel, no devolución, merma, centralización, B2B, descuento).
- **Sell-out** = salas activas × rotación (unid/sala/semana) × semanas por mes × estacionalidad × mix del SKU en la cadena.
- **Llenado de cañería** = salas nuevas × rotación × (semanas de stock en sala + semanas en CD).
- **Sell-in** (lo que se factura) = sell-out + cañería.
- **Contenedores que llegan** (automático, hoja Demanda): stock objetivo al cierre = sell-in del mes siguiente × cobertura (`p_Cobertura`, 0,75 meses). Si el stock inicial no alcanza para el sell-in del mes más el stock objetivo, se piden los contenedores necesarios (redondeo hacia arriba). La fila de ajuste manual en Supuestos mensuales suma o resta contenedores. Los pagos a Aliex se fechan según la llegada: anticipo = llegada − producción − tránsito; saldo contra BL = llegada − tránsito.
- **Mix de compra del contenedor** = participación de cada SKU en el sell-in total del período, para no acumular stock de SKU que una cadena no vende.
- **EBITDA** = margen bruto − gastos operacionales (administración y finanzas, comercial, logística, marketing). El factoring y el impuesto van bajo el EBITDA.
- **Fees GBT y Juan Bas**: % de la venta neta; solo se devengan si el EBITDA del mes queda sobre el mínimo (5% de la venta). Lo no pagado se difiere.
- **Honorarios** (Juan Bas, Rodrigo Mena): gasto bruto en el EERR; en el flujo se paga el líquido y la retención va al F29 del mes siguiente. Si el fijo de Rodrigo es líquido, se calcula el bruto (gross-up).
- **GBT y Globalship**: factura afecta; el flujo paga neto + IVA y el IVA entra como crédito fiscal.
- **Factoring**: costo = factura con IVA × % factorizado × tasa mensual × meses de plazo Walmart.
- **Impuesto a la renta**: devengado sobre el resultado acumulado (absorbe pérdidas iniciales); PPM mensual en el F29.

## Pendientes de confirmar

- PVP de pote, DPK 380 y DPK 850 (hoy provisorios, calculados para ≈30% de margen).
- Capacidad real de cajas DPK 380/850 por contenedor (Aliex).
- Cajas por pallet por formato (estimadas).
- Cobertura de stock objetivo (0,75 meses). Con 0,5 hay quiebre en julio 2027; con 1,0 la caja mínima baja a ≈$1,8M.
- Rotaciones por cadena y rampa de salas (validar con Rodrigo Mena).
- Montos de contabilidad, software, marketing y % de fees.

## Resultados con los supuestos actuales

- Ventas netas del período: $360,4M; margen bruto 30,9%.
- EBITDA del período: $2,6M (0,7%).
- 10 contenedores; caja mínima $14,8M en julio 2027 (uso máximo de caja ≈$85M de los $100M iniciales); caja final marzo 2028 ≈$27,0M.

## Nota sobre el horizonte

A Aliex se le paga antes de la llegada (anticipo = llegada − producción − tránsito; saldo = llegada − tránsito). Para no subestimar los pagos de feb y mar 2028, el Flujo de caja asume que después de marzo 2028 siguen llegando contenedores al mismo ritmo del último mes (`Demanda!U15`), y registra sus anticipos y saldos dentro del horizonte.

---

# Bas Brands retail: squeeze y ajíes

Segundo modelo en Google Sheets: [Bas Brands retail: squeeze y ajíes](https://docs.google.com/spreadsheets/d/1W-z3_RIkc3PtCWfezBcw81FMP2-2_6cQvKEYk0PJRdU/edit). Es una copia reducida del modelo de arriba, que sigue sin cambios. Horizonte: noviembre 2026 a marzo 2029 (29 meses).

## Productos

| Producto | Origen | Categoría de acuerdos |
|---|---|---|
| Mostaza Juan Bas squeeze 370 g | Importado, Aliex | Mostaza |
| Mayonesa "Original" Juan Bas squeeze 340 g | Importado, Aliex | Mayonesa |
| Ají tradicional Juan Bas squeeze | Maquila en Chile | Ajíes |
| Ají jalapeño Juan Bas squeeze | Maquila en Chile | Ajíes |

## Diferencias con el modelo original

- **Acuerdos comerciales** (antes "Retail Walmart"): margen frontal y acuerdos por categoría. Los rangos `p_MgFrontal`, `p_Rappel`, `p_Merma`, etc. tienen 3 columnas y se leen con `INDEX(p_X;MATCH(categoría;p_Categorias;0))`.
- **Rotación**: mostaza y mayonesa se calculan en Parámetros como rotación total de la línea (20 unid/sala/semana en Líder Hiper) por la parte de cada producto (15% y 60%). Los ajíes salen de Mercado ajíes, que usa la misma rotación total. Ya no hay tablas de mix por formato.
- **Escenario de venta** (`p_Escenario`, en Parámetros): "Modelo" usa 80 salas y la rotación anterior; "Fernando" usa 800 mostazas, 500 mayonesas y 600 ajíes al mes como total de 50 salas. El Resumen muestra el escenario activo (hoy: Fernando).
- **Maquila de ajíes**: la compra mensual cubre el sell-in más la cobertura (`p_CoberturaAji`), en cajas completas y respetando el pedido mínimo. No pasa por contenedores, FOB ni tipo de cambio.
- **Crédito de la planta** (`p_CreditoAji`, 30 días, un valor por ají): desfasa el pago en el Flujo de caja. Si los días no son múltiplo de 30, el pago se reparte entre dos meses. No cambia el EBITDA. El IVA de la compra es crédito fiscal en el mes de la factura.
- **Costo de los ajíes**: mientras no haya cotización se usa el máximo que permite el PVP con el margen objetivo (36%). Al escribir el costo cotizado, este lo reemplaza.
- **Parámetros por ají**: crédito, inicio de ventas, cobertura, costo, flete, margen y pedido mínimo tienen una columna para cada ají.
- **Mercado ajíes**: estimación de la rotación y precios de referencia, con fuentes.
- **Gasto de Rodrigo Mena**: va en los 29 meses. En el EERR del modelo original esa fila solo tiene fórmulas hasta febrero 2027; sin ese gasto el EBITDA sería $9,0M.
- Salen Competencia, Sensibilidad Aliex y Hoja 2.

## Resultados con los supuestos actuales

Escenario Modelo:

- Ventas netas $333,3M; margen bruto 29,5%; EBITDA -$6,6M (-2,0%), con el gasto de Rodrigo Mena en todo el período.
- 6 contenedores, cada uno cubre unos 4,4 meses de venta. Caja mínima $29,7M en abril 2028; caja final $46,4M (plazo de pago Walmart: 1,5 meses).

Escenario Fernando: ventas netas $90,0M; EBITDA -$56,6M; 2 contenedores, cada uno cubre unos 17 meses de venta; caja final $6,5M.

## Pendientes de confirmar

- Ajíes: gramaje, PVP, unidades por caja y por pallet, costo, flete, pedido mínimo, acuerdos y rotación (estimada, no medida).
