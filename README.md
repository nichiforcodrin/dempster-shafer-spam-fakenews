# dempster-shafer-spam-fakenews
Vrem să implementăm regula de combinare Dempster-Shafer și să o folosim în două aplicații mici, în Python.

## Aplicațiile

### 1. Filtru de spam pentru email

Un email ar fi analizat din doua direcții: cuvintele din text și linkurile din mesaj. Sursele ar putea spune spam, legitim sau nesigur. După combinare, emailul ar primi un verdict, iar dacă sursele se contrazic prea tare, ar fi marcat ca incert în loc să fie ghicit.

### 2. Detectarea știrilor false

Pentru o știre am vrea să luăm în calcul credibilitatea site-ului care a publicat-o, tonul titlului (majuscule, exagerări, senzațional) și dacă aceeași informație apare și pe alte surse cunoscute. Fiecare dintre aceste trei surse ar spune dacă știrea pare reală, falsă sau greu de stabilit, iar părerile ar fi combinate. Rezultatul ar fi un verdict cu gradul de încredere și cu cât rămâne nesigur.