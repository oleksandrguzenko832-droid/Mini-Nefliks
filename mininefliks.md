# Dokumentacja Projektu: Mininefliks

## 1. Nazwa projektu i cel
**Mininefliks** – Skalowalna platforma VOD (Video on Demand). Celem jest dostarczenie płynnego strumieniowania wideo z personalizowanym interfejsem użytkownika.

---

## 2. Architektura projektu
System oparty na mikrousługach (Microservices):
* **Auth Service:** Obsługa JWT, rejestracja i logowanie.
* **Catalog Service:** Zarządzanie bazą filmów i metadanymi.
* **Streaming Service:** Serwowanie treści (HLS/DASH) przez CDN.
* **User Activity Service:** Logowanie historii i polubień.

---

## 3. Stack technologiczny
* **Frontend:** React.js / Next.js, Tailwind CSS.
* **Backend:** Node.js (NestJS) / Java (Spring Boot).
* **Bazy danych:** PostgreSQL (użytkownicy), MongoDB (filmy), Redis (cache).
* **Infrastruktura:** Docker, AWS S3, CloudFront.

---

## 4. Funkcjonalności dla klienta
* **Multi-profile:** Obsługa wielu profili na jednym koncie.
* **Adaptive Bitrate:** Automatyczna zmiana jakości wideo (4K/1080p/720p).
* **Kontynuuj oglądanie:** Zapisywanie postępu wideo ($t_{stop}$).
* **Moja lista:** Personalizowane zakładki.

---

## 5. Logika Biznesowa
* **Subskrypcje:** System płatności (Stripe) i weryfikacja ważności konta.
* **Limit sesji:** Kontrola liczby aktywnych strumieni na jedno konto.
* **Geoblocking:** Restrykcje regionalne na podstawie adresu IP.

---

## 6. System rekomendacji
* **Collaborative Filtering:** Sugestie na podstawie zachowań podobnych użytkowników.
* **Content-based:** Dopasowanie gatunków i tagów do historii oglądania.
* **Cold Start:** Wyświetlanie globalnych trendów (Top 10) dla nowych kont.

---

## 7. Licznik Wyświetleń
* **Mechanizm:** Zaliczenie wyświetlenia po 30 sekundach ciągłego odtwarzania.
* **Implementacja:** Asynchroniczne zdarzenia (Event-driven) przesyłane do bazy analitycznej, aby uniknąć lagów w odtwarzaczu.

---

## 8. Wyszukiwanie "Live"
* **Silnik:** Elasticsearch / Algolia dla błyskawicznego indeksowania.
* **Debouncing:** Zapytania wysyłane po 300ms od ostatniego kliknięcia klawisza.
* **Instant UI:** Wyświetlanie wyników w locie wraz z miniaturami.