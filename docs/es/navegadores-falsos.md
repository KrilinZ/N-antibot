# Bots que se hacen pasar por un navegador

[← Volver a la documentación](README.md) · [🇬🇧 English](../en/browser-impostors.md)

Desde la versión 0.9.0. Sirve para los raspadores que alquilan **proxies residenciales**: cada petición sale de una
conexión de casa distinta y lleva un `User-Agent` de Chrome, así que ni las listas de redes ni las de robots los
paran. Lo que los delata es cómo hablan.

## Cómo reconocerlos en tu registro

Con el registro JSON de Caddy (trae protocolo, TLS y cabeceras), busca peticiones que digan ser Chrome y no traigan
`Sec-Fetch-Mode`:

```bash
jq -r 'select(.request.headers["User-Agent"][0] | test("Chrome/"))
  | select(.request.headers["Sec-Fetch-Mode"] == null)
  | [.request.proto, .request.remote_ip, (.request.headers["Accept-Language"][0] // "-"),
     .request.headers["User-Agent"][0]] | @tsv' /var/log/caddy/access.log | sort | uniq -c | sort -rn | head
```

Un Chrome, Edge, Opera o Brave de verdad manda siempre a una web HTTPS:

| Cabecera | Desde | Ejemplo |
|---|---|---|
| `Sec-Fetch-Mode`, `Sec-Fetch-Site`, `Sec-Fetch-Dest` | Chrome 76-80 | `navigate`, `none`, `document` |
| `Sec-Ch-Ua`, `Sec-Ch-Ua-Mobile`, `Sec-Ch-Ua-Platform` | Chrome 89 | `"Chromium";v="159", "Google Chrome";v="159", …` |

y negocia HTTP/2 o HTTP/3 cuando el servidor lo ofrece. El raspador del caso real (noviembre de 2026) iba siempre por
HTTP/1.1, sin ninguna de esas cabeceras, con `Accept-Language: zh-CN,zh;q=0.9,en;q=0.8`, `Accept-Encoding: gzip`,
`Connection: close`, `Pragma: no-cache` y versiones de Chrome de la 123 a la 154 (todas reales pero antiguas: la
estable era la 159). Googlebot y GoogleOther también van por HTTP/1.1 y sin esas cabeceras, pero se declaran en su
`User-Agent`: por eso las reglas nunca miran a quien se declara robot.

## Activarlo

```toml
[paths]
exclude = ["/.well-known/*", "/api/*"]

[stealth]
presets = ["chrome-http1-without-fetch-metadata", "chrome-without-fetch-metadata", "residential-proxy-zh"]
future_chrome = true
client_hints = true
borrowed_accept = true
referers = []
```

Hay un ejemplo listo en [`examples/cases/browser-impostors.toml`](../../examples/cases/browser-impostors.toml).
Después, como siempre:

```bash
n-antibot ai-check -c n-antibot.toml        # buscadores e IA: todos «ok»
n-antibot generate -c n-antibot.toml -o /etc/caddy/n-antibot.caddy
sudo caddy reload --config /etc/caddy/Caddyfile
```

## Las reglas

