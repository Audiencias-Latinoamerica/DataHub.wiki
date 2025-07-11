# ✨ Guía para Subir Archivos a S3 o GCP

---

## 🌩️ S3 (AWS Or DigitalOcean Spaces)

### A. Subir desde Consola (CLI)

1. **Instalar AWS CLI**\
   [https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)

2. **Configurar CLI**

```bash
aws configure
# Te pedirá: Access Key, Secret Key, Región y formato
```

3. **Comando para subir**

```bash
aws s3 cp archivo.txt --endpoint https://region.digitaloceanspaces.com s3://nombre-del-bucket/ruta/ 
```

> Para carpetas completas:

```bash
aws s3 cp ./carpeta --endpoint https://region.digitaloceanspaces.com s3://nombre-del-bucket/ruta/  --recursive
```

---

### B. Subir desde Python (boto3)

1. **Instalar boto3**

```bash
pip install boto3
```

2. **Ejemplo de código**

```python
import boto3

s3 = boto3.client('s3')
s3.upload_file('archivo.txt', 'nombre-del-bucket', 'ruta/archivo.txt')
```

> Requiere configuración previa con `aws configure` o uso de `~/.aws/credentials`

---

### C. Subir desde Cyberduck

1. Abrir **Cyberduck**
2. Clic en **Open Connection**
3. Seleccionar **Amazon S3**
4. Ingresar:
   - Access Key ID
   - Secret Access Key
   - Server: `s3.amazonaws.com`
5. Navegar al bucket y arrastrar los archivos deseados

---

## 🌐 Google Cloud Storage (GCP)

### A. Subir desde Consola (gsutil)

1. **Instalar Google SDK**\
   [https://cloud.google.com/sdk/docs/install](https://cloud.google.com/sdk/docs/install)

2. **Autenticarse**

```bash
gcloud init
```

3. **Comando para subir**

```bash
gsutil cp archivo.txt gs://nombre-del-bucket/ruta/
```

> Para carpetas completas:

```bash
gsutil cp -r carpeta/ gs://nombre-del-bucket/ruta/
```

---

### B. Subir desde Python (google-cloud-storage)

1. **Instalar cliente**

```bash
pip install google-cloud-storage
```

2. **Autenticación**
   - Crear una **Service Account Key JSON**
   - Exportar variable:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="ruta/clave.json"
```

3. **Ejemplo de código**

```python
from google.cloud import storage

client = storage.Client()
bucket = client.bucket("nombre-del-bucket")
blob = bucket.blob("ruta/archivo.txt")
blob.upload_from_filename("archivo.txt")
```

---

### C. Subir desde Cyberduck

1. Abrir **Cyberduck**
2. Clic en **Open Connection**
3. Seleccionar **Google Cloud Storage**
4. Ingresar:
   - Access Key (de una clave HMAC generada en GCP)
   - Secret
5. Navegar al bucket deseado y subir archivos

---