# **Specificații proiect "Heartbeat Sensor"**

**Colectivul de elaborare:**

Programator șef: **Rădulescu** Marian

Programator adjunct: **Stăgărescu** Cosmin-Ionuț

Secretar: **Tapai George**

Echipa de dezvoltare:

1. **Szilagyi** Janos-Mark
2. **Maniu** Ionuț-Cătălin

# Memoriu tehnic

## Denumire proiect

Nume proiect: **SISTEM PURTABIL DE SUPRAVEGHERE A STARII DE SANATATE**

## Nume de cod

Cod proiect: **Heartbeat Sensor**

## Prefață

Compania S.C. SoftsbooN S.R.L. a fost infiintata la Timisoara in 10 martie 2020 ca societate cu raspundere limitata.

Compania a fost infiintata ca raspuns la cererea pietei pentru echipamente medicale accesibile publicului larg.

Proiectul Heartbeat Sensor a demarat in data de 21 martie 2020 prin prezentarea unei Teme Tehnice (v Anexa 1) la sediul companiei noastre, de catre XXX, reprezentantul YYY care cu aceasta a solicitat demararea realizarii unui SISTEM PURTABIL DE SUPRAVEGHERE A STARII DE SANATATE.

## Introducere

Sistemul va monitoriza evolutia pacientilor bazata pe recomandarile date de medic fata de activitatea fizica a dansilor.

Obiectivul aplicației este de a implementa un sistem pentru supravegherea starii de  sănătate.  Sistemul va urmării evoluția pacienților care au recomandare de la medic să practice un anumit tip de sport.

Sistemul va fi compus din 4 module:
- o componentă cloud
- o aplicatie pentru introducerea/vizualizarea fișei pacientului și monitorizare
- o aplicatie mobilă
- un modul inteligent // pentru urmărire a parametrilor fiziologici

**Componenta cloud** – permite stocarea datelor pacientilor si a doctorilor. Sistemul permite utilizarea sa de catre mai multi doctori, fiecare avand un numar de pacienti proprii pe care ii poate accesa.

De asemenea, permite si accesarea datelor din fisa pacientului de catre doctori sau pacienti, prin intermediul interfetei WEB; receptia si stocarea informatiilor primite de la modulul inteligent prin intermediul aplicatiei mobile; receptia si stocarea recomandarilor si alarmelor definite de doctor pentru pacient.

**Aplicatia pentru introducerea/vizualizarea fisei pacientului si monitorizare** - faciliteaza posibilitatea doctorului de a adauga un pacient nou precum si modificarea celor existenti; stergerea sau vizualizarea fisei pacientului in cauza; crearea unor recomandari pentru pacientul in cauza; definirea unor alarme pentru un anumit pacient.

Faciliteaza posibilitatea pacientului de a-si vizualiza propria fisa; recomandarile date de catre doctor; alarmele active.

**Aplicatia mobila** este realizata pentru Smartphone cu Android.

Ea are posibilitatea de a afisa activitatile pe care pacientul va trebui sa le realizeze si calendarul acestora; afisa recomandarile doctorului; semnaliza avertizarile create de catre aplicatia mobila conform modelelor de avertizare stabilite de medic, in cazul in care sunt primite date care nu se afla in parametrii normali – de la modulul inteligent; permite transmiterea citirilor de la modulul inteligent la componenta Cloud.

Aplicatia mobila primeste informatiile de la modulul inteligent prin intermediul conexiunii Bluetooth si le va trimite componentei Cloud.

**Modulul Inteligent** este compus dintr-o placa Arduino (?), senzor XX si un modul Bluetooth care permite conectarea la Smartphone cu sistem de operare Android.

Sistemul monitorizeaza prin masurari de la senzori evolutia pacientilor.

## Glosar de termeni

## Definirea cerințelor utilizator

### Cerințe funcționale

1. **Colectarea, stocarea si distribuirea de informaţii**: informatiile referitoare la pacienţi sunt colectate si stocate intr-o baza de date. Prin intermediul unui API, acestea pot fi accesate de diferiti utilizatori. Colectarea informaţiilor se realizeaza cu ajutorul interfetei grafice, datele introduse fiind mai apoi trimise cu ajutorul API-ului si stocate in baza de date. Distribuirea implica o comunicare intre baza de date si utilizator, prin intermediul unui API. La rularea aplicatiei, API-ul va pune la dispoziția utilizatorului informatiile stocate in baza de date, oferind posibilitatea de modificare sau adaugare a unor noi date de catre utilizator, astfel fiind stabilita o comunicare bidirectionala. Baza de date va contine si informaţiile preluate de la modulul inteligent, astfel asigurandu-se centralizarea tuturor informatiilor. 

2. **Realizarea scenarilor de alarma**: doctorul va avea posibilitatea sa defineasca alarme/avertizari pentru cazul in care valorile senzorilor vor depasi limite fixate de acesta; daca sunt inregistrate informatii necesare care determina incadrarea intr-un anumit model de avertizare stabilit de doctor sunt automat declansate alarme/avertizari.

3. **Vizualizarea istoricului si graficelor de evolutie**: doctorul va avea posibilitatea de a vizualiza istorice precum si grafice de evolutie ale pacientului pe baza informatiilor stocate in baza de date. Aceste informatii sunt oferite prin intermediul interfetei. Statisticile se realizeaza pe baza datelor preluate de la modulul inteligent. 

4. **Posibilitatea de a crea recomandari**: doctorul va putea crea recomandari în privinta deciziilor care trebuie luate pentru a nu periclita  starea de sanatate a pacientului sau pentru a o aduce la un nivel acceptabil. Aceste recomandari vor conţine: tipul( ex.: bicileta, alergat, plimbare, alte tipuri de activitati fizice, etc.), durata zilnica (in minute) precum si alte indicatii. Ele sunt create pe baza datelor obtinute de la modulul inteligent.

5. **Securizarea informatiei**: doctorii pot sa acceseze informatiile referitoare doar la pacientii lor. Acestia obtin informatiile  pe baza autentificarii cu ajutorul unui email si a unei parole.  De asemenea utilizatorii pacient nu pot vizualiza decat propria fisa.

### Cerințe nefuncționale
#### Analiza de risc
### Specificații ale cerințelor de sistem
#### Cazuri de utilizare
#### Diagrame de secvența
#### Modele de stare
#### Interfețe cu alte sisteme
### Evoluția sistemului
#### Analiza swot
### Planificarea lucrărilor
#### Diagrama gantt
## Anexe
### Interfața cu utilizatorul
### Structuri de baze de date si fișiere
### Tipărirea la imprimantă (rapoarte)
