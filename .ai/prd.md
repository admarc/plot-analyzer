# Dokument wymagań produktu (PRD) - Moj skrawek

## 1. Przegląd produktu

Nazwa produktu: Moj skrawek

Wersja dokumentu: 1.0 MVP

Data utworzenia: 13 października 2025

Moj skrawek to aplikacja webowa wykorzystująca sztuczną inteligencję do automatycznej analizy i oceny działek budowlanych. Produkt adresuje problem czasochłonnego i skomplikowanego procesu poszukiwania informacji o działkach, szczególnie dla osób kupujących pierwszą lub kolejną działkę pod budowę domu jednorodzinnego.

Aplikacja automatycznie pozyskuje dane z wielu źródeł publicznych (geoportal, rejestry gruntów, lokalne plany zagospodarowania przestrzennego, dane turystyczne), analizuje je przy pomocy AI i przedstawia użytkownikowi kompleksową ocenę działki dostosowaną do jego indywidualnych preferencji.

Zasięg geograficzny MVP: województwo pomorskie

Model monetyzacji MVP: całkowicie darmowy

Platforma: aplikacja webowa (responsywna), bez aplikacji mobilnych w MVP

Główna wartość dla użytkownika: oszczędność czasu i uproszczenie procesu analizy działek poprzez automatyczne pozyskiwanie i agregację informacji z wielu źródeł oraz spersonalizowaną ocenę zgodności z preferencjami użytkownika.

## 2. Problem użytkownika

Grupa docelowa: Osoby kupujące pierwszą lub kolejną działkę pod budowę domu jednorodzinnego, które nie są zawodowymi deweloperami.

Główne problemy:

2.1. Rozproszenie informacji
Informacje o działkach budowlanych są rozproszone w wielu źródłach: geoportalu, rejestrach gruntów, planach zagospodarowania przestrzennego, bazach danych o mediach, mapach turystycznych. Dostęp do każdego źródła wymaga odrębnego procesu wyszukiwania i zrozumienia specyficznej terminologii.

2.2. Czasochłonność procesu
Kompleksowa analiza jednej działki wymaga nawigacji po wielu portalach administracyjnych, przeglądania dokumentów planistycznych, sprawdzania odległości do kluczowych punktów i weryfikacji dostępności mediów. Proces ten może zająć kilka godzin lub dni dla pojedynczej działki.

2.3. Bariera wiedzy specjalistycznej
Niedoświadczeni użytkownicy nie wiedzą, jakie informacje są kluczowe przy ocenie działki, jak interpretować dane z MPZP, jak ocenić dostępność mediów czy jakie parametry są optymalne dla budowy domu jednorodzinnego.

2.4. Trudność w porównywaniu opcji
Przy analizie wielu potencjalnych działek trudno jest systematycznie porównać je względem spójnych kryteriów, szczególnie gdy każda działka ma inne kombinacje zalet i wad.

2.5. Ryzyko pominięcia istotnych informacji
Bez systematycznego podejścia łatwo pominąć kluczowe aspekty, takie jak ograniczenia w MPZP, brak dostępu do konkretnego medium czy niekorzystne otoczenie.

Obecne rozwiązania i ich ograniczenia:
- Samodzielne wyszukiwanie w geoportalach: wymaga wiedzy technicznej i dużo czasu
- Konsultacje z pośrednikami: kosztowne, nie zawsze obiektywne
- Porady na forumach internetowych: niespójne, nieustrukturyzowane, zależne od przypadkowych opinii

Moj skrawek rozwiązuje te problemy poprzez automatyczne pozyskiwanie danych ze wszystkich kluczowych źródeł, ich analizę przez AI oraz przedstawienie wyników w zrozumiały sposób z oceną dostosowaną do indywidualnych preferencji użytkownika.

## 3. Wymagania funkcjonalne

3.1. System uwierzytelniania i autoryzacji

3.1.1. Rejestracja użytkownika
- Aplikacja umożliwia utworzenie konta przy użyciu adresu email i hasła
- System waliduje poprawność formatu email
- System wymaga minimalnej długości i złożoności hasła
- Po rejestracji użytkownik otrzymuje dostęp do pełnej funkcjonalności aplikacji

3.1.2. Logowanie użytkownika
- Użytkownik loguje się przy użyciu email i hasła
- System obsługuje błędne logowanie z odpowiednimi komunikatami
- Dostęp do aplikacji wymaga zalogowania (brak funkcji dla użytkowników anonimowych)

3.2. Zarządzanie preferencjami użytkownika

3.2.1. Kategorie preferencji
System umożliwia ustawienie preferencji w następujących kategoriach:
- Wielkość miejscowości (liczba mieszkańców)
- Typ gruntu
- Dostęp do mediów (osobno: woda, prąd, gaz, kanalizacja)
- Powierzchnia działki
- Otoczenie (osobno: las, jezioro, morze, góry)

3.2.2. Format preferencji
Dla każdej kategorii użytkownik wybiera jedną z opcji:
- Tak (preferuję)
- Nie (nie preferuję)
- Nie ma znaczenia (neutralne)

3.2.3. Parametry liczbowe
Dla parametrów liczbowych (powierzchnia działki, wielkość miejscowości) użytkownik określa preferowany zakres wartości poprzez:
- Wartość minimalna
- Wartość maksymalna
Przykład: powierzchnia 800-1200 m²

3.2.4. Dostępność formularza preferencji
- Preferencje można edytować w dowolnym momencie przez dedykowany formularz dostępny z głównego menu
- Zmiany preferencji są zapisywane natychmiast
- Brak mechanizmu snapshotu: preferencje nie są archiwizowane w momencie analizy

3.2.5. Opcjonalność preferencji
- Użytkownik może wykonać analizę działki bez ustawienia preferencji
- W przypadku braku preferencji system wyświetla surowe dane bez ocen kategorycznych lub używa neutralnych domyślnych preferencji
- System zachęca do ustawienia preferencji poprzez wyraźny banner: "Ustaw swoje preferencje, aby otrzymać spersonalizowaną ocenę działki"

3.3. Wyszukiwanie i analiza działek

3.3.1. Formularz wyszukiwania
Użytkownik wprowadza dane identyfikujące działkę:
- Numer działki ewidencyjnej (wymagane)
- Obręb (wymagane)
- Miasto/miejscowość (wymagane)
- Adres (opcjonalne, jako pomoc w identyfikacji)

3.3.2. Walidacja inputu
- System waliduje poprawność wprowadzonych danych
- W przypadku błędnych danych wyświetla komunikat: "Adres nieprawidłowy" lub inny szczegółowy komunikat (np. "Nie znaleziono działki o numerze XYZ w obrębie ABC")
- Rozważenie autouzupełniania dla nazw obrębów i miast na podstawie danych z województwa pomorskiego

