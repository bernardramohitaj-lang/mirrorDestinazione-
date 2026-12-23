# Mirroring Git con due remoti

Qui ci sono gli appunti su come ho impostato e testato il mirroring da una cartella locale (`MirroringOrigine`) verso due repository su GitHub (`remote-a` e `remote-b`). Non c'è nessuna sincronizzazione automatica tra i due server: lavoro in locale, salvo i commit e poi aggiorno prima uno e poi l'altro.

## Passaggi

* Creo la cartella `MirroringOrigine`, ci entro, inizializzo il repo con `git init` e collego i due remoti (`remote-a` e `remote-b`) tramite `git remote add`.
* Aggiungo il file di testo, faccio staging con `git add .` e salvo il primo commit (`e45ffe2`). Poi allineo entrambi i remoti lanciando `git push --mirror remote-a` e `git push --mirror remote-b`.
* Per vedere cosa succede quando i due server non coincidono, modifico di nuovo il file in locale, faccio un secondo commit (`ece416a`) e mando l'aggiornamento solo su `remote-a`, lasciando indietro `remote-b`.
* Scarico lo stato aggiornato dei server con `git fetch --all` (non tocca i file su cui sto lavorando) e controllo la situazione con `git log --oneline --graph --all`. Dal grafico si vede `HEAD -> main` e `remote-a/main` su `ece416a`, mentre `remote-b/main` è ancora fermo su `e45ffe2`.
* Per riallineare anche il secondo repository lancio `git push --mirror remote-b`. Poi rifaccio `git fetch --all` e `git log --oneline --graph --all` per avere la conferma che tutti i puntatori siano tornati sullo stesso commit.

## Note pratiche

* `git fetch --all` non stampa molto se va tutto liscio; serve solo a prendere gli aggiornamenti dai remoti prima di guardare il grafico.
* Per vedere anche i rami remoti in `git log` serve `--all` (con il doppio trattino).
* `HEAD` resta sempre sul ramo locale (`main`), mentre i remoti compaiono come etichette affiancate allo stesso commit quando sono allineati.
* `git push --mirror` va lanciato su un remoto alla volta e replica esattamente lo stato locale sul server, quindi se in locale manca qualcosa lo cancella anche di là.
