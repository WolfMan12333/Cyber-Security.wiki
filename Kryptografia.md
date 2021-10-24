Tutoriale z Kryptografii

# **Wstęp do Kryptografii**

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

# **Wstęp do Kryptografii część II**

2. Szyfr przestawieniowy,  macierzowy

Jest to szyfr opierający się o przestawienia liter w tekście. Najprostszą metodą realizacji tego szyfru jest odwrócenie napisu. Np. tekst 'Tekst jawny' można zaszyfrować jako 'Ynwaj tsket' odwracając kolejność. Metoda ta oczywiście nie zapewnia żadnego bezpieczeństwa.

Bardziej zaawansowaną odmianą tego szyfru jest szyfr macierzowy oparty na figurze geometrycznej. Szyfrowanie polega na wprowadzaniu tekstu do macierzy figury wierszami, a następnie odczytywanie go kolumnami. Rozważmy dla przykładu kwadrat o szerokości 5 i tekst do zaszyfrowania ' Tekst do zaszyfrowania kwadratem'.

 1 2 3 4 5 
 _____ 
1|Tekst| 
2|dozas| 
3|zyfro| 
4|wania| 
5|kwadr| 
 -----
 
6 atem 

Otrzymujemy szyfrogram:

Tdzwkaeoyawtkzfnaesaridmtsoar.

Kluczem w tym przypadku jest kwadrat o długości boku 5. Aby dokonać deszyfracji należy wpisać szyfrogram w ten sam kwadrat ale tym razem kolumnami - ale w związku z tym, że nie wiemy czy tekst jawny pasował idealnie do kwadratu (w przykładzie akurat tak nie jest) trzeba zastanowić się jak odpowiednio go wpisać. Wystarczy policzyć liczbę znaków w szyfrogramie i odjąć od niej pole kwadratu (czyli dla rozważanego przypadku będzie to 29 - 25 = 4) - uzyskana liczba będzie wskazywać ile pierwszych kolumn będzie dłuższych o 1 od pozostałych. Jeżeli natomiast uzyskana różnica byłaby większa niż bok kwaratu wtedy każda z kolumn będzie odpowiednio dłuższa niż bok kwadratu (patrz przykład poniżej).

Wiadomość jawna: Tekst do zaszyfrowania kwadratem
Wiadomość jawna bez spacji: Tekstdozaszyfrowaniakwadratem
Bok kwadratu: 3

 123 
 ___ 
1 |Tek| 
2 |std| 
3 |oza| 
 --- 
4 szy
 5 fro 
6 wan 
7 iak 
8 wad 
9 rat 
10 em 

Szyfrogram: Tsosfwiwreetzzraaaamtdayonkdt (liczba znakow 29)

Aby oszyfrować powyższy szyfrogram kwadratem o boku 3 należy:

    obliczyć liczbę znaków w szyfrogramie: 29
    odjąć od niej pole kwadratu: 29 - 9 = 20
    uzyskany wynik jest większy niż bok kwadratu: 20 > 3
    ale 20 = 3 + 3 + 3 + 3 + 3 + 3 + 2, czyli każda z 3 kolumn będzie miała przynajmnije 3 (z boku kwadratu) + 6 (ponieważ w uzyskanej różnica 3 mieści się 6 razy) znaków i dwie pierwsze kolumny będą miały po jeszcze jednym znaku (to odpowiada 2 = 20 mod 3).

 

Szyfry przestawieniowe nie gwarantują żadnego bezpieczeństwa i są stosunkowo łatwe do złamania. Można tu wykorzystać metodę słów podobnych, często używanych zwrotów, podpisów itp.; dopasowując znane fragmenty można odnaleźć klucz, czyli zasady przestawienia.
One-time pad

Szyfrowanie one-time pad jest algorytmem, gdzie tekst jawny jest szyfrowany kluczem losowym o takiej samej długości jak tekst jawny. Klucz ten może być wykorzystywany dokładnie tylko raz. Jeśli klucz jest losowy i ściśle tajny, to szyfrowanie to zapewnia bezpieczeństwo doskonałe, gdyż szanse odgadnięcia klucza są takie same jak odgadnięcia całej wiadomości (klucz jest takiej samej długości jak wiadomość).

W ogólności długość klucza k może być dowolna w stosunku do długości oryginalnej wiadomości. Jednak w latach 1940, Claude Shannon przedstawił informacyjno-teoretyczne podstawy bezpieczeństwa informacji, stwierdzając, że ilość niepewności, jaką można wprowadzić do zakodowanej wiadomości nie może przekraczać ilości niepewności zawartej w kluczu, który został użyty do jej zakodowania. Z szyfrogramu (zaszyfrowanej postaci wiadomości) można więc zawsze, przy użyciu odpowiednio wyrafinowanych technik, uzyskać bez znajomości tajnego klucza pewną z góry określoną ilość informacji na temat oryginalnej treści, równą różnicy n – k. Poziom bezpieczeństwa szyfru zależy więc od długości klucza, i jest on absolutnie bezpieczny jedynie wtedy, gdy jest ona równa długości szyfrowanej wiadomości.

# **Wstęp do Kryptografi część III**

Wprowadzenie

Z matematycznego punktu widzenia szyfrowanie jest procesem matematycznym, w którym z oryginalnej wiadomości (rozumianej jako ciąg bitowy) M o długości n, przy pomocy ustalonego algorytmu matematycznego E uzyskujemy inny ciąg C o długości m:

                                                                                          E(M) = C

Odbiorca wiadomości dysponuje z kolei innym algorytmem D, matematycznie powiązanym z E w taki sposób, że przy jego pomocy z zaszyfrowanej wiadomości C uzyskujemy z powrotem oryginalną jej postać M, i zwanym algorytmem deszyfrującym:

 D(C) = M

We wczesnych latach kryptografii bezpieczeństwo szyfrowania opierało się na tajności algorytmu szyfrującego i deszyfrującego. Można jednak konstruować takie algorytmy, któ­rych wynik będzie zależał od dodatkowych danych wejściowych K, zwanych kluczem krypto­graficznym, które trzymane są w tajemnicy przez strony komunikacji, zaś same algorytmy mogą pozostać jawne. Proces szyfrowania i deszyfrowania można wtedy zapisać następująco:

E(M, K) = C

D(C, K) = M

(1-3)

Takie algorytmy, w których klucz szyfrujący oraz deszyfrujący są identyczne, bądź jeden jest w sposób jawny i obliczeniowo łatwy uzyskiwany z drugiego, nazywamy algorytmami symetrycznymi (z kluczem tajnym), w kontraście do odkrytych w latach 1970 asymetrycz­nych algorytmów z kluczem jawnym, wykorzystujących do szyfrowania oraz deszyfrowania dwa różne klucze, powiązane ze sobą matematycznie w taki sposób, że uzyskanie jednego na podstawie drugiego jest procesem trudnym obliczeniowo.

Kryptosystemy symetryczne

W algorytmach symetrycznych szyfrowanie wiadomości jawnej realizowane jest poprzez pewien algorytm szyfrujący (odpowiadający pewnemu systemowi kryptograficznemu, inaczej kryptosystemowi), sparametryzowany tzw. kluczem szyfrującym. Deszyfrowanie jest nato­miast procedurą odwrotną do algorytmu szyfrującego (w sensie wykorzystania klucza deszyfrującego).

Jeśli klucz deszyfrujący jest symetryczny z kluczem szyfrującym, to kryptografię taką nazywamy kryptografią symetryczną. Jest to klasa algorytmów, w których klucze szyfrujące i deszyfrujące są bezpośrednio powiązane, są zazwyczaj identyczne lub bezpośrednio w trywialny sposób wynikające jeden z drugiego. Klucz ten, nazywany kluczem prywatnym jest informacją tajną, którą znają jedynie nadawca i odbiorca.

 

W mechanizmach szyfrowania z kluczem prywatnym, zwanych także kryptosystemami symetrycznymi, do szyfrowania i deszyfrowania wiadomości używany jest ten sam tajny klucz, lub klucz deszyfrujący jest w sposób jawny i łatwy obliczeniowo uzyskiwany z klucza szyfrującego.

W ogólności długość klucza k może być dowolna w stosunku do długości oryginalnej wiadomości. Jednak w latach 1940, Claude Shannon przedstawił informacyjno-teoretyczne podstawy bezpieczeństwa informacji, stwierdzając, że ilość niepewności, jaką można wprowadzić do zakodowanej wiadomości nie może przekraczać ilości niepewności zawartej w kluczu, który został użyty do jej zakodowania. Z szyfrogramu (zaszyfrowanej postaci wiadomości) można więc zawsze, przy użyciu odpowiednio wyrafinowanych technik, uzyskać bez znajomości tajnego klucza pewną z góry określoną ilość informacji na temat oryginalnej treści, równą różnicy n[?][?][?]k. Poziom bezpieczeństwa szyfru zależy więc od długości klucza, i jest on absolutnie bezpieczny jedynie wtedy, gdy jest ona równa długości szyfrowanej wiadomości.

Dodatkowo, jeśli ten sam klucz będzie używany wielokrotnie do szyfrowania różnych wiadomości, to przy pomocy odpowiednich technik matematycznych można z dużym prawdopodobieństwem uzyskać treść oryginalnej wiadomości oraz postać samego klucza. Bezwarunkowe bezpieczeństwo może być zapewnione zatem jedynie przez szyfr, w którym długość klucza będzie równa długości wiadomości, oraz dany klucz będzie używany tylko raz. Szyfr taki nazywamy szyfrem Vernama, od nazwiska jego odkrywcy, lub alternatywnie szyfremone-time-pad i jest on w chwili obecnej jedynym absolutnie bezpiecznym znanym kryptografii klasycznej sposobem szyfrowania.