| Regla | Condiciones (todas a la vez) |
|---|---|
| `chrome-without-fetch-metadata` | Chrome 90 o posterior, HTTPS, sin `Sec-Fetch-Mode` y sin `Sec-Ch-Ua`. |
| `chrome-http1-without-fetch-metadata` | Chrome, HTTP/1.0 o HTTP/1.1, HTTPS, sin `Sec-Fetch-Mode`. |
| `residential-proxy-zh` | Chrome, HTTP/1.x, HTTPS, `Accept-Language` exacto `zh-CN,zh;q=0.9,en;q=0.8`, sin `Sec-Fetch-Mode`. |
| `chrome-language-not-from-chrome` | Chrome 90 o posterior, HTTPS, sin `Sec-Ch-Ua` y con un `Accept-Language` que Chrome no escribe nunca (por ejemplo el de Firefox, `en-US,en;q=0.5`). |
| `languages = ["zh-CN,zh;q=0.9,en;q=0.8"]` | Chrome, HTTPS, sin `Sec-Fetch-Mode` y `Accept-Language` igual a uno de esos valores, por cualquier protocolo. Es `residential-proxy-zh` ampliado a los idiomas que tú digas. |
| `block_languages = ["zh"]` | Cualquier navegador cuyo primer idioma sea uno de esos (`zh` vale para `zh`, `zh-CN`, `zh-TW`…). **Corta también a las personas** que navegan en ese idioma: ver [Idiomas](#idiomas). |
| `client_hints = true` | Chrome o Edge por HTTPS cuyo `Sec-Ch-Ua` no es el que escribe esa versión. Chrome añade una marca inventada («GREASE») que sale de la versión: la 154 escribe siempre `"Not A(Brand";v="99"` y la 158 `"Not.A/Brand";v="24"`. Un bot que copia el `Sec-Ch-Ua` de una versión y lo pega bajo otra se equivoca. Mira las versiones desde `client_hints_window` (40 por defecto) por detrás de la estable hasta la Canary + 1; fuera de ese tramo no corta. Ver [Client hints](#client-hints). |
| `borrowed_accept = true` | `User-Agent` de Firefox, o de Safari tal como lo escribe Apple, con un `Accept` que contiene `application/signed-exchange`. Solo Chromium lo pide; Safari y Firefox no lo mandan nunca. Por cualquier protocolo, también HTTP sin cifrar. Ver [El Accept prestado](#el-accept-prestado). |
| `future_chrome = true` | Chrome más nuevo que la Canary de hoy + `future_margin` (2 por defecto). La versión se lee de la API oficial de Google (`versionhistory.googleapis.com`) al generar; si no responde, no se escribe nada. |
| `referers = ["spam.example"]` | El `Referer` contiene ese dominio, también dentro de `google.com/url?q=http://spam.example/` o codificado (`%2F%2Fspam.example`). |

Y las tuyas, con `[[stealth.fingerprint]]`:

| Clave | Qué pide |
|---|---|
| `name` | Nombre de la regla (minúsculas, cifras y `-`). Sale en los comentarios del archivo y en el informe. |
| `browser` | `"chrome"` (por defecto: el `User-Agent` dice Chrome o un Chromium) o `"any"` (cualquier `Mozilla/5.0`). |
| `protocols` | `["http/1.0", "http/1.1", "http/2", "http/3"]`, los que quieras. |
| `https` | `true`: solo por HTTPS. |
| `headers` | `{ "Cabecera" = "valor exacto" }`. Sin comillas, barras invertidas, llaves, `*` ni `\|`. |
| `missing` | Cabeceras que deben faltar, p. ej. `["Sec-Fetch-Mode"]`. |
| `chrome_min` | La versión de Chrome que dice es al menos esta. |
| `chrome_behind` | La versión de Chrome que dice va más de N versiones por detrás de la estable de hoy. |

## Idiomas

El `Accept-Language` delata mucho, pero un idioma solo no basta: «zh-CN,zh;q=0.9,en;q=0.8» es justo lo que manda un
Chrome configurado en chino. Por eso hay tres niveles, de más seguro a menos:

1. **`chrome-language-not-from-chrome`** (preset). Chrome escribe el idioma siempre igual: el primero sin `q`, y luego
   `q=0.9`, `0.8`… hasta `0.1`. Firefox escribe `en-US,en;q=0.5`. Un «Chrome» que manda el idioma de Firefox y además
   no manda `Sec-Ch-Ua` lleva cabeceras prestadas de otra herramienta. Visto el 26-nov-2026: Chrome de Android por
   HTTP/2, 872 peticiones desde 260 IP en un día. Un Chrome real con una extensión que cambia el idioma sigue
   mandando `Sec-Ch-Ua` y pasa; un idioma que falta no cuenta como raro.
2. **`languages`**: los idiomas fijos de un kit de raspado, exactos. Solo se cortan si además falta `Sec-Fetch-Mode`,
   que un Chrome real manda siempre por HTTPS, así que un chino de verdad no cae.
3. **`block_languages`**: corta por idioma, sin más. Es una decisión de negocio, no una huella: deja fuera a los
   robots que llegan con navegador completo desde una IP de casa, pero también a cualquier cliente que navegue en ese
   idioma. Los buscadores y las IA siguen pasando (por nombre, firma y dirección oficial). Úsalo solo si de verdad no
   vendes a quien habla ese idioma.

```toml
[stealth]
presets = ["chrome-language-not-from-chrome"]
languages = ["zh-CN,zh;q=0.9,en;q=0.8"]
# block_languages = ["zh"]   # solo si no vendes en chino: corta también a personas
```

## Client hints

`client_hints = true` corta al bot que manda un `Sec-Ch-Ua` completo y bien formado, pero de otra versión. Todo Chrome
desde la 105 añade a `Sec-Ch-Ua` una marca de mentira cuyo texto sale de la versión (código de Chromium,
`user_agent_utils.cc`): dos caracteres de `" (:-./);=?_"` y un número de `8`, `99` o `24`, elegidos con la versión.
Edge, Brave, Samsung Internet y Android WebView usan el mismo código, así que siempre cuadra.

Caso real (noviembre de 2026, registro de accesos de una tienda): 13.773 páginas vistas desde 8.885 IP con
`"Google Chrome";v="154", "Chromium";v="154", "Not)A;Brand";v="24"` (la 154 escribe `"Not A(Brand";v="99"`) o
`"Chromium";v="149", "Google Chrome";v="149", "Not-A.Brand";v="99"` (esa marca es la de la 157). Ninguna de esas IP
añadió nada a la cesta.

Qué no corta: `Sec-Ch-Ua` sin `"Google Chrome"` ni `"Microsoft Edge"` (Brave, Opera, Samsung), la marca antigua
`" Not A;Brand";v="99"` (Opera Mobile la sigue mandando), HTTP sin cifrar y las versiones fuera del tramo. Se probó
con los 14 `Sec-Ch-Ua` de navegadores reales del mismo registro.

Con Cloudflare, `client_hints_window` debe ser 5 o menos: la expresión de una regla no puede pasar de 4096 caracteres.
En nginx y Apache la expresión larga se escribe en varios trozos (nginx no admite un parámetro de más de 4096).

## El Accept prestado

`borrowed_accept = true` corta al bot que cambia de nombre pero no de cabeceras. Cuando un navegador abre una página
dice en `Accept` qué formatos entiende, y cada motor lo escribe a su manera:

| Navegador | `Accept` al abrir una página |
|---|---|
| Chrome, Edge, Opera, Brave, Samsung, WebView (Chromium) | `text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7` |
| Safari y Firefox | `text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8` (Firefox añadió imágenes en algunas versiones) |

Los «signed exchanges» son una tecnología que solo implementó Chromium; Firefox y Safari la rechazaron y no la piden
nunca. Un `User-Agent` de Firefox o de Safari con `application/signed-exchange` en el `Accept` es un programa que
conserva las cabeceras de Chrome y solo ha cambiado el nombre.

Caso real (noviembre de 2026, registro de accesos de una tienda): horas después de cortar a sus falsos Chrome, el mismo
raspador siguió como «Safari 16», «Safari 15.6» y «Firefox 135», una página por IP: 3.705 peticiones desde 1.930 IP en
32 horas, con el `Accept`, el `Accept-Encoding` (`gzip, deflate, br, zstd`), el idioma (`en-US,en;q=0.9`) y el
`Priority` de Chrome. Ninguna de esas IP cargó un script ni trajo cookie. Los Safari y Firefox de verdad del mismo
registro (4.820 peticiones desde 2.306 IP) no mandaron ese `Accept` ni una vez.

Qué mira: que el `User-Agent` sea de Firefox (`Gecko/… Firefox/…`) o el de Safari tal como lo escribe Apple
(`Version/16.0 Safari/605.1.15`, con `Mobile/15E148` delante en iPhone y iPad) y que el `Accept` contenga
`application/signed-exchange`. Qué no mira: nada que lleve `Chrome/` (Edge, Opera, Samsung, WebView), Chrome y Firefox
en iPhone (`CriOS/`, `FxiOS/`), los navegadores de dentro de una app (Instagram, Facebook…) y las peticiones sin
`Accept`. A quién podría cortar: a alguien que usa Chrome con una extensión que le cambia el `User-Agent` a Safari o
Firefox, o que imita un iPhone con el modo de dispositivo de las herramientas de desarrollo.

No necesita las versiones de Chrome, así que no descarga nada al generar.

## Qué nunca se corta

1. **Quien se declara robot o herramienta.** Si el `User-Agent` contiene `bot`, `spider`, `crawl`, `slurp`,
   `compatible;`, `google`, `bing`, `preview`, `lighthouse`, `pagespeed`, `facebook`, `openai`, `gpt`, `claude`,
   `anthropic`, `perplexity`, `applebot`, `mistral`, `duckduck`, `amazon`, `yandex`, `baidu`, `petal`, `cohere`,
   `yahoo`, `headlesschrome`… (y los nombres de todas las IA protegidas y de tu `robots.allow`), ninguna regla lo corta.
2. **Los agentes firmados** con Web Bot Auth (`Signature-Agent`).
3. **Las direcciones oficiales** de las IA y los buscadores (con `[ai] protect = true`, como viene) y tus rangos de
   `networks.allow`.
4. **Las rutas excluidas** (`paths.exclude`).

Además, al cargar la configuración se prueban todas las reglas contra peticiones reales de navegadores (Chrome por
HTTP/2, HTTP/3 y HTTP/1.1 detrás de un proxy corporativo, en español y en chino, Chrome por HTTP sin cifrar, Edge,
Android, Mac, Safari, Firefox). Si alguna cortara una, la configuración se rechaza:

```console
$ n-antibot generate -c mala.toml
n-antibot: configuration error: stealth: rule 'solo-http1' would cut a real visitor: Chrome behind a corporate proxy (HTTP/1.1)
```

## Comprobarlo

```bash
# ¿Cortaría esta petición?
n-antibot test-request -c n-antibot.toml --protocol HTTP/1.1 -H "Accept-Language: zh-CN,zh;q=0.9,en;q=0.8" \
  "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/144.0.0.0 Safari/537.36"

# En vivo, contra tu web (debe cerrar la conexión: curl da el código 000 o un error de conexión)
curl -s -o /dev/null -w '%{http_code}\n' --http1.1 -H 'Accept-Language: zh-CN,zh;q=0.9,en;q=0.8' \
  -A 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/144.0.0.0 Safari/537.36' \
  https://example.com/

# Y un navegador real sigue entrando (200)
curl -s -o /dev/null -w '%{http_code}\n' --http2 -H 'Sec-Fetch-Mode: navigate' -H 'Sec-Ch-Ua: "Chromium";v="159"' \
  -A 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36' \
  https://example.com/
```

`n-antibot report` cuenta estas peticiones aparte (`fingerprint <regla>`). Con registros «combined» de nginx o Apache
no hay cabeceras: solo se aplican el spam de referer y las reglas de versión.

## Por servidor

| Servidor | Cómo lo hace | Respuesta |
|---|---|---|
| Caddy | Un matcher por regla (`header`, `header_regexp`, `protocol https`, `expression {http.request.proto}`, `not remote_ip`) | conexión cerrada |
| nginx | Un `map` por regla sobre `$server_protocol`, `$https` y las cabeceras; `$n_antibot_block` las suma | 444 |
| Apache | Un bloque `RewriteCond` por regla (`%{SERVER_PROTOCOL}`, `%{HTTPS}`, `%{HTTP:Cabecera}`) | 403 |
| Cloudflare | Un grupo en la expresión (`http.request.version`, `ssl`, `http.request.headers`) | bloqueo |
| Node | `check({ ip, userAgent, path, headers, protocol, https })` | conexión cerrada o 403 |
| nftables | No: el cortafuegos no ve las cabeceras. La configuración se rechaza. | |

## Límites

- **Detrás de un CDN** el protocolo y el HTTPS que ve tu servidor son los del CDN. Usa reglas sin `protocols` ni
  `https`, o configura la regla en el CDN.
- **En HTTP sin cifrar** un Chrome real no manda Fetch Metadata: no se puede distinguir y no se corta. Redirige a HTTPS.
- **El renderizador de Baidu** (Chrome sin «spider» en el nombre) cae en `chrome-http1-without-fetch-metadata`. Si lo
  quieres dentro, añade sus rangos a `networks.allow`.
- **Las pruebas de tu propia web** con Playwright o Puppeteer (`route.fetch`, `request`) mandan el agente
  `HeadlessChrome` por HTTP/1.1 y sin Fetch Metadata. Como dicen que son un navegador automático, pasan. Si las
  lanzas desde tu servidor, **no** pongas su IP en `networks.allow`: tus comprobaciones en vivo con curl también
  pasarían y no sabrías si el corte funciona.
- **Cloudflare**: las reglas con versión de Chrome, con idioma, `client_hints` o `borrowed_accept` usan `matches` (plan
  Business o Enterprise). Sin probar en una cuenta real.
- Un bot que maneja un navegador real completo (todas las cabeceras, HTTP/2) desde una IP doméstica sigue pasando.
