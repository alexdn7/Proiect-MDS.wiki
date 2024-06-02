# Despre

Acest proiect constă în varianta simplificată a unui sistem de tickete, concentrat pe partea de raportare probleme (buguri).



## Diagrame


### Diagrama bazei de date (ERD)

![image](https://github.com/alexdn7/Proiect-MDS/assets/51855097/60844292-7c89-4bb1-92d0-6d8f836fb02b)


În cadrul diagramei sunt prezente 4 tabele, dintre care unul de legătură (Projects_Users). Cel de legătură contribuie la relația de M - M dintre Project și User (un utilizator poate fi pe mai multe proiecte, iar un proiect poate avea mai mulți membri). Mai departe, relațiile sunt doar de 1 - M. 

* Pentru un utilizator reținem datele de bază și data înregistrării.
* Pentru un proiect reținem titlul, descrierea și cine îi este manager. Mai departe sunt adăugați și membrii acestuia prin intermediul tabelului asociativ.
* Pentru un ticket reținem titlu, descriere, prioritatea (enum: [LOW, HIGH, MEDIUM]),  cine l-a creat, când, cărui proiect îi aparține și cui îi este asignat. De asemenea, reținem și statusul acestuia (enum: [CREATED, IN_PROGRESS, SOLVED]), data ultimei modificări și cine a realizat-o.