Bezpieczeństwo to jest jednak tylko pozornie bezwarunkowe, ponieważ ze stosowaniem kryptosystemów symetrycznych nieodłącznie wiąże się problem bezpiecznego uzgadniania klucza pomiędzy stronami bezpiecznej komunikacji – Alice i Bobem. Muszą oni w jakiś sposób bezpośrednio przekazać sobie tajne bity, fizycznie spotykając się ze sobą, lub korzystając z kuriera, w każdym jednak przypadku (z powodu wspomnianej we wstępie fundamentalnej podatności klasycznych nośników informacji na podsłuch), sposób ten nie będzie gwarantował absolutnego bezpieczeństwa. Zastosowanie absolutnie bezpiecznego szyfrowania Vernama wymagałoby dostarczenia odbiorcy kanałem klasycznym klucza o długości równej długości samej wiadomości, który w dodatku może być użyty tylko raz, zaś jego przechwycenie nie jest trudniejsze, niż gdyby tym samym kanałem wysłana została wiadomość w postaci jawnej – postępowanie takie zdaje się więc zupełnie nie mieć sensu. Przewaga tego podejścia polega jedynie na tym, że można jednorazowo przesłać dużą ilość kluczy (korzystając z silnie zabezpieczonego kanału fizycznego), które potem będą stopniowo wykorzystywane do szyfrowania pojedynczych wiadomości.

Mimo iż korzystanie z opisanego wyżej schematu z wykorzystaniem szyfrowania Vernama jest najsilniejszym znanym obecnie klasycznym schematem bezpiecznego przesyłania informacji, wobec jego niepraktyczności korzysta się obecnie na szeroką skalę z zapewniających mniejszy poziom bezpieczeństwa szyfrów bazujących na krótszym kluczu oraz wielokrotnym jego wykorzystywaniu, których jednak złamanie, o ile teoretycznie możliwe, jest ze względu na możliwości technologicznie niezwykle czasochłonne. Do używanych obecnie schematów należą m.in. Twofish, AES (aka Rijndael), Blowfish, RC4, 3DES, czy IDEA.

Kryptosystem symetryczny:

    Wspólny dla obu uczestników klucz tajny.
    Tożsamość problemu poufności wiadomości z problemem tajności klucza (wiadomość jest bezpieczna dopóki trzecia osoba nie pozna tajnego klucza).
    Problem dystrybucji klucza (jak uzgodnić wspólny klucz bez osób trzecich, będąc oddalonym o setki kilometrów).
    Problem skalowalności (dla 2 osób wymagany jest 1 klucz, dla 3 osób – 3 klucze, dla 4 osób – 6 kluczy,...,100 osób – 4950 kluczy).
    Autentyczność (tajność klucza nie zapewnia autentyczności – nie można wykazać formalnie która z dwóch potencjalnych stron jest rzeczywistym nadawcą).
    Podatność na techniki kryptoanalizy, czyli stopniowe poznawanie klucza.
    Każdy algorytm kryptografii symetrycznej może być złamany (poza szyfrem one-time-pad):
        Wnioskowanie (często zgadywanie) na podstawie wiadomości zawartych we wcześniej przechwyconych szyfrogramach.
        Wnioskowanie na podstawie szyfrogramu i znanych części wiadomości jawnej.
        Łamanie szyfrów z wybranym kluczem, gdy w systemie następują częste zmiany klucza.
    Im algorytm silniejszy (pociągający za sobą większą złożoność obliczeniową metod łamania) tym większe jego bezpieczeństwo.
    Postępujący coraz szybciej (wykładniczy zgodnie z prawem Moora) wzrost mocy obliczeniowej komputerów powoduje, że techniki kryptoanalizy są coraz bardziej wydajne.
    Nie wiadomo, w którym momencie okaże się, że wprowadzanie coraz bardziej złożonych kryptosystemów symetrycznych przestanie być opłacalne z powodu krótkiego czasu ich bezpieczeństwa, a wiele wskazuje na to, że stać się to może nawet w kilkuletniej perspektywie.

Rozróżniane są szyfry symetryczne strumieniowe i blokowe. W szyfrach strumieniowych szyfrowana jest cała wiadomość jednorazowo i sprawdzana, a w blokowych wiadomość dzielona jest na bloki zazwyczaj 64 bitowe lub 128 bitowe..

W szyfrze symetrycznym strumieniowym generowany jest potencjalnie nieskończony strumień szyfrujący, tworząc szyfrogram c (Cipher) poprzez wykonanie operacji XOR wiadomości m (Message) i strumienia szyfrującego s (Stream).

c = s XOR m

W celu odszyfrowania wiadomości wykonujemy identyczną odwróconą operację.

Wiemy, że x XOR x = 0, oraz x XOR 0 = x (operacja XOR została omówiona w poprzednim wykładzie), stąd:

m = m XOR 0 = m XOR s XOR s = c XOR s.

Kryptosystemy asymetryczne

Równocześnie z rozwojem kryptosystemów klucza prywatnego, pod koniec lat siedemdzie­siątych pojawiły się pierwsze nowoczesne techniki kryptografii asymetrycznej (nazywane kryptosystemami asymetrycznymi). Pod wpływem prac nad technikami prowadzonymi przez Ralpha Merkla, w 1976 Whitfield Diffie i Martin Hellman przedstawili algorytm dystrybucji klucza (nazywany protokołem Diffiego-Hellmana) opierający się na matematycznym proble­mie trudnym (dyskretnego logarytmu). Rok później Ron Rivest, Adi Shamir i Len Adelman w oparciu o te pomysły opracowali kryptosystem asymetryczny (który od ich inicjałów został nazwany RSA) bazujący na problemie faktoryzacji liczb na czynniki pierwsze.

Z klucza deszyfrującego, który w przypadku zastosowań zapewniających tajność komunikacji jest tajny (tzw. klucz prywatny), można w prosty sposób (w sensie złożoności obliczeniowej) uzyskać klucz szyfrujący (który będąc całkowicie jawnym, jest tzw. kluczem publicznym). Jednak uzyskanie klucza deszyfrującego (prywatnego) z klucza szyfrującego (publicznego) stanowi już problem matematycznie trudny. Klucz szyfrujący publiczny może być przekazany w sposób jawny stronie, która chciała przesłać tajną wiadomość.

 

Bezpieczeństwo schematu bazuje na złożoności obliczeniowej zagadnienia faktoryzacji liczb, które jest kluczowe w rozwiązywaniu problemu logarytmu dyskretnego. Nie dowiedziono jednak do chwili obecnej, czy znane współcześnie algorytmy faktoryzacji zapewniają najmniejszą możliwą złożoność, i czy nie ma prostszych sposobów rozwiązywania tego zagadnienia. Co więcej, znane są obecnie algorytmy kwantowe (kwantowy algorytm faktoryzacji Shor’a), które zapewniają eksponencjalne przyspieszenie, czyniąc problem faktoryzacji obliczeniowo łatwym; jednak ich praktyczne wykorzystanie wykracza na razie poza obecne możliwości technologiczne.

Bazując na oryginalnym pomyśle Diffiego-Hellmana, Rivest, Shamir i Adleman zapropono­wali w 1978 roku nowe podejście do bezpiecznego przesyłania informacji, oparte o jawny publiczny klucz szyfrujący, oraz tajny klucz deszyfrujący, którego bezpieczeństwo polega na idei, że wiadomość zaszyfrowana kluczem publicznym może być odszyfrowana (w sposób obliczeniowo łatwy) tylko przy pomocy klucza prywatnego, oraz że klucz publiczny jest łatwo uzyskać z klucza prywatnego, lecz odwrotna operacja jest procesem o silnej złożoności obliczeniowej. W schemacie tym, Alice generuje parę kluczy – publiczny oraz prywatny, 13 czyniąc następnie klucz publiczny ogólnodostępnym. Bob chcąc wysłać wiadomość do Alice, szyfruje ją przy pomocy jej publicznego klucza, dzięki czemu może ona zostać odszyfrowana tylko przez Alice, która jako jedyna zna swój klucz prywatny.

Sam algorytm RSA, podobnie jak schemat Diffiego-Hellmana, bazuje na asymetryczności złożoności obliczeniowej problemu logarytmu dyskretnego i jego bezpieczeństwo jest bezpieczeństwem warunkowym, bazującym na założeniu, że faktoryzacja liczb jest procesem trudnym obliczeniowo, które to założenie, jak powiedzieliśmy wcześniej, jest prawidłowe tylko w świetle obecnego stanu wiedzy oraz możliwości technologicznych. Przyjmując je jednak na razie za prawdziwe, algorytmy szyfrowania z kluczem publicznym są obecnie bardzo silnymi metodami zabezpieczania informacji, i są powszechnie wykorzystywane na szeroką skalę.

Należy jednak zwrócić uwagę, że kryptosystemy asymetryczne są narażone na specyficzny rodzaj ataku, jakim jest atak main-in-the-middle. Ponieważ klucze publiczne wymieniane są w sposób całkowicie jawny i są ogólnodostępne, Eve może podszywając się za Alice przekazać Bobowi klucz publiczny z wygenerowanej przez siebie asymetrycznej pary kluczy, co pozwoliło by jej odczytać zaszyfrowaną przez Boba wiadomość, a następnie przesłać ją dalej do Alice (ewentualnie zmieniając), zaszyfrowaną jej prawdziwym kluczem publicznym. Atak, bez stosowania dodatkowych technik zabezpieczających, umożliwia Eve przejęcie pełnej kontroli nad wymianą informacji pomiędzy Alice i Bobem w sposób całkowicie dla nich niewykrywalny.

Para kluczy prywatny oraz publiczny jest generowana na podstawie dużej losowej liczby. W tym celu wykorzystywane są odpowiednie generatory liczb losowych. Istnieją dwa podstawowe sposoby wyznaczania losowego ciągu liczb. Jeden związany jest z systemami bazującymi na komputerach i algorytmach, zdeterminowanych kompletnie od jednej zadanej wartości np. godziny. Wartość ta jest nazywana kluczem lub ziarnem (seed). Takie generatory nazywane są pseudolosowymi, ich wyniki są deterministyczne i możliwe do odtworzenia w statystyczny sposób. Komputer jest w stanie wyznaczyć 2 liczby pseudolosowe 0 i 1 i na ich bazie tworzyć ciągi wartości.

Drugi typ generatorów jest mniej zależny od zastosowanych deterministycznych wartości, gdyż związany jest z pomiarem pewnych fizycznych zjawisk, które miały miejsce. Są to zazwyczaj generatory sprzętowe, zachowujące się inaczej w różnych warunkach otoczenia jak  temperatura, wilgotność, napięcie itp, co dodaje zwiększa stopień nieprzewidywalności generowanych liczb.

Trzeci typ, i zarazem jedyne znane obecnej nauce generatory prawdziwych liczb losowych oparte są o mechanikę kwantową.

