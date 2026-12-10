# Diccionario de datos — `db_test_7b`

> Generado desde `backups/db_test_7b.sql`. Documento actualizado con la estructura y conteos del respaldo más reciente.

- **Tablas:** 25
- **Columnas:** 190
- **Claves foráneas:** 33
- **Filas (respaldo):** 79,811
- **Triggers:** 72
- **Vistas:** 31
- **Procedimientos:** 1

## Resumen por dominio

| Dominio | Tablas | Columnas | FK | Filas |
|---|---:|---:|---:|---:|
| Núcleo y catálogo base | 5 | 52 | 2 | 27,195 |
| Operación y pagos | 9 | 64 | 13 | 87,089 |
| Detalles y asociaciones | 9 | 63 | 18 | 20,202 |
| Catálogos de referencia | 2 | 11 | 0 | 7 |

## Núcleo y catálogo base

### `tb_categories`

- Columnas: 7 | PK: id_category | FK: 0 | Filas: 100

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_category` | `int unsigned` | NO | — | PK | — |
| `name` | `varchar(120)` | NO | — | UQ | — |
| `description` | `text` | Sí | — | — | — |
| `sup_id_category` | `int unsigned` | Sí | NULL | — | — |
| `status` | `bit(1)` | NO | b'1' | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | NO | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | — | — |

### `tb_people`

- Columnas: 12 | PK: id_people | FK: 1 | Filas: 10012

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_people` | `bigint unsigned` | NO | — | PK | — |
| `id_user` | `int` | Sí | NULL | FK UQ | tb_users.id_user |
| `courtesy_title` | `varchar(20)` | Sí | NULL | — | — |
| `given_names` | `varchar(150)` | NO | — | — | — |
| `family_names` | `varchar(150)` | Sí | NULL | — | — |
| `birth_date` | `date` | Sí | NULL | — | — |
| `gender` | `enum('Hombre','Mujer','Prefiero no decirlo')` | NO | 'Prefiero no decirlo' | — | — |
| `country_code` | `char(2)` | Sí | NULL | — | — |
| `phone` | `varchar(25)` | Sí | NULL | — | — |
| `status` | `bit(1)` | Sí | b'1' | — | — |
| `creation_date` | `datetime` | Sí | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | Sí | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | — | — |

### `tb_products`

- Columnas: 12 | PK: id_product | FK: 0 | Filas: 7000

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_product` | `int unsigned` | NO | — | PK | — |
| `sku` | `varchar(30)` | NO | — | UQ | — |
| `name` | `varchar(150)` | NO | — | — | — |
| `description` | `text` | Sí | — | — | — |
| `category` | `varchar(100)` | NO | — | — | — |
| `color` | `varchar(50)` | NO | — | — | — |
| `current_prize` | `decimal(12,2)` | NO | '0.00' | — | — |
| `current_stock` | `int unsigned` | NO | '0' | — | — |
| `provider` | `varchar(150)` | NO | — | — | — |
| `status` | `tinyint(1)` | NO | '1' | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | NO | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | — | — |

### `tb_user_addresses`

- Columnas: 12 | PK: id_user_adress | FK: 1 | Filas: 5

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_user_adress` | `bigint unsigned` | NO | — | PK | — |
| `id_user` | `int` | NO | — | FK | tb_users.id_user |
| `address_label` | `varchar(100)` | NO | — | — | — |
| `recipient_name` | `varchar(150)` | Sí | NULL | — | — |
| `recipient_phone` | `varchar(25)` | Sí | NULL | — | — |
| `delivery_instructions` | `varchar(500)` | Sí | NULL | — | — |
| `latitude` | `decimal(10,7)` | Sí | NULL | — | — |
| `longitude` | `decimal(10,7)` | Sí | NULL | — | — |
| `is_default` | `tinyint(1)` | NO | '0' | — | — |
| `status` | `bit(1)` | NO | b'1' | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | Sí | NULL | — | — |

### `tb_users`

