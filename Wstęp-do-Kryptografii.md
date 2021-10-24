1. Kryptologia

Dziedziną nauki zajmującą się kryptografią i kryptoanalizą jest kryptologia. W ramach tej dziedziny wprowadza się pewne usystematyzowanie pojęć. Ogólnie szyfrowanie wiadomości jawnej realizowane jest jako algorytm: E(M, KE)=C, gdzie E to algorytm szyfrujący, M to szyfrowana wiadomość, KE klucz szyfrujący, C uzyskany szyfrogram. Deszyfrowanie jest natomiast procedurą D(C, KD)=M, gdzie D to algorytm szyfrujący, natomiast KD to klucz deszyfrujący. Jeśli klucz deszyfrujący jest symetryczny z kluczem szyfrującym, to kryptografię taką nazywamy kryptografią symetryczną. W kryptografii symetrycznej algorytm deszyfrowania wyznaczany jest w prosty sposób (zgodny z rodzajem symetrii kluczy) przez algorytm szyfrujący. Jest to tzw. kryptografia klucza prywatnego, ponieważ jej bezpieczeństwo zależy w pełni od tajności kluczy szyfrującego/deszyfrującego. Dla przykładu symetrii identycznościowej, kiedy klucze prywatne są sobie równe, KE = KD, algorytm deszyfrowania jest odwrotnością algorytmu szyfrowania:  D=E-1. Szczególnym przypadkiem kryptografii klucza prywatnego jest kryptosystem, w którym algorytm szyfrujący (czyli też szyfrogram) nie zależy w ogóle od klucza: mamy wtedy do czynienia z bezpieczeństwem szyfrogramu opartym tylko na tajności algorytmu szyfrowania/deszyfrowania (D=E-1). Ma to liczne wady, i jest zwykle cechą niepożądaną w kryptografii, ponieważ raz wprowadzony system nie ma zmiennego parametru i jest bardzo podatny na techniki kryptoanalizy. Niemniej jednak zdarzają się przykłady wykorzystania takiego typu kryptografii w nowoczesnej historii.

 

 

