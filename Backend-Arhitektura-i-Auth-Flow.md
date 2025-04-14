Ova wiki stranica služi kako bi dokumentirala implementaciju backenda i svega što dolazi s njim.

## Stack
- Backend: Python (Flask)
- Databaza: MariaDB
- Autentifikacija: JWT (PyJWT)
- Povezivanje s bazom: SQLAlchemy
- Hashanje lozinki: Werkzeug (werkzeug.security)

## Login sustav s JWT Autentifikacijom

API nudi sljedeće funkcije za registraciju i autentifikaciju korisnika:

- `/login` - POST metoda za prijavu korisnika. Potrebno je poslati korisničko ime i lozinku u JSON formatu, a nakon uspješne prijave metoda vraća JWT token koji se kasnije koristi za autentifikaciju u ostalim metodama API-ja:  
`{"username": "korisnik", "password": "zaporka"}`

- `/register` - POST metoda za registraciju novog korisnika. Kao i za `/login` metodu, potrebno je poslati korisničko ime i lozinku u JSON formatu. Ukoliko korisnik sa zadanim korisničkim imenom već ne postoji, stvara se hash njegove lozinke te se njegovi korisnički podaci zapisuju u bazu. Nakon registracije potrebno je uz pomoć `/login` metode generirati JWT pristupni token za pristup ostalim metodama API-ja:  
`{"username": "korisnik", "password": "zaporka"}`

- `/protected` - Privremena GET metoda koja korisniku autentificiranom uz pomoć tokena vraća jednostavnu poruku:  
`Hello world <username>`