- Columnas: 9 | PK: id_user | FK: 0 | Filas: 10012

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_user` | `int` | NO | — | PK | — |
| `email` | `varchar(100)` | NO | — | UQ | — |
| `nick` | `varchar(50)` | NO | — | UQ | — |
| `password` | `varchar(255)` | NO | — | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | Sí | NULL | — | — |
| `last_login` | `datetime` | Sí | NULL | — | — |
| `status` | `bit(1)` | NO | b'1' | — | — |
| `roles` | `varchar(50)` | Sí | 'Sin rol' | — | — |

## Operación y pagos

### `tb_orders`

- Columnas: 8 | PK: id_buyer_order | FK: 1 | Filas: 5

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_buyer_order` | `int unsigned` | NO | — | PK | — |
| `seller_ID` | `int` | NO | — | FK | tb_users.id_user |
| `subtotal` | `decimal(12,2)` | NO | '0.00' | — | — |
| `shipping_cost` | `decimal(12,2)` | NO | '0.00' | — | — |
| `fulfillment_status` | `enum('Pending','Accepted','Preparing','Sent','Delivered','Canceled','Returned')` | NO | 'Pending' | — | — |
| `status` | `bit(1)` | NO | b'1' | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | Sí | NULL | — | — |

### `tb_carts`

- Columnas: 5 | PK: id_carts | FK: 1 | Filas: 5

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_carts` | `int unsigned` | NO | — | PK | — |
| `user_ID` | `int` | NO | — | FK UQ | tb_users.id_user |
| `status` | `bit(1)` | Sí | b'1' | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | Sí | NULL | — | — |

### `tb_logs`

- Columnas: 7 | PK: id_logs | FK: 0 | Filas: 45568

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_logs` | `int` | NO | — | PK | — |
| `table_name` | `varchar(80)` | NO | — | — | — |
| `table_operation` | `enum('Create','Read','Update','Delete')` | Sí | NULL | — | — |
| `db_user` | `varchar(80)` | NO | — | — | — |
| `operation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `table_description` | `text` | NO | — | — | — |
| `operation_status` | `bit(1)` | NO | b'1' | — | — |

### `tb_order_cancellations`

- Columnas: 7 | PK: id_order_cancellation | FK: 1 | Filas: 2

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_order_cancellation` | `int` | NO | — | PK | — |
| `id_user` | `int` | NO | — | FK | tb_users.id_user |
| `reason` | `varchar(255)` | NO | — | — | — |
| `cancelled_by` | `varchar(100)` | NO | — | — | — |
| `status` | `tinyint` | NO | '1' | — | — |
| `creation_date` | `datetime` | NO | — | — | — |
| `last_update` | `datetime` | Sí | NULL | — | — |

### `tb_order_returns`

- Columnas: 6 | PK: id_return | FK: 2 | Filas: 1

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_return` | `int` | NO | — | PK | — |
| `id_buyer_order` | `int unsigned` | NO | — | FK | tb_orders.id_buyer_order |
| `id_user` | `int` | NO | — | FK | tb_users.id_user |
| `reason` | `text` | NO | — | — | — |
| `status` | `enum('requested','approved','rejected','completed')` | Sí | 'requested' | — | — |
| `created_at` | `timestamp` | Sí | CURRENT_TIMESTAMP | — | — |

### `tb_refunds`

- Columnas: 9 | PK: ID | FK: 2 | Filas: 1

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `ID` | `bigint unsigned` | NO | — | PK | — |
| `payment_ID` | `bigint unsigned` | NO | — | UQ, FK | tb_payments.id_payment |
| `return_ID` | `bigint unsigned` | NO | — | UQ, FK | tb_order_returns.id_return |
| `amount` | `decimal(12,2)` | NO | — | — | — |
| `refund_status` | `enum('Pending','Processing','Succeeded','Failed')` | NO | — | UQ | — |
| `reason` | `varchar(500)` | Sí | NULL | — | — |
| `refunded_at` | `datetime` | Sí | NULL | — | — |
| `created_at` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `updated_at` | `datetime` | Sí | NULL | — | — |

### `tb_payment_methods`

- Columnas: 8 | PK: id_payment_method | FK: 2 | Filas: 0

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_payment_method` | `int` | NO | — | PK | — |
| `id_user` | `int` | NO | — | FK | tb_users.id_user |
| `id_payment_method_type` | `int` | NO | — | FK | tbc_payment_methods_types.id_payment_method_type |
| `provider_token` | `varchar(255)` | Sí | NULL | — | — |
| `is_default` | `tinyint` | NO | '0' | — | — |
| `status` | `tinyint` | NO | '1' | — | — |
| `creation_date` | `datetime` | NO | — | — | — |
| `last_update` | `datetime` | Sí | NULL | — | — |

