# Stay: backend

Funciones AWS Lambda del backend de Stay, escritas en Node.js 20 con Sequelize y PostgreSQL, y desplegadas tras Amazon API Gateway.

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=Memento-Coding_stay-serverless-app&metric=alert_status)](https://sonarcloud.io/project/overview?id=Memento-Coding_stay-serverless-app)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=Memento-Coding_stay-serverless-app&metric=coverage)](https://sonarcloud.io/component_measures?id=Memento-Coding_stay-serverless-app&metric=coverage)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=Memento-Coding_stay-serverless-app&metric=duplicated_lines_density)](https://sonarcloud.io/component_measures?id=Memento-Coding_stay-serverless-app&metric=duplicated_lines_density)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=Memento-Coding_stay-serverless-app&metric=sqale_rating)](https://sonarcloud.io/project/overview?id=Memento-Coding_stay-serverless-app)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=Memento-Coding_stay-serverless-app&metric=reliability_rating)](https://sonarcloud.io/project/overview?id=Memento-Coding_stay-serverless-app)

| | |
|---|---|
| Trabajo de grado | Desarrollo de una aplicación móvil de turismo con inteligencia artificial para la recomendación personalizada, caracterización y promoción de lugares, eventos y negocios locales en la ciudad de Tuluá, Valle del Cauca |
| Autores | Juan Manuel Hoyos Contreras y Sebastian Cifuentes Florez |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2026 |
| Repositorios del trabajo | [C46-stay-front](https://github.com/cardel-trabajos-de-grado/C46-stay-front) (aplicación móvil) y [C46-stay-serverless-app](https://github.com/cardel-trabajos-de-grado/C46-stay-serverless-app) (backend en AWS Lambda) |
| Repositorio original | [Memento-Coding/stay-serverless-app](https://github.com/Memento-Coding/stay-serverless-app) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C46-stay-web/ |

## De qué trata

Stay es una aplicación móvil que recomienda lugares, eventos y negocios de Tuluá y genera itinerarios con inteligencia artificial. Este repositorio contiene la lógica de negocio: cuentas, propietarios, propiedades, eventos, reseñas y preferencias. El problema, el recomendador y la evaluación con usuarios se describen en [C46-stay-front](https://github.com/cardel-trabajos-de-grado/C46-stay-front).

El servicio que arma los itinerarios y la infraestructura en Terraform no están aquí. El documento los ubica en un repositorio aparte, `infra-stay`.

## Cómo funciona

Cada función atiende una ruta y un método HTTP, definidos en su `config.json`.

| Módulo | Ruta base | Función |
|---|---|---|
| `auth` | `/auth` | Registro, inicio de sesión con correo o Google, rol y dirección firmada para subir archivos |
| `users`, `clientes`, `propietarios` | `/usuarios`, `/clientes`, `/propietarios` | Cuentas y perfiles |
| `propiedad` | `/propiedad` | Negocios publicados por los propietarios |
| `events` | `/evento` | Eventos |
| `calificacion` | `/calificacion` | Reseñas. Al guardar una se recalcula el promedio del lugar o del evento |
| `preferencias` | `/preferencias` | Gustos del usuario |
| `cliente-propiedad`, `propiedad-evento`, `propiedad-calificacion`, `evento-calificacion` | Igual que el módulo | Relaciones entre entidades |

Al crear o actualizar una propiedad, la función genera un vector de 1024 dimensiones con Amazon Titan Text Embeddings v2 a partir del nombre y la descripción, y lo guarda en la tabla `negocio_vector`. Así el negocio entra en la búsqueda semántica del recomendador. El NIT y la foto no forman parte del vector.

`Cliente` y `Propiedad`, igual que `Propiedad` y `Evento`, tienen relaciones de muchos a muchos, con tablas puente de clave primaria compuesta. Se inicializan en `lambdas/_shared/models/index.js` al abrir la conexión.

## Tecnologías

Node.js 20, Sequelize 6 y PostgreSQL con la extensión pgvector. De AWS se usan Lambda, API Gateway, Cognito, S3, Secrets Manager y Bedrock. La función `obtener-calificacion` usa Prisma en lugar de Sequelize. Las pruebas corren con Jest 29 y el análisis de calidad, con SonarCloud.

## Estructura del repositorio

- `lambdas/<módulo>/<función>/`: `handler.js`, `config.json` y `package.json` de cada función.
- `lambdas/_shared/`: modelos, conexión a la base de datos y utilidades. El empaquetado los copia dentro de cada artefacto.
- `migrations/`: cambios de esquema en SQL.
- `tests/`: pruebas unitarias, una carpeta por módulo.
- `lambdas-manifest.json`: lista de las 50 funciones con su ruta y método, que Terraform usa para crearlas.
- `build-and-upload.sh` y `buildspec.yml`: empaquetado local y en CodeBuild.

## Cómo ejecutarlo

Los pasos salen del código y del README original, y no se volvieron a probar.

Las pruebas no necesitan servicios externos:

```bash
npm install
npm test
npm run test:coverage   # reporte en coverage/
```

Para empaquetar las funciones y subirlas a un bucket de S3:

```bash
./build-and-upload.sh <bucket> [perfil_aws] [región]
```

El despliegue completo requiere además PostgreSQL con pgvector, un grupo de usuarios de Cognito, acceso a Bedrock y el proyecto de Terraform. Después de un cambio de esquema se ejecutan las migraciones en orden.

Las funciones leen `COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`, `DOCS_BUCKET` y `AWS_REGION`. Fuera de AWS, la conexión a la base de datos se toma de `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` y `DB_SSL`; en AWS, de Secrets Manager.

## Resultados

El documento del trabajo reporta la ejecución del 10 de diciembre de 2026: 321 pruebas unitarias aprobadas de 321.

| Métrica | Cobertura |
|---|---|
| Sentencias | 97,49 % |
| Ramas | 89,62 % |
| Funciones | 100 % |
| Líneas | 97,52 % |

El flujo `.github/workflows/build.yml` ejecuta las pruebas en cada cambio a `main` y envía el análisis a SonarCloud. Las insignias del comienzo muestran el valor actual, que puede diferir del documento; al citarlo conviene indicar la fecha. El [tablero completo](https://sonarcloud.io/project/overview?id=Memento-Coding_stay-serverless-app) es público.

## Limitaciones

- La rama `main` es del 8 de diciembre de 2026. Los cambios posteriores en autenticación y documentos de propietarios, con sus pruebas, están en `fix/documentos-propietario`. El conteo de pruebas del documento es posterior a `main`.
- Las dos funciones de `notifications` están vacías y el empaquetado las omite.
- Dos migraciones comparten el prefijo `002` y no hay una `003` en `main`, así que el orden entre ellas no queda definido por el nombre.

## Licencia

El repositorio no declara licencia.
