# Transport Lubiński — dwujęzyczna strona firmy transportowej

[English](README.md)

Komercyjna strona firmy przewozowej ze Sztumu. Przedstawia ofertę przewozów w Polsce i Europie, ułatwia wybór pojazdu i umożliwia wysłanie zapytania o przejazd.

**[Otwórz działającą stronę](https://transportlubinski.pl/)** · [Wersja angielska](https://transportlubinski.pl/en/)

![Strona główna Transportu Lubiński z przełącznikiem języka, ofertą i odnośnikami do floty i formularza](docs/screenshots/strona-glowna.png)

## Zakres realizacji

Realizację wykonano samodzielnie, od ustalenia wymagań z klientem po uruchomienie strony pod docelową domeną. Zakres obejmował projekt i budowę strony w wersjach polskiej i angielskiej, katalog floty, podstronę American School Bus, formularz kontaktowy w PHP oraz wybór i konfigurację hostingu dla statycznego eksportu Next.js i formularza.

## Najważniejsze funkcje

- **Katalog floty** dzieli ofertę na busy i mikrobusy oraz autobusy i autokary. Karty pojazdów pomagają dopasować pojazd do wielkości grupy.
- **American School Bus** ma osobną podstronę z ofertą wynajmu i galerią pojazdu.
- **Wersje PL i EN** mają osobne adresy i dostępny na stronie przełącznik języka.
- **Formularz kontaktowy** umożliwia wysłanie zapytania o trasę, termin i szczegóły przejazdu. Backend w PHP sprawdza dane formularza i wysyła zapytanie pocztą.

![Podstrona Busy i mikrobusy z kartą Mercedesa Sprintera, liczbą miejsc i wyposażeniem](docs/screenshots/katalog-floty.png)

![Formularz zapytania o przejazd oraz dane kontaktowe i mapa dojazdu](docs/screenshots/formularz-kontaktowy.png)

## Technologie

Frontend zbudowano w Next.js i React oraz wdrożono jako statyczny eksport. Zdjęcia floty są dostępne w formacie WebP w kilku rozmiarach. Formularz kontaktowy obsługuje PHP, a wysyłkę wiadomości realizuje PHPMailer przez SMTP.

## Zobacz w działaniu

- [Katalog floty](https://transportlubinski.pl/nasza-flota/)
- [American School Bus i galeria](https://transportlubinski.pl/american-school-bus/)
- [Formularz kontaktowy](https://transportlubinski.pl/kontakt/)
