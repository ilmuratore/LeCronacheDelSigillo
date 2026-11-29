<div align="center">

![Le Cronache del Sigillo — RPG console illustrativo](assets/banner.svg)

# Le Cronache del Sigillo

**RPG testuale in C# che combina sistemi di gioco orientati agli oggetti e contenuti esterni in JSON.**

[![C#](https://img.shields.io/badge/C%23-RPG-7252A5)](LeCronacheDelSigillo.csproj)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](LeCronacheDelSigillo.csproj)
[![JSON](https://img.shields.io/badge/JSON-Data_Driven-8C624C)](Dati/)
[![License](https://img.shields.io/badge/License-See_File-737373)](LICENSE)

[Portfolio case study](https://ilmuratore.github.io/portfolio/projects/le-cronache-del-sigillo/) · [Source](https://github.com/ilmuratore/LeCronacheDelSigillo)

</div>

## Panoramica

**Le Cronache del Sigillo** è un'applicazione console .NET pensata come laboratorio pratico di C# e OOP. Presenta personaggi, nemici, missioni, inventario, negozio, dialoghi e combattimenti; separa il **motore di gioco** dai **cataloghi JSON** che definiscono il mondo.

> [!NOTE]
> È un RPG a scopo didattico, non un titolo commerciale. La copertina è un'illustrazione originale e non uno screenshot del gioco.

## Funzionalità

| Area | Descrizione |
| --- | --- |
| **Gameplay** | Menu testuale, partita e combattimento PvE/PvP. |
| **Progressione** | Personaggi, classi, punti abilità e stato della partita. |
| **Contenuti** | Missioni, NPC, dialoghi, nemici, oggetti e abilità in `Dati/*.json`. |
| **Economia** | Inventario, equipaggiamento e negozio configurabile. |
| **Salvataggi** | Stato del giocatore su JSON; scrittura temporanea prima della sostituzione. |
| **Validazione** | Verifica dei riferimenti tra cataloghi, elenco e demo tramite opzioni CLI. |

## Stack tecnico

**C#** · **.NET 10** · **System.Text.Json** · **Programmazione orientata agli oggetti**

Il progetto dichiara `<TargetFramework>net10.0</TargetFramework>` nel file `LeCronacheDelSigillo.csproj`. Il requisito precedentemente indicato di .NET 8 non corrisponde al sorgente corrente.

## Architettura

```text
Program.cs
   ├── Core/           Partita, menu e schermate
   ├── Modelli/        Personaggi, missioni, abilità, oggetti
   ├── Sistemi/        Combattimento, negozio e checkpoint
   ├── Servizi/        Catalogo, loader, validatore, salvataggi
   └── Dati/           JSON del mondo e dei contenuti
```

I dati del mondo e il progresso del giocatore hanno ruoli differenti: `Dati/*.json` definisce le risorse, mentre `Salvataggi/partita.json` conserva lo stato della partita. I checkpoint di combattimento sono temporanei e non costituiscono un sistema di backup.

## Avvio rapido

Richiede **.NET SDK 10**.

```bash
git clone https://github.com/ilmuratore/LeCronacheDelSigillo.git
cd LeCronacheDelSigillo
dotnet restore
dotnet build
dotnet run
```

### Verifica dei contenuti

```bash
dotnet run -- --validate
dotnet run -- --list
dotnet run -- --demo
```

Il caricamento legge i JSON all'avvio. Le aggiunte valide ai dati diventano disponibili al successivo avvio, non attraverso hot reload.

## Contenuti e limiti

Il catalogo include missioni principali e secondarie, vari tipi di nemici, NPC, oggetti, dialoghi e abilità. I contenuti sono definiti tramite file JSON, ma nuove categorie di effetti o comportamenti richiedono modifica del codice C#.

- I dati vengono caricati all'avvio.
- Il salvataggio è manuale e non mantiene una cronologia di backup.
- Non è prevista migrazione automatica dei salvataggi se vengono rimossi ID già utilizzati.
- I file JSON devono essere validati e le meccaniche provate in esecuzione.

### Verifiche

Il README precedente riportava controlli **statici** su struttura e cataloghi, ma non una build .NET eseguita nel suo ambiente di preparazione. Questa revisione documentale non equivale a un test runtime; usare i comandi sopra nel proprio ambiente.

## Autore e licenza

[Simone Iengo](https://github.com/ilmuratore) · [Portfolio](https://ilmuratore.github.io/portfolio/) · [License](LICENSE)
