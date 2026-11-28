# PierdoLabs

[English](#english) · [Italiano](#italiano)

## English

Open source libraries by Pierdomenico Guarnieri: small, dependency-free and thoroughly tested, starting with tools for Italian data such as the *codice fiscale*.

### Libraries

| Library | What it does | Install |
|---|---|---|
| [codice-fiscale](https://github.com/PierdoLabs/codice-fiscale) | Generate, validate and decode the Italian fiscal code (*codice fiscale*), including people born abroad, with the historical register of municipalities and foreign states. PHP 7.4+. | `composer require pierdolabs/codice-fiscale` |
| [codice-fiscale-names](https://github.com/PierdoLabs/codice-fiscale-names) | Data package: first names and surnames with their frequencies, by country and Italian province. Used by `CodiceFiscale::suggestNames()`. | `composer require pierdolabs/codice-fiscale-names` |

### Principles

- **No runtime dependencies.** Each library works on its own, in any framework or in plain PHP.
- **Wide compatibility.** PHP 7.4 and later, tested on every supported version.
- **Open data only.** Every dataset comes from sources with an open licence, with attribution. Never data from leaks or scraping.
- **Tests first.** Every bug that gets fixed becomes a regression test.
- **Semantic versioning.** No breaking changes without a new major version.

### Get involved

- Questions and ideas: [Discussions](https://github.com/orgs/PierdoLabs/discussions)
- Bugs and feature requests: open an issue in the library's repository
- [Contributing guide](https://github.com/PierdoLabs/.github/blob/main/CONTRIBUTING.md) · [Security policy](https://github.com/PierdoLabs/.github/blob/main/SECURITY.md) · [Code of conduct](https://github.com/PierdoLabs/.github/blob/main/CODE_OF_CONDUCT.md)

Issues, discussions and pull requests are welcome in English or Italian.

## Italiano

Librerie open source di Pierdomenico Guarnieri: piccole, senza dipendenze e ben testate, a partire da strumenti per i dati italiani come il codice fiscale.

### Librerie

| Libreria | Cosa fa | Installazione |
|---|---|---|
| [codice-fiscale](https://github.com/PierdoLabs/codice-fiscale) | Genera, valida e decodifica il codice fiscale, anche per i nati all'estero, con l'archivio storico dei comuni e degli stati esteri. PHP 7.4+. | `composer require pierdolabs/codice-fiscale` |
| [codice-fiscale-names](https://github.com/PierdoLabs/codice-fiscale-names) | Pacchetto di dati: nomi e cognomi con le loro frequenze, per paese e per provincia italiana. Lo usa `CodiceFiscale::suggestNames()`. | `composer require pierdolabs/codice-fiscale-names` |

### Principi

- **Nessuna dipendenza a runtime.** Ogni libreria funziona da sola, in qualsiasi framework o in PHP puro.
- **Ampia compatibilità.** PHP 7.4 e successivi, con test su tutte le versioni supportate.
- **Solo dati aperti.** Ogni dataset viene da fonti con licenza aperta, con le attribuzioni. Mai dati da leak o da scraping.
- **Prima i test.** Ogni bug corretto diventa un test di regressione.
- **Versionamento semantico.** Nessuna modifica incompatibile senza una nuova versione major.

### Partecipare

- Domande e idee: [Discussions](https://github.com/orgs/PierdoLabs/discussions)
- Bug e richieste di funzionalità: apri una issue nel repository della libreria
- [Guida per contribuire](https://github.com/PierdoLabs/.github/blob/main/CONTRIBUTING.md) · [Politica di sicurezza](https://github.com/PierdoLabs/.github/blob/main/SECURITY.md) · [Codice di comportamento](https://github.com/PierdoLabs/.github/blob/main/CODE_OF_CONDUCT.md)

Issue, discussioni e pull request sono benvenute in italiano o in inglese.
