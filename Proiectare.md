# Documentatia de proiectare

**Colectivul de elaborare:**

Programator șef: **Rădulescu** Marian

Programator adjunct: **Stăgărescu** Cosmin-Ionuț

Secretar: **Tapai George**

Echipa de dezvoltare:

1. **Szilagyi** Janos-Mark
2. **Maniu** Ionuț-Cătălin

# Scopul documentului (document purpose)

Acest document are rolul de a descrie cat mai complet solutia proiectata pentru sistemul software **SISTEM PURTABIL DE SUPRAVEGHERE A STARII DE SANATATE**. Documentul serveste drept ghid unic de construire a solutiei pentru echipa de dezvoltaare a proiectului.

# Obiective


# Continutul documentului (doc overview)

Documentul este format din patru sectiuni esentiale:
  * Modelul datelor: prezinta principalele structuri de date folosite, precum si schema bazei de date
  * Modelul architectural: prezinta sabloanele arhitecturale folosite, arhitectura sistemului si descrie componentele arhitecturii
  * Modelul interfetei cu utilizatorul: prezinta interfetele cu utilizatorul oferite de catre sistem precum si succesiunea ferestrelor acestora.
  * Elemente de testare: prezinta componentele critice si alternative de proiectare a acestora.
  
# Modelul datelor (Data design)

## Structuri de date de legatura

Pentru componenta client a aplicatiei, modului de WebUI comunica cu modulul de **Baze de date** prin intermediul API-ului expus de componenta **Server**, folosind argumente de genul identificatori de cadre medicale, de pacienti, de dispozitive, etc.

In acest fel, modulul de WebUI, poate comanda actiuni de tip CRUD (Create/Retrieve/Update/Delete) modulului de **Baze de date** trimitand diversi parametri: identificatori de cadre medicale, pacienti, dispozitive, etc. Comunicatia modulului de WebUI este asigurata de catre modulul de API al **Serverului**, acesta acceptand ca argumente (in functie de endpoint) datele necesare completate in campurile ferestrelor aplicatiei.

Pentru componenta **server**, modulul API, transforma informatiile primite in comenzi de acess la baza de date. Acesta, va efectua operatiile de interogare, folosind ca argumente datale furnizate de modulul de API. In acest fel se va obtine implementarea actiunilor de tip CRUD pentru diversele tipuri de date din sistem.

## Formatul fisierelor 

Vezi Anexa X - Descrierea apelurilor API

## Descrierea bazei de date

### Diagrama schemei bazei de date

Modelul bazei de date este format din urmatoarele tabele inter-relationate ca in figura de mai jos:
<pre>
Diagrama ERD
</pre>

### Descrierea tabelelor

Schema bazei de date cuprinde urmatoarele tabele:

* Pacienti
  * id - identificator unic generat de sistem
  * prenume
  * nume
  * adresa1
  * adresa2
  * oras
  * judet
  * codPostal
  * telefon
  * medicId
  
* Medici
  * id
  * prenume
  * nume
  * 
* ...
  
# Modelul arhitectural (Architectural design)

## Arhitectura sistemului
### Sabloane arhitecturale folosite

Solutia software a fost proiectata dupa modelul de arhitectura **client-server**. In acelasi timp, interfata cu utilizatorul se bazeaza pe sablonul **event-driven architecture**

Componenta de server ofera servicii de access si exploatare a datelor, fiind deci o platforma de procesare. In plus, componenta server inglobeaza si serverul de baze de date (database tier), asigurand astfel serviciile unei platforme de stocare.

Aplicatia client ofera utilizatorului posibilitatea de a vizualiza continutul documentelor existente, precum si la a crea documente noi, de a edita documente existente si de a solicita procesarea si stocarea informatiilor, precum si generarea de rapoarte.

### Diagrama de arhitectura

Diagrama de arhitectura descrie componentele aplicatiei si relatiile de interactiune dintre acestea.

<pre>
WebUI Client
</pre>
  * Model
  * View
  * Controller
  * Logica Business
  * Client API UI
<pre>
Android Client
</pre>
  * Model
  * View
  * Controller
  * Logica Business
  * Client API UI
  * Server Comm Arduino
  * Client API Date
  * Client notificari
