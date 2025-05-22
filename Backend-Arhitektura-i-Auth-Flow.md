Ova wiki stranica služi kako bi dokumentirala implementaciju backenda i svega što dolazi s njim.

## Stack
- Backend: Python (Flask)
- Databaza: MariaDB
- Autentifikacija: JWT (PyJWT)
- Povezivanje s bazom: SQLAlchemy
- Hashanje lozinki: Werkzeug (werkzeug.security)

## Login sustav s JWT Autentifikacijom

API koristi par access i refresh tokena za autentifikaciju korisnika implementiranu kroz sljedeće funkcije: 

- `/login` - POST metoda za prijavu korisnika. Potrebno je poslati korisničko ime i lozinku u JSON formatu, a nakon uspješne prijave metoda vraća par access i refresh tokena koji se kasnije koriste za autentifikaciju u ostalim metodama API-ja: \
\
Ulaz:

        {"username": "korisnik", "password": "zaporka"}
    Izlaz:

        {
            "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMSwiZXhwIjoxNzQ3ODU4ODE3fQ.S-ePnvQipjUks3sLWiu_5l8G6koWxznb7KmNmvSNW2E",
            "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMSwiZXhwIjoxNzQ4NDYxODE3fQ.38HtVa_dCBBtgbmp0mVwcQDIF4j_hgQiHy4r_l7HEDM"
        }

- `/refresh` - POST metoda za ponovnu autentifikaciju nakon isteka access tokena. Potrebno je poslati refresh token, a ukoliko je on valjan funkcija generira novi par access i refresh tokena: \
\
Ulaz:

        {"refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMSwiZXhwIjoxNzQ4NDYxODE3fQ.38HtVa_dCBBtgbmp0mVwcQDIF4j_hgQiHy4r_l7HEDM"}
    Izlaz:

        {
            "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMSwiZXhwIjoxNzQ3OTUzNzY0fQ.wtMj7WqD357g1PvSzL8y3WQIEC7ACEPaZKAytAsEsqQ",
            "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMSwiZXhwIjoxNzQ4NTU2NzY0fQ.m7dSxLpWe6lZ-1k0Vd45AwxFkEcS89zMcMnnsRz_9A8"
        }

- `/register` - POST metoda za registraciju novog korisnika. Kao i za `/login` metodu, potrebno je poslati korisničko ime i lozinku u JSON formatu. Ukoliko korisnik sa zadanim korisničkim imenom već ne postoji, stvara se hash njegove lozinke te se njegovi korisnički podaci zapisuju u bazu. Nakon registracije potrebno je uz pomoć `/login` metode generirati access i refresh tokene za pristup ostalim metodama API-ja:\
\
Ulaz:

        {"username": "korisnik", "password": "zaporka"}
     Izlaz:

        {"message": "User registered successfully"}

- `/registerposlovni` - POST metoda za registraciju novog *poslovnog* korisnika. \
\
Ulaz:

        {
            "username": "mcchevap",
            "password": "chevap1234",
            "name": "Mc Chevap",
            "email": "kukuljanovo@mc-chevap.hr",
            "phone": "051 761-378",
            "address": "Kukuljanovo 317, 51227 Kukuljanovo",
            "parking": "15",
            "opis": "Najbolji ćevapi u Primorsko-goranskoj županiji"
        }
     Izlaz:

        {"message": "User registered successfully"}

- `/protected` - Privremena GET metoda koja korisniku autentificiranom uz pomoć tokena vraća jednostavnu poruku: 

        Hello world <username>

