# TickDown – historia zmian

## 0.3.83 – 2027-01-02

- Monit AI: w Bieżących spis artykułów po lewej, treść po prawej; artykuł jest oznaczany jako przeczytany dopiero po kliknięciu.
- Monit AI: „Lista artykułów” pokazuje najnowsze nagłówki z Twoich źródeł.
- Monit AI: Archiwum w formie tabeli z datą przeczytania i usuwaniem artykułów, treść obok.
- Monit AI: przyciski działań zastąpione ikonami z podpowiedziami.

## 0.3.82 – 2027-01-02

- Wygląd przestrzeni: nowe style aplikacji – Szwajcarski, Redakcyjny, Techniczny i Terakota (zastępują Minimalistyczny i Miękki), obok Classic, Szkła i Bento.
- Własne schematy wyglądu („Custom”): kolory, czcionki, zaokrąglenia, ramki, cienie i odstępy – z zapisem, eksportem i importem oraz wyborem, które style pokazywać.
- Nowe motywy kolorystyczne, ułożone w pary: każdy jasny ma swój ciemny odpowiednik.
- 30 nowych skórek kafelków. Skórki mają wersje jasną i ciemną – kafelek dobiera ją do motywu.
- Listy skórek są krótsze: 6 wybranych i „Custom”, w którym ustawiasz własny zestaw.
- Czcionkę zmienia się teraz w schemacie wyglądu, dla całej aplikacji albo przestrzeni; dawne czcionki pojedynczych kafelków nie są stosowane.
- Zestawy startowe domyślnie w stylu Classic i w ciemnym motywie.

## 0.3.81 – 2027-01-01

- Monit AI: osobne, duże okno do czytania wiadomości – Bieżące (całe artykuły), Lista artykułów i Archiwum. Ustawienia Monitu są teraz pod ikoną ustawień.
- Monit AI: kopiowanie treści wiadomości wprost z kafelka i z okna czytania.
- Monit AI: kafelki 6×2 i 6×3 mają trzecią kolumnę z ostatnimi artykułami ze źródeł.
- Monit AI: przycisk „Odśwież” na kafelku oraz godzina ostatniego i następnego sprawdzenia.
- Monit AI: wiadomości ułożone dniami (najnowsze na górze); kafelek ma teraz co najmniej 2×2.
- Monit AI: poprawione działanie ocen 👍 / 👎 i przycisków artykułu.

## 0.3.80 – 2027-01-01

- Monit AI: przycisk „Sprawdź teraz” w oknie Monitu i w nagłówku kafelka, obok termin następnego sprawdzenia.
- Monit AI: po ręcznym sprawdzeniu cykl co kilka godzin liczy się od nowa; codzienny i tygodniowy zostaje o zaplanowanej porze, chyba że wypada wcześniej niż po 1/4 okresu.
- Monit AI: ręczne sprawdzenie nie przesuwa już dnia cotygodniowego sprawdzania.

## 0.3.79 – 2027-01-01

- Monit AI: nowa sekcja „Co słychać w źródłach” – do 3 ostatnich nagłówków z każdego źródła oraz liczba nowych i wybranych wpisów, więc widać, dlaczego nie ma nowości.
- Monit AI: wpisy, które źródło publikuje z datą sprzed poprzedniego sprawdzenia (do 2 dni), nie są już pomijane.

## 0.3.78 – 2027-01-01

- Bezpieczeństwo: wyniki egzaminu we wspólnej przestrzeni powstają jako „Tylko u mnie”, więc inne osoby nie widzą adresów ani ocen. Boxy utworzone wcześniej można przełączyć z menu kafelka.
- Gry przez sieć: ruch przeciwnika niezgodny z zasadami kończy planszę komunikatem zamiast ją zawieszać.
- Tłumacz offline: po błędzie albo przekroczeniu czasu następne tłumaczenie działa bez restartu aplikacji.
- Bezpieczeństwo: dodatkowe sprawdzanie kolorów motywu z importowanego pliku i limitu linków do gier.

## 0.3.77 – 2026-12-31

- Bezpieczeństwo: kopie wydarzeń i wydarzenia z importowanego pliku nie przejmują powiązania z Kalendarzem Google, więc usunięcie kopii nie rusza oryginału.
- Gry: link do partii albo „Wyniku dnia” pyta przed dołączeniem.
- Bezpieczeństwo: „Literatura” nie pobiera cudzych adresów prowadzących do sieci lokalnej bez Twojej zgody.

## 0.3.76 – 2026-12-31

- Konta: logowanie, rejestracja i dodanie kolejnego konta nie łączą się już z pracą lokalną. Przestrzenie z konta lokalnego można w Ustawieniach konta → Synchronizacja połączyć z wybranym kontem albo na nie przenieść; przeniesione trafiają do lokalnego Kosza dopiero po wysłaniu.
- Bezpieczeństwo: w aplikacji na komputer klucz logowania nie jest już dostępny dla interfejsu, a okno mini nie ma dostępu do konta.
- Bezpieczeństwo: dodatkowe zabezpieczenia usług serwera (Monit AI, nauka z AI, tłumacz online).
- Bezpieczeństwo: celowo spreparowane treści (luki i pary w nauce, powiązania w Gantcie, wydarzenia cykliczne) nie zawieszają aplikacji.

## 0.3.75 – 2026-12-30

- Bezpieczeństwo: limit zgadywania kodów gier obejmuje wszystkie działania w pokoju, a jedno konto ma ograniczoną liczbę jednoczesnych połączeń na żywo.
- Bezpieczeństwo: duże lub celowo spreparowane pliki z danymi (YAML, liczby w tabeli) nie zawieszają podglądu, a za duży plik .env nie pokazuje wartości na kafelku.
- Zestawienia wycen: zapisana wersja nie pobiera bieżącej treści innych wycen, także po imporcie uszkodzonych danych.
- Kalendarz: eksport .ics poprawnie zapisuje łamanie wiersza w opisach.
- Strona z modułami do nauki: moderator nie może odrzucić zgłoszeń dotyczących własnego modułu.

## 0.3.74 – 2026-12-29

- Krótki egzamin z limitem czasu: czas liczy serwer od rozpoczęcia, po jego upływie odpowiedzi wysyłają się same, a spóźnione są oznaczone w wynikach.
- Wyceny: w nowej wycenie dostawca pochodzi tylko z Twoich wycen, a zapisane wersje nie zmieniają się po edycji innych wycen.
- Bezpieczeństwo: zakaz kopiowania we wspólnej przestrzeni obejmuje też wyceny oraz edytory blokowy i hex.
- Bezpieczeństwo: import z pliku oraz treści od innych osób są dokładniej sprawdzane i nie mogą zawiesić ani zatrzymać aplikacji.

## 0.3.73 – 2026-12-28

- Dźwięk: efekty w nauce i sygnały znów działają po uśpieniu komputera lub zmianie słuchawek / głośników, bez restartu aplikacji.
- Bezpieczeństwo: „Tylko u mnie”, linki w listach i nauka z plików lepiej chronią prywatne dane we wspólnych przestrzeniach.
- Bezpieczeństwo: treści od innych osób (tabele, Markdown, listy wewnętrzne) nie mogą już zawiesić ani zatrzymać aplikacji.
- Błąd w jednym boxie nie zatrzymuje już rysowania pozostałych ani ich alarmów.

## 0.3.72 – 2026-12-28

- Pliki: ukryty plik (np. .env) przeciągnięty na tablicę znów się dodaje – wcześniej w aplikacji mógł zniknąć bez komunikatu.

## 0.3.71 – 2026-12-28

- Bezpieczeństwo: mocniejsza ochrona treści i kluczy na kontach z włączonym szyfrowaniem (etap testowy).
- Bezpieczeństwo: lepsza ochrona plików i linków we wspólnych przestrzeniach.
- „Zablokuj na tym urządzeniu” działa teraz we wszystkich otwartych kartach.

## 0.3.70 – 2026-12-28

- Edytor blokowy: przycisk „Zapisz” w dużym oknie znów działa.
- Edytory blokowy, hex i tekstowy: okno wyjścia z niezapisanymi zmianami ma przycisk „Zapisz”.
- Edytor blokowy: „1.” i spacja nie tworzy już grupy; listę z nazwą tworzy menu „/”, a Enter w nazwie dodaje pierwszy punkt.
- Otwieranie stron: przed otwarciem aplikacja pokazuje pełny adres i prosi o potwierdzenie (⌘ / Ctrl + kliknięcie – bez pytania).
- Bezpieczeństwo: pobieranie danych z adresu w sieci lokalnej wymaga zgody, a ochrona przed przekierowaniem na takie adresy jest mocniejsza.
- Wersja web: uzupełnione limity zapytań na serwerze.

## 0.3.69 – 2026-12-28

- Bezpieczeństwo kont: wylogowanie w przeglądarce usuwa także pobrane pliki i historię wysyłek, i obejmuje wszystkie otwarte karty.
- Bezpieczeństwo kont: zmiana konta nie miesza danych, a ponowne logowanie trafia na serwer właściwego konta.
- Szyfrowanie treści (etap testowy): aplikacja nie przyjmuje niezaszyfrowanej treści w miejsce zaszyfrowanej.
- Bezpieczeństwo aplikacji na komputerze: ostrzejsze zasady dla skórek, okien i pobierania z adresów internetowych.
- Transfer plików: historia wysyłek jest osobna dla każdego konta (dawne wpisy nie są już pokazywane).

## 0.3.68 – 2026-12-27

- Bezpieczniejsze podglądy plików: odnośnik w podglądzie Markdown otwiera się w przeglądarce, a wartości w plikach .env i podobnych są zamaskowane.
- Kafel „Dane”: bardzo rozbudowane pliki YAML nie zawieszają aplikacji – pojawia się komunikat.
- Moduły dodatkowe: pewniejsze zastępowanie wycofanych wersji, także bez internetu.

## 0.3.67 – 2026-12-27

- Bezpieczniejszy i szybszy kafel „Dane” oraz podglądy plików (także przy bardzo dużych plikach).
- Kafel „Dane”: gdy „Zamień na…” TOML albo INI wymaga obiektu na najwyższym poziomie, aplikacja sama proponuje uzupełnienie danych.
- Pliki zapisane do Pobranych dostają od systemu oznaczenie „z internetu”.
- Poprawki stabilności serwera: synchronizacja na żywo, publiczne listy i tłumacz online.

## 0.3.66 – 2026-12-27

- Nowe gry: Pięć liter (po polsku i angielsku, także wyścig) i Statki (z komputerem, we dwoje albo przez sieć).
- Memory i Wisielec można teraz grać z drugą osobą przez sieć.
- „Wynik dnia”: wszyscy zaproszeni dostają to samo zadanie, jedną próbę dziennie i wspólny ranking.
- Pojedynek do 2, 3 albo 5 wygranych.
- Robociki: 5 nowych plansz (razem 8), klasyczna oprawa 8-bit i wyścig przez sieć.
- Każda gra ma obrazek w oknie „Dodaj nowy” oraz instrukcję pod znakiem „?” na kafelku.

## 0.3.65 – 2026-12-26

- Nowe gry: Memory (pary z ikon albo z Twoich fiszek i słownika, solo lub we dwoje) i Wisielec.
- Nowa gra Robociki: poprowadź blaszane roboty do windy, dając im narzędzia (3 poziomy).
- Moduły nauki z katalogu można oceniać i komentować; opinie widać w katalogu i na stronie z modułami, a niestosowne można zgłosić.
- Zaktualizowane warunki i polityka prywatności – dodane zasady ocen i komentarzy.

## 0.3.64 – 2026-12-26

- Na komputerze nowe pole „Szukaj…” za zakładkami (⌘F / Ctrl+F): wyszukiwanie boxów po nazwie, typie i zawartości, we wszystkich przestrzeniach albo w bieżącej. Zakres ustawisz pod polem lub w Ustawieniach → Ogólne.
- Kliknięcie powiadomienia systemowego otwiera przestrzeń lub grupę i pokazuje kafelek, którego dotyczy.
- Monit AI: opis każdej nowości zaczyna się od prostego wyjaśnienia, czym jest to, o czym mowa.

## 0.3.63 – 2026-12-26

- „Otwórz w aplikacji” działa teraz tylko dla bezpiecznych typów plików (np. dokumentów, obrazów, nagrań i archiwów); pozostałe można pobrać.
- Otwierane i pobierane kopie z kafelka „Plik” są oznaczane jako pochodzące z internetu, więc system może ostrzec przed uruchomieniem.

## 0.3.62 – 2026-12-26

- Maile wysyłane przez TickDown (zaproszenia, przesyłki, egzaminy, linki) pokazują imię i adres nadawcy, a adresy stron wpisane w tytuły i wiadomości nie są w nich klikalne.
- Nikt nie może wyczerpać cudzego limitu wiadomości przez wysyłki, które i tak się nie udają.
- Typ konta Próbna dostaje tylko osoba, która zakłada konto z linku w mailu z modułami.
- Przesyłki modułów nauki czekające na odbiorców mają łączny limit wielkości – wycofanie albo odpowiedź odbiorcy zwalnia miejsce.
- Linki próbnej nauki pokazują wyłącznie próbkę nauki i mają limit zależny od typu konta.
- Ostatnio używane adresy udostępniania są osobne dla każdego konta i w przeglądarce znikają po wylogowaniu.

## 0.3.61 – 2026-12-26

- „Tylko u mnie”: takie elementy nie trafiają już do linków do podglądu, a elementy dodane lub przeniesione później do grupy czy stosu „tylko u mnie” nie trafiają na tablicę zespołu.
- Link do jednego boxa w przestrzeni Nauka udostępnia tylko ten box.
- Przed włączeniem współpracy tabela pokazuje wszystko, co zostanie udostępnione.
- Pomysły z załączonym układem publikują ustawienia, a treść tylko z zaznaczonych elementów, bez adresów e-mail.
- W przestrzeni zespołu bez prawa kopiowania nie można już wynieść treści linkiem do modułu ani przez „tylko u mnie”.
- Poprawiony błąd: wadliwa paczka nauki mogła blokować zapis i menu aplikacji.

## 0.3.60 – 2026-12-25

- Po osiągnięciu limitu konta pojawia się okno: przejrzyj Kosz, opróżnij Kosz albo poproś o inny typ konta.
- Monit AI: ta sama sprawa z wielu źródeł i kolejne odpowiedzi w tym samym wątku to jedna pozycja z listą „Także o tym”, także gdy nowe doniesienie przyjdzie przy późniejszym sprawdzeniu.
- Monit AI: na liście jest mniej szumu – pomijane są mało istotne informacje i stałe strony serwisów, a wpisy ze stron bez kanału RSS mają datę z adresu, jeśli tam jest.
- W nazwach i wiadomościach w mailach wysyłanych z TickDown adresy stron są zastępowane znakiem […].
- Wzmocnione zabezpieczenia kont, udostępniania i serwera.

## 0.3.59 – 2026-12-25

- Wzmocnione zabezpieczenia konta, wiadomości e-mail i zapisu danych na serwerze.
- Rejestracja bez zaproszenia: obowiązuje limit zakładanych kont; po jego przekroczeniu spróbuj ponownie później.
- Adres zapasowy: nowy link potwierdzający można wysłać po minucie, z limitem godzinowym i dziennym.
- Zaproszenia, wysyłanie modułów, egzaminy i gry: przy bardzo wielu wiadomościach może pojawić się komunikat o limicie.

## 0.3.58 – 2026-12-25

- Wzmocnione zabezpieczenia aplikacji i serwera.
- Eksport tabeli do CSV i jej kopiowanie: komórki zaczynające się jak formuła są osłaniane, żeby arkusz ich nie wykonał.
- Tłumacz online: obowiązuje limit znaków na minutę; przy bardzo dużym boxie może pojawić się komunikat o limicie.
- Monit AI: źródła sprawdzane osobno i odporniej na błędne kanały.

## 0.3.57 – 2026-12-25

- Nauka z AI: poprawiony błąd, przez który gotowy moduł nie wstawiał się na tablicę („course.course.ai”). Jeśli taki kafelek nadal czeka, kliknij „Wstaw ponownie”.
- Nauka z AI na koncie: modele Claude Opus 5.6 i Sonnet 5.6 zamiast 5.5.

## 0.3.56 – 2026-12-25

- Wersja web: wzmocnione zabezpieczenia serwera. W aplikacji nic się nie zmienia.

## 0.3.55 – 2026-12-25

- Monit AI: w Nowościach i Historii można zaznaczyć lub odznaczyć wszystkie wiadomości i skopiować wybrane – same tytuły albo tytuły z treścią.

## 0.3.54 – 2026-12-25

- Pliki potrzebne starszym wersjom boxa i wspólnych tablic nie są już usuwane przy sprzątaniu na serwerze – po przywróceniu wersji plik jest na miejscu. Wymieniony plik zajmuje miejsce na koncie, dopóki trzyma go któraś wersja.

## 0.3.53 – 2026-12-24

- Strony modułów i nauki mają nowy, wspólny układ: kategorie i filtry w panelu z boku, widok listy lub kafelków, wygodne menu na telefonie.
- Nowości są na pierwszym miejscu: nowe moduły i ostatnio dodane kursy.
- Strony modułów i nauki są dostępne po polsku, angielsku, niemiecku, francusku, włosku i hiszpańsku. Instrukcje i treść kursów w nowych językach są na razie po angielsku.

## 0.3.52 – 2026-12-24

