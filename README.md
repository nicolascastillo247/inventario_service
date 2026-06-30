# Microservicio Inventario (inventario_service)

Microservicio del sistema **EcoMarket SPA** encargado de la gestion de inventario. Controla el stock de productos por bodega, valida la existencia de productos contra el microservicio de Catalogo, descuenta stock y genera alertas de stock minimo.

## Tecnologias

- Java 25
- Spring Boot 4.1.0
- Spring Data JPA
- MySQL (produccion) / H2 (pruebas)
- Lombok
- Maven

## Puerto

```
9093
```

## Estructura del paquete

`com.example.inventario_service`

## Modelo de datos

### Entidad: Inventario (tabla `inventario`)

| Campo | Tipo | Descripcion |
|---|---|---|
| idInventario | Long | Identificador, autogenerado |
| idProducto | Long | Referencia al producto en Catalogo, debe ser valido (obligatorio) |
| idBodega | Long | Referencia a la bodega |
| nombre | String | Nombre del producto (se completa desde Catalogo) |
| stockDisponible | Integer | Stock actual, no puede ser negativo (obligatorio) |
| stockMinimo | Integer | Stock minimo de alerta, no puede ser negativo (obligatorio) |
| fechaActualizacion | LocalDate | Fecha de la ultima actualizacion |

### DTO: ProductoDTO

Datos que se reciben de Catalogo: `idProducto`, `nombre`.

## Endpoints

Ruta base: `/api/v1/inventario`

| Metodo | Ruta | Descripcion | Respuestas |
|---|---|---|---|
| POST | `/api/v1/inventario` | Crea o suma stock de un producto (valida en Catalogo) | 200 OK / 404 NOT FOUND / 409 CONFLICT |
| GET | `/api/v1/inventario` | Lista todo el inventario | 200 OK / 404 NOT FOUND |
| GET | `/api/v1/inventario/stockPorBodega/{idBodega}` | Devuelve el stock total de una bodega | 200 OK |
| PUT | `/api/v1/inventario/{id}` | Actualiza un registro de inventario | 200 OK / 404 NOT FOUND |
| PUT | `/api/v1/inventario/descontar/{idProducto}/{cantidad}` | Descuenta stock de un producto | 200 OK / 409 CONFLICT |
| GET | `/api/v1/inventario/alertas` | Lista productos bajo el stock minimo | 200 OK |

## Logica destacada

- Al crear inventario, si el producto ya existe se **suma** el stock al registro existente; si no, se crea uno nuevo con el nombre traido de Catalogo.
- `descontarStock` valida que haya stock suficiente antes de descontar; si no alcanza, responde 409 CONFLICT.

## Comunicacion con otros microservicios

Mediante `RestTemplate`:

- **Catalogo** (`http://localhost:8090/...`): valida que el producto exista y obtiene su nombre. Si Catalogo no responde, se lanza un error 409 CONFLICT.


## Como ejecutar las pruebas

```bash
./mvnw test
```

Las pruebas usan H2 en memoria (perfil `test`). Incluye pruebas unitarias del service (Mockito), del controller (`@WebMvcTest`) y de integracion (`@SpringBootTest` con H2).
