Benvenuto al wiki di locomotiveJazz (app)

# Comandi d'installazione
Dopo aver scaricato il progetto per avviarne l'esecuzione, eseguire i comandi:
* `npm install`: installazione dei pacchetti di sviluppo (gulp, plugin cordova, ecc..)
* `bower install`: installazione delle librerie applicative (utilizzate in runtime applicazione javascript)

## Prerequisiti d'installazione
Assicurarsi di aver installato le seguenti applicazioni:
* node 
* npm, eseguire il comando npm -v
* cordova (versione 6.5.0)
* ionic (versione 2.2.3)

Per poter lanciare l'applicazione su dispositivo o emulatore è necessario aver installato e configurato 
* sdk android (o l'ambiente di sviluppo Android Studio)
* xcode per ios (e i relativi pacchetti di configurazione per ionic)

# Esecuzione dell'applicazione
Per debug da browser lanciare il comando:

`ionic serve`

Per lanciare l'esecuzione per le singole piattaforme, assicurarsi di aver aggiunto la piattaforma specifica al proggetto con il comando (al termine del comando deve esser presente nella cartella 'platforms' i sorgenti relativi all'applicazione nativa compilata):
* [ios]: `ionic platform add ios`
* [android]: `ionic platform add android`
Successivamente eseguire il comando `ionic run `, seguito dalla piattaforma android/ios

# Specifiche
* il font da utilizzare è [Roboto](https://fonts.google.com/specimen/Roboto?selection.family=Roboto)
