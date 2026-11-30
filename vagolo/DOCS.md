# Vagolo

Web app per pianificare viaggi di gruppo, in esecuzione sul tuo Home Assistant.

## Configurazione

| Opzione   | Descrizione |
|-----------|-------------|
| `app_url` | Indirizzo pubblico con cui raggiungi Vagolo, per esempio `https://vagolo.tuodominio.it`. Serve per i link nelle email e negli inviti. |
| `locale`  | Lingua predefinita dell'interfaccia (`it` o `en`). |
| `debug`   | Mostra gli errori dettagliati. Da tenere spento in uso normale. |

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
