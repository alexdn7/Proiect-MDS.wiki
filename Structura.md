# Diagrame 

## Diagrama bazei de date

![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/60844292-7c89-4bb1-92d0-6d8f836fb02b)


În cadrul diagramei sunt prezente 4 tabele, dintre care unul de legătură (Projects_Users). Cel de legătură contribuie la relația de M - M dintre Project și User (un utilizator poate fi pe mai multe proiecte, iar un proiect poate avea mai mulți membri). Mai departe, relațiile sunt doar de 1 - M. 

* Pentru un utilizator reținem datele de bază și data înregistrării.
* Pentru un proiect reținem titlul, descrierea și cine îi este manager. Mai departe sunt adăugați și membrii acestuia prin intermediul tabelului asociativ.
* Pentru un ticket reținem titlu, descriere, prioritatea (enum: [LOW, HIGH, MEDIUM]),  cine l-a creat, când, cărui proiect îi aparține și cui îi este asignat. De asemenea, reținem și statusul acestuia (enum: [CREATED, IN_PROGRESS, SOLVED]), data ultimei modificări și cine a realizat-o.


# Teste automate

Pentru testarea metodelor din controller am scris teste folosind Jest și SuperTest.

 
![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/d7a4e48c-07a1-42df-8376-b5406d83390f)


După cum se poate observa și în imagine, am oferit testelor denumiri destul de clare și concrete, pentru a se înțelege ce se dorește să fie testat, cum și ce trebuie să primesc. 
În cadrul aplicației majoritatea rutelor (excepție cele de login și register), necesită autentificare. Pentru a putea testa toate situațiile (nu doar cele în care nu sunt conectat și primesc unauthorized), a fost nevoie să simulez o autentificare și apoi să folosesc acel token în cadrul testelor. Pentru a fi sigur că există acest user, l-am creat special și diferit de ceilalți existenți și am reținut datele de test în .env.

![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/d1011e71-345f-4186-bdec-b5b0bed814db)

![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/ba66000c-50ba-42ab-a174-c3962ddd3d1f)


Se poate observa cum la acest test, la cerere am adăugat și tokenul de access.

# Code standards & refactoring

## Code standards

Fiind o aplicație web, am respectat pe cât de mult posibil practicile din domeniu. Astfel, aceasta este împărțită în baza de date, partea de backend și cea de frontend. Pentru denumirea componentelor am folosit Pascal Case(fiecare cuvânt cu literă mare), iar pentru metode, funcții și variabile am folosit camel Case (primul cuvânt cu literă mică, celelalte cu literă mare.

### Exemple:

![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/c7b9ce9e-81b9-49e5-869e-17789710ec51)
 - Denumirea controllerului care este responsabil de acțiunile asupra utilizatorilor. După cum se poate vedea, denumirea acestuia constă în numele entității + sufixul "Controller". Am folosit această convenție atât în cadrul controllerelor, cât și în celelalte cazuri de grupări.


![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/67ce3385-4f9a-4517-8f4a-97b92ae62728)
- Metodă din cadrul TicketController care se ocupă de întoarcerea informațiilor despre un ticket. După cum se poate vedea, am respectat standardul de a începe cu tipul operației (create / get / update / delete) + denumirea entității + sufixul.





## Refactoring

Pentru partea de refactoring vreau să prezint următoarea situație din cadrul **RegisterComponent** unde, prin stilizarea fiecărui Input, s-a ajuns la prezența unui cod duplicat. 

![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/70624733-9cee-46b7-b84f-ffabdd5dd5de)
 
- Doar în poză se pot observa cu ușurință 2 elemente de tip Input care au aceleași proprietăți pentru width, borderRadius și height. Putem scăpa de acest cod duplicat prin creerea unei constante care să conțină aceste detalii și aplicarea ei în cadrul elementului.

### Rezolvare: 


![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/33313f39-8656-4d01-afce-0e22d1bf07c2)

![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/de461dba-d941-42c9-9b4f-11657dc7afee)


Prin această refactorizare a fost redus codul duplicat (nu doar pentru aceste 2 elemente!) și s-a asigurat o mai bună gestionare a codului. Astfel, dacă cineva dorește să modifice stilul acestora, este suficient să-l modifice în cadrul constantei, fără să stea să mai stilizeze fiecare element în parte.




# Comentarii cod

Pe parcursul dezvoltării am lăsat comentarii în cod. După cum se vede și în imagine, am explicat în cadrul comentariului de ce este necesară respectiva verificare:

![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/9f514320-5fdb-4e36-b89a-407c82889897)




# Folosirea unui tool de AI care ajuta in timpul dezvoltarii software


## 1. Generare continut folosind chatGPT

Am ales să-l folosesc pe ChatGPT. În primă fază, i-am cerut să-mi ofere exemple pentru utilizatori, proiecte și tickete. În poza de mai jos se regăsesc atât cererea mea cât și o parte din răspunsul lui.


![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/618358f4-764f-4db8-bd6c-2b09daae24e4)


Deoarece răspunsul de care aveam nevoie a fost unul prea lung, chatgpt s-a oprit după ce mi-a generat numele utilizatorilor, al proiectelor și a menționat pentru fiecare proiect care-i sunt membrii. Pentru a primi și exemple de tickete, i-am cerut asta explicit (poza de mai jos).


![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/bfb4f020-f522-4030-8973-7e736729d10d)


## 2. Rezolvare de bug folosind ChatGPT

Ca în orice aplicație, pe parcursul dezvoltării apar buguri. În cadrul acesteia au apărut probleme pe partea de autentificare, deoarece stările nu sunt actualizate automat la conectare / înregistrare și pagina de start nu era cea dorită. (detalii aici: https://github.com/users/alexdn7/projects/1?pane=issue&itemId=65715640)

Pentru rezolvare i-am cerut ajutorul lui ChatGPT, care a venit cu un răspuns chiar bun și care m-a ajutat să rezolv problema. (Mai jos o parte din răspunsul lui)



![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/e0332b92-20c4-49eb-af38-4a3fe75f4bd8)




