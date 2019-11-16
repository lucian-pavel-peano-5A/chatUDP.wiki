SPIEGAZIONE CLIENT
Si avvia la ChatUDPclient e si connette alla porta di un server con la dichiarazione di un indirizzo IP. 
Dopo che avvenuta la connessione il client puo ricevere i messaggi inviati da altri client al server che subito dopo arrivano a lui.
Con il Client viene lanciato un paio di codici che servono ad ricevere ed inviare i vari messaggi.
Per ricevere i messaggi si utilizza un DatagramPacket che ci permette di inviare i messaggi che contiene al suo interno un buffer di byte.
Mentre il datagramSocket apre un connessione tra i client e i server.

SPIEGAZIONE SERVER
Si avvia il ServerUDPEcho e il server va online nella rete la quale si trova ,nel nostro caso la scuola, e si mette in attesa un messaggio da un client o piu' di uno.
Il server funziona in modo che si mette in ascolto e appena riceve un messaggio lo mette in output e attende altri messaggi dai vari client, nel fratempo è stato lanciato un programma che permette la ricezione e l'invio dei messaggi che sfrutta i datagramPacket e i datagramSocket.

DatagramSocket
Il DatagramSocket è un socket che ci permette di collegare ,in questo caso, una serie di client e un server.
Il DatagramSocket ci permette di creare dei canali di trasmissione tra due o più computer.
DatagramPacket
Il DatagramPacket è la creazione di un pacchetto che verrà inviato ad un server tramite un buffer.