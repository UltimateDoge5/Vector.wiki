Nauczyciel ma do dostępu następujących funkcji:

- [Oceny](#oceny)
- [Frekwencja](#frekwencja)
- [Plan lekcji](#plan-lekcji)
- [Zadania](#zadania)

Z czego poniższe są tylko dostępne dla administratorów:

- [Użytkownicy](#użytkownicy)
    - [Uczniowie](#uczniowie)
    - [Nauczyciele](#nauczyciele)
- [Lekcje](#lekcje)
    - [Przedmioty](#przedmioty)
    - [Zajęcia](#zajęcia)
- [Klasy](#klasy)
- [Ogłoszenia](#ogłoszenia)

## Widżet wyboru klasy

W niektórych miejscach aplikacji wymagany jest, wybór którejkolwiek klasy.
Klasę można wybrać z widżetu wyboru klasy, który znajduje się w lewym górnym rogu aplikacji.
![Widżet wyboru klasy](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/classWidget.gif)

## Oceny

W panelu ocen nauczyciel może wystawiać, edytować oceny oraz dodawać nowe "kolumny" ocen.
Kolumny ocen pozwalają na ergonomiczne wystawianie ocen.

By dodać lub edytować ocenę, wystarczy tylko na nią kliknąć.
Przy kliknięciu klawisza `Enter` nauczyciel przechodzi do
następnego ucznia w klasie, a przy kliknięciu `Esc` do wyjścia z trybu edycji.

W przypadku uczenia wielu przedmiotów w jednej klasie pojawiają się zakładki z przedmiotami, pozwalające na
przełączanie się między przedmiotami.

#### Zakładki z przedmiotami

![Zakładki z przedmiotami](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/grades_tab.png)

#### Przykład dodawania nowej kolumny ocen

![Przykład dodawania nowej kolumny ocen](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/grades_col.gif)

#### Przykład dodawania ocen

Przykład dodawania ocen z wykorzystaniem klawisza `Enter` wraz z dodaniem opisu oceny.
![Przykład dodawania nowej kolumny ocen](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/grades.gif)

## Frekwencja

Panel frekwencji używa naszej specjalnej tabeli planu lekcji.
By rozpocząć edycję frekwencji, wystarczy kliknąć odpowiednią komórkę w tabeli.
Zmianę wyświetlanego tygodnia można uzyskać, używając przycisków `Poprzedni tydzień` i `Następny tydzień`.

Następnie, wysunie się panel edycji frekwencji, który pozwala na edycję frekwencji wcześniej wybranej lekcji.
Zmian nie trzeba zapisywać od razu, po zakończeniu edycji wszystkich frekwencji w kilku lekcjach można zapisać zmiany
jednym kliknięciem, klikając przycisk `Zapisz zmiany` w prawym dolnym rogu na dolnym pasku.

Wyjście z trybu edycji można uzyskać, klikając **ikonę w lewym górnym rogu** lub wciskając klawisz `Esc`.
![Przykład edycji frekwencji](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/presence.gif)

## Plan lekcji

Panel planu lekcji używa naszej specjalnej tabeli lekcji.
Wszelkie zastępstwa są automatycznie wyświetlane w tabeli.
Zmianę wyświetlanego tygodnia można uzyskać, używając przycisków `Poprzedni tydzień` i `Następny tydzień`.

Lekcje odwołane są wyświetlane jako wyszarzone, przekreślone komórki.
Wszelkie zastępstwa czy inne zmiany można rozpoznać po ikonie w prawym górnym rogu komórki.

#### Przykładowy plan nauczyciela z odwołaną lekcją.

![Plan lekcji nauczyciela z odwołaną lekcją](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/teacherSchedule.gif)

## Zadania

System zadań składa się z kilku paneli, które pozwalają na zarządzanie zadaniami w dzienniku elektronicznym.

### Dozwolone typy plików

Typy plików, które można przesyłać w zadaniach

- wszelkie pliki tekstowe
- wszelkie pliki obrazów
- wszelkie pliki wideo
- .docx
- .pdf
- .pptx
- .xlsx

Jakikolwiek inny typ pliku zostanie odrzucony przez system.

### Lista zadań

Lista zadań wyświetla wszystkie zadania dla wybranej klasy oraz umożliwia dodawanie nowych zadań.

By przejść do widoku zadania, wystarczy kliknąć zadanie w tabeli.
Pasek postępu w prawym dolnym rogu zadania pokazuje, ile uczniów z danej klasy wysłało już zadanie.

#### Przykładowy widok panelu zadań

![Przykładowy widok panelu zadań](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/teacherAssignments.png)

#### Dodawania nowego zadania

Zadania można dodawać, klikając przycisk `Dodaj zadanie` w prawym górnym rogu panelu.
![Dodawanie nowego zadania](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/assignmentAddition.gif)

### Widok zadania

Widok pojedyńczego zadania zawiera tabele wraz z odpowiedziami uczniów.
Pozwala on również na edycje oraz ewentualne usunięcie zadania.

#### Przykładowy widok zadania z odpowiedzią ucznia

![Przykładowy widok zadania z odpowiedzią ucznia](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/submissionList.png)

#### Przykład edycji zadania

![Przykład edycji zadania](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/assignmentEdit.gif)

### Widok odpowiedzi ucznia

W widok odpowiedzi ucznia można przejść, klikając na ucznia w tabeli odpowiedzi.
Po prawej stronie znajduje się informacja o tym, czy zadanie zostało już "ocenione" przez nauczyciela.
Jest to jedynie informacja ułatwiająca pracę nauczyciela, by ułatwić mu śledzenie, które zadania zostały już sprawdzone.

#### Przykładowy widok odpowiedzi ucznia

Załączony plik można pobrać, klikając na przycisk `Pobierz`.
Jeżeli plik jest obrazem, zostanie on wyświetlony nad przyciskiem zamiast nazwy pliku.

![Przykładowy widok odpowiedzi ucznia](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/submissionTeacherView.png)

## Użytkownicy

Jeden z głównych obszarów administracyjnych dziennika elektronicznego. Pozwala na zarządzanie wszystkimi użytkownikami,
zarówno uczniami, jak i nauczycielami.

### Uczniowie

Panel "Uczniowie" jest obszarem przeznaczonym do zarządzania danymi dotyczącymi uczniów w systemie. Jest to miejsce, w
którym można śledzić informacje o każdym uczniu w dzienniku.

Dostępne funkcje:

- przeglądanie uczniów
- dodawanie uczniów
- edytowanie uczniów
- usuwanie uczniów

![Panel Uczniowie](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/uczniowie.png)

### Nauczyciele

Panel "Nauczyciele" jest obszarem do zarządzania informacjami o nauczycielach w systemie. Umożliwia śledzenie danych
nauczycieli, którzy pracują w Twojej szkole.

Dostępne funkcje:

- przeglądanie nauczycieli
- dodawanie nauczycieli
- edytowanie nauczycieli
- usuwanie nauczycieli

![Panel Nauczyciele](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/nauczyciele.png)

## Lekcje

Centralny obszar zarządzania przedmiotami i zajęciami klas w dzienniku.

### Przedmioty

Panel "Przedmioty" służy do zarządzania definicjami przedmiotów, które są uczone w szkole.

Dostępne funkcje:

- przeglądanie przedmiotów
- dodawanie przedmiotów
- edytowanie przedmiotów
- usuwanie przedmiotów

![Panel Przedmioty](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/przedmioty.png)

### Zajęcia

Panel "Zajęcia" umożliwia zarządzanie konkretnymi przedmiotami w klasach oraz nauczycielami prowadzącymi te zajęcia.

By nauczyciel mógł wpisywać oceny z danego przedmiotu, danej klasie musi on zostać "zgrupowany"
poprzez dodanie odpowiedniego zajęcia.

Dostępne funkcje:

- przeglądanie zajęć w klasach
- dodawanie zajęć
- edytowanie zajęć
- usuwanie zajęć

![Panel Zajęcia](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/zajecia.png)

## Klasy

Centralne miejsce do zarządzania klasami i ich wychowawcami w systemie dziennika elektronicznego.

Dostępne funkcje:

- przeglądanie klas i ich wychowawców
- dodawanie klas wraz z wychowawcą
- edytowanie wychowawców w klasach

![Panel Klasy](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/klasy.png)

## Ogłoszenia

Panel "Ogłoszenia" umożliwia zarządzanie komunikacją wewnątrz szkoły poprzez publikowanie ogłoszeń i informacji.
Ogłoszenia mogą być kierowane do konkretnych klas lub nauczycieli, co pozwala na efektywne przekazywanie istotnych
wiadomości.

Dostępne funkcje:

- przeglądanie ogłoszeń
- dodawanie ogłoszeń
- usuwanie ogłoszeń

![Panel Ogłoszenia](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/ogloszenia.png)