3.3.3. Proces analizy
System automatycznie:
1. Pobiera dane z następujących źródeł dla województwa pomorskiego:
   - Geoportal (dane geodezyjne)
   - Rejestry gruntów (status prawny, typ gruntu)
   - Lokalne plany zagospodarowania przestrzennego (MPZP)
   - Źródła danych o warunkach zabudowy
   - Źródła danych o dostępności mediów
   - Dane turystyczne i usługowe (w promieniu do 5 km od działki)

2. Analizuje i agreguje dane przy użyciu AI

3. Generuje ocenę dla każdej kategorii (jeśli użytkownik ma ustawione preferencje)

3.3.4. Kategorie analizowanych informacji
System pozyskuje i przedstawia informacje w następujących kategoriach:
- Podstawowe dane geodezyjne (powierzchnia, kształt, topografia)
- Status prawny działki (własność, obciążenia, księga wieczysta)
- Typ gruntu (kategoria, klasyfikacja)
- Dostęp do mediów:
  - Woda: dostępna / niedostępna / brak informacji + odległość do sieci
  - Prąd: dostępna / niedostępna / brak informacji + odległość do sieci
  - Gaz: dostępny / niedostępny / brak informacji + odległość do sieci
  - Kanalizacja: dostępna / niedostępna / brak informacji + odległość do sieci
  - Uwaga: bez kosztów przyłącza w MVP
- Plan zagospodarowania przestrzennego (MPZP):
  - Przeznaczenie terenu
  - Ograniczenia zabudowy
  - Warunki zabudowy
- Analiza otoczenia:
  - Odległość do lasu
  - Odległość do jeziora
  - Odległość do morza
  - Odległość do gór
- Dostępność komunikacyjna (drogi dojazdowe, transport publiczny)
- Usługi i atrakcje w pobliżu (maksymalnie 5 km od działki)

3.3.5. Usługi i atrakcje w pobliżu
System wyszukuje i przedstawia następujące kategorie w promieniu do 5 km:
- Sklepy spożywcze
- Apteki
- Szkoły podstawowe
- Przedszkola
- Przychodnie zdrowia
- Transport publiczny (przystanki)
- Stacje benzynowe
- Bankomaty
- Inne istotne punkty (boiska, muzea, itp.)

Format prezentacji: "3 sklepy w promieniu 2 km, boisko piłkarskie i muzeum w promieniu 5 km"
Zalecane grupowanie: "Sklepy spożywcze: 5 w promieniu 5 km (najbliższy: 1.2 km)"

3.3.6. Obsługa braku danych
System przewiduje trzy stany dla każdej kategorii danych:
- "Dane dostępne" - wyświetla informacje
- "Informacja niedostępna" - brak danych w źródle
- "Nie udało się pobrać danych, spróbuj ponownie później" - błąd w komunikacji z API

Brak części danych nie blokuje całej analizy - system przedstawia dostępne informacje i wyraźnie oznacza brakujące.

3.3.7. Czas generowania
- Proces może trwać dłużej (pobieranie z wielu źródeł)
- System wyświetla wieloetapowy progress bar pokazujący kolejne kroki:
  - "Pobieranie danych z geoportalu..."
  - "Analiza MPZP..."
  - "Wyszukiwanie atrakcji..."
  - "Generowanie oceny..."

3.3.8. Brak cache
W MVP wszystkie dane są pobierane na żywo przy każdej analizie (brak przechowywania/cache danych z zewnętrznych źródeł).

3.4. System oceny

3.4.1. Typ oceny
System generuje oceny kategoryczne dla każdego aspektu:
- Świetna
- Dobra
- Słaba

3.4.2. Prezentacja wyniku
Wynik obejmuje:
- Główna ocena zagregowana (widoczna od razu)
- Rozwinięty breakdown pokazujący oceny cząstkowe dla każdego kryterium
- Krótki opis uzasadniający każdą ocenę
- Dane szczegółowe dla każdej kategorii

3.4.3. Logika oceny dla odległości
Przykład dla lasu (podobna logika dla jeziora, morza, gór):
- Odległość ≤ 2 km = świetna
- Odległość 2-5 km = dobra/średnia
- Odległość > 10 km = słaba

System uwzględnia preferencję użytkownika:
- Jeśli użytkownik wybrał "Tak" dla lasu: krótka odległość = świetna
- Jeśli użytkownik wybrał "Nie" dla lasu: długa odległość = świetna
- Jeśli "Nie ma znaczenia": ocena neutralna lub brak oceny

3.4.4. Logika oceny dla parametrów liczbowych
Przykład dla powierzchni działki z preferowanym zakresem 800-1200 m²:
- Wartość w zakresie (np. 1000 m²) = świetna
- Wartość do 50% poza zakresem (np. 600 m² lub 1800 m²) = dobra
- Wartość powyżej 50% poza zakresem (np. 300 m² lub 2400 m²) = słaba

3.4.5. Analiza bez preferencji
Jeśli użytkownik nie ustawił preferencji:
- System wyświetla surowe dane bez ocen kategorycznych, LUB
- System używa neutralnych domyślnych preferencji
- Wyraźny banner zachęca do ustawienia preferencji dla spersonalizowanej oceny

3.5. Prezentacja wyników

3.5.1. Format wyników
- Wyłącznie widok webowy (responsywny)
- Brak eksportu do PDF w MVP
- Brak wizualizacji map/zdjęć satelitarnych w MVP
- Wyniki zapisywane w bazie danych

3.5.2. Struktura widoku wyniku
Widok dwupoziomowy:
1. Główna ocena zagregowana (widoczna od razu)
2. Rozwinięty breakdown:
   - Ocena dla każdego kryterium (świetna/dobra/słaba)
   - Uzasadnienie oceny (krótki opis)
   - Dane szczegółowe (wartości, odległości)

3.5.3. Oznaczenia czasowe
Przy zapisanych działkach wyświetlana jest:
- Data analizy
- Informacja: "Przeanalizowano z Twoimi preferencjami z [data]"
(Ważne ze względu na brak snapshotu preferencji)

3.6. Zarządzanie zapisanymi działkami

3.6.1. Zapisywanie działki
- Użytkownik może zapisać wynik analizy działki
- Zapisana działka pojawia się na dashboardzie
- System przechowuje:
  - Dane identyfikujące działkę
  - Kompletne wyniki analizy
  - Datę i godzinę analizy
  - ID użytkownika

3.6.2. Usuwanie działki
- Użytkownik może usunąć zapisaną działkę
- Usunięcie jest nieodwracalne (potwierdzenie przed usunięciem)

3.6.3. Ograniczenia w MVP
W MVP NIE MA następujących funkcji:
- Edycja notatek do działki
- Porównywanie działek obok siebie
- Tagowanie lub kategoryzowanie
- Sortowanie lub filtrowanie zapisanych działek
- Udostępnianie działki innym użytkownikom