- Liczniki: nowe ustawienia „Gdy czas minie” – własny dźwięk lub melodia dla każdego licznika i liczba powtórzeń, także dzwonienie, dopóki go nie wyłączysz (do 2 minut).
- Po upływie czasu może pojawić się duże okno z komunikatem: wyłącz, przypomnij za 5 minut albo zacznij od nowa.
- Możesz wpisać własny komunikat alarmu i wyłączyć powiadomienie systemowe dla wybranego licznika.

## 0.3.51 – 2026-12-23

- Strona modułów: można proponować nowe moduły, oceniać propozycje innych i śledzić ich los (także z aplikacji: Pomysły → Moduł).
- Strona modułów: „Moje sprawy” – Twoje testy, propozycje, zgłoszone błędy i obserwowane moduły w jednym miejscu.
- Strona modułów: „Powiadom mnie” o premierze modułu, liczba dodań i kanał nowości.
- Moduły dodatkowe: testerzy wersji testowych mogą zgłaszać błędy wprost z aplikacji i widzą odpowiedź zespołu.
- Regulamin i polityka prywatności uzupełnione o propozycje modułów, zgłoszenia błędów i powiadomienia.

## 0.3.50 – 2026-12-23

- Zaplecze: procedury odzyskiwania po awarii i dodatkowa kopia dokumentacji technicznej. Aplikacja działa bez zmian.

## 0.3.49 – 2026-12-23

- Moduły dodatkowe: część modułów może być dostępna od wyższego typu konta – lista w Ustawieniach pokazuje od którego.
- Moduły dodatkowe: można testować nowe wersje – dla wybranych modułów przełącznik „Wersje beta”.
- Strona modułów: udział w testach modułów; regulamin i politykę prywatności uzupełniliśmy o zasady testów.
- Strona modułów: kliknięcie zrzutu ekranu nie otwiera już osobnej strony z obrazkiem.

## 0.3.48 – 2026-12-23

- Konta testowe: nowa funkcja próbna „Szyfrowanie treści” (Ustawienia konta → Szyfrowanie plików) – treść kafelków trafia na serwer zaszyfrowana. Na pozostałych kontach nic się nie zmienia.
- Konta testowe: można zmienić hasło szyfrowania, wygenerować nowy klucz odzyskiwania i zablokować klucz na urządzeniu.
- Po zmianie hasła konta przez e-mail aplikacja przypomina, że zaszyfrowane pliki nadal wymagają hasła szyfrowania albo klucza odzyskiwania.

## 0.3.47 – 2026-12-23

- Więcej o TickDown: w Ustawieniach → Ogólne, na ekranie logowania, w menu i przy modułach są odnośniki do strony modułów i biblioteki nauki.
- Strony TickDown: można teraz przechodzić między stroną główną, stroną modułów i biblioteką nauki; na stronie głównej jest nowa sekcja „Dowiedz się więcej”.

## 0.3.46 – 2026-12-23

- Strona modułów: logowanie kontem TickDown i przycisk „Dodaj do TickDown” – aplikacja zapyta, czy pobrać moduł. Ze strony moduł dodasz tylko po zalogowaniu; bez konta pobierzesz go w Ustawieniach → Ogólne → Moduły dodatkowe.
- Moduły dodatkowe: gdy jest nowsza wersja, na kafelku pojawia się przycisk aktualizacji, a po zmianie wersji TickDown proponuje przeładowanie.

## 0.3.45 – 2026-12-23

- Ćwiczenia: nowy konfigurator – zaznaczasz na kręgosłupie odcinki, wybierasz potrzebę (rozluźnienie, mniej bólu, ruchomość, wzmocnienie), a potem częstość i długość. Aplikacja proponuje „Moją serię”.
- Ćwiczenia: nowe sylwetki – kobieta i mężczyzna, do tego dokładniejsze: obrys, kręgosłup z kośćmi i kreskowa.
- Ćwiczenia: nowy kafelek zaczyna od przycisku „Konfiguruj”. Nową wersję modułu pobierzesz po aktualizacji aplikacji.
- „Dodaj nowy”: nowa zakładka „Zdrowie” z lekami i ćwiczeniami.
- Strona modułów: poradnik (przestrzenie, synchronizacja, udostępnianie, kopie) i zrzuty ekranu.

## 0.3.44 – 2026-12-23

- Nowy moduł do pobrania „Ćwiczenia”: 24 ćwiczenia na kręgosłup w 7 obszarach (szyja, góra i dół pleców, mięśnie głębokie, biodra, przy biurku, całe plecy). Rysunek sylwetki z kierunkiem ruchu, seria krok po kroku i dziennik wykonanych serii.
- Ćwiczenia: plan z dniami i godzinami, przypomnienie o serii i wpisy w kalendarzu przestrzeni; mały kafelek pokazuje najbliższe ćwiczenie i godzinę. To ogólne ćwiczenia, a nie porada medyczna.
- Nowy kafelek „Wycena” (zakładka „Projekty”): kosztorys dla klienta z kategoriami, pozycjami, rabatem i VAT, w cenach netto, brutto albo obu. Koszt, marża i notatki są widoczne tylko dla autora.
- Wycena: podgląd dla klienta, wydruk i PDF, eksport do Excela, zapisane wersje z porównaniem i przywracaniem, kopia dla innego klienta oraz przypomnienie o końcu ważności.
- Własny serwer: opcjonalna strona modułów z opisami, instrukcjami i historią zmian (MODULES_DOMAIN, opis w dokumentacji).

## 0.3.43 – 2026-12-22

- Szyfrowanie plików (konta testowe): przed każdą wysyłką aplikacja sprawdza na koncie, czy szyfrowanie jest włączone, także na drugim urządzeniu; brak klucza na koncie wstrzymuje wysyłkę.
- Włączenie szyfrowania wymaga hasła konta, a hasło szyfrowania i klucz odzyskiwania muszą się od niego różnić. Wylogowanie usuwa odblokowany klucz z urządzenia.
- Dokładniejsze opisy: co jest szyfrowane, a co nie; ostrzeżenie przed wysłaniem zaszyfrowanych plików do AI; informacja przy wysyłaniu linku na e-mail i we wspólnych przestrzeniach.
- Moduły dodatkowe (Tańce, Gry, tłumacz offline): aplikacja instaluje tylko podpisane wersje zgodne z jej wydaniem.
- Własny serwer: szyfrowanie ustawień i kopii bazy oraz codzienna szyfrowana kopia (opis w dokumentacji wersji web).

## 0.3.42 – 2026-12-22

- Szyfrowanie plików (konta testowe): do wyboru hasło (min. 12 znaków), wygenerowany klucz odzyskiwania albo oba naraz. Klucz można zapisać jako plik .tdkey, skopiować, wydrukować na karcie albo pokazać jako kod QR (z ostrzeżeniem – bez zapisu obrazu); klucz trafia na konto dopiero po przepisaniu ostatniej grupy kodu. Okno hasła przyjmuje też klucz z pliku, zdjęcia lub PDF z kodem QR.
- Ustawienia konta: nowa kategoria „Szyfrowanie plików” z dużym oznaczeniem stanu (włączone / wyłączone / zablokowane), opisem zabezpieczenia i zaleceniami; brakujące hasło lub klucz można dopisać później (wymaga hasła konta).
- Ustawienia konta: nowa kategoria „Transfer plików” – kolejka wysyłki z postępem i powodem błędu, historia ostatnich wysyłek, „Wyślij teraz”, „Pokaż”, „Wymień plik” (kafelek zostaje, notatka i lista też) i „Usuń plik”.
- Nazwy plików są poprawiane przy dodawaniu: ogonki i znaki specjalne zamieniane na standardowe, limit 100 znaków, nazwy zarezerwowane w Windows z przedrostkiem.
- Poprawka wysyłki plików: „Wyślij teraz” przejmuje zawieszony bieg zamiast czekać do restartu.
- Monit AI: lista modeli AI ładuje się od razu także w kreatorze nowego Monitu.

## 0.3.41 – 2026-12-22

- „Dodaj nowy”: nowa zakładka „Narzędzia AI” (Monit AI, Konspekt, Moduł nauki, tłumacze); zakładki w nowej kolejności; okno otwiera się na ostatnio wybranej zakładce (na start – Narzędzia AI), a ostatnia zakładka „Struktura” zawiera nową grupę i przestrzeń.
- Monit AI: nowy kreator – kroki po lewej (temat i zakres, ustawienia, źródła, uruchomienie), ustawienia jako przyciski, własny język komunikatów, do 3 dodatkowych wyszukiwań źródeł przez AI, wybór modelu na dole okna; box powstaje dopiero po „Uruchom pierwsze sprawdzenie” i pokazuje postęp.
- Monit AI: okienko z nowymi wiadomościami (nowy poziom alarmu „wszystkich nowych”), przeczytane pozycje tylko wyszarzone, okno ustawień w tej samej kolejności co kreator.

## 0.3.40 – 2026-12-21

- Odtwarzacz: biblioteka z dysku – wskaż folder z muzyką (mp3, flac, m4a…), a utwory zostaną skatalogowane tylko na tym urządzeniu, bez wysyłania na serwer; postęp katalogowania na pasku. Przyciski „Wyślij zaznaczone / wszystkie na serwer”, ikony odróżniają utwory z dysku od tych na koncie.
- Odtwarzacz: zapis tagów ID3 w pliku MP3 po zmianie tagów (ręcznie lub automatycznie).
- Odtwarzacz: historia odtwarzania (moment pauzy i minuta utworu) oraz statystyki słuchania; audiobooki (oznaczane ręcznie) po pauzie dłuższej niż 5 minut wznawiają się 15 s wcześniej.
- Odtwarzacz: poprawiony dwuklik – odtwarzanie utworu w oknie biblioteki i otwieranie biblioteki z kafelka (także górna część).

## 0.3.39 – 2026-12-20

- Nowy box „Literatura”: zbieranie źródeł – adres strony, nazwa, miniatura i opis (w aplikacji na komputerze nazwa, opis i miniatura pobierają się ze strony).
- Odtwarzacz: jedna skórka TickDown; dwuklik nie zmienia już rozmiaru boxa.
- Odtwarzacz: pasek i znaczniki postępu dodawania plików i wysyłki na konto, z ponawianiem po błędzie.

## 0.3.38 – 2026-12-20

- Monit AI: pierwszy przegląd wybiera najważniejsze tematy z każdego źródła, a potem układa z nich ok. 20 pozycji (po 1–2 ze źródła); codziennie pokazuje najwyżej 10 nowych. Przyciski 👍 / 👎 przy źródłach zmieniają, ile pozycji z nich trafia do wyników. W Źródłach widać wynik ostatniego sprawdzenia każdego źródła i można ponownie przejrzeć historię.

## 0.3.37 – 2026-12-20

- Monit AI: wiadomości pochodzą teraz ze wszystkich wybranych źródeł, nie tylko z najbogatszego; strony bez kanału RSS też są czytane; źródła, które nie odpowiadają, są zgłaszane do wyłączenia. Po zakończeniu sprawdzenia dostajesz komunikat (także przy zamkniętym oknie), a najmniejszy kafelek pokazuje pasek oczekiwania.

## 0.3.36 – 2026-12-20

- Monit AI: pasek pokazuje, że serwer sprawdza źródła; możesz wybrać język komunikatów (polski / angielski / jak aplikacja); tytuły wiadomości mówią, czego dotyczą i której wersji, np. „PHP 8.3 – krytyczna podatność”. Nowy Monit przyjmuje nazwę od tematu zamiast numeru.

## 0.3.35 – 2026-12-20

- Naprawiono Monit AI w aplikacji na komputer: zapis ustawień i uruchomienie pierwszego sprawdzenia kończyły się komunikatem o niedostępnym serwerze.

## 0.3.34 – 2026-12-20

- Monit AI: do wyboru tylko tanie modele (Claude Haiku i Gemini Flash), bez trybu myślenia – niższy koszt raportów. Komunikaty i błędy są teraz widoczne także nad otwartymi oknami.

## 0.3.33 – 2026-12-20

- Monit AI: możesz wybrać model AI (albo zostawić automatyczny) i uruchomić pierwsze sprawdzenie źródeł od razu z okna Monitu.

## 0.3.32 – 2026-12-20

- Monit AI: przycisk „Wybierz wzorzec” znów otwiera okno z gotowymi wzorcami i ustawieniami zakresu.

## 0.3.31 – 2026-12-20

- Monit AI: nowy, pusty Monit od razu pokazuje wybór gotowych wzorców (cyberbezpieczeństwo, prawo, zdrowie, technologie, finanse, kariera, podróże, własny) – z opisami, na kafelku i w oknie. Po wyborze wzorca przechodzisz do wyboru źródeł.

## 0.3.30 – 2026-12-20

- Nowy kafelek **Monit AI** (zakładka „Narzędzia”, wymaga konta): podajesz zakres (np. cyberbezpieczeństwo) i szczegóły (Apple, Linux, nginx, PHP), a Monit sam dobiera źródła, sprawdza je cyklicznie i wybiera to, co ważne. Wpisy mają poziom ważności, streszczenie, „dlaczego to ważne” i zalecane działanie.
- Źródła proponuje AI, ale każdy adres jest sprawdzany; możesz je włączać, wyłączać i dodawać własne (tylko publiczne strony). Ponowny research podpowie nowe źródła i te, z których warto zrezygnować.
- Historia z regulowanym okresem, podsumowanie ostatniego miesiąca i pół roku przy pierwszym uruchomieniu, alarm o ważnych wiadomościach.
- Z wpisu utworzysz wydarzenie, termin, listę zadań albo notatkę.
- Gotowe zakresy: cyberbezpieczeństwo, prawo, zdrowie, technologie, finanse, kariera, podróże i własny.

## 0.3.29 – 2026-12-20

- Konta testowe: szyfrowanie plików na koncie (wersja próbna) – pliki są szyfrowane na urządzeniu hasłem szyfrowania, serwer nie widzi ich zawartości ani nazwy
- Ustawienia konta → E-mail i hasło: włączanie, odblokowanie i blokowanie szyfrowania plików (tylko konta testowe)
- Konta testowe: reset konta usuwa też pliki i klucz szyfrowania

## 0.3.28 – 2026-12-20

- Okno „Nowe wydarzenie” ma układ ustawień: kategorie (Ogólne, Termin, Szczegóły) po lewej, pola po prawej. Na telefonie bez zmian – jeden formularz.
- Konto testowe: „Resetuj zawartość konta…” nie jest już ograniczane do 6 razy na godzinę (limit zostaje na zwykłych kontach).

## 0.3.27 – 2026-12-19

- Kalendarz Google: synchronizacja nie wysyła już lekcji kursów nauki do Google. W Ustawieniach konta → Kalendarz Google nowy przycisk „Sprawdź pozostałości po lekcjach” pokazuje wydarzenia „N. Lekcja: …” wysłane dawniej i usuwa je po potwierdzeniu.

## 0.3.26 – 2026-12-19

- Harmonogram nauki → Lekcje w kalendarzach modułów: nowa sekcja pokazuje wydarzenia po usuniętych modułach nauki i usuwa je jednym kliknięciem.

## 0.3.25 – 2026-12-19

- Kalendarz Google: przycisk „Synchronizuj” w Ustawieniach konta – wysyła wydarzenia przestrzeni do jej kalendarza Google i przenosi je po zmianie kalendarza przypisanego do przestrzeni.
- Kalendarz Google: plan zajęć (kafelek „Studia”) trafia do Google jako osobne wydarzenia – każde zajęcia i egzamin. Zmiany w planie poprawiają wpisy, nowe terminy są dodawane, nieaktualne usuwane.
- Kalendarz Google: kafelki „Wydarzenie” synchronizują się w pełni – nowe, zmiany, przeniesienie do innego kalendarza oraz usunięcie (Kosz, zrealizowane).

## 0.3.24 – 2026-12-19

- Harmonogram nauki i lista kursów to teraz dwa osobne boxy: „Harmonogram nauki” (plan, karty losowania, tydzień) oraz nowy „Kursy” (wszystkie kursy ze statystykami: postęp, skuteczność, seria, minuty tygodnia)
- Nowe, graficzne ustawienia harmonogramu: karty trybów z ikonami, przełączniki, okrągłe przyciski dni, kafle „Omijaj”; nad listą kursów ikony „zaznacz wszystkie / żadne”
- Losowanie sugerowane: gdy inny kurs ma za sobą kilka lekcji, kursy jeszcze nieprzerabiane trafiają na początek
- Moduł nauki pokazuje datę utworzenia i – dla modułów z AI – z jakich materiałów powstał
- Poprawiony dwuklik na kafelkach: działa także po przerysowaniu kafelka, na harmonogramie nauki, boxie „Nauka” i kafelkach bez własnej obsługi (otwiera ustawienia)

## 0.3.23 – 2026-12-19

- Kalendarz Google: synchronizowane są tylko kalendarze z wybranym słowem w nazwie (domyślnie „tick”, np. „Praca tick”); pozostałe są na liście oznaczone jako pominięte.
- Zapis wydarzeń z TickDown do kalendarzy Google oraz alarmy TickDown także dla wydarzeń dodanych poza aplikacją.
- Domyślny kalendarz do zapisu i osobny kalendarz dla każdej przestrzeni; przycisk „Odśwież listę” kalendarzy.

## 0.3.22 – 2026-12-19

- Strona informacyjna aplikacji: https://info.tickdown.kurde.click/ (opis, pobieranie, historia zmian).
- Polityka prywatności i warunki korzystania – dostępne na stronie i w wersji online.
- Strona na GitHub Pages przekierowuje na nowy adres; sprawdzanie aktualizacji działa bez zmian.

## 0.3.21 – 2026-12-19

