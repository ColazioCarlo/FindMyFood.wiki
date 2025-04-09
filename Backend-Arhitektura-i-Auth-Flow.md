Ova wiki stranica služi kako bi dokumentirala implementaciju backenda i svega što dolazi s njim.

## Stack
- Backend: Python (Flask)
- Databaza: MySQL
- Autentifikacija: JWT (PyJWT)

## Login sustav s JWT Autentifikacijom
Implementirani (trenutno):
- `/login` - POST metoda koja vraća token korisnika koji se prijavljuje
- `/protected` - GET metoda koja korisnika autentificira putem tokena (dobivenog s prošle metode) i vraća 'Hello world `<username>`' poruku