3.7. Interfejs użytkownika

3.7.1. Układ główny (dashboard)
- Formularz wyszukiwania na górze strony (wyróżniony CTA)
- Lista ostatnio analizowanych działek poniżej
- Szybki dostęp do zapisanych działek
- Link do formularza preferencji (w menu)

3.7.2. Onboarding dla nowych użytkowników
- Prosty onboarding kierujący do ustawienia preferencji
- Możliwość pominięcia i przejścia bezpośrednio do analizy
- Wyraźna sugestia: "Ustaw swoje preferencje dla spersonalizowanej oceny"

3.7.3. Obsługa błędów
System wyświetla przyjazne komunikaty błędów:
- "Adres nieprawidłowy"
- "Nie znaleziono działki o numerze XYZ w obrębie ABC"
- "Informacja niedostępna" (dla brakujących danych)
- "Nie udało się pobrać danych, spróbuj ponownie później"

3.8. Wymagania niefunkcjonalne

3.8.1. Wydajność
- Czas analizy: możliwie krótki, z wyraźną informacją o postępie
- Responsywność interfejsu: płynne działanie na urządzeniach mobilnych i desktopowych

3.8.2. Bezpieczeństwo
- Bezpieczne przechowywanie haseł (hashing)
- Sesje użytkownika z odpowiednim timeout
- Walidacja wszystkich inputów po stronie serwera

3.8.3. Zgodność prawna
- Polityka prywatności i RODO (do opracowania)
- Zgody użytkownika na przetwarzanie danych
- Prawo do usunięcia danych osobowych
- Disclaimer o konieczności weryfikacji danych przed zakupem

## 4. Granice produktu

4.1. Ograniczenia geograficzne

4.1.1. Zasięg MVP
- Tylko województwo pomorskie
- Dane i integracje dostosowane wyłącznie do tego regionu

4.1.2. Plan skalowania
- Architektura przewiduje łatwą rozbudowę o kolejne województwa
- Rozbudowa geograficzna po walidacji MVP w województwie pomorskim

4.2. Ograniczenia funkcjonalne

4.2.1. Brak w MVP
- Współdzielenie informacji z innymi użytkownikami
- Wyszukiwanie działek na sprzedaż (aplikacja analizuje podane działki, nie wyszukuje ofert)
- Aplikacje mobilne (tylko web)
- Integracja z usługami zewnętrznymi (poza źródłami danych)
- Edycja notatek do działek
- Porównywanie działek side-by-side
- Tagowanie, kategoryzowanie, sortowanie działek
- FAQ / system pomocy
- Eksport wyników do PDF
- Wizualizacja map i zdjęć satelitarnych
- Koszty przyłączenia do mediów
- System komentarzy lub recenzji
- Powiadomienia i alerty
- Współpraca z innymi użytkownikami

4.2.2. Ograniczenia techniczne
- Brak cache: wszystkie dane pobierane na żywo (wpływ na czas odpowiedzi)
- Brak snapshotu preferencji: nie zapisuje się stan preferencji z momentu analizy
- Tylko widok webowy: brak natywnych aplikacji mobilnych

4.3. Ograniczenia danych

4.3.1. Źródła danych
Aplikacja opiera się wyłącznie na publicznie dostępnych źródłach danych dla województwa pomorskiego. Jakość i kompletność wyników zależy od dostępności i jakości danych w tych źródłach.

4.3.2. Aktualizacja danych
- W MVP brak mechanizmu cache
- Niektóre dane (np. MPZP) zmieniają się rzadko, inne (np. nowe usługi) częściej
- Użytkownik odpowiada za ostateczną weryfikację kluczowych informacji przed zakupem

4.3.3. Obsługa niepełnych danych
- System nie gwarantuje 100% kompletności danych
- Brakujące kategorie są wyraźnie oznaczone
- Brak części danych nie blokuje analizy

4.4. Ograniczenia biznesowe

4.4.1. Model monetyzacji
- MVP jest całkowicie darmowy
- Brak limitów użycia w MVP (mogą zostać wprowadzone w przyszłości ze względu na koszty API)

4.4.2. Wsparcie użytkownika
- Brak FAQ lub systemu pomocy w MVP
- Brak czatu lub wsparcia technicznego w czasie rzeczywistym

4.4.3. Odpowiedzialność prawna
- Aplikacja dostarcza informacje pomocnicze, nie gwarantuje ich kompletności i aktualności
- Wymagany disclaimer o konieczności weryfikacji przed zakupem
- Użytkownik ponosi odpowiedzialność za decyzje zakupowe

4.5. Ograniczenia integracji

W MVP brak integracji z:
- Platformami sprzedaży nieruchomości
- Systemami bankowymi
- Narzędziami do wizualizacji 3D
- Usługami mapowymi (OpenStreetMap, Google Maps)
- Systemami CRM
- Narzędziami do zarządzania projektami budowlanymi

## 5. Historyjki użytkowników

5.1. Uwierzytelnianie i autoryzacja

US-001: Rejestracja nowego użytkownika
Jako osoba zainteresowana analizą działek
Chcę utworzyć konto w aplikacji
Aby móc korzystać z funkcji analizy i zapisywania działek

Kryteria akceptacji:
- Formularz rejestracji wymaga podania adresu email i hasła
- System waliduje poprawność formatu email (np. obecność @, poprawna domena)
- System wymaga hasła o minimalnej długości 8 znaków
- System wyświetla komunikat błędu, jeśli email jest już zarejestrowany
- Po poprawnej rejestracji użytkownik jest automatycznie zalogowany
- Po rejestracji użytkownik widzi dashboard z onboardingiem

US-002: Logowanie do aplikacji
Jako zarejestrowany użytkownik
Chcę zalogować się do aplikacji
Aby uzyskać dostęp do moich zapisanych działek i preferencji

Kryteria akceptacji:
- Formularz logowania wymaga email i hasła
- System weryfikuje poprawność danych logowania
- Przy poprawnych danych użytkownik jest przekierowywany na dashboard
- Przy błędnych danych wyświetlany jest komunikat: "Nieprawidłowy email lub hasło"
- Po zalogowaniu użytkownik ma dostęp do swoich zapisanych działek i preferencji

US-003: Wymaganie autoryzacji
Jako właściciel aplikacji
Chcę aby dostęp do funkcji wymagał zalogowania
Aby zapewnić prywatność danych użytkowników

Kryteria akceptacji:
- Próba dostępu do dashboardu bez zalogowania przekierowuje do strony logowania
- Próba dostępu do formularza preferencji bez zalogowania przekierowuje do strony logowania
- Próba wykonania analizy bez zalogowania przekierowuje do strony logowania
- Zapisane działki są widoczne tylko dla zalogowanego użytkownika, który je zapisał