- Nowa przestrzeń zbiorcza „Today”: sama zbiera plany na dziś z innych przestrzeni, ma kafelek „Dziś” (najpilniejsze odliczanie, leki, lekcje, wydarzenia i zadania z limitami) i obszar „Today” w menu kafelka.
- Przestrzenie zbiorcze w panelu bocznym jako rząd ikon; Ustawienia → Ogólne: wybór przestrzeni środkowego przycisku menu telefonu.

## 0.3.20 – 2026-12-19

- Telefon: środkowy przycisk menu wg przeznaczenia, przełączanie przestrzeni ogólnych pod Notes, wybór zastosowań przy pierwszym uruchomieniu
- Panel boczny: ikonki udostępniania i ustawień przestrzeni działają tak samo (hover / zaznaczenie); nowe ikony archiwum

## 0.3.19 – 2026-12-18

- Archiwum pozycji także w listach czasu pracy, czasu wolnego, „W tygodniu”, „Weekend” oraz w liście studiów: strzałka w dół przy pozycji odkłada ją do archiwum listy.
- Archiwum można przeglądać w ustawieniach kafelka (kategoria „Archiwum”): przywracanie, usuwanie, nowa lista z archiwum.
- Ustawienia → Ogólne → „Czyszczenie archiwum”: co jaki czas (30–365 dni lub nigdy) znikają stare pozycje archiwum list i dni historii pracy.

## 0.3.18 – 2026-12-18

- Nowy box „Odtwarzacz”: własne pliki muzyczne (MP3, M4A, FLAC, OGG, WAV…), dodawane przyciskiem albo przeciągnięciem.
- Grupowanie według tagów (wykonawca, album, gatunek, rok), wyszukiwanie i własne listy odtwarzania; edycja tagów.
- Wygląd w stylu Winampa: equalizer 10-pasmowy, balans, wizualizacja i 5 skórek (klasyczna, srebrna, ciemna, jasna, neon) – wybór pod ikoną palety.
- Pełny odtwarzacz działa wprost w boxie (od wielkości 6×2), mniejsze wielkości to kompaktowy kafelek.

## 0.3.17 – 2026-12-18

- Telefon: pasek przestrzeni ma większy odstęp u góry, kropki pod paskiem, blednące brzegi i znacznik następnej tablicy przy krawędzi
- Telefon: submenu nagłówka z ikoną kółka i listą z opisami (układ, widok, pliki, wygląd urządzenia)
- Telefon: dłuższe animacje przełączania przestrzeni (520 ms, kafelki wchodzą kolejno)
- Komputer: zakładki przestrzeni nieużywane przez 24 godziny zamykają się same

## 0.3.16 – 2026-12-18

- Tłumacz offline: koniec z wiszącym „Tłumaczę…” – błędy i przekroczenia czasu silnika są zgłaszane z przyczyną; nieaktualne lub niekompletne moduły tłumacza odświeżają się automatycznie przed użyciem
- Okno tłumacza: ikony kopiowania mają teraz kolor tekstu (były czarne na ciemnym tle)

## 0.3.15 – 2026-12-18

- Moduły dodatkowe: moduł pobrany niekompletnie (brakujące pliki) jest teraz rozpoznawany jako „zmieniony” – można go pobrać ponownie, a tłumacz offline naprawia go sam

## 0.3.14 – 2026-12-18

- Tłumacz offline: niekompletne moduły językowe są naprawiane automatycznie (ponowne pobranie z postępem) zamiast błędu „module:absent”
- Okno tłumacza: przycisk „Zamknij” w wersji outline

## 0.3.13 – 2026-12-18

- Tłumacz offline: naprawiono wczytywanie silnika i modeli w aplikacji (błąd „Load failed”) – pliki modułów są czytane przez część natywną

## 0.3.12 – 2026-12-18

- Tłumacz offline: naprawiono uruchamianie silnika na urządzeniu (komunikat „nie uruchomił się”)
- Okno tłumacza (offline): panel „Moduły tłumacza” – stan modułów, postęp pobierania, Pobierz / Aktualizuj, „Sprawdź aktualizacje” i „Sprawdź pliki” (weryfikacja skrótów)
- Procent pobierania modułów widoczny także na kafelku; przy błędzie silnika pokazywana jest jego przyczyna

## 0.3.11 – 2026-12-18

- Nowy kafelek „Tłumacz online” (Narzędzia): tłumaczenie na serwerze (wymaga konta), 11 języków – polski, angielski, niemiecki, francuski, hiszpański, włoski, portugalski, holenderski, ukraiński, rosyjski, czeski – dowolna para
- Nowy kafelek „Tłumacz offline”: tłumaczenie na urządzeniu, bez internetu i bez wysyłania tekstu; silnik i każdy język pobierane osobno, na żądanie (Ustawienia → Ogólne → Moduły dodatkowe)
- Historia tłumaczeń, kopiowanie oryginału i tłumaczenia; dwuklik otwiera pełne okno tłumacza z historią pogrupowaną po dniach
- Menu kafelka „Przetłumacz…”: kopia boxa z przetłumaczoną zawartością (z języka, na język, silnik)

## 0.3.10 – 2026-12-18

- Telefon: pierwszy przycisk menu to teraz stałe „Przestrzenie” – otwiera ostatnio oglądaną przestrzeń; przesunięcie palcem w bok przełącza sąsiednie przestrzenie
- Przełącznik widoku telefon / komputer – ikonka przy nazwie aplikacji (konto testowe od razu, pozostali po włączeniu w Ustawienia → Ogólne)
- Ustawienia → Zaawansowane: dziennik diagnostyczny, rejestr błędów i raport błędu do skopiowania lub zapisania do pliku

## 0.3.9 – 2026-12-17

- Ustawienia na telefonie: nowy wygląd listy kategorii (ikony w ramkach, pole szukania na całą szerokość, większe odstępy) i arkusza szybkich ustawień, który poprawnie mieści się przy każdym poziomie detali.

## 0.3.8 – 2026-12-17

- Okno Udostępnianie: kategorie trybu (Do kogo / Zawartość / Parametry) w lewej kolumnie pod aktywnym trybem, a przycisk działania zawsze po prawej

## 0.3.7 – 2026-12-17

- Ustawienia na telefonie: szybkie przełączniki w arkuszu (powiadomienia, dźwięk, ciche godziny, ciemny motyw) oraz lista kategorii na pełnym ekranie z osobnym ekranem każdej kategorii

## 0.3.6 – 2026-12-17

- Nowy kafelek „Tańce”: 14 tańców (cha-cha, rumba, walc, tango, fokstrot, quickstep, samba, jive, salsa i inne), kroki partnera i partnerki na parkiecie, obroty pary, odtwarzanie krok po kroku, podkład muzyczny i ustawienia wyglądu z przyciskiem przywracania domyślnych.

## 0.3.5 – 2026-12-17

- Poprawki bezpieczeństwa konta i serwera: zmiana adresu zapasowego wymaga podania obecnego hasła (a właściciel dostaje o tym wiadomość na adres główny), zablokowane konto traci dostęp od razu, a limity zaproszeń, linków do podglądu, ponagleń w grach i przywracania z migawek są dokładniej pilnowane.
- Aplikacja na komputerze nie podąża już za przekierowaniami serwera kont, a pliki otwierane w programie systemowym trafiają do prywatnego folderu.

## 0.3.4 – 2026-12-16

- Link do gry dla gości: strona dopasowana do telefonu – plansza zajmuje dostępną wysokość i szerokość ekranu, nakładka startowa nie jest przycinana.
- Gość z linku widzi tylko przycisk „Start” (bez trybu „Graj z innymi”, który wymaga konta).

## 0.3.3 – 2026-12-16

- Link do gry dla osób bez konta: w oknie gry przycisk „Link dla gości” – gość gra w przeglądarce (solo albo z komputerem), a Ty ustalasz limit partii na osobę i łącznie oraz ważność linku (1–30 dni).
- Strona gościa z paskiem pozostałych partii i zaproszeniem do założenia konta; wygasłe i wycofane linki przestają działać.
- Okno „Link dla gości” pokazuje Twoje linki z zużyciem partii i pozwala je wycofać.

## 0.3.2 – 2026-12-16

- Gry w kafelkach: Wąż, Tetris, 2048, kółko i krzyżyk, 4 w rzędzie, warcaby, Saper, Piętnastka, Lights Out i Pong – solo, z komputerem, na jednym ekranie albo przez sieć (zaproszenie e-mailem, wyścig na tym samym ułożeniu).
- Nowa gra Klejnoty (match-3): grafika do wyboru – klasyczna 8-bitowa albo pełny kolor, animacje zamiany, łączenia i znikania rzędów, wyścig online.
- Nowa gra Bańki (strzelanie bańkami): linia wiodąca, celowanie myszą lub klawiaturą (← → z płynnym rozpędzaniem, Shift – dokładniej, spacja – strzał), grafika 8-bitowa lub pełny kolor, wyścig online.
- Pasek ikon gier w oknie gry w jednym rzędzie z przewijaniem w bok.

## 0.3.1 – 2026-12-15

- Nowa ikona aplikacji: kolorowy stoper rysowany jako wektor – ostra także w dużych rozmiarach (Dock, Finder, Android, PWA).
- Ustawienia → Ikona aplikacji: wybór ikony z miniatur, tryb Kolor / Jasny / Ciemny, gotowe gradienty tła i własny kolor.
- Ustawienia → Ikona w Docku: typ ikony, kolorystyka i kolor wskazówki wybierane z próbek, plakietka z licznikami.
- Alerty systemowe: czerwona kropka na ikonie w Docku, gdy aplikacja czeka na reakcję (zaproszenie, przesyłka, zmiany do decyzji, nowa wersja).

## 0.2.100 – 2026-12-15

- Edytor blokowy: nowy blok „Strona” – osobny dokument w dokumencie, z okruszkami, spisem stron w panelu i zapisem w Markdown. Można budować dokumenty wielostronicowe (strony w stronach).
- Edytor blokowy działa teraz bezpośrednio w boxie: na dużych kafelkach (6×2 i większych) cały edytor – pasek narzędzi, strony, szukanie, nawigacja – jest w kafelku, z automatycznym zapisem. Mniejsze kafelki zostają z podglądem i oknem po dwukliku.
- Gotowe, wypełnione dokumenty w kreatorze „Dodaj nowy” → Edytor blokowy: przegląd możliwości, zeszyt wielostronicowy, wiki zespołu, notatki z kursu, plan podróży, dziennik i plan tygodnia.
- Edytor blokowy: ikony jednokolorowe zamiast emoji, większe pola zadań, większe odstępy między wierszami na kafelku i w oknie.

## 0.2.99 – 2026-12-15

- Nowa ikona aplikacji: notes z piórem na fioletowym, wypukłym tle (3D).
- Ustawienia → Dock → „Wygląd ikony aplikacji”: 12 ikon do wyboru (notes z ołówkiem / pędzlem, planer, lista zadań, stoper, klepsydra, kafelki i inne). Domyślna ikona zostaje także po zamknięciu programu, pozostałe widać, gdy aplikacja działa.
- Nowe edytory: blokowy, szesnastkowy (hex) i czysty tekst.

## 0.2.98 – 2026-12-15

- Statystyki nauki: nowy przycisk „Statystyki” obok „Harmonogramów” w pasku przestrzeni. Okno pokazuje łącznie kursy, lekcje, czas nauki, skuteczność i serię dni (z wyborem okresu: 7 dni / 30 dni / od początku) oraz szczegóły wybranego kursu: lekcje ze stanem i wynikiem, tematy, rundy, egzaminy próbne i ostatnie sesje.

## 0.2.97 – 2026-12-14

- Edytor rysunku: narzędzia w poziomym pasku nad płótnem, przyciski (Tło, Zapisz jako…, Eksport, Zamknij) w stopce.
- Telefon: edytor na pełnym ekranie, narzędzia z jednego przycisku, osobne menu „Plik” (zapis wersji, tło, eksport) i zamknięcie.
- Eksport PNG z komentarzami (znaczniki i lista pod obrazem) albo sam obraz z dorysowanymi kreskami; kopiowanie obrazu i komentarzy jako tekstu.
- „Zapisz jako…” – zapis nowej wersji rysunku jako osobnego kafelka.
- W podglądzie obrazu i PDF nowy przycisk „Zrób korekty” – otwiera plik w edytorze rysunku.

## 0.2.96 – 2026-12-14

- Okno „Harmonogramy” ma układ jak Ustawienia: tytuł i wyszukiwanie u góry, kategorie po lewej, przyciski na dole po prawej.

## 0.2.95 – 2026-12-14

- Okno „Harmonogramy” zawiera tabelę pór lekcji wszystkich kursów (kolizje, zbiorcze czyszczenie i ustawianie cykli, usuwanie lekcji z kalendarzy). Kurs może mieć tryb „bez stałych pór”.

## 0.2.94 – 2026-12-14

- Okno „Harmonogramy” pokazuje listę. Na kafelku harmonogramu przycisk „Przenieś pod harmonogram” zdejmuje kursom własne godziny i oddaje je harmonogramowi.

## 0.2.93 – 2026-12-14

- Kafelek harmonogramu nauki pokazuje też własne pory lekcji kursów (te z kalendarza i przypomnień), także w trybie losowym.

## 0.2.92 – 2026-12-14

- Nowy przycisk „Harmonogramy” na przestrzeniach z modułem nauki: lista wszystkich harmonogramów nauki z ustawieniami, przejściem do kafelka i usunięciem do Kosza.

## 0.2.91 – 2026-12-14

- Okno Udostępnianie ma po lewej tryby Link, Udostępnianie i Inspiracja. W Linku i Udostępnianiu kroki to: Do kogo (pole z przeciąganiem pliku CSV, lista osób z dostępem i prawami), Zawartość, Parametry. Inspiracja to jeden krok.

## 0.2.90 – 2026-12-13

- Moduł nauki wygenerowany z AI dostaje krótki tytuł dotyczący zagadnienia (AI proponuje nazwę 1–3 słowa) zamiast długiego opisu tematu. Poprawki w udostępnianiu boxów.

## 0.2.89 – 2026-12-13

- Okno Udostępnianie: w „Linki / e-mail” i „Współpraca” widać teraz tabelę elementów do udostępnienia – pole wyboru, ikona i nazwa, typ oraz zawartość, jak w widoku listy tablicy.
- Link: odznaczone elementy (grupa razem z zawartością) nie trafiają do podglądu; nowe elementy wchodzą same.
- Współpraca: przed włączeniem odznaczone elementy zostają tylko u Ciebie; po włączeniu zaznaczenie decyduje, czy element jest na tablicy zespołu, czy „tylko u mnie”.

## 0.2.88 – 2026-12-13

- Ikonka „Udostępnij do wglądu” na kafelkach, które można pokazać innym (notatki, tabele, listy, kalendarz, projekty, odliczanie, materiały do nauki). Dane osobiste – leki, nagrania, czas pracy, postęp nauki – nie mają jej.
- Link do podglądu: możesz wybrać, które elementy mają w nim być. Odznaczenie grupy wyłącza też jej zawartość, a nowe elementy wchodzą do linku automatycznie.
- Statystyki tablicy nie są już udostępniane (w linku i w Inspiracji).
- Współpraca: nowa pozycja menu „Tylko u mnie” – element wspólnej przestrzeni zostaje tylko w Twoim koncie i znika z tablicy zespołu. „Pokaż na tablicy zespołu” przywraca go.

## 0.2.87 – 2026-12-13

- Nowe okno Udostępnianie (ikonka w wierszu przestrzeni): link do skopiowania albo wysłanie na e-mail z historią otwarć, współpraca i inspiracja z wyborem elementów oraz powiązań.

## 0.2.86 – 2026-12-13

- Dolny pasek (paleta) pokazuje teraz tylko najczęściej używane elementy: grupę, Gantta, statystyki, kalendarz, plik, Markdown, notatkę, karteczkę, listę do zrobienia, hasła przewijane, tydzień i godziny pracy.
- Ustawienia → Ogólne → „Elementy w palecie”: sam wybierasz, co widać w dolnym pasku, plus „Przywróć domyślne”. Pozostałe elementy dodasz z okna „Dodaj nowy”.
- Nowy kafelek „Rysunek i korekty”: płótno z piórem, zakreślaczem, strzałkami i kształtami, tło z obrazu lub PDF oraz numerowane komentarze z listą zadań.

## 0.2.85 – 2026-12-12

- Okno „Utwórz z AI” w układzie ustawień: kategorie po lewej (Ogólne, Materiał, Dni nauki, Dodatkowe i prompt), na dole model, Anuluj i Wygeneruj. To samo okno otwiera się z przycisku „Dodaj naukę z AI” i z plików lub grup plików.
- Pliki można upuścić w oknie: pojawiają się na tablicy jako kafelek pliku lub grupa, a na liście widać ich stan i postęp wysyłki.
- Nowa zakładka „Materiał”: rodzaj, ilość, miejsce wyniku, liczba poszczególnych elementów i obszary.
- „Dni nauki”: domyślnie bez przypisania lekcji; można wybrać własne dni albo dodać moduł do harmonogramu nauki (losowego lub ręcznego).
- Harmonogram nauki: usuwanie lekcji uruchomionych kursów z kalendarzy modułów (wszystkich lub wybranych), żeby nie dublowały się z kalendarzem przestrzeni.

## 0.2.84 – 2026-12-11

- Poprawka serwera: trasa strony egzaminu kolidowała z istniejącą trasą linków i PocketBase nie uruchamiał się po aktualizacji do 0.2.83.

## 0.2.83 – 2026-12-11

