Welcome to the Monkey wiki!

**Costanti**
Le costanti definite nella libreria sono:

**D1,D2,D3,…. D13** -> i cui valori sono rispettivamente 0,1,2,3….,13 tali costanti possono essere usate nei comandi C o della libreria per identificare i relativi pins di ingresso e uscita digitali della scheda Arduino.  Es: digitalWrite(D1,LOW);

**ON, OFF** -> i cui valori sono rispettivamente 1 e 0. Es: digitalWrite(D1,ON);

**MaxTimers** = 10 -> numero massimo di timers attivabili nel programma. 

**MaxButton**=10 -> numero massimo di pulsanti.

**Comandi**:

**INGRESSI(D0,D1,......Dn);**  imposta come ingressi i pin specificati tra parentesi. Es. INGRESSI(D0,D3,D5); imposta D0,D3,D5 come INPUT

**USCITE(D0,D1,....Dn);** -> imposta come uscite i pin specificati tra parentesi. Es. USCITE(D1,D2,D4); imposta come uscite D1,D2,D4

**ACCENDI(D0,....Dn);** -> imposta ad HIGH i pin specificati tra parentesi tonde. ES ACCENDI(D1,D4); imposta ad HIGH le uscite D1 e D4.  Il comando può essere richiamato anche con il sinonimo: ATTIVA(D1,D2,…Dn);
 
**SPEGNI(D0,...Dn);** -> imposta a LOW i pin specificati tra parentesi tonde. Es. SPEGNI(D1,D4); Il comando può essere chiamato anche con il suo sinonimo DISATTIVA(D1,…Dn);

**AZZERA_PIN;** -> imposta tutti i pin della scheda da 0 a 13 a LOW

**Funzioni logiche**

**SONO(stato,D0,...Dn)** -> funzione che ritorna un valore logico vero se TUTTI i pin specificati sono nello stato indicato come primo argomento (ON oppure OFF). ES. SONO(ON,D0,D3) -> ritorna true se D0 e D3 sono a livello HIGH oppure SONO(OFF,D5) ritorna true se il pin D5 è a livello LOW

**ALCUNI(stato,D0,...Dn)** -> funzione che ritorno un valore logico true se almeno uno dei pin specificati è nello stato indicato come primo argomento. ES. ALCUNI(ON,D0,D3,D5) -> ritorna true se D0 o D3 o D5 sono a HIGH ; ALCUNI(OFF,D0,D3) -> ritorna vero se o D0 o D3 è LOW.

**Istruzioni condizionali:**

Sono istruzioni condizionali equivalenti ad if (condizione) {} else {} solo espresse in linguaggio corrente

**SE**(condizione) **ALLORA** azione **FINESE**

**SE** (condizione) **ALLORA** azione **ALTRIMENTI** azione1 **FINESE** 

Le istruzioni condizionali verificano se la condizione indicata in (condizione) è vera in caso affermativo esegue quanto segue dopo la parola ALLORA altrimenti esegue se specificato quello che segue la parola ALTRIMENTI. In tutti e due i casi l’istruzione SE deve chiudersi con la parola FINESE
ES. 
SE (SONO(ON,D0,D3,D5)) ALLORA 
      ACCENDI(D1,D2,D4); 
FINESE

**Operatori logici **

Per semplificare la scrittura del codice in linguaggio naturale, nella libreria sono definiti i seguenti operatori logici che possono sostituire i consueti operatori del C : &&,||, !

**E** -> operazione AND equivalente a && del C

**O** -> operazione OR equivalente a || del C

**NON** -> operazione NOT equivalente a ! del C.

Esempi: 
SE (SONO(ON,D0,D4) E SONO(OFF,D3)) ALLORA ...  FINESE -> se D0 e D4 sono HIGH e D3 è LOW allora esegui quanto indicato...
SE (SONO(ON,D0,D4) O SONO(ON,D3,D5)) ALLORA ...  FINESE esegue quanto indicato dopo ALLORA, se sono ON i pin D0 e D4 oppure sono ad ON i pin D3 e D5.

**TEMPORIZZATORI**