Kryptosystem asymetryczny:

    Istnieją dwa klucze publiczny i prywatny.
    Klucz publiczny jest znany każdemu, a prywatny tylko wybranemu podmiotowi.
    Uzyskanie klucza prywatnego na podstawie publicznego musi być obliczeniowo trudne.
    Wykorzystuje operacje jednokierunkowe tzn. mnożenie jest proste a faktoryzacja dużych liczb trudna, potęgowanie liczb jest proste, logarytm dyskretny trudny.
    Ze względu na prostotę działania i wyeliminowanie uciążliwości związanych z dystrybucją tajnych kluczy poprzez klucz publiczny, kryptosystem asymetryczny zrobił karierę głównie w dziedzinach komercyjnych takich jak np. finansowe usługi elektroniczne.
    Umożliwił powstanie podpisów cyfrowych (szyfrowanie kluczem prywatnym odszyfrowanie kluczem publicznym).
    Częstym problemem jest stwierdzenie autentyczności klucza publicznego, co rozwiązywane jest poprzez wykorzystanie trzeciej strony (podmiotu certyfikującego) w celu potwierdzenia autentyczności. Jest to infrastruktura klucza publicznego (PKI).
    Wadą kryptografii asymetrycznej jest fundamentalna idea oparcia jej o problemy matematyczne eksponencjalnej złożoności.
    Nie istnieje żadna gwarancja, że konkrente problemy matematyczne są rzeczywiście trudne w ramach różnych modeli obliczeniowych.
    Znalezione zostały algorytmy kwantowe o wielomianowej złożoności, które w przypadku powstania pierwszego praktycznego komputera kwantowego w ciągu ułamków sekundy posłużą rozszyfrowaniu wszystkich kryptogramów powstałych przy użyciu dwóch najbardziej rozpowszechnionych kryptosystemów RSA i Diffiego-Helmana. W tym świetle kryptografia asymetryczna jest więc poważnie zagrożona.

 

Kryptoanaliza

Kryptoanaliza systemów kryptografii symetrycznej to odtwarzanie wiadomości z szyfrogramów, realizowane przez stopniowe poznawanie klucza, zwykle dzięki wnioskowaniu (czasem zgadywaniu) o wiadomościach zawartych we wcześniej przechwyconych szyfrogramach tych systemów. W przyjętej nomenklaturze pojęciowej nazywa się to łamaniem szyfru, przy czym udane łamanie to tzw. metoda. Metody kryptoanalizy systemów symetrycznych ogólnie mieszczą się w trzech podstawowych kategoriach. Pierwsza kategoria metod to łamanie szyfrów z dostępnymi szyfrogramami – dysponując danymi:

C­1 = E(M1,k), C2 = E(M2, k), ..., Cn = E(Mn, k)

przeprowadza się wnioskowanie o wiadomościach ,M1, M2, ..., Mn kluczu k lub o algorytmie wyprowadzenia Mn+1 z Cn+1 = M(n+1, k). Szczególnym przypadkiem tej kategorii jest łamanie z wybranym szyfrogramem, kiedy dysponuje się dowolnie wybranymi szyfrogramami. Druga kategoria metod, to łamanie ze znaną wiadomością – dysponując danymi:

M1, C1 = E(M1, k), M2, C2 = E(M2, k), ..., Mn, Cn = E(Mn, k),

przeprowadza się wnioskowanie o kluczu k  lub o algorytmie wyprowadzenia Mn+1 z Cn+1 = E(Mn+1, k). Podkategorią tych metod są metody łamania szyfrogramu z wybranymi (dowolnymi) wiadomościami, przy czym ich szczególnym przypadkiem są metody łamania z adaptacyjnie wybieranym tekstem jawnym, przy których możliwość dobierania szyfrowanych wiadomości jest ciągła. Trzecia kategoria metod, to łamanie szyfrów z wybranym kluczem (realizowana, gdy w systemie następują częste zmiany klucza szyfrującego) – dysponując danymi:

k1, C1 = E(M1, k1), k2, C2 = E(M2, k2), ..., kn, Cn = E(Mn, kn),

przeprowadza się wnioskowanie o algorytmie wyprowadzenia klucza kn+1,  czyli o algorytmie wyprowadzenia Mn+1 z Cn+1 = E(Mn+1, kn+1). Najpowszechniejsze z metod kryptoanalizy są metody drugiej kategorii, natomiast metody łamania z wybranym kluczem są najrzadziej spotykane, jednak stanowią największe niebezpieczeństwo dla bardziej zaawansowanych nowoczesnych szyfrów bloków takich jak TripleDES czy nawet AES. Jakkolwiek nie istnieją sprawdzone przepisy metod łamania tych zaawansowanych kryptosystemów symetrycznych, brak także jakiejkolwiek gwarancji pozostania takiego stanu rzeczy. Każdy algorytm kryptografii symetrycznej może być złamany (za wyjątkiem szyfru one-time pad), natomiast pojęcie jego bezpieczeństwa łączy się bezpośrednio ze złożonością obliczeniową metody łamania. Im algorytm silniejszy (pociągający za sobą większą złożoność obliczeniową metod łamania) tym większe jego bezpieczeństwo. Postępujący coraz szybciej (wykładniczy zgodnie z prawem Moorea) wzrost mocy obliczeniowej komputerów powoduje, że techniki kryptoanalizy są coraz bardziej wydajne. Nie wiadomo, w którym momencie okaże się, że wprowadzanie coraz bardziej złożonych kryptosystemów symetrycznych przestanie być opłacalne z powodu krótkiego czasu ich bezpieczeństwa, ale wiele wskazuje na to, że stać się to może nawet w kilkuletniej perspektywie.

Nie mniej jednak, w trakcie tej swoistej ewolucji złożoności kryptosystemów symetrycznych, nie brak było w rozwoju kryptografii także zmian wprowadzających nową jakość. Dwie takie rewolucyjne zmiany to dowód matematyczny – przeprowadzony we wczesnych latach 40 przez Shannona – bezwarunkowego bezpieczeństwa symetrycznego kryptosystemu one-time pad(na przeszkodzie realizacji którego stawał problem dystrybucji losowych kluczy o długościach wiadomości), oraz realizacja w latach 70 pierwszych kryptosystemów asymetrycznych (rozwiązujących problem dystrybucji klucza dla systemów symetrycznych przez implikację kryptografii asymetrycznej – protokół Diffiego-Hellmana, i wprowadza­jących całkowicie asymetryczna kryptografię – RSA). Zgodnie z opisem w poprzednim punkcie, bezpieczeństwo systemów kryptografii asymetrycznej wiąże się ze złożonością obliczeniową trudnych problemów matematycznych leżących u ich podstaw. Aczkolwiek ze względu na znalezienie wydajnych algorytmów kwantowych i zbliżającej się perspektywie (co prawda nie do końca jeszcze jasnej) możliwości zbudowania kwantowego komputera, bezpieczeństwo to staje pod znakiem zapytania.

Idee kryptografii kwantowej

Znane obecnie, i będące w powszechnym użyciu metody kryptograficzne, bazujące na symetrycznych oraz asymetrycznych schematach szyfrowania, są w stanie zapewnić dość wysoki poziom bezpieczeństwa przesyłania informacji, który przy obecnym stanie wiedzy i technologii wydaje się być wystarczający dla większości praktycznych zastosowań. Bezpieczeństwo oferowane przez te metody jest jednak bezpieczeństwem warunkowym, bazującym na pewnych teoretycznych założeniach dotyczących ograniczonych możliwości technologicznych oraz stanu wiedzy, jakimi dysponuje potencjalny atakujący, oraz niedowiedzionych formalnie hipotezach matematycznych.

Wraz z rozwojem kwantowej teorii informacji i zaprezentowaniem na początku lat 1990 kwantowych analogonów klasycznych algorytmów matematycznych, potrafiących w znacznie wydajniejszy sposób rozwiązywać problemy matematyczne, uważane do tej pory za mocno złożone i będące podstawą warunkowego bezpieczeństwa klasycznych systemów ochrony informacji, pojawiło się ogromne potencjalne zagrożenie dla obecnie stosowanych metod. Wprawdzie komputera kwantowego, wystarczająco wydajnego, aby mógł zostać praktycznie wykorzystany do ich łamania nie udało się do tej pory skonstruować, jednak bardzo dynamicznie prowadzone badania w tej dziedzinie stwarzają realne nadzieje jego realizacji. Niezależnie od tego, ponad 10 lat wcześniej zaczęto zastanawiać się, w jaki sposób do zwiększenia bezpieczeństwa ochrony informacji można by wykorzystać niezwykłe własności mechaniki kwantowej. Poszukiwania te zaowocowały zademonstrowaniem w 1984 roku przez Charlesa Bennetta oraz Gilesa Brassarda całkowicie bezwarunkowo bezpiecznego schematu dystrybucji klucza, który w połączeniu z klasycznym szyfrowaniem one-time-pad zapewnia absolutnie bezpieczną komunikację, Metoda ta o tyle różni się od metod klasycznych, że jej bezpieczeństwo bazuje tylko na fundamentalnych prawach natury i niezależne jest od posiadanej przez potencjalnego atakującego wiedzy i technologii. Niedługo potem zademonstrowana została pierwsza eksperymentalna realizacja tego schematu, i rozpoczął się dynamiczny rozwój nowej dziedziny wiedzy, jaką jest kryptografia kwantowa. Obecnie, jako jedyna spośród dziedzin kwantowego przetwarzania informacji i komunikacji, kryptografia kwantowa stoi u progu praktycznych zastosowań. Większość realizacji ma na razie jedynie charakter naukowo-badawczy, jednak pierwsze systemy absolutnie bezpiecznej komunikacji dostępne są już w komercyjnej ofercie kilku firm.