- Krótki egzamin z modułu nauki wysyłany do osób, także bez konta; wyniki w boxie

## 0.2.82 – 2026-12-11

- Wyszukiwanie po nazwie w oknie „Dodaj nowy” i „Nowa przestrzeń” (lupa w nagłówku); precyzyjniejsze i płynniejsze przeciąganie kafelków na tablicy.

## 0.2.81 – 2026-12-11

- Licznik zużycia: pod dużym procentem widać teraz procent dopełniający – przy „pozostałego czasu” ile upłynęło, przy „upływu” ile zostało.

## 0.2.80 – 2026-12-11

- Panel boczny: oko przy Home, Kalendarzu, Pracy, Prywatnych, Notes i Nauce ukrywa przestrzeń – zostaje mała ikonka nad „Home” (przytrzymanie – „Pokaż w panelu”). Menu przestrzeni ma submenu Udostępnianie i Zakładka. Liczniki: nowa opcja procentów w widoku pierścienia i paska – ile minęło, ile zostało, albo oba z wyróżnionym.

## 0.2.79 – 2026-12-11

- **Statystyki** (Ustawienia konta → Statystyki): korzystanie z aplikacji i tworzenie treści w przekroju tygodnia, miesiąca i roku – dni aktywne, czas w aplikacji, uruchomienia, utworzone, edytowane i usunięte elementy (wg rodzaju), ukończone lekcje oraz porównanie z poprzednim okresem. Zapisywane są wyłącznie liczniki dzienne (bez treści elementów), a na koncie synchronizują się między urządzeniami. „Wyczyść statystyki” zeruje je wszędzie.
- Przestrzenie zbiorcze „Praca” i „Prywatne” oraz obszary kafelków (menu kafelka → „Obszar”).

## 0.2.78 – 2026-12-10

- Okno „Dodaj nowy” uporządkowane według celu: Liczniki, Plan dnia, Kalendarz, Notatki, Narzędzia, Nauka, Projekty i Przestrzeń – zakładki z sekcjami, każdy rodzaj w jednym miejscu.
- W zakładce „Nauka” są teraz razem moduły z paczek, materiały do nauki (fiszki, testy, luki, pary, układanie) oraz studia, kursy, harmonogram nauki i licznik „Do lekcji”.
- Paleta na dole tablicy ma te same grupy co okno „Dodaj nowy”.
- 32 motywy kolorystyczne – 16 jasnych i 16 ciemnych, z przełącznikiem Jasne / Ciemne nad miniaturkami.
- Nowe ustawienie tła (Ustawienia → Kolorystyka → Tło): jednolite, średnie albo duże różnice.
- Czcionki zegara: do wyboru 10 – pięć szerokości Open Sans i pięć oryginalnych krojów.
- Biblioteka TickDown Learn: panel zarządzania modułami dla moderatorów (zacznie działać po aktualizacji serwera).

## 0.2.77 – 2026-12-10

- Biblioteka TickDown Learn (learn.tickdown.kurde.click): przycisk „Dodaj do TickDown” – logujesz się swoim kontem TickDown, a miejsce dla modułu wybierasz w aplikacji: przestrzeń Nauka, inna albo nowa. Hasło podajesz tylko w aplikacji. Zacznie działać po najbliższej aktualizacji serwera.
- Na stronie biblioteki widać, które moduły już masz, i można ułożyć listę od najczęściej dodawanych.
- Całe moduły z działu „Katalog” wczytasz po zalogowaniu się na konto; bez konta możesz je wypróbować na stronie biblioteki.
- Poprawka: na nowym koncie wybór zestawu startowego nie usuwa już modułu nauki przyjętego z linku.

## 0.2.76 – 2026-12-10

- Publiczna biblioteka modułów nauki „TickDown Learn”: strona z kategoriami, wyszukiwaniem, filtrami i opisem każdego modułu, po polsku i angielsku, także na telefonie. Ruszy pod adresem learn.tickdown.kurde.click po najbliższej aktualizacji serwera.
- „Wypróbuj” na stronie modułu: próbna nauka w przeglądarce bez zakładania konta – lekcje z dwóch tematów modułu, do 3 sesji dziennie.

## 0.2.75 – 2026-12-10

- Udostępnianie modułu nauki w katalogu: moduł publikujesz teraz na licencji CC BY 4.0 – każdy może go używać i zmieniać, podając autora. Informacja o tym jest w oknie zgłoszenia.
- Przygotowanie do publicznej biblioteki modułów nauki na osobnej stronie: kategorie, wyszukiwanie i wbudowane kursy po stronie serwera. Sama strona pojawi się w jednej z kolejnych wersji.

## 0.2.74 – 2026-12-09

- Nowy kafelek „Harmonogram nauki”: lekcje kilku kursów bez nakładania się – codziennie w oknie godzin, co kilka dni, po kolei, ręcznie albo jako karty do wyboru na dziś (z przyciskiem „Start” i „Losuj ponownie”). Uwzględnia zajęcia na studiach, wydarzenia z kalendarza i godziny pracy; czas lekcji mierzy sam.
- Większe kafelki harmonogramu pokazują obok planu statystyki kursów: postęp, skuteczność, serię dni i minuty z ostatniego tygodnia; 6×2 – plan na cały tydzień.
- Przestrzeń Nauka ma od razu harmonogram w trybie „karty do wyboru” ze wszystkich kursów – gotowy bez ustawiania; 2×2 przy 1–5 kursach, 2×4 od 6 kursów.
- Nowy licznik „Do lekcji” – odliczanie do najbliższej lekcji kursów przestrzeni; lekcje widać też w kalendarzu.
- Przestrzeń Nauka układa się sama: harmonogram i statystyki na górze, potem rozpoczęte kursy, nierozpoczęte i foldery; moduły z innych przestrzeni są zwykłymi kafelkami tej tablicy.
- Lekcję można odłożyć przyciskiem „Później” – kurs poczeka do następnej pory, rozpoczęta lekcja zostaje zapamiętana.
- Przestrzeń może mieć krótki opis widoczny obok nazwy nad tablicą.

## 0.2.73 – 2026-12-09

- Nowy wygląd kafelka modułu nauki: duży przycisk „Ucz się teraz” i okrągłe przyciski Pauza, AI i Ustawienia kursu; postęp jako pierścień z procentem; układ dopasowany do każdej wielkości kafelka (1×1, 2×1, 1×2, 2×2, 4×2, 2×4), stan kursu na dole na środku.
- Kafelki modułu 2×2, 4×2 i 2×4: w dymku kafelka do wyboru „Aktywność dzienna” – słupki nauki w bieżącym tygodniu (od poniedziałku do niedzieli; 4×2 – dwa tygodnie).
- Kurs bez postępu pokazuje, co zawiera: liczbę testów, fiszek, ściąg i innych materiałów.
- Nazwa modułu w jednym wierszu, skracana na małych kafelkach.
- Ustawienia boxu w menu kafelka mają nową ikonę koła zębatego (inną niż Ustawienia aplikacji), ustawienia kursu – ikonę kalendarza z zegarem.
- Link do modułu nauki pokazuje sam kafelek modułu na środku strony (4×2 na komputerze, 2×4 na telefonie).

## 0.2.72 – 2026-12-09

- Menu kafelka (prawy przycisk) uporządkowane: wszystkie ikony jednokolorowe i w jednym rozmiarze, bez pozycji dostępnych z kafelka (edycja, nazwa, typ, inspiracja, pomysł).
- Podmenu („Kopiuj jako”, „Przenieś do”, „Utwórz z AI”) otwierają się po najechaniu myszą – bez dodatkowego kliknięcia.
- Nowe pozycje „Udostępnij…” (zaproszenie do współpracy w przestrzeni albo wysłanie kopii modułu nauki) i „Wyślij link…” (link do podglądu modułu, grupy lub przestrzeni) – także w menu przestrzeni.
- „Utwórz z AI” zbiera w jednym miejscu materiał do nauki i podsumowanie z plików.
- Ustawienia grupy w nowym układzie: kategorie po lewej, parametry po prawej; grupa z plikami ma kategorię „Pliki”. Edycja modułu nauki otwiera ustawienia kursu.

## 0.2.71 – 2026-12-09

- Wysyłanie modułów nauki do konkretnej osoby: menu kafelka modułu → „Wyślij do osoby…” albo menu przestrzeni → „Wyślij moduły do osoby…”. Do 5 adresów naraz, z krótką wiadomością. Odbiorca dostaje kopię modułów – bez Twojego postępu i wyników.
- Odbiorca z kontem dostaje mail i powiadomienie w aplikacji, a potem wybiera, gdzie dodać moduły: przestrzeń Nauka, dowolna przestrzeń albo nowa (opcjonalnie w folderze „Od: …”). Przesyłka czeka 30 dni.
- Osoba bez konta dostaje mail z linkiem „Wypróbuj naukę”: przez 7 dni widzi zakres kursu i ma do 3 krótkich sesji dziennie – losowych, z wybranego tematu albo z pokazem wszystkich sposobów nauki. Konto założone z tym adresem od razu zobaczy przesyłkę.
- Link do podglądu całej przestrzeni Nauka pokazuje wszystkie jej moduły, każdy z osobnym kursem i postępem.
- Przestrzenie Nauka i Notes są osobiste – nie da się w nich włączyć współpracy; do wspólnej nauki służy zwykła przestrzeń z modułami.

## 0.2.70 – 2026-12-08

- Udostępnianie modułu nauki linkiem do podglądu na wybrany czas (np. tydzień): w ustawieniach przestrzeni → Linki wybierz moduł (🎓) w polu „Zakres”. W przestrzeni Nauka na liście są też moduły z innych przestrzeni.
- Odbiorca bez konta przerabia cały kurs – lekcje, powtórki, egzamin próbny – a jego postęp zapisuje się w jego przeglądarce do końca ważności linku. Twój postęp i wyniki nie są udostępniane.
- W podglądzie modułu przycisk „Pobierz moduł” zapisuje plik .tdlearn – wystarczy przeciągnąć go na tablicę w TickDown, żeby mieć moduł u siebie.

## 0.2.69 – 2026-12-08

- Układ tablicy automatyczny albo ręczny – przełącznik nad tablicą (obok ikonek kafelki / lista; na telefonie w nagłówku), osobno dla każdej przestrzeni i grupy. Układy automatyczne: najnowsze, najstarsze, dopasowanie do powierzchni (bez dziur), wg typu; w przestrzeni Nauka także układ „Nauka”.
- Ręczne ułożenie nie znika po włączeniu automatycznego – powrót do ręcznego przywraca je. Przeciągnięcie kafelka w układzie automatycznym przełącza na ręczny z bieżącym ułożeniem.
- Przestrzeń Nauka: na górze kafelek „Nauka” (aktywne kursy) i „Statystyki” na całą szerokość, niżej kursy rozpoczęte i nierozpoczęte – także moduły z innych przestrzeni jako kafelki tablicy (przeciągnięcie na folder odkłada moduł do folderu).

## 0.2.68 – 2026-12-08

- Przestrzeń Nauka – nowy układ: na górze kafelek „Statystyki” ze statystykami nauki (kursy aktywne, nierozpoczęte, opanowane, czekające na lekcję, postęp lekcji, najbliższa lekcja), pod nim kursy aktywne (najbliższa pora lekcji wyżej), niżej kursy nierozpoczęte, potem foldery.
- Przestrzeń Nauka: własne ułożenie kafelków (przeciągnięcie) albo dodanie folderu jest zapamiętywane osobno dla telefonu, przeglądarki i aplikacji na komputerze; przycisk „Układ automatyczny” przywraca domyślną kolejność.
- Przestrzeń Nauka: moduły z innych przestrzeni podzielone na „Kursy aktywne” i „Nierozpoczęte”.
- Poprawka: przycisk „Importuj” w oknie importu modułu nauki (plik `.tdlearn` upuszczony na tablicę) znów dodaje moduł.

## 0.2.67 – 2026-12-08

- Nauka – eksport modułu: „Zapisz jako paczkę…” zapisuje plik `.tdlearn` (jeden plik z całym modułem, łatwy do przesłania innej osobie).
- Nauka – import przez przeciągnięcie: plik `.tdlearn` upuszczony na tablicę otwiera okno „Import modułu nauki” z opisem modułu; po potwierdzeniu moduł trafia w miejsce upuszczenia albo do grupy, na którą upuszczono plik. „Zwykły plik” dodaje go jako kafelek „Plik”.
- Zakładka „Nauka” w oknie „Dodaj nowy”: przycisk „Wgraj plik” przyjmuje także pliki `.tdlearn`.

## 0.2.66 – 2026-12-08

- Synchronizacja: kafelek „Nauka” w przestrzeni Nauka nie wywołuje już okna „Zmiany do decyzji” („Nauka” ↔ „Learning”) na urządzeniu, które zaktualizowało się później – nazwa jest wspólna dla wszystkich urządzeń i wyświetla się w języku aplikacji.
- Telefon – Ustawienia konta → Zużycie: porównanie typów kont mieści się na ekranie – przyciski typów nad tabelą, widać jeden typ naraz (na start Twój).

## 0.2.65 – 2026-12-08

- Okno „Utwórz z AI”: nowe rodzaje ćwiczeń (słownik pojęć, prawda / fałsz, mapa pojęć, oś czasu) są teraz domyślnie zaznaczone także u osób, które generowały materiały wcześniej. Twój wcześniejszy wybór pozostałych rodzajów zostaje.

## 0.2.64 – 2026-12-08

- Nauka – podpowiedzi: przy pytaniach, lukach i zadaniach „Ułóż” krótka podpowiedź zwinięta pod treścią (rozwija się kliknięciem), a w lekcji także „Ściąga tematu”.
- Uzupełnianie luk: zamiast wpisywania odpowiedzi – wybór z kilku propozycji.
- Nowe ćwiczenia w modułach: prawda / fałsz z uzasadnieniem (klawisze P / F), oś czasu (układanie wydarzeń, daty po sprawdzeniu), mapa pojęć (pojęcie z kilkoma cechami) i słownik pojęć całego kursu.
- Kurs: powtórki rozłożone w czasie – błędne pytania i fiszki wracają po 1, 3 i 7 dniach; egzamin próbny – losowe pytania, limit czasu i wynik na końcu.
- Ustawienia kursu: nauka co N dni albo w wybrane dni miesiąca, wybór tematów do nauki, opis modułu (krótki i długi), autor, kategoria i długość kursu.
- Moduły nauki mają numer wersji („learn 0.04”) – paczka z nowszej wersji TickDown jest rozpoznawana i nie psuje się po wczytaniu.
- Moduł nauki można zapisać jako paczkę do pliku i zgłosić do katalogu materiałów (etap testowy); opublikowane moduły są w zakładce „Nauka” okna „Dodaj nowy” → Katalog.

## 0.2.63 – 2026-12-07

- Konto: nowe konto bez zaproszenia jest aktywne od razu po potwierdzeniu adresu e-mail (do 5 nowych kont na dobę – kolejne czekają na akceptację). Takie konto ma typ „Darmowa”: te same limity co Standard, bez generowania nauki z AI w TickDown – prompt można nadal skopiować do własnego czatu AI.
- Ustawienia konta → Zużycie: porównanie typów kont pokazuje też dzienny limit Nauki z AI (Standard 3, Rozszerzona 10, Zaufana 20 zapytań na dobę).
- Nowy kafelek „Nauka”: lista rozpoczętych kursów ze wszystkich przestrzeni – najbliższa lekcja na górze, stan, postęp, ▶ nauka, ustawienia i przejście do kursu. Przestrzeń Nauka dostaje go automatycznie.
- Tabela: sortowanie strzałką w nagłówku kolumny (liczby, daty, godziny, tekst) i numeracja Lp. – sortowanie po Lp. przywraca kolejność ręczną; numerację można dołączyć do kopii i eksportu.

## 0.2.62 – 2026-12-07

- Tabela: dwuklik w dowolnym miejscu kafelka (komórka, nagłówek, pasek, ramka) otwiera duże okno tabeli – jak w innych boxach z edytorem.
- Tabela: przy ręcznej zmianie szerokości kolumny kolumny po prawej dopasowują się do szerokości boxu, więc cała tabela się w nim mieści (po puszczeniu – optymalnie, z jak najniższymi wierszami).
- Tabela: zaznaczanie wielu komórek – przeciągnięciem, Shift + kliknięciem albo Shift + strzałkami; ⌘A (albo róg tabeli) zaznacza całą tabelę.
- Tabela: ⌘C / ⌘X / ⌘V na zaznaczonych komórkach – kopia wkleja się do Excela (komórki) i do Worda / e-maila (tabela z obramowaniem); wklejenie siatki z arkusza od rogu zaznaczenia, jedna wartość – do wszystkich zaznaczonych. Delete czyści zaznaczone komórki.

## 0.2.61 – 2026-12-07

- Tabela: dwuklik w kafelek (także w komórkę) otwiera większe okno edycji – od razu w tej samej komórce.
- Tabela: przyciski kopiowania obok siebie – „Excel” (komórki do arkusza), „Word” (tabela z obramowaniem do Worda i e-maila) i „MD” (tabela Markdown).
- Tabela: szerokość kolumn zmienia się przeciągnięciem krawędzi nagłówka i nie zmienia się w trakcie pisania – wiersze dopasowują wysokość do treści. Nowe przyciski „Równa szerokość kolumn” i „Rozmieść optymalnie” (szerokości dobrane tak, żeby wiersze były jak najniższe).
- Tabela: „+” w nagłówku kolumny dodaje nową kolumnę po prawej; większy uchwyt przesuwania kolumny.
- Tabela: menu (np. „Pobierz”) w oknie edytora jest już widoczne nad oknem i da się z niego wybierać.
- Tabela: wielkości kafelka 2×2, 3×2, 4×2, 5×2, 6×2 oraz 3×3, 4×3, 5×3, 6×3.

