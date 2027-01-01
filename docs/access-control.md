# Controllo accessi

- Autenticazione: il backend **valida soltanto** l'access token Cognito (`quarkus-oidc`, `application-type=service`),
  con `token_use=access` e il claim `client_id` uguale a `quarkus.oidc.client-id`. Gli access token di Cognito non
  hanno `aud`: senza il controllo sul `client_id` il token di un'altra app dello stesso pool varrebbe anche qui.
  Login, refresh e logout li gestisce il servizio condiviso `auth`.
- Tutte le risorse sono `@Authenticated`. L'utente è identificato dal `sub` del token ed è creato al primo accesso.
- Ogni utente vede e modifica **solo i propri giorni**: nessuna API accetta un identificativo di utente.
- Login simulato (`X-Sandbox-User`): esiste solo nelle build con `spando.auth.sandbox.enabled=true` (profilo
  `sandbox`, solo sviluppo); nelle build normali il meccanismo non è presente e l'header è ignorato.

| Situazione | Risposta |
|---|---|
| Nessun token o token non valido | `401` |
| Richiesta non valida (date, tipo, dimensione) | `400` |

## Chiavi pubbliche dal servizio auth

Il backend non contatta Cognito: le chiavi (JWKS) con cui valida i token arrivano dal servizio `auth` sulla rete interna
(`GET /internal/jwks/spando`, URL completo in `QUARKUS_OIDC_JWKS_PATH`). `QUARKUS_OIDC_AUTH_SERVER_URL` resta l'URL del
pool, cioè l'issuer che il token deve avere, ma non viene chiamato (`discovery-enabled=false`). In sviluppo (`%dev`) si
usa il provider, senza `auth`.

- `auth` spento all'avvio del backend: le richieste con un token rispondono `500` finché non torna, poi riprendono da sole.
- `auth` spento dopo: i token continuano a essere validati con le chiavi già note.
- `QUARKUS_OIDC_JWKS_PATH` va impostata **prima** di installare una versione che la richiede.

`AuthKeysTest` lo prova con token firmati, e verifica che siano rifiutati quelli di un'altra app, di un altro issuer, di
tipo `id` o con una firma falsa.

## Verifica del nome dell'host (chiamate in uscita)

Il log "Default SSL endpoint verification has been disabled" viene da Quarkus (`NettyProcessor` imposta `io.netty.handler.ssl.defaultEndpointVerificationAlgorithm=NONE`, solo il default di Netty). Il client OIDC che scarica le chiavi pubbliche controlla comunque l'host (TLS registry di Quarkus, algoritmo `HTTPS`): `OidcHostnameVerificationTest` verifica che un certificato fidato ma valido per un altro nome venga rifiutato. Il messaggio si puo' ignorare; la proprieta' non va impostata a mano.
