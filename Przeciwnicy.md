# Przeciwnicy
Strona poświęcona rodzajom przeciwników oraz zaimplementowanej do ich działania sztucznej inteligencji, gdyż jest ona newralgiczna do poprawnego działania gry i założonej mechaniki gry.

Podstawowymi elementami sztucznej inteligencji przeciwników są zachowania i efektory.

Przeciwnicy poruszają się w sposób losowy dobierając miejsca, do których chcą się udać. Jest to ich podstawowe ustawienie, które działa w momencie bezczynności. W momencie, w którym w obszarze widzenia przeciwnika pojawi się gracz podstawowe zachowanie jest nadpisywane przez algorytm śledzenia użytkownika, który jest unikatowy dla obu rodzajów przeciwników. Następnie przeciwnicy w momencie, gdy ruch gracza sprowadzi je na ściany będzie dążyć według zaimplementowanego algorytmu do zapobiegania kolizjom z otoczeniem poprzez zastosowanie wektorów ruchu przeciwnych do tych dążących do rzeczonej kolizji. Przeciwnicy w momencie dużego nagromadzenia ich w jednej lokacji używają skryptu zachowań, który powoduje utrzymanie stałej odległości między nimi celem ograniczenia efektu zatłoczenia powodującego spadki wydajności oraz będącym przykładowym czynnikiem powodujących nieoczekiwane działanie gry. Skrypt ten powoduje również naturalne rozproszenie przeciwników wokół gracza znacząco zwiększając poziom trudności gry, ponieważ zmniejsza pole manewru oraz pole ucieczki gracza. 

## Diaboł
![image](https://github.com/krzysztofwodecki/synthwave-havoc/assets/77665045/7cc03c87-f446-464b-8ec2-840cb1a6861f)

Pierwszy ze stworzonych przeciwników, którego celem jest przepychanie gracza utrudniając mu poruszanie się na planszy oraz unikanie pocisków, Jego zachowaniem jest utrzymywanie stałego kontaktu z użytkownikiem zmieniając jego wektor ruchu. Każdorazowe zetknięcie z graczem okupione jest jednak odrzutem przeciwnika, który stanowi swojego rodzaju przerwę między jego atakami pozwalając graczowi na zmianę trajektorii ruchu na unikającą następnego zderzenia. 

## Diabulec
![image](https://github.com/krzysztofwodecki/synthwave-havoc/assets/77665045/fe9eccc7-6762-4ba4-a83b-2c2002889302)

Drugi przeciwnik, którego celem jest utrzymywanie stałej odległości od przeciwnika oraz zasypanie go mnogością pocisków, między którymi gracz musi lawirować, tak aby go nie trafiły i w konsekwencji nie zabiły. Strzelanie odbywa się w kierunku patrzenia przeciwnika, czyli w domyśle w stronę zwróconą do gracza, a każdorazowe wystrzelenie równa się odrzutem, który wymusza na nim dodatkowy ruch i utrudnia graczowi trafienie ruchomego obiektu.