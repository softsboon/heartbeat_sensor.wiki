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

#### Actori

Un actor, specifica un rol jucat de o entitate externa care interationeaza cu subiectul (de exemplu prin schimbul de semnale si date), un utilizator uman al sistemului, un alt sistem sau hardware care utilizeaza servicii ale subiectului.

Termenul "rol" este utilizat ca informal ca un tip, grup sau o proprietate particulara a utilizatorilor care necestia servicii specifice de la subiectul modelat, cu cazuri de utilizare asociate. Cand o entitate externa interactioneaza cu subiectul, joaca rolul unui actor specific. Acea entitate unica poate juca mai multe roluri diferite si un rol specific poate fi jucat de una sau mai multe instante diferite.

* Administrator
    * configureaza aplicatia folosind interfata web
    * adauga/sterge/activeaza/dezactiveaza conturile pentru utilizatori de tip Medic
    * adauga/sterge/activeaza/dezactiveaza conturi de tip Pacient
* Medic
    * adauga/sterge/activeaza/dezactiveaza conturi de tip Pacient
    * adauga/sterge/completeaza fisa pacientului
    * vizualizeaza datele primite de la sistemul de monitorizare
    * seteaza alarme pentru datele monitorizate
    * trimite recomandari pacientilor
* Pacient
    * activeaza contul in aplicatia web cu datele primite de la Medic
    * inregistreaza un dispozitiv mobil care va fi folosit pentru transmiterea datelor primite de la modulul de monitorizare
    * vizualizeaza fisa proprie
    * vizualizeaza recomandarile facute de medic
    * vizualizeaza alarmele

* Server cloud
    * trimite recomandari si alarme catre aplicatia pentru smartphone
* Aplicatia pentru smartphone
    * trimite datele primite de la modulul inteligent catre server
* Modulul inteligent
    * trimie datele colectate catre aplicatia de smatphone


1. **Colectarea, stocarea si distribuirea de informaţii**: informatiile referitoare la pacienţi sunt colectate si stocate intr-o baza de date. Prin intermediul unui API, acestea pot fi accesate de diferiti utilizatori. Colectarea informaţiilor se realizeaza cu ajutorul interfetei grafice, datele introduse fiind mai apoi trimise cu ajutorul API-ului si stocate in baza de date. Distribuirea implica o comunicare intre baza de date si utilizator, prin intermediul unui API. La rularea aplicatiei, API-ul va pune la dispoziția utilizatorului informatiile stocate in baza de date, oferind posibilitatea de modificare sau adaugare a unor noi date de catre utilizator, astfel fiind stabilita o comunicare bidirectionala. Baza de date va contine si informaţiile preluate de la modulul inteligent, astfel asigurandu-se centralizarea tuturor informatiilor. 

2. **Realizarea scenarilor de alarma**: doctorul va avea posibilitatea sa defineasca alarme/avertizari pentru cazul in care valorile senzorilor vor depasi limite fixate de acesta; daca sunt inregistrate informatii necesare care determina incadrarea intr-un anumit model de avertizare stabilit de doctor sunt automat declansate alarme/avertizari.

3. **Vizualizarea istoricului si graficelor de evolutie**: doctorul va avea posibilitatea de a vizualiza istorice precum si grafice de evolutie ale pacientului pe baza informatiilor stocate in baza de date. Aceste informatii sunt oferite prin intermediul interfetei. Statisticile se realizeaza pe baza datelor preluate de la modulul inteligent. 

4. **Posibilitatea de a crea recomandari**: doctorul va putea crea recomandari în privinta deciziilor care trebuie luate pentru a nu periclita  starea de sanatate a pacientului sau pentru a o aduce la un nivel acceptabil. Aceste recomandari vor conţine: tipul( ex.: bicileta, alergat, plimbare, alte tipuri de activitati fizice, etc.), durata zilnica (in minute) precum si alte indicatii. Ele sunt create pe baza datelor obtinute de la modulul inteligent.

