# TablasTablas y Esquemas

En este documento, encontrarás los esquemas y las definiciones estandarizadas de las tablas utilizadas. Esta información te permitirá comprender mejor la estructura de nuestra base de datos y cómo se organizan los datos.

## Activity

|**Nombre del Campo**|	**Descripción**                                                                 |**Tipo**  |**Nullable**|
|--------------------|----------------------------------------------------------------------------------|----------|------------|
|CUSTOMER_ID         |	Identificador único para cada cliente.                                          | String   | `true`     |
|CARD_ID             |	Identificador único para cada tarjeta o perfil asociado con el cliente.         | String   | `false`    |
|ISO_COUNTRY         |	Código ISO del país asociado con el cliente.                                    | String   | `false`    |
|PARTNER             |	Identificador del socio asociado, indica el nombre del Partner (e.g., `Sky Br`) | String   | `false`    |
|SLUG_SIGN           |	Identificador amigable del canal.                                               | String   | `false`    |
|START_VIEW          |	Fecha y hora de inicio de la visualización.                                     | Datetime | `false`    |
|END_VIEW            |	Fecha y hora de finalización de la visualización.                               | Datetime | `false`    |
|DATE                |	Fecha asociada con el registro de datos.                                        | Date     | `false`    |
|PARTNER_TYPE        |	Tipo de socio asociado (e.g., DTH, OTT_LIVE).                                   | String   | `false`    |

## Channels

| **Nombre del Campo** | **Descripción**                                                                 |**Tipo** |**Nullable**|
|----------------------|---------------------------------------------------------------------------------|---------|------------|
| SLUG_SIGN            | Identificador amigable del canal.                                               | String  | `false`    |
| ISO_COUNTRY          | Código ISO del país asociado con el partner.                                    | String  | `false`    |
| PARTNER              | Identificador del socio asociado, indica el nombre del Partner (e.g., `Sky Br`) | String  | `false`    |
| SIGN_NAME            | Nombre del canal.                                                               | String  | `false`    |
| GENRE                | Genero del Canal.                                                               | String  | `false`    |
| GENRE_ALA            | Genero del Canal sugerido por Audiencias Latinoamérica.                         | String  | `false`    |
| OWNER                | Propietario asociado con el canal.                                              | String  | `true`     |
| MARKETABLE           | Indicador el canale es comercializable.                                         | Boolean | `true`     |
| PACKAGE              | Paquete asociado al canal y el PARTNER.                                         | String  | `true`     |

## EPG

| **Nombre del Campo**    | **Descripción**                                                                 | **Tipo** | **Nullable** |
|-------------------------|---------------------------------------------------------------------------------|----------|--------------|
| CONTENT_ID              | Identificador único para cada contenido.                                        | String   | `false`      |
| PROGRAM_START_TIME      | Hora de inicio del programa.                                                    | Datetime | `false`      |
| PROGRAM_END_TIME        | Hora de finalización del programa.                                              | Datetime | `false`      |
| SLUG_SING               | Slug del canal donde se transmite el programa.                                  | String   | `false`      |
| DATE                    | Fecha asociada con el registro del programa.                                    | Date     | `false`      |
| PARTNER                 | Identificador del socio asociado, indica el nombre del Partner (e.g., `Sky Br`) | String   | `false`      |
| ISO_COUNTRY             | Código ISO del país.                                                            | String   | `false`      |

## Users

| **Nombre del Campo** | **Descripción**                                                                 |**Tipo** |**Nullable**|
|----------------------|---------------------------------------------------------------------------------|---------|------------|
| CUSTOMER_ID          | Identificador único del cliente.                                                | String  | `true`     |
| SLUG_DEVICES         | Dispositivos asociados al cliente.                                              | String  | `true`     |
| CARD_ID              | Identificador único para cada tarjeta o perfil asociado con el cliente.         | String  | `false`    |
| PARTNER              | Identificador del socio asociado, indica el nombre del Partner (e.g., `Sky Br`) | VARCHAR | `true`     |
| ISO_COUNTRY          | Código ISO del país.                                                            | String  | `false`    |
| ZONE                 | Zona.                                                                           | String  | `true`     |
| CITY                 | Ciudad.                                                                         | String  | `true`     |
| EMAIL                | Dirección de correo electrónico anonimizado.                                    | String  | `true`     |

## Devices

| **Nombre del Campo** | **Descripción**                                                                 |**Tipo** |**Nullable**|
|----------------------|---------------------------------------------------------------------------------|---------|------------|
| SLUG_DEVICES         | Dispositivos asociados al cliente.                                              | String  | `false`    |
| DEVICE               | Nombre del Dispositivo.                                                         | String  | `true`     |

## Content

| **Nombre del Campo**   | **Descripción**                                         | **Tipo** | **Nullable** |
|------------------------|---------------------------------------------------------|----------|--------------|
| UID                    | Identificador único del contenido de BB Media           | String   | `false`|
| CONTENT_ID             | Identificador único del contenido                       | String   | `false`|
| TITLE                  | Título del contenido                                    | String   | `false`|
| EPISODE_TITLE          | Título del episodio                                     | String   | `true`|
| TYPE                   | Tipo de contenido (película, serie, etc.)               | String   | `false`|
| DIRECTORS              | Directores del contenido                                | String   | `true`|
| DURATION               | Duración del contenido en minutos                       | Integer  | `true`|
| GENRES                 | Géneros del contenido                                   | String   | `true`|
| IMAGE                  | URL de la imagen del contenido                          | String   | `true`|
| PRIMARY_GENRE          | Género principal del contenido                          | String   | `true`|
| COMPANIES              | Compañías involucradas en la producción del contenido   | String   | `true`|
| PRIMARY_COMPANY        | Compañía principal de producción del contenido          | String   | `true`|
| COUNTRIES              | Países de origen del contenido                          | String   | `true`|
| PRIMARY_COUNTRY        | País principal de origen del contenido                  | String   | `true`|
| EPISODE_NUMBER         | Número del episodio                                     | Integer  | `true`|
| SEASON_NUMNBER         | Número de la temporada                                  | Integer  | `true`|
| YEAR                   | Año de lanzamiento del contenido                        | Integer  | `true`|
| LANGUAJES              | Idiomas disponibles del contenido                       | String   | `true`|