Całą historyczną kryptografię (począwszy od skytale(https://en.wikipedia.org/wiki/Scytale), szyfru Cezara(http://www.algorytm.edu.pl/wstep/49-szyfr-cezara-cz-i.html , http://www.cryptography.ovh.org/index.php?page=cezar), szyfrów mnichów średniowiecznych, i szyfrów pojawiających się masowo w renesansie) można sklasyfikować jako kryptografię symetryczną dwóch podstawowych kategorii: szyfrów podstawieniowych i szyfrów przestawieniowych.

 

W szyfrujących algorytmach podstawieniowych elementy jakiegoś alfabetu zastępowane są innymi znakami tego alfabetu według pewnej funkcji podstawieniowej. Ogólną grupę szyfrów podstawieniowych możemy podzielić na proste szyfry podstawieniowe (w których każdemu znakowi szyfrowanej wiadomości odpowiada dokładnie 1 znak podstawieniowy – przykładem jest szyfr Cezara), homofoniczne szyfry podstawieniowe (w których każdemu znakowi szyfrowanej wiadomości odpowiada pewien zbiór znaków podstawieniowych), wieloalfabetowe szyfry podstawieniowe (stanowią złożenie wielu prostych szyfrów podstawieniowych – w których zmiana alfabetu następuje np. w funkcji pozycji znaku) oraz poligramowe szyfry podstawieniowe (w których szyfrowane są grupy znaków).

 

Dwie pierwsze grupy szyfrów podstawieniowych klasyfikowane są też jako szyfry strumieniowe (są wykonywane niezależnie dla każdego elementu – znaku – wiadomości), natomiast dwie ostatnie jako szyfry blokowe (są wykonywane niezależnie dla pewnych podciągów elementów w wiadomości). Z kolei w drugiej obszernej kategorii szyfrów przestawieniowych, mieszczą się wszystkie algorytmy których działanie sprowadza się do tego, że w szyfrogramie pojawiają się wszystkie (i tylko te) elementy (znaki) znajdujące się w szyfrowanej wiadomości. Możliwości realizacji takich szyfrów dla n elementowej wiadomości jest tyle ile istniejących funkcji permutacyjnych (czyli n!). Przykładem są tu szyfry kolumnowe, które polegają na zapisie wiadomości w kolumnach o określonych długościach i odczytu w poprzek (wierszami) – tak właśnie działała grecka skytale. Dalsza ewolucja kryptosystemów symetrycznych sprowadzała się do coraz bardziej złożonych kombinacji szyfrów przestawieniowych i podstawieniowych, realizowanych coraz częściej w sposób sprzętowy, aż wreszcie na komputerach (najnowszy kryptosystem rozwinięty w ramach tej ścieżki to AES, zastępujący starzejące się warianty DES).

 

 

Kryptoanaliza systemów kryptografii symetrycznej to odtwarzanie wiadomości z szyfrogramów, realizowane przez stopniowe poznawanie klucza, zwykle dzięki wnioskowaniu (czasem zgadywaniu) o wiadomościach zawartych we wcześniej przechwyconych szyfrogramach tych systemów. W przyjętej nomenklaturze pojęciowej nazywa się to łamaniem szyfru, przy czym udane łamanie to tzw. metoda. Metody kryptoanalizy systemów symetrycznych ogólnie mieszczą się w trzech podstawowych kategoriach. Pierwsza kategoria metod to łamanie szyfrów z dostępnymi szyfrogramami – dysponując danymi:

C1=E(M1, k), C2=E(M2, k), ..., Cn=E(Mn, k),

przeprowadza się wnioskowanie o wiadomościach M1, M2, ..., Mn, kluczu k lub o algorytmie wyprowadzenia Mn+1 z Cn+1=E(Mn+1, k). Szczególnym przypadkiem tej kategorii jest łamanie z wybranym szyfrogramem, kiedy dysponuje się dowolnie wybranymi szyfrogramami. Druga kategoria metod, to łamanie ze znaną wiadomością – dysponując danymi:

M1, C1=E(M1, k), M2, C2=E(M2, k), ..., Mn, Cn=E(Mn, k),

przeprowadza się wnioskowanie o kluczu k, lub o algorytmie wyprowadzenia Mn+1 z Cn+1=E(Mn+1, k).

 

 

Podkategorią tych metod są metody łamania szyfrogramu z wybranymi (dowolnymi) wiadomościami, przy czym ich szczególnym przypadkiem są metody łamania z adaptacyjnie wybieranym tekstem jawnym, przy których możliwość dobierania szyfrowanych wiadomości jest ciągła. Trzecia kategoria metod, to łamanie szyfrów z wybranym kluczem (realizowana, gdy w systemie następują częste zmiany klucza szyfrującego) – dysponując danymi:

k1, C1=E(M1, k1), k2, C2=E(M2, k2), ..., kn, Cn=E(Mn, kn)

przeprowadza się wnioskowanie o algorytmie wyprowadzenia klucza kn+1,  czyli o algorytmie wyprowadzenia Mn+1 z Cn+1=E(Mn+1, kn+1). Najpowszechniejsze z metod kryptoanalizy są metody drugiej kategorii, natomiast metody łamania z wybranym kluczem są najrzadziej spotykane, jednak stanowią największe niebezpieczeństwo dla bardziej zaawansowanych nowoczesnych szyfrów bloków takich jak TripleDES czy nawet AES. Jakkolwiek nie istnieją sprawdzone przepisy metod łamania tych zaawansowanych kryptosystemów symetrycznych, brak także jakiejkolwiek gwarancji pozostania takiego stanu rzeczy. Każdy algorytm kryptografii symetrycznej może być złamany (za wyjątkiem szyfru one-time pad), natomiast pojęcie jego bezpieczeństwa łączy się bezpośrednio ze złożonością obliczeniową metody łamania. Im algorytm silniejszy (pociągający za sobą większą złożoność obliczeniową metod łamania) tym większe jego bezpieczeństwo. Postępujący coraz szybciej (wykładniczy zgodnie z prawem Moorea) wzrost mocy obliczeniowej komputerów powoduje, że techniki kryptoanalizy są coraz bardziej wydajne. Nie wiadomo, w którym momencie okaże się, że wprowadzanie coraz bardziej złożonych kryptosystemów symetrycznych przestanie być opłacalne z powodu krótkiego czasu ich bezpieczeństwa, ale wiele wskazuje na to, że stać się to może nawet w kilkuletniej perspektywie.

 

 

Nie mniej jednak, w trakcie tej swoistej ewolucji złożoności kryptosystemów symetrycznych, nie brak było w rozwoju kryptografii także zmian wprowadzających nową jakość. Dwie takie rewolucyjne zmiany to dowód matematyczny – przeprowadzony we wczesnych latach 40 przez Shannona – bezwarunkowego bezpieczeństwa symetrycznego kryptosystemu one-time pad(na przeszkodzie realizacji którego stawał problem dystrybucji losowych kluczy o długościach wiadomości), oraz realizacja w latach 70 pierwszych kryptosystemów asymetrycznych (rozwiązujących problem dystrybucji klucza dla systemów symetrycznych przez implikację kryptografii asymetrycznej – protokół Diffiego-Hellmana, i wprowadzających całkowicie asymetryczna kryptografię – RSA). Zgodnie z opisem w poprzednim punkcie, bezpieczeństwo systemów kryptografii asymetrycznej wiąże się ze złożonością obliczeniową trudnych problemów matematycznych leżących u ich podstaw. Aczkolwiek ze względu na znalezienie wydajnych algorytmów kwantowych i zbliżającej się perspektywie (co prawda nie do końca jeszcze jasnej) możliwości zbudowania kwantowego komputera, bezpieczeństwo to staje pod znakiem zapytania.

 

 

Z powyższej dyskusji wyłaniałby się więc dość pesymistyczny obraz przyszłości kryptografii. Jednak w latach 80 zwrócono uwagę ponownie na problem dystrybucji klucza. W tej sferze nadzieją nowoczesnej kryptografii jest paradoksalnie informatyka kwantowa napierająca na rozpowszechnione systemy klucza publicznego. W ostatnich latach, co więcej, okazało się, że jest to nadzieja całkiem dobrze spełniona – przyszłość kryptografii, jak się wydaje w dużej części może leżeć w kryptografii kwantowej(https://pl.wikipedia.org/wiki/Kryptologia_kwantowa ,

 http://www.ftj.agh.edu.pl/~adamowski/wyklady_pok/r9.pdf , 

http://www.centrum.bezpieczenstwa.pl/artykuly/krypt_kwant.pdf ).

 
 

___________________________________________________________________________
2. Poufność danych i techniki szyfrowania

Poufność danych może być zapewniona na dwa podstawowe sposoby: fizyczne ograniczenie dostępu dla małej grupy uwierzytelnionych podmiotów lub zaszyfrowanie wiadomości jawnej tak, aby mogły je odczytywać tylko powołane osoby posiadające specjalną informację nazywaną kluczem. W niniejszym wykładzie zostaną omówione podstawowe techniki szyfrowania w postaci szyfrów historycznych (wchodzących w skład kryptografii symetrycznej), które zapewniały pewien stopień poufności danych setki lat temu. Różne zaawansowane kombinacje i wariacje omówionych dalej podstawowych technik szyfrowania były i są używane na przestrzeni całej historii kryptografii (także wczasach współczesnych, wspomagane algorytmami realizowanymi z wykorzystaniem komputerów).

 

 
2.1. Szyfr podstawieniowy

Szyfry podstawieniowe to szyfry, opierające się na podstawieniu pod znaki ciągu jawnego innych znaków, co w rezultacie tworzy szyfrogram. Informacja o tym, które znaki zostały zastąpione (z reguły dająca się przedstawić w postaci funkcji) stanowi symetryczny klucz kryptograficzny, umożliwiający szybkie odszyfrowanie tajnej wiadomości. Wśród szyfrów podstawieniowych wyróżnić można szyfry monoalfabetyczne i polialfabetyczne (w których przy szyfrowaniu podstawia się znaki z odpowiednio jednego, oryginalnego alfabetu lub z wielu dodatkowych alfabetów, które także stają się częścią klucza symetrycznego).

 

 
2.1.1. SZYFR CEZARA

Szyfr Cezara to jeden z najprostszych i najbardziej znanych szyfrów podstawieniowych. Jest to przykład szyfru monoalfabetycznego (jednej literze w alfabecie jawnym odpowiada jedna i tylko jedna litera alfabetu tajnego). Był używany już w starożytności przez rzymskiego wodza Juliusza Cezara. W szyfrze Cezara każdemu znakowi tekstu jawnego odpowiada dokładnie jeden inny znak szyfrogramu, przesunięty w alfabecie o określoną liczbę znaków. Dla przykładu przesunięta litera C w angielskim alfabecie o 4 znaki to G.

 

 Image may contain: 1 person, closeup

Nie należy mylić tego szyfru z przestawieniowym. Jest to szyfr podstawieniowy (za każdą literę szyfru jawnego podstawiana jest litera szyfrogramu), jedynie klucz jest przesunięciem litery w alfabecie.

 

(PRZYKŁAD:)__________________________________________________________________

Tak więc wiadomość ALA MA KOTA możemy zaszyfrować kluczem o przesunięciu w alfabecie np. 5, wówczas otrzymamy szyfrogram: FQF RF PTYF.

W tym przypadku kluczem jest liczba 5 (adresat aby odczytać wiadomość musi wiedzieć o ile musi przesunąć litery w drugą stronę aby otrzymać tekst jawny). .Jako adresat odczytujemy wiadomość wiedząc, że przesunięcie wynosi 5. Każdą literę szyfrogramu FQF RF PTYF przesuwamy do tyłu o 5 i otrzymujemy ALA MA KOTA.Image may contain: text

____________________________________________________________________________

 

Dzisiejsza (ale także historyczna) technika obliczeniowa bez większego problemu pozwala złamać taki szyfr – zatem nie zapewnia on wygórowanej gwarancji bezpieczeństwa, chociażby dlatego że dla omawianego alfabetu jest tylko 25 możliwych podstawień (co przekłada się na niską złożoność kluczy). 
2.1.2. SZYFR VIGENERE'A

Szyfr Vigenere'a należy do grupy szyfrów polialfabetycznych (uogólnienie szyfrów monoalfabetycznych na większą liczbę przekształceń). Pochodzi z XVI wieku. W celu zaszyfrowania i odszyfrowania wiadomości należy wykorzystać specjalną tabelę: 

 

by zaszyfrować wiadomość należy najpierw ustalić klucz, który będą znali zarówno nadawca jak i odbiorca. W przypadku szyfru Cezara była to liczba, którą należało dodać do pozycji litery w alfabecie, aby otrzymać literę szyfru. Dla każdej litery wiadomości przesunięcie to było identyczne, a co za tym idzie bardzo łatwo przewidywalne, szczególnie że alfabet ma niewielką skończoną ilość liter .W przypadku szyfru Vigenere'a kluczem jest słowo. Im dłuższe i bardziej zróżnicowane słowo tym szyfr jest  bezpieczniejszy. Każda litera klucza określa przesunięcie alfabetu względem którego będzie szyfrowana dana część wiadomości jawnej. 

Na przykładzie pokażemy jak zaszyfrować wiadomość szyfrem Vigenere'a:

Wybierzmy klucz np. KOMIL

Wiadomość jawna: BARDZO WAZNA WIADOMOSC

Teraz zapisujemy klucz tyle razy, aby pokrył długość naszej wiadomości jawnej.

W naszym przypadku będzie to:

KOMILK OMILK OMILKOMIL

dla wiadomości jawnej:

BARDZO WAZNA WIADOMOSC

Zestawiamy te 2 ciągi aby rozpocząć szyfrowanie wiadomości:No automatic alt text available.

W pierwszym rzędzie tabeli zaznaczamy literę klucza - pierwsza litera  to K. Następnie patrzymy w dół aż napotkamy literę tekstu do zaszyfrowania – w naszym przypadku to litera B. Zapisujemy następnie pierwszą literę z lewej strony w tym samym wierszu co napotkana uprzednio litera, wychodzi litera R. Dla kolejnych liter postępujemy analogicznie i tak dla litery klucza O i litery wiad. jawnej A, litera szyfrogramu to M; dla litery klucza M i litery wiad. jawnej R, litera szyfrogramu to F itd.

Otrzymujemy szyfrogram następującej treści RMFVOE IORCQ IWSSEYCKR.

Aby odszyfrować wiadomość należy w pierwszej kolumnie od lewej znaleźć literę odpowiadającą literze szyfrogramu, a w pierwszym wierszu od góry literę klucza. Litera testu jawnego (odszyfrowana) znajduje się w miejscu przecięcia kolumny i wiersza. K i R daje B, O i M daje A itd.No automatic alt text available. No automatic alt text available.

Aż do XIX wieku metoda ta wydawała się nie do złamania. Jednak opierając się na obserwacjach, że powtórzenia w szyfrogramie mogą odpowiadać powtórzeniom w kluczu i wiadomości jawnej zaistniała możliwość złamania szyfru za pomocą kryptoanalizy statystycznej.