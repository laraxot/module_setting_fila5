# Setting — configurazioni Laraxot (in costruzione)

Modulo scaffold per la gestione delle configurazioni applicative nell’ecosistema Laraxot: preferenze, parametri di sistema e connessioni database, ancora in costruzione.

## Perché esiste

Ogni base Laraxot ha parametri da gestire senza toccare `.env` o codice: Setting sarà il mattoncino unico per questo, invece di tabelle di configurazione reinventate in ogni app.

## Cosa fa

- Struttura modulo nwidart completa: `app/`, `config/`, `database/`, `lang/`, `resources/`, `routes/`, `tests/`, `docs/`.
- Modelli presenti in `app/Models`: `Setting` e `DatabaseConnection` (uso effettivo da verificare).
- Provider modulo e pannello Filament dichiarati in `module.json`.

## Confini — cosa non fa

- Stato scaffold: pannello, persistenza completa e API di configurazione da verificare prima di farci affidamento.
- Non gestisce segreti di infrastruttura: credenziali e `.env` restano fuori dal modulo.
- Non duplica le impostazioni dei singoli moduli: confini da fissare in `docs/`.

## Stack e requisiti

- PHP ^8.3 (`composer.json`: `laraxot/module_setting_fila5`, MIT).
- Laravel con Filament 5, moduli nwidart.

## Installazione e uso

Si monta come modulo in una base Laraxot; allo stato attuale va trattato come scaffold in sviluppo, non come funzionalità pronta. Dettagli in `docs/`.

## Documentazione

Documentazione in `docs/`.

## Sviluppo

- Branch di lavoro: `dev`.
- Prima di modificare: leggere `docs/` se presente e rispettare le convenzioni Laraxot (moduli grandi e chiari, niente duplicati di dominio).
- Contributi via issue e pull request su GitHub, con descrizione del cambiamento e verifica effettuata.

## Licenza

MIT (dichiarata in `composer.json` e `LICENSE`).
