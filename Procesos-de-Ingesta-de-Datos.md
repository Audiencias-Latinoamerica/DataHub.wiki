Nuestro Proceso de Ingesta permite configurar y consumir cualquier tipo de formato. Sin embargo, para garantizar una ingesta óptima y rápida, recomendamos cumplir con los siguientes puntos:

- Utilizar el Bucket S3 que pondremos a disposición del socio.
- Utilizar los siguientes formatos:
  - .jsonl
  - .csv
  - .tsv
  - .parquet
- Utilizar los esquemas propuestos [Ver aquí](#esquemas-de-datos-requeridos).

`Cumplir con estos puntos minimiza el tiempo de integración.`

### Tiempos de integración:
3 a 4 semanas

### Tiempos de lanzamiento:
1 a 2 semanas

## Esquemas de datos requeridos

### Activity

|**Nombre del Campo**|	**Descripción**                                                                 |**Tipo**  |**Nullable**|
|--------------------|----------------------------------------------------------------------------------|----------|------------|
|CUSTOMER_ID         |	Identificador único para cada cliente.                                          | String   | `true`     |
|CARD_ID             |	Identificador único para cada tarjeta o perfil asociado con el cliente.         | String   | `false`    |
|ISO_COUNTRY         |	Código ISO del país asociado con el cliente.                                    | String   | `false`    |
|SLUG_SIGN           |	Identificador amigable del canal.                                               | String   | `false`    |
|START_VIEW          |	Fecha y hora de inicio de la visualización.                                     | Datetime | `false`    |
|END_VIEW            |	Fecha y hora de finalización de la visualización.                               | Datetime | `false`    |
|DATE                |	Fecha asociada con el registro de datos.                                        | Date     | `false`    |
|PARTNER_TYPE        |	Tipo de socio asociado (e.g., DTH, OTT_LIVE).                                   | String   | `false`    |

### Channels

| **Nombre del Campo** | **Descripción**                                                                 |**Tipo** |**Nullable**|
|----------------------|---------------------------------------------------------------------------------|---------|------------|
| SLUG_SIGN            | Identificador amigable del canal.                                               | String  | `false`    |
| ISO_COUNTRY          | Código ISO del país asociado con el partner.                                    | String  | `false`    |
| PARTNER              | Identificador del socio asociado, indica el nombre del Partner (e.g., `Sky Br`) | String  | `false`    |
| SIGN_NAME            | Nombre del canal.                                                               | String  | `false`    |
| GENRE                | Genero del Canal.                                                               | String  | `false`    |
| PACKAGE              | Paquete asociado al canal y el PARTNER.                                         | String  | `true`     |

### EPG

| **Nombre del Campo**    | **Descripción**                                                                 | **Tipo** | **Nullable** |
|-------------------------|---------------------------------------------------------------------------------|----------|--------------|
| CONTENT_ID              | Identificador único para cada contenido.                                        | String   | `false`      |
| PROGRAM_START_TIME      | Hora de inicio del programa.                                                    | Datetime | `false`      |
| PROGRAM_END_TIME        | Hora de finalización del programa.                                              | Datetime | `false`      |
| SLUG_SIGN               | Slug del canal donde se transmite el programa.                                  | String   | `false`      |
| DATE                    | Fecha asociada con el registro del programa.                                    | Date     | `false`      |
| ISO_COUNTRY             | Código ISO del país.                                                            | String   | `false`      |

### Users

| **Nombre del Campo** | **Descripción**                                                                 |**Tipo** |**Nullable**|
|----------------------|---------------------------------------------------------------------------------|---------|------------|
| CUSTOMER_ID          | Identificador único del cliente.                                                | String  | `true`     |
| SLUG_DEVICES         | Dispositivos asociados al cliente.                                              | String  | `true`     |
| CARD_ID              | Identificador único para cada tarjeta o perfil asociado con el cliente.         | String  | `false`    |
| ISO_COUNTRY          | Código ISO del país.                                                            | String  | `false`    |
| ZONE                 | Zona.                                                                           | String  | `true`     |
| CITY                 | Ciudad.                                                                         | String  | `true`     |
| EMAIL                | Dirección de correo electrónico anonimizado. Algoritmo md5                      | String  | `true`     |
| PACKAGE              | Paquete asociado al cliente del PARTNER.                                        | String  | `true`     |
| IP                   | Para determinar la ZONA en caso de no tenerla                                   | String  | `true`     |

### Devices

| **Nombre del Campo** | **Descripción**                                                                 |**Tipo** |**Nullable**|
|----------------------|---------------------------------------------------------------------------------|---------|------------|
| SLUG_DEVICES         | Dispositivos asociados al cliente.                                              | String  | `false`    |
| DEVICE               | Nombre del Dispositivo.                                                         | String  | `true`     |

### Content

| **Nombre del Campo**   | **Descripción**                                         | **Tipo** | **Nullable** |
|------------------------|---------------------------------------------------------|----------|--------------|
| CONTENT_ID             | Identificador único del contenido                       | String   | `false`|
| TITLE                  | Título del contenido                                    | String   | `false`|
| EPISODE_TITLE          | Título del episodio                                     | String   | `true`|
| TYPE                   | Tipo de contenido (película, serie, etc.)               | String   | `false`|
| DIRECTORS              | Directores del contenido                                | String   | `true`|
| DURATION               | Duración del contenido en minutos                       | Integer  | `true`|
| GENRES                 | Géneros del contenido                                   | String   | `true`|
| EPISODE_NUMBER         | Número del episodio                                     | Integer  | `true`|
| SEASON_NUMNBER         | Número de la temporada                                  | Integer  | `true`|

## NPAW

Si utilizas NPAW, la integración de los datos de Activity se realizará de manera casi inmediata. Hemos consolidado una integración que nos permite recibir los datos directamente en nuestro entorno.

`Validar si todos los datos necesarios se pueden obtener con este método.`

### Tiempos de integración:
1 a 2 días

### Tiempos de lanzamiento:
1 semana