### `tb_payment_transactions`

- Columnas: 7 | PK: id_transaction | FK: 1 | Filas: 12

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_transaction` | `int` | NO | — | PK | — |
| `id_payment` | `int` | NO | — | FK | tb_payments.id_payment |
| `gateway_name` | `varchar(50)` | NO | — | — | — |
| `gateway_transaction_id` | `varchar(150)` | NO | — | UQ | — |
| `response_code` | `varchar(50)` | Sí | NULL | — | — |
| `raw_response` | `json` | Sí | NULL | — | — |
| `created_at` | `timestamp` | Sí | CURRENT_TIMESTAMP | — | — |

### `tb_payments`

- Columnas: 7 | PK: id_payment | FK: 2 | Filas: 10

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_payment` | `int` | NO | — | PK | — |
| `id_buyer_order` | `int unsigned` | NO | — | FK | tb_orders.id_buyer_order |
| `id_user_payment_method` | `bigint unsigned` | NO | — | FK | tbd_user_payment_methods.id_user_payment_method |
| `amount` | `decimal(10,2)` | NO | — | — | — |
| `currency` | `varchar(10)` | Sí | 'MXN' | — | — |
| `status` | `enum('pending','completed','failed','refunded')` | Sí | 'pending' | — | — |
| `paid_at` | `datetime` | Sí | NULL | — | — |

### `tb_shipments`

- Columnas: 9 | PK: id_shipment | FK: 3 | Filas: 5

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_shipment` | `int` | NO | — | PK | — |
| `id_buyer_order` | `int unsigned` | NO | — | FK | tb_orders.id_buyer_order |
| `id_carrier` | `int` | NO | ? | ? | ? |
| `id_user_adress` | `bigint unsigned` | NO | — | FK | tb_user_addresses.id_user_adress |
| `tracking_number` | `varchar(100)` | Sí | NULL | UQ | — |
| `shipping_cost` | `decimal(10,2)` | Sí | '0.00' | — | — |
| `status` | `enum('pending','shipped','in_transit','delivered','returned')` | Sí | 'pending' | — | — |
| `shipped_at` | `datetime` | Sí | NULL | — | — |
| `delivered_at` | `datetime` | Sí | NULL | — | — |

## Detalles y asociaciones

### `tbd_address_components`

- Columnas: 8 | PK: id_address_component | FK: 2 | Filas: 35

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_address_component` | `bigint unsigned` | NO | — | PK | — |
| `id_address` | `bigint unsigned` | NO | — | FK | tb_user_addresses.id_user_adress, tbd_address_components.id_address |
| `value` | `varchar(255)` | NO | — | — | — |
| `component_type` | `varchar(50)` | NO | — | — | — |
| `status` | `bit(1)` | NO | b'1' | — | — |
| `address_sup_id` | `bigint unsigned` | Sí | NULL | FK | tbd_address_components.id_address_component |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | Sí | NULL | — | — |

### `tbd_cancellation_items`

- Columnas: 8 | PK: id_cancellation_item | FK: 2 | Filas: 2

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_cancellation_item` | `int` | NO | — | PK | — |
| `id_order_cancellation` | `int` | NO | — | FK | tb_order_cancellations.id_order_cancellation |
| `id_order_item` | `int unsigned` | NO | — | FK | tbd_order_items.id_order_item |
| `quantity` | `int` | NO | — | — | — |
| `reason` | `varchar(255)` | Sí | NULL | — | — |
| `status` | `tinyint` | NO | '1' | — | — |
| `creation_date` | `datetime` | NO | — | — | — |
| `last_update` | `datetime` | Sí | NULL | — | — |

### `tbd_carts_items`

- Columnas: 5 | PK: id_cart, id_provider, id_product | FK: 2 | Filas: 22

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_cart` | `int unsigned` | NO | — | PK FK | tb_carts.id_carts |
| `id_provider` | `int` | NO | — | PK FK | tbd_products_users_providers.id_product_user_provider |
| `id_product` | `int` | NO | — | PK | — |
| `quantity` | `int unsigned` | NO | '1' | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |

