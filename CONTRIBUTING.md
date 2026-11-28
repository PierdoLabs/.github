# Contributing / Contribuire

[English](#english) · [Italiano](#italiano)

## English

Thanks for helping improve PierdoLabs libraries. This guide applies to every repository of the organization, unless a repository has its own `CONTRIBUTING.md`.

You can write issues, discussions and pull requests in English or Italian.

### Before you start

- **Questions** go in [Discussions](https://github.com/orgs/PierdoLabs/discussions), not in issues.
- **Bugs:** open an issue with the bug report form. Include the library version, the PHP version and a minimal example.
- **New features or large changes:** open an issue or a discussion first, so we can agree on the approach before you write code.
- **Security vulnerabilities:** never open a public issue. Follow the [security policy](SECURITY.md).
- **Personal data:** never paste real fiscal codes, names or other data of real people. Use invented data.

### Development setup

```bash
git clone https://github.com/PierdoLabs/<repository>.git
cd <repository>
composer install
composer test
```

### Rules for code

- **PHP 7.4 compatibility.** Don't use features added later: `enum`, `readonly`, `match`, named arguments, union types, `str_contains()` and similar. The CI runs the tests on every PHP version from 7.4 on.
- **No runtime dependencies.** Development dependencies (such as PHPUnit) are fine.
- **Keep it minimal.** No abstractions for a single implementation, no framework adapters inside the library.
- **Every bug fix comes with a test** that fails without the fix.
- **Language:** identifiers in English. Comments, error messages and documentation follow the language already used in the repository (Italian in the current libraries).

### Rules for data

- Only sources with an **open licence** that allows redistribution. State the source and the licence in the pull request and in the README attributions.
- **Never** datasets derived from leaks, scraping or personal data collected without a legal basis.

### Commits and pull requests

- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `test:`, `chore:`, `ci:`.
- One topic per pull request. Update the README if the behaviour or the API changes.
- Make sure `composer test` passes before opening the pull request.

### Licence

By contributing, you agree that your contribution is released under the licence of the repository you contribute to (for example MIT for the code, CC BY 4.0 for the names dictionary).

## Italiano

Grazie per voler migliorare le librerie PierdoLabs. Questa guida vale per tutti i repository dell'organizzazione, salvo quelli che hanno un proprio `CONTRIBUTING.md`.

Issue, discussioni e pull request si possono scrivere in italiano o in inglese.

### Prima di iniziare

- **Le domande** vanno nelle [Discussions](https://github.com/orgs/PierdoLabs/discussions), non nelle issue.
- **Bug:** apri una issue con il modulo per i bug. Indica la versione della libreria, la versione di PHP e un esempio minimo.
- **Nuove funzionalità o modifiche grandi:** apri prima una issue o una discussione, così ci accordiamo sull'approccio prima che tu scriva il codice.
- **Vulnerabilità di sicurezza:** mai in una issue pubblica. Segui la [politica di sicurezza](SECURITY.md).
- **Dati personali:** non incollare mai codici fiscali, nomi o altri dati di persone reali. Usa dati inventati.

### Ambiente di sviluppo

```bash
git clone https://github.com/PierdoLabs/<repository>.git
cd <repository>
composer install
composer test
```

### Regole per il codice

- **Compatibilità con PHP 7.4.** Non usare funzionalità arrivate dopo: `enum`, `readonly`, `match`, named arguments, union types, `str_contains()` e simili. La CI esegue i test su tutte le versioni di PHP dalla 7.4 in poi.
- **Nessuna dipendenza a runtime.** Le dipendenze di sviluppo (come PHPUnit) vanno bene.
- **Il minimo indispensabile.** Niente astrazioni per una sola implementazione, niente adapter per framework dentro la libreria.
- **Ogni correzione ha il suo test**, che fallisce senza la correzione.
- **Lingua:** identificatori in inglese. Commenti, messaggi d'errore e documentazione seguono la lingua già usata nel repository (italiano nelle librerie attuali).

### Regole per i dati

- Solo fonti con **licenza aperta** che permetta la ridistribuzione. Indica la fonte e la licenza nella pull request e nelle attribuzioni del README.
- **Mai** dataset derivati da leak, scraping o dati personali raccolti senza base giuridica.

### Commit e pull request

- I messaggi di commit seguono i [Conventional Commits](https://www.conventionalcommits.org/it/): `feat:`, `fix:`, `docs:`, `test:`, `chore:`, `ci:`.
- Un solo argomento per pull request. Aggiorna il README se cambiano il comportamento o l'API.
- Controlla che `composer test` passi prima di aprire la pull request.

### Licenza

Contribuendo accetti che il tuo contributo sia distribuito con la licenza del repository a cui contribuisci (per esempio MIT per il codice, CC BY 4.0 per il dizionario dei nomi).
