<p align="center">
  <img src="https://raw.githubusercontent.com/GPuntobit/triad2.0/main/docs/triad-logo.webp" alt="Logo di Triad" width="160">
</p>

# Triad 2.0 — Wiki

Questa wiki è il punto di ingresso per **imparare Triad** e per **imparare a scrivere il
codice presente in questo repository**: programmi Triad, l'interprete di riferimento, il seed
in codice macchina, l'implementazione self-hosted (S1), la suite di conformità, la CLI di
sviluppo, il benchmark AI, i file per gli editor.

- **Standard:** [`SPEC.md`](https://github.com/GPuntobit/triad2.0/blob/main/SPEC.md) (Triad-Full, versione in [`VERSION`](https://github.com/GPuntobit/triad2.0/tree/main/VERSION), `0.2.0`) e
  [`SPEC-CORE.md`](https://github.com/GPuntobit/triad2.0/blob/main/SPEC-CORE.md) (Triad-Core, il sottoinsieme di bootstrap).
- **Contratto eseguibile:** [`conformance/`](https://github.com/GPuntobit/triad2.0/blob/main/conformance/README.md).
- **Piano di bootstrap:** [`BOOTSTRAP.md`](https://github.com/GPuntobit/triad2.0/blob/main/BOOTSTRAP.md); stato in [`STATUS.md`](https://github.com/GPuntobit/triad2.0/blob/main/STATUS.md);
  task in [`TASK.md`](https://github.com/GPuntobit/triad2.0/blob/main/TASK.md) e [`plan.md`](https://github.com/GPuntobit/triad2.0/blob/main/plan.md).
- **Estensioni dei sorgenti:** `.triad` (canonica) e `.td` (alias storico).

> **Cosa gira oggi — leggere prima di iniziare.**
>
> | profilo | dove è definito | eseguibile oggi? |
> |---|---|---|
> | **Triad-Core** | `SPEC-CORE.md` | **sì**: interprete di riferimento JavaScript `seed/dev/triad_core.cjs` (37/37 casi Core) e, in parte, il seed Windows `seed/windows-x86_64/seed.exe` (33 casi Core verificati in CI) |
> | **Triad-Full** | `SPEC.md` | **no**: struct, dispatch, logica, macro, contratti, budget, tracce, effetti, destrutturazione, `for`, `try`, `Float` sono specifica; nella conformance Full passa solo `errore` |
>
> L'implementazione Julia (`triad.jl`, `syntax.jl`, `test/`) è stata rimossa: Triad non
> dipende da Julia. Gli output Triad-Full mostrati in questa wiki sono i **golden** prodotti a
> suo tempo da quella implementazione e congelati in `conformance/cases/`.
>
> In questa wiki ogni esempio marcato **Output:** è un programma Triad-Core verificato con
> `node seed/dev/triad_core.cjs`; gli esempi Full sono marcati **Output (golden Full):** oppure
> non riportano output.

---

## Come usare questa wiki

Scegli un percorso:

| vuoi… | leggi |
|---|---|
| scrivere programmi Triad che girano oggi | [Parte I](Parte-I-Primi-passi) → [Parte II](Parte-II-Triad-Core) (capitoli 4–17, con esercizi) |
| conoscere il linguaggio completo dello standard | [Parte III](Parte-III-Triad-Full) (capitoli 18–32) |
| contribuire all'interprete JS, al seed, a S1, alla CLI o alla conformance | [Parte IV](Parte-IV-Codice-del-progetto) (capitoli 33–43) |
| consultare grammatica, schede rapide, errori, glossario | [Parte V](Parte-V-Riferimento) (capitoli 44–49) |

Convenzioni:

- I comandi sono mostrati per Linux/macOS (`sh`) e, quando diversi, per Windows (`cmd`/PowerShell).
- "Interprete JS" = `seed/dev/triad_core.cjs`, interprete di riferimento Triad-Core usato su
  Linux/macOS e dal runner di conformance. "Seed" = `seed/windows-x86_64/seed.exe`, interprete
  Triad-Core in codice macchina (S0). Dove si comportano diversamente lo dice il
  [capitolo 15](Parte-II-Triad-Core#cap-15).

## Indice

**[Parte I — Primi passi](Parte-I-Primi-passi)**
1. [Cos'è Triad](Parte-I-Primi-passi#cap-1)
2. [Installare ed eseguire](Parte-I-Primi-passi#cap-2)
3. [Il primo programma](Parte-I-Primi-passi#cap-3)

**[Parte II — Triad-Core passo per passo (eseguibile oggi)](Parte-II-Triad-Core)**

4. [Lessico](Parte-II-Triad-Core#cap-4)
5. [Valori, tipi e stampa](Parte-II-Triad-Core#cap-5)
6. [Variabili e assegnamento](Parte-II-Triad-Core#cap-6)
7. [Operatori ed espressioni](Parte-II-Triad-Core#cap-7)
8. [Controllo di flusso](Parte-II-Triad-Core#cap-8)
9. [Funzioni](Parte-II-Triad-Core#cap-9)
10. [Lambda, chiusure e scope](Parte-II-Triad-Core#cap-10)
11. [Liste](Parte-II-Triad-Core#cap-11)
12. [Stringhe, simboli e conversioni](Parte-II-Triad-Core#cap-12)
13. [Primitivi di bootstrap](Parte-II-Triad-Core#cap-13)
14. [Errori di esecuzione](Parte-II-Triad-Core#cap-14)
15. [Interprete JS e seed Windows: differenze](Parte-II-Triad-Core#cap-15)
16. [Pattern idiomatici Triad-Core](Parte-II-Triad-Core#cap-16)
17. [Esercizi guidati](Parte-II-Triad-Core#cap-17)

**[Parte III — Triad-Full (lo standard completo)](Parte-III-Triad-Full)**

18. [Lessico e tipi Full](Parte-III-Triad-Full#cap-18)
19. [Funzioni tipate e multiple dispatch](Parte-III-Triad-Full#cap-19)
20. [Struct](Parte-III-Triad-Full#cap-20)
21. [Controllo di flusso Full: `for`, range, comprehension, `try`](Parte-III-Triad-Full#cap-21)
22. [Logica: fatti, regole, `solve`](Parte-III-Triad-Full#cap-22)
23. [Destrutturazione](Parte-III-Triad-Full#cap-23)
24. [Errori come dati](Parte-III-Triad-Full#cap-24)
25. [Contratti](Parte-III-Triad-Full#cap-25)
26. [Budget](Parte-III-Triad-Full#cap-26)
27. [Tracce](Parte-III-Triad-Full#cap-27)
28. [Effetti dichiarati](Parte-III-Triad-Full#cap-28)
29. [Codice come dato, albero uniforme e macro](Parte-III-Triad-Full#cap-29)
30. [Builtin Full](Parte-III-Triad-Full#cap-30)
31. [Riga di comando e REPL (SPEC §14)](Parte-III-Triad-Full#cap-31)
32. [Esempi Full con output golden](Parte-III-Triad-Full#cap-32)

**[Parte IV — Il codice del progetto](Parte-IV-Codice-del-progetto)**

33. [Mappa del repository](Parte-IV-Codice-del-progetto#cap-33)
34. [L'interprete di riferimento JS (`seed/dev/triad_core.cjs`)](Parte-IV-Codice-del-progetto#cap-34)
35. [Il seed S0 Windows e il suo generatore](Parte-IV-Codice-del-progetto#cap-35)
36. [Il seed Linux (E0)](Parte-IV-Codice-del-progetto#cap-36)
37. [Self-hosting: S1 in `selfhost/`](Parte-IV-Codice-del-progetto#cap-37)
38. [Conformance: leggere, scrivere e verificare casi](Parte-IV-Codice-del-progetto#cap-38)
39. [La CLI di sviluppo `triad-cli`](Parte-IV-Codice-del-progetto#cap-39)
40. [Benchmark AI (`ai/`)](Parte-IV-Codice-del-progetto#cap-40)
41. [Editor, launcher e sito](Parte-IV-Codice-del-progetto#cap-41)
42. [Integrazione continua](Parte-IV-Codice-del-progetto#cap-42)
43. [Flusso di contributo](Parte-IV-Codice-del-progetto#cap-43)

**[Parte V — Riferimento](Parte-V-Riferimento)**

44. [Grammatica Triad-Core (EBNF)](Parte-V-Riferimento#cap-44)
45. [Schede rapide Core e Full](Parte-V-Riferimento#cap-45)
46. [Debug e problemi comuni](Parte-V-Riferimento#cap-46)
47. [Glossario](Parte-V-Riferimento#cap-47)
48. [Stato, limiti noti e fix storici](Parte-V-Riferimento#cap-48)
49. [FAQ](Parte-V-Riferimento#cap-49)


## Pagine di approfondimento

| pagina | contenuto |
|---|---|
| [Riferimento builtin Core](Riferimento-builtin-Core) | ogni primitiva Core: firma, comportamento, errori |
| [Catalogo conformance Core](Catalogo-conformance-Core) | tutti i 37 casi Core con codice, output atteso e stato (interprete JS, seed) |
| [Catalogo conformance Full](Catalogo-conformance-Full) | tutti i 12 casi Full con codice e output golden |
| [Sorgenti degli esempi](Sorgenti-esempi) | `examples/*.td` completi e task del benchmark AI con soluzioni |
| [Sorgenti self-hosted](Sorgenti-self-hosted) | tutti i file di `selfhost/` (S1) |
| [Documenti di riferimento](Documenti) | SPEC, SPEC-CORE, BOOTSTRAP, STATUS, CHANGELOG e i README del progetto |
| [Indice analitico](Indice-analitico) | voci A–Z con rimando alla sezione |

---

Sorgente di questa wiki: [`TUTORIAL.md`](https://github.com/GPuntobit/triad2.0/blob/main/TUTORIAL.md) nel repository (stesso contenuto, in un unico file).
