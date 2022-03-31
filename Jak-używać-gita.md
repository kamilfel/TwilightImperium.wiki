Podstawowe komendy gita, które mogą się przydać (używa się ich praktycznie po kolei wprowadzając zmiany do kodu pomiędzy `git checkout` a `git add`):
* `git clone <adres repozytorium>` - pierwsze pobranie repo (_repozytorium_) i sposób na naprawienie swojej lokalnej wersji - usuń wszystko i pobierz od nowa;
* `git pull origin` - zaktualizowanie repo do wersji, która znajduje się na GitHubie;
* `git branch --list` - wyświetlenie listy branchy, które istnieją w repo - pracuje się głównie na branchach (gałęziach bocznych) żeby później zmiany przenieść do main`a;
* `git checkout <nazwa_brancha>` - przejście na wybranego brancha;
* `git checkout -b <nazwa_brancha>` - to samo co wyżej, ale powoduje utworzenie brancha jeśli dotychczas go nie było;
* `git status` - wyświetla informacje o stanie lokalnego repo - które pliki zostały zmienione, które dodane i inne;
* `git add <nazwa pliku>` - dodaje pliki do paczki, którą chce się zapisać jako gotową zmianę na branchu;
* `git commit` - zapisanie paczki zmian - wyświetli się dodatkowe okno, w której pierwszej linijce należy wpisać krótki opis zmiany;
* `git commit -m <krótki opis>` - to samo co powyżej, ale opis wpisujemy już w konsoli a nie w nowym oknie;
* `git push origin <nazwa brancha>` - wypchnięcie zmian na repo GitHubowe. Powinno się unikać zmian bezpośrednio na main`a. Z jednej strony trochę wydłuży to pracę, ale będzie to takie wprowadzenie do pracy w zespole projektowym;

Dodatkowe komendy, które będę wstawiał, gdy sobie przypomnę:
* `git branch remove <nazwa_brancha>` - komenda do usunięcia brancha, na którym już nie będzie się pracować - najczęściej po wypchnięciu zmian na GitHuba i połączeniu ich z mainem usuwa się starego brancha, bo do nowej zmiany i tak tworzy się nową gałąź.