La libreria mette a disposizione una serie di comandi per far eseguire una determinata azione per un certo tempo specificato, come accendere un LED per un certo numero di secondi, senza però utilizzare il comando delay di Arduino e quindi senza interrompere l’esecuzione del programma mentre il Led è acceso.
Nel programma posso essere definiti un massimo di 10 temporizzatori indipendenti, se occorrono di più occorre modificare la costante MaxTimers nel file monkey.h

Ci sono quattro tipi differenti di temporizzazione, uno che esegue un’azione immediatamente all’avvio per un numero prestabilito di millisecondi, un che esegue l’azione dopo un certo numero di millisecondi dal suo avvio, uno che esegue un’azione ogni un certo numero di millisecondi.  Infine è possibile definire un quarto tipo di temporizzatore per far lampeggiare un Led. 

Il comando per definire un temporizzatore è:

**TIMER**(ID,azione,PER(millisecondi)|TRA(millisecondi)|OGNI(millisecondi)); -> ID è un numero intero univoco da 1 a 10, che identifica il temporizzatore. Azione è un’istruzione o comando che deve essere eseguita, infine occorre spedicare il tipo di temporizzazione:
 
* **PER**(millisecondi) -> esegue l'azione subito e rimane attiva per il numero di millisecondi specificato. ES TIMER(1,ACCENDI(D1,D2),PER(2000)); -> imposta e mantiene ad HIGH i pins D1 e D2, per 2 secondi, poi vengono riportati allo stato precedente all'avvio del TIMER.
 
* **TRA**(millisecondi) -> esegue l'azione dopo i millisecondi specificati. ES TIMER(2,ACCENDI(D5),TRA(10000)); -> porta ad HIGH il pin D5 dopo 10 secondi da quando viene avviato il timer.
 
* **OGNI**(millisecondi)-> esegue l'azione ogni millisecondi specificati ES TIMER(3,digitalWrite(D5,HIGH),OGNI(1000)); porta a LOW il pin D5 ogni secondo. 
    
I TIMER DEVONO essere dichiarati nella sezione loop del programma e 
void setup(){
…
}
void loop(){
TIMER(3,digitalWrite(D5,HIGH),OGNI(1000));
…
}

Dopo la dichiarazione per avviarli occorre dare il comando **AVVIATIMER**(ID1, ID2…..IDn); oppure con il suo sinonimo **START**(ID); . AVVIATIMER può avviare può timer contemporaneamente, mentre START, un solo timer il cui ID è specificato tra aprentesi 

Esempi
TIMER(3,digitalWrite(D5,HIGH),OGNI(1000));
TIMER(4,digitalWrite(D5,HIGH),TRA(1000));
TIMER(5,digitalWrite(D5,HIGH),PER(1000));

    .....
START(3); -> da qui viene avviato il timer. 
AVVIATIMER(4,5);
…

Per fermare un timer attivo, prima dello scadere del tempo si usa il comando **FERMATIMER**(ID1,…IDn); oppure il sinonimo **STOP**(X)  che ferma il timer specificato tra parentesi.

Es.: si avvia un timer che attiva un’uscita di Arduino per 10 secondi, se in questo arco di tempo gli ingrssi D1 e D2 vengono attivati allora interrompe l’esecuzione del timer e riporta l’uscita D5 allo stato iniziale.  
TIMER(5,digitalWrite(D5,HIGH),PER(10000));
SE (SONO(ON,D1,D2)) ALLORA 
FERMATIMER(5) 
FINESE

Più timer possono essere concatenati: ad esempio se si vuole far accendere un led collegato a D3 per 2 secondi ogni 10 secondi, in questo caso si usano due timer distinti:
TIMER(1,ACCENDI(D3),PER(2000));
TIMER(2,START(1),OGNI(10000));
START(2);

**Lampeggiante**

La quarta modalità di temporizzazione di un timer è quella di lampeggiante che può essere attivata con il comando:
**TIMER**(ID,azione, TONOFF(tOn,tOFF));  ad esempio per far lampeggiare due led collegati rispettivamente a D3 e D4 e on una frequenza di lampeggio di 2 secondi in cui per un secondo sono accesi e per uno sono spenti il comando è: TIMER(3, ACCENDI(D3,D4),TONOFF(1000,1000)); in alternativa si può usare n sinonimo di TIMER che è LAMP (lampeggiatore) : LAMP(3,ACCENDI(D3,D4),TONOFF(1000,1000));