5.2. Zarządzanie preferencjami

US-004: Ustawienie preferencji po raz pierwszy
Jako nowy użytkownik
Chcę ustawić swoje preferencje dotyczące działki
Aby otrzymywać spersonalizowane oceny działek

Kryteria akceptacji:
- Formularz preferencji jest dostępny z głównego menu
- Użytkownik może ustawić wielkość miejscowości (zakres liczbowy: od X do Y mieszkańców)
- Użytkownik może ustawić typ gruntu (Tak/Nie/Nie ma znaczenia)
- Użytkownik może ustawić preferencje dla każdego medium osobno (woda, prąd, gaz, kanalizacja): Tak/Nie/Nie ma znaczenia
- Użytkownik może ustawić powierzchnię działki (zakres liczbowy: od X do Y m²)
- Użytkownik może ustawić preferencje dla otoczenia osobno (las, jezioro, morze, góry): Tak/Nie/Nie ma znaczenia
- Po zapisaniu preferencji użytkownik widzi komunikat potwierdzający: "Preferencje zostały zapisane"
- Zapisane preferencje są uwzględniane w kolejnych analizach

US-005: Edycja istniejących preferencji
Jako użytkownik z ustawionymi preferencjami
Chcę zmienić moje preferencje
Aby dostosować oceny do zmieniających się wymagań

Kryteria akceptacji:
- Formularz preferencji wyświetla aktualne wartości preferencji użytkownika
- Użytkownik może zmienić dowolną preferencję
- Po zapisaniu zmian system wyświetla komunikat: "Preferencje zostały zaktualizowane"
- Nowe preferencje są uwzględniane w kolejnych analizach
- Wcześniejsze analizy NIE są automatycznie przeliczane (brak snapshotu)

US-006: Analiza bez ustawienia preferencji
Jako nowy użytkownik niezdecydowany co do wymagań
Chcę wykonać analizę działki bez ustawienia preferencji
Aby zobaczyć surowe dane i zrozumieć rynek

Kryteria akceptacji:
- Użytkownik może wykonać analizę działki bez wcześniejszego ustawienia preferencji
- Wynik analizy zawiera wszystkie surowe dane (powierzchnia, media, odległości, usługi)
- Wynik NIE zawiera ocen kategorycznych (świetna/dobra/słaba) lub używa neutralnych domyślnych ocen
- Na stronie wyniku wyświetlany jest banner: "Ustaw swoje preferencje, aby otrzymać spersonalizowaną ocenę działki"
- Banner zawiera link do formularza preferencji

5.3. Wyszukiwanie i analiza działek

US-007: Wyszukiwanie działki po danych ewidencyjnych
Jako użytkownik posiadający numer działki
Chcę wyszukać i przeanalizować działkę
Aby otrzymać kompleksowe informacje o niej

Kryteria akceptacji:
- Formularz wyszukiwania jest widoczny na górze dashboardu
- Formularz wymaga podania: numeru działki, obrębu, miasta
- Formularz opcjonalnie przyjmuje adres
- Po wypełnieniu i zatwierdzeniu formularz rozpoczyna proces analizy
- System wyświetla wieloetapowy progress bar pokazujący postęp analizy
- Po zakończeniu użytkownik widzi stronę z wynikami analizy

US-008: Walidacja niepoprawnych danych wyszukiwania
Jako użytkownik wprowadzający błędne dane
Chcę otrzymać jasny komunikat o błędzie
Aby móc poprawić dane i wykonać analizę

Kryteria akceptacji:
- Jeśli numer działki, obręb lub miasto są puste, system wyświetla: "Wszystkie pola wymagane są obowiązkowe"
- Jeśli system nie znalazł działki, wyświetla: "Nie znaleziono działki o numerze [X] w obrębie [Y], miasto [Z]"
- Jeśli podany adres jest niepoprawny, wyświetla: "Adres nieprawidłowy"
- Komunikat błędu jest wyświetlany bezpośrednio pod formularzem
- Użytkownik może poprawić dane bez odświeżania strony

US-009: Pozyskiwanie danych geodezyjnych
Jako użytkownik wykonujący analizę
Chcę zobaczyć podstawowe dane geodezyjne działki
Aby poznać jej parametry fizyczne

Kryteria akceptacji:
- Wynik analizy zawiera sekcję "Dane geodezyjne"
- Sekcja zawiera: powierzchnię działki (w m²), kształt, topografię (jeśli dostępne)
- Jeśli dane są niedostępne, wyświetlany jest komunikat: "Informacja niedostępna"
- Dane są pobierane z geoportalu dla województwa pomorskiego

US-010: Pozyskiwanie statusu prawnego
Jako użytkownik wykonujący analizę
Chcę poznać status prawny działki
Aby upewnić się, że mogę ją legalnie kupić i zabudować

Kryteria akceptacji:
- Wynik analizy zawiera sekcję "Status prawny"
- Sekcja zawiera: informacje o własności, obciążeniach, numer księgi wieczystej (jeśli dostępne)
- Jeśli dane są niedostępne, wyświetlany jest komunikat: "Informacja niedostępna"
- Dane są pobierane z rejestrów gruntów dla województwa pomorskiego

US-011: Pozyskiwanie informacji o mediach
Jako użytkownik wykonujący analizę
Chcę poznać dostępność mediów
Aby ocenić koszty i możliwość przyłączenia

Kryteria akceptacji:
- Wynik analizy zawiera sekcję "Dostęp do mediów"
- Dla każdego medium (woda, prąd, gaz, kanalizacja) wyświetlany jest stan: dostępne / niedostępne / brak informacji
- Dla każdego medium wyświetlana jest odległość do sieci (jeśli dostępne)
- Koszty przyłącza NIE są wyświetlane (poza zakresem MVP)
- Jeśli dane dla danego medium są niedostępne, wyświetlany jest komunikat: "Brak informacji"

US-012: Pozyskiwanie informacji o MPZP
Jako użytkownik wykonujący analizę
Chcę poznać plan zagospodarowania przestrzennego
Aby zrozumieć ograniczenia zabudowy

Kryteria akceptacji:
- Wynik analizy zawiera sekcję "Plan zagospodarowania przestrzennego (MPZP)"
- Sekcja zawiera: przeznaczenie terenu, ograniczenia zabudowy, warunki zabudowy (jeśli dostępne)
- Jeśli MPZP nie istnieje lub dane są niedostępne, wyświetlany jest komunikat: "Informacja niedostępna"
- Dane są pobierane z lokalnych źródeł dla województwa pomorskiego

US-013: Analiza otoczenia działki
Jako użytkownik wykonujący analizę
Chcę poznać odległości do kluczowych elementów otoczenia
Aby ocenić atrakcyjność lokalizacji

