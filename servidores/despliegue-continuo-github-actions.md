# Guía para despliegue continuo a un servidor Linux con GitHub Actions

Con esta guía, cada vez que subes cambios a una rama `produccion`, GitHub compila tu app y la publica sola en tu servidor. Sirve para cualquier app que corra en Linux (Ubuntu) detrás de un dominio.

## Cómo se llama esto

Se llama **despliegue continuo** (en inglés *continuous deployment*, la parte “CD” de **CI/CD**). Ya no copias la app al servidor a mano: un robot en la nube (**GitHub Actions**) compila, prueba y publica cada versión.

Piezas que intervienen:

- **GitHub Actions:** el robot que corre el flujo de publicación (un archivo `.yml` en `.github/workflows/`).
- **Llave de despliegue:** una llave SSH solo para el robot. No es la tuya.
- **Cuenta de despliegue sin root:** la cuenta con la que entra el robot. Solo puede correr el script de publicar.
- **Huella del servidor:** la identidad del servidor, para que el robot no se conecte a uno falso.
- **Caddy:** servidor web que recibe las visitas en 80 y 443 y saca el certificado HTTPS solo.
- **systemd:** mantiene tu app corriendo como servicio y la reinicia si se cae.
- **Secretos de GitHub:** datos privados (llave, IP, huella) que el robot usa sin que aparezcan en el código.

## Antes de empezar

Cambia estos valores en todos los comandos:

| Valor | Qué es | Ejemplo |
| --- | --- | --- |
| `MI_IP` | IP pública del servidor | `203.0.113.10` |
| `MI_DOMINIO` | Dominio o subdominio de la app | `app.midominio.com` |
| `MI_APP` | Nombre corto de la app, sin espacios | `miapp` |
| `MI_PUERTO` | Puerto local donde escucha tu app | `5000` |
| `MI_LLAVE` | Tu llave SSH personal para entrar como root | `~/.ssh/id_ed25519` |

Necesitas: un servidor Ubuntu al que entres por SSH como root, un dominio que controles y el repo de tu app en GitHub.

## Paso 1. Apuntar el dominio al servidor

**Por qué:** para que tu dominio llegue a tu servidor.

**Dónde:** en el panel de tu DNS (Cloudflare u otro).

Crea un **registro A** con el nombre del subdominio y como valor `MI_IP`. En Cloudflare, déjalo en “solo DNS” (nube gris) para que Caddy pueda sacar el certificado.

## Paso 2. Revisar puertos libres

**Por qué:** Caddy necesita los puertos 80 y 443, y no quieres perder el SSH.

**Dónde:** en el servidor, como root.

```bash
ssh -i MI_LLAVE root@MI_IP
ss -tlnp | grep -E 'sshd|:80 |:443 '
```

Debe salir `sshd` en el puerto 22 y nada en 80 ni 443.

## Paso 3. Preparar el servidor

**Por qué:** instalar el servidor web, cerrar el firewall a lo necesario y registrar la app como servicio.

**Dónde:** en el servidor, como root.

Firewall y Caddy:

```bash
apt update && apt install -y caddy ufw
ufw allow OpenSSH
ufw allow 80
ufw allow 443
ufw --force enable
```

Caddy, en `/etc/caddy/Caddyfile`:

```
MI_DOMINIO {
    reverse_proxy localhost:MI_PUERTO
}
```

```bash
systemctl reload caddy
```

Cuenta propia de la app y su carpeta:

```bash
useradd --system --no-create-home MI_APP
mkdir -p /opt/MI_APP/versiones
```

Servicio, en `/etc/systemd/system/MI_APP.service` (ajusta `ExecStart` al comando que arranca tu app):

```
[Unit]
Description=MI_APP
After=network.target

[Service]
User=MI_APP
WorkingDirectory=/opt/MI_APP/actual
ExecStart=/opt/MI_APP/actual/MI_APP
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable MI_APP
```

## Paso 4. Script de publicar

**Por qué:** es lo único que el robot podrá correr como root: desempaca la versión nueva, la activa y reinicia la app.

**Dónde:** en el servidor, en `/usr/local/sbin/MI_APP-publicar`.

```bash
#!/bin/bash
set -euo pipefail
APP=MI_APP
VERSION=$(date +%Y%m%d%H%M%S)
DESTINO=/opt/$APP/versiones/$VERSION
mkdir -p "$DESTINO"
tar -xzf /home/despliegue/subida.tar.gz -C "$DESTINO"
chown -R $APP:$APP "$DESTINO"
ln -sfn "$DESTINO" /opt/$APP/actual
systemctl restart $APP
```

```bash
chmod 755 /usr/local/sbin/MI_APP-publicar
```

Cada versión queda en su carpeta. Para regresar a la anterior, apunta `actual` a ella con `ln -sfn` y reinicia el servicio.

## Paso 5. Crear la llave de despliegue

**Por qué:** el robot necesita su propia llave. No le das la tuya, que entra como root.

**Dónde:** en tu PC (Git Bash o terminal).

```bash
cd ~ && ssh-keygen -t ed25519 -N "" -C MI_APP-github-actions -f MI_APP-actions
```

