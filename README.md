# FuneralSuite

**FuneralSuite** to kompleksowy system wspierający obsługę zakładu pogrzebowego — od przyjęcia zlecenia, przez organizację ceremonii, po generowanie dokumentów i zarządzanie zasobami.  
Aplikacja integruje wszystkie procesy biurowe w jednym miejscu, automatyzując codzienne zadania i usprawniając komunikację zespołu.

---

## Cel projektu

- Centralizacja procesów organizacji pogrzebów w jednym, intuicyjnym systemie online.  
- Przyspieszenie i automatyzacja pracy biura obsługi klienta.  
- Generowanie i edycja dokumentów (nekrologi, tabliczki, szarfy, faktury, XML).  
- Zarządzanie zasobami: personelem, flotą, usługami i wyposażeniem.  
- Zapewnienie bezpiecznego dostępu i ról użytkowników dla członków zespołu.

---

## Opis działania

System umożliwia tworzenie i obsługę zleceń pogrzebowych, przypisywanie usług, zasobów i kosztów, a także generowanie dokumentów w formacie PDF.  
Z poziomu panelu administracyjnego można zarządzać klientami, zmarłymi, kalendarzem ceremonii, flotą, personelem i integracjami z zewnętrznymi systemami.

---

## Główne moduły

### Zarządzanie zleceniami
- Lista aktywnych zleceń z podglądem danych zmarłego i klienta.  
- Widok szczegółowy podzielony na sekcje: **Informacje**, **Usługi**, **Wyposażenie**, **Dokumenty**, **Faktura**.  
- Integracja z zewnętrznym generatorem druków nekrodruk.pl.

### Generator dokumentów
- Możliwość tworzenia i modyfikacji własnych wzorów dokumentów.
- Generowanie wcześniej zdefiniowanych dokumentów z automatycznym wstawianiem danych.

### Zarządzanie zasobami
- Moduły pracowników, pojazdów, usług i produktów.  
- Kalendarz wydarzeń do planowania ceremonii i pracy zakładu.  
- Monitorowanie dostępności zasobów w czasie rzeczywistym.

### Automatyzacje i integracje
- API oparte na **Express.js** z obsługą sesji i autoryzacji JWT.  
- Wysyłka powiadomień e-mail (rejestracja) za pomocą **Nodemailer**.  
- Szyfrowana komunikacja HTTPS i kontrola dostępu przez role użytkowników.

---

## Technologie

| Warstwa | Technologie |
|----------|--------------|
| **Frontend** | React 19, Vite, React Router, Ant Design, TanStack Query, pdf-lib, html2pdf.js, Google OAuth |
| **Backend** | Node.js, Express, Helmet, Body Parser, Express Session, MySQL, HTTPS, Nodemailer |
| **Baza danych** | MySQL |



---
