#  Welcome to the LUNA wiki!

In questo progetto realizzeremo un dispositivo dotato di IA chiamato LUNA che sarà in grado di rispondere alle proprie domande.
Questo dispositivo ha le seguenti funzionalità:
- orologio
- hub di ricarica
- modello IA
- calendario/promemoria

L'idea è quella di realizzare un **applicazione per Android** capace di eseguire in background uno **script in Python** che ci permette di avere le risposte dall'AI. Lo script usa un modello di Google con le seguenti caratteristiche:
- **Modello:** gemini-2.5-flash 
- **Contesto** di 1.000.000 token (circa 750.000 parole)
- **Knowledge** 2023/2024
- **250 MAX** richieste al giorno **(RPD)**
- **10 MAX** richieste al minuto **(RPM)**
- **250.000 MAX** token al minuto **(TPM)**
- **API:** gratuita

Successivamente useremo qualcosa che non so ancora cosa, per trasformare le parole pronunciate dall'utente in testo e trasformare poi, il testo generato dall' AI in audio.

###  Journal:

- **17/03/2026:** Entrambi i componenti hanno lavorato alla creazione di un applicazione base
- **24/03/2026:** Entrambi i componenti hanno lavorato sulla creazione di un modello per la faccia di BMO e sull'integrazione di essa sull'applicazione
- **31/03/2026:** uno dei due componenti era assente l'altro ha cercato di implementare la AI integrando nell'applicazione
- **07/04/2026:** Nonostante non ci fosse stata lezione a scuola entrambi i componenti si sono messi a lavorare e sono riusciti a implementare lo Speech-to-Text e il Text-to-Speech
- **14/04/3036:** Abbiamo iniziato a provare la nostra AI per vedere se funzionava tutto correttamente e vedere i problemi da risolvere, abbiamo iniziato a pensare al piano B dato che i compagni che si stanno occupando della parte fisica