Kryptografia kwantowa rozwiązuje problem dystrybucji klucza. W kwantowej metodzie dystrybucji klucza, kanał kwantowy nie jest bezpośrednio używany do przesyłania samej wiadomości, lecz służy raczej do transmisji losowych bitów pomiędzy użytkownikami nie współdzielącymi początkowo żadnej tajnej informacji, w taki sposób, że użytkownicy drogą późniejszej konsultacji zwykłym klasycznym kanałem, narażonym na podsłuch pasywny, mogą z wysokim prawdopodobieństwem stwierdzić, czy oryginalna transmisja kwantowa została zakłócona, co miałoby miejsce w przypadku próby podsłuchu (właściwą zaletą kanału kwantowego jest właśnie to, że każdy podsłuch na nim dokonywany jest podsłuchem aktywnym). Jeśli transmisja została zaburzona, użytkownicy kanału odrzucają ją i przeprowadzają ponowną próbę, odraczając właściwą komunikację do czasu, aż uda im się przetransmitować kanałem kwantowym wystarczającą liczbę losowych bitów, które będą mogli wykorzystać jako szyfr one-time-pad.

 

 WolfMan12333



# **Wstęp do Kryptografii część IV**

Systemy liczbowe

Systemy liczbowe jest to zbiór reguł do jednolitego i jednoznacznego zapisywania i reprezentowania liczb. Wykorzystywanym i ogólnie przyjętym do użytku współcześnie systemem liczbowym jest system dziesiętny, tzn. wykorzystywanych jest 10 znaków do zapisu liczb: 0,1,2,3,4,5,6,7,8,9. Przyrost rzędu liczby jest dodawany z lewej strony liczby, tak więc im dłuższa liczba w zapisie tym jest ona większa nominalnie. Jeżeli mamy liczbę 2178 to jest to 2*10^3 + 1*10^2 + 7*10^1 +8*10^0. Podstawą liczenia jest tu 10 (system dziesiętny) i jej kolejne potęgi określają, który jest to znak od prawej strony.

Złożone systemy można podzielić na addytywne oraz pozycyjne. Przykładem systemu addytywnego jest rzymski zapis liczb, tzn. dla mniejszych liczb przypisane są osobne znaki, a dla ich wielokrotności inne znaki. np. 17 = XVII, a 117 = CXVII. Systemy pozycyjne posiadają znaki tylko dla początkowych liczb. Dla większych liczb (większych od podstawy systemu) każda nowa pozycja oznacza mnożnik potęgi podstawy systemu. Tak jak wcześniej pokazano przykładowa liczba 2178 jest reprezentowana w systemie pozycyjnym dziesiętnym (2*10^3 + 1*10^2 + 7*10^1 +8*10^0).

W informatyce wykorzystywany jest z powodu reprezentacji liczb w pamięci komputera system dwójkowy (binarny) tzn. istnieją dwa znaki do zapisu reprezentacji liczby: 0 oraz 1. Wartość każdego bitu jest reprezentowana w tym systemie. Jest to drugi najbardziej prymitywny z możliwych systemów, po systemie jedynkowym, w którym ilość zapisanych znaków oznacza liczbę, np. jeśli jedynym znakiem jest I, to liczbę 7 w systemie dziesiętnym można zapisać w systemie jedynkowym jako IIIIIII.

Aby zapisać liczbę podaną dziesiętnie w systemie dwójkowym należy przekształcić liczbę tak, aby każda pozycja reprezentowała potęgę liczby 2:

Dziesiętnie 19 = 16 + 0 + 0 + 2 + 1 = 1*2^4 + 0*2^3 + 0*2^2 + 1*2^1 + 1*2^0 = dwójkowo 10011. 
Dziesiętnie 13 = 8 + 4 + 0 + 1 = 1*2^3 + 1*2^2 + 0*2^1 + 1*2^0 = dwójkowo 1101.

Analogicznie przekształcamy w drugą stronę:

Dwójkowo 110010 = 1*2^5 + 1*2^4 + 0*2^3 + 0*2^2 + 1*2^1 + 0*2^0 = 32+16+0+0+2+0=dz. 50. 
Dwójkowo 11010 = 1*2^4 + 1*2^3 + 0*2^2 + 1*2^1 + 0*2^0 = 16+8+0+2+0=dz. 26.

Często w informatyce wykorzystywane są również systemy ósemkowy i szesnastkowy (bajt zajmuje 8 bitów). Rozważmy przykład systemu szesnastkowego (nazywany również jako hexadecimal - hex.). Mamy dany następujący zbiór znaków: 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F.

W sposób trywialny można przekształcić liczby w systemie dwójkowym na system szesnastkowy i odwrotnie. Każde 4 pozycje w systemie dwójkowym zamieniamy na system szesnastkowy od prawej strony:

Dwójkowo 10100010001111010001111010 = 10 1000 1000 1111 0100 0111 1010 = hex. 288F47A. 
Dwójkowo 1101001110111010011 = 110 1001 1101 1101 0011 = hex. 69DD3.

Analogicznie przekształcamy w drugą stronę:

Hex. 57FDA = dwójkowo 101 0111 1111 1101 1010. 
Hex. A902 = dwójkowo 1010 1001 0000 0011.

 
Szyfr symetryczny DES

DES jest szyfrem blokowym, tzn. operuje na blokach o określonej wielkości (64 bity) i zwraca szyfrogram o takiej samej wielkości. Każdy blok jest dzielony na dwa bloki o długości 32 bitów (lewa połowa oznaczona jako L(left), a prawa jako R (right)).

Oznaczmy wiadomość jako M (message) = 0123456789ABCDEF w zapisie szesnaskowym. Wiadomość zapisaną szesnastkowo rozpisujemy binarnie:

M = 0000 0001 0010 0011 0100 0101 0110 0111 1000 1001 1010 1011 1100 1101 1110 1111 
L = 0000 0001 0010 0011 0100 0101 0110 0111 
R = 1000 1001 1010 1011 1100 1101 1110 1111

DES wykorzystuje klucz 56-bitowy dla bloków 64-bitowych. Klucz jest przechowywany na 64 bitach, jednak wykorzystywane są tylko bity poza każdym ósmym kolejnym bitem (8,16,32..).

Przyjmijmy klucz K (key):

K = 133457799BBCDFF1 , co binarnie daje 
K = 00010011 00110100 01010111 01111001 10011011 10111100 11011111 11110001
Tworzenie 16 podkluczy długości 48 bitów.

Klucz K jest poddawany permutacji PC-1 określonej poniżej. Pierwszy element to 57, co oznacza, że 57 bit klucza staje się pierwszym, kolejny to 49, co oznacza, że 49 bit klucza staje się drugim itd. Należy zauważyć, że w K+ (kluczu po permutacji) występuje tylko 56 bitów.

No automatic alt text available.

Klucz K+ dzielimy teraz na dwie części 28 bitowe C_{0} oraz D_{0}.

C_{0}= 1111000 0110011 0010101 0101111 
D_{0}= 0101010 1011001 1001111 0001111

Mając utworzone C_{0} oraz D_{0} tworzymy 16 bloków par C_{n} oraz D_{n} (1<=n<=16). Każda para bloków tworzona jest na podstawie poprzedniej pary (C_{n} oraz D_{n} na podstawie C_{n-1} oraz D_{n-1}) w ten sposób, że przesuwamy bity w lewo o określoną wartość podaną poniżej, a skrajny lewy bit staje się skrajnie prawym.

No automatic alt text available.

C_{0}=1111000011001100101010101111 
D_{0}=0101010101100110011110001111

C_{1}= 1110000110011001010101011111 
D_{1} = 1010101011001100111100011110

C_{2} = 1100001100110010101010111111 
D_{2}= 0101010110011001111000111101

C_{3} = 0000110011001010101011111111 
D_{3} = 0101011001100111100011110101

C_{4} = 0011001100101010101111111100 
D_{4}= 0101100110011110001111010101

C_{5} = 1100110010101010111111110000 
D_{5} = 0110011001111000111101010101

C_{6} = 0011001010101011111111000011 
D_{6} = 1001100111100011110101010101

C_{7} = 1100101010101111111100001100 
D_{7} = 0110011110001111010101010110

C_{8} = 0010101010111111110000110011 
D_{8} = 1001111000111101010101011001

C_{9} = 0101010101111111100001100110 
D_{9} = 0011110001111010101010110011

C_{10} = 0101010111111110000110011001 
D_{10} = 1111000111101010101011001100

C_{11} = 0101011111111000011001100101 
D_{11} = 1100011110101010101100110011

C_{12} = 0101111111100001100110010101 
D_{12} = 0001111010101010110011001111

C_{13} = 0111111110000110011001010101 
D_{13} = 0111101010101011001100111100

C_{14} = 1111111000011001100101010101 
D_{14} = 1110101010101100110011110001

C_{15} = 1111100001100110010101010111 
D_{15} = 1010101010110011001111000111

C_{16} = 1111000011001100101010101111 
D_{16} = 0101010101100110011110001111

Teraz tworzymy klucze K_{n} (1<=n<=16), stosując permutację PC-2 do każdej pary C_{n} oraz D_{n}. Każda para ma długość wspólną 56 bitów, PC-2 wykorzystuje tylko 48 bitów.

Image may contain: text

Pierwszy bit K_{n} jest 14 bitem C_{n}D_{n}, drugi 17 bitem itd, kończąc na 48 bicie będącym 32 bitem C_{n}D_{n}.

Dla
C_{1}D_{1} = 1110000\;1100110\;0101010\;1011111 1010101\;0110011\;0011110\;0011110, 
klucz K_{1} = 000110\;110000\;001011\;101111\;111111\;000111\;000001\;110010

Dla kolejnych kluczy:

K_{2} = 011110\;011010\;111011\;011001\;110110\;111100\;100111\;100101 
K_{3} = 010101\;011111\;110010\;001010\;010000\;101100\;111110\;011001 
K_{4} = 011100\;101010\;110111\;010110\;110110\;110011\;010100\;011101 
K_{5} = 011111\;001110\;110000\;000111\;111010\;110101\;001110\;101000 
K_{6} = 011000\;111010\;010100\;111110\;010100\;000111\;101100\;101111 
K_{7} = 111011\;001000\;010010\;110111\;111101\;100001\;100010\;111100 
K_{8} = 111101\;111000\;101000\;111010\;110000\;010011\;101111\;111011 
K_{9} = 111000\;001101\;101111\;101011\;111011\;011110\;011110\;000001 
K_{10} = 101100\;011111\;001101\;000111\;101110\;100100\;011001\;001111 
K_{11} = 001000\;010101\;111111\;010011\;110111\;101101\;001110\;000110 
K_{12} = 011101\;010111\;000111\;110101\;100101\;000110\;011111\;101001 
K_{13} = 100101\;111100\;010111\;010001\;111110\;101011\;101001\;000001 
K_{14} = 010111\;110100\;001110\;110111\;111100\;101110\;011100\;111010 
K_{15} = 101111\;111001\;000110\;001101\;001111\;010011\;111100\;001010 
K_{16} = 110010\;110011\;110110\;001011\;000011\;100001\;011111\;110101
Kodowanie 64-bitowych bloków

