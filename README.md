# 🔐 Firma Digital de Imágenes Docker con Cosign

## 📌 Descripción

En esta práctica se realiza la firma digital de imágenes Docker utilizando **Cosign**, una herramienta de Sigstore que permite firmar, verificar y almacenar firmas de imágenes de contenedores.

El objetivo es garantizar la autenticidad e integridad de las imágenes Docker, comprobando que no han sido modificadas y que su firma corresponde a la imagen original.

## 🛠️ Tecnologías utilizadas

- Docker
- Docker Hub
- Cosign (Sigstore)
- PowerShell
- Docker Scout

## 1. Inicio de sesión en Docker Hub

Primero iniciamos sesión en Docker Hub desde PowerShell:

```powershell
docker login
```

Comprobamos que el inicio de sesión se realiza correctamente.

## 2. Comprobación de Notary (Docker Content Trust)

Se intenta utilizar Docker Content Trust mediante Notary.

Sin embargo, debido a la versión reciente de Docker utilizada en la práctica, los comandos de Notary ya no funcionan correctamente en este entorno.

Por este motivo, se utiliza **Cosign** como alternativa para realizar la firma digital de las imágenes.

## 3. Instalación de Cosign

Instalamos Cosign mediante Windows Package Manager:

```powershell
winget install sigstore.cosign
```

Cerramos y volvemos a abrir PowerShell para comprobar la instalación:

```powershell
cosign version
```

## 4. Generación de claves

Creamos una carpeta para almacenar las claves de firma:

```powershell
$env:COSIGN_PASSWORD = "1234"

mkdir .\.cosign -Force

cd .\.cosign

& $COSIGN generate-key-pair
```

Se generan dos archivos:

- `cosign.key`: clave privada utilizada para firmar las imágenes.
- `cosign.pub`: clave pública utilizada para verificar las firmas.

**Importante:** La clave privada debe mantenerse protegida y nunca debe subirse a un repositorio público de GitHub.

## 5. Inicio de sesión y descarga de la imagen

Volvemos al directorio anterior e iniciamos sesión en Docker Hub:

```powershell
cd ..

docker login
```

Descargamos nuestra imagen:

```powershell
$IMAGEN = "bdib523/a62:latest"

docker pull $IMAGEN
```

Obtenemos el digest de la imagen:

```powershell
$DIGEST = docker inspect --format='{{index .RepoDigests 0}}' $IMAGEN
```

El digest permite identificar de forma única la imagen que vamos a firmar.

## 6. Firma digital de la imagen

Utilizamos Cosign para firmar la imagen con nuestra clave privada:

```powershell
& $COSIGN sign --yes --key .\.cosign\cosign.key $DIGEST
```

La firma se envía al repositorio correspondiente de Docker Hub.

## 7. Verificación de la firma

Comprobamos que la firma es válida utilizando la clave pública:

```powershell
& $COSIGN verify --key .\.cosign\cosign.pub $IMAGEN
```

Cosign realiza las comprobaciones necesarias para verificar la firma y su correspondencia con la imagen.

En esta práctica, la verificación se completa correctamente.

## 8. Comprobación en Docker Hub

Accedemos a nuestro repositorio de Docker Hub:

[https://hub.docker.com/r/bdib523/a62](https://hub.docker.com/r/bdib523/a62)

Comprobamos que la firma se ha almacenado correctamente.

En la pestaña **Tags** podemos encontrar una etiqueta asociada a la firma, cuyo nombre comienza por `sha256-` y termina en `.sig`.

También podemos consultar la información desde **Image Management**.

## 9. Configuración de Docker Scout

Por último, accedemos a la pestaña **Settings** de nuestro repositorio.

Dentro de **Image security insight settings**, seleccionamos:

- Docker Scout image analysis.

Guardamos los cambios con el botón **Save**.

Docker Scout permite analizar las imágenes Docker para detectar vulnerabilidades de seguridad y obtener recomendaciones para solucionarlas.

## ✅ Conclusión

En esta práctica he aprendido a proteger imágenes Docker mediante firmas digitales utilizando Cosign.

He realizado la instalación de la herramienta, generado un par de claves pública y privada, firmado una imagen y comprobado que la firma es válida.

También he comprobado que la firma se almacena correctamente en Docker Hub y he configurado Docker Scout para analizar posibles vulnerabilidades.

Esta práctica permite comprender la importancia de garantizar la autenticidad e integridad de las imágenes dentro de un entorno de contenedores.

---

**Autor:** BADR DIBOUNE EL WASMI  
**Módulo:** Módulo 8.2 - Asegurando contenedores
