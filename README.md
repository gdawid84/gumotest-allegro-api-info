# gumotest-allegro-api-info

## Informacje o aplikacji

- Nazwa aplikacji: gumotest_pl
- Aktualna wersja produkcyjna: 1.0.0
- Właściciel: Gumotest
- Typ aplikacji: wewnętrzne narzędzie sprzedawcy
- Środowisko uruchomieniowe: prywatna infrastruktura właściciela

## Cel działania aplikacji

Aplikacja służy do automatycznej obsługi wiadomości oraz dyskusji Allegro dla konta sprzedawcy Gumotest.

System cyklicznie sprawdza nowe wiadomości i dyskusje w Allegro REST API oraz wysyła automatyczne odpowiedzi zgodnie z konfiguracją właściciela konta.

## Zakres użycia Allegro REST API

Aplikacja korzysta z Allegro REST API w celu:

- autoryzacji konta sprzedawcy,
- odczytu wiadomości z Centrum Wiadomości Allegro,
- odczytu dyskusji/reklamacji Allegro,
- wysyłania odpowiedzi w imieniu sprzedawcy.

## User-Agent

Aplikacja identyfikuje się w zapytaniach do Allegro REST API nagłówkiem:

```text
gumotest_pl/1.0.0 (+https://github.com/gdawid84/gumotest-allegro-api-info)
```

## Kontakt

W sprawach technicznych dotyczących aplikacji:

- strona firmy: https://gumotest.pl
