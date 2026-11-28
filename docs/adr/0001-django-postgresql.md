# ADR-001: Usar Django y PostgreSQL como base del sistema

- **Estado:** Aceptado
- **Fecha:** 2026-11-28
- **Responsable:** John Carrillo (arquitecto)

## Contexto

Arepitas Manu necesita un sistema de inventario y ventas. La primera
versión atiende a la microempresa de arepas, pero se construye pensando
en convertirse en un SaaS con suscripción mensual para varias microempresas.

Lo que el sistema exige:

- Datos relacionales con dinero de por medio: compradores, productos,
  inventario, ventas y estados de pedido. Un descuadre es el peor error.
- Muchas pantallas de gestión: crear, listar, editar y borrar registros.
- Usuarios y permisos; como SaaS, cada cliente solo ve sus propios datos.
- Un solo desarrollador, con más experiencia en Python que en JavaScript.
- Poco tráfico: decenas o cientos de operaciones al día por cliente.
- Despliegue previsto en AWS.

## Decisión

Usar **Django** como framework de backend y **PostgreSQL** como base de
datos, tanto en desarrollo como en producción.

## Alternativas consideradas

### Backend

- **Flask:** microframework. Login, formularios, migraciones y panel de
  administración se agregan con librerías aparte que hay que integrar,
  mantener y asegurar por cuenta propia. Descartado por la carga que
  supone para un solo desarrollador.
- **FastAPI:** pensado para construir APIs. Exigiría un frontend aparte
  (dos proyectos) y su ventaja principal, el rendimiento con mucha
  concurrencia, no aporta con el tráfico esperado. Descartado.
- **Node.js (Express o NestJS):** implica aprender JavaScript en el
  servidor al mismo tiempo que arquitectura, base de datos y despliegue.
  Descartado por la curva de aprendizaje.

### Base de datos

- **SQLite:** base de datos en un archivo, sin servidor. Atiende las
  escrituras de una en una, AWS no la ofrece como servicio administrado
  con respaldos y no está pensada para varios clientes. Usarla ahora
  obligaría a migrar más adelante. Descartada.

## Consecuencias

### Lo que se gana

- Django trae de fábrica ORM con transacciones, formularios con
  validación, usuarios y permisos, migraciones y panel de administración.
- PostgreSQL es el mismo motor en desarrollo y en producción (paridad de
  entornos), y en AWS existe como servicio administrado (RDS).
- Se evita la migración futura de SQLite a PostgreSQL.

### Lo que se pierde o cuesta

- Django es grande y tiene su propia forma de hacer las cosas.
- PostgreSQL hay que instalarlo y configurarlo en la Mac y en el PC con
  Windows.
- Si más adelante se necesita una app móvil, habrá que añadir una API
  sobre Django.

### Costos

- Desarrollo: USD 0 (software libre, en equipos propios).
- Producción inicial: cubierta por los créditos de cuenta nueva de AWS.
- Producción después de los créditos: aproximadamente USD 14 al mes por
  la base de datos más pequeña de RDS, más el servidor de la aplicación.
  Las suscripciones de los clientes deben cubrir este costo. Precios por
  verificar en la calculadora oficial de AWS antes del despliegue.

### Riesgos

- **Constancia:** el proyecto avanza en el tiempo libre de un solo
  desarrollador. Mitigación: tareas pequeñas con fecha en el tablero,
  y cada sesión cierra con un resumen para retomar rápido.
- **Créditos de AWS:** vencen. Mitigación: alarma de facturación desde
  el primer día y revisar el costo antes de que se agoten.
