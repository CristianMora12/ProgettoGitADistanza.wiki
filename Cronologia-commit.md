# Esaminare la cronologia dei commit di una pagina wiki e tornare a uno stato precedente.
Git permette di analizzare la cronologia dei commit di una pagina attraverso il tasto **Page History** in alto a destra della pagina.

 **Page History** fornirà una lista completa dei commit effettuati, seguiti dalle informazioni dei singoli commit. 

### Ripristino delle versioni precedenti
Nella schermata **Page History**, selezionando due commit attraverso la spunta, cliccando sul tasto **Compare Revisions** sara possibile visualizzare le le modifiche che differenziano i due commit, ed inoltre con il tasto **Revert Changes** si potrà tornare una versione indietro.

### Ripristino delle versioni precedenti da locale
Le operazioni di ripristino potranno essere effettuate anche da locale seguendo le seguenti operazioni:

1. Clonare la repository attraverso il link fornito da Git attraverso il comando **git clone**.

2. Ripristinare la versione eliminando il commit tramite il comando **git reset**.

3. Effettuare un push della repository tramite il comando **git push**.