Kryteria akceptacji:
- Wynik analizy zawiera sekcję "Analiza otoczenia"
- Sekcja wyświetla odległości do: lasu, jeziora, morza, gór
- Odległości wyświetlane są w kilometrach z dokładnością do 0.1 km
- Jeśli dany element nie występuje w okolicy lub dane są niedostępne, wyświetlany jest komunikat: "Brak w okolicy" lub "Informacja niedostępna"

US-014: Wyszukiwanie usług i atrakcji w pobliżu
Jako użytkownik wykonujący analizę
Chcę poznać dostępność usług w pobliżu działki
Aby ocenić wygodę życia w tej lokalizacji

Kryteria akceptacji:
- Wynik analizy zawiera sekcję "Usługi i atrakcje w pobliżu"
- System wyszukuje usługi w promieniu do 5 km od działki
- Dla każdej kategorii (sklepy spożywcze, apteki, szkoły podstawowe, przedszkola, przychodnie, transport publiczny, stacje benzynowe, bankomaty) wyświetlany jest:
  - Liczba obiektów w promieniu 5 km
  - Odległość do najbliższego obiektu
  - Format: "Sklepy spożywcze: 5 w promieniu 5 km (najbliższy: 1.2 km)"
- Jeśli kategoria nie występuje w promieniu 5 km, wyświetlany jest komunikat: "Brak w promieniu 5 km"
- System wyszukuje również inne istotne punkty (boiska, muzea, itp.) i wyświetla je w formacie: "boisko piłkarskie i muzeum w promieniu 5 km"

US-015: Obsługa częściowego braku danych
Jako użytkownik wykonujący analizę
Chcę otrzymać wyniki nawet jeśli niektóre dane nie są dostępne
Aby nie tracić czasu na ponowną analizę

Kryteria akceptacji:
- Brak danych w jednej kategorii NIE blokuje całej analizy
- Dla kategorii bez danych wyświetlany jest komunikat: "Informacja niedostępna"
- Dla kategorii z błędem pobierania wyświetlany jest komunikat: "Nie udało się pobrać danych, spróbuj ponownie później"
- Użytkownik widzi wszystkie dostępne dane
- System jasno oznacza, które kategorie zawierają dane, a które nie

US-016: Progress bar podczas długiej analizy
Jako użytkownik czekający na wyniki
Chcę widzieć postęp analizy
Aby wiedzieć, że system działa i ile jeszcze potrwa

Kryteria akceptacji:
- Podczas analizy wyświetlany jest progress bar
- Progress bar pokazuje kolejne etapy:
  - "Pobieranie danych z geoportalu..."
  - "Analiza MPZP..."
  - "Wyszukiwanie atrakcji..."
  - "Generowanie oceny..."
- Każdy etap jest wizualnie oznaczony jako "w toku" lub "ukończony"
- Po zakończeniu analizy użytkownik jest automatycznie przekierowany do wyników

5.4. System oceny

US-017: Ocena działki zgodnie z preferencjami użytkownika
Jako użytkownik z ustawionymi preferencjami
Chcę otrzymać ocenę działki dostosowaną do moich wymagań
Aby szybko zrozumieć czy działka mi odpowiada

Kryteria akceptacji:
- Wynik analizy zawiera sekcję "Ocena"
- Dla każdego aspektu (powierzchnia, media, otoczenie, usługi) wyświetlana jest ocena kategoryczna: świetna / dobra / słaba
- Ocena uwzględnia preferencje użytkownika ustawione w formularzu
- Każda ocena jest uzasadniona krótkim opisem (np. "Powierzchnia 1000 m² mieści się w Twoim preferowanym zakresie")
- Na górze wyświetlana jest główna ocena zagregowana

US-018: Logika oceny odległości do elementów otoczenia
Jako użytkownik preferujący bliskość lasu
Chcę aby system ocenił odległość do lasu zgodnie z moimi preferencjami
Aby łatwo zidentyfikować odpowiednie działki

Kryteria akceptacji:
- Jeśli użytkownik wybrał "Tak" dla lasu:
  - Odległość ≤ 2 km = świetna
  - Odległość 2-5 km = dobra
  - Odległość > 10 km = słaba
- Jeśli użytkownik wybrał "Nie" dla lasu:
  - Odległość > 10 km = świetna
  - Odległość 2-10 km = dobra
  - Odległość ≤ 2 km = słaba
- Jeśli użytkownik wybrał "Nie ma znaczenia", ocena jest neutralna lub nie jest wyświetlana
- Podobna logika działa dla jeziora, morza, gór

US-019: Logika oceny parametrów liczbowych
Jako użytkownik z preferowanym zakresem powierzchni 800-1200 m²
Chcę aby system ocenił powierzchnię działki zgodnie z moim zakresem
Aby łatwo zidentyfikować odpowiednie działki

Kryteria akceptacji:
- Jeśli powierzchnia mieści się w zakresie (800-1200 m²), ocena = świetna
- Jeśli powierzchnia jest do 50% poza zakresem (np. 600-800 m² lub 1200-1800 m²), ocena = dobra
- Jeśli powierzchnia jest powyżej 50% poza zakresem (np. < 600 m² lub > 1800 m²), ocena = słaba
- Podobna logika działa dla wielkości miejscowości (liczba mieszkańców)

US-020: Widok zagregowanej oceny głównej
Jako użytkownik przeglądający wyniki
Chcę od razu zobaczyć ogólną ocenę działki
Aby szybko podjąć decyzję czy działka wymaga głębszej analizy

Kryteria akceptacji:
- Na górze strony wyniku wyświetlana jest główna ocena zagregowana (świetna / dobra / słaba)
- Ocena zagregowana uwzględnia wszystkie aspekty z odpowiednimi wagami
- Poniżej głównej oceny użytkownik może rozwinąć szczegółowy breakdown
- Breakdown pokazuje oceny cząstkowe dla każdego kryterium z uzasadnieniem

5.5. Prezentacja wyników

US-021: Widok wyników analizy w formacie webowym
Jako użytkownik otrzymujący wyniki
Chcę zobaczyć wyniki w przejrzysty sposób w przeglądarce
Aby łatwo przeanalizować informacje o działce

Kryteria akceptacji:
- Wyniki są wyświetlane na dedykowanej stronie webowej
- Strona jest responsywna i działa na urządzeniach mobilnych i desktopowych
- Struktura strony to:
  1. Główna ocena zagregowana (na górze)
  2. Przycisk "Zapisz działkę" / "Usuń działkę" (jeśli już zapisana)
  3. Rozwinięty breakdown z ocenami cząstkowymi
  4. Sekcje z danymi szczegółowymi dla każdej kategorii
- Brak wizualizacji map i zdjęć satelitarnych (poza zakresem MVP)
- Brak eksportu do PDF (poza zakresem MVP)

