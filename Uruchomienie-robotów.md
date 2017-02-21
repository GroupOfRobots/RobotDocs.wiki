#Instrukcja uruchomienia grupy robotów miniRyś
## Krok 1: Zasilanie 
Roboty są zasilane z pakietów baterii litowo-polimerowych. Podczas pracy z robotem należy zachować szczególną ostrożność, ponieważ uszkodzenie baterii może prowadzić do gwałtownego pożaru. Przed uruchomieniem robota należy podłaczyć złącza baterii jak na rysunku poniżej. ??? W przypadku braku pewności co do stanu naładowania baterii, przed rozoczęciem uzytkowania należy podłączyć tester baterii i sprawdzić stan naładowania jak na zdjęciu. ??? W przypadku sygnalizacji dźwiękowej należy podłączyć baterię do ładowarki bądź skorzystać z innej naładowanej baterii. 
Po prowidłowym podłączeniu naładowanej baterii możemy przejść do następnego kroku. 
## Krok 2: Uruchomienie robota
W celu uruchoienia robota należy przełoaczyć włacznik zasilania do pozycji ON, po czym niezwłocznie wcisnąć przycisk uruchamiania płytki BeagleBone, jak na zdjęciu ??? Diody LED na płytce pozinny sygnalozować stan bootowania ststemu miganiem, po przwidłowym uruchomieniu na diodach LED powinien zostać wyświetlony stan naładowania baterii. Jeżeli tak się nie stanie nalezy upewnić się że sieć bezprzewodowa z której korzysta robot jest dostępna. Domyślnie po poprawnym uruchomieniu robot powinien na chwilę uruchomić silniki, po czym przejśc w stan oczekiwania. 
## Krok 3: Urochomienie pozostałych komponentów
Aby rozpocząć pracę z robotem należy ustanowić połacznie ssh za pomocą którego będzie możliwa kontrola nad robotem. 
Tablica adresów ip robotów ??? 
Aby rozpocząć tworzenie oprogramowania na robota należy przeprowadzić konfigurację IDE która opisana jest w sekcji Konfiguracja komputera
Na robotach można uruchomić przykładowe aplikacje np sterowanie robota z klawiatury. 
