# Dodatkowe zadania do kolokwium nr.3 - struktury

Poziomy: ★ podstawowy, ★★ średni, ★★★ trudniejszy.

## 1. Punkty: najbliższa i najdalsza para ★

Rozszerz program ze strukturą `Punkt`. Znajdź parę punktów najbliższych i najdalszych oraz środek ciężkości wszystkich punktów (średnia każdej współrzędnej).

Funkcje:
- `float odleglosc(const Punkt * p1, const Punkt * p2)`
- `void srodek(const Punkt * tab, int n, float & x, float & y, float & z)`

```
Wejście:
N: 3
A 0 0 0
B 1 2 3
C 1 5 6

Wyjście:
Najbliższe: A - B: 3.742
Najdalsze: A - C: 7.874
Środek ciężkości: [0.667, 2.333, 3.000]
```

Do przemyślenia: co program ma zrobić dla N < 2?

## 2. Trójkąt w przestrzeni ★★

Zdefiniuj strukturę `Trojkat` złożoną z trzech punktów. Oblicz obwód i pole (wzór Herona). Wykryj punkty współliniowe, uwzględniając błąd zaokrągleń liczb zmiennoprzecinkowych.

```
Wejście:
A 0 0 0
B 3 0 0
C 0 4 0

Wyjście:
Obwód: 12.000
Pole: 6.000
```

## 3. Baza osób: edycja i wyszukiwanie ★★

Do programu z tablicą 10 wskaźników do `Osoba` dodaj opcje:
- **Edytuj**: zmienia dane osoby pod podanym indeksem,
- **Szukaj**: wypisuje wszystkie osoby o podanym nazwisku.

Zwolnij pamięć (`delete`) przy usuwaniu osoby i przed zakończeniem programu.

## 4. Operacje na datach ★★

Podziel program na pliki `data.h`, `data.cpp` i `main.cpp`. Napisz funkcje:
- `bool poprawna(const Data & d)`: uwzględnia długości miesięcy i lata przestępne,
- `bool wczesniejsza(const Data & a, const Data & b)`,
- `int wiek(const Data & ur, const Data & sm)`: liczba ukończonych lat.

```
Data urodzenia: 1985.12.03
Data śmierci: 2015.02.02
Przeżyte lata: 29
```

Sprawdź też daty 2023.02.29 (błędna) i 2024.02.29 (poprawna).

## 5. Nowe warunki w enum class ★★

Dla `enum class Warunek { PARZYSTA, PIERWSZA, DOSKONALA, PALINDROM };` napisz `void wypisz_warunkowo(const int * tab, int n, Warunek w)` z użyciem `switch`.

```
Tablica: [6, 11, 28, 121, 40]
Parzyste: 6, 28, 40
Pierwsze: 11
Doskonałe: 6, 28
Palindromy: 6, 11, 121
```

## 6. Dynamiczna baza osób ★★★

Zastąp tablicę o stałym rozmiarze tablicą dynamiczną, która po zapełnieniu podwaja swoją pojemność. Użyj `new[]` i `delete[]`.

Wskazówka: tablicy utworzonej przez `new[]` nie da się powiększyć. Co trzeba zrobić, żeby mimo to mieć większą i nie stracić danych?

**Jak podwoić tablicę?** Istniejącej nie da się powiększyć, więc trzeba:

1. utworzyć nową, dwa razy większą,
2. przepisać do niej zawartość starej,
3. zwolnić starą,
4. przestawić wskaźnik na nową.

## 7. Zapis i odczyt z pliku ★★★

Dodaj do bazy osób zapis do pliku przy zakończeniu i wczytanie przy starcie (`std::ofstream`, `std::ifstream`). Obsłuż brak pliku i niepoprawny wiersz.

## 8. Struktura Prostokat ★

Utwórz strukturę `Prostokat` z polami: `char nazwa`, `int x`, `int y` (lewy dolny róg), `int szerokosc`, `int wysokosc`.

Funkcje:
- `void wczytaj(Prostokat & p)`
- `int pole(const Prostokat & p)`
- `bool przecinaja(const Prostokat * a, const Prostokat * b)`: `true`, gdy część wspólna ma pole większe od 0,
- `int najwiekszy(const Prostokat * tab, int n)`: indeks prostokąta o największym polu (n > 0).

```
Wejście:
N: 3
A 0 0 4 3
B 2 1 5 5
C 10 10 2 2

Wyjście:
Pola: A = 12, B = 25, C = 4
Największy: B
A i B przecinają się
```

## 9. Struktura Ulamek ★★

Utwórz strukturę `Ulamek` z polami `int licznik` i `int mianownik`. Zakładamy dodatnie liczniki i mianowniki.

Funkcje:
- `void skroc(Ulamek & u)`
- `Ulamek dodaj(const Ulamek & a, const Ulamek & b)`: wynik skrócony,
- `Ulamek pomnoz(const Ulamek & a, const Ulamek & b)`: wynik skrócony,
- `int porownaj(const Ulamek & a, const Ulamek & b)`: zwraca -1, gdy a < b, 0, gdy a = b, i 1, gdy a > b.

```
Wejście:
1 2
3 4

Wyjście:
Suma: 5/4
Iloczyn: 3/8
Porównanie: -1
```

## 10. Struktura Student ★★

Utwórz strukturę `Student` z polami: `std::string imie`, `std::string nazwisko`, `int indeks`, `float oceny[5]`, `int liczbaOcen`.

Funkcje:
- `bool dodaj_ocene(Student & s, float ocena)`: zwraca `false`, gdy nie ma miejsca lub ocena jest spoza zakresu 2.0–5.0,
- `float srednia(const Student & s)`: zwraca 0, gdy brak ocen,
- `void wypisz(const Student & s)`
- `int najlepszy(const Student * tab, int n)`: indeks studenta z najwyższą średnią (n > 0).

```
Wejście:
Jan Kowalski 12345
Oceny: 4.0 5.0 3.5

Wyjście:
Jan Kowalski (12345), średnia: 4.17
```
