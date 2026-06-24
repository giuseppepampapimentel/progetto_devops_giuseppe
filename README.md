# progetto_devops_giuseppe

## Descrizione
Questo progetto mostra come eseguire il deploy di un semplice sito statico utilizzando Docker e Nginx.
L'obiettivo di questo progetto è stato quello di dimostrare competenze base in containerizzazione, gestione immagini e deply tramite server web leggero.

## Struttura
Ho strutturato il mio progetto in questa maniera
1. progetto_devops
     - index.html
     - Dockerfile
  
## Dockerfile
Il Dockerfile utilizza l'immagine ufficiale di Nginx e copia i dile statici nella directory servita dal web server.

## esecuzione del progetto
1. Per costruire l'immagine Docker, bisogna dal terminale della cartella digitare questo codice:
docker build -t progetto_devops .
2. Mentre per avviare il container bisogna digitare:
   docker run -d -p 8080:80 progetto_devops
3. E per finire, inserire http://localhost:8080 per visualizzare il lavoro