<pre>
Server
</pre>
  * Server API UI
  * Server API Date
  * Logica Business
  * Procesare
  * Raportare
  * Baza de Date
  
## Descrierea componentelor

Aplicatia consta din urmatoarele module interconectate:

  * View (UI): modul responsabil cu randarea optima a interfetelor grafice ale aplicatiei. Responsabil cu prezentarea modelului intr-un format particular.
  * Model: responsabil pentru transformarea datelor. Gestioneaza datele, logica si regulile aplicatiei. Primeste date de intrare de la controller.
  * Controller: converteste datele de intrare in comenzi pentru model sau pentru view. Raspunde la datele introduse de utilizator si efectueaza interactiuni cu modelul de date. Controllerul primeste date de intrare, le valideaza (optional) si le transmite catre model.
  * Logica Business: este responsabil de coordonarea celorlalte module astfel incat rezultatele rularii lor sa reflecte logica activitatii.
  * Modulul Client API UI: responabil cu conexiunea cu componenta **Server** prin intermediul modulului **API Server UI**. Asigura comunicatia bidirectionala intre server si client.
  * Client API Date: este responsabil cu asigurarea conexiunii si comunicatiei bidirectionale intre aplicatia client si modulul **Server API Data**
  * Server comm. Arduino: asigura conectarea la dispozitivul de colectare a datelor prin intermediul comunicatiei Bluetooth. Este responsabil cu primirea si validarea datelor citite de la senzori. Raspunde de transmiterea datelor receptionate catre modulul **Client API Data**.
  * Client notificari: responsabil cu receptionarea si afisarea alertelor/notificarile transmise de componenta **Server**
  * Modulul Server API UI: asigura comunicatia bidirectionala intre server si client.
  * Modulul Server API Data: asigura comunicatia bidirectionala intre server si aplicatia client de colectare a datelor de la senzori. 
  * Modulul Baze de Date: responsabil de interactiunile cu serverul de baze de date, de realizarea conexiunilor cu acesta si de efectuare a operatiilor de tip CRUD.
  * Modulul Procesare: este responsabil cu parsarea, validarea si procesarea datelor colectate.
  * Modulul Raportare: este responsabil cu realizarea de statistici si analize a datelor stocate in baza de date.
  * Modulul Achizitie Date: responsabil cu citirea datelor de la senzori si transmiterea acestora catre aplicatia Android. Raspunde de asigurarea comunicatiei bluetooth.

## Restrictii de implementare

Modulele aplicatiei trebuie sa acopere urmatoarele restrictii de implementare:

  * Modulul de Baze de Date va fi dezvoltat pentru serverul de baze de date MongoDb 4.X
  * Modulul API UI si API Data vor fi dezvoltate pentru a suporta schimbul de date in format JSON (JavaScript Object Notation)
  * Modulele componentei de client web vor fi dezvoltate utilizand limbajul PHP versiunea 7.x
  * Modulele componentei de client Android vor fi dezvoltate utilizand limbajul Java, versiunea 8
  * Modulul de achizitie de date va fi dezvoltat in limbajul de programare C pentru Arduino.

## Interactiunea dintre componente
...

# Modelul interfetei cu utilizatorul (User Interface Design)

## Paginile aplicatiei Web
  * pagina principala: contine sigla firmei, ..., buton de login in stanga sus...
  * Pagina de Login
  * .....

## Ecranele aplicatiei Android
  ...

# Elemente de testare (Testing issued)

## Componente critice

Performanta si acuratetea modulului de procesare are o influenta decisiva asupra performantei globale a aplicatiei alaturi de modulele de API. Altfel spus, viteza de procesare a datelor si transmiterea corecta a acestora este esentiala pentru acest sistem software

## Alternative

In vederea cresterii vitezei de procesare se pot folosi biblioteci specializate pentru procesarea de semnal pentru a obtine date precise si a elimina citirile eronate.

In vederea asigurarii vitezei de comunicare, se poate utiliza metoda de scalare pe verticala, expunand mai multe servere de aplicatie in spatele unui load balancer, obtinand astfel o crestere a numarului de cereri deservite pe secunda.

