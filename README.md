# Costeo ABC en una planta de chocolates

Comparación entre el costeo por horas de mano de obra y el costeo basado en actividades (ABC), por producto y por
cliente. La empresa es ficticia y los datos son simulados.

La planta tiene diez productos, dieciséis clientes y USD 2.5 millones de gastos de fábrica. Con el método actual todos
los productos y clientes salen rentables. Con ABC, tres productos y un cliente pierden dinero.

![Resumen](outputs/powerbi/01_resumen.jpg)

## Productos

| Producto | Margen actual | Margen ABC |
|---|---:|---:|
| Tableta 70 %, 80 g | 34 % | 41 % |
| Tableta de leche, 80 g | 28 % | 36 % |
| Cobertura 70 % a granel | 24 % | 26 % |
| Nibs cubiertos, 150 g | 28 % | 24 % |
| Tableta con aguaymanto, 80 g | 31 % | 24 % |
| Cobertura de leche a granel | 21 % | 23 % |
| Cacao en polvo, saco de 25 kg | 21 % | 22 % |
| Bombones surtidos, caja de 12 | 34 % | -6 % |
| Tableta marca blanca | 10 % | -10 % |
| Caja navideña surtida | 21 % | -12 % |

Los bombones se producen en lotes de 110 kg y cada lote exige cambios de formato, limpieza y análisis. Ese costo
queda repartido entre todos los productos cuando se asigna por horas de mano de obra.

## Clientes

La cadena de supermercados A pasa de USD 178K de utilidad a una pérdida de USD 17K. Compra la marca blanca y cada
pedido se entrega en seis locales. Los siete clientes más rentables generan el 88 % de la utilidad.

![Clientes](outputs/powerbi/03_clientes.jpg)

## Escenarios

| Medida | Impacto anual |
|---|---:|
| Duplicar el lote de bombones, caja navideña, marca blanca y aguaymanto | USD 240K |
| 30 % menos pedidos y entregas en supermercados y tiendas | USD 172K |
| Subir 12 % el precio de la marca blanca | USD 90K |

Las dos primeras liberan capacidad. Son ahorro solo si esa capacidad se reduce o se usa para vender más.

El supuesto más débil es la encuesta de tiempos. Si las actividades de lote pesaran 25 % menos, los bombones ganarían
7 % y la caja navideña quedaría en equilibrio; la marca blanca seguiría perdiendo. Antes de decidir habría que medir
los cambios de formato en planta.

## Archivos

- `powerbi/`: tablero (`.pbix` y `.pbip`). Si no encuentra los datos, cambia el parámetro `RutaDatos`.
- `excel/`: modelo con fórmulas.
- `sql/` y `src/`: el costeo en SQLite y en Python, que dan el mismo resultado.
- `notebooks/`: datos, costeo y clientes.

```bash
pip install -r requirements.txt
python src/run_all.py
python -m pytest
```

Christian Vila Ramos · [LinkedIn](https://www.linkedin.com/in/christianvilaramos/)