Dane wejściowe, które mają być zaszyfrowane są rozmieszczone w blokach 64 bitowych. Rozważmy teraz naszą wiadomość o długości 64 bitów.

M = 0000 0001 0010 0011 0100 0101 0110 0111 1000 1001 1010 1011 1100 1101 1110 1111

Pierwszą czynnością jaką należy wykonać jest poddanie permutacji IP bloku danych.

No automatic alt text available.

58 bit wiadomości M staje się pierwszym bitem IP, 50 bit wiadomości M staje się drugim bitem IP, ostatecznie 7 bit wiadomości M staje się ostatnim bitem IP.

M = 0000 0001 0010 0011 0100 0101 0110 0111 1000 1001 1010 1011 1100 1101 1110 1111 
IP = 1100 1100 0000 0000 1100 1100 1111 1111 1111 0000 1010 1010 1111 0000 1010 1010

Dzielimy IP na lewą L_{0} i prawą R_{0} stronę po 32 bity.

Otrzymujemy:

L_{0} = 1100\;1100\;0000\;0000\;1100\;1100\;1111\;1111 
R_{0} = 1111\;0000\;1010\;1010\;1111\;0000\;1010\;1010

Następnie wykonujemy 16 iteracji (1\leq n\leq 16) wykorzystując funkcję f która działa na dwóch blokach, bloku danych 32 bitowym oraz bloku danych klucza K_{n} 42 bitowym i zwraca blok 32 bitowy. Wykonuje ona operację XOR na poszczególnych bitach.

Dla każdej iteracji n (1 do 16) wykonywane jest następujące przekształcenie:

L_{n}= R_{n-1} 
R_{n}= L_{n-1} + f(R_{n-1}, K_{n})

Rozpatrzmy n=1.

K_{1}= 000110\;110000\;001011\;101111\;111111\;000111\;000001\;110010 
L_{1}=R_{0}=1111\;0000\;1010\;1010\;1111\;0000\;1010\;1010 
R_{1}=L_{0} + f(R_{0}, K_{1})

Zobaczmy teraz jak działa funkcja f dla naszego przykładu:

Najpierw należy rozszerzyć blok R_{n-1} z 32 bitów do 48 bitów. Wykorzystuje się do tego celu tablicę E-bit, która powtarza niektóre bity. Taka funkcja E(R_{n-1}) ma zadany blok 32 bitowy a zwraca 48 bitowy.

No automatic alt text available.

Pierwszy bit E(R_{n-1}) jest 32 bitem R_{n-1}, drugi bit E(R_{n-1}) jest 1 bitem R_{n-1}, trzeci bit E(R_{n-1}) jest 2 bitem R_{n-1} itd.

Przykładowo dla R_{0}:

R_{0} = 1111\;0000\;1010\;1010\;1111\;0000\;1010\;1010 
\textbf{E}(\textbf{R}_{0}) = 011110\;100001\;010101\;010101\;011110\;100001\;010101\;010101

Następnie w ramach funkcji f wykonujemy XOR dwóch bloków danych E(R_{n-1}) oraz K_{n}. Funkcję XOR będziemy oznaczać jako +.

K_{1} = 000110 110000 001011 101111 111111 000111 000001 110010 
E(R_{0}) = 011110 100001 010101 010101 011110 100001 010101 010101 
\textbf{K}_{1} + \textbf{E}(\textbf{R}_{0}) = 011000 010001 011110 111010 100001 100110 010100 100111

Rozszerzyliśmy R_{n-1} z 32 bitów do 48 bitów i rezultat poddaliśmy operacji XOR z kluczem K_{n}. Mamy teraz 8 grup 6 bitowych, które będą wykorzystywane jako adresy w tablicach 'S boxes'.

Każda grupa 6 bitów da adres w każdym 'S boxie'. Rezultatem wyliczenia S() będzie 4bitowa wartość, a parametrem 6 bitowa wartość.

Zapiszmy 48 bitowy wynik K_{n} + E(R_{n-1}) jako:

K_{n} + E(R_{n-1})=B_{1}B_{2}B_{3}B_{4}B_{5}B_{6}B_{7}B_{8}

gdzie B_{i} jest grupą sześciu bitów.

Teraz obliczamy

S_{1}(B_{1})S_{2}(B_{2})S_{3}(B_{3})S_{4}(B_{4})S_{5}(B_{5})S_{6}(B_{6})S_{7}(B_{7})S_{8}(B_{8})

gdzie S_{i}(B_{i}) odnosi się do i-tego 'S boxa'.

Do obliczenia wartości S_{1}() wykorzystywana jest następująca tabela:

No automatic alt text available.

S_{1}(B) obliczane jest w następujący sposób w oparciu o powyższą tabelę (B jest długości 6 bitów):

Pierwszy i ostatni bit wartości B zapisanej w systemie binarnym jako jedno daje liczbę od 00 do 11 (dziesiętnie od 0 do 3). Nazwijmy tę wartość jako i. Środkowe 4 bity wartości B dają liczbę od 0000 do 1111 (dziesiętnie od 0 do 15). Nazwijmy tę wartość jako j. Teraz znajdujemy w tabeli wartość w i-tym wierszu i j-tej kolumnie. Wynikiem jest wartość dziesiętna od o do 15 (binarnie od 0000 do 1111). Ta wartość jest wynikiem S_{1}(B).

Dla przykładu weźmy B=011000, co odpowiada B_{1} w obliczonym wcześniej K_{1} + E(R_{0}).Obliczamy więc S_{1}(011000). Początkowy i końcowy bit daje 00, a środkowe 4 bity to 1100. Wartość i wynosi 0 (00), a wartość j wynosi 12 (1100). Tak więc wartość tę odczytujemy z tabeli w 0 wierszu i 12 kolumnie. Jest to wartość 5 (0101). Tak więc S_{1}(011000)=0101.

Poniżej przedstawiono tabele dla wszystkich ośmiu 'S boxów'.

No automatic alt text available.

No automatic alt text available.

Dla pierwszej iteracji obliczyliśmy:

\textbf{K}_{1} + \textbf{E}(\textbf{R}_{0})v= 011000 010001 011110 111010 100001 100110 010100 100111

S_{1}(B_{1})S_{2}(B_{2})S_{3}(B_{3})S_{4}(B_{4})S_{5}(B_{5})S_{6}(B_{6})S_{7}(B_{7})S_{8}(B_{8}) = 0101 1100 1000 0010 1011 0101 1001 0111

Ostatnim etapem obliczenia funkcji f jest wykonanie permutacji P obliczonych S-boxów.

f = P(S1(B1)S2(B2)...S8(B8))

Permutacja P jest zdefiniowana poniżej:

No automatic alt text available.

Dla naszego przykładu:

S_{1}(B_{1})S_{2}(B_{2})S_{3}(B_{3})S_{4}(B_{4})S_{5}(B_{5})S_{6}(B_{6})S_{7}(B_{7})S_{8}(B_{8}) = 0101 1100 1000 0010 1011 0101 1001 0111

otrzymujemy:

f = 0010 0011 0100 1010 1010 1001 1011 1011

R_{1}=L_{0}+f(R_{0}, K_{1}) = 
=1100 1100 0000 0000 1100 1100 1111 1111 
+0010 0011 0100 1010 1010 1001 1011 1011 
=1110 1111 0100 1010 0110 0101 0100 0100

W kolejnej iteracji wyznaczymy:

L_{2}= R_{1} 
R_{2}= L_{1}+ f(R_{1}, K_{2}) 
....

i tak aż do uzyskania L_{16} oraz R_{16}.

Ostatecznie uzyskane L_{16} oraz R_{16} poddajemy permutacji IP^{-1} w odwróconej postaci R_{16}L_{16}. Pierwszy bit IP^{-1} jest 40 bitem R_{16}L_{16},drugi bit IP^{-1} jest 8 bitem R_{16}L_{16} itd.

No automatic alt text available.

Dla naszego przykładu:

L_{16} = 0100 0011 0100 0010 0011 0010 0011 0100 
R_{16} = 0000 1010 0100 1100 1101 1001 1001 0101

zapisujemy:

\textbf{R}_{16}\textbf{L}_{16} = 00001010 01001100 11011001 10010101 01000011 01000010 00110010 00110100 
\textbf{I}\textbf{P}^{-1} = 10000101 11101000 00010011 01010100 00001111 00001010 10110100 00000101

co jest ostatecznym zaszyfrowanym wynikiem:

C(cipher) = 10000101 11101000 00010011 01010100 00001111 00001010 10110100 00000101 
C = heksadecymalnie 85E813540F0AB405

Zaszyfrowana wiadomość M = 0123456789ABCDEF dla naszego klucza K wygląda zatem następująco:

C =85E813540F0AB405

 

 

 

WolfMan12333



# **Wstęp do Kryptografii część V**

Kryptosystem dystrybucji klucza Diffiego-Hellmana

Kryptosystem Diffiego-Hellmana to w rzeczywistości protokół dystrybucji klucza na potrzeby kryptografii symetrycznej, realizowany w oparciu o ideę kryptografii asymetrycznej. Od lat 70, w których protokół został opracowany (niezależnie w środowisku akademickim, oraz wojskowym) rozwinęło się wiele jego wariantów i modyfikacji usprawniających oferowany poziom bezpieczeństwa, jednak pierwotna wersja oparta jest o algebrę modularną liczb pierwszych i pojawiający się w niej trudny problem matematyczny znalezienia dyskretnego logarytmu.