Es. : se vogliamo far lampeggiare 2 led distinti premendo un pulsante collegato a D8 e fermare il lampeggio dopo 20 secondi si possono usare due timer cosi configurati.
 
LAMP(1, ACCENDI(D2,D3),TONOFF(1000,1000));
TIMER(2,FERMATIMER(1),TRA(20000));
SE (SONO(ON,D8)) ALLORA  
AVVIATIMER(1,2);
FINESE

**Pulsanti**

Nella libreria sono presenti delle macro per facilitare l’uso di pulsanti ed interruttori, come nel caso dei Timer sono definibili un massimo di 10 oggetti pulsante, numero che può essere cambiato, nel file monkey.h moficando la costante MaxButton.

Anche i pulsanti devono essere definiti all’interno della sezione loop di Arduino e per farlo si usa il comando:
**PULSANTE**(Id, Expr,AzioneOn, AzioneOFF); -> l’Id come nel caso dei TIMER deve essere un numero intero da 1 a 10 e che serve per identificare in modo univoco il pulsante, Expr è un’espressine logica, che indica quando il pulsante deve essere attivato o disattivato, normalmente è un’istruizone del tipo digitaleRead(pin) o SONO(ON,D1…Dn). AzioneOn è il comando che verrà eseguito quando l’espressione logica definita in precedenza ha valore “vero” e solitamente è un comando per far attivare un’uscita di Arduino come ACCENDI(D2,D3); mentre il parametro  AzioneOFF è l’azione che deve essere eseguita quando il valore dell’espressione logica, assume un valore = “Falso” , del tipo SPEGNI(D2,D3); .

Quando si definisce un pulsante, di default viene impostato come un pulsante Push on Push off. Ovvero un pulsante che quando viene premuto la prima volta fa eseguire l’azione AzioneON, mentre la seconda volta che viene premuto fa eseguire l’azioneOFF . Ad esempio se vogliamo definire un pulsante che sia collegato al pin 8 e che quando viene premuto al prima volta accende una luce collegata al pin2 e quando viene premuto una seconda volta la fa spegnere, si può scrivere:

PULSANTE(1,SONO(ON,D8),ACCENDI(D2),SPEGNI(D2));

Sono previste 3 tipologie differenti di pulsanti: 
quella di default  push on push off;  quella in cui il pulsante esegue l’azioneON quando viene premuto ed esegue l’azioneOFF appena viene rilasciato; ed infine la modalità interruttore, simile a push on, in cui viene eseguita l’azioneOn quando chiudiamo l’interruttore ed esegue l’azioneOFF quando lo apriamo. 

Per cambiare tipologia del pulsante si usa il comando **TIPOPULSANTE**(Id,Tipo);  con in cui Id un  numero intero che identifica il pulsante, il medesimo usato nel comando di definizione del pulsante interessato . Tipo invece è una costante che indica una delle tre tipologie di pulsante, indentificate con delle costati e per l’esattezza:  

**PONPOFF** -> Push On Push Off

**PUSHON** –> Push On

**INTERRUTTORE** ->  interruttore  

Es.: definire un pulsante che quando viene premuto avvia un timer per accendere una luce collegata a D4 per 50 secondi, in questo caso il pulsante deve eseguire l’azione solo nel momento in cui viene premuto, quindi si può usare un pulsante di tipo push on:

void start() {

…..

TIPOPULSANTE(1,PUSHON);

}

void loop() {

TIMER(1,ACCENDI(D4),PER(50000));

PULSANTE(1,SONO(ON,D8),START(X),NULLA);

}

il pulsante 1 quando viene premuto fa partire il timer 1 che attiva l’uscita D4, per 50 secondi, quando viene rilasciato non fa nulla, l’Azione ‘NULLA’ non esegue nessun tipo di azione. 

**Nomi di pulsanti e timer.**

