# OxySuppliers – Suppliers & Purchase Orders for WooCommerce

Ciclo di approvvigionamento nativo dentro WooCommerce: anagrafica fornitori,
associazione prodotto-fornitore, fabbisogni, ordini di acquisto, PDF, invio al
fornitore, ricezione merce e aggiornamento di stock e costi.

Risponde a una domanda sola: **cosa devo ordinare, a quale fornitore e in quale
quantità?**

*Suppliers, reorder suggestions, purchase orders and goods receipts inside WooCommerce.*

![Che cosa riordinare: cosa sta finendo, chi lo vende, quanto comprarne e cosa è già in arrivo](.wordpress-org/screenshot-1.png)

| Un ordine al fornitore | La merce che arriva |
|---|---|
| ![Le righe dell'ordine, con i codici del fornitore](.wordpress-org/screenshot-3.png) | ![Ricezione, anche una parte alla volta](.wordpress-org/screenshot-4.png) |

Zip da installare: [Releases](https://github.com/MorfeoIT/oxysuppliers-for-woocommerce/releases/latest). WordPress 6.5+, WooCommerce 9.0+, PHP 8.1+.

## Identità tecnica (bloccata)

| | |
|---|---|
| Slug / text domain | `oxysuppliers-for-woocommerce` |
| Namespace PHP | `Oxysoft\OxySuppliers` |
| Prefisso (tabelle, opzioni, hook, capability, cron) | `oxysuppliers_` |
| Costanti | `OXYSUPPLIERS_` |
| REST | `/wp-json/oxysuppliers/v1/` |
| Lingua del codice e delle stringhe | inglese; l'italiano è una traduzione (`languages/`) |

**Mai `oxy_`**: è troppo corto, si confonde con l'ecosistema Oxygen Builder e
collide con gli altri plugin della famiglia.

## Famiglia

Fa parte di **OxyWP** insieme a OxyProfit, OxyArea, OxyWait e Easy Mobile
Product Upload. La pagina del prodotto è su
[oxywp.com](https://oxywp.com/plugins/oxysuppliers-for-woocommerce/).

Due plugin separati, due repository:

- `oxysuppliers-for-woocommerce` — il plugin gratuito, in questo repository;
- `oxysuppliers-for-woocommerce-pro` — l'add-on a pagamento, in un repository
  privato.

Nel FREE non deve esistere codice PRO dormiente sbloccato da una licenza: è la
linea guida 5 di WordPress.org sul trialware.

## Documenti

| File | Cosa contiene |
|---|---|
| `docs/01_ARCHITETTURA.md` | strati, dipendenze, regole di scrittura |
| `docs/02_MODELLO_DATI.md` | tabelle, indici, migrazioni |
| `docs/04_SICUREZZA.md` | capability, nonce, race condition, integrità stock |
| `docs/05_INTEGRAZIONE_OXYPROFIT.md` | come il costo arriva a OxyProfit |
| `docs/06_PIANO_TEST.md` | banco di prova e cosa si prova dove |

## Stato

Lo sviluppo del plugin gratuito è completo; quello che è cambiato, versione per
versione, sta nel [`CHANGELOG.md`](CHANGELOG.md). A ogni push girano in GitHub
Actions gli standard di codice, PHPStan a livello 8, le prove unitarie, quelle
dentro WordPress e la costruzione del pacchetto.

## Come si costruisce il pacchetto

```bash
bash scripts/build-package.sh
```

Quello che si distribuisce è quello che produce `git archive` (quindi le regole
`export-ignore` in `.gitattributes` sono la distinta) **più** l'unica dipendenza
di runtime, installata lì e non tenuta nel repository. Va eseguito su Linux:
`Compress-Archive` di PowerShell scrive i separatori con la barra rovescia e
WordPress si ritrova un file solo chiamato `plugin\src\Plugin.php`.
