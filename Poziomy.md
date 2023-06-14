W ramach gry zaimplementowano generator poziomów z plików CSV. Przykładowy plik można wygenerować w bardzo prosty sposób korzystając z ogólnodostepnych programów do manipulacji arkuszami kalkulacyjnymi. W ramach takiego generatora należy stworzyć nowy arkusz, gdzie każda komórka odpowiada za obiekt klocka o rozmiarze 1x1 unit, co przekłada się na prostą i klarowną wizualizację wygenerowanych elementów oraz generuje schludne, łatwe w skalowaniu i edycji poziomy. W ramach generatora wyróżnić można kilka rodzajów wartości komórek, które odpowiadają za różne elementy na wygenerowanym poziomie. Dostępne wartości elementów:
* WALL — element ściany o domyślnym rozmiarze 1x1 unit stanowiący podstawowy budulec poziomu, w postaci barier dla gracza oraz przeciwników,
* PSPAWN — miejsce pojawiania się gracza, start poziomu,
* ENEMY1 — miejsce pojawiania się przeciwników nr 1,
* ENEMY2 — miejsce pojawiania się przeciników nr 2.
Po skończonej edycji takiego poziomu należy go następnie zapisać w postaci pliku .csv przekopiować do katalogu z grą. System gry w sposób dynamiczny przemapuje i wygeneruje oczekiwany poziom oraz automatycznie wygeneruje na nim siatkę poruszania się _navmesh_, tak aby poziom był niezwłocznie gotowy do gry, a przeciwnicy mogli się w nim poruszać w nieskrępowany sposób spełniając podstawowe założenia gry.

Przykładowy wygląd arkusza kalkulacyjnego używanego do generacji poziomu:
![image](https://github.com/krzysztofwodecki/synthwave-havoc/assets/77665045/ed743459-66c5-49bf-bae9-c9a85b0929b9)
