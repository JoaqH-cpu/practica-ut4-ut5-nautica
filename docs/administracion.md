# Administración del servidor de Náutica Bahía

## 1. Descripción del sistema

Dos contenedores Docker definidos en `docker-compose.yml`:

| Contenedor | Imagen | Función | Puertos (anfitrión → contenedor) |
|---|---|---|---|
| `web-joaquinhernandez` | nginx:1.27-alpine | Servidor web de los dos sitios | 8090 → 80 (HTTP), 8453 → 443 (HTTPS) |
| `sftp-joaquinhernandez` | atmoz/sftp | Subida de contenido por SFTP | 2222 → 22 |

| Sitio | Protocolo | Raíz en Nginx | Usuario SFTP |
|---|---|---|---|
| nautica.local | HTTPS (HTTP redirige) | /var/www/nautica | webnautica |
| tienda.local | HTTP | /var/www/tienda | webtienda |

Las carpetas `sites/nautica` y `sites/tienda` están montadas en los dos contenedores: lo que se sube por SFTP lo sirve Nginx al momento.

Resolución de nombres: archivo `hosts` (`127.0.0.1 nautica.local tienda.local`) para el navegador y `curl --resolve` en la terminal.

## 2. Configuración

| Archivo | Para qué |
|---|---|
| `nginx/conf.d/sitios.conf` | Sitios virtuales, sitio por defecto, HTTPS, zona /admin/ y logs |
| `nginx/certs/` | Certificado (`nautica.crt`) y su clave (`nautica.key`, fuera de Git) |
| `nginx/auth/htpasswd` | Usuario de la zona privada (fuera de Git) |
| `docker-compose.yml` | Contenedores, puertos, volúmenes y claves públicas SFTP |
| `ssh-keys/` | Par de claves de despliegue (la privada fuera de Git) |

Cada cambio en Nginx: comprobar, recargar y verificar.

```bash
docker exec web-$ALUMNO nginx -t
docker exec web-$ALUMNO nginx -s reload
curl ...   # verificar el resultado
```

Cambios en `docker-compose.yml`: `docker compose up -d`.

## 3. Sitios y certificado

- Certificado autofirmado RSA 2048 para `nautica.local` y `tienda.local` (subjectAltName).
- Válido del 30/11/2026 al 30/11/2027.
- Renovación: generar uno nuevo con el mismo comando `openssl req -x509 ...` antes de que caduque y recargar Nginx.

## 4. Medidas de seguridad

- HTTPS en nautica.local; el HTTP redirige con 301.
- `server_tokens off`: la cabecera Server no muestra la versión.
- Sitio por defecto con `return 444`: cierra las peticiones con nombre desconocido.
- Zona `/admin/` con autenticación básica (siempre sobre HTTPS).
- SFTP solo con clave SSH (usuarios sin contraseña) y enjaulado: cada usuario solo ve su carpeta `web`.
- Secretos fuera de Git mediante `.gitignore`: clave privada SSH, clave del certificado y htpasswd.

## 5. Registros

- Carpeta `logs/` del proyecto (montada en `/var/log/nginx`): `nautica.access.log`, `tienda.access.log`, `default.access.log` y sus `error.log`.
- SFTP: `docker compose logs sftp`.
- Qué vigilar: muchos 401 en `/admin/`, muchos 404 seguidos y `Failed password` en SFTP.
- Frecuencia: revisión diaria con GoAccess y `awk`; en producción, alertas automáticas.

## 6. Problemas encontrados

| Problema | Solución |
|---|---|
| `/admin/` daba 200 sin credenciales | El archivo no estaba guardado; guardar y recargar |
| `openssl -subj "/CN=..."` y rutas de Docker cambiadas por Git Bash | Anteponer `MSYS_NO_PATHCONV=1` y usar `pwd -W` |
| `Bad port` en sftp | Variable mal escrita (`$SFT_PORT`) |
| La web no cambiaba tras el `put` | Se subió el archivo sin guardar la edición |
| Variables perdidas al cerrar la terminal | Repetir los `export` |

## 7. Paso a producción

- Certificado de una autoridad (por ejemplo Let's Encrypt) y renovación automática.
- Dominio real y registros DNS apuntando al servidor.
- Cortafuegos: abrir solo 80, 443 y el puerto SFTP (idealmente limitado por IP).
- Copias de seguridad de `sites/`, la configuración y los certificados.
- HTTPS también en la tienda.
