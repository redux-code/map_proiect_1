# Note de lucru

## Unde am ajuns
- Repo-ul e pus la punct, CI-ul ruleaza testele si publica imaginea in GHCR.
- Validarea campurilor e gata (nume, email, telefon, categorie), cu teste.
- Clasele Contact si ContactBook sunt gata, cu teste.
- Toate rutele sunt gata: POST/GET /contacts, GET/DELETE /contacts/{id}, /stats, fiecare cu teste.
- Release v0.1 facut.
- Urmeaza lucrarea (docs/lucrare.docx).

## Decizii
- Validatorii intorc std::optional<std::string> in loc de bool. Asa am direct mesajul de eroare pentru raspunsul 400.
- La nume numar caractere, nu octeti. Un nume cu diacritice are mai multi octeti decat litere si ar fi fost respins degeaba.
- Logica e in headere separate de main.cpp, ca sa o pot testa fara server.
- Rutele trec printr-un strat (contact_api.hpp) care intoarce cod HTTP + JSON, ca sa le pot testa fara server.
- Contact nu are setteri, pentru ca un contact nu se editeaza dupa creare. Nici nu valideaza, doar tine datele.
- Emailul se pastreaza cum a fost scris. Pentru comparatie folosesc o copie cu litere mici.
- In ContactBook, verificarea emailului si adaugarea sunt sub acelasi lock, altfel doua cereri simultane cu acelasi email ar trece amandoua.
- Find intoarce o copie, nu o referinta in vector.
- Un contact respins nu consuma un id, iar id-urile sterse nu se refolosesc.
- Lista e sortata dupa nume, la egalitate dupa id.
- La GET /contacts un parametru lipsa inseamna fara filtru (has_param deosebeste "lipsa" de "gol").

## De lamurit
- Cautarea dupa q ignora majusculele doar la litere fara diacritice.
- La /stats, by_category are doar categoriile folosite. De vazut daca trebuie toate patru, cu 0.
- O categorie invalida la GET /contacts intoarce lista goala, nu 400.

## Probleme
- Prima rulare de CI a picat: fisierul de teste ajunsese in tests/tests/ si CMake nu il gasea. L-am mutat in tests/ (eb5486e).
- contacts.hpp a ajuns gol intr-un commit fara sa observ. CI-ul a picat abia cand testele pentru ContactBook l-au inclus (03fd9f2). L-am restaurat (8cfdd75).
- Error handler-ul din sablon suprascria mesajul la orice 404 (si la "contact does not exist"). L-am limitat la raspunsurile fara corp.
- Din 19 octombrie CI-ul a inceput sa pice la toate commit-urile: runnerul ubuntu-latest a trecut pe Ubuntu 26, cu CMake 4, care nu mai accepta cmake_minimum_required sub 3.5 (doctest declara 3.0). Am setat CMAKE_POLICY_VERSION_MINIMUM la 3.5 (31c5e3f).
- Fisierul de teste a ajuns din nou intr-un folder tests/tests/ (2066cc1). L-am sters (01f2557).