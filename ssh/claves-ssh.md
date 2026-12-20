# Guía para configurar claves SSH

> Los comandos son para PowerShell en Windows. Cambia los marcadores en MAYÚSCULAS por tus datos:
> `NOMBRE` (nombre de la clave), `USUARIO` (usuario del servidor), `IP_DEL_SERVIDOR`, `MI_SERVIDOR` (apodo) y `TU_USUARIO_DE_GITHUB`.

## Qué es SSH

SSH es una forma segura de conectarte a otra computadora por internet y darle órdenes como si estuvieras frente a ella. SFTP usa esa misma conexión para pasar archivos.

En vez de contraseña se usa un par de claves:

- **Clave pública (.pub):** es el candado. Se puede dar a cualquiera y se pega en el servidor.
- **Clave privada (sin .pub):** es la llave. Nunca sale de tu PC ni se comparte.

## Ver tus claves

Las claves viven en la carpeta `.ssh` de tu usuario. Para abrirla en el Explorador:

```powershell
explorer $env:USERPROFILE\.ssh
```

## Crear una clave nueva (en tu PC)

Usa un nombre propio para no reemplazar una clave que ya exista, y un comentario que diga para qué es:

```powershell
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_NOMBRE -C "para qué es esta clave"
```

Si te pregunta `Overwrite`, responde `n`: ya existe una clave con ese nombre.

Para cambiar el comentario de una clave que ya creaste:

```powershell
ssh-keygen -c -C "nuevo comentario" -f $env:USERPROFILE\.ssh\id_ed25519_NOMBRE
```

## Activar SSH/SFTP en un servidor Windows

En el servidor, en PowerShell como administrador:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-NetFirewallRule -Name *ssh*
```

La última línea debe mostrar una regla activa para el puerto 22. Si el proveedor del servidor tiene su propio firewall, hay que abrir ahí también el 22.

## Darle tu clave pública al servidor

En tu PC, muestra la clave pública y copia la línea completa:

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519_NOMBRE.pub
```

Si entras al servidor con un usuario administrador, en el servidor como administrador:

```powershell
notepad C:\ProgramData\ssh\administrators_authorized_keys
```

Pega la línea, guarda, y deja los permisos que exige Windows:

```powershell
icacls.exe "C:\ProgramData\ssh\administrators_authorized_keys" /inheritance:r /grant "*S-1-5-32-544:F" /grant "*S-1-5-18:F"
```

Para revisar que quedó:

```powershell
Get-Content C:\ProgramData\ssh\administrators_authorized_keys
```

## Probar la conexión (desde tu PC)

El usuario sale de correr `whoami` en el servidor:

```powershell
ssh -i $env:USERPROFILE\.ssh\id_ed25519_NOMBRE USUARIO@IP_DEL_SERVIDOR
```

La primera vez escribe `yes` para confiar en el servidor.

## Guardar las claves viejas en un respaldo

Antes de empezar de nuevo, mueve las claves a una carpeta en vez de borrarlas. El archivo `known_hosts` se queda donde está.

```powershell
New-Item -ItemType Directory $env:USERPROFILE\.ssh\respaldo
Move-Item $env:USERPROFILE\.ssh\id_* $env:USERPROFILE\.ssh\respaldo\
```

## Darle un apodo a cada servidor (archivo config)

El archivo `config` en la carpeta `.ssh` guarda, por cada servidor, su dirección, el usuario y la llave que usa. Así te conectas solo con el apodo.

```powershell
New-Item -ItemType File $env:USERPROFILE\.ssh\config
notepad $env:USERPROFILE\.ssh\config
```

Un bloque por servidor. El usuario va sin el `.\` de Windows:

```
Host MI_SERVIDOR
    HostName IP_DEL_SERVIDOR
    User USUARIO
    IdentityFile ~/.ssh/id_ed25519_NOMBRE
```

Para conectarte, escribe el apodo tal como está en `Host`:

```powershell
ssh MI_SERVIDOR
```

Para salir del servidor y volver a tu PC, escribe `exit`.

## No escribir la frase cada vez (ssh-agent)

ssh-agent guarda la llave ya abierta en tu cuenta de Windows, también después de reiniciar. Si alguien copia el archivo de la llave a otra PC, sigue sin servirle sin la frase.

En PowerShell como administrador:

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

En PowerShell normal:

```powershell
ssh-add $env:USERPROFILE\.ssh\id_ed25519_NOMBRE
```

Para que vuelva a pedir la frase:

```powershell
ssh-add -D
```

## Llave para GitHub

Cada servicio usa su propia llave. Esta es para que tu PC suba y baje código de GitHub.

1. Crear la llave:

   ```powershell
   ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_github -C "GitHub TU_USUARIO_DE_GITHUB"
   ```

2. Dársela al agente:

   ```powershell
   ssh-add $env:USERPROFILE\.ssh\id_ed25519_github
   ```

3. Agregar su bloque al `config`, debajo de los demás:

   ```
   Host github.com
       User git
       IdentityFile ~/.ssh/id_ed25519_github
   ```

4. Copiar la pública y pegarla en GitHub, en tu foto > Settings > SSH and GPG keys > New SSH key, con un título que diga qué PC es:

   ```powershell
   Get-Content $env:USERPROFILE\.ssh\id_ed25519_github.pub
   ```

5. Probar. Debe responder `Hi TU_USUARIO_DE_GITHUB`:

   ```powershell
   ssh -T git@github.com
   ```

6. Hacer que Git use el SSH de Windows. Git trae su propio `ssh`, que no ve las llaves del ssh-agent, y por eso `git push` puede fallar con `Permission denied (publickey)` aunque el paso 5 funcione. Se ejecuta una sola vez y vale para todos los repositorios:

   ```powershell
   git config --global core.sshCommand C:/Windows/System32/OpenSSH/ssh.exe
   ```

   Para deshacerlo:

   ```powershell
   git config --global --unset core.sshCommand
   ```

## Guardar las llaves y sus frases en Bitwarden

Cada llave va en Bitwarden con su frase, porque la frase sola no sirve si se pierde el archivo de la llave privada. Nunca en un .txt, en el repositorio ni en un chat.

1. Copiar la llave privada al portapapeles (no se ve nada en pantalla):

   ```powershell
   Get-Content $env:USERPROFILE\.ssh\id_ed25519_NOMBRE | Set-Clipboard
   ```

2. En Bitwarden, Nuevo > Llave SSH. Bitwarden genera una llave nueva sola: hay que reemplazarla con el ícono de subir junto a Clave privada, que pega la del portapapeles. Si pide contraseña, es la frase de esa llave.
3. En Campos personalizados, agregar uno de tipo Oculto llamado Frase, con la frase.
4. Nombre con la llave y la PC, por ejemplo `SSH MI_SERVIDOR (id_ed25519_NOMBRE) PC personal`.
5. Antes de guardar, comparar la huella que da este comando con la Huella digital de Bitwarden. Si no coinciden, quedó la llave que generó Bitwarden: volver al paso 2.

   ```powershell
   ssh-keygen -lf $env:USERPROFILE\.ssh\id_ed25519_NOMBRE.pub
   ```

6. Guardar y copiar cualquier otra cosa para limpiar el portapapeles.

En capturas de pantalla, deja la clave privada oculta con el ojito.