US-022: Oznaczenie daty analizy
Jako użytkownik przeglądający zapisane działki
Chcę wiedzieć kiedy została wykonana analiza
Aby zrozumieć aktualność danych

Kryteria akceptacji:
- Przy wynikach analizy wyświetlana jest data i godzina wykonania analizy
- Format: "Przeanalizowano: 13 października 2025, 14:30"
- Przy zapisanych działkach na dashboardzie wyświetlana jest informacja: "Przeanalizowano z Twoimi preferencjami z 13 października 2025"
- Informacja ta przypomina użytkownikowi, że preferencje mogły się zmienić (brak snapshotu)

5.6. Zarządzanie zapisanymi działkami

US-023: Zapisywanie działki
Jako użytkownik zadowolony z wyników analizy
Chcę zapisać działkę
Aby móc wrócić do niej później

Kryteria akceptacji:
- Na stronie wyników wyświetlany jest przycisk "Zapisz działkę"
- Po kliknięciu przycisku działka jest zapisywana w bazie danych
- System wyświetla komunikat potwierdzający: "Działka została zapisana"
- Przycisk zmienia się na "Usuń działkę"
- Zapisana działka pojawia się na dashboardzie użytkownika

US-024: Przeglądanie zapisanych działek na dashboardzie
Jako użytkownik z zapisanymi działkami
Chcę zobaczyć listę moich zapisanych działek
Aby szybko wrócić do wcześniejszych analiz

Kryteria akceptacji:
- Dashboard wyświetla listę zapisanych działek użytkownika
- Dla każdej działki wyświetlane są:
  - Numer działki, obręb, miasto
  - Data analizy
  - Główna ocena zagregowana (jeśli były ustawione preferencje)
- Lista jest sortowana od najnowszej do najstarszej
- Kliknięcie w działkę przekierowuje do pełnych wyników analizy

US-025: Usuwanie zapisanej działki
Jako użytkownik
Chcę usunąć działkę, która mnie już nie interesuje
Aby utrzymać listę zapisanych działek aktualną

Kryteria akceptacji:
- Na stronie wyników zapisanej działki wyświetlany jest przycisk "Usuń działkę"
- Po kliknięciu system wyświetla potwierdzenie: "Czy na pewno chcesz usunąć tę działkę?"
- Po potwierdzeniu działka jest usuwana z bazy danych
- System wyświetla komunikat: "Działka została usunięta"
- Użytkownik jest przekierowywany na dashboard
- Usunięta działka znika z listy zapisanych działek

US-026: Brak edycji notatek i tagowania (ograniczenie MVP)
Jako użytkownik chcący dodać notatki do działki
Rozumiem że w MVP ta funkcja nie jest dostępna
Więc mogę tylko zapisać lub usunąć działkę

Kryteria akceptacji:
- Brak możliwości dodania notatek do zapisanej działki
- Brak możliwości tagowania lub kategoryzowania działek
- Brak możliwości sortowania lub filtrowania zapisanych działek
- Jedyne dostępne operacje to: zapisanie i usunięcie

5.7. Interfejs użytkownika i onboarding

US-027: Onboarding dla nowych użytkowników
Jako nowy użytkownik po pierwszym zalogowaniu
Chcę otrzymać wskazówki jak korzystać z aplikacji
Aby szybko rozpocząć analizę działek

Kryteria akceptacji:
- Po pierwszym zalogowaniu użytkownik widzi prosty onboarding
- Onboarding wyjaśnia główne funkcje: wyszukiwanie, preferencje, zapisywanie działek
- Onboarding zachęca do ustawienia preferencji z linkiem do formularza
- Użytkownik może pominąć onboarding i przejść bezpośrednio do dashboardu
- Onboarding nie wyświetla się przy kolejnych logowaniach

US-028: Dashboard jako strona główna
Jako zalogowany użytkownik
Chcę mieć szybki dostęp do głównych funkcji
Aby efektywnie korzystać z aplikacji

Kryteria akceptacji:
- Dashboard to pierwsza strona po zalogowaniu
- Na górze wyświetlany jest wyróżniony formularz wyszukiwania (CTA)
- Poniżej wyświetlana jest lista ostatnio analizowanych działek (zapisanych)
- W menu dostępny jest link do formularza preferencji
- Dla nowych użytkowników bez preferencji wyświetlany jest banner: "Ustaw swoje preferencje, aby otrzymać spersonalizowaną ocenę działki"

5.8. Scenariusze brzegowe i obsługa błędów

US-029: Analiza działki w obrębie z wieloma działkami o podobnych numerach
Jako użytkownik wyszukujący działkę
Chcę otrzymać jasny komunikat jeśli system znalazł wiele działek
Aby wybrać właściwą

Kryteria akceptacji:
- Jeśli system znalazł wiele działek pasujących do kryteriów, wyświetla listę do wyboru
- Lista pokazuje numery działek i ewentualne adresy
- Użytkownik wybiera właściwą działkę z listy
- Alternatywnie: system wymaga precyzyjnego numeru działki, który jest unikalny

US-030: Timeout podczas pobierania danych
Jako użytkownik czekający na wyniki
Chcę otrzymać informację jeśli pobieranie danych trwa zbyt długo
Aby móc spróbować ponownie później

Kryteria akceptacji:
- Jeśli pobieranie danych z zewnętrznego źródła przekracza timeout (np. 30 sekund), system przerywa próbę
- Dla tej kategorii wyświetlany jest komunikat: "Nie udało się pobrać danych, spróbuj ponownie później"
- Pozostałe kategorie są analizowane normalnie
- Użytkownik może wykonać ponowną analizę tej samej działki w późniejszym czasie

US-031: Brak danych o mediach dla obszaru
Jako użytkownik analizujący działkę w odległym obszarze
Rozumiem że informacje o mediach mogą być niedostępne
I otrzymuję wyraźny komunikat o tym fakcie

Kryteria akceptacji:
- Jeśli dane o mediach nie są dostępne dla danego obszaru, system wyświetla: "Informacja niedostępna"
- Komunikat jest wyświetlany osobno dla każdego medium (woda, prąd, gaz, kanalizacja)
- Brak danych o mediach NIE blokuje pozostałej analizy
- Użytkownik widzi dostępne informacje z innych kategorii

US-032: Działka poza województwem pomorskim
Jako użytkownik próbujący analizować działkę poza województwem pomorskim
Chcę otrzymać jasny komunikat że ta lokalizacja nie jest obsługiwana
Aby zrozumieć ograniczenia systemu

Kryteria akceptacji:
- Jeśli wprowadzone miasto nie znajduje się w województwie pomorskim, system wyświetla komunikat: "Aplikacja obsługuje obecnie tylko województwo pomorskie"
- Analiza nie jest wykonywana
- Użytkownik może wprowadzić dane innej działki

