RDP RemoteApp · RD Web Client · IIS · RADIUS/NPS · AAA en Router Cisco


**Autor:** Roger Rodríguez
**Matrícula:** 2025-0757
**Práctica:** P1

## 📖 Descripción

Laboratorio de red que integra servicios de escritorio remoto de Windows Server con autenticación centralizada RADIUS en un router Cisco, desplegado sobre **EVE-NG**. Cubre:

- **RD Session Host + RemoteApp** — publicación de aplicaciones remotas.
- **RD Web Client** — acceso a esas aplicaciones desde el navegador (HTML5), sin instalar cliente RDP.
- **IIS** — sitio web personalizado, publicado además como una aplicación RemoteApp más.
- **NPS (Network Policy Server)** — servidor RADIUS integrado con Active Directory, con **dos grupos de seguridad** que asignan **nivel de privilegio 15** y **nivel de privilegio 1** en el router.
- **AAA en el router** — autenticación/autorización vía RADIUS con **usuario local de respaldo**, **contraseña de modo privilegiado**, y acceso remoto por **SSH**.

---

## 🗺️ Topología

```
                    Internet (NAT)                          Internet (NAT)
                          │                                       │
                        [e1]                                    [e1]
                          │                                       │
        ┌─────────────────────────┐   Fa0/0        Fa1/0   ┌─────────────────────┐
        │   Windows Server 2016    ├──────────R1──────────┤     Windows 10       │
        │   AD DS · DNS · IIS      │                        │     (Cliente)       │
        │   RDS · NPS (RADIUS)     │  192.168.75.0/29        │                     │
        │   192.168.75.2      [e0] │  192.168.75.8/29    [e0]│   192.168.75.10     │
        └─────────────────────────┘                        └─────────────────────┘
```

| Rol | Dispositivo |
|---|---|
| Servidor RDS / IIS / RADIUS | Windows Server 2016 |
| Router / cliente RADIUS | Cisco 7206VXR (Dynamips) |
| Cliente final | Windows 10 |

## 🌐 Direccionamiento IP

> Calculado en base a los últimos dígitos de la matrícula (**2025-0757** → octeto **75**), con subredes `/29` punto a punto.

| Dispositivo | Interfaz | IP | Máscara | Gateway |
|---|---|---|---|---|
| Windows Server | e0 (→ R1) | `192.168.75.2` | 255.255.255.248 | `192.168.75.1` |
| Windows Server | e1 (→ Internet) | DHCP | — | — |
| Router R1 | Fa0/0 (→ Server) | `192.168.75.1` | /29 | — |
| Router R1 | Fa1/0 (→ Cliente) | `192.168.75.9` | /29 | — |
| Windows 10 | e0 (→ R1) | `192.168.75.10` | /29 | `192.168.75.9` |
| Windows 10 | e1 (→ Internet) | DHCP | — | — |

---

## 📁 Estructura del repositorio

```
.
├── README.md
├── router/
│   └── R1_config.txt              # Config. completa: interfaces, AAA, RADIUS, SSH
├── windows-server/
│   └── setup-server.ps1           # Script de referencia: RD Web Client, AD, NPS
└── docs/
    └── RogerRodriguez_2025-0757_Informe_P1.pdf   # Documentación técnica completa
```

---

## ✅ Checklist de cumplimiento

**Windows Server**
- [x] Servicio de RDP RemoteApp
- [x] Servicio de RDP RemoteApp Web Client
- [x] Página personalizada de IIS
- [x] Página de IIS publicada como RemoteApp
- [x] NPS (RADIUS) — grupo nivel de acceso 15
- [x] NPS (RADIUS) — grupo nivel de acceso 1

**Router**
- [x] Usuario local
- [x] AAA autenticando vía RADIUS
- [x] Contraseña de modo de configuración (`enable secret`)
- [x] `debug aaa authentication`
- [x] `debug aaa authorization`
- [x] `debug radius`
- [x] `show aaa servers`
- [x] `show aaa sessions`

**Cliente**
- [x] Consulta de la página vía RD Web Client / RemoteApp
- [x] Conexión SSH al router autenticada vía RADIUS

---

## 🖥️ Configuración — Windows Server

Resumen de los bloques principales (detalle completo en `windows-server/setup-server.ps1` y en el PDF).

**RD Web Client** — certificado generado por PowerShell con `KeyUsage` explícito (necesario porque el certificado autofirmado de la GUI de IIS no incluye `DigitalSignature`):

```powershell
Install-Module -Name RDWebClientManagement -Force -AcceptLicense
Import-Module -Name RDWebClientManagement
Install-RDWebClientPackage

$cert = New-SelfSignedCertificate -DnsName "localhost","WIN-5OMAN31C247.roger.local" `
  -CertStoreLocation "cert:\LocalMachine\My" `
  -KeyUsage DigitalSignature, KeyEncipherment -KeyLength 2048

New-Item -Path "IIS:\SslBindings\0.0.0.0!443" -Value $cert
Publish-RDWebClientPackage -Type Production -Latest
```

**NPS — grupos y usuarios de prueba:**

```powershell
New-ADGroup -Name "RADIUS-Nivel15" -GroupScope Global -GroupCategory Security -Path "CN=Users,DC=roger,DC=local"
New-ADGroup -Name "RADIUS-Nivel1"  -GroupScope Global -GroupCategory Security -Path "CN=Users,DC=roger,DC=local"

New-ADUser -Name "AdminNet" -SamAccountName "AdminNet" -UserPrincipalName "AdminNet@roger.local" `
  -AccountPassword (ConvertTo-SecureString "Roger123" -AsPlainText -Force) -Enabled $true