I pulsanti ed i timer vengono identificati con un numero intero che va da uno a 10, ma per facilitare la programmazione è possibile assegnare un nome simbolico a questi oggetti, sarà poi il compilatore a sostituire i nomi con il relativo numero intero. 

Per definire il nome dei timers e dei pulsanti  si usano i comandi:

**NOME_TIMER**(nome1,nome2,nome3….. nomex); 

**NOME_PULSANTE**(nome1, nome2,….nomex);

Es. 

NOME_TIMER(luce_scale, luce_esterno, termoconvettore); 

NOME_PULSANTE(pulsante_scale, luce_esterno,riscaldamento);

void setup() { …}

void loop(){

TIMER(luce_scale,ACCENDI(D3),PER(20000));

PULSANTE(pulsante_scale,SONO(ON,D1),START(luce_scale),NULLA);

}

Le istruzioni per assegnare i nomi ai timers e ai pulsanti devono essere scritte sopra i blocchi setup()  e loop(), in modo che siano viste come variabili globali.

**Azioni ed istruzioni multiple**

All’interno dei comandi timer ed interruttore, si possono far eseguire azioni multiple, basta separare le singole azioni o istruzioni con un **;**
ad esempio 

TIMER(1,ACCENDI(D3,D4);SPEGNI(D2);digitalWrite(D1,HIGH),PER(20000));

per chiarezza di listato il comando si può spezzare in più righe:

TIMER(1,ACCENDI(D3,D4);

SPEGNI(D2);

digitalWrite(D1,HIGH),PER(20000));

**Programmi di esempio**

Occorre accendere la luce delle scale tramite un relè collegato al pin D2 per 50 secondi, premendo un pulsante collegato al pin D5 ed eventualmente fermare il timer e spegnere la luce se viene premuto un pulsante collegato al pin D6. 

<monkey.h>

void setup(){

	USCITE(D2);

	INGRESSI (D5,D6);

TIPOPULSANTE(1,PUSHON);

TIPOPULSANTE(2,PUSHON);

}

void loop() {

TIMER(1,ACCENDI(D2),PER(50000));  //definisco il timer della luce scale.

PULSANTE(1,SONO(ON, D5),START(1),NULLA); //pulsante di accensione luce scale.

PULSANTE(2,SONO(ON D6),STOP(1),NULLA); //pulsante di spegnimento anticipato luci 

}

Apri cancello motorizzato: il cancello si apre premendo il pulsante collegato a D5, si richiude premendo il pulsante D6, inoltre a fine corsa cancello aperto, un interruttore, fa andare ad on il pin D4 di Arduino, mentre a fine corsa del cancello chiuso un altro interruttore fa andare ad on il pin D3. Mentre il cancello è in movimento una luce collegata tramite relè al pin D7 deve lampeggiare.  Il motore è collegato alla scheda tramite D8 e D9 che rispettivamente azionano la chiusura del cancello e l’apertura. 

<monkey.h>

NOMI_PULSANTI(apri,chiudi,finecorsaChiuso,finecorsaAperto);

void setup(){

INGRESSI(D5,D6,D4,D3);

USCITE(D7,D8,D9);

TIPOPULSANTE(apri,PUSHON);

TIPOPULSANTE(chiudi,PUSHON);

TIPOPULSANTE(finecorsaAperto,PUSHON);

TIPOPULSANTE(finecorsaChiuso,PUSHON);

}

void loop(){ 

LAMP(1,ACCENDI(D7),TONOFF(1000,1000)); //lampeggiante

PULSANTE(apri,ACCENDI(D9);START(1),NULLA); //pulsante per l’apertura del cancello, avvia il motore ed il lampeggiante. 

PULSANTE(chiudi,ACCENDI(D8);START(1),NULLA);//pulsante per la chiusura, avvia il motore ed il lampeggiante. 

//per bloccare il motore ed il lampegginate e fine corsa del cancello si usano  altri due oggetti pulsanti.

PULSANTE(finecorsaChiuso,SPEGNI(D8);STOP(1),NULLA);

PULSANTE(finecorsaAperto,SPEGNI(D9);STOP(1),NULLA);

}

