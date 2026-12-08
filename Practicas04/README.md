# Práctica 04: Diseño y documentación de una base de datos E-Commerce

## Documentación publicada

Todo el material se generó/actualizó a partir del respaldo **[`backups/practica04jeje.sql`](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/backups/practica04jeje.sql)** del esquema `db_test_7b`.

| Recurso | Descripción | Enlace |
|---|---|---|
| **Modelo EER interactivo** | Modelo relacional con 25 tablas, atributos, PK/FK/UQ, relaciones y búsqueda. Cada tabla muestra sus totales. | [Abrir modelo interactivo](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/modelo_eer_diccionario_final2.html) |
| **Diccionario de datos completo (HTML)** | Las 190 columnas, tipos, nulidad, defaults, claves, referencias y filas de cada tabla. | [Ver diccionario HTML](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/diccionario_final.html) |
| **Diccionario de datos (Markdown)** | Misma información en formato Markdown. | [Ver diccionario MD](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/diccionario_final.md) |
| **Mapa relacional** | Vista estática de las 25 tablas y sus relaciones. | [Ver SVG](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/assets/mapa_relacional_final.svg) |
| **Portada** | Índice de la práctica. | [Abrir portada](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/index.html) |

> Para ver **los totales de cada tabla** de forma rápida, abre el [diccionario HTML](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/diccionario_final.html): trae resumen por dominio y el detalle de cada tabla con "Filas en respaldo".

### Mapa relacional

<img src="docs/assets/mapa_relacional_final.svg" alt="Mapa relacional de db_test_7b con 25 tablas agrupadas en núcleo, operación, detalles y catálogos" width="100%">

> Para explorar relaciones, atributos, filtros y totales por tabla, abre el [modelo interactivo](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/modelo_eer_diccionario_final2.html).

## Alcance del respaldo `practica04jeje.sql`

| Concepto | Cantidad |
|---|---:|
| Tablas | 25 |
| Columnas | 190 |
| Claves foráneas declaradas | 33 |
| Filas en el respaldo (INSERTs) | 134,493 |
| Triggers | 72 |
| Vistas | 31 |
| Procedimientos almacenados | 1 |

Los conteos describen el contenido del archivo SQL; no representan una consulta en vivo a un servidor.

## Vista rápida del diccionario

| Dominio | Tablas | Columnas | Relaciones FK | Filas |
|---|---:|---:|---:|---:|
| Núcleo y catálogo base | 5 | 52 | 2 | 27,195 |
| Operación y pagos | 9 | 64 | 13 | 87,089 |
| Detalles y asociaciones | 9 | 63 | 18 | 20,202 |
| Catálogos de referencia | 2 | 11 | 0 | 7 |

| Tabla | Dominio | Columnas | PK | FK | Filas |
|---|---|---:|---|---:|---:|
| `tb_buyer_orders` | Operación | 8 | `id_buyer_order` | 1 | 15 |
| `tb_carts` | Operación | 5 | `id_carts` | 1 | 8 |
| `tb_categories` | Núcleo | 7 | `id_category` | 0 | 100 |
| `tb_logs` | Operación | 7 | `id_logs` | 0 | 86,977 |
| `tb_order_cancellations` | Operación | 7 | `id_order_cancellation` | 1 | 6 |
| `tb_order_returns` | Operación | 6 | `id_return` | 2 | 3 |
| `tb_payment_methods` | Operación | 8 | `id_payment_method` | 2 | 5 |
| `tb_payment_transactions` | Operación | 7 | `id_transaction` | 1 | 30 |
| `tb_payments` | Operación | 7 | `id_payment` | 2 | 30 |
| `tb_people` | Núcleo | 12 | `id_people` | 1 | 10,015 |
| `tb_products` | Núcleo | 12 | `id_product` | 0 | 7,050 |
| `tb_shipments` | Operación | 9 | `id_shipment` | 3 | 15 |
| `tb_user_addresses` | Núcleo | 12 | `id_user_adress` | 1 | 15 |
| `tb_users` | Núcleo | 9 | `id_user` | 0 | 10,015 |
| `tbc_payment_methods_types` | Catálogos | 6 | `id_payment_method_type` | 0 | 5 |
| `tbc_shipping_carriers` | Catálogos | 5 | `id_carrier` | 0 | 2 |
| `tbd_address_components` | Detalles | 8 | `id_address_component` | 2 | 40 |
| `tbd_cancellation_items` | Detalles | 8 | `id_cancellation_item` | 2 | 6 |
| `tbd_carts_items` | Detalles | 5 | `id_cart` · `id_provider` · `id_product` | 2 | 31 |
| `tbd_order_items` | Detalles | 9 | `id_order_item` | 3 | 0 |
| `tbd_products_categories` | Detalles | 5 | `id_product` · `id_category` | 2 | 13,102 |
| `tbd_products_users_providers` | Detalles | 7 | `id_product_user_provider` · `id_product` | 2 | 7,000 |
| `tbd_return_items` | Detalles | 5 | `id_return_item` | 2 | 3 |
| `tbd_user_payment_methods` | Detalles | 11 | `id_user_payment_method` | 2 | 15 |
| `tbd_users_wishlist_products` | Detalles | 5 | `id_user_wishlist_product` · `id_product` | 1 | 5 |