### `tbd_order_items`

- Columnas: 9 | PK: id_order_item | FK: 3 | Filas: 22

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_order_item` | `int unsigned` | NO | — | PK | — |
| `id_order_seller` | `int unsigned` | NO | — | FK | tb_orders.id_buyer_order |
| `id_product` | `int` | NO | — | — | — |
| `id_provider` | `int` | NO | — | FK | tbd_products_users_providers.id_product_user_provider, tbd_products_users_providers.id_product_user_provider |
| `product_name` | `varchar(255)` | NO | — | — | — |
| `quantity` | `int unsigned` | NO | — | — | — |
| `unit_price` | `decimal(12,2)` | NO | — | — | — |
| `subtotal` | `decimal(12,2)` | Sí | — | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |

### `tbd_products_categories`

- Columnas: 5 | PK: id_product, id_category | FK: 2 | Filas: 7000

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_product` | `int unsigned` | NO | — | PK FK | tb_products.id_product |
| `id_category` | `int unsigned` | NO | — | PK FK | tb_categories.id_category |
| `status` | `bit(1)` | NO | b'1' | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | NO | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | — | — |

### `tbd_products_users_providers`

- Columnas: 7 | PK: id_product_user_provider, id_product | FK: 2 | Filas: 20

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_product_user_provider` | `int` | NO | — | PK FK | tb_users.id_user |
| `id_product` | `int unsigned` | NO | — | PK FK | tb_products.id_product |
| `type_ownership` | `enum('Owner','Reseller','Distributor')` | Sí | NULL | — | — |
| `status` | `bit(1)` | NO | b'1' | — | — |
| `avalaible_date` | `datetime` | NO | — | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | NO | — | — | — |

### `tbd_return_items`

- Columnas: 5 | PK: id_return_item | FK: 2 | Filas: 1

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_return_item` | `int` | NO | — | PK | — |
| `id_return` | `int` | NO | — | FK | tb_order_returns.id_return |
| `id_order_item` | `int unsigned` | NO | — | FK | tbd_order_items.id_order_item |
| `quantity` | `int` | NO | — | — | — |
| `refund_amount` | `decimal(10,2)` | NO | — | — | — |

### `tbd_user_payment_methods`

- Columnas: 11 | PK: id_user_payment_method | FK: 2 | Filas: 5

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_user_payment_method` | `bigint unsigned` | NO | — | PK | — |
| `id_user` | `int` | NO | — | FK | tb_users.id_user |
| `id_payment_method_type` | `int` | NO | — | FK | tbc_payment_methods_types.id_payment_method_type |
| `provider` | `varchar(60)` | NO | — | — | — |
| `provider_method_ref` | `varchar(255)` | NO | — | — | — |
| `label` | `varchar(100)` | Sí | NULL | — | — |
| `last_four` | `char(4)` | Sí | NULL | — | — |
| `is_default` | `tinyint(1)` | NO | '0' | — | — |
| `status` | `bit(1)` | NO | b'1' | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | Sí | NULL | — | — |

### `tbd_users_wishlist_products`

- Columnas: 5 | PK: id_user_wishlist_product, id_product | FK: 1 | Filas: 0

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_user_wishlist_product` | `int` | NO | — | PK FK | tb_users.id_user |
| `id_product` | `int unsigned` | NO | — | PK | — |
| `status` | `bit(1)` | NO | b'1' | — | — |
| `creation_date` | `datetime` | NO | CURRENT_TIMESTAMP | — | — |
| `last_update` | `datetime` | NO | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | — | — |

## Catálogos de referencia

### `tbc_payment_methods_types`

- Columnas: 6 | PK: id_payment_method_type | FK: 0 | Filas: 5

| Columna | Tipo SQL | Nulo | Default | Clave | Referencia |
|---|---|---|---|---|---|
| `id_payment_method_type` | `int` | NO | — | PK | — |
| `code` | `varchar(30)` | NO | — | UQ | — |
| `description` | `text` | Sí | — | — | — |
| `status` | `bit(1)` | NO | b'1' | — | — |
| `creation_date` | `datetime` | NO | — | — | — |
| `last_update` | `datetime` | NO | — | — | — |
