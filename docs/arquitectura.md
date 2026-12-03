# Arquitectura del Sistema

**Arquitectura del Backend:**

```text
portafolio-web-personal/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   └── services/
│   └── tests/
├── frontend/
├── docs/
├── .gitattributes
├── .gitignore
└── README.md
```

## Estructura de las carpetas del backend

**app/:**
- api/ rutas: que reciben la petición HTTP del usuario y devuelven la respuesta

- core/ configuración y seguridad: lee variables de entorno, cifra contraseñas, crea tokens

- db/ CONEXIÓN a PostgreSQL: Crea la conexión con la base de datos

- models/ MODELOS SQLAlchemy: clases que representan TABLAS de la base de datos

- schemas/ ESQUEMAS Pydantic: forma y validación de los datos que ENTRAN y SALEN

- services/ SERVICIOS: lógica de negocio, usan los modelos

**tests/:** PRUEBAS automáticas

## Duda frecuente: ¿models y schemas no son lo mismo?
- models/ describe cómo se guarda un dato en la base de datos (incluye, por ejemplo, la contraseña cifrada).

- schemas/ describe qué datos viajan por la API. El esquema de respuesta del admin nunca incluye la contraseña.

## Estructura planeada del frontend

```text
frontend/src/
├── pages/
├── components/
├── services/
├── hooks/
├── types/
└── assets/
```

## Estructura de las carpetas del frontend

**src/:**
- pages/ carpeta con las páginas o pantallas de la web separadas en admin/ y public/

- components/ componentes o piezas reutilizables(botones, tarjetas, etc.)

- services/ funciones que llaman a la API

- hooks/ lógica reutilizable de React

- types/ forma de los datos

- assets/ imágenes e iconos propios

