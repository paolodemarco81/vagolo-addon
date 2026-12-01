# Vagolo — repository dell'add-on per Home Assistant

Questo repository contiene solo la definizione dell'add-on. Il codice
dell'applicazione è nel repository privato `paolodemarco81/vagolo`, che
pubblica l'immagine `ghcr.io/paolodemarco81/vagolo` (linux/arm64).

## Installazione

1. **Credenziali per GHCR.** L'immagine è privata (contiene il codice), quindi
   Home Assistant deve potersi autenticare. Crea su GitHub un token *classic*
   (GHCR non accetta i token fine-grained) con il solo permesso
   `read:packages`, poi in Home Assistant:
   **Impostazioni → App → Installa app → ⋮ → Registri** e aggiungi
   (se la voce non c'è, attiva la Modalità avanzata nel profilo utente)
   - registro: `ghcr.io`
   - utente: `paolodemarco81`
   - password: il token
2. **Repository.** Sempre dallo store delle app: **⋮ → Repository** e aggiungi
   `https://github.com/paolodemarco81/vagolo-addon`.
3. Installa **Vagolo**, imposta `app_url` nella scheda Configurazione e avvia.

## Come arrivano gli aggiornamenti

```
tag vX.Y.Z su vagolo
  → GitHub Actions: test, immagine arm64 su GHCR (:X.Y.Z e :latest)
  → la pipeline aggiorna `version` in vagolo/config.yaml qui
  → Home Assistant vede l'aggiornamento al prossimo controllo dello Store
  → l'automazione qui sotto lo installa
```

Per la pipeline serve, nel repository `vagolo`, il segreto
`ADDON_REPO_TOKEN`: un token *fine-grained* limitato a questo repository con
permesso **Contents: Read and write**.

## Aggiornamento automatico

Esempio di automazione (l'entità `update.vagolo_update` può avere un nome
leggermente diverso: controlla in **Impostazioni → Entità**):

```yaml
alias: Aggiorna Vagolo
description: Installa automaticamente le nuove versioni dell'add-on Vagolo
triggers:
  - trigger: state
    entity_id: update.vagolo_update
    to: "on"
actions:
  - action: update.install
    target:
      entity_id: update.vagolo_update
    data:
      backup: true
mode: single
```

Con `backup: true` Home Assistant fa un backup dell'add-on (database incluso)
prima di aggiornarlo.
