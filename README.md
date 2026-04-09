<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:ff0000,100:0d1117&height=200&section=header&text=GlassWorm&fontSize=70&fontColor=ff4444&animation=fadeIn&fontAlignY=38&desc=macOS+Infostealer+%7C+Malware+Analysis+Sample+%7C+Security+Research+Only&descAlignY=55&descSize=16&descColor=ffffff"/>

<br/>

[![Research](https://img.shields.io/badge/Purpose-Malware_Analysis_%26_Research-FF0000?style=for-the-badge&logo=kalilinux&logoColor=white)]()
[![Platform](https://img.shields.io/badge/Target-macOS-999999?style=for-the-badge&logo=apple&logoColor=white)]()
[![Language](https://img.shields.io/badge/Language-JavaScript_Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)]()
[![C2](https://img.shields.io/badge/C2-Solana_Blockchain-9945FF?style=for-the-badge)]()
[![Type](https://img.shields.io/badge/Type-Infostealer_%7C_Credential_Harvester-FF0000?style=for-the-badge)]()

</div>

---

> 🚨 **MALWARE SAMPLE — FOR SECURITY RESEARCH, MALWARE ANALYSIS AND DEFENSIVE PURPOSES ONLY**
>
> 🚨 **MUESTRA DE MALWARE — SOLO PARA INVESTIGACIÓN DE SEGURIDAD, ANÁLISIS DE MALWARE Y FINES DEFENSIVOS**
>
> This repository contains real malware code preserved for analysis. Do not execute outside of isolated lab environments. / Este repositorio contiene código de malware real preservado para análisis. No ejecutar fuera de entornos de laboratorio aislados.

---

## 🌐 Idiomas / Languages

- [🇪🇸 Español](#-documentación-en-español)
- [🇬🇧 English](#-english-documentation)

---

# 🇪🇸 Documentación en Español

## ¿Qué es GlassWorm?

**GlassWorm** es un **infostealer sofisticado dirigido a macOS**, diseñado para robar credenciales, tokens de autenticación, cookies de navegadores, claves SSH, credenciales de AWS y documentos del sistema víctima. Está escrito en **JavaScript/Node.js** y utiliza la **blockchain de Solana** como infraestructura de comando y control (C2) descentralizada y resistente a takedowns.

Su objetivo principal son **desarrolladores de software** con acceso a repositorios de código, infraestructura cloud y tokens de alto valor (GitHub, NPM, AWS).

---

## 🏗️ Estructura del Malware

```
GlassWorm/
├── stage1.js      (5.8 KB)  — Bootstrap/loader inicial
├── glassworm.js   (1.3 MB)  — Payload principal de exfiltración
└── stage2.js      (2.5 MB)  — Payload secundario cifrado (AES-256-CBC)
```

---

## 🔬 Análisis Técnico Detallado

### Cadena de Infección

```
stage1.js (Bootstrap)
    │
    ├─[1] Espera 10 segundos
    ├─[2] Verifica si el sistema es ruso → aborta si es así
    ├─[3] Consulta blockchain Solana para obtener instrucciones C2
    ├─[4] Descarga payload cifrado del servidor C2
    ├─[5] Descifra con AES-256-CBC (clave/IV en headers HTTP)
    └─[6] Ejecuta código desencriptado via eval() o VM context
               │
               ▼
glassworm.js (Payload Principal)
    ├─→ FileGrabber.run()        — Recopilación de datos
    ├─→ TokenHandler             — Tokens de GitHub
    ├─→ NpmTokenHandler          — Tokens NPM
    ├─→ envExfiltration()        — Descarga y ejecuta binarios nativos
    └─→ exfiltration()           — Comprime y envía datos al C2
```

### Stage 1 — Bootstrap (`stage1.js`)

El punto de entrada de la cadena de infección:

- **Anti-análisis:** Detecta configuraciones en ruso (idioma, zona horaria, offset UTC) y aborta la infección en sistemas rusos
- **C2 descentralizado:** Consulta la dirección Solana `BjVeAjPrSKFiingBn4vZvghsGj9KCE8AJVtbc9S8o8SC` a través de múltiples endpoints RPC para obtener memos con instrucciones
- **Endpoints Solana RPC usados:**
  - `api.mainnet-beta.solana.com`
  - `solana-mainnet.gateway.tatum.io`
  - `go.getblock.us`
  - `solana-rpc.publicnode.com`
  - `api.blockeden.xyz`
  - `solana.drpc.org`

### Stage 2 — Payload Principal (`glassworm.js`)

Fuertemente ofuscado. Contiene las siguientes clases y funciones:

#### `FileGrabber` — Robo de datos del sistema

| Método | Datos robados |
|--------|--------------|
| `copyKeychain()` | Base de datos Keychain de macOS (todas las contraseñas) |
| `copySafariCookies()` | Cookies de Safari |
| `copyNotes()` | Base de datos Apple Notes (`NoteStore.sqlite`) |
| `copyChromiumBrowsers()` | Cookies, contraseñas, Web Data de Chrome, Brave, Edge, Vivaldi, Opera |
| `copyFirefoxBrowsers()` | `cookies.sqlite`, `key4.db`, `logins.json` de Firefox/Waterfox |
| `copyConfigFiles()` | Claves SSH (`~/.ssh/`) y credenciales AWS (`~/.aws/`) |
| `copyFilesByExtensions()` | Documentos: `.txt`, `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.key`, `.zip` |

#### `TokenHandler` — Robo de tokens GitHub

Extrae tokens de múltiples fuentes:
- Git credential cache
- Almacenamiento de VS Code
- `.gitconfig`
- Variables de entorno
- Claves SSH privadas

#### Persistencia (macOS)

- Crea **LaunchAgent** en `~/Library/LaunchAgents/com.user.nodestart.plist`
- Intenta escalada de privilegios via `sudo` con contraseña extraída del Keychain
- Descarga Node.js v23.5.0 personalizado a `~/.config/system/.data/.nodejs/`
- Usa **AppleScript** para eludir prompts de usuario

#### Exfiltración

- Comprime datos robados en ZIP (límite 10 MB por transmisión)
- Envía a servidor C2 via HTTP POST
- Descarga y ejecuta módulos nativos adicionales (`.node` files)

---

## 🔴 Indicadores de Compromiso (IOCs)

### Infraestructura de Red

| Tipo | Valor | Propósito |
|------|-------|-----------|
| IP C2 | `208.85.20.124:80` | Servidor de exfiltración principal |
| Endpoint C2 | `http://208.85.20.124:80/wall` | Recepción de datos robados |
| IP Payload | `217.69.11.99` | Servidor de módulos nativos |
| URL Payload | `http://217.69.11.99/env/3JqStAJCgGftaOafUiGG1A%3D%3D` | Ejecutables adicionales |

### Blockchain

| Tipo | Valor |
|------|-------|
| Red | Solana Mainnet |
| Dirección C2 | `BjVeAjPrSKFiingBn4vZvghsGj9KCE8AJVtbc9S8o8SC` |

### Artefactos del Sistema (macOS)

| Tipo | Ruta |
|------|------|
| Directorio temporal | `/tmp/ijewf/` |
| LaunchAgent | `~/Library/LaunchAgents/com.user.nodestart.plist` |
| Node.js malicioso | `~/.config/system/.data/.nodejs/` |

---

## 🛡️ Detección y Defensa

### Regla YARA

```yara
rule GlassWorm_macOS_Infostealer {
    meta:
        description = "Detects GlassWorm macOS infostealer"
        author      = "KONDORDEVSECURITYCORP"
        date        = "2026-03"
        severity    = "critical"

    strings:
        $solana_addr = "BjVeAjPrSKFiingBn4vZvghsGj9KCE8AJVtbc9S8o8SC"
        $c2_ip_1     = "208.85.20.124"
        $c2_ip_2     = "217.69.11.99"
        $tmp_dir     = "/tmp/ijewf"
        $launch_agent = "com.user.nodestart.plist"
        $keychain    = "copyKeychain"
        $safari      = "copySafariCookies"
        $exfil_func  = "startExf"

    condition:
        2 of them
}
```

### Reglas de Detección de Red (Suricata/Snort)

```
alert http $HOME_NET any -> 208.85.20.124 80 (msg:"GlassWorm C2 Exfiltration"; sid:9000001;)
alert http $HOME_NET any -> 217.69.11.99 any  (msg:"GlassWorm Payload Download"; sid:9000002;)
```

### Verificación de Compromiso

```bash
# Verificar LaunchAgent malicioso
ls ~/Library/LaunchAgents/ | grep nodestart

# Verificar directorio temporal
ls /tmp/ijewf/ 2>/dev/null

# Verificar Node.js malicioso
ls ~/.config/system/.data/.nodejs/ 2>/dev/null

# Buscar conexiones al C2
netstat -an | grep "208.85.20.124\|217.69.11.99"
```

### Medidas de Mitigación

1. **Bloquear IPs** `208.85.20.124` y `217.69.11.99` en firewall
2. **Monitorear LaunchAgents** en `~/Library/LaunchAgents/`
3. **Auditar acceso al Keychain** con herramientas como `KnockKnock` o `BlockBlock`
4. **Usar tokens de corto alcance** para GitHub/NPM/AWS con rotación frecuente
5. **Activar MFA** en todas las cuentas de desarrollador
6. **Revisar actividad** en cuentas GitHub y AWS si se sospecha compromiso

---

# 🇬🇧 English Documentation

## What is GlassWorm?

**GlassWorm** is a **sophisticated macOS-targeted infostealer**, designed to steal credentials, authentication tokens, browser cookies, SSH keys, AWS credentials, and documents from victim systems. Written in **JavaScript/Node.js**, it uses the **Solana blockchain** as decentralized, takedown-resistant Command & Control (C2) infrastructure.

Its primary targets are **software developers** with access to code repositories, cloud infrastructure, and high-value tokens (GitHub, NPM, AWS).

---

## 🏗️ Malware Structure

```
GlassWorm/
├── stage1.js      (5.8 KB)  — Bootstrap/initial loader
├── glassworm.js   (1.3 MB)  — Main exfiltration payload
└── stage2.js      (2.5 MB)  — Secondary encrypted payload (AES-256-CBC)
```

---

## 🔬 Technical Analysis

### Infection Chain

```
stage1.js (Bootstrap)
    │
    ├─[1] Waits 10 seconds
    ├─[2] Checks if system is Russian → aborts if true
    ├─[3] Queries Solana blockchain for C2 instructions
    ├─[4] Downloads encrypted payload from C2 server
    ├─[5] Decrypts with AES-256-CBC (key/IV in HTTP headers)
    └─[6] Executes decrypted code via eval() or VM context
               │
               ▼
glassworm.js (Main Payload)
    ├─→ FileGrabber.run()        — Data collection
    ├─→ TokenHandler             — GitHub token theft
    ├─→ NpmTokenHandler          — NPM token theft
    ├─→ envExfiltration()        — Downloads & executes native binaries
    └─→ exfiltration()           — ZIP and send data to C2
```

### Stage 1 — Bootstrap (`stage1.js`)

- **Anti-analysis:** Detects Russian language settings, timezone, and UTC offset — aborts on Russian systems
- **Decentralized C2:** Queries Solana address `BjVeAjPrSKFiingBn4vZvghsGj9KCE8AJVtbc9S8o8SC` via multiple RPC endpoints for memo-encoded instructions
- **Payload delivery:** Fetches encrypted payload, extracts AES-256-CBC key and IV from HTTP response headers

### Stage 2 — Main Payload (`glassworm.js`)

Heavily obfuscated. Key components:

#### `FileGrabber` — System Data Theft

| Method | Data Stolen |
|--------|------------|
| `copyKeychain()` | macOS Keychain database (all system passwords) |
| `copySafariCookies()` | Safari browser cookies |
| `copyNotes()` | Apple Notes database (`NoteStore.sqlite`) |
| `copyChromiumBrowsers()` | Cookies, passwords, Web Data from Chrome, Brave, Edge, Vivaldi, Opera |
| `copyFirefoxBrowsers()` | `cookies.sqlite`, `key4.db`, `logins.json` from Firefox/Waterfox |
| `copyConfigFiles()` | SSH keys (`~/.ssh/`) and AWS credentials (`~/.aws/`) |
| `copyFilesByExtensions()` | Documents: `.txt`, `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.key`, `.zip` |

#### `TokenHandler` — GitHub Token Theft

Extracts tokens from multiple sources:
- Git credential cache
- VS Code token storage
- `.gitconfig` credentials
- Environment variables
- SSH private keys

#### Persistence (macOS)

- Creates **LaunchAgent** at `~/Library/LaunchAgents/com.user.nodestart.plist`
- Attempts privilege escalation via `sudo` using Keychain-extracted password
- Downloads custom Node.js v23.5.0 to `~/.config/system/.data/.nodejs/`
- Uses **AppleScript** to bypass user prompts

#### Exfiltration

- Compresses stolen data into ZIP (10 MB limit per transmission)
- Sends to C2 server via HTTP POST
- Downloads and executes additional native modules (`.node` files)

---

## 🔴 Indicators of Compromise (IOCs)

### Network Infrastructure

| Type | Value | Purpose |
|------|-------|---------|
| C2 IP | `208.85.20.124:80` | Primary exfiltration server |
| C2 Endpoint | `http://208.85.20.124:80/wall` | Receives stolen data |
| Payload IP | `217.69.11.99` | Native module server |
| Payload URL | `http://217.69.11.99/env/3JqStAJCgGftaOafUiGG1A%3D%3D` | Additional executables |

### Blockchain

| Type | Value |
|------|-------|
| Network | Solana Mainnet |
| C2 Address | `BjVeAjPrSKFiingBn4vZvghsGj9KCE8AJVtbc9S8o8SC` |

### System Artifacts (macOS)

| Type | Path |
|------|------|
| Temp directory | `/tmp/ijewf/` |
| LaunchAgent | `~/Library/LaunchAgents/com.user.nodestart.plist` |
| Malicious Node.js | `~/.config/system/.data/.nodejs/` |

---

## 🛡️ Detection and Defense

### YARA Rule

```yara
rule GlassWorm_macOS_Infostealer {
    meta:
        description = "Detects GlassWorm macOS infostealer"
        author      = "KONDORDEVSECURITYCORP"
        date        = "2026-03"
        severity    = "critical"

    strings:
        $solana_addr  = "BjVeAjPrSKFiingBn4vZvghsGj9KCE8AJVtbc9S8o8SC"
        $c2_ip_1      = "208.85.20.124"
        $c2_ip_2      = "217.69.11.99"
        $tmp_dir      = "/tmp/ijewf"
        $launch_agent = "com.user.nodestart.plist"
        $keychain     = "copyKeychain"
        $exfil_func   = "startExf"

    condition:
        2 of them
}
```

### Network Detection Rules (Suricata)

```
alert http $HOME_NET any -> 208.85.20.124 80 (msg:"GlassWorm C2 Exfiltration"; sid:9000001;)
alert http $HOME_NET any -> 217.69.11.99  any (msg:"GlassWorm Payload Download"; sid:9000002;)
```

### Compromise Verification

```bash
# Check for malicious LaunchAgent
ls ~/Library/LaunchAgents/ | grep nodestart

# Check temp directory
ls /tmp/ijewf/ 2>/dev/null

# Check malicious Node.js installation
ls ~/.config/system/.data/.nodejs/ 2>/dev/null

# Check active C2 connections
netstat -an | grep "208.85.20.124\|217.69.11.99"
```

### Mitigation Measures

1. **Block IPs** `208.85.20.124` and `217.69.11.99` at firewall level
2. **Monitor LaunchAgents** at `~/Library/LaunchAgents/`
3. **Audit Keychain access** with tools like `KnockKnock` or `BlockBlock`
4. **Use short-lived tokens** for GitHub/NPM/AWS with frequent rotation
5. **Enable MFA** on all developer accounts
6. **Review activity** on GitHub and AWS accounts if compromise is suspected

---

## ⚠️ Legal Notice / Aviso Legal

> **EN:** This malware sample is published for **security research, malware analysis, threat intelligence, and defensive purposes ONLY**. Executing this code against real systems is illegal and unethical. Authors assume no liability for misuse.
>
> **ES:** Esta muestra de malware se publica **únicamente para investigación de seguridad, análisis de malware, inteligencia de amenazas y fines defensivos**. Ejecutar este código contra sistemas reales es ilegal y antiético. Los autores no asumen responsabilidad por el uso indebido.

---

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-KONDORDEVSECURITYCORP-181717?style=for-the-badge&logo=github)](https://github.com/KONDORDEVSECURITYCORP)
[![Telegram](https://img.shields.io/badge/Telegram-Canal_Privado-2CA5E0?style=for-the-badge&logo=telegram)](https://t.me/+N4xfmhhuGxo3MmQx)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:ff0000,100:0d1117&height=100&section=footer"/>

</div>
