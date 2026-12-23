# Lettore di rete ZK-502MT2.0 - istruzioni di stampa

Contenitore a ponte per Raspberry Pi 4 e amplificatore ZK-502MT2.0, circa 312 x 156 x 212 mm.

**Non ancora stampato**: pezzi controllati al computer (STL chiusi, nessuna interferenza) e con slicing di prova.
Alcune misure sono ipotesi. Prima stampa `dima_ampli` e `dima_fori` (8 minuti l'una) e misura i tuoi componenti.

## Pezzi
Strato 0,2 mm, **anche il primo**; 3 perimetri, 20 % di riempimento; nessun supporto. Gli STL sono già orientati.
Tempi e grammi vengono dallo slicing di prova in PETG per Anycubic Kobra 3 Max, ugello 0,4.

| Pezzo | Colore | Note | Tempo | Grammi |
|---|---|---|---|---|
| base | viola | fondo sul piatto, meglio PETG V-0 | 9 h 50 min | 250 |
| piloni | giallo | piastra sul piatto | 8 h 42 min | 215 |
| ponte | giallo | in piedi, tesa 5 mm | 11 h 15 min | 347 |
| frontale | giallo trasparente + viola | faccia in alto, stiratura | 4 h 21 min | 57 + 20 |
| retro | viola | faccia sul piatto | 2 h 52 min | 71 |
| supporto_frontale | nero o scuro | un colore chiaro fa passare la luce | 3 h 32 min | 95 |
| vassoio | nero o scuro | | 3 h 14 min | 77 |
| calotta_230V | nero | meglio PETG V-0 | 2 h 03 min | 49 |
| convogliatore | nero o scuro | | 1 h | 12 |
| manopole (3) | viola + giallo, PLA | `3mf/manopole.3mf` | 26 min | 6 + 1 |
| piedini_tpu (5) | TPU | faccia larga sul piatto, **pieni al 100 %** | 40 min | 8 |
| dima_ampli | qualsiasi | prova passo e fori dei potenziometri | 8 min | 3 |
| dima_fori | qualsiasi | prova pulsante e interruttore | 8 min | 3 |

I 5 piedini si incollano negli incavi sotto la base (21 mm, profondi 1,5) con una colla flessibile per TPU: 4 agli angoli e uno al centro.

Ponte, frontale e retro sono lunghi 305-312 mm: serve un piatto grande.

## Frontale a due colori
Giallo dallo strato 1 all'11 (0-2,2 mm), viola dal 12 al 15 (2,2-3,0 mm) con le scritte vuote.

- **Un colore alla volta**: `stl/frontale.stl`, pausa **prima dello strato 12** (2,40 mm nell'anteprima), cambio filamento, spurgo, ripresa senza muovere il pezzo.
- **Multicolore**: `3mf/frontale_music_player_petg_pla.3mf` (PLA viola su PETG giallo, tutti e due a 230 gradi) oppure `3mf/frontale_music_player_petg_petg.3mf`.

PLA e PETG si uniscono male: la coppia a 230 gradi è una prova da fare. Se il viola si stacca, usa la versione tutta in PETG.
