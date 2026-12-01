# Scaletta dicembre 2026

Cheatsheet per il concerto dell'orchestrina: i brani in ordine di scaletta con la griglia degli accordi, i giri da spuntare e un pulsante per ascoltare la melodia.

Tutto sta in `index.html`: si apre direttamente nel browser, senza installare niente.

- **Griglie**: una casella = una battuta, casella vuota = l'accordo prosegue; "1." e "2." sono prima e seconda volta.
- **Giri**: un quadratino per giro, da toccare per spuntare quelli in cui si suona (le spunte restano salvate nel browser).
- **Pulsante rosso (Ascolta)**: due battute di metronomo (l'anacrusi entra nella seconda) e poi la melodia completa con ritornelli e finali, ripetuta per tutti i giri (un giro per quadratino, cerchiato quello in corso). Con − e + si cambia il tempo di 5 bpm alla volta (il numero è nell'unità dello spartito).
- **Segui**: mentre suona, la battuta corrente si accende nella griglia e un puntino batte i tempi (rosso sul primo). Il **pulsante grigio (Muto)** fa lo stesso senza melodia, dopo le due battute di metronomo.

Accordi, melodie e giri sono trascritti dagli spartiti della cartella condivisa sul Drive: qualche nota può essere sbagliata.

Le melodie sono nell'oggetto `MEL` dentro lo script: per ogni brano `s` contiene le sezioni (nota:durata in sedicesimi, `r` = pausa, `@bpm` cambia tempo) e `f` l'ordine in cui si suonano; `GIRI` dice cosa suona ogni giro quando non è il brano intero; `MAP` dice in quale casella della griglia cade ogni battuta.
