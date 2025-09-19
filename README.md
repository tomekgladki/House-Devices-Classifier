# Klasyfikacja urządzeń domowych po poborze prądu

Projekt wykorzystujący Ukryte Modele Markowa do rozpoznawania urządzeń domowych na podstawie ich poboru energii elektrycznej.

## Autorzy
- Kamil Zaborniak
- Tomasz Gładki

## Opis projektu
Celem projektu było wytrenowanie modeli do automatycznego rozpoznawania urządzeń domowych na podstawie danych o poborze prądu. Projekt został zrealizowany w ramach przedmiotu Metody Klasyfikacji i Redukcji Wymiaru.

## Dane
Dane pochodzą ze zbioru **REDD** (http://redd.csail.mit.edu/) i zawierają:
- Pomiary poboru mocy (active power) 
- 5 urządzeń: 3 żarówki, lodówka, mikrofalówka
- Pomiary co ~20 sekund
- Okres pomiarowy: 16.04.2011 - 21.04.2011
- ~15 000 pomiarów

## 🧠 Metody
Wykorzystaliśmy **Ukryte Modele Markowa (HMM)** do klasyfikacji:
- Modelowanie sekwencji poboru mocy jako procesów stochastycznych
- Automatyczne wykrywanie ukrytych stanów urządzeń
- Klasyfikacja na podstawie obserwowanego poboru energii
