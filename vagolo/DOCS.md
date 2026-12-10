# Vagolo

Web app per pianificare viaggi di gruppo, in esecuzione sul tuo Home Assistant.

## Configurazione

| Opzione   | Descrizione |
|-----------|-------------|
| `app_url` | Indirizzo pubblico con cui raggiungi Vagolo, per esempio `https://vagolo.tuodominio.it`. Serve per i link nelle email e negli inviti. |
| `locale`  | Lingua predefinita dell'interfaccia (`it` o `en`). |
| `debug`   | Mostra gli errori dettagliati. Da tenere spento in uso normale. |
| `superadmin_email` | Se compilata, all'avvio crea il superadmin con questa email e scrive una password casuale **una sola volta** nel Registro dell'app. Se l'utente esiste già lo promuove senza cambiargli la password. Dopo il primo accesso cambia la password e svuota l'opzione. |

## Posta in uscita (facoltativa)

Serve per il recupero della password e le email di verifica. Senza, Vagolo
funziona lo stesso ma le email finiscono solo nel registro dell'app.

| Opzione | Esempio |
|---------|---------|
| `mail_host` | `smtp.tuodominio.it` (lascialo vuoto per non spedire email) |
| `mail_port` | `587` con `smtp` (STARTTLS) oppure `465` con `smtps` |
| `mail_scheme` | `smtp` o `smtps` |
| `mail_username` | `vagolo@tuodominio.it` |
| `mail_password` | la password della casella |
| `mail_from` | indirizzo mittente; se vuoto usa `mail_username` |

## Prenotazioni via email (facoltative)

Ogni viaggio può avere un indirizzo a cui inoltrare le conferme di voli,
hotel e auto: Vagolo le trasforma in prenotazioni. Le email arrivano su
Resend, che le segnala a `https://<app_url>/webhooks/resend`.

| Opzione | Esempio |
|---------|---------|
| `inbound_domain` | `abc123.resend.app` (l'indirizzo di ricezione di Resend) |
| `inbound_api_key` | chiave API di Resend con accesso completo (serve per leggere le email) |
| `inbound_webhook_secret` | segreto `whsec_…` del webhook `email.received` |

Servono tutte e tre; se ne manca una la funzione resta spenta.

## Accesso dall'esterno con Cloudflare Tunnel

L'add-on ascolta sulla porta **8099** dell'host (8080 nel container).
Nel tunnel Cloudflare già esistente aggiungi un host pubblico, per esempio
`vagolo.tuodominio.it`, con servizio:

- `http://<IP del Raspberry>:8099` (funziona sia con l'add-on Cloudflared
  sia con un `cloudflared` che gira su un'altra macchina della rete).

Poi imposta lo stesso indirizzo nell'opzione `app_url` e riavvia l'add-on.

## Dati e backup

Tutto vive nella cartella `/data` dell'add-on, inclusa nei backup di Home Assistant:

- `database.sqlite`: il database
- `app_key`: la chiave di cifratura (non perderla: senza, sessioni e dati cifrati non sono più leggibili)
- `storage/`: file caricati e log

Durante il backup l'add-on viene fermato qualche secondo, così il database
viene salvato in uno stato coerente.

## Log

I log di Laravel finiscono nel registro dell'add-on (scheda **Registro**).