Para el detalle de cada columna (tipo SQL, nulidad, valor predeterminado, clave y referencia), abre el [diccionario completo](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/diccionario_final.html).

## Descripción general

Esta práctica documenta una base de datos relacional para un sistema de comercio electrónico. El esquema `db_test_7b` organiza cuentas y personas, catálogo de productos y categorías, carritos y órdenes, pagos, envíos, devoluciones/cancelaciones y registros de auditoría.

- Diseño y lectura de entidades y relaciones para el dominio E-Commerce.
- Identificación de claves primarias, claves foráneas, restricciones y tablas de asociación.
- Documentación de los 72 triggers de auditoría, 31 vistas y 1 procedimiento almacenado.
- Consultas SQL para inspeccionar objetos de la base y datos disponibles.
- Preparación de datos de ejemplo para productos y categorías.

## Cambios realizados (actualización con practica04jeje.sql)

- Se tomó como fuente el respaldo más reciente: `backups/practica04jeje.sql`.
- Se regeneró `docs/diccionario_final.html` y `docs/diccionario_final.md` con la estructura y conteos reales del respaldo.
- Se actualizó `docs/index.html` (portada) con textos limpios y conteos correctos.
- Se actualizaron los modelos interactivos (`docs/modelo_eer_diccionario_final2.html` y `docs/archify/modelo_eer_final2.html`) con los datos del respaldo nuevo.
- Se unificó el estilo visual en paleta café/verde (más armoniosa y legible).
- Se agregó/actualizó este `README.md` con la vista rápida y los totales por tabla.

## Recursos anteriores / históricos

| Recurso | Descripción | Enlace |
|---|---|---|
| Modelo final4 | Modelo interactivo de una versión anterior del esquema. | [Abrir final4](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/archify/final4_model.html) |
| Modelo final3 | Versión previa del modelo. | [Abrir final3](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/archify/final3_model.html) |
| Página final (histórica) | Versión interactiva anterior. | [Abrir page_final](https://github.com/gJhony/PRACTICAS_240080_CORRECCION/blob/Practica04/Practicas04/docs/page_final.html) |

## Estructura del proyecto

```text
Practicas04/
├── README.md
├── backups/
│   └── practica04jeje.sql             # Respaldo fuente (más reciente)
├── docs/
│   ├── index.html                     # Portada
│   ├── diccionario_final.html         # Diccionario (HTML)
│   ├── diccionario_final.md           # Diccionario (Markdown)
│   ├── modelo_eer_diccionario_final2.html  # Modelo EER interactivo
│   ├── page_final.html                # Página interactiva (histórica)
│   ├── archify/                       # Modelos archify
│   └── assets/
│       └── mapa_relacional_final.svg # Mapa relacional
├── queries/
│   └── consultas_verificaciones.sql
├── scripts/
└── seeders/
```

## Nota

Los conteos de filas corresponden al contenido del respaldo `.sql`, no a una consulta en vivo al servidor MySQL.