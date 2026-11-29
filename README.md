<div align="center">

![Le Cronache del Sigillo — illustrazione editoriale](assets/portfolio-cover.svg)

# Le Cronache del Sigillo

**RPG testuale in C#/.NET: combattimenti, missioni, progressione e cataloghi JSON.**

![C%23](https://img.shields.io/badge/C%23-Console_RPG-7D577F)
![Dotnet](https://img.shields.io/badge/.NET-10-4E6095)
![JSON](https://img.shields.io/badge/JSON-Contenuti-AD7656)
![Status](https://img.shields.io/badge/Stato-Progetto_didattico-B18C62)

[**Case study nel portfolio**](https://ilmuratore.github.io/portfolio/projects/le-cronache-del-sigillo/) · [**Codice sorgente**](Program.cs) · [**Cataloghi JSON**](Dati)

</div>

## Panoramica

Le Cronache del Sigillo è un **RPG da console** costruito come laboratorio di programmazione a oggetti. Il progetto separa i modelli dei personaggi, la gestione della partita, i sistemi di combattimento e i servizi per i dati esterni.

Le meccaniche e i contenuti si prestano a esercizi su **classi, collezioni, file, gestione dello stato, persistenza ed estendibilità**.

> [!NOTE]
> La copertina è un'illustrazione editoriale, non una schermata del gioco. Il progetto è formativo e non un videogioco distribuito.

## Funzionalità

| Sistema | Cosa contiene |
| --- | --- |
| **Avventura** | Gioco a console, menu e gestione della partita |
| **Combattimento** | Regole PvE e modalità PvP separata dalla progressione principale |
| **Personaggi** | Classi, statistiche, abilità e punti abilità |
| **Economia di gioco** | Inventario, oggetti e negozio |
| **Missioni** | Missioni e dialoghi definiti tramite cataloghi JSON |
| **Contenuti esterni** | Loader, validazione di identificativi e riferimenti |
| **Salvataggio** | Stato della partita serializzato in JSON; scrittura tramite file temporaneo |

I cataloghi includono missioni, avversari, NPC, dialoghi, equipaggiamenti e abilità: nuovi contenuti compatibili possono essere aggiunti senza riscrivere le regole di gioco.

## Stack

**C#** · **.NET 10** · **System.Text.Json** · applicazione **console**

Il file `LeCronacheDelSigillo.csproj` dichiara `net10.0`, **non .NET 8** come riportava il precedente README.

## Architettura

```text
LeCronacheDelSigillo/
├── Core/                   # Stato della partita e ciclo di gioco
├── Modelli/                # Personaggi, missioni, oggetti e abilità
├── Sistemi/                # Combattimento, negozio, checkpoint
├── Servizi/                # Caricamento, convalida e salvataggi
├── Dati/                   # Cataloghi JSON del mondo di gioco
├── Program.cs              # Punto di ingresso
└── LeCronacheDelSigillo.csproj
```

I **cataloghi** descrivono il mondo; i **salvataggi** descrivono invece il progresso della singola partita. Le modifiche ai file JSON richiedono il riavvio: non è previsto hot-reload.

## Avvio rapido

1. Installa **.NET SDK 10**.
2. Clona e apri la directory del progetto:

```bash
git clone https://github.com/ilmuratore/LeCronacheDelSigillo.git
cd LeCronacheDelSigillo
dotnet build
dotnet run
```

Prima dell'avvio puoi controllare i dati oppure utilizzare le modalità dimostrative:

```bash
dotnet run -- --validate
dotnet run -- --list
dotnet run -- --demo
```

Le opzioni sono instradate da `Program.cs` a `ContentRunner`. I file `Dati/**/*.json` vengono copiati nella directory di output durante la compilazione.

## Persistenza e limiti

- Salvataggio **manuale** dal villaggio e caricamento dal menu principale.
- Percorso di default, con esecuzione dalla radice: `Salvataggi/partita.json`.
- Scrittura con file `.tmp` prima della sostituzione; **nessun backup storico né cloud sync**.
- Checkpoint di combattimento in memoria, non un sistema di rollback persistente.
- I contenuti sono data-driven; nuovi tipi di IA o regole di abilità richiedono modifiche C#.
- Le verifiche statiche dei cataloghi **non sostituiscono** `dotnet build` e prove interattive della partita.

## Autore e licenza

[Simone Iengo](https://github.com/ilmuratore) · [Portfolio](https://ilmuratore.github.io/portfolio/)

Consulta [LICENSE](LICENSE).