W ramach modelowego protokołu, Alicja i Bob ustalają jawnie liczbę pierwszą p i podstawę g (ogólniej w języku grup, ustalają w sposób jawny pewną cykliczną grupę G algebry modularnej, i jej element generujący g). Następnie Alicja wybiera losowo dodatnią liczbę całkowitą a i zachowuje ją w tajemnicy wysyłając jednocześnie w sposób jawny do Boba wartość g^a \mod p, podobnie postępuje Bob, wybierając losowo dodatnią, całkowitą liczbę b i wysyłając do Alicji (też w sposób jawny) wartość g^b \mod p. Następnie Alicja i Bob obliczają odpowiednio (g^b \mod p)^a \mod p, oraz (g^a \mod p)^b \mod p (których wartości są sobie równe ze względu na własność łączności względem potęgowania grup cyklicznych algebry modularnej:g^{ab} = g^{ba}) i stanowią teraz ich wspólny klucz prywatny. Działanie można zilustrować przykładem:

    Alicja i Bob ustalają jawnie liczbę pierwszą p=17 i podstawę potęgowania g=5.
    Alicja losuje dodatnią liczbę całkowitą a=7.
    Bob losuje dodatnią liczbę całkowitą b=13.
    Alicja oblicza wartość g^a \mod p = 5^7 \mod 17 = 10 i wysyła ją jawnie do Boba.
    Bob oblicza wartość g^b \mod p = 5^{13} \mod 17 = 3 i wysyła ją jawnie do Alicji.
    Alicja oblicza wartość (g^b \mod p)^a \mod 17 = 3^7 \mod 17 = 11.
    Bob oblicza wartość (g^a \mod p)^b \mod 17 = 10^{13} \mod 17 = 11.
    Alicja i Bob dysponują tajnym kluczem prywatnym k = 11.

Bezpieczeństwo asymetrycznego kryptosystemu dystrybucji klucza Diffiego-Hellmana opiera się na problemie dyskretnego logarytmu w algebrze modularnej, czyli na problemie znalezienia a, dla danych wartości g, p, g^a \mod p, gdzie p jest liczbą pierwszą. Ponieważ najszybsze klasyczne algorytmy znajdowania dyskretnego logarytmu mają złożoność wykładniczą (wraz ze wzrostem rozmiarów parametrów), to bezpieczeństwo oparte na złożoności obliczeniowej dla dużych liczb (zajmujących w reprezentacji binarnej nawet kilka tysięcy bitów) jest akceptowalne. Jednak perspektywa konstrukcji komputerów kwantowych, na które przedstawiono  algorytmy rozwiązania tego problemu o wielomianowej złożoności obliczeniowej powoduje, że protokół ten jest poważnie zagrożony.
Kryptosystem RSA

Drugim kryptosystemem asymetrycznym (będącym już całkowicie kryptosystemem klucza publicznego), także odkrytym w latach 70, ponownie w sposób niezależny w środowiskach akademickich i wojskowych, jest RSA (nazwa od inicjałów nazwisk twórców ze środowiska akademickiego: Rivest, Shamir, Adelman). Bezpieczeństwo tego kryptosystemu wiąże się z matematycznym problemem trudnym faktoryzacji liczb na czynniki pierwsze. W ramach modelowego kryptosystemu RSA, Alicja i Bob przygotowują osobno swoje pary klucza prywatnego i publicznego, wykonując następujący algorytm:

    Wylosować w sposób niezależny dwie różne liczby pierwsze p, q i obliczyć N = pq.
    Obliczyć \varphi = (p-1)(q-1).
    Wylosować liczbę całkowitą e, taką, że 1< e < \varphi i e względnie pierwszą do \varphi. Dwie liczby a i b są względnie pierwsze jeśli ich NWD (największy wspólny dzielnik)=1 lub inaczej ich NWW(najmniejsza wspólna wielokrotność)=a*b.
    Obliczyć liczbę d, taką, że de \mod \varphi = 1 \mod \varphi.

Na klucz publiczny składają się parametry N (tzw. moduł) oraz e (tzw. publiczna eksponenta). Na klucz prywatny natomiast składają się N (jawny moduł z klucza publicznego), oraz d (tzw. prywatna eksponenta), która jest tajnym parametrem. Następnie Alicja i Bob wymieniają się w sposób jawny kluczami publicznymi, odpowiadające którym klucze prywatne zachowują w tajemnicy (parametry tymczasowe, użyte do wygenerowania kluczy: p, q, \varphi zostają w sposób bezpieczny wymazane). Alicja chcąc w tajny sposób wysłać wiadomość (kodowaną w ciągu bitowym będącym liczbą n) do Boba, szyfruje ją uzyskując szyfrogram c (także liczbę) w ramach następującej funkcji:
c = n^e \mod N,

gdzie N, oraz e składają się na klucz publiczny Boba. Następnie w sposób jawny wysyła liczbę c do Boba, który deszyfruje ją do postaci n swoim kluczem prywatnym, używając funkcji:
n = c^d \mod N.

Kryptosystem ten działa, ponieważ c^d \mod N = (n^e)^d \mod N = n^{ed} \mod N. Na podstawie ed \mod \varphi = ed \mod (p-1)(q-1) = 1, mamy (z twierdzenia Fermata):
n^{ed} \mod p = n \mod p,
n^{ed} \mod q = n \mod q,

Ponieważ p \neq q są liczbami pierwszymi, z chińskiego twierdzenia o resztach mamy:
n^{ed} \mod pq = n^{ed} \mod pq, czyli:
c^d \mod N = n \mod N.

Przykład ilustrujący działanie tego kryptosystemu (w przypadku, gdy tylko Alicja chce wysłać w sposób tajny wiadomość do Boba) może być następujący:

    Bob losuje dwie liczby pierwsze p = 53, q = 61 i oblicza moduł N = pq = 3233.
    Następnie oblicza \varphi = (p-1)(q-1) = 3120.
    Następnie losuje liczbę całkowitą e = 17, 1< e< \varphi, względnie pierwszą do \varphi.
    Ostatecznie oblicza liczbę d spełniającą de \mod 3120 = 1 \mod 3120 otrzymujemy d=2753. Po obliczeniach uzyskuje klucz publiczny (17, 3233) i klucz prywatny (2753, 3233).
    Wymazuje w sposób bezpieczny informację o parametrach p, q, \varphi.
    Przekazuje Alicji w sposób jawny swój klucz publiczny (17, 3233).
    Alicja szyfruje wiadomość (n=123) kluczem publicznym Boba, zgodnie z funkcją: c = 123^{17} \mod 3233 = 855.
    Następnie wysyła w jawny sposób szyfrogram c do Boba.
    Bob deszyfruje szyfrogram zgodnie z funkcją n = 855^{2753} \mod 3233 = 123.

Wszystkie obliczenia w powyższych krokach mogą zostać wykonane w sposób wydajny (w sensie teorii złożoności obliczeniowej), przy użyciu algorytmów algebry modularnej. Bezpieczeństwo kryptosystemu RSA oparte jest na tzw. problemie RSA: znalezienia liczby całkowitej n, takiej, że n^6 \mod N = c \mod N, gdzie N = pq jest iloczynem dwóch liczb pierwszych. Pozostałe zmienne w problemie, które są znane, to e (eksponenta publiczna, tworząca razem z tzw. modułem N, wartość klucza publicznego), oraz c szyfrogram. Ponieważ najefektywniejszą, znaną metodą rozwiązania tego problemu jest faktoryzacja liczby N na czynniki pierwsze p i q (w celu znalezienia klucza prywatnego poprzez obliczenie \varphi, potrzebnego do wyznaczenia eksponenty prywatnej d odpowiadającej eksponencie publicznej e, z równania de \mod \varphi = 1 \mod \varphi), bezpieczeństwo całego kryptosystemu jest więc w ogólności oparte na matematycznym problemie trudnym faktoryzacji liczb. Ze względu na to, że nie są znane algorytmy klasyczne faktoryzacji o złożoności wielomianowej, stąd już stosunkowo niewielkie parametry wejściowe kryptosystemu zapewniają akceptowalny (względem dostępnych obecnie możliwości obliczeniowych) poziom bezpieczeństwa. Jednak w perspektywie istnienia wydajnego, kwantowego algorytmu faktoryzacji liczb (algorytm Shora), kryptosystem RSA traci całkowicie swoje bezpieczeństwo w przypadku skonstruowania pierwszego praktycznego komputera kwantowego, na którym można byłoby zaimplementować ten algorytm.

Należy jednak zwrócić uwagę, że kryptosystemy asymetryczne są narażone na specyficzny rodzaj ataku, jakim jest atak main-in-the-middle. Ponieważ klucze publiczne wymieniane są w sposób całkowicie jawny i są ogólnodostępne, Eve może podszywając się za Alice przekazać Bobowi klucz publiczny z wygenerowanej przez siebie asymetrycznej pary kluczy, co pozwoliło by jej odczytać zaszyfrowaną przez Boba wiadomość, a następnie przesłać ją dalej do Alice (ewentualnie zmieniając), zaszyfrowaną jej prawdziwym kluczem publicznym. Atak, bez stosowania dodatkowych technik zabezpieczających, umożliwia Eve przejęcie pełnej kontroli nad wymianą informacji pomiędzy Alice i Bobem w sposób całkowicie dla nich niewykrywalny. Konieczne staje się więc stosowanie przez uczestników komunikacji skutecznych mechanizmów uwierzytelniania.

Przypuśćmy, że Alice używa publicznego klucza, aby wysłać wiadomość lub klucz prywatny do Boba. Bob nie ma możliwości stwierdzenia czy wiadomość rzeczywiście pochodzi od Alice, gdyż każdy ma dostęp do klucza publicznego. W celu podpisania wiadomości można wykorzystać RSA.

Alice chce teraz wysłać podpisaną wiadomość do Boba. Tworzy wartość hash wiadomości i podnosi ją do potęgi (d mod n) tak samo jak przy odszyfrowywaniu danych. Tak otrzymany podpis załącza do wiadomości. Bob po otrzymaniu wiadomości podnosi podpis do potęgi (e mod n) jak w przypadku szyfrowania wiadomości. Następnie wynik porównuje z wartością hash otrzymanej wiadomości. Jeśli otrzyma pozytywny wynik, wówczas weryfikuje oryginalnego nadawcę wiadomości

Wartość hash jest uzyskiwana przy wykorzystaniu funkcji hashującej (skrótu) np. MD5, SHA-1, która dany ciąg danych zamienia na unikalną wartość hash o stałej długości, bez możliwości powrotnej zamiany wartości hash na oryginalny ciąg danych. Funkcja skrótu nie ma możliwości wygenerowania dwóch wiadomości o takim samym skrócie. Każda nawet najmniejsza zmiana w oryginalnej wiadomości powinna implikować znaczące zmiany w wynikowym skrócie.

