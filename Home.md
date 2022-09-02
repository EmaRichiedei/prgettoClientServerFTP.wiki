# FTP Sender Client Server
## Client

Il client è scritto in Java.
Si presenta come una finestra per la scelta del/dei file da inviare. 
Una volta scelto i file si inviano mediante una finestra che prima instaura la connessione con il server, una volta instaurata la connessione i file 
vengono salvati sul server.

E'presente una finestra per le Impostazioni di rete, quali server, porta e che protocollo usare ( FTP o SFTP).

### Packages
[...]

## Server

Il Server è scritto in Python.
Attende che il client instauri una connessione FTP e riceve i file inviati e li salva in una cartella stabilita di defoult.
La cartella di destinazione dei file è montata su un file system Linux, il server è pensato per girare su un Rapsberry Pi1.
