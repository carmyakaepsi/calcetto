# Calcetto

Sito del campionato di calcetto, protetto da password.

- **Ospiti**: con la password del gruppo vedono classifiche, partite, giocatori, statistiche e albo d'oro.
- **Admin**: dalla sezione *Admin* si gestisce tutto (partite, giocatori, foto, pesi, stagioni); le modifiche vengono salvate qui.

I dati sono cifrati (AES-256):

| File | Contenuto | Si apre con |
|---|---|---|
| `data.enc.json` | dati pubblici, senza nomi completi | password ospiti |
| `photos.enc.json` | foto dei giocatori | password ospiti |
| `admin-data.enc.json` | dati completi | password admin |
| `admin.enc.json` | chiave GitHub per salvare | password admin (creato al primo accesso admin) |