5. **Securizarea informatiei**: doctorii pot sa acceseze informatiile referitoare doar la pacientii lor. Acestia obtin informatiile  pe baza autentificarii cu ajutorul unui email si a unei parole.  De asemenea utilizatorii pacient nu pot vizualiza decat propria fisa.

### Cerințe nefuncționale

#### Analiza de risc

Elemente hardware si de interfatare care se pot defecta în urma exploatarii lor :
1. Monitorul
2. Periferice de intrare : tastatura, mouse
3. Componente hardware : hard-disk, placa de baza, procesor
4. Smartphone
5. Placa Arduino
6. Senzorul de puls

In cazul aparitiei unor defectiuni la elementele prezentate mai sus,  se va proceda astfel:

##### 1. Defectarea monitorului
**Cauze**:
- tehnice
- mecanice: loviri accidentale
- deteriorarea butoanelor, a cablurilor

**Consecinte**:
- nu se mai poate realiza interfatarea utilizatorului cu calculatorul

**Solutii**:
- se apeleaza la un specialist pentru a remedia problema
- in anumite cazuri se inlocuieste echipamentul defect
- pana la remedierea defectiunii se utilizeaza un alt calculator care are acces la retea

##### 2. Defectarea perifericelor de intrare : tastatura, mouse

**Cauze**:
- tehnice
- mecanice : loviri accidentale, varsarea unor lichide pe echipamente
- deteriorarea butoanelor sau a cablurilor de legatura

**Consecinte**:
- calculatorul nu mai poate fi utilizat/comandat de catre utilizator

**Solutii**:
- in majoritatea cazurilor se inlocuiesc perifericele compromise
- se inlocuiesc cablurile sau butoanele deteriorate.

##### 3. Defectarea componentelor hardware : hard-disk, placa de baza, procesor

**Cauze**:
- tehnice, supratensiune
- mecanice : loviri accidentale, interacțiunea accidentala cu lichide

**Consecinte**:
- nu se mai pot citi sau utiliza datele de pe hard-disk
- unitatea centrala nu mai funcționeaza

**Solutii**:
- se recomanda salvarea periodica a datelor de pe hard disk pe alte echipamente de  stocare a datelor
- inlocuirea componentelor defecte

##### 4. Defectarea Smartphone-ului

**Cauze**:
- hardware

**Consecinte**:
- se opreste transmisia de date

**Solutii**:
- in cazul unor defectiuni hardware se inlocuiesc echipamentele defecte
- se utilizeaza un alt smatphone

##### 5. Defectarea Placii Arduino:

**Cauze**:
- tehnice
- mecanice : loviri accidentale, varsarea unor lichide pe echipamente

**Consecinte**:
- se opreste transmisia de date

**Solutii**:
- în cazul unor defectiuni  se inlocuiesc echipamentele defecte
- se utilizeaza o alta placa

##### 6. Defectarea Senzorului de puls:

**Cauze**:
- tehnice
- mecanice: loviri accidentale, varsarea unor lichide pe echipamente

**Consecinte**:
- se opreste transmisia de date

**Solutii**:
- se utilizeaza un alt senzor de puls

### Arhitectura sistemului