Przykładowo dla algorytmu MD5 wygenerowana wartość skrótu dla następujących wiado­mości wygląda następująco:
md5("ABDEFG") =	"e448375b8e4ffe69aeb992bc38ee2437"
md5("ABCDEFGH") =	"4783e784b4fa2fba9e4d6502dbc64f8f"
md5("ABCDEFGHIJKLMNOPQRS") =	"2b6b1a3e879adbf552b238ba7446376c"
md5("ABCDEEG") =	"2531146a857de45c8cdeac884d6c0bc9"



# **Wstęp do Kryptografii część VI**
Systemy biometryczne

Biometryka (z ang. Biometrics) oznacza badania nad metodami unikalnego rozpoznawania istot bazując na ich zachowaniach i uwarunkowaniach fizycznych. 

 

Proces rozpoczyna się od odczytu z sensora, rozpoznającego dane cechy obiektu. Jest to interfejs pomiędzy obiektem a systemem. Po odczycie wykonywany jest wstępny proces przetwarzania otrzymanego obrazu obejmujące takie czynności jak usunięcie tła, szumów, procesy normalizacyjne, czy usunięcie nieistotnych zagłuszających elementów. Następnie w ramach rozpoznania i przetworzenia na mierzalne składniki wykonywane są zapisy danych charakteryzujących dany odczyt w kontekście niezbędnych danych szablonu. Generowany jest szablon odczytanych wiadomości zgodny z zapisanymi danymi w systemie. Następuje rejestracja szablonu do magazynu przechowywanych szablonów, jeśli rejestrowany jest nowy obiekt w bazie. W przypadku, gdy chcemy uwierzytelnić dany obiekt, wykonywany jest test porównujący odczytane dane z zawartymi w bazie. Następnie w zależności od otrzymanego rezultatu wykonywane jest działanie wynikowe.

Każdy obiekt w świecie rzeczywistym można rozpoznać poprzez stan, w którym się znajduje  oraz czynności, które może wykonać (wykorzystywane jest to w programowaniu obiektowym, które to stało się najpowszechniej stosowanym paradygmatem tworzenia aplikacji odzwierciedlających dany wycinek rzeczywistości).

W systemach zabezpieczeń będziemy identyfikować obiekt (w tym przypadku człowieka) poprzez pewien szablon oparty najczęściej na trzech pryncypiach nas określających: 
- coś co wiem   
- coś czym jestem   
- coś co posiadam

Najczęstszym sposobem uwierzytelniania w informatyce jest hasło. Komputer zna nasze hasło, a podczas próby dostępu do danych prosi o jego podanie; jest to informacja, którą pamiętamy (coś co wiem). W bankomacie natomiast wykorzystywane jest uwierzytelnianie poprzez kartę (coś co posiadam) oraz numer PIN (coś co wiem). W przypadku wejścia do chronionych służbowych pomieszczeń banku, czy policji często wykorzystywane są również czytniki odcisków palców, czyli linii papilarnych (coś czym jestem).

Systemy biometryczne skupiają się na grupie ‘coś czym jestem’. Możemy wyróżnić tu, tak jak w przypadku każdego obiektu cechy behawioralne (charakterystyka naszych czynności) oraz cechy fizyczne (stan, w którym się znajdujemy).

Należy mieć oczywiście na uwadze problematykę podszywania się pod inną osobę za pomocą naśladowania zachowań i stanu, w jakim dana osoba się znajduje. Jednak często okazuje się to czynnością trudną lub niemożliwą, ze względu na niemal nieskończoną w kontekście naszych możliwości ilość kombinacji określających dany obiekt.

Możemy wyróżnić następujące cechy identyfikujące:

Twarz
	

Do rozpoznawania kształtu twarzy służą aplikacje komputerowe, potrafiące na podstawie zapisu kamery wideo rozpoznać czy dana osoba pasuje do zadanego szablonu. Człowiek musi najczęściej stanąć w określonej frontalnej pozycji przed kamerą, w celu dokonania odczytu.

 

Odcisk palca (linie papilarne)
	

Każdy człowiek posiada unikalny układ linii papilarnych na dłoni, możliwy do porównania przez aplikację komputerową. Czytniki linii papilarnych są coraz częściej stosowane w życiu codziennym, gdyż ich koszt wykorzystania jest relatywnie niski, a metoda niezwykle skuteczna. Przykładowo wykorzystywane są czytniki PenDrive z tego typu zabezpieczeniem oraz komputery, do których nie zalogujemy się bez osoby upoważnionej.

 

Kształt dłoni
	

Rozpoznanie kształtu dłoni odbywa się przy wykorzystaniu szeregu pomiarów geometrycznych w wielu wymiarach. Wykorzystywany jest zazwyczaj pomiar laserowy.

Tęczówka
	

Metoda rozpoznania tęczówki wymaga bliskiej odległości człowieka od urządzenia rejestrującego. Wymagana jest duża rozdzielczość, co uzyskiwane jest poprzez specjalne technologie kamer z rozświetleniem.

 

Siatkówka oka
	

Siatkówka oka jest tkanką złożoną z komórek neurotycznych. Złożona struktura pozwala na unikalne określenie osoby przez całe jej życie. Metoda rozpoznania polega na skanowaniu laserowym.

 

Sposób pisania na klawiaturze
	

Sposób pisania na klawiaturze określany jest poprzez kilka czynników związanych z szybkością pisania, odstępami czasowymi pomiędzy zdaniami, rytmicznością pisania czy czasem trzymania naciśniętych klawiszy.

Podpis odręczny
	

Podpis odręczny jest uzależniony od wielu czynników związanych z naciskiem długopisu, kształtem liter, odległości poszczególnych linii głównych oraz utrzymywania ich ciągłości.

 

DNA
	

DNA jest to kwas deoksyrybonukleinowy zawierający unikalne informacje genetyczne dla danego organizmu. Test DNA wykorzystywany często w kryminalistyce, nadaje się również do uwierzytelniania tożsamości poprzez porównanie z szablonową próbką.

 

Układ żył ręki
	

Układ żył ręki każdego człowieka jest wystarczająco unikalny, aby zastosować go do uwierzytelniania i autoryzacji. Położenie żyły głównej i odnóg tworzy na tyle skomplikowaną sieć, że odtworzenie i wykrycie identycznej jest niemal praktycznie niemożliwe.

 

Głos
	

Rejestrowanie mowy rozdzielane jest na dwie dziedziny. Jedna związana jest z rozpoznawaniem mówionego tekstu w kontekście znaczenia, a druga z identyfikacją nadawcy. W systemach uwierzytelniania najczęściej wykorzystywana jest tylko identyfikacja nadawcy, jednak często dostęp jest możliwy także po podaniu hasła, co wskazuje na wykorzystanie systemów hybrydowych obu rozwiązań.

Zapach
	

Unikalny zapach każdej istoty mierzony specjalistycznymi urządzeniami może w skuteczny sposób identyfikować i uwierzytelniać. Uwierzytelnianie odbywa się na podstawie chemicznych odczynów określających dany zapach.

Układ termograficzny
	

Odczyt termograficzny polega na detekcji radiacji w podczerwieni i tworzeniu obrazu radiacji. Odczyt zależny jest od temperatury, a jako że każdy obiekt jest określany przez swoją temperaturę, to możliwe jest unikalne zidentyfikowanie obiektu i jego uwierzytelnienie.

 

 

Cechy fizyczne
	

Cechy behawioralne

Twarz 
Odcisk palca (linie papilarne) 
Kształt dłoni 
Tęczówka 
Siatkówka oka 
DNA 
Układ żył ręki 
Zapach 
Układ termograficzny
	

Sposób pisania na klawiaturze 
Podpis odręczny 
Głos

Każdy system biometryczny można w pewien sposób sklasyfikować względem pewnych metryk określających pożądane lub niepożądane własności. Wyszczególnimy następujące parametry:

Unikalność
	

Współczynnik określający jak skutecznie dany obiekt jest odróżnialny od innych

Trwałość
	

W jakim stopniu system jest odporny na proces starzenia się

Wydajność
	

Dokładność, szybkość działania

Akceptowalność
	

Stopnień uznania technologii

Łatwość oszukania
	

Współczynnik możliwości oszukania systemu.

Poniżej przedstawiono porównanie systemów biometrycznych *wg A. Jain:

System biometryczny
	

Unikalność
	

Trwałość
	

Wydajność
	

Akceptowalność
	

Łatwość oszukania

Twarz
	

Niska
	

Średnia
	

Niska
	

Wysoka
	

Niska
	 

Odcisk palca (linie papilarne)
	

Średnia
	

Wysoka
	

Wysoka
	

Średnia
	

Wysoka
	 

Kształt dłoni
	

Średnia
	

Średnia
	

Średnia
	

Średnia
	

Średnia
	 

Tęczówka
	

Wysoka
	

Wysoka
	

Wysoka
	

Niska
	

Wysoka
	 

Siatkówka oka
	

Wysoka
	

Średnia
	

Wysoka
	

Niska
	

Wysoka
	 

Sposób pisania na klawiaturze
	

Niska
	

Niska
	

Niska
	

Średnia
	

Średnia
	 

Podpis odręczny
	

Niska
	

Niska
	

Niska
	

Wysoka
	

Niska
	 

DNA
	

Wysoka
	

Wysoka
	

Wysoka
	

Niska
	

Niska
	 

Układ żył ręki
	

Średnia
	

Średnia
	

Średnia
	

Średnia
	

Wysoka
	 

Głos
	

Niska
	

Niska
	

Niska
	

Wysoka
	

Niska
	 

Zapach
	

Wysoka
	

Wysoka
	

Niska
	

Średnia
	

Niska
	 

Układ termograficzny
	

Wysoka
	

Niska
	

Średnia
	

Wysoka
	

Wysoka
	 

The test results in some cases may seem hard not intuitive and quite differing from general view. As you can see from the above the most unique systems are systems related to the iris and retina, DNA and smell and thermographic system. The easiest way to cheat the system associated with the fingerprint, iris, retina, hand vein system and thermographic system. The least effective system seems to be a way of typing. The most effective system seems to be a DNA test, where only the acceptance is low (though this is a matter or secondary).

