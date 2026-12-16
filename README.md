# NovaGlobal — Smart Contracts (Polygon)

Contratti della vendita pubblica del token NovaGlobal (NVG) su Polygon.
Codice open source, licenza MIT.

## Contratti live

| Cosa | Indirizzo (Polygon) |
|---|---|
| Token NVG (ERC-20, 1.000.000.000 supply, 18 decimali) | `0x8E97B5Bd5a3Fe64a834cA230A2B6f56d886A3315` |
| Vendita pubblica V2 — `NovaGlobalSaleV2` | `0xAeDe2545C275F0DFaF42eE8E64b1370e0f2302D0` |
| Treasury / proprietario della vendita | `0xB2068955001002E7a62C9D82E59F56b8c520921F` |
| USDC nativo su Polygon (6 decimali) | `0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359` |

## Come funziona la vendita

- **Prezzo fisso: 0,001 USDC per 1 NVG** (1 USDC = 1.000 NVG). Il prezzo è
  una costante nel codice e non può essere cambiato.
- **Allocazione in vendita: 100.000.000 NVG** (10% della supply totale),
  raccolta massima 100.000 USDC. L'allocazione è fissa e non può essere
  aumentata: non esiste nessuna funzione per modificarla.
- Gli USDC degli acquisti vanno direttamente alla treasury.
- I token invenduti possono essere ritirati dal proprietario solo dopo la
  chiusura definitiva della vendita.
- Il contratto non è aggiornabile (nessun proxy).

Stato al 16 dicembre 2026: vendita aperta, 200 NVG venduti (0,2 USDC,
acquisto di test). Sito della vendita: https://novaglobal-nvg.vercel.app

## Verifica su Polygonscan

Il contratto è verificato su Polygonscan (Exact Match):

https://polygonscan.com/address/0xAeDe2545C275F0DFaF42eE8E64b1370e0f2302D0#code

Impostazioni di compilazione verificate:

- Compilatore: Solidity **v0.8.24**
- Licenza: MIT
- Ottimizzazione: disattivata
- EVM: CANCUN (default)

Il file `NovaGlobalSaleV2.sol` in questo repository è il sorgente
**flattened** (unico file, con le librerie OpenZeppelin incorporate),
cioè esattamente il sorgente verificato su Polygonscan.

## Compilare in locale

```bash
solc --bin NovaGlobalSaleV2.sol
```

Serve solc 0.8.24. Con il compilatore installato via `solc-select`:

```bash
solc-select install 0.8.24
solc-select use 0.8.24
solc --bin NovaGlobalSaleV2.sol
```

Il file non ha dipendenze esterne: è già flattened, non serve `npm install`
né import da `@openzeppelin`.

## Avvertenze

- Questo è un contratto di vendita a prezzo fisso. **Non promette
  rendimenti, profitti o apprezzamento del token.** Il valore di NVG può
  salire o scendere.
- Acquistare criptovalute comporta rischi, inclusa la possibile perdita
  totale del capitale.
- Leggi sempre il codice prima di interagire con un contratto, anche se
  verificato.

## Licenza

MIT — vedi `LICENSE`.
