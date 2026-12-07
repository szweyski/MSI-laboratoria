# Laboratorium 2 — plan rozpoznawania spamu

[Repozytorium MSI-laboratoria](https://github.com/szweyski/MSI-laboratoria)

- **Aplikacja** — Codex Desktop
- **Model językowy** — `gpt-6.2-sol`
- **Poziom rozumowania** — `xhigh`

## Cel i zakres

Prototyp ma przyjąć temat i treść wiadomości i zwrócić etykietę `spam` lub `ham` (zwykła poczta). Działa lokalnie i ogranicza się do wyświetlenia wyniku.

## Dane i przygotowanie

Dane pochodzą z historycznego korpusu Apache SpamAssassin. Jeden wiersz CSV opisuje jedną wiadomość. `text` zawiera temat i treść, `label` to etykieta, a `message_id` pozwala odnaleźć wiadomość przy analizie błędów.

| Zbiór | Spam | Ham | Razem |
|---|---:|---:|---:|
| `train.csv` | 60 | 120 | 180 |
| `validation.csv` | 20 | 40 | 60 |

W obu plikach wszystkie pola są wypełnione. Liczba powtórzonych identyfikatorów i identycznych treści wynosi zero, także między zbiorami. Cztery spamy walidacyjne mają bardzo podobną treść do wiadomości treningowych. Przyjęliśmy próg 75% wspólnych trójek kolejnych słów wśród wszystkich różnych trójek z obu treści. Przykładem są „Low Price Smokes” i „Discount Smokes”.

Użyjemy całego pola `text`, ujednolicimy wielkość liter i podzielimy tekst na słowa. Po tym sprawdzeniu możemy pominąć uzupełnianie braków i usuwanie identycznych kopii. Zachowamy pliki źródłowe i dostarczony podział.

## Wybór reprezentacji i modelu

Zastosujemy **TF‑IDF pojedynczych słów oraz regresję logistyczną z regularyzacją**. TF‑IDF uwzględnia wystąpienia słowa w wiadomości i osłabia wpływ słów obecnych w wielu wiadomościach treningowych. Zachowuje informację o tym, które słowa wyróżniają wiadomość, pomijając ich kolejność. W danych słowo `buy` pojawia się zarówno w spamowej ofercie, jak i w zwykłym pytaniu technicznym. Dlatego model ma łączyć sygnały z wielu słów.

Przy 180 wiadomościach treningowych wybieramy prosty model, którego decyzje można prześledzić, sprawdzając wkład poszczególnych słów. Regresja logistyczna dopasowuje ich wagi wspólnie, a regularyzacja ogranicza zbyt duże wagi. **Wielomianowy naiwny Bayes** to szybka alternatywa dla małego zbioru. Zakłada niezależność wystąpień słów w obrębie każdej klasy. W naszych danych słowa bywają powiązane, jak `low` i `price` w tym samym temacie.

## Kroki wykonania

1. **Dopasowanie TF‑IDF.** Z tekstów w części uczącej utworzymy słownik i wyznaczymy wagi TF‑IDF. Za ich pomocą zamienimy wiadomości na liczby.
2. **Uczenie i dobór progu.** Model dopasuje wagi na podstawie reprezentacji wiadomości i etykiet treningowych. Próg decyzji dobierzemy na próbach w obrębie treningu. W każdej próbie dopasujemy TF‑IDF oraz model na jej części uczącej. Po wyborze ustawień dopasujemy oba elementy na całym `train.csv` i zapiszemy je wraz z regułami przygotowania tekstu i progiem.
3. **Ocena i późniejsze użycie.** Zapisany zestaw posłuży do klasyfikowania tekstów walidacyjnych oraz nowych wiadomości. W obu przypadkach użyjemy tych samych reguł i wag. Do klasyfikowania wystarczy sam tekst, a etykiety walidacyjne wykorzystamy do oceny.

## Planowana ocena

Przewidywania porównamy z etykietami pełnego `validation.csv`, który pozostanie poza doborem reprezentacji, modelu i progu. W macierzy pomyłek podamy przede wszystkim liczbę i odsetek **zwykłych wiadomości błędnie oznaczonych jako spam** oraz **przeoczonych spamów**. Fałszywe alarmy są priorytetem, bo mogą sprawić, że użytkownik przeoczy ważną pocztę.

**Precision spamu** pokaże, jaka część alarmów była uzasadniona, a **recall spamu** pokaże, jaką część rzeczywistego spamu udało się wykryć. Przed doborem progu ustalimy dopuszczalny poziom fałszywych alarmów i minimalny recall.

## Niewiadome i możliwe korekty

- **Próg decyzji.** Jeśli próby pokażą za dużo fałszywych alarmów, sprawdzimy wyższy próg. Jeśli wtedy recall spadnie poniżej przyjętego minimum, sprawdzimy inne cechy lub model.
- **Przygotowanie tekstu.** Przejrzymy pomyłki z prób treningowych i wkład słów w decyzje. Jeśli brakuje kontekstu, porównamy pojedyncze słowa z parami słów. Jeśli problemem są nietypowe zapisy wyrazów, sprawdzimy krótkie fragmenty znaków.
- **Mały zbiór i podobne szablony.** Oba modele porównamy na tych samych kilku podziałach `train.csv`, trzymając podobne wiadomości razem. Zmienimy model, jeśli Bayes regularnie ograniczy fałszywe alarmy przy podobnym recall albo wykryje więcej spamu przy podobnej liczbie alarmów. W końcowej ocenie sprawdzimy osobno cztery podobne spamy i pozostałe 16. Duża różnica będzie powodem do sprawdzenia modelu na nowych szablonach.
- **Współczesna poczta.** Korpus jest mały i historyczny, a proporcje klas ustalono na potrzeby zajęć. Skuteczność na dzisiejszych wiadomościach wymagałaby oceny na osobnym, nowszym zbiorze.