Certyfikacja

Certyfikaty służą do uniknięcia podstawienia fałszywego klucza, innymi słowy autoryzacji i uwierzytelnieniu danego podmiotu w sieci komputerowej. Certyfikaty wydaje urząd poświadczający CA (Certification Authority). Jest to zaufany urząd dla wszystkich stron wymiany informacji, a co za tym idzie, jako zaufana strona trzecia może poświadczać, że dany klucz jest autentyczny. Podstawowa struktura certyfikatu wygląda następująco:

Wersja

Numer seryjny

Identyfikator algorytmu

Wystawca

Okres ważności

Podmiot

Klucz publiczny

Podpis

 

Wersja
	

- informacja o kolejnej wersji danego certyfikatu

Numer seryjny
	

- unikalny dla certyfikatu numer identyfikujący

Identyfikator algorytmu
	

- wykorzystywany w certyfikacie algorytm

Wystawca
	

- urząd certyfikujący (CA) wystawiający dany certyfikat

Okres ważności
	

- data początkowa i końcowa certyfikatu

Podmiot
	

- podmiot, dla którego został stworzony certyfikat

Klucz publiczny
	

- klucz publiczny podmiotu

Podpis
	

- podpis cyfrowy CA

Proces dystrybucji klucza przy użyciu certyfikatu wygląda następująco:

    użytkownik zwraca się do CA, aby uzyskać certyfikat, jednocześnie dostarczając mu swój klucz publiczny
    aby zweryfikować certyfikat niezbędny jest klucz publiczny urzędu CA
    możliwe jest wysłanie do innych podmiotów certyfikatu w celu weryfikacji

Problemem autoryzacji z wykorzystaniem certyfikatów jest zaufanie do urzędów certyfikacji.  Użytkownik wykorzystując certyfikaty w Internecie np. korzystając ze swojego konta bankowego on-line nie zna urzędu certyfikacji wykorzystywanego w danej chwili, co więcej w większości przypadków nie wie, czym jest certyfikat i w jaki sposób chroni jego połączenie z bankiem.

Pewnym rozwiązaniem powyższego problemu jest wykorzystanie hierarchii urzędów certyfikacji, w której nadrzędny CA certyfikuje podrzędny. Zawsze nadrzędy urząd certyfikacji musi mieć większy autorytet niż podrzędny (urzędy i certyfikaty o wysokim stopniu zaufania to między innymi VeriSign, Signet czy Thawte).

 

Funkcje hashujące

Funkcje hashujące, nazywane dalej funkcjami skrótu służą przekształceniu ciągu znaków różnej długości w ciąg znaków o określonej stałej długości. Ciąg znaków, który zwraca funkcja określany jest, jako wartość hash lub skrót.

Przykładowo dla funkcji hashującej MD5:

md5("ABDEFG") =
	

"e448375b8e4ffe69aeb992bc38ee2437"

md5("ABCDEFGH") =
	

"4783e784b4fa2fba9e4d6502dbc64f8f"

md5("ABCDEFGHIJKLMNOPQRS") =
	

"2b6b1a3e879adbf552b238ba7446376c"

md5("ABCDEEG") =
	

"2531146a857de45c8cdeac884d6c0bc9"

These features are designed to meet the following conditions:

can not be found on the basis of the input hash value
Two different messages can not produce the same hash
In the point of view of crypto analysis, for the excellent features hash to crack the first condition should be performed operation, where D is the length of the message. This amounts to generate all possible hash values and the comparison with the reference. This type of attack is called a 'brute force'.

Digital Signature

Podpis cyfrowy jest to metoda uwierzytelniania przesyłanych wiadomości. Jest to prosta sekwencja bitów odpowiadająca jednemu z wielu realizacyjnych standardów podpisu cyfrowego. Większość z nich oparta jest na kryptosystemach "public-key".

Zasada działania jest odwrotna do standardowego szyfrowania asymetrycznego. Bob szyfruje jawną wiadomość (właściwie jej fingerprint uzyskany za pomocą kryptograficznej funkcji hashującej) swoim kluczem prywatnym i dołącza do wiadomości, a Alice i ktokolwiek inny może ją odszyfrować publicznym kluczem Boba i porównać z treścią jawną, uwierzytelniając ją.

W praktyce podpis cyfrowy charakteryzuje:

    obliczeniowo bezpieczne algorytmy asymetryczne (np. RSA)
    poprawna implementacja
    utrzymanie klucza prywatnego w tajemnicy
    dystrybucja kluczy publicznych przeprowadzona w sposób gwarantujący odpowiedniość do kluczy prywatnych (wykorzystanie PKI – Public Key Infrastructure oraz CA – Certificate Authority)  
    zgodność wykonywanych operacji z protokołem cyfrowego podpisu

Jedynie spełnienie tych 5 warunków powoduje, że cyfrowy podpis rzeczywiście uwierzytelnia wiadomość.

Przy użyciu funkcji hashujących pojawia się problem związany z atakiem wykorzystującym "paradoks urodzinowy" (Birthday attacks).

Paradoks urodzinowy (sprzeczny z intuicyjnością): 
Spośród 23 osób dwie z nich mają urodziny tego samego dnia z prawdopodobieństwem 50%. Dla 60 osób możemy być tego pewni na 99%.

W bardziej ogólnym spojrzeniu problem odnosi się do funkcji hashujących: liczba N-bitowych hashów wygenerowanych zanim nastąpi kolizja to nie  ale raczej .

Jest to wykorzystywane przy tzw. "Birthday attacks".

Załóżmy, że mamy funkcję, która zwraca wartości z równym prawdopodobieństwem z dziedziny n znaków. Średnio po obliczeniu wartości dla  argumentów znajdziemy parę x i y taką, że f(x) = f(y).

Atak powstał w celu przełamania blokowego szyfru Merkle’a-Hellman’a z 1981 a raczej prostej idei jego wzmocnienia poprzez użycie podwójnego szyfrowania dwoma niezależnymi kluczami. Wydawałoby się że taka operacja zwiększy dwukrotnie bezpieczeństwo – jednak tak nie jest.

Załóżmy, że atakujący zna tekst jawny P i szyfrogram C.

, gdzie k1 i k2 to dwa różne klucze.

Atakujący może obliczyć  dla wszystkich możliwych kluczy i zapisać w pamięci wyniki. Następnie może obliczyć  dla każdego k i porównać wyniki w tablicy. Jeśli otrzyma zgodność wtedy najprawdopodobniej znalazł oba klucze i może je zweryfikować na kolejnym zestawie P i C.

Jeżeli klucz jest długości n wtedy atak ma złożoność  zamiast  co stanowi bardzo istotną różnicę.

Jednak na atak ten jest także wrażliwy podpis cyfrowy. Wiadomość m jest zwykle podpisywana przez zaszyfrowaną kluczem prywatnym funkcję f(m).  // f – funkcja hashująca

Rozważmy następujący scenariusz: Bob chce oszukać Alice wysyłając jej fałszywy kontrakt do podpisu. W tym celu przygotowuje prawdziwy kontrakt m oraz ten fałszywy m`. Następnie zmienia tekstowe postacie kontraktu m i m` tworząc ogromną liczbę ich wersji o tym samym znaczeniu (np. wstawiając spacje). Używa na nich funkcji hashujących aż trafi na wersje m i m`, które dają taki sam wynik. Przedstawia uczciwy kontrakt Alice, ona go podpisuje a on następnie dokleja jej podpis do fałszywego kontraktu, co "dowodzi", że Alice go podpisała.

Aby uniknąć takiego ataku Alice powinna lekko zmodyfikować treść przedstawionego jej kontraktu przed podpisaniem.

Serwer Kerberos

System weryfikacji autentyczności używający algorytmu DES do ochrony ważnych danych takich jak hasła w sieci otwartej. Użytkownik podczas logowania do komputera, w którym aktywny jest Kerberos, otrzymuje od serwera Kerberos przepustkę (ticket). Przepustkę tę można odszyfrować jedynie przy użyciu hasła użytkownika. Przepustka zawiera informacje potrzebne do otrzymania dodatkowych przepustek. Serwer Kerberos ma dostęp do zaszyfrowanych haseł użytkowników.

Przepustka jest zaszyfrowana hasłem użytkownika.

 

Przepustka zawiera: 

    Klucz sesyjny Kses
    Przepustkę dla serwera przepustek (TGS) zaszyfrowaną kluczem sesyjnym oraz kluczem serwera przepustek: EtgsEKses{Tses}

Hasła są zapisane w serwerze Kerberos, a nie na poszczególnych stacjach roboczych.

Hasła użytkownika nie są nigdy przesyłane przez sieć.

Autentyczność użytkownika jest możliwa do zweryfikowania, gdyż obie strony znają hasło; analogicznie jest w drugą stronę.

Podsłuchiwacz, który przechwyciłby przepustkę nie będzie w stanie nic z nią zrobić bez znajomości hasła. Hasła nie przepływają przez sieć, więc podczas przesyłania hasło nie trafi w ręce hakera.

Podczas pierwszego logowania do stacji roboczej zabezpieczonej przez Kerberos, stacja robocza komunikuje się z serwerem przepustek zaszyfrowaną kluczem sesyjnym.  TGS wysyła przepustkę zaszyfrowaną hasłem serwera plików. Teraz stacja robocza może przedstawić przepustkę serwerowi plików, który odszyfruje ją własnym hasłem.

 

Żądanie przepustki dla serwera plików jest zaszyfrowane kluczem sesyjnym.

Otrzymywana przez użytkownika przepustka od serwera plików jest szyfrowana kluczem serwera plików. Wewnątrz przepustki jest adres IP i nazwa użytkownika umieszczone tam przez TGS.

TGS ma pewność, co do tożsamości użytkownika, co pozwala serwerowi plików na nadanie żądanych praw użytkownikowi (udostępnienie mu określonych zasobów i praw).

Aby uniemożliwić podsłuchiwanie i powtórne późniejsze przesyłanie danych przez nieautoryzowanych użytkowników (replay attack), system Kerberos dodaje do żądania informację o godzinie i dacie.

Poza Kerberos istnieją inne systemy kontroli autentyczności: 
SecureRPC – używane z kluczem publicznym 
DCE – oparte na Security Server 
SESAME – umożliwiający pracę w środowisku heterogenicznym