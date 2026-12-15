# Trabajo Práctico 12 - Cambio parcial y eliminación de reservas

## 1. Origen del Proyecto y Alcance

- **Origen de la copia**: Parte de una copia funcional del Trabajo Práctico 11 (`tp-11-salas-web-completa-mongodb`), renombrada a `tp-12-salas-crud-web-mongodb`.
- **Alcance del TP 12**: Se incorporan dos pantallas web acotadas reutilizando los servicios existentes:
  - **Cambio parcial de estado**: `GET /reservas/:id/estado` y `POST /reservas/:id/estado` (reutiliza `servicio.modificarParcial`).
  - **Eliminación con confirmación**: `GET /reservas/:id/eliminar` y `POST /reservas/:id/eliminar` (reutiliza `servicio.eliminar`).
- **Funcionalidades heredadas**: Se mantienen intactos el CRUD completo de la API, las consultas avanzadas (`GET /api/reservas`), `/estado`, el alta web, los listados/detalles y la edición completa de 7 campos del TP 11.

## 2. Entorno, Instalación y Variables

- **Base de datos**: MongoDB Atlas (Clúster Free M0), base de datos `reservas_salas_u12`, colección `reservas`.
- **Dependencias principales**: `express`, `mongoose`, `ejs`, `express-ejs-layouts`, `morgan`.

### Instalación

1. Clonar el repositorio e instalar dependencias respetando el lockfile:
   ```bash
   npm ci
   ```