![Ahitecturea sistemului](https://github.com/softsboon/heartbeat_sensor/blob/master/docs/img/arhitectura_heartbeat_sensor_small.png)

### Specificații ale cerințelor de sistem
#### Cazuri de utilizare

* Administrator
    * configureaza aplicatia folosind interfata web
    * adauga/sterge/activeaza/dezactiveaza conturile pentru utilizatori de tip Medic
    * adauga/sterge/activeaza/dezactiveaza conturi de tip Pacient
* Medic
    * adauga/sterge/activeaza/dezactiveaza conturi de tip Pacient
    * adauga/sterge/completeaza fisa pacientului
    * vizualizeaza datele primite de la sistemul de monitorizare
    * seteaza alarme pentru datele monitorizate
    * trimite recomandari pacientilor
* Pacient
    * activeaza contul in aplicatia web cu datele primite de la Medic
    * inregistreaza un dispozitiv mobil care va fi folosit pentru transmiterea datelor primite de la modulul de monitorizare
    * vizualizeaza fisa proprie
    * vizualizeaza recomandarile facute de medic
    * vizualizeaza alarmele

* Server cloud
    * trimite recomandari si alarme catre aplicatia pentru smartphone
* Aplicatia pentru smartphone
    * trimite datele primite de la modulul inteligent catre server
* Modulul inteligent
    * trimie datele colectate catre aplicatia de smatphone


### Diagrama de Cazuri de Utilizare (Use Case Diagram)

Scopul acestei diagrame este de a arata module de interactiune cu sistemul si de a evidentia functionalitatile de baza ale sistemului. 

In tabelul de mai jos sunt prezentate elementele care sunt prezente in diagrama, precum si in descrierea cazurilor de utilizare.

 Element | Descriere
 ---|---
 Actori | Sunt prezentati in diagrama sub forma de siluete stilizate si au un nume sub. Reprezinta elementele care interactioneaza direct cu sistemul.
 Cazuri de utilizare | Forme ovale cu un nume/descriere in centru. Acestea reprezinta functionalitati care vor fi implementate pentru realizarea sistemului
 Interactiuni | Linii care leaga actorii cu diferitele cazuri de utilizare. Acestea denota o anumita forma de interactiune directa intre actor si acea functionalitate specifica
 Includeri | Linii etichetate cu "Use" care conecteaza doua cazuri de utilizare si care au o sageata indreptata catre una dintre ele. Aceasta inseamna ca cel fara sageata apeleaza functionalitatea cazului de utilizare cu sageata.
 Extinderi | Linii etichetate cu "Extends" care conecteaza doua cazuri de utilizare si care au o sageata indreptata catre unul. Acestea inseamna ca cel fara sageata preia toata functionalitatea cazului de utilizare cu sageata si adauga suplimentar functionalitate.
 Limita sistemului | Aceasta este reprezentata de dreptunghiul mare care contine cazurile de utilizare. Tot ce este in interiorul dreptunghiului este functionalitate care trebuie implementata
 Descrierea cazurilor de utilizare | Acestea descriu functionalitatea si caracteristicile de baza ale cazului de utilizare
 Tip | Reprezinta un camp in descrierea cazurilor de utilizare care indica daca interactiunea cu un actor este directa (Primar) sau nu (Secundar), precum si daca este sau nu esential (Esential) pentru a avea un sistem functional
 Referinta | Un camp in descrierea cazurilor de utilizare care precizeaza care dintre cerintele initiale le indeplineste cazul de utilizare
 Cazuri de utilizare | Camp care precizeaza ce alte cazuri de utilizare trebuie sa fie executate inainte de cel descris

![Cazuri de utilizare](https://github.com/softsboon/heartbeat_sensor/blob/master/docs/img/use_cases_sm.png)

 Caz de utilizare | Login |
 ---|---
 Actori | Administrator, Medic, Pacient 
 Tip | Primar Esential
 Descriere | Initiat atunci cand un utilizator incearca o actiune care este restrictionata. Utilizatorului i se solicita sa introduca numele de utilizator si parola pentru a continua
 Include | -
 Extinde | -
 Referinta | necesar pentru 2
 Cazuri de utilizare | -

 Caz de utilizare | Logout
 ---|---
 Actori | Administrator, Medic, Pacient
 Tip | Primar, Esential
 Descriere | Utilizatorul va avea optiunea de a se deconecta. Administratorul va avea optiunea de a deconecta un utilizator daca acesta este inactiv pentru o anumita perioada de timp



...
#### Diagrame de secvența
#### Modele de stare
#### Interfețe cu alte sisteme
### Evoluția sistemului
#### Analiza swot

Puncte tari:
- personal bine pregatit
- tehnologie de ultima generatie

Puncte slabe:
- profit scazut

Oportunitati:
- evolutia tehnologiei

Amenintari:
- concurenta
- somaj din cauza COVID-19 :DDD

### Planificarea lucrărilor

Modelul de ciclu de viata ales este modelul in cascada (Waterfall). Alegerea a fost facuta bazata pe faptul ca proiectul nostru este de o complexitate redusa, iar cerintele sunt clare si nu vor fi supuse niciunor schimbari din partea clientului pe parcursul proiectarii.

Din princina faptului ca modelul este clar structura, putem realiza estimari de cost mai exacte.

#### Diagrama gantt

TBD

1. Organizare. Planificare. Intelegerea temei – durata: 3 zile; start: 23 Martie; finish: 25 Martie
2. Intocmire specificatiilor – durata: 5 zile; start: 7 Aprilie; finish: 13 Aprilie
3. Proiectare – durata: 10 zile; start: 14 Aprilie; finish: 27 Aprilie
4. Testare – durata: 9 zile; start: 28 Aprilie; finish: 8 Mai

## Anexe
### Interfața cu utilizatorul

#### Aplicatie Web

--- All Users

  * home

Pagina de prezentare cu optiune de login

* login

Pagina permite conectarea utilizatorilor.
Pagina contine doua campuri de date: "Email" si "Parola", si doua butoane "Ok" si "Cancel"

* setari

Pagina permite utilizatorilor configurarea setarilor de cont si schimbarea parolei.

--- Admin

  * vizualizare utilizatori

In aceasta pagina se va afisa lista utilizatorilor definiti in aplicatie. Lista va fi nefiltrata si va afisa toti utilizatorii.
Tabelul de prezentare va avea controale pentru a filtra inregistrarile dupa email, status, rol, etc.
Fiecare inregistrare din lista va avea butoane de actiune: editare, stergere, dezactivare

  * adaugare admin

Permite adaugarea unui nou utilizator de tip administrator. 

  * vizualizare admin

Permite vizualizarea unui utilizator de tip administrator

  * modificare admin

Modificarea unui utilizator de tip administrator: dezactivare, stergere, schimbare parola

  * adaugare medic

Permite adaugarea unui utilizator de tip medic

  * vizualizare medic

Permite vizualizarea unui utilizator de tip medic

  * modificare medic

Modificarea unui utilizator de tip medic: dezactivare, schimbare parola

--- Medic

  * vizualizare pacienti (cu filtrare)
  * adaugare pacient
  * vizualizare pacient
  * modificare pacient
  * vizualizare fisa pacient
  * modficare fisa pacient
  * vizualizare lista sesiuni de masurare (cu filtrare)
  * vizualizare date sesiune
  * stergere sesiune (probabil doar marcata ca si stearsa)
  * adaugare observatii sesiune
  * adaugare alerte pacient
  * modificare alerte (?)
  * stergere alerte (?)

--- Pacient

  * vizualizare date personale
  * modificare date personale
  * gestionare dispozitive mobile (confirmare/activare/dezactivare)
  * vizualizare fisa pacient
  * vizualizare lista de sesiuni de masurare
  * vizualizare sesiune de masurare (tiparire sesiune/export pdf?)


#### Ecrane Aplicatie Android

  * Login (username/password/server)
  * Setari (bluetooth...)
  * vizualizare date personale
  * modificare date personale (adresa/telefon...)
  * gestionare dispozitive mobile (activare/dezactivare)
  * vizualizare fisa pacient
  * vizualizare lista de sesiuni de masurare
  * vizualizare date in timp real (~= vizualizare sesiune de masurare)
  * vizualizare sesiune de masurare

### Structuri de baze de date si fișiere

### Tipărirea la imprimantă (rapoarte)