## 0.2.60 – 2026-12-07

- Telefon – nowe menu na dole: Start, Notes, Nauka, Kalendarz, Ustawienia. „Notes” zawsze otwiera przestrzeń Notes, „Nauka” – przestrzeń Nauka. Na innej przestrzeni przycisk „Start” pokazuje jej ikonę i nazwę, a dotknięcie wraca do przeglądu przestrzeni.
- Telefon: aplikacja pamięta, gdzie ją zostawiono (przestrzeń albo przegląd) i po ponownym uruchomieniu tam wraca. Wybór przestrzeni po kliknięciu nazwy w nagłówku wysuwa się od góry.
- Przestrzeń Nauka: moduły z innych przestrzeni można odkładać do folderów tej przestrzeni (ikonka folderu na kafelku modułu) – własny układ katalogów nauki, a moduł zostaje w swojej przestrzeni.
- Kalendarz: kafelek studiów z synchronizacją pokazuje osobne warstwy „Zajęcia” oraz „Egzaminy i kolokwia” – każdą można wyłączyć.
- Studia: pozycje z terminem na liście kafelka studiów tworzą kafelki „Termin” na tablicy i w kalendarzu; z nazwą przedmiotu w treści – z ikoną tego przedmiotu.
- Kilka kafelków naraz: ⌘ / Ctrl / Shift + kliknięcie albo „Zaznacz” w menu kafelka, a potem „Zgrupuj w folder”, przeniesienie, kopia albo usunięcie zaznaczonych.
- Menu grupy: „Rozgrupuj” – zawartość wraca poziom wyżej, folder znika.

## 0.2.59 – 2026-12-06

- Nowy kafelek „Licznik zużycia”: ile czasu zostało (albo upłynęło) z okresu – tygodnia, miesiąca, 7 dni, sesji 5 h – liczonego od początku okresu albo od własnego momentu startu. Może liczyć dwa okresy naraz, np. sesję 5 h oraz tydzień. Na kafelku 1×1 i 2×2 krótszy okres jako pierścień, pasek, czas albo bateria, dłuższy – mniejsza informacja; na 2×1 i 1×2 oba obok siebie w różnych kolorach. Sesja kończy się powiadomieniem, „Nowa sesja” zaczyna ją od teraz.
- Nowy kafelek „Przelicznik IP”: adres z maską → maska, adres sieci, broadcast, pierwszy i ostatni host, liczba hostów – dziesiętnie i binarnie. Podział na podsieci, VLSM, zakres → CIDR, IPv6 i ostrzeżenia o adresach, które mogą sprawiać kłopoty.
- Kalkulator ma formę prostą: cyfry i cztery działania, większe przyciski, bez taśmy – przełącznik w polu wyniku.
- Foldery z własną ikoną pokazują ją na środku folderu, a pod nią zawartość. Nowe ikony tematyczne (nauki ścisłe, humanistyczne, technika, biznes, sztuka, sport, życie codzienne) – w oknie grupy i przy przedmiotach studiów.

## 0.2.58 – 2026-12-06

- Studia: foldery przedmiotów powstają od razu po dodaniu kafelka (kreator, paleta, zestaw, import pliku .ics) – nie trzeba już zapisywać planu.
- Okno planu studiów – nowa kategoria „Przedmioty”: wszystkie przedmioty i ich foldery w jednym miejscu. Dla każdego przedmiotu: folder tak / nie, stan folderu, Otwórz, Przywróć z Kosza albo Nowy folder; zbiorczo – wszystkie z folderem / bez folderu.
- Foldery przedmiotów mogą leżeć na tablicy obok kafelka albo razem w jednym folderze „Przedmioty” – tablica zostaje uporządkowana.

## 0.2.57 – 2026-12-06

- Plan studiów: każdy przedmiot ma własną ikonę i kolor – wspólne dla wszystkich zajęć o tej samej nazwie (np. wykład i ćwiczenia). Przy zapisie planu obok kafelka powstaje folder przedmiotu w jego ikonie i kolorze – na notatki, pliki i listy (można to wyłączyć w oknie planu → Ogólne).
- Kalendarz na kafelku „Studia” pokazuje 5 godzin, resztę przewija się; raz na godzinę bieżąca godzina ustawia się na 1/3 wysokości. Nowa wielkość 4×4 – plan z około 10 godzinami w widoku, także poza dniem zajęć. Kafelek 2×2 ma nowy układ „kalendarz dnia”.
- Za nazwą przedmiotu w kalendarzu: data egzaminu lub kolokwium, a gdy go nie ma – najbliższe wydarzenie z folderu przedmiotu, jego status, postęp list do zrobienia albo liczba elementów folderu.
- Nowy kafelek „Status” (1×1, jak folder): ikona stanu – kliknięcie zmienia krok, kolor kafelka to ramka ikony. Zestawy: Światła (OK, uwaga, zagrożenie), Zatwierdzenie, Priorytet, Postęp i Etap pracy.

## 0.2.56 – 2026-12-06

- Kafelek „Studia” 4×2: plan zajęć pokazuje tylko potrzebne dni – przy studiach stacjonarnych dni tygodnia (pn–pt, sobota i niedziela tylko z zajęciami), przy niestacjonarnych weekend zjazdu (piątek tylko z zajęciami).
- Nad planem przełącznik „Tydzień / Dzień” („Zjazd / Dzień” przy studiach niestacjonarnych) – widok jednego dnia pokazuje zajęcia z godzinami, salą i prowadzącym. Wybór zapamiętuje kafelek, jest też w oknie planu → Ogólne.
- Strzałki ‹ › przechodzą do poprzedniego / następnego tygodnia, najbliższego zjazdu z zajęciami (weekendy bez zjazdu są pomijane) albo dnia z zajęciami; kliknięcie daty wraca do dziś.

## 0.2.55 – 2026-12-06

- Import i eksport plików iCalendar (.ics) dla kafelków „Kalendarz” i „Studia”: w menu kafelka, w ustawieniach kalendarza i w oknie planu studiów. Eksport planu studiów zapisuje wszystkie zajęcia (z salą), kolokwia i egzaminy – do otwarcia w innym kalendarzu.
- Import planu z uczelni: z nazw wydarzeń rozpoznawane są przedmiot, rodzaj zajęć (wykład, ćwiczenia, lektorat…) i sala, a zajęcia układają się same w zjazdy weekendowe albo zajęcia co tydzień (brakujące terminy jako odwołane). Egzaminy i kolokwia trafiają do planu jako osobne terminy albo oznaczenie zajęć.
- Przed importem: zmiana nazw przedmiotów, scalanie podobnych nazw (podpowiedzi przy literówkach i innym zapisie), pomijanie wybranych, a także sprawdzenie pliku – powtórzone, minione i nakładające się wydarzenia, wydarzenia bez nazwy i inne uwagi. Podgląd pokazuje plan, który powstanie.
- Plik .ics przeciągnięty na tablicę otwiera okno importu – do nowego lub istniejącego kalendarza albo planu studiów, a jako jedna z opcji: dodanie jako zwykły plik.

## 0.2.54 – 2026-12-06

- Nowy kafelek „Studia” (liczniki): plan zajęć studiów stacjonarnych i zaocznych. Zajęcia z godzinami, salą i prowadzącym, powtarzane co tydzień (lub co 2–4 tygodnie) w wybrane dni między datami albo w wybrane weekendy zjazdów. Egzaminy i kolokwia jako osobne terminy albo jako oznaczenie konkretnych zajęć.
- Kafelek „Studia” w czasie zajęć: 1×1 – bieżące zajęcia z odliczaniem do końca albo godzinami (zamiana po najechaniu lub w ustawieniach), 2×1 – bieżące i kolejne zajęcia, 2×2 – plan dnia albo bieżące zajęcia z listą do zrobienia, 4×2 – tydzień zajęć i listy „Studia” / „Poza studiami”. Poza dniem zajęć – data albo czas do najbliższych zajęć; na 2×2 i 4×2 także czas do najbliższego egzaminu lub kolokwium.
- Zajęcia, egzaminy i kolokwia mogą pojawiać się w kalendarzu przestrzeni – wybór przy dodawaniu kafelka i później w jego ustawieniach. Nowa przestrzeń z zestawów „Nauka” (uczeń, student, egzaminy, języki) dostaje od razu kafelek studiów z kalendarzem.
- Powiadomienia o początku zajęć, przerwie i końcu dnia zajęć.

## 0.2.53 – 2026-12-06

- Nowy kafelek „Tabela” (Notatniki): kolumny i wiersze edytowane wprost na kafelku, przeciąganie wierszy i kolumn, sortowanie i zamiana kolumn z wierszami. Wiersz podsumowania liczy sumę, średnią, minimum, maksimum, medianę albo liczbę wartości. Import i eksport: CSV, TSV, JSON, Markdown, HTML i Excel (import także ODS); wklejanie fragmentu arkusza wprost do komórek.
- Telefon: dotknięcie ikony lub nazwy przestrzeni u góry otwiera listę przestrzeni do szybkiego przełączenia – jako lista z ikonami i nazwami albo jako miniatury tablic.
- Telefon: na końcu nagłówka przestrzeni przełącznik kafelki / lista (widok listy działa teraz także na telefonie) i ikonka „Pliki”, która otwiera okno z plikami.
- Na każdej przestrzeni pod ostatnim kafelkiem zawsze zostaje jeden pusty wiersz z „+ Dodaj nowy” – także przy wielu kafelkach na komputerze.
- Poprawka: przy wielu zakładkach pasek zakładek nie nachodzi już na przełącznik kafelki / lista i przełącznik okna mini.

## 0.2.52 – 2026-12-05

- Przestrzeń Nauka: nowy przycisk „Nauka” w panelu bocznym pod „Notes”. Na jej tablicy dodajesz moduły nauki i grupy z modułami, a nad tablicą widać moduły nauki ze wszystkich pozostałych przestrzeni – kliknięcie otwiera moduł w jego przestrzeni. Przycisk można ukryć w Ustawieniach → Ogólne.
- Listy do zrobienia – archiwum: strzałka w dół przy pozycji odkłada ją (z podpunktami) do zwijanego „Archiwum” pod listą. Z archiwum pozycję można przywrócić, usunąć, utworzyć z całego archiwum nową listę albo usunąć wszystko naraz. Pozycje w archiwum nie liczą się do postępu listy.
- Szersze zakładki przestrzeni i więcej miejsca między zakładkami a przełącznikiem kafelki / lista.

## 0.2.51 – 2026-12-05

- Przestrzeń jako lista: przełącznik kafelki / lista za paskiem zakładek. Lista pokazuje drzewo (foldery rozwijane strzałką), sortuje po własnej kolejności, nazwie, typie albo zawartości, a każdy wiersz ma kolor boxu, ikonkę palety i te same ikonki co kafelek (ustawienia, historia, Kosz).
- Lista: przeciąganie wierszy – zmiana kolejności, wrzucanie do folderu, wyciąganie z podfolderu poziom wyżej, także na ścieżkę nad tablicą i do panelu bocznego.
- Kolor dominujący widoczny na kafelkach: pasek w kolorze boxu, ułożony zależnie od stylu przestrzeni (z lewej, u góry albo z prawej).
- Folder 1×1: nazwa u góry z lewej, zakładka folderu z prawej, miejsce na kolory na dole. Nowa grupa powstaje jako folder 1×1, grupa z kilku przeciągniętych plików – 2×1.
- Pliki: kafelek pojawia się od razu po przeciągnięciu, z paskiem postępu wysyłki, informacją „Czeka na wysłanie” i przyciskiem „Ponów”, gdy wysyłka się nie uda; grupa pokazuje postęp plików w środku.
- Pliki: ostrzejsze miniatury dopasowane do wielkości i proporcji kafelka; gdy dobrej miniatury nie ma – ikona rodzaju pliku. Do wyboru miniatura albo ikona – dla kafelka, przestrzeni albo całej aplikacji. Dymek z pełną nazwą pliku.
- Ustawienia konta → Zużycie: liczba dzisiejszych zapytań „Nauka z AI” i dzienny limit.

## 0.2.50 – 2026-12-04

- Nauka z AI z plików: naprawione generowanie z większych plików (np. PDF z wykładem) – serwer odrzucał materiał dłuższy niż kilkanaście tysięcy znaków.
- Czytelniejsze komunikaty błędów generowania: za duży materiał, brak sieci albo numer odpowiedzi serwera zamiast ogólnego „Nie udało się wygenerować paczki”.

## 0.2.49 – 2026-12-04

- Pliki: zaznaczanie kilku kafelków „Plik” (⌘ / Shift + kliknięcie) i menu dla zaznaczonych – przenieś, kopiuj, okno „Pliki”, nauka z AI, do Kosza.
- Menu kafelka: nowe podmenu „Przenieś do” i „Kopiuj do” (przestrzenie i foldery, „Więcej…” – okno wyboru); okno „Pliki” – przycisk „Kopiuj do…”.
- Folder: grupa 1×1 wygląda jak ikonka folderu z liczbą elementów i szybkim wyborem koloru.
- Ustawienia konta → Zużycie: czytelniejsze paski (wartości równo z nazwami, limity bez paska w osobnej grupie) i nowa kolumna „Kopie, historia i zapis” – wszystkie limity typu konta są teraz widoczne.
- Nauka z AI z plików PDF: zamiast ogólnego „Nie udało się wygenerować paczki” aplikacja pokazuje powód od dostawcy modelu oraz osobne komunikaty dla nieprzyjętego pliku i za dużego materiału.

## 0.2.48 – 2026-12-04

- Kliknięcie nazwy konta w panelu bocznym (na telefonie – Ustawienia → konto) otwiera Ustawienia konta. Kolejne konta są tam zakładkami na górze: kliknięcie przełącza konto, „＋ Dodaj konto” dodaje następne.
- W Ustawieniach konta nowe kategorie: „Wyloguj” oraz „Ekran główny” – tu wybierasz, czy przycisk „Ekran główny” pokazuje wszystkie przestrzenie, czy od razu wybraną. Ekran główny domyślnie pokazuje kafelki wszystkich przestrzeni.
- Na telefonie ekran główny ma dwa widoki: małe kafelki (domyślnie) i lista.
- Na telefonie obok nazwy przestrzeni u góry jest ikonka palety – zmiana wyglądu przestrzeni (styl, motyw, czcionka).
- Kalendarz na telefonie zajmuje cały ekran, bez opisu i ramki; przestrzenie wybierasz w jednym wierszu ikon zamiast kilku linii.
- Nauka na telefonie: okno lekcji na cały ekran, a na dole menu nauki – postęp lekcji, powrót do aplikacji, ustawienia, „Później”, „Pomiń” i „Dalej”. Poprawka nieczytelnego, pionowego tekstu w trakcie lekcji.

## 0.2.47 – 2026-12-04

- Wersję web możesz zainstalować jako aplikację: Ustawienia → Ogólne → „Zainstaluj aplikację” (na telefonie – Ustawienia w menu na dole). TickDown otwiera się wtedy we własnym oknie z ikoną na ekranie głównym albo w Docku, bez paska adresu, także bez internetu. Na iPhonie i iPadzie aplikacja podpowiada: Udostępnij → „Do ekranu początkowego”; w Safari na Macu: Plik → „Dodaj do Docka”.
- Zainstalowana aplikacja aktualizuje się sama, tak jak strona – nowa wersja pobiera się w tle, a dymek proponuje odświeżenie.
- Pasek systemu na telefonie przyjmuje kolor tła wybranego motywu.
- Poprawka: na telefonie pozycje w arkuszu ustawień (Ustawienia aplikacji, Ustawienia konta, Wyloguj) znów działają.

## 0.2.46 – 2026-12-04

- Praca bez internetu w wersji web: po pierwszym wejściu aplikacja zapisuje swoje pliki w przeglądarce i otwiera się bez sieci – także po zamknięciu przeglądarki i odświeżeniu strony. Możesz dalej pracować i uczyć się, a zmiany zostaną wysłane na konto po powrocie internetu.
- Nowa wersja aplikacji na serwerze instaluje się w tle – dymek „Jest nowa wersja” proponuje odświeżenie.
- Pasek statusu pokazuje stan połączenia: „Offline”, liczbę zmian czekających na wysłanie albo wysyłanie; na telefonie – mała plakietka nad menu na dole.
- Nauka na dwóch urządzeniach (np. telefon i komputer bez internetu) nie gubi już postępu: ukończone sesje, wyniki, rundy i podejścia do testów z obu urządzeń łączą się po synchronizacji, a trwająca lekcja nie miesza się z drugą.
- Podglądy PDF i dokumentów Office, zapis nagrań do MP3 oraz wbudowane kursy działają także bez sieci.

## 0.2.45 – 2026-12-03

- Notatka głosowa – nowy kafelek w zakładce „Notatniki” okna „Dodaj nowy” i w palecie: krótkie nagrania z mikrofonu w jednym boxie. Nagrywasz czerwonym przyciskiem na kafelku, odsłuchujesz, zmieniasz nazwę (kliknięcie w nazwę), usuwasz i pobierasz jako plik audio – w formacie nagrania (M4A / WebM), MP3 albo WAV. Nowe nagranie dostaje w nazwie datę i godzinę.
- Długość nagrania i liczba nagrań zależą od typu konta: Próbna – 10 s, 2 w boxie, 10 na koncie; Standard – 30 s, 5, 20; Rozszerzona – 1 min, 10, 50; Zaufana – 5 min, 20, 100. Nagrania w Koszu też się liczą. Limity widać w Ustawieniach konta → Zużycie.
- Nagrania synchronizują się z kontem tak jak pliki. Aplikacja na macOS przy pierwszym nagraniu zapyta o dostęp do mikrofonu.

