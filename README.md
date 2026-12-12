# Traduzioni amatoriali per AGI Rebirth

Questo repository contiene i **pacchetti di traduzione** per [AGI Rebirth](https://github.com/MicheleLopsDev/agi-rebirth). Sono traduzioni amatoriali e gratuite dei giochi supportati dall'app.

## Un lavoro separato e amatoriale

- Ogni traduzione è un lavoro **amatoriale**, fatto per passione e distribuito gratis.
- È **separata dall'app**: AGI Rebirth funziona anche senza, e non contiene né i giochi né i loro testi.
- **Non contiene i giochi.** Serve la copia originale della versione supportata, che ognuno si procura da sé.
- Non è affiliata né approvata dai proprietari dei giochi e dei marchi. I titoli servono solo a dire per quale gioco è la traduzione.

## Richieste di rimozione

I giochi e i loro testi originali sono commerciali e restano dei rispettivi proprietari. Se sei titolare di diritti su un gioco e non vuoi che la sua traduzione venga distribuita, basta una semplice email a **sentieroluminoso@gmail.com**: il pacchetto viene rimosso da qui, che è l'unico posto da cui l'app lo scarica.

## Traduzioni disponibili

| Gioco | Versione del gioco | Lingua | Pacchetto |
| --- | --- | --- | --- |
| Leisure Suit Larry in the Land of the Lounge Lizards (1987) | AGI 2.440 | Italiano | `lsl1-it-4.zip` |

## Come si installa

**Dall'app:** dentro il gioco tocca **Lingua** e scegli la lingua. Sul telefono **Lingua** è sotto **Tasti**. L'app scarica il pacchetto e prima di installarlo ne controlla l'impronta SHA-256.

**A mano:** scarica lo zip dalla pagina [Releases](https://github.com/MicheleLopsDev/agi-rebirth-translations/releases) e importalo con **Importa una traduzione**, senza estrarlo.

Per tornare all'inglese, in **Lingua** scegli **Inglese**.

## Cosa c'è in un pacchetto

Ogni pacchetto è uno zip normale, senza password: chiunque può aprirlo e controllarlo.

| File | Contenuto |
| --- | --- |
| `pack.json` | Gioco, versione dell'interprete AGI, lingua, versione del pacchetto e autori |
| `strings_<lingua>.json` | I testi tradotti |
| `LEGGIMI.txt` | Questa nota in breve |
| `LICENSE.txt` | A chi appartiene il testo originale e come si può usare la traduzione |

`index.json` è l'elenco che legge l'app: per ogni pacchetto riporta l'indirizzo e l'impronta SHA-256.

## Come si pubblica un pacchetto

Con i tool del repository dell'app:

```powershell
.\gradlew.bat -q :tools-extractor:run --args="--pack <strings_it.json> <versione> <autori> <email> <lsl1-it-N.zip>"
.\gradlew.bat -q :tools-extractor:run --args="--index <index.json> <lsl1-it-N.zip> https://github.com/MicheleLopsDev/agi-rebirth-translations/releases/download/lsl1-it-N/lsl1-it-N.zip Italiano"
```

Poi si crea la release `lsl1-it-N` (N è la versione) con lo zip allegato e si fa il commit di `index.json`.

**Per togliere un pacchetto** si cancella la sua release e si toglie la sua riga da `index.json`. Le app non lo vedranno più.
