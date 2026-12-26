# Diagnóstico do erro de clonagem no setoolkit

Captura do terminal do Kali Linux (`root@kali`) em 26/12/2026, após sair do
SET (`Ctrl+C` → `Thank you for shopping with the Social-Engineer Toolkit.`).

## O erro no SET

Ao seguir o passo a passo do curso
(Social-Engineering Attacks → Website Attack Vectors →
Credential Harvester Attack Method → Site Cloner) e informar
`http://www.facebook.com`, o SET respondeu:

```
[*] Cloning the website: https://login.facebook.com/login.php
[*] This could take a little bit...
[*] Error. Unable to clone this specific site. Check your internet connection.
```

Essa mensagem é **genérica**: o SET imprime esse texto para qualquer falha
durante o download/clonagem do site, não apenas quando falta internet.

## Teste de conectividade executado no Kali

Comandos rodados logo após o erro, para separar "problema de rede" de
"problema com o site-alvo":

```bash
curl -I https://example.com/
curl -I https://login.facebook.com/login.php
```

Saída resumida (linhas longas de debug/`proxy-status` do Facebook omitidas):

```
$ curl -I https://example.com/
HTTP/2 200
date: Sat, 26 Dec 2026 03:01:43 GMT
content-type: text/html; charset=utf-8
server: cloudflare
cf-cache-status: HIT

$ curl -I https://login.facebook.com/login.php
HTTP/2 400
vary: Accept-Encoding
content-type: text/html; charset=utf-8
date: Sat, 26 Dec 2026 03:02:04 GMT
x-fb-connection-quality: EXCELLENT; q=0.9, rtt=14, ...
```

## Conclusão

| Verificação | Resultado |
|---|---|
| Internet do Kali | OK — `example.com` respondeu `HTTP/2 200` |
| Rede do VirtualBox | OK — adapter *Bridged* (`wlp62s0`), IP `192.168.0.112` da LAN |
| `login.facebook.com/login.php` | Respondeu `HTTP/2 400` ao cliente simples usado pelo clonador |

Ou seja: o erro **não** é falta de conexão. O login atual do Facebook não é
uma página HTML estática com formulário simples: exige JavaScript, cookies,
parâmetros e verificações anti-bot. O clonador do SET (v8.1.3) apenas baixa o
HTML, sem executar JavaScript, então não consegue montar nem reescrever o
formulário — e falha com a mensagem genérica de "conexão".

O roteiro do curso foi gravado quando o Facebook ainda permitia essa
clonagem simples; hoje o mesmo passo falha para qualquer aluno que o repita
fora de um laboratório próprio.

## Uso em laboratório

Para fins de estudo, o Credential Harvester deve ser demonstrado apenas em
ambiente controlado, sobre uma página simples criada pelo próprio aluno
(nunca clonando sites reais de terceiros), com o objetivo de entender o
mecanismo do ataque e, principalmente, como detectá-lo e se defender dele.
