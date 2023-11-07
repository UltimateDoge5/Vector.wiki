Uczeń ma dostęp do następujących funkcji:

- [Oceny](#oceny)
- [Frekwencja](#frekwencja)
- [Plan lekcji](#plan-lekcji)
- [Zadania](#zadania)

## Oceny
Panel ocen wyświetla wszystkie oceny ucznia.

![Przykładowe oceny ucznia](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/studentGrades.png)

## Frekwencja

Panel frekwencji wyświetla frekwencję ucznia dla danego tygodnia.
Wszelkie zastępstwa są automatycznie wyświetlane w tabeli.
Zmianę wyświetlanego tygodnia można uzyskać, używając przycisków `Poprzedni tydzień` i `Następny tydzień`.

Lekcje odwołane są wyświetlane jako zwolnione (kolor niebieski), przekreślone komórki.

![Przykładowa frekwencja ucznia](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/presence.png)

### Usprawiedliwianie nieobecności

Uczeń może usprawiedliwić swoją nieobecność, klikając przycisk `Usprawiedliw nieobecności`.
System automatycznie usprawiedliwi wszystkie nieobecności, które nie zostały jeszcze usprawiedliwione, jeżeli można je
usprawiedliwić.

Lekcji nie można usprawiedliwić, jeżeli uczeń był obecny na wcześniejszych lekcjach w tym dniu.

![Usprawiedliwianie nieobecności](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/excuse.gif)

## Plan lekcji

Panel planu lekcji używa naszej specjalnej tabeli lekcji.
Wszelkie zastępstwa są automatycznie wyświetlane w tabeli.
Zmianę wyświetlanego tygodnia można uzyskać, używając przycisków `Poprzedni tydzień` i `Następny tydzień`.

Lekcje odwołane są wyświetlane jako wyszarzone, przekreślone komórki.
Wszelkie zastępstwa czy inne zmiany można rozpoznać po ikonie w prawym górnym rogu komórki.

![Przykładowy plan lekcji ucznia](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/studentSchedule.png)

#### Zwalnianie z lekcji

Uczeń może zwolnić się z lekcji, wchodząc w tryb zwalniania klikając przycisk `Edytuj zwolnienia`.
W trybie zwalniania, klikając na lekcję, można się z niej zwolnić.

Następnie należy kliknąć przycisk `Wyślij zwolnienia`, aby zatwierdzić zmiany.
Frekwencja w dzienniku zostanie automatycznie uzupełniona, a sama lekcja w planie lekcji będzie wyświetlana na szaro,
tak jak by była odwołana.
![Zwalnianie z lekcji](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/dismiss.gif)

## Zadania

System zadań dla ucznia składa się z dwóch paneli.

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

Na stronie zadań znajduje się lista zadań, które zostały przypisane do ucznia.
Zadania z datą po lewej stronie i obliczonym czasem do końca są zadaniami nieukończonymi.
Zadania już wysłane mają datę wysłania w lewym górnym rogu, już bez obliczonego czasu do końca.

![Lista zadań ucznia](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/studentAssignments.png)

### Widok zadania

Widok zadania umożliwia wysłanie zadania, jeśli nie zostało jeszcze wysłane lub na podgląd wysłanej odpowiedzi.
Wysłanego zadania nie można już edytować ani usunąć.

System pozwala na załączanie tylko [określonych typów plików](#dozwolone-typy-plików).

Plik nie koniecznie musi być załączony, aby wysłać zadanie, chyba że widoczny jest napis `Twoja praca (wymagana)`.
![Widok zadania ucznia](https://pub-7f4c72b1647f462ea427b9352e80792b.r2.dev/submission.gif)