US-033: Ponowna analiza tej samej działki po zmianie preferencji
Jako użytkownik, który zmienił preferencje
Chcę przeanalizować ponownie wcześniej zapisaną działkę
Aby zobaczyć ocenę z nowymi preferencjami

Kryteria akceptacji:
- Użytkownik może wykonać nową analizę tej samej działki (podając te same dane w formularzu)
- Nowa analiza uwzględnia aktualne preferencje użytkownika
- Wynik nowej analizy może być zapisany jako nowa pozycja (lub nadpisać starą - do ustalenia)
- Data analizy jest aktualizowana

US-034: Wylogowanie użytkownika
Jako zalogowany użytkownik
Chcę wylogować się z aplikacji
Aby zabezpieczyć moje dane gdy korzystam z publicznego komputera

Kryteria akceptacji:
- W menu dostępna jest opcja "Wyloguj"
- Po kliknięciu użytkownik jest wylogowywany
- Sesja użytkownika jest zakończona
- Użytkownik jest przekierowywany na stronę logowania
- Próba dostępu do chronionych stron wymaga ponownego zalogowania

US-035: Sesja użytkownika wygasa po okresie nieaktywności
Jako właściciel aplikacji
Chcę aby sesje użytkowników wygasały po okresie nieaktywności
Aby zapewnić bezpieczeństwo danych

Kryteria akceptacji:
- Sesja użytkownika wygasa po X minutach nieaktywności (np. 60 minut)
- Przy próbie wykonania akcji po wygaśnięciu sesji użytkownik widzi komunikat: "Twoja sesja wygasła, zaloguj się ponownie"
- Użytkownik jest przekierowywany na stronę logowania
- Po ponownym zalogowaniu użytkownik może kontynuować pracę

5.9. Zgodność prawna i prywatność

US-036: Wyświetlanie polityki prywatności
Jako użytkownik zakładający konto
Chcę zapoznać się z polityką prywatności
Aby wiedzieć jak moje dane są przetwarzane

Kryteria akceptacji:
- Podczas rejestracji wyświetlany jest link do polityki prywatności
- Użytkownik musi zaznaczyć checkbox: "Akceptuję politykę prywatności" przed rejestracją
- Polityka prywatności jest dostępna jako osobna strona
- Polityka jest zgodna z wymogami RODO

US-037: Prawo do usunięcia danych (RODO)
Jako użytkownik aplikacji
Chcę mieć możliwość usunięcia mojego konta i wszystkich danych
Aby skorzystać z prawa do bycia zapomnianym

Kryteria akceptacji:
- W ustawieniach konta dostępna jest opcja "Usuń konto"
- Po kliknięciu system wyświetla ostrzeżenie: "Usunięcie konta jest nieodwracalne. Wszystkie Twoje dane (preferencje, zapisane działki) zostaną trwale usunięte."
- Użytkownik musi potwierdzić usunięcie
- Po potwierdzeniu konto i wszystkie powiązane dane są usuwane z bazy danych
- Użytkownik jest wylogowywany i nie może się ponownie zalogować tym kontem

US-038: Disclaimer o konieczności weryfikacji
Jako właściciel aplikacji
Chcę wyświetlić disclaimer o konieczności weryfikacji danych
Aby ograniczyć odpowiedzialność prawną za niedokładne informacje

Kryteria akceptacji:
- Na stronie wyników analizy wyświetlany jest wyraźny disclaimer: "Informacje przedstawione w analizie mają charakter pomocniczy i mogą być niekompletne lub nieaktualne. Przed podjęciem decyzji zakupowej zalecamy weryfikację wszystkich kluczowych informacji w odpowiednich urzędach i z własnymi ekspertami."
- Disclaimer jest widoczny na każdej stronie wyniku
- Podczas pierwszego korzystania użytkownik musi zaakceptować disclaimer

5.10. Wydajność i doświadczenie użytkownika

US-039: Responsywny interfejs na urządzeniach mobilnych
Jako użytkownik korzystający ze smartfona
Chcę móc wygodnie korzystać z aplikacji na telefonie
Aby analizować działki w terenie

Kryteria akceptacji:
- Wszystkie strony aplikacji (dashboard, formularz wyszukiwania, wyniki, preferencje) są responsywne
- Interfejs dostosowuje się do ekranów smartfonów (min. 360px szerokości)
- Formularz wyszukiwania jest łatwy do wypełnienia na ekranie dotykowym
- Wyniki są czytelne na małym ekranie (odpowiednie rozmiary czcionek, odstępy)
- Nawigacja działa płynnie na urządzeniach dotykowych

US-040: Optymalizacja czasu ładowania strony
Jako użytkownik
Chcę aby strony ładowały się szybko
Aby efektywnie korzystać z aplikacji

Kryteria akceptacji:
- Strona dashboardu ładuje się w mniej niż 2 sekundy
- Formularz wyszukiwania reaguje natychmiastowo na input użytkownika
- Zapisane działki ładują się z bazy danych w mniej niż 1 sekundę
- Strona wyników wyświetla się natychmiast po zakończeniu analizy (bez dodatkowego opóźnienia)

## 6. Metryki sukcesu

6.1. Cele biznesowe (z opisu projektu)

6.1.1. Metryka: Odsetek użytkowników z ustawionymi preferencjami
Cel: 50% użytkowników dodaje swoje preferencje

Definicja: (Liczba użytkowników z ustawionymi preferencjami / Całkowita liczba zarejestrowanych użytkowników) × 100%

Sposób pomiaru:
- Flaga has_preferences w bazie danych dla każdego użytkownika
- Flaga ustawiana na true gdy użytkownik po raz pierwszy zapisuje preferencje
- Automatyczny raport generowany co tydzień

Częstotliwość pomiaru: Tygodniowa

Odpowiedzialność: Product Manager

6.1.2. Metryka: Odsetek użytkowników wykonujących minimum 3 analizy rocznie
Cel: 75% użytkowników wykonuje 3 analizy rocznie

Definicja: (Liczba użytkowników z ≥ 3 analizami w roku / Całkowita liczba aktywnych użytkowników w roku) × 100%

Sposób pomiaru:
- Licznik analiz per użytkownik z timestampem w bazie danych
- Tabela analyses z polami: user_id, plot_id, created_at
- Automatyczny raport grupujący analizy według roku i użytkownika

Częstotliwość pomiaru: Miesięczna (dla ostatnich 12 miesięcy)

Odpowiedzialność: Product Manager

6.2. Metryki adopcji

6.2.1. Liczba rejestracji
Cel: Monitorowanie wzrostu bazy użytkowników

Definicja: Liczba nowych użytkowników zarejestrowanych w danym okresie

