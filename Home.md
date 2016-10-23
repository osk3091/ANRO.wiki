# **ANRO**
## Laboratorium pierwsze - wprowadzenie do ROS
### 1. Cel ćwiczenia:
Celem niniejszego ćwiczenia było stworzenie programu, 
który pozwala na sterowanie obiektem za pomocą klawiszy.
### 2. Założenia:
Program do sterowania obiektem będzie napisany w C++. Sterowanie będzie się odbywało przy pomocy klawiszy "W","A","S","D".
### 3. Opis programu:
Składowe programu:

* ao_turtle.cpp - główny program obsługujący sterowanie żółwiem
* start_turtle.launch - zawiera informacje o pakietach, które będą używane w trakcie działania programu
* package.xml - zawiera informacje o pakiecie i bibliotekach, które zostały załączone do pakietu
* CMakeLists.txt - zawiera wszystkie informacje o plikach składowych potrzebnych do zbudowania pakietu.

### 4. Podsumowanie:
Sterowanie żółwiem działa poprawnie, jednakże występują zauważalne opóźnienia reakcji na naciśnięte klawisze.