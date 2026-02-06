# SUDOKU 9x9

Joc Sudoku 9x9 în browser, cu timer, nivele de dificultate, tastatură numerică și opțiune de hint (highlight).

## Demo
https://trifalex.github.io/sudoku/

## Scopul jocului
Completează grila de 9x9 cu cifre de la 1 la 9.

## Reguli
- Fiecare rând trebuie să conțină cifrele 1–9 fără repetiții
- Fiecare coloană trebuie să conțină cifrele 1–9 fără repetiții
- Fiecare pătrat 3x3 trebuie să conțină cifrele 1–9 fără repetiții

## Funcționalități
- **Timer** (pornește automat la „Joc Nou” și se oprește când ai rezolvat sau când folosești „Rezolvă”)
- **Hint (toggle)**: evidențiază toate celulele care conțin același număr ca cel selectat
- **Number Pad (1–9)**: introduci numere doar din butoane
- **Ascundere automată număr** din number pad când a fost folosit de **9 ori** în grilă
- **Responsive** (adaptat pentru mobil)

## Niveluri de dificultate (celule de completat)
În cod, dificultatea înseamnă câte celule sunt eliminate din soluția completă (adică rămân goale și trebuie completate):

- **Ușor:** 40 celule de completat
- **Mediu:** 50 celule de completat
- **Greu:** 60 celule de completat

## Controale / Butoane
- **Joc Nou:** generează un puzzle nou (în funcție de dificultate) și resetează timer-ul
- **Verifică:** marchează celulele completate:
  - verde = corect
  - roșu = greșit
- **Rezolvă:** completează automat soluția și oprește timer-ul
- **Hint:** ON/OFF pentru highlight pe numărul selectat

## Sfaturi
- Începe cu rândurile/coloanele care au cele mai multe cifre deja completate
- Verifică fiecare pătrat 3x3 și caută cifrele lipsă
- Folosește eliminarea: unde nu poate sta o cifră, rămâne varianta corectă