Crea dos archivos: `MI_APP-actions` (privada, la llave) y `MI_APP-actions.pub` (pública, la cerradura). Va sin frase porque el robot no puede escribirla.

## Paso 6. Crear la cuenta de despliegue

**Por qué:** una cuenta sin root donde entra el robot, con permiso solo para el script del paso 4.

**Dónde:** en el servidor, como root. Pega el contenido de `MI_APP-actions.pub` donde dice `LLAVE_PUBLICA`.

```bash
adduser --disabled-password --gecos "" despliegue
mkdir -p /home/despliegue/.ssh
echo "LLAVE_PUBLICA" > /home/despliegue/.ssh/authorized_keys
chown -R despliegue:despliegue /home/despliegue/.ssh
chmod 700 /home/despliegue/.ssh
chmod 600 /home/despliegue/.ssh/authorized_keys
echo "despliegue ALL=(root) NOPASSWD: /usr/local/sbin/MI_APP-publicar" > /etc/sudoers.d/MI_APP-despliegue
chmod 440 /etc/sudoers.d/MI_APP-despliegue
visudo -c
```

`visudo -c` debe decir que todo está bien. Si marca error, borra el archivo de `/etc/sudoers.d/` antes de salir.

## Paso 7. Sacar la huella del servidor

**Por qué:** el robot la usa para confirmar que se conecta a tu servidor y no a otro.

**Dónde:** en tu PC.

```bash
ssh-keyscan -t ed25519 MI_IP
```

Copia la línea completa que empieza con tu IP.

## Paso 8. Cargar los secretos en GitHub

**Por qué:** el robot necesita la llave privada, la IP y la huella, sin que queden en el código.

**Dónde:** en GitHub, en tu repo: Settings > Secrets and variables > Actions > New repository secret.

- **DESPLIEGUE_CLAVE:** el contenido de la llave privada. Para copiarlo en Windows: `cat ~/MI_APP-actions | clip`
- **SERVIDOR_IP:** `MI_IP`
- **SERVIDOR_HUELLA:** la línea del paso 7.

Luego borra la llave de tu PC, porque ya solo la necesita GitHub:

```bash
rm ~/MI_APP-actions ~/MI_APP-actions.pub
```

No compartas capturas ni copias de la llave privada. Si se filtra, repite los pasos 5, 6 y 8 con una nueva.

## Paso 9. Crear el flujo de GitHub Actions

**Por qué:** es la receta que sigue el robot: compilar, empaquetar, subir y publicar.

**Dónde:** en tu repo, archivo `.github/workflows/publicar.yml`. Cambia el paso “Compilar” por los comandos de tu lenguaje; deben dejar la app lista en una carpeta `salida`.

```yaml
name: Publicar
on:
  push:
    branches: [produccion]
  workflow_dispatch:

jobs:
  publicar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Compilar y probar
        run: ./compilar.sh

      - name: Empaquetar
        run: tar -czf subida.tar.gz -C salida .

      - name: Preparar SSH
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.DESPLIEGUE_CLAVE }}" > ~/.ssh/clave
          chmod 600 ~/.ssh/clave
          echo "${{ secrets.SERVIDOR_HUELLA }}" >> ~/.ssh/known_hosts

      - name: Subir y publicar
        run: |
          scp -i ~/.ssh/clave subida.tar.gz despliegue@${{ secrets.SERVIDOR_IP }}:/home/despliegue/
          ssh -i ~/.ssh/clave despliegue@${{ secrets.SERVIDOR_IP }} sudo /usr/local/sbin/MI_APP-publicar
```

Sube este archivo a `main` como cualquier otro cambio.

## Paso 10. Primera publicación

**Por qué:** crear la rama `produccion` arranca el flujo por primera vez.

**Dónde:** en tu PC, dentro de la carpeta del repo.

```bash
cd RUTA_DE_TU_REPO
git pull && git push origin main:produccion
```

Revisa el avance en la pestaña Actions del repo. Si tu app usa base de datos, corre sus migraciones antes o después de publicar, según cómo las maneje tu framework.

## Cómo se usa de aquí en adelante

Cuando quieras publicar lo que está en `main`:

```bash
git checkout main
git pull
git push origin main:produccion
```

También puedes correrlo a mano en GitHub: Actions > Publicar > Run workflow.

## Problemas comunes

| Lo que ves | Por qué pasa | Qué hacer |
| --- | --- | --- |
| `scp` o `ssh` piden contraseña | No está usando tu llave | Agrega `-i MI_LLAVE` al comando |
| Pide la frase de la llave y luego “password” | La frase no coincidió | Ctrl+C y repite con la frase correcta |
| `fatal: not a git repository` | No estás en la carpeta del repo | Entra con `cd` a la carpeta del proyecto |
| El flujo falla en “Subir y publicar” | Llave, IP o huella mal cargadas | Revisa los tres secretos del paso 8 |
| El sitio no abre con HTTPS | El dominio aún no apunta o Cloudflare está en modo proxy | Revisa el registro A y pon la nube gris |

## Atajo para entrar al servidor

Agrega esto al final de `~/.ssh/config` en tu PC y entras solo con `ssh MI_APP`:

```
Host MI_APP
    HostName MI_IP
    User root
    IdentityFile MI_LLAVE
```
