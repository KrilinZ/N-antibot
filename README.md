<div align="center">

<img src="assets/logo.png" alt="N-antibot: Secure your digital ecosystem" width="300">

# N-antibot

### Corta los bots en tu servidor, cuenta los clics de anuncios que hicieron y prepara la reclamación.

Sin cuentas · sin claves · sin JavaScript en tu web · código abierto (MIT)

[![Versión](https://img.shields.io/github/v/tag/KrilinZ/N-antibot?label=versi%C3%B3n&color=7c3aed&sort=semver)](https://github.com/KrilinZ/N-antibot/releases)
[![CI](https://github.com/KrilinZ/N-antibot/actions/workflows/ci.yml/badge.svg)](https://github.com/KrilinZ/N-antibot/actions/workflows/ci.yml)
[![Pruebas](https://img.shields.io/badge/pruebas-con%20servidores%20reales-22c55e)](#-pruebas)
[![Licencia MIT](https://img.shields.io/github/license/KrilinZ/N-antibot?label=licencia&color=2563eb)](LICENSE)
[![Último cambio](https://img.shields.io/github/last-commit/KrilinZ/N-antibot?label=%C3%BAltimo%20cambio&color=2563eb)](https://github.com/KrilinZ/N-antibot/commits/main)
[![Estrellas](https://img.shields.io/github/stars/KrilinZ/N-antibot?style=flat&label=estrellas&color=f59e0b)](https://github.com/KrilinZ/N-antibot/stargazers)

[![Python 3.9 – 3.14](https://img.shields.io/badge/python-3.9%20%E2%80%93%203.14-3776ab?logo=python&logoColor=white)](#-compatibilidad)
[![Linux · macOS · Windows](https://img.shields.io/badge/Linux%20%C2%B7%20macOS%20%C2%B7%20Windows-probado-0ea5e9)](#-compatibilidad)
[![Dependencias: 0](https://img.shields.io/badge/dependencias-0%20en%20Python%203.11%2B-22c55e)](pyproject.toml)
[![Documentación](https://img.shields.io/badge/documentaci%C3%B3n-ES%20%C2%B7%20EN-8b5cf6)](docs/es/README.md)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-6ba539?logo=openapiinitiative&logoColor=white)](docs/openapi.json)
[![Aportaciones bienvenidas](https://img.shields.io/badge/aportaciones-bienvenidas-ec4899)](CONTRIBUTING.md)

[![Caddy](https://img.shields.io/badge/Caddy-2.x-1f88c0?logo=caddy&logoColor=white)](docs/es/caddy.md)
[![nginx](https://img.shields.io/badge/nginx-1.x-009639?logo=nginx&logoColor=white)](docs/es/nginx.md)
[![Apache](https://img.shields.io/badge/Apache-2.4-d22128?logo=apache&logoColor=white)](docs/es/apache.md)
[![nftables](https://img.shields.io/badge/Linux-nftables-f59e0b?logo=linux&logoColor=white)](docs/es/nftables.md)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-WAF-f38020?logo=cloudflare&logoColor=white)](docs/es/cloudflare.md)
[![Node.js](https://img.shields.io/badge/Node.js-18%20%E2%80%93%2024-339933?logo=nodedotjs&logoColor=white)](docs/es/node-express.md)
[![Next.js](https://img.shields.io/badge/Next.js-middleware-000000?logo=nextdotjs&logoColor=white)](docs/es/vercel-nextjs.md)
[![Google Ads](https://img.shields.io/badge/Google%20Ads-expediente-4285f4?logo=googleads&logoColor=white)](#-dónde-reclamar-los-clics-fraudulentos)

[**Instalar**](#-instalar-en-2-pasos) · [Qué hace](#-qué-hace) · [Guías](docs/es/README.md) · [Informe de anuncios](#-informe-bots-y-clics-de-anuncios) · [Dónde reclamar](#-dónde-reclamar-los-clics-fraudulentos) · [API](#-api-de-datos) · [Cambios](CHANGELOG.md)

🇪🇸 Español · [🇬🇧 English](README.en.md)

<br>

<img src="assets/demo.svg" alt="N-antibot se instala con dos comandos y después informa de los clics de anuncios hechos por bots" width="860">

</div>

---

> [!NOTE]
> **🆕 Novedad en la 0.12.0 (29-nov-2026): el `Accept` de Chrome con nombre de Safari o Firefox.** Solo Chromium pide
> «signed exchanges»: el `Accept` de sus páginas acaba en `application/signed-exchange;v=b3;q=0.7`. Safari y Firefox no
> lo mandan nunca. Con `borrowed_accept = true` se corta el «Safari» o el «Firefox» que lo trae: un programa que se
> quedó con las cabeceras de Chrome y solo cambió el nombre. Salió del registro real de una tienda, horas después de
> cortar a sus falsos Chrome: 3.705 peticiones desde 1.930 IP en 32 horas, ninguna cargó un script ni trajo cookie.
> Los Safari y Firefox de verdad del mismo registro (4.820 peticiones) no lo mandaron nunca.
> [El Accept prestado](docs/es/navegadores-falsos.md#el-accept-prestado) · [Todos los cambios](CHANGELOG.md)
>
> **En la 0.11.0: `Sec-Ch-Ua` de otra versión.** Chrome añade a `Sec-Ch-Ua` una marca inventada que sale de su versión
> (la 154 escribe siempre `"Not A(Brand";v="99"`). Con `client_hints = true` se corta el «Chrome» que la trae de otra
> versión. [Client hints](docs/es/navegadores-falsos.md#client-hints)
>
> **🆕 Novedad en la 0.10.0 (26-nov-2026): reglas de idioma.** Un «Chrome» que manda el idioma como lo escribe
> Firefox (`en-US,en;q=0.5`) y sin `Sec-Ch-Ua` se corta con el preset `chrome-language-not-from-chrome`. Con
> `languages` cortas los idiomas fijos de un kit de raspado (solo si además falta `Sec-Fetch-Mode`, así que un
> visitante real en ese idioma entra), y con `block_languages`, si tú lo decides, todo un idioma. `HeadlessChrome`
> (tus pruebas con Playwright) ya no se corta. Salió del tráfico real de una tienda: 872 peticiones de 260 IP en un día.
> [Idiomas](docs/es/navegadores-falsos.md#idiomas) · [Todos los cambios](CHANGELOG.md)
>
> **🆕 Novedad en la 0.9.0 (26-nov-2026): bots que se hacen pasar por Chrome.** Los que alquilan proxies
> residenciales (una IP de casa distinta en cada petición) no caen en ninguna lista de redes. Ahora N-antibot los
> reconoce por cómo hablan: un «Chrome» que va por HTTP/1.1 a una web HTTPS, que no manda las cabeceras `Sec-Fetch-*`
> ni `Sec-Ch-Ua` que manda cualquier Chrome real, con una huella de cabeceras fija, con una versión que Google aún no
> ha publicado o con spam de referer. Googlebot, Bingbot, GPTBot, ChatGPT y las demás IA nunca se cortan: por nombre,
> por dirección oficial y con `n-antibot ai-check` para comprobarlo.
> [Cómo se activa](#️-bots-que-se-hacen-pasar-por-un-navegador) · [Todos los cambios](CHANGELOG.md)

## ⚡ Instalar en 2 pasos

En el servidor de tu web (Caddy, nginx o Apache):

```bash
curl -fsSL https://raw.githubusercontent.com/KrilinZ/N-antibot/main/install.sh | sudo sh
```

```bash
sudo n-antibot install --site example.com --check-url https://example.com
```

```console
n-antibot: found example.com in /etc/caddy/Caddyfile (caddy)
n-antibot: server: caddy, configuration: /etc/caddy/Caddyfile, file: /etc/caddy/n-antibot.caddy
n-antibot: add 1 line: import /etc/caddy/n-antibot.caddy
n-antibot: backup in /var/backups/n-antibot/20261112-233030
n-antibot: caddy reloaded
n-antibot: ok   browser    -> 200
n-antibot: ok   Googlebot  -> 200
n-antibot: ok   curl       -> 200
n-antibot: ok   Bytespider -> closed (expected closed)
n-antibot: installed: example.com is protected
```

| Paso | Qué hace | Si algo falla |
|---|---|---|
| 1. El script | Instala el comando `n-antibot` en su propio entorno (`/opt/n-antibot`), sin tocar el Python del sistema. Solo necesita Python 3.9 o superior. | No cambia nada más |
| 2. `n-antibot install` | Encuentra tu web en la configuración del servidor, hace copia, añade **una línea**, valida con el propio servidor, recarga y comprueba en vivo que un navegador y Google entran y un robot no. | Lo deja todo como estaba |

| ¿Quieres…? | Comando |
|---|---|
| Ver qué haría, sin tocar nada | `sudo n-antibot install --site example.com --dry-run` |
| Quitarlo | `sudo n-antibot install --site example.com --uninstall` |
| Decirle tú el servidor y el archivo | `sudo n-antibot install nginx --site example.com --config-file /etc/nginx/sites-enabled/example` |
| Usar tu propia configuración | `sudo n-antibot install -c n-antibot.toml --site example.com` |
| Cortar en el cortafuegos de Linux | `sudo n-antibot install nftables` |
| Leer el script antes de ejecutarlo | [install.sh](install.sh) (60 líneas) |

¿Sin acceso de administrador, o tu web va por Cloudflare, Vercel o Node? Mira las
[guías por tecnología](#-guías-por-tecnología-y-por-caso).

## ✨ Qué hace

<table>
<tr>
<td width="33%" valign="top">

### 🛡️ Corta los bots

Redes de centros de datos, programas de raspado y falsos Chrome de proxies residenciales se quedan sin respuesta. Google, Bing, las IA y tus clientes entran igual.

</td>
<td width="33%" valign="top">

### 💶 Cuenta los clics falsos

Lee los registros de tu servidor y te dice cuántos clics de anuncios de pago los hizo un bot.

</td>
<td width="33%" valign="top">

### 📁 Prepara la reclamación

Un expediente por plataforma con lo que pide cada una: GCLID, IP, navegador, campaña, plazo y el texto para pegar.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### ⚡ Se instala solo

Dos comandos. Hace copia, valida, recarga, comprueba en vivo y, si algo falla, lo deja como estaba.

</td>
<td width="33%" valign="top">

### 🔌 API de datos

`n-antibot serve`: los mismos datos en JSON para tu panel o tus alertas. Solo lectura, con clave y OpenAPI.

</td>
<td width="33%" valign="top">

### 🌍 Donde esté tu web

Caddy, nginx, Apache y `.htaccess`, el cortafuegos de Linux, Cloudflare, Node.js y Next.js.

</td>
</tr>
</table>

<table align="center">
<tr><td align="center"><b>7</b><br><sub>tecnologías</sub></td><td align="center"><b>6</b><br><sub>plataformas de anuncios documentadas</sub></td><td align="center"><b>170+</b><br><sub>pruebas, con servidores reales</sub></td><td align="center"><b>14</b><br><sub>combinaciones probadas en cada cambio</sub></td><td align="center"><b>0</b><br><sub>dependencias (Python 3.11+)</sub></td><td align="center"><b>2</b><br><sub>idiomas</sub></td></tr>
</table>

## 📚 Índice

<table>
<tr>
<td valign="top">

**Empezar**

- [Instalar en 2 pasos](#-instalar-en-2-pasos)
- [Qué hace](#-qué-hace)
- [Por qué existe](#-por-qué-existe)
- [Las IA siempre pueden leer tu web](#-las-ia-siempre-pueden-leer-tu-web)
- [Bots que se hacen pasar por un navegador](#️-bots-que-se-hacen-pasar-por-un-navegador)
- [N-antibot y PerimeterX](#-n-antibot-y-perimeterx)
- [Qué bloquea y qué no](#️-qué-bloquea-y-qué-no)
- [Cómo funciona](#️-cómo-funciona)
- [Guías por tecnología y por caso](#-guías-por-tecnología-y-por-caso)

</td>
<td valign="top">

**Usar**

- [Bots de anuncios](#-bots-de-anuncios)
- [Informe: bots y clics de anuncios](#-informe-bots-y-clics-de-anuncios)
- [Dónde reclamar los clics fraudulentos](#-dónde-reclamar-los-clics-fraudulentos)
- [API de datos](#-api-de-datos)
- [Instalación a mano](#-instalación)
- [Mantener las listas al día](#-mantener-las-listas-al-día)
- [Comprobar que funciona](#-comprobar-que-funciona)
- [Quitarlo](#-quitarlo)

</td>
<td valign="top">

**Referencia**

- [Configuración](#-configuración)
- [Listas incluidas](#-listas-incluidas)
- [Comandos](#️-comandos)
- [Uso desde Python](#-uso-desde-python)
- [Requisitos](#-requisitos)
- [Compatibilidad](#-compatibilidad)
- [Pruebas](#-pruebas)
- [Límites](#-límites-lo-que-n-antibot-no-hace)
- [Preguntas frecuentes](#-preguntas-frecuentes)
- [Hoja de ruta](#️-hoja-de-ruta)
- [Estructura](#️-estructura-del-proyecto)
- [Contribuir](#-contribuir)

</td>
</tr>
</table>

## 💡 Por qué existe

Los servicios comerciales contra bots funcionan bien, pero muchos exigen contrato, se pagan por peticiones y no
siempre se pueden poner delante de cualquier servidor. Para una
tienda o una web pequeña, lo que más duele casi siempre es mucho más simple: **tráfico de centros de datos que nunca
va a comprar nada** y **raspadores que ni siquiera disimulan su nombre**.

N-antibot corta justo eso, con tres principios:

| Principio | Qué significa |
|---|---|
| **Nada que contratar** | Sin cuentas, sin claves de API, sin JavaScript en tu web y sin dependencias de Python (en 3.9 y 3.10 se instala sola `tomli`, para leer la configuración). |
| **No romper la web** | Buscadores, robots de IA, navegadores reales, `curl` y tus webhooks nunca se tocan. La configuración se rechaza si una regla tuya pudiera cortar a un navegador o a Google. |
| **Todo o nada** | Si falla la descarga de rangos no se escribe ningún archivo. El instalador hace copia, valida, recarga, comprueba en vivo y vuelve atrás solo si algo no cuadra. |

## 🤖 Las IA siempre pueden leer tu web

N-antibot no interfiere con ChatGPT, Claude, Perplexity, Gemini, Copilot ni con los buscadores. Está hecho para
cortar bots sin valor **sin perder visibilidad en las respuestas de las IA** (GEO).

| Garantía | Cómo se cumple |
|---|---|
| **Por nombre** | Ningún rastreador de IA está en las listas por defecto. Si una regla tuya pudiera cortar a GPTBot, ClaudeBot, PerplexityBot y demás, la configuración se rechaza. |
| **Por dirección** | Los operadores publican desde qué direcciones rastrean. N-antibot descarga esas listas oficiales y **nunca corta esas direcciones**, aunque estén dentro de una nube que hayas bloqueado. |
| **Sin trampa** | Va por dirección, no por nombre: un raspador que diga llamarse GPTBot no se cuela por ahí. |
| **Comprobable** | `n-antibot ai-check` te dice, con los datos de hoy, si tu configuración corta a alguno. Sale con código `1` si es así, para usarlo en tu integración continua. |

```console
$ n-antibot ai-check
AI crawlers and search engines with this configuration
  ok   GPTBot                 OpenAI       none of its 18 ranges is in a network you block
  ok   OAI-SearchBot          OpenAI       none of its 39 ranges is in a network you block
  ok   ChatGPT-User           OpenAI       none of its 237 ranges is in a network you block
  ok   PerplexityBot          Perplexity   none of its 13 ranges is in a network you block
  ok   Googlebot              Google       none of its 317 ranges is in a network you block
  ok   bingbot                Microsoft    none of its 29 ranges is in a network you block
  ok   Applebot               Apple        none of its 24 ranges is in a network you block
  ok   ClaudeBot              Anthropic    passes by name; there is no address list for it, so it is not kept open by address
  ...
None is cut off.
```

**Por qué importa el blindaje por dirección.** Comprobado con las listas oficiales del 13-nov-2026: con la
configuración por defecto, ninguna dirección de estos rastreadores cae en una red bloqueada. Pero si bloqueas nubes
enteras (Amazon, Google Cloud…), sin blindaje cortarías los 13 rangos de PerplexityBot, los 5 de CCBot y 23 de los
317 de Googlebot. Con el blindaje, que viene activado, siguen abiertos.

| Rastreador | Operador | Lista oficial de direcciones |
|---|---|:---:|
| GPTBot, OAI-SearchBot, ChatGPT-User | OpenAI | ✅ |
| PerplexityBot, Perplexity-User | Perplexity | ✅ |
| Googlebot, rastreadores especiales y los que lanzan los usuarios (Gemini, NotebookLM) | Google | ✅ |
| bingbot (también alimenta a Copilot) | Microsoft | ✅ |
| Applebot | Apple | ✅ |
| MistralAI-User | Mistral | ✅ |
| CCBot | Common Crawl | ✅ |
| DuckAssistBot, DuckDuckBot | DuckDuckGo | ✅ |
| ClaudeBot, Claude-User, Claude-SearchBot | Anthropic | Solo por nombre |
| meta-externalagent, meta-externalfetcher | Meta | Solo por nombre |
| Amazonbot | Amazon | Solo por nombre |

Los marcados «solo por nombre» pasan siempre por su nombre, pero N-antibot no tiene una lista de sus direcciones:
si bloqueas la nube desde la que rastrean, quedarían cortados. Con la configuración por defecto no ocurre.

¿Quieres lo contrario, que las IA no lean tu web? Hay que decirlo dos veces, para que nunca sea por accidente:
`protect = false` en `[ai]` y el preset `ai-training`. Ver [el caso](docs/es/casos.md#-sin-robots-de-ia).

## 🕵️ Bots que se hacen pasar por un navegador

Hay raspadores que alquilan **proxies residenciales**: cada petición sale de una conexión de casa distinta, en
cualquier país, con un `User-Agent` de Chrome. Ninguna lista de redes los para. Lo que los delata es cómo hablan, y
eso es lo que miran las reglas de `[stealth]` (todas opcionales, desactivadas por defecto).

**Un caso real.** En un registro de accesos de 38 minutos de noviembre de 2026, un mismo raspador hizo 138 peticiones
desde 136 IP distintas, cada una a una página distinta. Siempre «Chrome» en Windows (versiones 123 a 154, todas
antiguas: la estable era la 159), siempre por HTTP/1.1, con `Accept-Language` fijo `zh-CN,zh;q=0.9,en;q=0.8`,
`Accept-Encoding: gzip` a secas, `Connection: close` y **ninguna** de las cabeceras `Sec-Fetch-*` ni `Sec-Ch-Ua`.

| Señal | Por qué delata | Regla |
|---|---|---|
| Chrome que no manda `Sec-Fetch-Mode` ni `Sec-Ch-Ua` a una web HTTPS | Todo Chrome, Edge, Opera o Brave las manda (Fetch Metadata desde Chrome 76, client hints desde Chrome 89) | `chrome-without-fetch-metadata` |
| Chrome por HTTP/1.x a una web HTTPS, sin `Sec-Fetch-Mode` | Un Chrome real negocia HTTP/2 o HTTP/3 si el servidor lo ofrece, y siempre manda `Sec-Fetch-Mode` | `chrome-http1-without-fetch-metadata` |
| La huella exacta del caso real | HTTP/1.x + ese `Accept-Language` + sin `Sec-Fetch-Mode` | `residential-proxy-zh` |
| Chrome con el idioma escrito como Firefox (`en-US,en;q=0.5`) y sin `Sec-Ch-Ua` | Chrome escribe el idioma siempre igual (`q=0.9`, `0.8`…) y manda `Sec-Ch-Ua`: son cabeceras prestadas de otra herramienta | `chrome-language-not-from-chrome` |
| El idioma fijo de un kit de raspado, sin `Sec-Fetch-Mode` | Los valores exactos que tú pongas, por cualquier protocolo; un visitante real en ese idioma manda `Sec-Fetch-Mode` y entra | `languages = [...]` |
| Todo un idioma (decisión tuya) | Corta también a las personas que navegan en ese idioma; buscadores e IA pasan | `block_languages = [...]` |
| Un `Sec-Ch-Ua` de otra versión de Chrome | Chrome escribe en `Sec-Ch-Ua` una marca inventada que sale de su versión; un bot que copia las cabeceras y cambia el número la trae equivocada | `client_hints = true` |
| El `Accept` de Chrome en un Safari o un Firefox | Solo Chromium pide «signed exchanges» (`application/signed-exchange`) en su `Accept`; Safari y Firefox no lo mandan nunca: es un programa con las cabeceras de Chrome y otro nombre | `borrowed_accept = true` |
| Una versión de Chrome que aún no existe | Más nueva que la Canary de hoy (se lee cada día de la API oficial de versiones de Google) | `future_chrome = true` |
| Spam de referer | Dominios que tú pongas, también dentro de una redirección como `google.com/url?q=http://dominio/` | `referers = [...]` |
| Tu propia huella | Protocolo, HTTPS, cabeceras con valor exacto, cabeceras que faltan, Chrome con N versiones de retraso | `[[stealth.fingerprint]]` |

En aquel registro, la firma `chrome-http1-without-fetch-metadata` cazó las 138 peticiones del raspador y
**ninguna** de robots buenos ni de visitantes reales.

```toml
[stealth]
presets = ["chrome-http1-without-fetch-metadata", "chrome-without-fetch-metadata", "residential-proxy-zh"]
future_chrome = true
referers = ["spam.example"]

# Una huella tuya: se corta solo si se cumplen TODAS las condiciones que pongas.
[[stealth.fingerprint]]
name = "chrome-viejo-http1"
protocols = ["http/1.1"]
https = true
missing = ["Sec-Fetch-Mode"]
chrome_behind = 8            # Chrome con más de 8 versiones de retraso sobre la estable de hoy
```

| Garantía | Cómo se cumple |
|---|---|
| **Los buscadores y las IA nunca se cortan** | Un `User-Agent` que se declara robot o herramienta (`bot`, `crawl`, `spider`, `compatible;`, `Google`, `Bing`, `GPTBot`, `ChatGPT`, `Claude`, `Perplexity`, `Lighthouse`, `Preview`…) no lo corta ninguna regla. Además, con `[ai] protect` las direcciones oficiales de las IA y los buscadores quedan fuera de estas reglas. |
| **Los agentes firmados pasan** | Una petición con `Signature-Agent` (Web Bot Auth, como el agente de ChatGPT) no la corta ninguna regla. |
| **Ninguna regla puede cortar a una persona** | Al cargar la configuración se prueba cada regla contra peticiones de navegadores reales: Chrome por HTTP/2 y HTTP/3, Chrome detrás de un proxy corporativo por HTTP/1.1 (también en chino), Chrome por HTTP sin cifrar, Edge, Android, Mac, Safari y Firefox. Si alguna se cortara, la configuración se rechaza y dice cuál. |
| **Comprobable** | `n-antibot ai-check` prueba 29 robots buenos (Googlebot en sus variantes, Storebot, AdsBot, GoogleOther, Google-Read-Aloud, PageSpeed, Bingbot, MicrosoftPreview, GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Applebot…) mandando justo lo que buscan tus reglas. `n-antibot test-request` prueba una petición tuya. |

```console
$ n-antibot ai-check -c n-antibot.toml
...
Search engines and AI crawlers against your fingerprint rules ([stealth]), in the worst case
  ok   Googlebot                      passes by name, even sending everything the 4 rules look for
  ok   GoogleOther                    passes by name, even sending everything the 4 rules look for
  ok   bingbot                        passes by name, even sending everything the 4 rules look for
  ok   GPTBot                         passes by name, even sending everything the 4 rules look for
  ok   ChatGPT-User                   passes by name, even sending everything the 4 rules look for
  ...
None is cut off.

$ n-antibot test-request -c n-antibot.toml --protocol HTTP/1.1 -H "Accept-Language: zh-CN,zh;q=0.9,en;q=0.8" \
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/144.0.0.0 Safari/537.36"
BLOCKED by fingerprint rule 'chrome-http1-without-fetch-metadata'
```

> [!IMPORTANT]
> Las reglas de protocolo y de HTTPS miran **la conexión que llega a tu servidor**. Si delante hay un CDN o un
> balanceador que habla HTTP/1.1 con tu servidor, usa solo reglas sin `protocols` ni `https`, o ponlas en el propio
> CDN. En HTTP sin cifrar no se puede distinguir a un Chrome real (no manda esas cabeceras), así que no se corta nada:
> redirige a HTTPS.

Dónde funciona: Caddy, nginx, Apache, Cloudflare (las versiones de Chrome usan `matches`, que pide plan Business o
Enterprise; el resto usa `contains`) y el middleware de Node. No con nftables: el cortafuegos no ve las cabeceras.
El informe (`n-antibot report`) cuenta estas peticiones como `fingerprint` con los registros JSON de Caddy, que traen
las cabeceras; con los registros «combined» de nginx y Apache solo puede aplicar el spam de referer y las versiones.
Guía completa: [docs/es/navegadores-falsos.md](docs/es/navegadores-falsos.md).

## 🥊 N-antibot y PerimeterX

PerimeterX (hoy **HUMAN Bot Defender**) es la referencia comercial contra bots. N-antibot **no hace lo mismo**: resuelve
gratis, y en dos comandos, la parte del problema que no necesita un servicio así. Esta es la comparación, con lo
que dice [la documentación de HUMAN](https://docs.humansecurity.com/applications/bd-overview) y lo que hace este código.

| | N-antibot | HUMAN Bot Defender (antes PerimeterX) |
|---|---|---|
| **Cómo decide** | Por listas: la red de la que viene la visita (ASN) y el nombre con el que se presenta (`User-Agent`) | Huella del dispositivo, comportamiento y modelos predictivos, según su documentación |
| **JavaScript en tu web** | Ninguno | Un fragmento que carga su sensor en el navegador del visitante |
| **Dónde se decide** | En tu servidor, sin consultar a nadie | En su nube: su pieza en tu servidor consulta a su detector |
| **Bots desde centros de datos** | ✅ Los corta | ✅ |
| **Raspadores y escáneres que dicen su nombre** | ✅ Los corta | ✅ |
| **Bots que imitan a una persona desde una conexión doméstica** | ❌ No los detecta | ✅ Para eso está diseñado |
| **Clics de anuncios hechos por bots, con expediente para reclamar** | ✅ Incluido | No comprobado |
| **Código** | Abierto (MIT): puedes leer cada regla | Producto comercial |
| **Coste** | Gratis | De pago |
| **Datos de tus visitantes** | No salen de tu servidor | Su sensor envía datos del navegador a su nube para analizarlos |

**En una frase:** si lo que te llega son servidores en la nube y raspadores que ni disimulan, N-antibot los para hoy
y sin pagar. Si te atacan bots que se comportan como personas desde conexiones domésticas, necesitas un servicio
como PerimeterX; N-antibot no los ve, y lo dice en [sus límites](#-límites-lo-que-n-antibot-no-hace).

## 🛡️ Qué bloquea y qué no

| Visita | Por defecto | Cómo cambiarlo |
|---|:---:|---|
| Tencent Cloud (AS132203, AS45090) | ⛔ cortada | `[networks] presets` |
| Alibaba Cloud, Huawei Cloud | ✅ pasa | añade `alibaba-cloud`, `huawei-cloud` |
| Clics de anuncios desde centros de datos (Amazon, Google Cloud, OVH, Hetzner y otras nueve nubes) | ✅ pasa, y el informe lo cuenta como bot | `[ads] cut = true` los corta |
| Cualquier otra red (por ASN o por rango) | ✅ pasa | `[networks] asns` y `block` |
| Bytespider, MJ12bot, DotBot, BLEXBot, PetalBot, MegaIndex, SeekportBot | ⛔ cortada | `[robots] presets` / `allow` |
| python-requests, python-urllib, Go-http-client, Scrapy, aiohttp, libwww-perl | ⛔ cortada | `[robots] allow` |
| zgrab, masscan, Nuclei, sqlmap, Nikto | ⛔ cortada | `[robots] allow` |
| AhrefsBot, SemrushBot y otras herramientas SEO | ✅ pasa | añade el preset `seo-tools` |
| GPTBot, ChatGPT, ClaudeBot, PerplexityBot y demás IA | ✅ pasa siempre, por nombre y por dirección oficial | solo con `[ai] protect = false` y el preset `ai-training` |
| Googlebot, Bingbot, DuckDuckBot, Yandex, Applebot | ✅ pasa siempre | no se puede bloquear por error |
| Chrome, Safari, Firefox, móviles | ✅ pasa siempre | no se puede bloquear por error |
| Falsos Chrome desde proxies residenciales (sin `Sec-Fetch-*`, HTTP/1.1, huella fija, versión imposible) | ✅ pasa | `[stealth]` los corta ([cómo](#️-bots-que-se-hacen-pasar-por-un-navegador)) |
| Spam de referer | ✅ pasa | `[stealth] referers` |
| `curl`, `wget` | ✅ pasa siempre | son tus herramientas de comprobación |
| Rutas excluidas (`/.well-known/*` y las que añadas) | ✅ pasa siempre | `[paths] exclude` |

> [!IMPORTANT]
> Los robots de IA pasan por defecto a propósito: si quieres que tu web aparezca en las respuestas de ChatGPT,
> Claude o Perplexity (GEO), no los bloquees.

## ⚙️ Cómo funciona

```mermaid
flowchart LR
    A[n-antibot.toml<br/>tu configuración] --> B[n-antibot generate]
    R[(RIPEstat<br/>datos públicos de BGP)] -->|rangos por ASN| B
    P[Listas incluidas<br/>redes y robots] --> B
    B -->|une, quita duplicados,<br/>resta lo permitido| C{Formato}
    C --> D[n-antibot.caddy]
    C --> E[n-antibot.conf · nginx]
    C --> F[Apache · nftables ·<br/>Cloudflare · JSON]
    D --> G[install/caddy.sh<br/>copia · validate · reload ·<br/>comprobación · vuelta atrás]
```

1. **Descarga los rangos** que anuncia cada sistema autónomo (ASN) desde [RIPEstat](https://stat.ripe.net/), que
   publica datos de BGP sin necesidad de cuenta. Hay límite de tiempo, reintentos con espera creciente y validación
   de la respuesta.
2. **Agrupa** los rangos (une los contiguos, elimina los contenidos en otros) y **resta** los que tú marques como
   permitidos.
3. **Genera** el archivo para tu servidor. En cada petición, el servidor mira la IP y el `User-Agent`; si coincide y
   la ruta no está excluida, **cierra la conexión sin responder**. El bot no recibe ni un error: no gasta tu ancho
   de banda ni llega a tu aplicación.

<details>
<summary><b>El detalle de Caddy que más cuesta descubrir</b></summary>

En Caddy, un `handle @matcher` con matcher con nombre se ordena **detrás** de los `handle /ruta/*`. Si tu web tiene
`handle /product/*` o `handle /api/*`, un bloqueo escrito como `handle @bots { abort }` nunca llegaría a esas rutas.

N-antibot lo resuelve con dos pasos: un `rewrite` (que Caddy ejecuta antes que cualquier `handle`) lleva la petición
a una ruta privada, y un `handle` de **ruta exacta** (que gana a los de prefijo) la aborta:

```caddyfile
rewrite @nAntibotNet /__n_antibot_blocked
rewrite @nAntibotAgent /__n_antibot_blocked
handle /__n_antibot_blocked {
	abort
}
```

Las pruebas arrancan un Caddy real con `handle /product/*` y comprueban que el corte llega también ahí.
</details>

## 🎯 Bots de anuncios

Los bots que hacen clic en tus anuncios suelen salir de servidores en la nube, no de casas. N-antibot los trata en
tres niveles:

| Nivel | Qué hace | Cómo |
|---|---|---|
| **1. Contarlos** (siempre) | El informe marca como bot todo clic de pago que venga de un centro de datos: Amazon, Google Cloud, OVH, Hetzner, DigitalOcean y ocho nubes más. Aunque esa nube no esté bloqueada. | `n-antibot report` |
| **2. Reclamarlos** | Un expediente por plataforma con lo que pide cada una. | `n-antibot report --claim-dir` |
| **3. Cortarlos** (opcional) | El servidor corta **solo los clics de anuncios** que vengan de esas nubes. El resto del tráfico de esas redes sigue pasando. | `[ads] cut = true` |

```toml
[ads]
cut = true                      # corta en el servidor los clics de pago que vengan de centros de datos
networks = ["aws", "ovh"]       # opcional: por defecto, todas las nubes incluidas
asns = ["AS64500"]              # opcional: otras redes de servidores
```

Un clic de anuncio se reconoce por su identificador en la dirección: `gclid`, `gbraid`, `wbraid`, `msclkid`,
`ttclid`, `twclid` o `li_fat_id`.

> [!WARNING]
> **Cortar no evita el cobro**: el clic ya ocurrió en la plataforma. Cortarlo sirve para que ese bot no cuente como
> visita, no dispare conversiones falsas ni entre en tus públicos de remarketing. El dinero se recupera reclamando.
> Y tiene un coste: una persona real que navegue con una VPN alojada en una de esas nubes vería la página cortada
> después de haber pagado tú su clic. Por eso viene desactivado.

Medido en Caddy con todas las nubes cargadas (unos 12.700 rangos): una petición normal tarda lo mismo con la regla
que sin ella (0,06 ms), y un clic de anuncio, 0,05 ms más.

## 📊 Informe: bots y clics de anuncios

`n-antibot report` lee los registros de acceso de tu servidor (Caddy, nginx o Apache) y te dice cuántas visitas son
de bots y **cuántos clics de anuncios de pago los hizo un bot**, con un CSV (fecha, IP, navegador y `gclid`) que es
justo lo que pide Google para investigar clics no válidos y abonarlos.

```console
$ n-antibot report /var/log/nginx/access.log* --since 2026-10-01 --csv clics-bots.csv
Bots
  Requests from bots: 3 (50.0%) from 2 IPs
    cut off:  2
    served:   1   <- N-antibot is not stopping these yet
Paid ad clicks
  google: 4 clicks
    bots:        3 (75.0%)  [blocked network 2, robot 1, data center 0]
    suspicious:  0 (0.0%)  [repeated IP 0, no resources 0]
    clean:       1
  ...
n-antibot: 4 ad clicks written to clics-bots.csv
```

> [!WARNING]
> Cortar al bot no evita el cobro: el clic se produce en Google antes de llegar a tu web. El dinero se recupera
> reclamando, y para eso es el CSV.

Guía completa: [docs/es/informe-anuncios.md](docs/es/informe-anuncios.md).

## 💶 Dónde reclamar los clics fraudulentos

Lo que dice la documentación oficial de cada plataforma, leída el 12-nov-2026. Las plataformas cambian sus normas:
abre la fuente antes de reclamar.

| Plataforma | Dónde se reclama | Plazo | Qué pide | Qué puedes esperar |
|---|---|---|---|---|
| **Google Ads** | [Formulario de calidad de clics](https://support.google.com/google-ads/contact/click_quality) | Últimos 60 días | Fechas; campañas y grupos de anuncios; palabras clave; registros del servidor con IP, navegador y GCLID; por qué es sospechoso | Lo revisan especialistas y avisan por correo. Si encuentran más tráfico no válido, avisan del abono. No confirman clic a clic. [Fuente](https://support.google.com/google-ads/answer/11182074) |
| **Microsoft Advertising** (Bing) | [Soporte](https://go.microsoft.com/fwlink?LinkId=398371), diciendo que es un problema de «invalid clicks» | Mejor en 30 días; pasados 60 no investigan | Grupo de anuncios y su número; ID del anuncio y palabras clave; fechas; qué ves en tus informes o registros; una muestra del registro si la piden | Intentan resolver en 9 días y recomiendan el reembolso si el tráfico es no válido. [Fuente](https://help.ads.microsoft.com/#apex/ads/en/60220/0) |
| **LinkedIn Ads** | [Soporte de Marketing Solutions](https://www.linkedin.com/help/lms/ask), por escrito | 90 días | Los cargos que disputas y el motivo | Solo crédito publicitario, a criterio de LinkedIn; no devuelven dinero. [Fuente](https://www.linkedin.com/legal/sas-terms) |
| **X Ads** | [Ticket de soporte](https://ads.x.com/en/help), por escrito | 60 días desde el cargo (acuerdo de EE. UU.) | Los cargos que disputas | Solo devuelven si encuentran un error técnico o de facturación. [Fuente](https://help.x.com/en/business-and-advertising/billing-basics) |
| **Meta Ads** (Facebook, Instagram) | [Formulario de pagos de anuncios](https://www.facebook.com/help/contact/649167531904667). **No documenta una vía para clics no válidos** | No indica | No lo dice | Deciden caso por caso, a su criterio, y la decisión es definitiva. Tarda al menos un mes. No devuelven por mal rendimiento. [Fuente](https://www.facebook.com/business/help/211313200321572) |
| **Pinterest Ads** | Soporte. **No documenta una vía para clics no válidos** | No indica | No lo dice | Dice que los cargos normales no suelen devolverse. [Fuente](https://help.pinterest.com/en/business/article/refunds-and-chargebacks) |
| **TikTok Ads, Amazon Ads** | Sin vía encontrada en su ayuda (solo se buscó; sus páginas no se abrieron una a una) | | | |

`n-antibot report --claim-dir reclamacion/` prepara **un expediente por plataforma** con lo que pide cada una:

```console
$ n-antibot report /var/log/nginx/access.log* --since 2026-10-01 --claim-dir reclamacion/
n-antibot: Google Ads: 4 clicks (4 within the deadline) -> reclamacion/google-claim.txt
n-antibot: Meta Ads (Facebook, Instagram): 1 clicks (1 within the deadline) -> reclamacion/meta-claim.txt (the platform documents no process for invalid clicks)
```

| Archivo | Contenido |
|---|---|
| `google-claim.txt` | Dónde reclamar, plazo, lo que pide la plataforma, cuántos clics siguen dentro de plazo, las IP con su motivo y **un texto listo para pegar** que explica por qué son sospechosos |
| `google-clicks.csv` | Un clic por fila: fecha y hora (UTC), `click_id` (GCLID), IP, navegador, veredicto, motivo, red y ASN, campaña, grupo de anuncios, anuncio y palabra clave (si la dirección los trae) y si está dentro de plazo |
| `google-log-sample.log` | Las líneas exactas del registro del servidor de esos clics |

Lo que el registro no puede saber y tienes que añadir tú: el ID de tu cuenta y los nombres de campaña, grupo y
palabra clave de los clics cuya dirección no los lleve. Si añades esos datos a tu plantilla de seguimiento
(`utm_campaign`, `utm_term`…), el siguiente informe ya los trae.

> [!WARNING]
> **Cortar al bot no evita el cobro:** el clic ocurre en la plataforma antes de que la visita llegue a tu web. Y
> ninguna plataforma garantiza la devolución: todas deciden ellas, y varias solo dan crédito publicitario.

## 🔌 API de datos

`n-antibot serve` levanta una API de solo lectura, en JSON, con los mismos datos: para tu panel, una hoja de
cálculo o una alerta.

```console
$ export N_ANTIBOT_TOKEN="$(openssl rand -hex 24)"
$ n-antibot serve '/var/log/nginx/access.log*'
n-antibot: API on http://127.0.0.1:8787 (token required)
$ curl -H "Authorization: Bearer $N_ANTIBOT_TOKEN" "http://127.0.0.1:8787/v1/ad-clicks?verdict=bot&platform=google"
```

| Dirección | Qué devuelve |
|---|---|
| `GET /v1/summary` | Peticiones, bots y clics de anuncios por plataforma |
| `GET /v1/bots` | Bots por red y por robot, y los visitantes con más peticiones sin bloquear |
| `GET /v1/ad-clicks` | Los clics de anuncios uno a uno, con filtros, paginación y CSV |
| `GET /v1/claims` | Dónde se reclama en cada plataforma, qué pide y cuántos clics tienes dentro de plazo |
| `GET /v1/check` | Si una IP o un navegador se bloquearía |
| `GET /v1/blocklist` | Los rangos y robots en uso |
| `GET /health`, `GET /v1/openapi.json` | Estado del servicio y especificación OpenAPI 3.1 (sin clave) |

Escucha solo en `127.0.0.1` salvo que le des una clave; la clave va en la cabecera, nunca en la dirección.

Guía completa, con cada parámetro, cada campo, errores, ejemplos y puesta en marcha:
[docs/es/api.md](docs/es/api.md) · [openapi.json](docs/openapi.json).

## 📖 Guías por tecnología y por caso

La documentación completa está en [`docs/es/`](docs/es/README.md). Cada guía dice qué se ha probado y qué no.

| Tecnología | Guía | Qué corta | Probado |
|---|---|---|:---:|
| Caddy | [docs/es/caddy.md](docs/es/caddy.md) | redes y robots | ✅ |
| nginx | [docs/es/nginx.md](docs/es/nginx.md) | redes y robots | ✅ |
| Apache y `.htaccess` | [docs/es/apache.md](docs/es/apache.md) | redes y robots | ✅ |
| Cortafuegos de Linux (nftables) | [docs/es/nftables.md](docs/es/nftables.md) | solo redes | ✅ |
| Node.js y Express | [docs/es/node-express.md](docs/es/node-express.md) | redes y robots | ✅ |
| Next.js y Vercel | [docs/es/vercel-nextjs.md](docs/es/vercel-nextjs.md) | redes y robots | ⚠️ solo la lógica |
| Cloudflare | [docs/es/cloudflare.md](docs/es/cloudflare.md) | redes y robots | ⚠️ sin cuenta real |

| Caso de uso | Configuración lista |
|---|---|
| [Tienda online](docs/es/casos.md#-tienda-online) | [`shop.toml`](examples/cases/shop.toml) |
| [Blog, medio o web corporativa](docs/es/casos.md#-blog-medio-o-web-corporativa) | [`blog.toml`](examples/cases/blog.toml) |
| [Web con API pública](docs/es/casos.md#-web-con-api-pública) | [`public-api.toml`](examples/cases/public-api.toml) |
| [WordPress](docs/es/casos.md#-wordpress) | [`wordpress.toml`](examples/cases/wordpress.toml) |
| [Detrás de un CDN o balanceador](docs/es/casos.md#-detrás-de-un-cdn-o-balanceador) | [`behind-cdn.toml`](examples/cases/behind-cdn.toml) |
| [Protección máxima](docs/es/casos.md#-protección-máxima) | [`strict.toml`](examples/cases/strict.toml) |
| [Sin robots de IA](docs/es/casos.md#-sin-robots-de-ia) | [`no-ai.toml`](examples/cases/no-ai.toml) |
| [Cortar antes del servidor web](docs/es/casos.md#-cortar-antes-del-servidor-web) | [`firewall.toml`](examples/cases/firewall.toml) |
| [Varias webs en un servidor](docs/es/casos.md#-varias-webs-en-un-servidor) · [Me atacan desde otra red](docs/es/casos.md#-me-atacan-desde-otra-red) · [He bloqueado a quien no debía](docs/es/casos.md#-he-bloqueado-a-quien-no-debía) | |

## 🚀 Instalación

Lo más corto es el [script de dos pasos](#-instalar-en-2-pasos). Si prefieres instalarlo tú con `pip`:

```bash
pip install git+https://github.com/KrilinZ/N-antibot.git
```

O aislado, con [pipx](https://pipx.pypa.io/):

```bash
pipx install git+https://github.com/KrilinZ/N-antibot.git
```

Para fijar una versión concreta añade la etiqueta al final: `...N-antibot.git@v0.12.0`.

### 🟦 Instalación en Caddy

**1. Crea tu configuración** (opcional: sin ella se usan los valores por defecto).

```bash
n-antibot init -o n-antibot.toml
```

**2. Genera el archivo.**

```bash
n-antibot generate -c n-antibot.toml -o n-antibot.caddy
```

**3. Instálalo** (en el servidor, como root). Los pasos 2 y 3 se hacen de una vez con:

```bash
sudo n-antibot install caddy -c n-antibot.toml --site example.com --check-url https://example.com
```

Si no tienes Python en el servidor, genera el archivo en otra máquina y usa el instalador en bash:

```bash
sudo ./install/caddy.sh --site example.com --snippet n-antibot.caddy --check-url https://example.com
```

El instalador hace esto, en orden, y **vuelve atrás solo** si algo falla:

| Paso | Qué hace |
|:---:|---|
| 1 | Copia el `Caddyfile` y el archivo anterior a `/var/backups/n-antibot/<fecha>/` |
| 2 | Copia el archivo nuevo a `/etc/caddy/n-antibot.caddy` |
| 3 | Añade `import /etc/caddy/n-antibot.caddy` como primera línea del bloque de tu web (solo una vez) |
| 4 | `caddy validate` y, si pasa, `caddy reload` |
| 5 | Con `--check-url`: Chrome, Googlebot y curl deben recibir respuesta, y Bytespider debe quedar cortado |

<details>
<summary><b>Opciones del instalador</b></summary>

| Opción | Por defecto | Descripción |
|---|---|---|
| `--site DIRECCIÓN` | (obligatoria) | El bloque a proteger, tal como empieza la línea en el Caddyfile (`example.com {`) |
| `--snippet ARCHIVO` | (obligatoria) | El archivo creado por `n-antibot generate` |
| `--caddyfile ARCHIVO` | `/etc/caddy/Caddyfile` | Tu Caddyfile |
| `--dest ARCHIVO` | `/etc/caddy/n-antibot.caddy` | Dónde se instala |
| `--backup-dir CARPETA` | `/var/backups/n-antibot` | Dónde se guardan las copias |
| `--address HOST:PUERTO` | el de Caddy | Punto de administración de Caddy para la recarga |
| `--check-url URL` | (ninguna) | Comprobación en vivo tras recargar |
| `--uninstall` | | Quita la línea `import` y recarga |

</details>

<details>
<summary><b>Instalación a mano</b></summary>

```caddyfile
example.com {
	# Tiene que ser la PRIMERA línea del bloque.
	import /etc/caddy/n-antibot.caddy

	handle /api/* {
		reverse_proxy 127.0.0.1:3000
	}
	handle {
		root * /var/www/example
		file_server
	}
}
```

```bash
sudo cp n-antibot.caddy /etc/caddy/n-antibot.caddy
sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile
```

</details>

> [!NOTE]
> ¿Tu Caddy está detrás de Cloudflare o de un balanceador? Pon `ip_matcher = "client_ip"` en `[caddy]` y configura
> `trusted_proxies` en Caddy. Si no, Caddy vería la IP del proxy y no la del visitante.

### 🟩 Instalación en nginx

**1. Genera el archivo.**

```bash
n-antibot generate -c n-antibot.toml -f nginx -o n-antibot.conf
sudo cp n-antibot.conf /etc/nginx/n-antibot.conf
```

**2. Inclúyelo una vez dentro de `http { }`** y añade una línea en cada `server` que quieras proteger.

```nginx
http {
	include /etc/nginx/n-antibot.conf;

	server {
		server_name example.com;

		if ($n_antibot_block) { return 444; }

		# ... el resto de tu configuración
	}
}
```

**3. Valida y recarga.**

```bash
sudo nginx -t && sudo nginx -s reload
```

Los tres pasos, con copia y vuelta atrás, los hace `sudo n-antibot install nginx --site example.com`.

`444` es el código especial de nginx para **cerrar la conexión sin responder**, lo mismo que hace `abort` en Caddy.

El archivo define cuatro variables:

| Variable | Valor `1` cuando… |
|---|---|
| `$n_antibot_net` | la IP está en una red bloqueada (`geo`) |
| `$n_antibot_agent` | el `User-Agent` coincide con un robot bloqueado (`map`) |
| `$n_antibot_excluded` | la ruta está en `[paths] exclude` |
| `$n_antibot_block` | hay que cortar: red o robot, y la ruta no está excluida |

> [!NOTE]
> Detrás de un proxy o CDN, configura el módulo `realip` de nginx (`set_real_ip_from`, `real_ip_header`) para que
> `geo` vea la IP real del visitante.

### 🟨 Más tecnologías

| Tu web pasa por… | Comando | Guía |
|---|---|---|
| Apache o un `.htaccess` | `n-antibot generate -f apache -o n-antibot.conf` | [Apache](docs/es/apache.md) |
| El cortafuegos de Linux | `n-antibot generate -f nftables -o n-antibot.nft` | [nftables](docs/es/nftables.md) |
| Cloudflare | `n-antibot generate -f cloudflare \| tail -1` | [Cloudflare](docs/es/cloudflare.md) |
| Node.js o Express | `n-antibot generate -f json -o n-antibot.json` | [Node.js y Express](docs/es/node-express.md) |
| Next.js o Vercel | `n-antibot generate -f json -o n-antibot.json` | [Next.js y Vercel](docs/es/vercel-nextjs.md) |

Para cualquier otra cosa (otro CDN, fail2ban, tu propio código), la salida en JSON trae las listas en limpio:

```bash
n-antibot generate -f json -o n-antibot.json
```

```json
{
  "generator": "n-antibot 0.12.0",
  "generated_on": "2026-11-12",
  "asns": ["AS132203", "AS45090"],
  "ipv4": ["1.12.0.0/14", "1.116.0.0/15", "…"],
  "ipv6": ["2402:4e00::/32", "…"],
  "user_agents": ["Bytespider", "MJ12bot", "…"],
  "user_agent_regex": "(?i)(Bytespider|MJ12bot|…)",
  "exclude_paths": ["/.well-known/*"]
}
```

## 🧩 Configuración

Un único archivo TOML. **Todas las claves son opcionales.** Créalo con `n-antibot init -o n-antibot.toml`.

```toml
[networks]
presets = ["tencent-cloud"]        # redes en la nube a bloquear
asns    = ["AS45102"]              # sistemas autónomos adicionales
block   = ["203.0.113.0/24"]       # rangos sueltos que quieres cortar
allow   = ["43.153.10.20/32"]      # rangos que NUNCA se cortan (tu servidor, tu monitor)

[robots]
presets = ["aggressive-crawlers", "scraping-libraries", "vulnerability-scanners"]
block   = ["BadBot"]               # fragmentos adicionales del User-Agent
allow   = ["aiohttp"]              # sácalos de las listas incluidas

[paths]
exclude = ["/.well-known/*", "/api/*", "/webhooks/*", "/health"]

[output]
format = "caddy"                   # caddy | nginx | apache | nftables | cloudflare | json

[caddy]
prefix     = "nAntibot"
block_path = "/__n_antibot_blocked"
ip_matcher = "remote_ip"           # o "client_ip" detrás de un proxy

[nginx]
prefix = "n_antibot"

[nftables]
table = "n_antibot"
ports = [80, 443]

[ads]
cut = false                      # true: corta los clics de anuncios que vengan de centros de datos
```

### Referencia completa

| Clave | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `networks.presets` | lista | `["tencent-cloud"]` | Redes incluidas a bloquear. Ver [listas](#-listas-incluidas). |
| `networks.asns` | lista | `[]` | ASN adicionales, con el formato `AS12345`. |
| `networks.block` | lista | `[]` | Rangos adicionales (`203.0.113.0/24`, `2001:db8::/32`). |
| `networks.allow` | lista | `[]` | Rangos que se **restan** de lo bloqueado, aunque estén dentro de una red cortada. |
| `robots.presets` | lista | las 3 familias por defecto | Familias de robots a bloquear. |
| `robots.block` | lista | `[]` | Fragmentos adicionales. Se buscan en cualquier parte del `User-Agent`, sin distinguir mayúsculas. |
| `robots.allow` | lista | `[]` | Fragmentos que se quitan de las familias. |
| `paths.exclude` | lista | `["/.well-known/*"]` | Rutas que nunca se cortan. Formas: `/exacta`, `/prefijo/*`, `*.ext`. |
| `output.format` | texto | `"caddy"` | `caddy`, `nginx`, `apache`, `nftables`, `cloudflare` o `json`. Se puede cambiar con `-f`. |
| `caddy.prefix` | texto | `"nAntibot"` | Prefijo de los matchers del archivo. |
| `caddy.block_path` | texto | `"/__n_antibot_blocked"` | Ruta privada donde se aborta. |
| `caddy.ip_matcher` | texto | `"remote_ip"` | `remote_ip` (conexión directa) o `client_ip` (detrás de proxy). |
| `nginx.prefix` | texto | `"n_antibot"` | Prefijo de las variables de nginx. |
| `nftables.table` | texto | `"n_antibot"` | Nombre de la tabla del cortafuegos. |
| `nftables.ports` | lista de números | `[80, 443]` | Puertos protegidos (TCP y UDP). |
| `ads.networks` | lista | todas las redes incluidas | Nubes cuyos clics de anuncios cuentan como bot en el informe. |
| `ads.asns` | lista | `[]` | Otros ASN de servidores para lo mismo. |
| `ai.protect` | sí/no | `true` | No cortar nunca las direcciones oficiales de las IA y los buscadores, ni dejar que una regla los corte por nombre. |
| `ads.cut` | sí/no | `false` | Cortar en el servidor los clics de anuncios que vengan de esas redes. No vale con `nftables`. |
| `stealth.presets` | lista | `[]` | Huellas de navegadores falsos incluidas. Ver [listas](#-listas-incluidas). |
| `stealth.future_chrome` | sí/no | `false` | Cortar un Chrome que diga ser más nuevo que la Canary de hoy más `future_margin`. |
| `stealth.future_margin` | número | `2` | Versiones de margen sobre la Canary. |
| `stealth.referers` | lista | `[]` | Dominios de spam de referer (`spam.example`). |
| `[[stealth.fingerprint]]` | tablas | | Tus huellas: `name`, `browser` (`chrome` o `any`), `protocols` (`http/1.0`, `http/1.1`, `http/2`, `http/3`), `https`, `headers` (valor exacto), `missing`, `chrome_min`, `chrome_behind`. Se cumplen todas o no se corta. |

### Validaciones que te protegen

La configuración se rechaza, con un mensaje que dice qué clave falla y por qué, cuando:

| Caso | Ejemplo | Mensaje |
|---|---|---|
| Sección o clave mal escrita | `[netwroks]` | `unknown section [netwroks]` |
| Un robot que cortaría a un navegador o buscador | `block = ["Mozilla"]` | `'Mozilla' would block a real browser or search engine` |
| Un fragmento con símbolos de expresión regular | `block = ["bad\|bot"]` | `must be 3-64 characters of letters, digits, '_' or '-'` |
| Un fragmento demasiado corto | `block = ["ab"]` | ídem |
| Un rango o un ASN que no lo son | `asns = ["132203"]` | `is not an ASN like 'AS132203'` |
| Una ruta con forma no admitida | `exclude = ["/a/*/b"]` | `must be '/exact', '/prefix/*' or '*.ext'` |
| Todas las listas vacías | | `nothing to block` |
| Una huella que cortaría a un navegador real | `protocols = ["http/1.1"]` sola | `rule 'x' would cut a real visitor: Chrome behind a corporate proxy (HTTP/1.1)` |
| Un referer que cortaría visitas de buscadores o redes | `referers = ["google.com"]` | `stealth.referers would cut visitors coming from https://www.google.com/` |
| Huellas con nftables | | `[stealth] needs the request headers` |

> [!WARNING]
> Excluye siempre las rutas a las que llaman **otros servidores**: webhooks de pagos, APIs que consumen tus
> integraciones, comprobaciones de estado. Muchas integraciones usan python-requests o Go, y quedarían cortadas.

## 📦 Listas incluidas

Míralas en cualquier momento con `n-antibot presets`.

### Redes

| Preset | Por defecto | ASN | Descripción |
|---|:---:|---|---|
| `tencent-cloud` | ✅ | AS132203, AS45090 | Tencent Cloud internacional y China. Origen habitual de bots que imitan a Chrome. |
| `alibaba-cloud` | | AS45102 | Alibaba Cloud. |
| `huawei-cloud` | | AS136907 | Huawei Cloud. |
| `aws` | | AS16509, AS14618 | Amazon Web Services. |
| `google-cloud` | | AS396982 | Google Cloud. No es la red propia de Google: Googlebot no sale de aquí. |
| `digitalocean` | | AS14061 | DigitalOcean. |
| `ovh` | | AS16276 | OVHcloud. |
| `hetzner` | | AS24940 | Hetzner. |
| `linode` | | AS63949 | Akamai Connected Cloud (antes Linode). |
| `vultr` | | AS20473 | Vultr. |
| `oracle-cloud` | | AS31898 | Oracle Cloud. |
| `contabo` | | AS51167 | Contabo. |
| `scaleway` | | AS12876 | Scaleway. |

Las diez últimas son grandes: solo Amazon anuncia miles de rangos. Bloquearlas para todo el tráfico puede cortar
servicios legítimos alojados ahí (monitores, vistas previas de enlaces, integraciones). Por eso no van por defecto:
su uso normal es juzgar **solo los clics de anuncios**, que es lo que hace `[ads]`.

No hay lista para las redes de Google (AS15169), Microsoft (AS8075), Cloudflare, Akamai ni Fastly, a propósito: de
ahí salen Googlebot, Bingbot y los relés de privacidad que usan personas reales.

### Robots

| Preset | Por defecto | Fragmentos | Descripción |
|---|:---:|---|---|
| `aggressive-crawlers` | ✅ | Bytespider, MJ12bot, DotBot, BLEXBot, PetalBot, MegaIndex, SeekportBot | Rastreadores que no traen visitas y cargan la web. |
| `scraping-libraries` | ✅ | python-requests, python-urllib, Go-http-client, Scrapy, aiohttp, libwww-perl | Librerías HTTP usadas por raspadores. Sin `curl` ni `wget`. |
| `vulnerability-scanners` | ✅ | zgrab, masscan, Nuclei, sqlmap, Nikto | Escáneres de puertos y vulnerabilidades. |
| `seo-tools` | | AhrefsBot, SemrushBot, DataForSeoBot, serpstatbot, Barkrowler | Herramientas SEO comerciales. Bloquearlas solo oculta tu web en esas herramientas. |
| `ai-training` | | GPTBot, ClaudeBot, anthropic-ai, CCBot, meta-externalagent, Amazonbot, cohere-ai | Robots de IA. Bloquearlos saca tu web de las respuestas de las IA. |

### Huellas de navegadores falsos

Todas opcionales (`[stealth] presets`).

| Preset | Condiciones (todas a la vez) |
|---|---|
| `chrome-without-fetch-metadata` | Dice ser Chrome 90 o posterior, por HTTPS, sin `Sec-Fetch-Mode` y sin `Sec-Ch-Ua`. |
| `chrome-http1-without-fetch-metadata` | Dice ser Chrome, por HTTP/1.0 o HTTP/1.1, por HTTPS, sin `Sec-Fetch-Mode`. |
| `residential-proxy-zh` | Dice ser Chrome, por HTTP/1.x, por HTTPS, `Accept-Language` exacto `zh-CN,zh;q=0.9,en;q=0.8` y sin `Sec-Fetch-Mode`. |
| `chrome-language-not-from-chrome` | Dice ser Chrome 90 o posterior, por HTTPS, sin `Sec-Ch-Ua` y con un `Accept-Language` que Chrome no escribe nunca. |

## 🖥️ Comandos

| Comando | Qué hace | Código de salida |
|---|---|---|
| `n-antibot generate [-c CFG] [-f FORMATO] [-o ARCHIVO]` | Descarga rangos y escribe el archivo (o lo imprime). | `0` bien |
| `n-antibot check [-c CFG] [-f FORMATO] -o ARCHIVO` | Dice si el archivo está al día. | `0` al día · `1` desactualizado |
| `n-antibot install [SERVIDOR] --site WEB [--check-url URL] [--dry-run] [--uninstall]` | Lo instala en Caddy, nginx, Apache o nftables: copia, valida, recarga, comprueba y vuelve atrás si falla. | `0` · `5` no instalado |
| `n-antibot ai-check [-c CFG] [--json]` | ¿Entran las IA y los buscadores con esta configuración? Usa sus listas oficiales de direcciones. | `0` entran · `1` alguno se corta |
| `n-antibot report [-c CFG] REGISTRO… [--csv ARCHIVO]` | Lee registros de acceso: bots y clics de anuncios hechos por bots. [Guía](docs/es/informe-anuncios.md). | `0` |
| `n-antibot report … --claim-dir CARPETA` | Además, un expediente por plataforma de anuncios con lo que pide cada una. | `0` |
| `n-antibot serve [-c CFG] REGISTRO…` | API de solo lectura en JSON con esos datos. [Guía](docs/es/api.md). | `0` |
| `n-antibot test-agent [-c CFG] "USER-AGENT"` | ¿Se cortaría este `User-Agent`? No usa la red. | `0` cortado · `2` pasa |
| `n-antibot test-ip [-c CFG] IP` | ¿Se cortaría esta IP? | `0` cortada · `2` pasa |
| `n-antibot test-request [-c CFG] "USER-AGENT" [--protocol P] [--http] [-H "Cabecera: valor"] [--referer URL]` | ¿Cortaría esta petición una huella de `[stealth]`? | `0` cortada · `2` pasa |
| `n-antibot presets` | Lista las redes y robots incluidos. | `0` |
| `n-antibot init [-o ARCHIVO]` | Crea una configuración de ejemplo (no sobrescribe). | `0` · `1` si ya existe |
| `n-antibot --version` | Versión. | `0` |

Códigos de error comunes a todos: `3` configuración no válida · `4` no se pudo leer RIPEstat o la API de versiones
de Chrome (no se escribe nada).

```console
$ n-antibot test-agent "Mozilla/5.0 (compatible; Bytespider; spider-feedback@bytedance.com)"
BLOCKED by 'Bytespider'

$ n-antibot test-agent "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"
allowed

$ n-antibot test-ip 43.173.132.9
BLOCKED by 43.173.0.0/16

$ n-antibot test-ip 66.249.66.1
allowed

$ n-antibot check -o /etc/caddy/n-antibot.caddy
/etc/caddy/n-antibot.caddy: up to date
```

## 🐍 Uso desde Python

```python
from n_antibot import Config, generate, load

# Con los valores por defecto
print(generate(Config().validate()))

# Desde un archivo
cfg = load("n-antibot.toml")
texto = generate(cfg)

# ¿Se cortaría este User-Agent?
cfg.blocks_agent("python-requests/2.32")   # -> 'python-requests'
cfg.blocks_agent("Mozilla/5.0 ... Chrome") # -> None
```

| Objeto | Descripción |
|---|---|
| `Config` | Configuración inmutable. `.validate()` la comprueba; `.agents()`, `.all_asns()` y `.blocks_agent(ua)` dan las listas finales. |
| `load(ruta)` | Lee y valida un TOML (`None` da los valores por defecto). |
| `generate(cfg)` | Devuelve el texto del archivo en el formato de `cfg.format`. |
| `ConfigError` | La configuración no es válida. |
| `FetchError` | No se pudo leer RIPEstat. |

## 🔄 Mantener las listas al día

Las redes en la nube cambian sus rangos. Regenera el archivo cada cierto tiempo; una vez por semana es suficiente.
[`examples/n-antibot-update.sh`](examples/n-antibot-update.sh) lo hace para Caddy: comprueba si hay cambios, genera,
valida y recarga, y **conserva el archivo anterior** si el nuevo no valida.

```cron
# /etc/cron.d/n-antibot — lunes a las 4:00
0 4 * * 1  root  /usr/local/bin/n-antibot-update.sh
```

Si prefieres decidir tú cuándo cambia, guarda el archivo generado en tu repositorio y usa `n-antibot check` en tu
integración continua: avisa (código `1`) cuando las listas han cambiado.

## ✅ Comprobar que funciona

Desde cualquier ordenador, con `curl`:

```bash
# Un navegador: debe responder 200
curl -s -o /dev/null -w '%{http_code}\n' -A 'Mozilla/5.0 (Macintosh) AppleWebKit/537.36 Chrome/131.0 Safari/537.36' https://example.com/

# Google: debe responder 200
curl -s -o /dev/null -w '%{http_code}\n' -A 'Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)' https://example.com/

# Un raspador: 000 (conexión cortada)
curl -s -o /dev/null -w '%{http_code}\n' -A 'python-requests/2.32.3' https://example.com/

# Una ruta excluida, con el mismo raspador: debe responder
curl -s -o /dev/null -w '%{http_code}\n' -A 'python-requests/2.32.3' https://example.com/.well-known/security.txt
```

| Resultado | Significado |
|---|---|
| `200`, `301`, `404`… | La petición pasa y tu web responde. |
| `000` | Conexión cortada por N-antibot: el servidor cierra sin enviar respuesta. |

## 🧹 Quitarlo

**Caddy**, con el instalador:

```bash
sudo ./install/caddy.sh --site example.com --uninstall
```

A mano: borra la línea `import /etc/caddy/n-antibot.caddy` y recarga Caddy.

**nginx:** borra la línea `if ($n_antibot_block) { return 444; }` y el `include`, y recarga con
`sudo nginx -t && sudo nginx -s reload`.

## 📋 Requisitos

| Qué | Versión | Para qué |
|---|---|---|
| Python | 3.9 o superior | Ejecutar `n-antibot` (solo biblioteca estándar; en 3.9 y 3.10, además `tomli`) |
| Caddy | 2.x | Si usas la salida `caddy` |
| nginx | 1.x con `geo` y `map` (vienen de serie) | Si usas la salida `nginx` |
| Apache | 2.4 con `mod_rewrite` | Si usas la salida `apache` |
| nftables | Linux, como root | Si usas la salida `nftables` |
| Node.js | 18 o superior | Si usas el middleware de `integrations/node/` |
| Salida a Internet | hacia `stat.ripe.net` | Solo al generar las listas, no al servir la web |

No hace falta instalar nada en la máquina del servidor si generas el archivo en otra y lo copias.

## 🧬 Compatibilidad

Estas son las versiones con las que se ejecutan las pruebas en cada cambio
([integración continua](https://github.com/KrilinZ/N-antibot/actions/workflows/ci.yml)). Lo que no aparece aquí no
está probado, aunque pueda funcionar.

| Pieza | Versiones probadas | Cómo |
|---|---|---|
| **Python** | 3.9, 3.10, 3.11, 3.12, 3.13 y 3.14 | Todas las pruebas, en cada versión |
| **Sistemas** | Ubuntu 22.04, 24.04 y 26.04, macOS | Las pruebas de los servidores disponibles en cada sistema |
| **Windows** | Windows Server (GitHub) | Solo el generador y la línea de comandos: no hay servidores que probar |
| **Caddy** | 2.6.2 (Ubuntu 24.04 y 26.04) y 2.11 (macOS) | De punta a punta |
| **nginx** | 1.18 (Ubuntu 22.04), 1.24 (Ubuntu 24.04) y 1.31 (macOS) | De punta a punta |
| **Apache** | 2.4.52, 2.4.58, 2.4.66 y 2.4.67 | De punta a punta, en `<VirtualHost>` y en `.htaccess` |
| **nftables** | 1.0.2 (Ubuntu 22.04) y 1.0.9 (Ubuntu 24.04) | De punta a punta: carga las reglas y comprueba el corte |
| **Node.js** | 18, 20, 22 y 24 | El middleware, con un servidor HTTP real |
| **Cloudflare** | | Sin probar en una cuenta: expresión contrastada con su documentación |
| **Vercel** | | Sin probar en un despliegue: solo la lógica del middleware |

| Compatible con… | Detalle |
|---|---|
| **IPv4 e IPv6** | En todas las salidas. El middleware de Node entiende además las IPv4 escritas dentro de IPv6 (`::ffff:1.2.3.4`). |
| **HTTP/1.1, HTTP/2 y HTTP/3** | El corte se hace por IP, `User-Agent` y ruta, que existen en los tres. El cortafuegos cubre TCP y UDP. |
| **Proxies y CDN** | Con la IP real configurada: `client_ip` en Caddy, `realip` en nginx, `mod_remoteip` en Apache. |
| **Docker** | El archivo se monta en el contenedor; el cortafuegos cubre también los puertos publicados por Docker. |
| **Tus reglas actuales** | Caddy: un `import`. nginx: variables con prefijo propio. Apache: reglas `Rewrite` que conviven con las tuyas. nftables: tabla aparte. Nada sobrescribe lo que ya tienes. |
| **Alojamiento compartido** | Por `.htaccess`, si el alojamiento usa Apache 2.4 con `mod_rewrite`. |
| **Salida en texto plano** | Los archivos generados y los mensajes son ASCII: no dan problemas de codificación en ninguna consola. |

## 🧪 Pruebas

```bash
git clone https://github.com/KrilinZ/N-antibot.git && cd N-antibot
pip install -e . pytest ruff
pytest -q
node --test tests/node/n-antibot.test.mjs
ruff check src tests && ruff format --check src tests
```

| Archivo | Qué comprueba |
|---|---|
| [`tests/test_unit.py`](tests/test_unit.py) | Agrupación y resta de rangos, validación de la respuesta de RIPEstat, reintentos, cada regla de la configuración, que ninguna lista incluida corte a un navegador o buscador, los tres formatos de salida y la línea de comandos. |
| [`tests/test_servers.py`](tests/test_servers.py) | **De punta a punta:** arranca un Caddy, un nginx y un Apache reales con el archivo generado y lanza peticiones. Chrome, Googlebot y curl reciben `200`; Bytespider y python-requests quedan cortados, también en rutas con `handle` propio y desde un `.htaccess`; las rutas excluidas responden. En Linux carga además las reglas de nftables y comprueba que la red bloqueada deja de conectar. Cada prueba se omite si su servidor no está instalado. |
| [`tests/test_stealth.py`](tests/test_stealth.py) | Navegadores falsos: arranca Caddy, nginx y Apache reales **por HTTPS** y manda con curl, por HTTP/1.1 y HTTP/2, la petición exacta del raspador del caso real (cortada), la de un Chrome real en español y en chino (pasa), la de 29 buscadores y robots de IA con las cabeceras del raspador (pasan), la de un agente firmado (pasa), una versión imposible y spam de referer (cortadas). También las validaciones, el informe y la API de versiones de Chrome. |
| [`tests/node/n-antibot.test.mjs`](tests/node/n-antibot.test.mjs) | El middleware de Node con un servidor HTTP real: rangos IPv4 e IPv6, robots, rutas excluidas, huellas de navegadores falsos, corte de conexión y modo 403. |

## 🚧 Límites: lo que N-antibot no hace

Conviene saberlo antes de instalarlo:

- **No detecta bots por comportamiento.** No hay retos de JavaScript ni CAPTCHA. Desde la 0.9.0, `[stealth]` corta a
  los falsos Chrome que se delatan en las cabeceras o en el protocolo; un bot con un navegador real completo (que
  manda todas las cabeceras por HTTP/2) desde una IP doméstica sigue pasando.
- **El `User-Agent` se puede falsear.** Un raspador que cambie su nombre no cae en la lista de robots, aunque sí en
  la de redes si sale de una red bloqueada.
- **Bloquear una red entera tiene coste.** Si un cliente tuyo real navega desde un servidor de esa red (una VPN
  alojada ahí, por ejemplo), quedará cortado. Para eso está `networks.allow`.
- **No sustituye a un cortafuegos de aplicación (WAF)** ni a la limitación de peticiones por IP.
- **Depende de RIPEstat** en el momento de generar. Si no responde, no se genera nada y tu archivo anterior sigue
  funcionando.

## ❓ Preguntas frecuentes

<details>
<summary><b>¿Afecta al SEO?</b></summary>

No. Googlebot, Bingbot, DuckDuckBot, Yandex y Applebot no están en ninguna lista y la configuración se rechaza si
una regla tuya pudiera cortarlos. Las pruebas lo comprueban con sus `User-Agent` reales.
</details>

<details>
<summary><b>¿Y a mi aparición en ChatGPT, Claude o Perplexity?</b></summary>

Tampoco: las IA entran siempre, por nombre y por sus direcciones oficiales, y `n-antibot ai-check` lo comprueba.
Solo se bloquean si lo pides expresamente con `protect = false` en `[ai]` y el preset `ai-training`. Ver
[Las IA siempre pueden leer tu web](#-las-ia-siempre-pueden-leer-tu-web).
</details>

<details>
<summary><b>¿Por qué cortar la conexión en lugar de responder 403?</b></summary>

Porque responder cuesta. Con el corte, el bot no recibe cabeceras ni cuerpo y tu aplicación ni se entera de la
petición.
</details>

<details>
<summary><b>¿Puedo proteger varias webs en el mismo servidor?</b></summary>

Sí. En Caddy, importa el mismo archivo en cada bloque (o ejecuta el instalador una vez por web). En nginx, el
`include` va una sola vez en `http { }` y la línea `if` en cada `server`.
</details>

<details>
<summary><b>Un servicio mío usa python-requests contra mi web y ha dejado de funcionar.</b></summary>

Tres salidas, de más a menos recomendable: excluye la ruta que usa (`paths.exclude`), cámbiale el `User-Agent` a tu
servicio, o saca el fragmento de la lista (`robots.allow = ["python-requests"]`).
</details>

<details>
<summary><b>¿Cuántas reglas añade?</b></summary>

Con la configuración por defecto, unos 260 rangos de IP y una expresión regular con 18 nombres. La cifra exacta
sale al generar: `241 IPv4 + 17 IPv6 ranges, 18 robots`.
</details>

<details>
<summary><b>¿Funciona detrás de Cloudflare?</b></summary>

Sí, si tu servidor conoce la IP real del visitante: `ip_matcher = "client_ip"` y `trusted_proxies` en Caddy, o el
módulo `realip` en nginx. Sin eso, la lista de robots funciona igual, pero la de redes compararía la IP de
Cloudflare.
</details>

<details>
<summary><b>¿Cómo sé qué ASN bloquear?</b></summary>

Mira en tus registros de acceso las IP que más peticiones hacen y búscalas en
[stat.ripe.net](https://stat.ripe.net/): te dice a qué ASN pertenecen. Añádelo en `networks.asns`.
</details>

## 🗺️ Hoja de ruta

Ideas, sin fecha comprometida. Si alguna te hace falta, [dilo en una incidencia](https://github.com/KrilinZ/N-antibot/issues).

| Idea | Estado |
|---|---|
| Publicarlo en PyPI (`pip install n-antibot`) | Pendiente |
| Salidas para HAProxy, Traefik e IIS | Pendiente |
| Imagen de Docker con la API | Pendiente |
| Más redes incluidas (otras nubes) con su ASN comprobado | Pendiente |
| Probar Cloudflare en una cuenta real y Vercel en un despliegue | Pendiente: hoy solo está contrastado con su documentación |
| Vías de reclamación de TikTok Ads y Amazon Ads | Pendiente: no se encontró una vía documentada |

Lo que ya está hecho, versión a versión: [CHANGELOG.md](CHANGELOG.md).

## 🗂️ Estructura del proyecto

```text
N-antibot/
├── src/n_antibot/
│   ├── presets.py      # redes y robots incluidos, y los User-Agent que nunca se cortan
│   ├── config.py       # configuración TOML y sus validaciones
│   ├── ranges.py       # descarga de RIPEstat, agrupación y resta de rangos
│   ├── render.py       # salidas: Caddy, nginx, Apache, nftables, Cloudflare y JSON
│   ├── report.py       # informe desde los registros: bots y clics de anuncios
│   ├── ai.py           # rastreadores de IA y buscadores: sus direcciones oficiales nunca se cortan
│   ├── stealth.py      # navegadores falsos: huellas, protocolo, versiones de Chrome y spam de referer
│   ├── claims.py       # dónde reclama cada plataforma de anuncios y el expediente por plataforma
│   ├── api.py          # API de solo lectura (n-antibot serve)
│   ├── installer.py    # n-antibot install: copia, valida, recarga, comprueba y vuelve atrás
│   ├── core.py         # generate(): de la configuración al archivo
│   ├── cli.py          # línea de comandos
│   └── example.toml    # configuración de ejemplo (n-antibot init)
├── install.sh          # instalación en un comando (entorno propio, sin tocar el Python del sistema)
├── install/caddy.sh    # instalador en bash para Caddy, para servidores sin Python
├── integrations/node/  # middleware para Node.js, Express y Next.js
├── docs/es/ · docs/en/ # guías por tecnología y por caso de uso
├── examples/           # Caddyfile, nginx.conf, actualización semanal y cases/ (configuraciones por caso)
├── tests/              # unitarias y de punta a punta con servidores reales
└── assets/logo.png
```

## 🤝 Contribuir

Las propuestas son bienvenidas, sobre todo:

- **Robots o redes nuevas**, con una referencia de por qué merecen estar (registros, documentación del robot).
- **Salidas para otros servidores** (HAProxy, Traefik, IIS).
- **Errores**: abre una [incidencia](https://github.com/KrilinZ/N-antibot/issues) con tu configuración y la salida.

Antes de enviar cambios, ejecuta `pytest -q` y `ruff check src tests`. Más detalle en [CONTRIBUTING.md](CONTRIBUTING.md).

| Documento | Para qué |
|---|---|
| [CHANGELOG.md](CHANGELOG.md) | Qué cambió en cada versión |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Cómo proponer robots, redes, salidas y plataformas de anuncios |
| [SECURITY.md](SECURITY.md) | Cómo avisar de un fallo de seguridad |

## 📄 Licencia

[MIT](LICENSE) © 2026 Nacho López.

Los rangos de IP proceden de [RIPEstat](https://stat.ripe.net/), el servicio de datos públicos del RIPE NCC.

<div align="center">
<br>
<img src="assets/logo.png" alt="N-antibot" width="120">
<br>
<sub><b>N-antibot</b> · Secure your digital ecosystem</sub>
</div>