## 0.2.44 – 2026-12-03

- Nowa zakładka „Praca” w oknie „Dodaj nowy”: Karta pracy – zadanie jak w zespole IT, marketingu czy projektowania. Ma osobę odpowiedzialną, osoby powiązane, opis, priorytet, termin i oś czasu: otwarcie, każda zmiana, kolejne wpisy, termin i zamknięcie. Status zmienisz jednym kliknięciem na kafelku. 10 gotowych schematów z szablonem opisu: nowa funkcja, błąd, dług techniczny, wydanie, incydent, kampania, artykuł, media społecznościowe, projekt UI / UX i identyfikacja wizualna.
- Lista osób przestrzeni: osoby, z którymi udostępniasz przestrzeń, pojawiają się na niej same, pozostałe dopisujesz (imię, rola, e-mail). Karty pracy wybierają osoby z tej listy, a przy każdej osobie widać liczbę jej otwartych kart. Kopia listy zabiera tylko osoby dopisane.
- Kanban: kafelek z zadaniami w kolumnach – dowolne elementy przestrzeni i jej grup. Karty przeciąga się między kolumnami i łączy w grupy (te same co na wykresie Gantta); odhaczona lista, zrealizowane wydarzenie czy zamknięta karta pracy same trafiają do „Zrobione”. Kolumny, limity WIP i układ ustawisz w oknie Kanbana.
- Okno edytora notatników (karteczka, notatka, Markdown, „Dane”, arkusz obliczeń) – dwuklik w kafelek: numery wierszy, znajdź i zamień, wcięcia, ukryte znaki, podgląd obok, cofnij / ponów, pasek stanu.
- Markdown na kafelku edytuje się jak zwykły tekst sformatowany – formatowanie skrótami, w trakcie pisania (np. „# ” to nagłówek) i z menu „/”; kod Markdown – w oknie edytora.
- Kafelek pliku pokazuje początek treści (tekst, kod, Markdown, tabele CSV, JSON, YAML, XML); podgląd pliku Markdown ma zakładki Podgląd / Tekst.
- Ikonka „Aa” zmienia wielkość czcionki od razu dla całego typu kafelków.

## 0.2.43 – 2026-12-03

- Ustawienia → Diagnostyka: dziennik diagnostyczny pomagający ustalić, dlaczego znikają pozycje list (listy do zrobienia, zakupy, „Czas pracy” / „Czas wolny”, „W tygodniu” / „Weekend”) przy pracy na kilku urządzeniach. Zapisuje każde zniknięcie pozycji z przyczyną (zmiana na tym urządzeniu, wersja z konta i urządzenie, które ją zapisało, rozliczenie listy, cofnięcie), wysyłkę wersji z mniejszą liczbą pozycji i konflikty. Dziennik zostaje na urządzeniu; można go skopiować albo zapisać do pliku.
- Okno zmian do decyzji: przy każdej pozycji zwijana sekcja „Diagnostyka” – wersje na urządzeniu i na koncie, urządzenie, które zapisało wersję z konta, liczby pozycji list i pozycje brakujące po każdej stronie, z kopiowaniem.

## 0.2.42 – 2026-12-03

- Czas pracy i Tydzień / weekend: układ kafelka zależy od wielkości – 1×1 i 2×2 to sam zegar (lista pod ikonką na pasku), 4×2 – zegar po lewej i lista po prawej, 2×4 – zegar u góry i lista pod spodem. Nowy licznik czasu pracy ma od razu 4×2 z listą, także przy zegarze analogowym ze schematów.
- Logowanie z wyborem „Scal”: historia pracy i lista prac z komputera nie znikają już, gdy ta sama przestrzeń jest na koncie – wpisy z obu stron łączą się w jedną listę i jedną historię.
- Telefon: przycisk przestrzeni w menu na dole pokazuje jej nazwę, np. „Notes”.

## 0.2.41 – 2026-12-02

- Historia boxu we wspólnych przestrzeniach: okno boxu → „Historia” pokazuje do 20 poprzednich wersji z 30 dni, a przy każdej – kto ją zapisał. Nowa wersja powstaje po przerwie w edycji, co 10 minut pisania i po zmianie przez inną osobę. Przywrócić wersję albo zrobić z niej nowy box może osoba z prawem edycji.

## 0.2.40 – 2026-12-02

- Wspólne przestrzenie: po dołączeniu nie ma już pytania o sposób połączenia listy prac – od razu są dwie listy, „Zespół” i „Moja”, z przełącznikiem w nagłówku.
- Przy pozycji listy prac: strzałka w dół / w górę przenosi ją do drugiej części listy (Czas pracy ↔ Czas wolny, W tygodniu ↔ Weekend), a we wspólnej przestrzeni strzałka w prawo przenosi ją z listy zespołu na Twoją, w lewo – z Twojej na listę zespołu.
- Rozmiar czcionki (mała / średnia / duża) osobno dla list, list przy czasie pracy i tygodniu, notatek oraz danych, obliczeń i podglądu plików. Zmienisz go ikonką „Aa” na kafelku (dla całego typu w tej przestrzeni), w ustawieniach przestrzeni albo w Ustawieniach → Wygląd – dla całej aplikacji lub wybranej przestrzeni.
- Kafelek Markdown bez paska przycisków formatowania – formatujesz skrótami (⌘B, ⌘I, ⌘K), w trakcie pisania i menu „/”.
- Puste pole tablicy reaguje tylko na napis „+ Dodaj nowy”, a nie na kliknięcie w dowolne miejsce pola.

## 0.2.39 – 2026-12-02

- Historia boxu: w ustawieniach każdego boxu nowa zakładka „Historia” z poprzednimi wersjami – podgląd różnic, przywrócenie albo kopia jako nowy box obok. Nowa wersja powstaje po przerwie w edycji, co 10 minut pisania, po dużej zmianie naraz i po zmianie na innym urządzeniu. Liczba wersji zależy od typu konta (Standard 2, Rozszerzona 5, Zaufana 10); możesz ją zmniejszyć w Ustawieniach konta → Migawki.
- Bezpieczniejsza synchronizacja: zapis oparty na starszej wersji (np. z karty otwartej od kilku dni) nie nadpisze już nowszych zmian na koncie – aplikacja najpierw pobiera nowszą wersję i łączy zmiany.
- Kilka kart TickDown w jednej przeglądarce nie cofa już sobie nawzajem wpisów.
- Puste pole tablicy: kliknięcie w dowolne miejsce pola otwiera okno „Dodaj nowy”, nie tylko kliknięcie w napis.
- Rozmiar czcionki list (mała / średnia / duża) – dla całej aplikacji albo dla wybranej przestrzeni; szybka zmiana ikonką „Aa” w menu kafelka listy.
- Wspólne przestrzenie: pozycje listy prac przeniesiesz strzałką między listą zespołu a swoją listą.

## 0.2.38 – 2026-12-02

- Nowa przestrzeń „Notes” – miejsce na kilka list i notatek pod ręką, przygotowane do korzystania na telefonie. Na start ma cztery moduły: listę do zrobienia, zakupy, karteczkę i notatkę. Na komputerze jej tablica to wyśrodkowana kolumna czterech kafelków – tak jak na telefonie. Dawna przestrzeń „mobile” nazywa się teraz Notes.
- Panel boczny: pod „Kalendarzem” nowy przycisk „Notes” (gdy przestrzeni jeszcze nie ma – tworzy ją). Oba przyciski możesz ukryć w Ustawieniach → Ogólne → Panel boczny.
- Licznik czasu pracy: lista dzieli się teraz na „Czas pracy” i „Czas wolny” (zamiast Dziś / Później); pierwsza jest część pasująca do bieżącej pory i do niej trafiają nowe pozycje.
- Synchronizacja: gdy z urządzenia znika naraz kilka elementów albo cała przestrzeń bez przejścia przez Kosz (np. po nadpisaniu danych starszą kopią), aplikacja pyta, czy usunąć je też z konta, czy przywrócić – zamiast od razu kasować je na wszystkich urządzeniach.

## 0.2.37 – 2026-12-01

- Listy wymienne mają jeden przełącznik w stałym miejscu: lista zespołu / moja (wspólne przestrzenie), W tygodniu / Weekend (licznik tygodnia) oraz – w oknie listy – Wszystkie / Dziś / Później i Wszystkie / W tygodniu / Weekend. Nowa pozycja trafia do wybranej części listy, a przełącznik nie przesuwa się przy zmianie listy.
- Nauka – nowy notatnik „Ułóż”: zdanie ze słów albo kroki procesu we właściwej kolejności (kliknięciem albo klawiszami 1–9).
- Nauka – kurs w rundach: po przejściu całej ścieżki widać wynik; poniżej progu zaliczenia (domyślnie 85%) zaczyna się kolejna runda, po wymaganej liczbie zaliczonych rund kurs jest opanowany. Próg, liczbę rund, poziom i pomijane rodzaje ćwiczeń ustawisz w nowym oknie ustawień kursu (także z okna lekcji).
- Nauka – „Nowy z AI” / „Poziom wyżej”: nowy moduł generowany na podstawie obecnego – łatwiejszy, na tym samym poziomie albo trudniejszy.
- Paczki nauki: ściąga całego kursu (sesja „Podsumowanie” na końcu ścieżki) i „Wiadomość dnia” – krótka ciekawostka zmieniana raz na dobę.
- Nauka z klawiatury: w teście litery a–d wybierają odpowiedź, Enter zatwierdza i przechodzi dalej; w parach – litera i cyfra.

## 0.2.36 – 2026-12-01

- Wspólne przestrzenie: lista prac licznika czasu pracy (i tematy licznika tygodnia) przechodzi teraz do zespołu. Każda osoba poza właścicielem najpierw widzi listę zespołu wyszarzoną i wybiera „Użyj tej listy” albo „Własna lista” – zmienisz to później przełącznikiem w nagłówku listy. Spóźnienia, nadgodziny, historia i raporty są dostępne dla każdego członka zespołu i pozostają osobiste; do historii trafiają tylko pozycje, które odhaczyłeś sam.
- Wspólne przestrzenie: kafelki „Termin” (z terminów pozycji list) i miniatury plików nie znikają już u innych osób.
- Telefon: nowe menu na dole – Start, Przestrzeń (przy pierwszym uruchomieniu powstaje przestrzeń „mobile” z listą do zrobienia), Nauka (moduły ze wszystkich przestrzeni), Kalendarz i Ustawienia. Poziom detali Małe / Średnie / Duże pokazuje 4, 3 albo 2 kafelki w szerokości ekranu; pod ostatnim kafelkiem zawsze jest wiersz „Dodaj nowy”.
- Układ ekranu (ekran główny, panel boczny, siatka, poziom detali) jest zapamiętywany na koncie osobno dla telefonu, przeglądarki i aplikacji – drugi telefon czy komputer tego samego rodzaju od razu wygląda tak samo.

## 0.2.35 – 2026-11-30

- „Inspiracja” licznika „Limit na okres” wymienia teraz także autora pomysłu – licznika złośliwości (10 dziennie, ale 30 w miesiącu), od którego wszystko się zaczęło.

## 0.2.34 – 2026-11-30

- Nowy licznik „Limit na okres”: ile razy na dzień, tydzień, miesiąc albo rok – np. 3 rozciągania dziennie albo 4 uśmiechy na tydzień. Własny temat, ikonka, ilość i częstość, a do tego opcjonalny drugi limit łączny (np. 10 złośliwości dziennie, ale 30 w miesiącu). Kliknięcie ikonki na kafelku zużywa jedną sztukę, kliknięcie zużytej ją oddaje; po powiązaniu z listą każda nowa pozycja zdejmuje jedną sztukę sama. Na start 15 gotowych propozycji – sportowych, biurowych i z życia codziennego.
- Ustawienia konta → Beta info: numer wersji, co nowego i sprawdzanie aktualizacji w jednym miejscu. Na Macu można raz ustawić stały podpis aplikacji – wtedy po aktualizacji system nie pyta ponownie o dostęp do pęku kluczy.
- Kalendarz Google rzadziej sięga do pęku kluczy (odświeżanie dostępu nie zapisuje go za każdym razem), więc po aktualizacji jest mniej pytań systemu.
- Ponowne uruchomienie po aktualizacji na Macu czeka, aż poprzednia wersja się zamknie – nigdy nie działają dwie naraz.
- W menu kafelka i przestrzeni strzałka podmenu „Kopiuj jako” jest teraz po prawej stronie.

## 0.2.33 – 2026-11-30

- Nowy box okazjonalny – świąteczny: animacja do wyboru (Mikołaj, tańczące renifery, Zielony zrzęda) z tłem pasującym do animacji albo w kolorach motywu i odliczanie do Wigilii lub Bożego Narodzenia; w święta kafelek składa życzenia. Format 1×1 i 2×2 – animacja z licznikiem, 4×2 – animacja i lista przygotowań do świąt. Do świąt aplikacja przypomni o nim oknem, w którym można od razu dodać go do wybranej tablicy.
- Nowe notatniki: „Obliczenia” (każdy wiersz to obliczenie z wynikiem obok – zmienne, procenty, suma, czas jak 17:30 − 8:15 i daty jak „dziś + 14 dni”) oraz „Kalkulator” z klawiaturą i taśmą ostatnich wyników.
- Nowy notatnik „Dane” dla plików CSV, JSON, XML, YAML, TOML, INI i .env: sprawdza poprawność (błędy z numerem wiersza), formatuje według standardu, zamienia między formatami, pokazuje podgląd jako tabelę albo drzewo i zapisuje do pliku.
- Podgląd plików z danymi na kafelku „Plik”: JSON, YAML, TOML, XML i INI jako rozwijane drzewo z wyszukiwaniem, CSV, TSV i iCalendar jako tabela z sortowaniem i filtrem.
- Markdown jak w Notion: formatowanie w trakcie pisania, menu „/”, skróty klawiszowe nagłówków, tabele z edycją wierszy i kolumn oraz zwijane nagłówki.
- Pasek menu na Macu: nowe układy menu – kafelki najbliższych liczników albo „Dziś” z listą zadań z godzin pracy, do wyboru styl kafelków (lista, dwie kolumny, duży kafelek).
- Migawki po zmianie typu konta na niższy znikają dopiero w terminie kolejnej migawki pełnej, a w Ustawieniach konta widać, kiedy to nastąpi.

## 0.2.32 – 2026-11-29

- Kafelek „Wydarzenie” w nowym układzie: mniejsza ilustracja, pod nią duże odliczanie do początku (w trakcie – do końca), a niżej przyciski: wycisz alarm, zrealizowane (wydarzenie znika z kalendarza, można je przywrócić), zmiana terminu w dymku z kalendarzem (jak przy pozycji listy) i stos.
- Stosy wydarzeń: „Złóż w stos” zbiera wszystkie wydarzenia z tablicy w stos automatyczny – najbliższe na wierzchu, minione i zrealizowane na spodzie, a nowe wydarzenia z tej tablicy dołączają same. Wydarzenie upuszczone na inne tworzy osobny stos.
- Kafelek stosu wydarzeń pokazuje 2–3 ilustracje ze strzałkami – wybrane wydarzenie się powiększa, pod nim widać jego termin, odliczanie i przyciski.
- Ustawienia stosu (wydarzenia i karteczki): tabela z ikoną, nazwą, terminem i polem wyboru – zaznaczone są w stosie, odznaczone zostają poza nim; „Złóż wszystkie” i „Rozłóż”. Karteczki też mają ikonkę „Złóż w stos”.
- Generowanie z AI: od razu po „Wygeneruj” obok plików pojawia się kafelek „Generowanie AI” z czasem i postępem; gotowy materiał zajmuje jego miejsce, a błąd można ponowić z kafelka.
- Aplikacja na Maca instaluje aktualizacje sama – „Zainstaluj” w powiadomieniu o nowej wersji pobiera ją i uruchamia aplikację ponownie (działa od tej wersji wzwyż).
- Nowa zakładka Ustawienia → Powiadomienia i alarmy: głośność i powtórzenia dźwięku alarmu oraz ciche godziny (bez dźwięku i powiadomień systemowych).
- Ikony: nowy styl „Kolorowe” (kolorowe emoji) obok jednokolorowych i białych na kolorowym tle, do tego własny kolor ikon.
- Ustawienia konta uporządkowane w zakładki: Zużycie (z porównaniem typów kont), E-mail i hasło (zmiana hasła i adresu e-mail, adres zapasowy do odzyskiwania konta), Pliki (zajęte miejsce wg typów plików), a także Kalendarz Google i Pomysły użytkowników. Skróty klawiszowe mają własną zakładkę w Ustawieniach.

## 0.2.31 – 2026-11-29

- „Utwórz z AI”: nowa opcja „Wyślij całe pliki” – PDF-y i obrazy trafiają do modelu w oryginale, więc AI widzi też układ stron, tabele, wykresy i skany. Domyślnie wyłączona; okno uprzedza o większym zużyciu.
- Generowanie z AI na serwerze obsługuje teraz także modele OpenAI (ChatGPT) – obok Claude i Gemini.
- Naprawiono odczyt tekstu z PDF-ów: poprawnie odczytany dokument nie kończy się już komunikatem o błędzie.

## 0.2.30 – 2026-11-28

- Plik przeciągnięty na inny plik tworzy grupę – oba pliki trafiają do niej, a grupa staje w miejscu pliku docelowego.
- Nowe okno „Utwórz z AI” dla plików: przed generowaniem wybierasz język wyniku, poziom, zakres materiału (ściąga, fiszki, test, luki, pary), jego ilość, model AI i miejsce wyniku – grupa obok plików albo nowa przestrzeń. Bez konta skopiujesz prompt do dowolnego czatu AI i wkleisz odpowiedź w tym samym oknie.
- Podsumowanie z pliku albo grupy plików (menu kafelka, okno pliku, okno „Pliki”): streszczenie (krótkie, średnie albo szczegółowe), harmonogram jako wykres Gantta, wydarzenia do kalendarza oraz podział ról i obowiązków – zaznaczasz, co ma powstać.
- Harmonogram z podsumowania tworzy nową przestrzeń Gantta albo grupę Gantta obok plików – z etapami, zadaniami w dniach roboczych, powiązaniami i kamieniem milowym; datę początku projektu możesz podać sam.
- Aplikacja na Maca rzadziej prosi o dostęp do pęku kluczy po aktualizacji.

## 0.2.29 – 2026-11-28

- Pliki na tablicy: przeciągnij plik z dysku na tablicę – powstaje kafelek „Plik” z miniaturą; kilka plików naraz albo folder trafia do nowej grupy, plik upuszczony na grupę – do niej. Pliki dodasz też z palety („Plik”).
- Podgląd pliku po kliknięciu kafelka: obrazki, wideo, dźwięk, tekst i kod (z wyszukiwaniem), PDF (strony i wyszukiwanie), Word (.docx i .doc), Excel i CSV (arkusze jako tabela), PowerPoint (każdy slajd w przybliżeniu), dokumenty OpenDocument i spis plików ZIP.
- Z okna podglądu plik zapiszesz w Pobranych albo otworzysz w swoim programie (aplikacja na komputer; programów i skryptów TickDown nie otwiera).
- Na Macu miniatury i podgląd także dla starszych formatów (.ppt, .xls), plików Keynote, Pages i Numbers – przez systemowy Szybki podgląd.
- Pliki na koncie TickDown: trafiają na serwer i są dostępne na każdym Twoim urządzeniu – na innym urządzeniu plik pobiera się dopiero przy otwarciu. Limity zależą od typu konta (największy plik i miejsce na pliki – Ustawienia konta).
- Plik jak każdy element: wiersz wykresu Gantta, pozycja na liście do zrobienia (kliknięcie otwiera podgląd), przy pliku notatka albo lista – w kafelku 4×2 po prawej, w oknie podglądu albo jako osobny kafelek.
- Okno „Pliki”: wszystkie pliki z przestrzeni i Kosza w jednym miejscu – sortowanie po nazwie, rozmiarze i strukturze, wyszukiwanie, ile miejsca zajmują; zaznaczone przeniesiesz, zgrupujesz, dodasz do listy albo usuniesz.
- Nauka z AI z plików: z PDF, dokumentów i prezentacji utworzysz materiał do nauki (menu kafelka pliku lub okno „Pliki”).

## 0.2.28 – 2026-11-28

- Cofnij / Ponów: ⌘Z i ⇧⌘Z (także w menu Edycja) cofają i przywracają ostatnie 10 zmian na tablicach – przeniesienie, usunięcie, edycję, nowe elementy.
- Kopie zapasowe: przestrzenie wyeksportujesz do pliku `.tickdown` (opcjonalnie zaszyfrowanego hasłem) i wczytasz z powrotem – jako dodatek albo w miejsce obecnych.
- Migawki: konto TickDown zapisuje kopie stanu na serwerze; w Ustawieniach konta zobaczysz, co się zmieniło, i przywrócisz całość, wybrane przestrzenie albo kopię obok.
- Kosz opróżnia się sam według typu konta – najpierw elementy najstarsze.
- Pomysły: nowa zakładka w Ustawieniach – zgłoś pomysł na układ, nowy rodzaj kafelka albo treść, dołącz swój układ, oddaj gwiazdkę cudzym pomysłom i wypróbuj załączony układ u siebie.
- Listy do zrobienia: lista wewnętrzna – pozycja może być osobną listą (postęp n/m, kliknięcie przenosi do niej); kafelek upuszczony na listę staje się pozycją-linkiem; nowa lista ma trzy punkty startowe.
- Termin pozycji listy wybierzesz w nowym dymku z dużym kalendarzem miesiąca – wybór zapisuje się sam.
- Kalendarz wszystkich przestrzeni: przyciski przestrzeni u góry pokazują lub ukrywają wydarzenia wybranych przestrzeni.
- Wykres Gantta ma więcej wielkości kafelka (od 3×2 do 5×4).
- „Kopiuj jako” → „Obrazek” (aplikacja na macOS): kafelek trafia do schowka jako obraz PNG.
- Inspiracja: opisy autorów mogą być poprawiane bez czekania na nową wersję aplikacji.

## 0.2.27 – 2026-11-27

- Kalendarz: nowy przycisk „Kalendarz” w panelu bocznym (pod „Ekran główny”, który ma teraz ikonę domku) otwiera kalendarz wszystkich przestrzeni na cały ekran. Domyślnie widok tygodnia; doszedł widok roku – 12 miesięcy na jednym ekranie, dni z wydarzeniami oznaczone kropką, kliknięcie dnia lub miesiąca otwiera jego widok. Widok roku mają też duże kafelki kalendarza (6×2 i większe).
- Ekran główny pokazuje już tylko przestrzenie. Duże kafelki: liczby obok mniejszego podglądu tablicy; małe kafelki: najbliższy koniec i postęp list; widok listy: statystyki przestrzeni w jednej linii.
- Na dole ekranu głównego i kalendarza pasek statystyk wszystkich przestrzeni – taki jak na tablicy.
- Przyciski usuwania wyglądają jak pozostałe przyciski, bez jaskrawego czerwonego tła.
- Karteczki: nowa karteczka ma domyślnie wielkość 1×1 i kolor inny niż karteczki już leżące na tablicy.
- „Kopiuj jako”: termin pozycji listy podany samą datą pokazuje właściwy dzień.

## 0.2.26 – 2026-11-27

- „Kopiuj jako” w menu kafelka i przestrzeni: Markdown albo tekst sformatowany (wkleja się z formatowaniem do edytorów tekstu i poczty). Każdy rodzaj kopiuje się po swojemu: listy z polami do odhaczania i terminami, testy i luki z kluczem odpowiedzi, fiszki i Gantt jako tabela, kalendarz jako plan widocznego tygodnia lub miesiąca. Kalendarz i wydarzenie można też skopiować jako iCalendar.
- Kalendarz: wklejenie zawartości do innego kalendarza dopisuje wydarzenia zamiast zastępować dotychczasowe; kopiowane są też kafelki „Wydarzenie” z tej przestrzeni. Do kalendarza można wkleić tekst iCalendar.
- Inspiracja: przy każdym module i rodzaju przestrzeni widać, kto podsunął pomysł i jak moduł się zmieniał (menu kafelka lub przestrzeni → „Inspiracja…”, kreator, zestawy startowe, Ustawienia → Ogólne). Po zalogowaniu można wysłać autorowi podziękowanie – dostanie maila.

## 0.2.25 – 2026-11-27

- Nauka z AI: w panelu bocznym pod „Dodaj nowy” nowy przycisk „Dodaj naukę z AI” – otwiera od razu okno paczki nauki z promptem dla AI. Gdy na serwerze nie ma jeszcze kluczy do modeli, zamiast wyboru modelu pojawia się zapowiedź „Wkrótce” – prompt nadal można skopiować do dowolnego czatu AI.
- Karteczki: w lewym dolnym rogu 6 kolorów do szybkiej zmiany papieru, tytuł tą samą czcionką co na innych kafelkach, krótsza nazwa domyślna („Notka 1”). Karteczkę upuszczoną na inną karteczkę układa się w stos – przeglądasz go strzałkami ‹ ›, a „Rozłóż stos” w menu kafelka rozkłada go z powrotem.
- Kalendarz 4×2 i 6×2 w widoku miesiąca: po lewej miesiąc, po prawej lista wydarzeń; kliknięcie dnia pokazuje listę od tego dnia.
- Terminy pozycji list do zrobienia pojawiają się na tablicy jako kafelki „Termin” i w kalendarzu; w ustawieniach przestrzeni nowa sekcja „Terminy”.
- Licznik tygodnia ma listę tematów „W tygodniu” / „Weekend” z historią i raportem; w historii pracy pozycje „Dziś” i „Później”.
- Usunięte elementy trafiają do Kosza (razem z zawartością grup) i można je stamtąd przywrócić. Sprawy konta i Kosz są w osobnym oknie „Ustawienia konta”.
- Pasek menu: ikony liczników i przestrzeni takie jak w aplikacji – jednokolorowe albo kolorowe.
- Wersja web uruchamia się szybciej – od razu z kopii na urządzeniu, bez czekania na serwer.

## 0.2.24 – 2026-11-26

- Nauka z AI (faza testowa): w oknie „Prompt dla AI” zalogowane konto może wybrać model – Claude albo Gemini – i kliknąć „Wygeneruj”. Paczka nauki powstaje na serwerze TickDown i sama się wczytuje, bez kopiowania promptu i wklejania odpowiedzi.
- Generowanie ma dzienne limity. Gdy limit się wyczerpie, aplikacja pokazuje „Brak limitów w tym okresie” i odlicza, za ile się odnowi; model wraca na listę sam.
- Generowanie można zostawić w tle – okno da się zamknąć, a gotowa paczka trafi do okna paczek.

## 0.2.23 – 2026-11-26

- Panel boczny: szerokość zmienisz, przeciągając kreskę podziału (dwuklik przywraca domyślną); przy przestrzeni ikonka udostępniania – w kolorze, gdy przestrzeń jest wspólna; bez liczb elementów przy nazwach
- Udostępnianie (dawniej „Zespół”): nowa ikona i paski limitów – wspólne przestrzenie, osoby w przestrzeni, dołączone przestrzenie
- Pod nazwą aplikacji w panelu bocznym widać wersję („beta · v…”)
- Nowe konta (faza beta): po potwierdzeniu adresu krótka ankieta dla administratorów; konto czekające na akceptację może poprosić o zaproszenia
- Rejestracja z zaproszeniem: konto staje się aktywne po kliknięciu linku w mailu – osoba zapraszająca dostaje wiadomość o aktywacji
- Zaproszenia: link aktywacyjny możesz skopiować albo wysłać sam (np. komunikatorem), a na liście widać, czy osoba założyła konto i czy jest ono już aktywne

## 0.2.22 – 2026-11-26

- Zaproszenia do konta: gdy serwer nie zdoła wysłać maila, aplikacja mówi to wprost zamiast „Wysłano” – zaproszenie zostaje ważne
- Liczba dostępnych zaproszeń odświeża się po otwarciu Ustawień – nowe zaproszenia przydzielone przez administratora widać bez ponownego logowania

## 0.2.21 – 2026-11-25

- Zespół: zaproś osoby do przestrzeni jako edytorów albo czytelników – wszyscy widzą te same elementy, a zmiany pojawiają się u innych po chwili (ustawienia przestrzeni → Zespół)
- We wspólnej przestrzeni listy łączą się po pozycjach, alarmy każdy włącza sobie sam, a historia pracy, wyniki nauki i potwierdzenia dawek zostają prywatne
- Kosz i historia wspólnej przestrzeni: przywrócisz elementy usunięte lub nadpisane przez innych w ostatnich 30 dniach; leki udostępniasz dopiero po zgodzie, kopiowanie poza przestrzeń włącza właściciel
- Link do podglądu: pokaż tablicę albo grupę osobie bez konta – tylko do odczytu i do wybranej daty, treść zaszyfrowana; lista linków z liczbą otwarć, przedłużaniem i unieważnianiem (ustawienia przestrzeni → Linki)
- Ta sama zawartość na komputerze i w przeglądarce: zmiany z obu miejsc łączą się same, a gdy ten sam element zmieniono w dwóch miejscach, okno „Zmiany do decyzji” pokazuje różnice – zostawiasz jedną albo obie wersje
- Logowanie z pracą lokalną: wybierasz, które przestrzenie połączyć z kontem, na miniaturach tablic
- Typ konta i limity widać na pasku statusu i w Ustawieniach → Konto
- Przypomnienia w jednym oknie: kilka zaległych spraw (lekcje, dawki, listy) zamiast wielu okienek; okno leków pokazuje też niepotwierdzone dawki z ostatniej doby
- Moduły nauki: kurs z paczki to grupa z własnym kursem – kilka modułów na jednej tablicy
- Przestrzeń przeciągnięta w panelu bocznym na inną staje się w niej grupą
- Ikony jednokolorowe jako domyślne (kolorowe – Ustawienia → Wygląd), krótkie dźwięki w fiszkach i testach (można wyłączyć)
- Okno aplikacji przesuniesz także za nagłówek otwartego okna i panel boczny; dwuklik powiększa okno

## 0.2.20 – 2026-11-24

- Szybsze logowanie: z nowego urządzenia lub nowej sieci (np. z telefonu) nie trzeba już czekać do 15 sekund
- Wersja web: po stuknięciu „Zaloguj” od razu widać, że trwa logowanie, a potem wczytywanie danych konta; gdy serwer nie odpowiada, pojawia się komunikat i „Spróbuj ponownie”
- Wersja web startuje szybciej, szczególnie w sieci komórkowej; na telefonie okno logowania ma większe pola i przyciski i nie przesuwa się, gdy chowa się klawiatura
- Okno logowania przy pierwszym uruchomieniu aplikacji na komputerze: logujesz się albo wybierasz „Pracuj lokalnie”; 5 kolorów panelu logowania do wyboru
- Przycisk „Dodaj konto” po lewej, nad nazwą użytkownika
- Czas pracy: przyciski „Spóźnienie”, „Nadgodziny” i „Raport” są zawsze pod ręką – w pracy, po pracy i w dni wolne
- Czas pracy: na poziomym kafelku obok zegara lista prac (do wykonania i wykonane); można ją też pokazać jako osobny kafelek
- Terminy w listach do zrobienia: dzień i opcjonalnie godzina, z kolorem „po terminie”, „dziś”, „jutro”
- Wersja web na telefonie: tablica w 3–4 kolumnach, menu na dole ekranu

## 0.2.19 – 2026-11-23

- Konto TickDown w aplikacji: zaloguj się tym samym kontem co w wersji web, a tablice, listy, notatniki i archiwum będą takie same na komputerze i w przeglądarce
- Przy pierwszym uruchomieniu nowej wersji wybierasz: zaloguj się, załóż konto albo korzystaj lokalnie – konto można dodać później
- Zakładanie konta w aplikacji i w przeglądarce: po potwierdzeniu adresu e-mail konto zaczyna działać, gdy zaakceptuje je administrator; osoba z zaproszeniem ma konto od razu
- Zaproszenia: jeśli masz przydział, zaprosisz znajomych z Ustawienia → Konto (link ważny 14 dni)
- Kilka kont na jednym urządzeniu – panel konta po lewej, nad Ustawieniami: lista kont, przełączanie, praca lokalna; każde konto ma osobne dane
- Gdy konto ma już dane, przy pierwszym otwarciu na komputerze wybierasz: pobierz z konta, wyślij dane z komputera albo połącz – praca lokalna zostaje nietknięta
- Bezpieczeństwo: wylogowanie po 14 dniach nieużywania i ponowne logowanie hasłem co 90 dni

## 0.2.18 – 2026-11-22

- Okno „Nauka” podzielone na działy: ★ Wybrane (gwiazdka na kafelku paczki), Rekomendowane, Języki, Informatyka, Zarządzanie
- Nowe paczki nauki: Linux – polecenia, ML – drzewa decyzyjne, ML – regresja liniowa, ML – klasyfikacja, Projekty – miary i jakość
- Wszystkie paczki nauki są dwujęzyczne (PL i EN) – fiszki, testy, ściągi, luki i pary powstają w języku interfejsu; w kursach angielskiego wersja angielska ma objaśnienia i definicje po angielsku; własne paczki też mogą mieć treść po angielsku (pola `_en`)

## 0.2.17 – 2026-11-22

- Nowy kafelek „Wydarzenie” – spotkanie, rozmowa, termin, urodziny, impreza, podróż, wizyta, sport, egzamin – z dużą ilustracją typu, datą, odliczaniem i alarmem
- Kafelek przeciągnięty na kalendarz otwiera okno wydarzenia z alarmem w dniu, nad którym go upuszczono (kalendarz nie odsuwa się przy przeciąganiu); notatki i listy można też przypomnieć „za chwilę”, bez wpisu w kalendarzu
- Wydarzenia całodniowe mogą przypominać „w dniu o 9:00” albo dzień wcześniej
- Kalendarz wszystkich przestrzeni na ekranie głównym i przycisk „Kalendarz” w panelu bocznym
- Ikonka warstw przy nazwie kalendarza: włączasz i wyłączasz wydarzenia, liczniki i listy, a w projekcie Gantta także kamienie milowe, etapy, początki, końce i przedziały zadań
- Jeden kolor dla każdego elementu: kolor ustawiony na kafelku albo na wykresie Gantta widać też na pasku i ikonie wykresu, w kalendarzu i w powiązanych wydarzeniach
- Nowe ikony rodzajów kafelków w stylu Material w całej aplikacji – do wyboru kolorowe albo proste (Ustawienia → Wygląd)
- Wydarzenia zapisane w Kalendarzu Google są tam zwykłymi wydarzeniami, a TickDown pamięta, do której przestrzeni należą
- Okno mini pokazuje jedną przestrzeń – przełącznik przestrzeni na górze w każdym układzie; ikonka po nazwie przestrzeni otwiera jej konfigurator: moduł główny i widoczne miniaturki
- Okno mini z modułem głównym zawsze coś pokazuje: najbliższe odliczanie, a gdy nic nie odlicza – zegar; pod spodem do 6 miniaturek, w liście i pasku do 9
- Kurs nauki w oknie mini: postęp ścieżki, bieżąca sesja, ▶ otwiera lekcję, ■ zatrzymuje kurs
- Projekt Gantta w oknie mini: ile zostało do końca projektu, upływ czasu, bieżący i następny etap

## 0.2.16 – 2026-11-22

- Naprawiono wczytywanie wbudowanych paczek nauki i kursów w launcherze (komunikat „Nie udało się wczytać paczki”)

## 0.2.15 – 2026-11-22

- Zakładki przestrzeni nad tablicą: kilka przestrzeni otwartych naraz, przełączanie Cmd/Ctrl+1…9 i Ctrl+Tab, zapamiętywane po ponownym uruchomieniu (opcja w Ustawieniach); ikonka palety na zakładce zmienia wygląd przestrzeni
- Menu przestrzeni pod prawym przyciskiem (panel boczny, zakładka, ekran główny): otwórz, zmień nazwę w miejscu, ustawienia, wklej box, duplikuj, zamknij zakładkę, usuń
- Duplikowanie kafelka (grupa – z całą zawartością) i całej przestrzeni z układem tablicy
- Skróty klawiszowe na kafelkach: kopiuj / wklej box i zawartość, duplikuj, edytuj, zmień nazwę (F2), usuń; kliknięcie zaznacza kafelek, Enter go edytuje, Esc odznacza; lista skrótów w Ustawieniach → Ogólne
- Nazwę karty zmienisz dwuklikiem wprost na kafelku; ikonka na końcu nazwy otwiera dymek z typem, proporcjami, skórką i kolorem
- Listy do zrobienia: pozycje edytujesz wprost na kafelku, Enter dodaje kolejną, Tab / Shift+Tab robi podpunkty, uchwyt ⋮⋮ przeciąga pozycję razem z podpunktami
- Gantt: własny kolor paska (kliknięcie paska albo okno harmonogramu) i linii powiązania; dwuklik w pasek otwiera harmonogram
- Ekran główny: do wyboru kafelki, małe kafelki albo lista przestrzeni
- Okno „O aplikacji” i stopka strony pokazują autora i pomysłodawców

## 0.2.14 – 2026-11-22

- Nauka: kafelek „Kurs” planuje sesje (ścieżka temat po temacie, powtórki), przypomina o porze lekcji i pokazuje postęp; lekcja otwiera się w osobnym oknie z materiałami
- Nauka: nowe notatniki do ćwiczeń – test z odpowiedziami do wyboru i wyjaśnieniem, zdania z lukami oraz dopasowywanie par; wynik i najlepszy rezultat są zapamiętywane
- Nauka: 13 gotowych kursów (angielski B1 i B2, Python, SQL, Git, Scrum, PRINCE2, UML, statystyka…), własne paczki z pliku JSON / ZIP lub z adresu oraz prompt dla AI, który przygotuje kurs na dowolny temat
- Kafelki: zatrzymaj kursor na nazwie karty (na dotyku – stuknij), by zmienić typ (widok zegara, rodzaj notatki lub listy), proporcje, skórkę i kolor dominujący
- Kafelki: każdy rodzaj ma swoje dozwolone proporcje i wielkość domyślną (np. zegar okrągły – kwadrat, cyfrowy – poziomy prostokąt, kalendarz także 6×2); w Ustawieniach → Kafelki można je zawęzić i zmienić domyślną
- Menu pod prawym przyciskiem myszy na karcie: kopiuj i wklej box, kopiuj i wklej zawartość (także tekst z innych programów do notatek i list), edytuj, usuń i przenieś do innej przestrzeni lub grupy

## 0.2.13 – 2026-11-21

- Wykres Gantta: każdy nowy element tablicy (licznik, lista, notatnik) od razu trafia na wykres – element bez własnego czasu dostaje jeden dzień pracy
- Wykres Gantta: w wierszu ✎ otwiera edycję czasu, godzin pracy i powiązań, a ✕ usuwa element z wykresu (na tablicy zostaje)
- Wykres Gantta: przycisk + przywraca usunięte elementy; można też przeciągnąć kartę na wykres – jeśli już na nim jest, pojawi się komunikat
- Ustawienia kafelka wykresu: tabela wszystkich elementów – widoczność, kolejność, nazwa, zakres dat, czas pracy, godziny pracy i powiązania w jednym miejscu, a także „Importuj wszystkie” i „Wyczyść wykres”
- macOS: w obrazie instalacyjnym jest instrukcja instalacji (PL/EN)

## 0.2.12 – 2026-11-21

- Pasek statusu na dole tablicy: przestrzeń lub grupa, liczba elementów i najbliższy koniec odliczania; najechanie wysuwa paletę elementów
- Paleta: element chwycisz szybciej – wystarczy krótkie przytrzymanie albo ruch w górę, w stronę tablicy
- Kalendarz Google: osobna kategoria w Ustawieniach, wczytywanie pliku JSON klienta OAuth i lista kalendarzy na koncie; po połączeniu kafelki kalendarza od razu dostają kalendarz główny
- Ustawienia: czytelniejsze opisy własnego wyglądu przestrzeni i własnych skórek, pola koloru w całości wypełnione próbką
- Strona TickDown: podgląd jako slider (notatki, projekt, licznik), wybór koloru strony, przełącznik języka z flagami i historia zmian po angielsku

## 0.2.11 – 2026-11-21

- Tablica z dowolnym układem: przeciągnij kartę za jej wolny fragment na dowolne pole – sąsiednie karty same robią miejsce, a puste pola mogą zostać; Esc anuluje przeciąganie
- Wielkość karty zmienisz, ciągnąc za prawy dolny róg – karta przyciąga się do dostępnych rozmiarów
- Paleta na dole okna: ikony liczników, list i notatników – kliknij, żeby dodać element w pierwszym wolnym polu, albo przytrzymaj i upuść w wybranym miejscu tablicy
- Notatniki: karteczka post-it (pismo odręczne, kolor papieru), czysty tekst, Markdown (pogrubienie, listy, zadania do odhaczania, bezpieczne linki – edycja graficzna albo w kodzie), hasła przewijane i fiszki obracane kliknięciem – wszystko pisane wprost na kafelku
- Grupy: kafelek grupy to kolejna tablica na tablicy – wrzucaj do niej liczniki, listy i notatki, zagnieżdżaj grupy; ścieżka nad tablicą i drzewo w panelu bocznym ułatwiają poruszanie się
- Wykresy Gantta: grupa albo cała przestrzeń może być projektem z osią czasu – paski zadań przesuniesz i rozciągniesz myszą, połączysz zadania zależnościami (twarde przesuwają kolejne zadania), uwzględniane są godziny pracy; gotowe projekty w oknie nowej przestrzeni
- Statystyki: kafelek ze stanem tablicy lub grupy – każda nowa przestrzeń dostaje go automatycznie
- Ekran główny: przegląd wszystkich przestrzeni z podglądem tablic i statystykami albo start od razu w wybranej przestrzeni
- Szybka zmiana skórki: zatrzymaj kursor na karcie na 2 sekundy – pojawią się miniaturki skórek, najechanie pokazuje podgląd, kliknięcie zapisuje
- Okno mini: przesuwane bez ramki „dopasuj do połowy ekranu”, zatrzymuje się na krawędzi ekranu, a dociśnięte do lewej lub prawej krawędzi chowa się jako mała zakładka z czasem – kliknięcie ją rozwija
- Pasek menu: liczniki w menu ikonki pogrupowane według przestrzeni (przy wielu licznikach – podmenu przestrzeni); notatniki i grupy się tam nie pojawiają
- Zestawy startowe: przed utworzeniem tablicy możesz zmienić jej skład – wielkość kart, ustawienia elementów, duplikaty, usuwanie i dodawanie nowych
- Kalendarz: kafelek z widokiem miesiąca, tygodnia i dnia – wydarzenia z przypomnieniami i powtórzeniami, na kalendarzu widać też terminy liczników i list; opcjonalnie połączenie z Kalendarzem Google
- Aktualizacje: TickDown sam sprawdza, czy jest nowa wersja (codziennie, co tydzień albo tylko ręcznie – Ustawienia → Ogólne → Aktualizacje) i w rogu okna proponuje jej pobranie; wybraną wersję możesz pominąć
- Nowa strona TickDown: tablica, listy, notatki, kalendarz i zarządzanie projektami z wykresem Gantta – z interaktywnym podglądem

## 0.2.10 – 2026-11-20

- Zestawy startowe przy pierwszym uruchomieniu: Uczeń, Student, Praca w biurze, Praca zdalna, Millenials, Rodzic, Senior, Sport i zdrowie – gotowe liczniki i listy z dopasowanym stylem, czcionką i skórkami
- Po wybraniu zestawu: podgląd tablicy, wybór stylu aplikacji i miniaturki schematów kolorystycznych (polecane dla zestawu na początku) – zmiany widać od razu
- Zestaw startowy wybierzesz też później w Ustawieniach → Ogólne (obecne liczniki trafią do archiwum albo zostaną)
- Nowy układ okna zestawów: po lewej wybór, po prawej pomniejszona tablica z kartami w docelowych wielkościach i listą zawartości
- Karty w zestawach ułożone według ważności – najważniejszy licznik i główna lista są największe, a całość wypełnia tablicę bez pustych miejsc
- Większe okno aplikacji przy starcie (1240×800), dopasowane do niego okna ustawień i zestawów
- Nowy układ kafelków liczników: na małym kwadracie zegar i pierścień wypełniają całą kartę (bez ikony i opisu), a przyciski Start i Reset są mniejsze i mieszczą się w środku tarczy; na dużych poziomych kafelkach zegar jest na środku, a przyciski po bokach; na pionowych przyciski są tuż pod zegarem; liczniki bez przycisków pokazują obok zegara większą ikonę i opis; na kafelku 2×2 zegar zajmuje całą wysokość, a przyciski stoją w rogach pod nim; zegar cyfrowy, klapki, sekundy, pasek i opis słowny wypełniają całą szerokość lub wysokość kafelka
- Listy na kafelku: dopisuj nowe pozycje polem na dole listy (w zakupach „2 kg ziemniaki” uzupełni ilość) i usuwaj je przyciskiem ✕ – także gdy lista jest pusta
- Przestrzenie: w panelu bocznym pod nazwą aplikacji utworzysz osobne tablice, np. „Główny”, „Szkoła”, „Dom” – każda z własnymi licznikami i listami
- Nowa przestrzeń na jednym ekranie: nazwa, ikona, rodzaj (Uczeń, Student, Senior… albo pusta tablica), styl i kolory; nazwa wpisuje się sama – z kolejnym numerem, gdy taka już jest (np. „Student 2”); przestrzeń może mieć własny wygląd (kolory, styl, czcionka zegara)
- Licznik przeniesiesz do innej przestrzeni w jego ustawieniach; alarmy i przypomnienia działają we wszystkich przestrzeniach naraz

## 0.2.9 – 2026-11-19

- Listy na kafelku: nazwa listy i przewijana lista z polami wyboru – odhaczaj pozycje jako załatwione albo odznaczaj, bez otwierania okna
- Czas dla list jest teraz opcją: nowa lista domyślnie nie ma przypomnienia; z przypomnieniem zegar jest mniejszy niż w licznikach czasu, a pozycje listy mają większą czcionkę dopasowaną do kafelka
- Nowy układ kafelka: u góry tylko nazwa i ikonki (kształt, edycja, archiwum, usuń), ikona i opis na dole
- Kształt i wielkość kafelka zmienisz z dymka pod przyciskiem kształtu – nie zasłania już ikonek ani przycisków
- Równe przyciski na wszystkich kafelkach (Start, Pauza, Reset, Weź teraz, Otwórz listę) – ich wielkość zależy od wielkości kafelka
- Gotowe schematy leków od razu z przykładowymi lekami (np. 3× dziennie: Tabletki 1 i Syrop 2) – wystarczy zmienić nazwy i dawki
- Kafelek leków lepiej wykorzystuje miejsce: większe napisy i tabletki na dużych kafelkach, na szerokim kafelku zegar po lewej, leki po prawej
- Pasek menu macOS: gdy licznik ma własną ikonę, ikonka aplikacji się chowa; bez ikony licznika (lub bez licznika) ikonka jest widoczna
- Okno mini floating samo dopasowuje wysokość do liczby liczników, a gdy brakuje miejsca na ekranie, zmniejsza licznik główny
- Ustawienia → Ogólne: reset aplikacji – liczniki trafiają do archiwum, ustawienia wracają do domyślnych

## 0.2.8 – 2026-11-19

- Nowy panel boczny po lewej: Nowy licznik, Nowa lista, Archiwum, Mini i Ustawienia – z opisami albo same ikony
- Nowy licznik w dwóch krokach: wybierz rodzaj z kafelków (nazwa jest opcjonalna), potem ustawienia
- Gotowe propozycje dla każdego rodzaju: pobudka, lunch, pora snu, minutniki od 5 s do 2 h, praca 8–16 i 9–17, rozciąganie co 45 min, najbliższe święta, pory roku, listy zakupów – ustawienia i kolory wypełniają się same
- Konfigurator leków: wybierz, ile razy dziennie – godziny zaproponują się same; potem ten sam zestaw leków o każdej godzinie albo osobny dla każdej

## 0.2.7 – 2026-11-19

- Nowy układ okna mini – floating: jeden duży licznik główny (nazwa, do kiedy, odliczanie i przyciski start / pauza / reset), a pod nim pozostałe liczniki jako małe kafelki z czasem w skrócie, po 3 w wierszu
- Kliknięcie kafelka robi z niego licznik główny; kolejność kafelków ustawisz w Ustawieniach → Okno mini
- Licznik główny może mieć własną formę prezentacji, czcionkę i kolor akcentu
- Przycisk ⇄ w oknie mini przełącza układy: lista, pasek, floating

## 0.2.6 – 2026-11-19

- Licznik leków: harmonogram dla każdego leku (godziny, co X h z przerwą nocną, do posiłków), dni tygodnia / miesiąca, co N dni, cykle np. 21/7, kuracja od–do, gotowe szablony
- Alarm dawki z potwierdzeniem i historią; brakujący lek można od razu dopisać do listy zakupów
- Listy do zrobienia i zakupów (ilość, jednostka, grupa) z przypomnieniem – wpisz „2 kg ziemniaki”, reszta uzupełni się sama
- Archiwum zamkniętych liczników: przywracanie i usuwanie
- Liczniki pracy i tygodnia: osobne skórki na pracę i czas wolny, domyślne nazwy „Praca” / „Czas wolny”

## 0.2.5 – 2026-11-18

- Nowa nazwa: TickDown (dawniej Odliczacz) – ustawienia i skórki przenoszą się automatycznie
- Okno mini zawsze na wierzchu: lista w 1–3 kolumnach albo pasek w 1–3 wierszach, napisy skalują się z oknem
- Menu ikonki w pasku menu: pokaż okno, okno mini, liczniki z formą prezentacji, szybka zmiana motywu
- Godziny pracy: osobna nazwa licznika w pracy i poza nią
- Ustawienia i okno licznika podzielone na kategorie, z przyciskami Zapisz / Anuluj
- Konfigurator kolorów skórek, wybór kolorystyki ikony w Docku

## 0.2.4 – 2026-11-18

- Interfejs po angielsku – język dobierany według ustawień systemu
- Ikona w Docku rysowana na żywo: stoper z postępem albo cyfry odliczania najbliższego licznika
- Moment startu odliczania – postęp liczony od chwili ustawienia licznika

## 0.2.3 – 2026-11-17

- Licznik „Tydzień / weekend”: do piątku 17:00, potem do niedzieli 24:00 – powiadomienia na przejściach, automatyczne skórki praca / weekend
- Pięć stylów aplikacji: Klasyczny, Szkło, Bento, Minimalistyczny, Miękki (Ustawienia → Wygląd aplikacji)
- Osiem nowych motywów kolorów: Północ, Zorza, Śnieg, Mięta, Lawenda, Sorbet, Kawa, Grafit nowoczesny
- 15 nowych czcionek zegara, w tym 12 wbudowanych w aplikację (licencja OFL)
- 14 nowych skórek (m.in. LCD, Terminal, Nixie, Cyber, Bauhaus) i 77 ikon w grupach tematycznych

## 0.2.2 – 2026-11-17

- Odliczanie do świąt: Polska (10), Europa, Wielka Brytania, USA i Chiny (po 5) oraz własne uroczystości (jednorazowo lub co roku)
- Odliczanie do następnej (lub wybranej) pory roku – astronomiczny początek z dokładnością do minuty
- 17 skórek świątecznych dobieranych automatycznie do święta / pory roku
- Sześć wielkości kart: mały kwadrat, kwadrat, pion i poziom mały, pion i poziom duży; widoki skalują się do karty
- Przy odliczaniu dłuższym niż doba wszystkie widoki pokazują liczbę dni; przypomnienia „1 tydzień” i „1 dzień” przed świętem

## 0.2.1 – 2026-11-16

- Plakietka na ikonie w Docku: liczba aktywnych liczników i czas do najbliższego końca (np. `3 · 12:34`)
