En Audiencias Latinoamérica, hemos desarrollado una API dedicada a la anonimización de datos sensibles de los usuarios. Esta herramienta garantiza la desduplicación de muestras y asegura la integridad de los datos personales de cada usuario proporcionados por nuestros partners.

**URL de la API:** `https://api.audiencias-la.com/obfuscate`

## Parámetros
- **type:** Tipo de dato a anonimizar (por ejemplo, email).
- **partner:** Identificador del partner que envía los datos.
- **value:** Valor del dato a anonimizar.

## Ejemplo de Uso
**Request** `https://api.audiencias-la.com/obfuscate?type=email&partner=audiencias&value=johndoe@example.com`

**Response**
```
{
   "value":"606dd6a3e8fcfb216b0bbad0a8c9cef5",
   "partner":"audiencias",
   "type":"email",
   "date":"2024-11-01T00:00:00Z"
}
```

Con esta API, nuestros partners pueden anonimizar de manera eficiente los datos sensibles antes de su procesamiento, protegiendo así la privacidad de los usuarios y cumpliendo con los estándares de seguridad y privacidad.