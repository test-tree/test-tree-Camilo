# Estructura del proyecto

Este proyecto esta organizado con la variante `ByModule`, que es la estructura recomendada en `docs/C3/variants/ByModule.md`. La idea principal es separar el sistema por modulos de negocio para que cada area tenga sus propias entidades, servicios, controladores y utilidades.

## Arbol principal

```txt
.
|-- README.md
|-- docs/
|   |-- C1/
|   |-- C2/
|   |-- C3/
|   `-- C4/
|-- Security/
|   |-- Entity/
|   |-- IRepository/
|   |-- Repository/
|   |-- IService/
|   |-- Service/
|   |-- Controller/
|   |-- DTO/
|   |-- IDTO/
|   `-- Utils/
|-- Inventory/
|   |-- Entity/
|   |-- IRepository/
|   |-- Repository/
|   |-- IService/
|   |-- Service/
|   |-- Controller/
|   |-- DTO/
|   |-- IDTO/
|   `-- Utils/
|-- Schedule/
|   |-- Entity/
|   |-- IRepository/
|   |-- Repository/
|   |-- IService/
|   |-- Service/
|   |-- Controller/
|   |-- DTO/
|   |-- IDTO/
|   `-- Utils/
`-- Observation/
    |-- Entity/
    |-- IRepository/
    |-- Repository/
    |-- IService/
    |-- Service/
    |-- Controller/
    |-- DTO/
    `-- IDTO/
```

## Que contiene cada modulo

### `Security`
Modulo encargado de autenticacion y autorizacion.

- `Entity`: modelos como usuario, rol o token.
- `IRepository` y `Repository`: contratos y acceso a datos.
- `IService` y `Service`: logica de negocio de login, registro y permisos.
- `Controller`: endpoints de autenticacion.
- `DTO` e `IDTO`: objetos de transferencia y mapeadores.
- `Utils`: apoyo tecnico, por ejemplo JWT.

### `Inventory`
Modulo para gestionar ambientes, instructores y fichas.

- `Entity`: definicion de las entidades del inventario.
- `Repository` y `Service`: persistencia y reglas del modulo.
- `Controller`: endpoints para CRUD de catalogos.
- `DTO`, `IDTO` y `Utils`: estructuras de entrada/salida y validaciones auxiliares.

### `Schedule`
Modulo para asignacion y gestion de horarios.

- `Entity`: estructura de los horarios.
- `Repository`: consultas y validacion de conflictos.
- `Service`: logica de negocio para crear, actualizar y validar horarios.
- `Controller`: endpoints HTTP del modulo.
- `DTO`, `IDTO` y `Utils`: mapeo y utilidades como validadores de conflicto.

### `Observation`
Modulo para novedades, observaciones y seguimiento.

- `Entity`: datos de observaciones y su estado.
- `Repository` y `Service`: manejo de persistencia y resolucion.
- `Controller`: endpoints para registrar y consultar novedades.
- `DTO` e `IDTO`: transporte y conversion de datos.

## Carpeta `docs`

La carpeta `docs/` conserva la documentacion de arquitectura por niveles:

- `C1`: contexto general del sistema.
- `C2`: contenedores y variantes de despliegue.
- `C3`: componentes y patrones de organizacion.
- `C4`: detalle interno de modulos y codigo.

## Nota sobre `.gitkeep`

Cada subcarpeta interna incluye un archivo `.gitkeep` para que Git pueda versionar carpetas vacias mientras se empieza la implementacion.
