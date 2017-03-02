#Instrukcja uruchomienia grupy robotów miniRyś
## Krok 1: Zasilanie 
### Uwagi wstępne
Roboty są zasilane z pakietów baterii litowo-polimerowych. Podczas pracy z robotem należy zachować szczególną ostrożność, ponieważ uszkodzenie baterii może prowadzić do gwałtownego pożaru.  Baterie do robotów znajdują się w dwóch pudełkach, w jednym są rozładowane a w drugim naładowane.
W przypadku braku pewności co do stanu naładowania baterii, przed rozpoczęciem użytkowania należy podłączyć tester baterii i sprawdzić stan naładowania.
### Zasilanie z baterii 
Roboty podczas pracy w trybie jazdy powinny być zasilane z baterii. W pierwszej kolejności należy wyjać baterię z pudełka z napisem naładowane. Następnie umieścić baterię w przeznaczonym do tego miejscu pokazanym na zdjęciu.

![Mocowanie baterii](https://github.com/GroupOfRobots/RobotDocs/blob/master/img/wiki/batterymounting.jpg)

Następnie należy podłączyć złącze balanesera. 

![](https://github.com/GroupOfRobots/RobotDocs/blob/master/img/wiki/balanserconnection.jpg)

Po czym złącze zasilające robota 

![](https://github.com/GroupOfRobots/RobotDocs/blob/master/img/wiki/batteryplug.jpg)

Na koniec należy unieruchomić baterię we wnęce poprzez zaciśnięcie opaski. 

![](https://github.com/GroupOfRobots/RobotDocs/blob/master/img/wiki/batterymounted.jpg)

### Zasilanie z sieci 
Podczas pracy stacjonarnej istnieje możliwość zasilania robota przy pomocy zasilacza. Wystarczy do złącza zasilania robota podłączyć odpowiedni zasilacz.

![](https://github.com/GroupOfRobots/RobotDocs/blob/master/img/wiki/supplyplug.jpg) 

Podczas pracy należy zadbać o to aby silniki nie przebywały długo w stanie Enable, jeżeli tak się stanie potrafią znacznie się nagrzać co może prowadzić do ich uszkodzenia. Wyłączyć silniki można albo z poziomu programu albo skryptem z poziomu konsoli. 
## Krok 2: Uruchomienie robota
W celu uruchomienia robota należy przełączyć włącznik zasilania do pozycji ON,

![](https://github.com/GroupOfRobots/RobotDocs/blob/master/img/wiki/powerbutton.jpg)

po czym niezwłocznie wcisnąć przycisk uruchamiania płytki (POWER) BeagleBone, jak na zdjęciu

![](https://github.com/GroupOfRobots/RobotDocs/blob/master/img/wiki/bonebuttons.jpg)

Diody LED na płytce powinny sygnalizować stan bootowania systemu miganiem, po prawidłowym uruchomieniu na diodach LED powinien zostać wyświetlony stan naładowania baterii.

![](https://github.com/GroupOfRobots/RobotDocs/blob/master/img/wiki/bonebuttons.jpg)

Jeżeli tak się nie stanie należy upewnić się że sieć bezprzewodowa z której korzysta robot jest dostępna. Domyślnie po poprawnym uruchomieniu robot powinien na chwilę uruchomić silniki, po czym przejść w stan oczekiwania. 
## Krok 3: Uruchomienie pozostałych komponentów
Aby rozpocząć pracę z robotem należy ustanowić połączenie ssh za pomocą którego będzie możliwa kontrola nad robotem. 
Końcówka adresu IP robota jest napisana na zderzaku. Początek każdego adresu to 192.168.1.(tutaj 3-cyfrowa końcówka adresu z robota)

Aby rozpocząć tworzenie oprogramowania na robota należy przeprowadzić konfigurację IDE która opisana jest w sekcji Konfiguracja komputera
Na robotach można uruchomić przykładowe aplikacje np sterowanie robota z klawiatury. 