Sposób pomiaru:
- Timestamp created_at w tabeli users
- Raport grupujący rejestracje według dnia/tygodnia/miesiąca

Częstotliwość pomiaru: Tygodniowa

Odpowiedzialność: Product Manager

6.2.2. Czas do pierwszej analizy
Cel: < 5 minut od rejestracji

Definicja: Mediana czasu od utworzenia konta do wykonania pierwszej analizy

Sposób pomiaru:
- Różnica między users.created_at a analyses.created_at (pierwsza analiza użytkownika)
- Raport obliczający medianę dla wszystkich użytkowników

Częstotliwość pomiaru: Tygodniowa

Odpowiedzialność: Product Manager, UX Designer

6.3. Metryki zaangażowania

6.3.1. Wskaźnik zapisywania działek
Cel: > 40% analiz zostaje zapisanych

Definicja: (Liczba zapisanych działek / Liczba wszystkich wykonanych analiz) × 100%

Sposób pomiaru:
- Porównanie liczby rekordów w tabeli analyses (wszystkie analizy) vs saved_plots (zapisane działki)
- Raport grupujący według tygodnia/miesiąca

Częstotliwość pomiaru: Tygodniowa

Odpowiedzialność: Product Manager

6.3.2. Wskaźnik retencji 30-dniowej
Cel: > 30% użytkowników wraca w ciągu 30 dni

Definicja: (Liczba użytkowników aktywnych w dniu X, którzy byli aktywni również 30 dni później / Liczba użytkowników aktywnych w dniu X) × 100%

Sposób pomiaru:
- Tracking ostatniej aktywności użytkownika (last_active_at w tabeli users)
- Raport kohortowy pokazujący retencję dla użytkowników zarejestrowanych w danym miesiącu

Częstotliwość pomiaru: Miesięczna

Odpowiedzialność: Product Manager

6.3.3. Średnia liczba analiz na aktywnego użytkownika
Cel: Monitorowanie intensywności użycia

Definicja: Średnia liczba analiz wykonanych przez jednego aktywnego użytkownika w danym okresie

Sposób pomiaru:
- Suma analiz / liczba unikalnych użytkowników, którzy wykonali przynajmniej jedną analizę
- Raport grupujący według miesiąca

Częstotliwość pomiaru: Miesięczna

Odpowiedzialność: Product Manager

6.4. Metryki jakości

6.4.1. Wskaźnik kompletności danych
Cel: > 70% analiz z kompletnymi danymi ze wszystkich źródeł

Definicja: (Liczba analiz, w których wszystkie kategorie danych zostały pomyślnie pobrane / Całkowita liczba analiz) × 100%

Sposób pomiaru:
- Dla każdej analizy tracking statusu każdej kategorii danych (success / missing / error)
- Pole data_completeness_score w tabeli analyses
- Raport pokazujący średni wskaźnik kompletności

Częstotliwość pomiaru: Tygodniowa

Odpowiedzialność: Technical Lead, Product Manager

6.4.2. Wskaźnik błędów pobierania danych
Cel: < 10% analiz z błędami pobierania danych

Definicja: (Liczba analiz, w których wystąpił błąd pobierania przynajmniej jednej kategorii / Całkowita liczba analiz) × 100%

Sposób pomiaru:
- Tracking błędów dla każdej kategorii danych
- Pole error_occurred w tabeli analyses
- Raport pokazujący najczęstsze błędy i ich źródła

Częstotliwość pomiaru: Tygodniowa

Odpowiedzialność: Technical Lead

6.4.3. Średni czas analizy
Cel: Monitorowanie wydajności systemu

Definicja: Średni czas od rozpoczęcia do zakończenia analizy

Sposób pomiaru:
- Tracking started_at i completed_at dla każdej analizy
- Raport obliczający średni czas analizy

Częstotliwość pomiaru: Tygodniowa

Odpowiedzialność: Technical Lead

6.5. Metryki kosztu (do monitorowania)

6.5.1. Koszt API per analiza
Cel: Optymalizacja kosztów integracji

Definicja: Średni koszt wywołań API dla wszystkich źródeł danych dla jednej analizy

Sposób pomiaru:
- Tracking wywołań API i ich kosztów
- Raport sumujący koszty według źródła danych

Częstotliwość pomiaru: Tygodniowa

Odpowiedzialność: Technical Lead, Product Manager

6.5.2. Całkowity koszt API miesięcznie
Cel: Kontrola budżetu

Definicja: Suma kosztów wszystkich wywołań API w danym miesiącu

Sposób pomiaru:
- Sumowanie kosztów z raportów dostawców API
- Raport miesięczny z porównaniem do budżetu

Częstotliwość pomiaru: Miesięczna

Odpowiedzialność: Technical Lead, Product Manager

6.6. Metryki satysfakcji użytkownika (post-MVP)

Po zebraniu pierwszych użytkowników i feedbacku, rozważyć wprowadzenie:

6.6.1. Net Promoter Score (NPS)
Pytanie: "Na ile prawdopodobne jest, że polecisz Moj skrawek znajomemu lub rodzinie?" (skala 0-10)

6.6.2. Ankieta satysfakcji
Pytania o: użyteczność danych, łatwość użycia, kompletność informacji

6.6.3. Wskaźnik porzucenia analizy
Odsetek użytkowników, którzy rozpoczęli ale nie ukończyli analizy

6.7. Metodologia analizy metryk

6.7.1. Dashboard metryk
Stworzenie centralnego dashboardu pokazującego wszystkie kluczowe metryki w czasie rzeczywistym lub z dzienną aktualizacją.

6.7.2. Przeglądy tygodniowe
Cotygodniowy przegląd metryk adopcji, zaangażowania i jakości przez zespół produktowy.

6.7.3. Przeglądy miesięczne
Comiesięczna analiza trendów, identyfikacja problemów i planowanie działań naprawczych.

6.7.4. Segmentacja
Analiza metryk z podziałem na:
- Nowi użytkownicy vs powracający
- Użytkownicy z preferencjami vs bez preferencji
- Użytkownicy mobilni vs desktopowi

6.8. Kryteria sukcesu MVP

MVP zostanie uznane za sukces, jeśli po 3 miesiącach od uruchomienia:

1. Zarejestrowano minimum 100 użytkowników
2. Co najmniej 50% użytkowników ustawiło preferencje
3. Co najmniej 60% użytkowników wykonało więcej niż 1 analizę (wskaźnik retencji)
4. Średnia ocena kompletności danych > 70%
5. Średni czas analizy < 60 sekund
6. Koszty API miesięcznie mieszczą się w zaplanowanym budżecie

Jeśli te kryteria zostaną spełnione, produkt będzie gotowy do dalszego rozwoju i ewentualnego rozszerzenia na kolejne województwa lub wprowadzenia funkcji premium.