New-ADUser -Name "UserNet" -SamAccountName "UserNet" -UserPrincipalName "UserNet@roger.local" `
  -AccountPassword (ConvertTo-SecureString "Roger123" -AsPlainText -Force) -Enabled $true

Add-ADGroupMember -Identity "RADIUS-Nivel15" -Members "AdminNet"
Add-ADGroupMember -Identity "RADIUS-Nivel1"  -Members "UserNet"
```

| Política NPS | Condición | Atributo aplicado |
|---|---|---|
| `Politica-Nivel15` | Grupo `RADIUS-Nivel15` | `Cisco-AV-Pair = shell:priv-lvl=15` |
| `Politica-Nivel1` | Grupo `RADIUS-Nivel1` | `Cisco-AV-Pair = shell:priv-lvl=1` |

> ⚠️ Las políticas por defecto de NPS (*Connections to other access servers* / *Connections to Microsoft RRAS server*) deben quedar **deshabilitadas**; de lo contrario interceptan la solicitud antes que las políticas propias y el RADIUS responde `Access-Reject`.

---

## 🌐 Configuración — Router

Archivo completo: [`router/R1_config.txt`](router/R1_config.txt)

```
hostname R1
interface fa0/0
 ip address 192.168.75.1 255.255.255.248
 no shutdown
interface fa1/0
 ip address 192.168.75.9 255.255.255.248
 no shutdown

username admin privilege 15 secret Roger123
enable secret Roger123

aaa new-model
radius-server host 192.168.75.2 auth-port 1812 acct-port 1813 key Roger123
aaa authentication login default group radius local
aaa authorization exec default group radius local
aaa authorization network default group radius local

ip domain-name roger.local
crypto key generate rsa modulus 1024

line vty 0 4
 login authentication default
 transport input ssh
```

> ℹ️ `radius-server host` solo aparece disponible en la CLI **después** de ejecutar `aaa new-model`.

---

## 🔑 Verificación desde el Cliente

```bash
# Consultar la página del servidor vía RD Web Client
https://192.168.220.138/RDWeb/webclient/

# Conexión SSH autenticada vía RADIUS
ssh -c aes256-cbc AdminNet@192.168.75.1      # → show privilege = Level 15
ssh -c aes256-cbc UserNet@192.168.75.1       # → show privilege = Level 1
```

En el router, con los debugs activos:

```
debug aaa authentication
debug aaa authorization
debug radius

show aaa servers
show aaa sessions
```

| Usuario | Grupo AD | Nivel obtenido |
|---|---|---|
| `AdminNet` | RADIUS-Nivel15 | 15 (acceso completo) |
| `UserNet` | RADIUS-Nivel1 | 1 (acceso limitado) |
| `admin` (local) | — | 15 (respaldo si RADIUS falla) |

---

## 🐞 Incidencias técnicas y solución

| # | Problema | Causa | Solución |
|---|---|---|---|
| 1 | `ERR_SSL_KEY_USAGE_INCOMPATIBLE` en RD Web Client | Certificado autofirmado de la GUI de IIS sin bit `DigitalSignature` | Certificado generado por PowerShell con `-KeyUsage` explícito |
| 2 | RADIUS `Access-Reject` constante | Políticas NPS por defecto con mayor prioridad interceptaban la solicitud | Deshabilitar las políticas *"Connections to other access servers"* y *"...RRAS server"* |
| 3 | Timeout de RADIUS tras cambiar la IP del server | NPS (IAS) cachea las interfaces al iniciar el servicio | `Restart-Service IAS -Force` |
| 4 | `SSH2_UNEXPECTED_MSG` / *no matching cipher* | Cliente SSH moderno vs. imagen IOS antigua (15.5.2T, IOL) | Migración a Cisco 7206VXR + forzar cipher: `ssh -c aes256-cbc` |
| 5 | Cliente sin salida más allá de su subred | Doble ruta 0.0.0.0/0 (Internet con menor métrica) | Ruta persistente: `route -p add 192.168.75.0 mask 255.255.255.248 192.168.75.9 metric 1` |
| 6 | Corrupción de arranque tras saturar disco/RAM del host EVE-NG | Apache2 terminado por OOM-kill, apagado abrupto de las VMs | Liberar espacio, cargar driver `virtio` en WinRE y reparar el arranque |

Detalle extendido de cada incidencia en el informe PDF.

---

## 🔁 Cómo reproducir este laboratorio

1. Levantar en EVE-NG: 1 nodo Windows Server 2016 (Desktop Experience), 1 router Cisco con soporte crypto (`k9`), 1 nodo Windows 10.
2. Direccionar las interfaces según la tabla de [Direccionamiento IP](#-direccionamiento-ip).
3. En el Server: instalar AD DS (nuevo bosque `roger.local`), DNS, IIS, RDS (Session-based deployment) y NPAS.
4. Ejecutar los pasos de `windows-server/setup-server.ps1` (RD Web Client, grupos/usuarios AD, cliente y políticas NPS).
5. Aplicar `router/R1_config.txt` en el router.
6. Verificar según la sección [Verificación desde el Cliente](#-verificación-desde-el-cliente).

---

