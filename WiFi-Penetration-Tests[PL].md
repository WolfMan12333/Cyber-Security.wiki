# **Tworzymy laboratorium :D("uroczyście przysięgam że knuję coś niedobrego")**

Tworzymy laboratorium:

1.Pierwsza część do włamań do sieci WiFi :D . Postaram się tutaj w jasny sposób tłumaczyć w czym rzecz inna sprawa że początkującym nie polecam czytania tego tutoriala wcześniej nadrobić zaległości z sieci:

comptia network+: https://www.cybrary.it/course/comptia-network-plus/

comptia security+: https://www.cybrary.it/course/comptia-security-plus/

comptia linux+: https://www.cybrary.it/course/comptia-linux-plus/

cisco ccna: https://www.cybrary.it/course/cisco-ccna/

Myśle, że przerobienie każdego z nich nie jest złym pomysłem co nie znaczy że to koniec nauki.

 

 

1.2.Wymagania:

1.2.1Dwa laptopy z wbudowanymi bezprzewodowymi kartami sieciowymi(jeden z Kali Linux a drugi XP, Vista, 7)

 

1.2.2.Jedna bezprzewodowa karta sieciowa:

obsługująca wstrzykiwanie pakietów(ang. packet injection) oraz nasłuchiwania i przechwytywania pakietów(packet sniffing) i która jest obsługiwana przez system Kali Linux. Najlepszym rozwiązaniem jest Alfa AWUS036H: http://www.ceneo.pl/11058246#tab=spec - ten link wsadziłem tutaj tylko na potrzeby polskiej wersji językowej. Alternatywa to Edimax EW-7711UAN: http://www.euro.com.pl/karty-sieciowe-usb/edimax-ew-7711uan.bhtml .

 

1.2.3.Jeden bezprzewodowy punkt dostępowy: może być to każda firma i model, ważne by obsługiwały szyfrowania: WEP/WPA/WPA2.

 

1.2.4.No i połączenie z netem.

 

  

2.Instalacja Kali Linux:  

http://docs.kali.org/category/installation  pod tym linkiem kryje się bardzo ładniusia dokumentacja, według mnie lepiej instalacji nie da się opisać.

 

 

3.Konfiguracja bezprzewodowego punktu dostępowego:

3.1.Włącz bezprzewodowy punkt dostępowy i użyj kabla sieciowego Ethernet do połączenia laptopa z jednym z portów Ethernet punktu dostępowego.

3.2.Uruchom przeglądarkę sieciową i w polu adresu wpisz adres IP terminala konfiguracyjnego punktu dostępowego. (Jeżeli nie posiadasz odpowiedniego podręcznika użytkownika, możesz odnaleźć adres IP terminala konfiguracyjnego z poziomu wiersza poleceń(terminala linux) komendę route -n. Adres IP bramy sieciowej zazwyczaj jest w takiej sytuacji adresem IP punktu dostępowego.

 No automatic alt text available.

 

 

3.3.Po zalogowaniu się zapoznaj się z opcjami i ustawieniami swojego pkt. dostępowego. Przejdź do sekcji pozwalającej na ustawienie nowego identyfikatora SSID sieci.

3.4.Zmień domyślną wartość ID SSID na Wireless Lab. W niektórych modelach może być wymagane zrestartowanie całego urządzenia.

3.5.Przejdź do sekcji w której możesz zmienić ustawienia zabezpieczeń sieci bezprzewodowej(ang. Wireless Security) i wybierz otwarty dostęp do sieci(ang. Open Authentication).  Zazwyczaj jest to opcja Disable Security(wyłącz zabezpieczenia).

No automatic alt text available.

3.6.Zapisz zmiany i jeśli jest potrzeba zrestartuj całe urządzenie. Od teraz pkt. dostępowy powinien działać poprawnie i udostępniać sieć z identyfikatorem SSID Wireless Lab.

 

 

4.Konfigurowanie bezprzewodowej karty sieciowej:

4.1.Podłącz bezprzewodową kartę sieciową do portu USB laptopa z systemem Kali Linux.

4.2.Po zalogowaniu do systemu uruchom konsolę terminala i wpisz polecenie iwconfig. Odpowiedź powinna wyglądać mniej więcej tak:

No automatic alt text available.

4.3.Jak widać na rysunku, interfejs sieciowy naszej bezprzewodowej karty sieciowej nosi nazwę wlan1. Aby uaktywnić ten interfejs(jeśli jest nie aktywny) powinieneś w wierszu poleceń okna terminala wpisać ifconfig wlan1 up. Następnie, sprawdź bieżący stan interfejsu wpisujący komendę ifconfig wlan1 i zatwierdzając.

No automatic alt text available.

4.4.Adres MAC karty sieciowej powinien być taki sam jak adres MAC twojej karty Alfa(znajdziesz go na naklejce znajdującej się na spodzie obudowy karty).  W taki sposób możesz się upewnić, że włączyłeś odpowiedni/właściwy interfejs sieciowy.

 

5.Podłączanie się do pkt. dostępowego(konfiguracja bezprzewodowej karty sieciowej):

5.1.Sprawdź aktualnie wykrywane sieci przez naszą kartę poleceniem: iwlist wlan1 scanning

No automatic alt text available.

Image may contain: text

5.2.Z powodu iż różne pkt. dostępowe mogą oferować sieć bezprzewodową o takim samym identyfikatorze SSID, powinieneś zawsze sprawdzić, czy adres MAC w polu Address(adres) zgadza się z adresem MAC Twojego pkt. dostępowego.

5.3.W wierszu poleceń wykonaj: iwconfig wlan1 essid "Wireless Lab", następnie sprawdź status interfejsu przez komendę: iwconfig wlan1. Jeśli udało ci się prawidłowo połączyć się z pkt. dostępowym, w polu Access Point(punkt dostępu) wyników z polecenia iwconfig powinieneś zobaczyć MAC Twojego pkt. dostępowego.

No automatic alt text available.

5.4.Sprawdź w dokumentacji jaki ma adres IP interfejs zarządzania pkt. dostępowego. Jest to po prostu adres domyślnego routera, który można wyświetlić komendą: route -n. Ustaw adres IP w tej samej podsieci wpisując: ifconfig wlan1 adres_IP 192.168.0.1 netmask 255.255.255.0 up. Sprawdź czy polecenie wykonało się poprawnie poprzez wpisanie ifconfig wlan1.

5.5.Użyj ping do sprawdzenia połączenia z pkt. dostępowym: ping 192.168.0.1 , możesz także sprawdzić czy odpowiedzi nadchodzą z pkt. dostępowego używając komendy arp -a.

  No automatic alt text available.

 

Bardzo ważne jest by to co zostało tutaj opisane ogarnąć przed pójściem dalej, gdyż bez opanowania umiejętności konfiguracji połączenia bezprzewodowego nie będzie wstanie sobie dalej poradzić.

 

WolfMan12333





# **Sieci WLAN i związane z nimi zagrożenia("uroczyście przysięgam że knuję coś niedobrego") cz.2**

Sieci WLAN i związane z nimi zagrożenia

Budowa ramek w sieciach WLAN:

W WLAN komunikacja jest oparta o przesyłane ramki. Przykładowa ramka:

No automatic alt text available.

Pole sterujące ramki(ang Frame control) ma nieco bardziej złożoną strukturę:

No automatic alt text available.

Pole Typ określa rodzaj ramki WLAN, wskazując na jeden z trzech typów:

1.Ramki zarządzające - są odpowiedzialne za utrzymywanie komunikacji między punktami dostępowymi a klientami bezprzewodowymi. Ramki zarządzające dzielą się na podtypy:

    Authentication (uwierzytelnianie)
    De-authentication(anulowanie uwierzytelniania)
    Association Request(żądanie skojarzenia)
    Association Response(odpowiedź na żądanie skojarzenia)
    Reassociation Request(żądanie ponownego skojarzenia)
    Reassociation Response(odpowiedź na żądanie ponownego skojarzenia)
    Disassociation(anulowanie skojarzenia)
    Beacon(rozgłoszenie)
    Probe Request(sondowanie)
    Probe Response(odpowiedź na sondowanie)

2.Ramki sterujące - są odpowiedzialne za poprawną wymianę danych między punktem dostępowym a klientem bezprzewodowym. Ramki sterujące dzielą się na następujące podtypy:

    Request to Sent(RTS) (zgłoszenie zamiaru transmisji danych)
    Clear to Send(CTS) (odpowiedź na ramkę RTS)
    Acknowledgement(ACK) (potwierdzenie poprawnego odbioru ramki danych)

3.Ramki danych - przenoszą właściwe dane przesyłane w sieci bezprzewodowej. Ramki danych nie mają podtypów.

Zanim można rozpocząć nasłuchiwanie ramek w sieciach bezprzewodowych, musimy utworzyć interfejs sieciowy pracujący w trybie monitora. Utworzenie takie interfejsu daje możliwość nasłuchiwania i przechwytywania wszystkich ramek przesyłanych w sieci bezprzewodowej(nie ważne czy przesyłane dane są przeznaczone dla naszej karty czy też nie). W przypadku sieci kablowych mówimy, że taki interfejs sieciowy pracuje w trybie nasłuchiwania (ang.promiscous mode).

Tworzenie interfejsu pracującego w trybie monitora

1.W konsoli wpisz: iwconfig by upewnić się że system poprawnie wykrył kartę i załadował odpowiednie sterowniki:

No automatic alt text available.

2.Aktywacja interfejsu sieciowego poprzez poleceni: ifconfig wlan1 up. Sprawdź, czy karta działa poprawnie wpisując ifconfig wlan1. Jeśli działa poprawnie to powinieneś zobaczyć słowo UP, jak poniżej:

Image may contain: text

3.Aby przełączyć kartę w tryb monitora, użyj polecenie airmon-ng. Tutaj dowiesz się też czy wszystko działa poprawnie bo po uruchomieniu polecenie zobaczysz interjest sieciowy wlan1(jak poniżej):

Image may contain: text

4.Wykonaj airmon-ng start wlan1, które utworzy interfejs sieciowy pracujący w trybie monitora. Utworzony interfejs będzie miał nazwę wlan1mon.(W celu sprawdzenia czy interfejs został utworzony poprawnie wpisz airmon-ng).

Image may contain: text

5.Wykonaj polecenie ifconfig wlan1mon, na ekranie powinieneś zobaczyć to:

Image may contain: text

 

Przechwytywanie pakietów przesyłanych w sieci bezprzewodowej

1.Włącz pkt. dostępowy obsługujący sieć Wireless Lab.

2. Uruchom pakiet Wireshark, i w głównym oknie programu wybierz z menu Capture/Interfaces(przechwyć interfejsy).

No automatic alt text available.

3.Wybierz przechwytywanie pakietów z interfejsu sieciowego wlan1mon, klikając przycisk Start znajdujący się po prawej stronie nazwy interfejsu. Wireshark rozpoczyna przechwytywanie pakietów, przechwycone pakiety widzimy w głównym oknie programu Wireshark.

Image may contain: text

4.Aby wyświetlić wybrany pakiet zaznacz go na liście w górnym oknie a jego zawartość zostanie pokazana w środkowym oknie programu Wireshark.

Image may contain: text

5.By wyświetlić dokładniejsze informacje o pakiecie, kliknij ikonę trójkąta, znajdującą się z lewej strony ramki IEEE 802.11 wireless LAN management frame.

 

Przeglądanie ramek zarządzających, ramek sterujących i ramek danych

1.Aby wyświetlić wszystkie ramki zarządzające w polu Filter wpisz wlan.fc.type == 0 a następnie kliknij Enter lub przycisk Apply.

Image may contain: text

2.Aby wyświetlić ramki sterujące, wpisz do filtra wlan.fc.type == 1

Image may contain: text

3.Aby wyświetlić ramki danych wpisz wlan.fc.type == 2

Image may contain: text

4.Aby wybrać podtyp wyświetlanych ramek, w użyj wlan.fc.subtype w filtrze. Np, jeśli chcesz spośród ramek zarządzających wyświetlić tylko ramki podtypu Beacon wpisz: (wlan.fc.type == 0) && (wlan.fc.subtype == 8)

Image may contain: text

5.Zamiast ręcznie wpisywać filtry, możesz kliknąć prawym klawiszem dowolne pole nagłówka ramki wyświetlanej w środkowym oknie programu i z menu pod prawym przyciskiem mysz wybrać polecenie Apply as Filter/Selected.

Image may contain: screen

6.Wykonanie tego spowoduje automatyczne utworzenie odpowiedniego wyrażenia i umieszczenie go w polu Filter.

Nasłuchiwanie i przechwytywanie pakietów w sieci bezprzewodowej

1.W pierwszej kolejności ustalmy numer kanału, na którym pracuje pkt. dostępowy Wireless Lab. Aby to zrobić uruchom konsolę i wpisz polecenie airodump-ng --bssid wlan1mon, gdzie to adres MAC naszego bezp. pkt. dostępowego. Po chwili powinieneś ujrzeć informacje o naszym pkt. dostępowym.

2.W naszym środowisku testowym bezprzewodowy pkt. dostępowy, obsługujący sieć Wireless Lab pracuje na kanele 11. Aby można było nasłuchiwać i przechwytywać pakiety danych przesyłanych z pkt. dostępowego i z niego, musisz ustawić bezpzewodową kartę sieciową do pracy na tym samym kanale(11). W tym celu wpisz iwconfig wlan1mon channel 11, a następnie iwconfig wlan1mon, by upewnić sie że karta pracuje na właściwym kanale.

Image may contain: phone

 

3.Jeżeli wszystko jest dobrze zrobione możemy rozpocząć nasłuchiwanie pakietów na interfejsie wlan1mon. Kiedy Wireshark rozpocznie przechwytywanie pakietów, włącz filtr przepuszczający jedynie pakiety o id BSSID, odpowiwiadający pkt. dostępowemu. Aby to zrobić, w polu Filter wpisz wlan.bssid == , tak jak poniżej.

Image may contain: text

5.Aby zobaczyć tylko te pakiety wpisz: (wlan.bssid == ) && (wlan.fc.type_subtype == 0x20). Gdzie to adres MAC twojego pkt. dostępowego. Teraz na lapku z sys. Windows w przeglądarce sieciowej wpisz w polu adresu adres URL sieciowego interfejsu zarządzania pkt. dostępowym. Np.: http://192.168.0.1. Ta operacja spowoduje wygenerowanie i przesyłanie odpowiednich pakietów danych, które zostaną przechwycone przez program Wireshark.

6.Przechwytywanie pakietów daje możliwość łatwego i szybkiego analizowania danych, które nie są szyfrowane. Z tego powodu przesyłanie danych w sieciach bezprzewodowych należy zabezpieczyć za pomocą odpowiedniego mechanizmu szyfrowania.

Wstrzykiwanie pakietów

1.Aby przeprowadzić wstrzykiwanie pakietów, najpierw uruchom Wireshark i utwórz filtr: (wlan.bssid == ) && !(wlan.fc.type_subtype == 0x08). Ten filtr daje możliwość widzenia wszystkich pakietów oprócz Beacon.

2.W terminalu wpisz aireplay-ng -9 -e "Wireless Lab" -a wlan1mon

3. W Wireshark powinieneś zobaczyć cały szereg przechwyconych pakietów. Niektóre z nich zostały wysłane(wstrzyknięte) przez narzędzie aireplay-ng.

(!!! DLA NIE KUMATYCH:  PRZY UŻYCIU NARZĘDZIA AIREPLAY-NG UDAŁO CI SIĘ POMYŚLNIE WSTRZYKNĄĆ PAKIETY DO SIECI LABORATORYJNEJ WIRELESS LAB. ZWRÓĆ UWAGĘ ŻE  KARTA SIECIOWA WSTRZYKNĘŁA WYBRANE PRZEZ NAS PAKIETY DO SIECI, CHOCIAŻ NIE BYŁA PODŁĄCZONA DO PKT. DOSTĘPOWOEGO NA WSTRZYKNIĘTE PAKIETY!!!).

Eksperymentujemy z bezprzewodową kartą sieciową

1.Aby sprawdzić możliwości karty sieciowej w terminalu wpisz iwconfig wlan1mon. 

No automatic alt text available.

2. Aby przełączyć kartę na wybrany kanał, powinieneś wykonać polecenie iwconfig wlan1mon channel X, gdzie X to żądany numer kanału.

No automatic alt text available.

3.Polecenie iwconfig nie ma opcji pozwalającej na włączenie trybu channel hopping. Aby go włączyć, można napisać skrypt powłoki, natomiast znacznie prościej  użyć polecenia airodump-ng, które ma tę opcję. Daję możliwość skakania po wszystkich kanałach, po zestawie wybranych kanałów czy tylko po kanałach na wybranych pasmach. Wszystkie opcje ujrzysz: airodump-ng --help. 

No automatic alt text available.

Eksperymentujemy z bezprzewodową kartą sieciową(ciąg dalszy)

Na świecie jest coś takiego jak Organy Regulacyjne Sieci Bezprzewodowych. W Polsce mamy Urząd Komunikacji Elektronicznej(UKE) i jeżeli korzystasz z sieci WLAN, musisz przestrzegać obowiązujących wymogów prawnych narzuconych przez UKE. W wielu krajach złamanie takich przepisów jest bardzo poważnie traktowanym wykroczeniem(a w niektórych nawet przestępstwem) i jest karane z całą surowością prawa.

____________________________________________________________________________

1.Wyłącz komputer i odłącz od niego kartę bezprzewodową a następnie uruchom ponownie.

2.Po zalogowaniu w terminalu włącz monitorowanie komunikatów jądra systemu. Polecenie:  tail całość poniżej:

No automatic alt text available.

Podłącz teraz kartę sieciową i na ekranie powinieneś zobaczyć komunikaty  podobne jak na poniższym rysunku(opisują domyślne ustawienia wymogów prawnych i nadane  karcie sieciowej(domyślne ustawienia regionu).

No automatic alt text available.

3.Jeśli jesteś w USA to aby zmienić domyślne ustawienia wymogów prawnych karty sieciowej dla tego kraju, powinieneś w terminalu wpisać iw reg set US(dla polski iw reg set PL)

Image may contain: text

 

 

4.Przy okazji w USA nie ma możliwości korzystania z kanału 12(nie jest dozwolone).

Image may contain: text

5.Sytuacja przedstawia się podobnie w przypadku zmiany mocy nadawania karty. W USA maksymalna moc nadawania bezprzewodowej karty sieciowej jest ograniczona d o27 dBm (500 mW), zatem nawet jeżeli Twoja bezprzewodowa może nadawać z mocą 1 W(30 dBm), to ze względów prawnych nie możesz jej skonfigurować do pracy z pełną mocą.

Image may contain: text

 

 Image may contain: text

 

Nauczyliśmy się schematów ramek, nasłuchiwania pakietów i wstrzykiwania pakietów a także zmianę ustawień karty sieciowej i monitorowanie komunikatów jądra systemu(bardzo przydatne).

 

WolfMan12333




# **Omijanie uwierzytelnienia sieci WLAN("uroczyście przysięgam że knuję coś niedobrego") cz.3**

Ujawnianie ukrytych identyfikatorów SSID sieci

1. Jeżeli za pomocą programu Wireshark będziesz monitorować ramki rozgłoszeniowe  sieci  Wireless Lab, to zobaczysz, że identyfikator SSID jest przesyłany w postaci otwartego tekstu. Ramki rozgłoszeniowe (ramki typu Beacon) powinny wyglądać tak jak na rysunku poniżej:

No automatic alt text available.

2. Teraz zmień konfigurację pkt. dostępowego sieci Wireless Lab tak, aby wyłączyć rozsyłanie identyfikatora SSID. W zależności od modelu wykorzystywanego pkt. dostępowego nazwy odpowiednich opcji mogą być różne. W przypadku naszego routera musimy na karcie Wireless Settings wyłączyć opcję Enable SSID Broadcast, tak jak pokazano na kolejnym rysunku.

Image may contain: text

3. Jeżeli teraz przyjrzysz się ramkom przechwytywanym przez program Wireshark to z pewnością zauważysz, że identyfikator SSID Wireless Lab zniknął z ramek rozgłoszeniowych - i właśnie o to chodzi w ukrywaniu identyfikatorów SSID.

No automatic alt text available.

4. Aby ominąć takie "zabezpieczenie", najpierw użyjemy pasywnej techniki polegającej na oczekiwaniu, aż jakiś uprawniony klient podłączy się do pkt. dostępowego. Takie zdarzenie spowoduje wygenerowanie pakietów Probe Request(sondowanie) i Probe Response(odpowiedź na sondowanie), które zawierają identyfikator SSID sieci i w ten sposób ujawniają jego obecność.

No automatic alt text available.

5. Alternatywnym rozwiązaniem może być użycie polecenia aireplay-ng do wysłania w imieniu pkt. dostępowego do wszystkich stacji pakietów Deauthentication (anulowanie uwierzytelnienia).  Aby to zrobić, powinieneś otworzyć okno terminala i wpisać polecenie aireplay-ng -0 5 -a wlan1mon, gdzie to adres MAC naszego routera. Opcja -0 powoduje wybranie ataku polegającego na anulowaniu uwierzytelnienia (ang. deauthentication attack), a 5 to liczba pakietów, które mają zostać wysłane. Ostatnia opcja, -a, pozwala na podanie adresu MAC pkt. dostępowego, który jest naszym celem.

No automatic alt text available.

6. Wysłanie pakietów Deauthentication wymusza na wszystkich uprawnionych klientach rozłączenie i ponowne przyłączenie się do pkt. dostępowego. Aby łatwiej zaobserwować, co się dzieje, możesz w programie Wireshark utworzyć filtr, który będzie przepuszczał tylko pakiety Deauthentication.

Image may contain: text

7. Pakiety Probe Response(odpowiedź na sondowanie), przesyłane przez pkt. dostępowy do podłączających się klientów, ujawniają identyfikator SSID sieci. Przykładowy przebieg takiej sesji możemy zobaczyć w programie Wireshark, co przedstawiono na rysunku niżej. Kiedy uprawniony klient ponownie łączy się z pkt. dostępowym, możemy zobaczyć identyfikator SSID przesyłany w ramkach Probe Request(sondowanie) oraz Probe Response(odpowiedź na sondowanie). Aby zobaczyć wszystkie ramki przesyłane do i z pkt. dostępowego (z wyjątkiem ramek rozgłoszeniowych), możesz użyć filtra (wlan.bssid == ) && !(wlan.fc.type_subtype == 0x08). Operator && to jest AND a ! negacja.

No automatic alt text available.

Omijanie filtrowania adresów MAC

1.Najpierw musimy zmienić konfigurację punktu dostępowego tak, aby włączyć filtrowanie adresów MAC.  Następnie do listy uprawnionych adresów MAC trzeba dodać adres MAC laptopa, który będzie celem ataku. W przypadku naszego przykładowego routera cała procedura wygląda następująco:

No automatic alt text available.

2. Po włączeniu mechanizmu filtrowania adresów MAC do pkt. dostępowego będą się mogły podłączyć tylko te klienty, których adresy znajdują się na liście uprawnionych adresów MAC. Jeżeli próbę podłączenia podejmie klient, którego adresu MAC nie ma na liście uprawnionych , taka operacja zakończysz się niepowodzeniem.

3. Jeżeli adresu MAC klienta nie ma na liście uprawnionych, pkt. dostępowy wysyła do klienta informacje o braku uwierzytelnienia, która wygląda mniej więcej tak, jak to zostało przedstawione na rysunku niżej

No automatic alt text available.

4. Aby ominąć mechanizm filtrowania adresów MAC, najpierw użyjemy polecenia airodump-ng do oszukania adresów MAC klientów podłączonych już do pkt. dostępowego. W tym celu powinieneś otworzyć terminal i wprowadzić airodump-ng -c 11 -a --bssid wlan1mon. Dzięki użyciu opcji bssid będzie można monitorować tylko wybrany pkt. dostępowy, którym jesteśmy zainteresowani. Opcja -c 11 powoduje przełączenie bezprzewodowej karty sieciowej na kanale 11, czyli kanał, na którym pracuje  pkt. dostępowy. Opcja -a sprawia, że w wynikach dla polecenia airodump-ng wyświetlane będą tylko informacje o klientach, które są przypisane do wybranego pkt. dostępowego i połączone z nim. W rezultacie wykonania takiego polecenia otrzymasz listę adresów mAC klientów powiązanych z pkt. dostępowym.

No automatic alt text available.

5.Kiedy znajdziesz adres MAC uprawnionego klienta, możesz sie pod niego "podszyć" używając polecenia macchanger do sfałszowania naszego adresu MAC(narzędzie macchanger jest częścią dystrybucji systemu Kali Linux). Aby to zrobić powinieneś z poziomu okna terminala wykonać polecenie macchanger -m wlan1mon. Od tej chwili adres MAC, który podałeś jako argument opcji -m, będzie nowym "sfałszowanym" adresem interfejsu wlan1mon.

Image may contain: phone

(Na potrzeby pokazu)

 

6.Jak widać, od tej chwili, posługując się sfałszowanym adresem MAC uprawnionego klienta, można bez problemu podłączyć się do pkt. dostępowego.

Podłączanie się do pkt. dostępowego z otwartym dostępem

1. Najpierw musisz skonfigurować pkt. dostępowy sieci Wireless Lab tak, aby pracował w trybie uwierzytelniania z otwartym dostępem. W naszym przypadku cała operacja sprowadza się włączenia w sekcji Wireless Security (bezpieczeństwo sieci bezprzewodowej) opcji Disable Security(Wyłącz zabezpieczenia).

Image may contain: text

2. Teraz podłącz się do pkt. dostępowego, wykonując polecenie iwconfig wlan1mon essid "Wireless Lab".

Omijanie uwierzytelniania ze współdzielonym kluczem

(Tutaj Print Screenów nie spotkacie gdyż mój router nie posiada już opcji WEP)

1. Najpierw musimy skonfigurować pkt. dostępowy sieci Wireless Lab tak, aby pracował w trybie uwierzytelniania ze współdzielonym kluczem. W naszym przypadku cała operacja sprowadza się do zaznaczenia w sekcji Wireless Security opcji WEP oraz uwierzytelniania za pomocą współdzielonego klucza Shared Key.

2.Teraz podłącz uprawnionego klienta do pkt. dostępowego, używając współdzielonego klucza wybranego w punkcie 1.

3.Aby ominąć uwierzytelnianie ze współdzielonym kluczem, musisz rozpocząć nasłuchiwanie i przechwytywanie pakietów przesyłanych między pkt. dostępowym a jego klientami. Oprócz tego powinieneś również zachować w pliku na dysku zrzut wszystkich pakietów biorących udział w procesie uwierzytelniania. W tym celu w oknie terminala wykonaj polecenie airodump-ng wlan1mon -c 11 --bssid -w keystream. Opcja -w powoduje, że polecenie airodump-ng zapisuje przechwycone pakiety w pliku o nazwie keystream. Warto wiedzieć że dobrym rozwiązaniem będzie przechowywanie poszczególnych sesji przechwytywania pakietów w osobnych plikach, dzięki czemu będziesz mógł na spokojnie analizować poszczególne sesje na długo po ich zakończeniu.

4. Po zakończeniu przygotowań możesz cierpliwie czekać, aż uprawniony klient podłączy się do pkt. dostępowego, lub wymusić rozłączenie i ponowne połączenie klientów przy użyciu techniki selektywnego lub globalnego anulowania uwierzytelnienia, opisywanej w jednym z poprzednich podrozdziałów. Kiedy uprawniony klient podłączy się do pkt. dostępowego i proces jego uwierzytelniania zakończy się powodzeniem, polecenie airodump-ng przechwyci całą sesję przesyłania pakietów i zapisze ją w pliku na dysku. Dowodem na to, że przechwytywanie sesji zakończyło się powodzeniem, będzie pojawienie się w kolumnie AUTH wartości SKA(ang. Shared Key Authentication).

5. Przechwycony strumień klucza (ang. keystream) zostaje zapisany na dysku w bieżącym katalogu roboczym, w pliku o nazwie poprzedzonej słowem keystream. W naszym przypadku strumień klucza został zapisany w pliku o nazwie keystream-01-00-21-91-D2-8E-25.xor.

6.Aby teraz posłużyć się uzyskanym strumieniem klucza do "sfałszowania" uwierzytelnienia, powinieneś użyć polecenia aireplay-ng. Aby to zrobić, w terminalu wpisz: aireplay-ng -1 0 -e "Wireless Lab" -y keystream-01-00-21-91-D2-8E-25.xor -a -h aa:aa:aa:aa:aa:aa wlan1mon. Polecenie aireplay-ng pobierze strumień klucza, który uzyskałeś w pkt. 5, i dokona próby uwierzytelnienia połączenia z pkt. dostępowym o adresie MAC 00:21:91:D2:8E:25(czyli naszej sieci Wireless Lab). Jako adresu MAC klienta polecenie aireplay-ng użyje arbitralnie wybranego adresu aa:aa:aa:aa:aa:aa. Aby się przekonać w programie Wireshark rozpocznij przechwytywanie pakietów i użyj filtra wlan.addr == aa:aa:aa:aa:aa:aa.

7. Pierwszy pakiet to żądanie uwierzytelnienia przesłane przez polecenie aireplay-ng do pkt. dostępowego.

8. Drugi pakiet zawiera tekst wezwania, jakie pkt. dostępowy odsyła do klienta.

9. W trzecim pakiecie polecenie aireplay-ng przesyła zaszyfrowaną odpowiedź do pkt. dostępowego.

10. Ze względu na to, że polecenie aireplay-ng wykorzystało strumień klucza pozyskany wcześniej z nasłuchu pasywnego, proces uwierzytelniania kończy się powodzeniem i w czwartym pakiecie pkt. dostępowy wysyła do klienta komunikat o pomyślnym zakończeniu całego procesu.

11. Po otrzymaniu potwierdzenia, że proces uwierzytelnienia zakończył się powodzeniem, polecenie aireplay-ng wysyła do pkt. dostępowego sfałszowane żądanie skojarzenia (ang. Association Request), które również zakończy się powodzeniem.

12. Jeżeli sprawdzisz teraz zawartość logów w swoim pkt. dostępowym, to powinno się tam znaleźć informacje o tym że klient o adresie MAC AA:AA:AA:AA:AA:AA jest podłączony.

 

Podsumowując. Dowiedzieliśmy się dużo o działaniu uwierzytelniania w sieciach bezprzewodowych. Dowiedzieliśmy się tutaj, że ukrywanie identyfikatorów SSID sieci to typowy przykład stosowania metody zabezpieczenia przez utajnienie (ang. security by obscurity), która w praktyce jest łatwa do przełamania i nie zapewnia sieci praktycznie żadnego bezpieczeństwa. Nie zapewnia go również filtrowanie adresów MAC, ponieważ w sieciach bezprzewodowych adresy MAC uprawnionych klientów mogą być łatwo przechwycone poprzez pasywne nasłuchiwanie ruchu sieciowego. Dzieje się tak dlatego, że adresy MAC w przesyłanych pakietach nie są szyfrowane. Uwierzytelnianie z otwartym dostępem w rzeczywistości nie zapewnie żadnego uwierzytelniania. Uwierzytelnianie ze współdzielonym kluczem jest znacznie trudniejsze do ominięcia, ale przy użyciu odpowiednich narzędzi możliwe jest pozyskanie z przechwyconych pakietów strumienia klucza i wykorzystanie go do generowania odpowiedzi na kolejne wezwania przesyłane przez pkt. dostępowy. Dzięki takie rozwiązaniu można pomyślnie przejść proces uwierzytelniania i połączyć się z pkt. dostępowym bez znajomości samego współdzielonego klucza.

WolfMan12333



# **Słabe strony protokołów szyfrowania w sieciach WLAN("uroczyście przysięgam że knuję coś niedobrego") cz.4**

Przełamywanie zabezpieczeń protokołu WEP

Tak jak poprzednio tutaj też nie udostępnię żadnych grafik, gdyż nie posiadam w routerze opcji szyfrowania WEP.

1. Najpierw musimy przy użyciu przeglądarki sieciowej podłączyć się do interfejsu zarządzającego pkt. dostępowego sieci Wireless Lab i przejść do sekcji ustawień, w której można wybierać metody szyfrowania połączeń sieci bezprzewodowych.

2. W przypadku przykładowego pkt. dostępowego możemy tego dokonać poprzez ustawienie w sekcji Wireless Security opcji WEP. Oprócz tego musimy również wybrać długość klucza WEP. Wybieramy klucz WEP o długości 128 bajtów. Opcja Key Type została ustawiona na wartość 128bit, a jako klucza WEP użyjmy następującego ciągu wartości szesnastkowych: abcdefabcdefabcdefabcdef12. ( Naturalnie w swoich laboratoriach możecie użyć innych ustawień).

3. Po zakończeniu konfiguracji pkt. dostępowy powinien udostępniać sieć Wireless Lab zabezpieczoną protokołem WEP. Teraz możesz przystąpić do odpowiedniego skonfigurowania komputera, za pomocą którego przeprowadzisz atak.

4. W oknie terminala włącz interfejs sieciowy wlan1. ( ifconfig wlan1 up ).

5. Następnie wykonaj: ( airmon-ng start wlan1 )

6. Polecenia spowodują utworzenie interfejsu wlan1mon pracującego w trybie monitora. Aby sprawdzić, czy interfejs wlan1mon został poprawnie utworzony, powinniśmy użyć polecenia iwconfig.

7. Do zlokalizowania pkt. dostępowego, który będzie celem ataku, użyjemy teraz polecenia airodump-ng. W terminalu wpiszmy: airodump-ng wlan1mon

8. Jeżeli wszystko funkcjonuje poprawnie, wyniki działania tego polecenia powinny ujawniać obecność pkt. dostępowego sieci Wireless Lab, pracującego z protokołem WEP.

9. Tutaj interesuje nas tylko sieć Wireless Lab, dlatego powinieneś wykonać polecenie przedstawione poniżej, dzięki któremu wyświetlane będą tylko pakiety pochodzące z tej sieci.

airodump-ng --bssid 00:21:91:D2:8E:25 --channel 11 --write WEPCrackingDemo wlan1mon

10. Użycie dyrektywy --write powoduje, że polecenie airodump-ng będzie zapisywało przechwytywane pakiety w pliku pcap o nazwie WEPCrackingDemo.

11. Teraz możemy użyć znanego nam klucza WEP abcdefabcdefabcdefabcdef12 i podłączyć klienta bezprzewodowego do pkt. dostępowego. Jeżeli połączenie zakończy się pomyślnie, powinieneś zobaczyć to na ekranie w wynikach działania polecenia airodump-ng.

12. Jeżeli wykonasz teraz polecenie ls, w bieżącym katalogu roboczym powinieneś zobaczyć pliki o nazwach rozpoczynających się od prefiksu WEPCrackingDemo-*. Są to pliki utworzone przez polecenie airodump, zawierające pakiety przechwycone z sieci bezprzewodowej Wireless Lab.

13. Zapewne nie masz zbyt wielu przechwyconych pakietów ( możesz to zobaczyć w kolumnie #Data, u mnie wynosiła 75 pakietów ). Do wykorzystania słabości protokołu WEP i przeprowadzenia pomyślnego ataku potrzebna będzie znacznie większa liczba przechwyconych pakietów, zaszyfrowanych przy użyciu tego samego klucza. Z tego powodu trzeba jakoś zmusić sieć do wyprodukowania większej liczby pakietów danych. Aby to zrobić, należy użyć polecenia aireplay-ng.

14. Dzięki użyciu polecenia aireplay-ng możesz przechwytywać pakiety ARP i następnie z powrotem wstrzykiwać je do sieci, symulując odpowiedzi na żądania ARP. Polecenie aireplay-ng powinieneś uruchomić w osobnym oknie terminala. Powtarzający wysyłanie tych pakietów kilka tysięcy razy, wygenerujesz w sieci całkiem spory ruch. Chociaż polecenie aireplay-ng nie zna klucza WEP używanego w atakowanej sieci, nadal jest stanie zidentyfikować pakiety ARP, bazując na sprawdzaniu rozmiarów przesyłanych pakietów. ARP jest protokołem o stałej długości nagłówka, dzięki czemu rozmiar pakietów ARP przesyłanych w sieci  może być łatwo ustalony i użyty do ich wyszukiwania wśród pozostałych pakietów, nawet wówczas, gdy przesyłane pakiety są zaszyfrowane.

Do wykonania takiej operacji użyj polecenia aireplay-ng z następującymi opcjami -3 powoduje powtarzanie pakietów ARP, -b pozwala na określenie identyfikatora BSSID sieci, a -h umożliwia zdefiniowanie adresu MAC klienta, pod którego się podszywamy. Trzeba tak zrobić, ponieważ atak polegający na powtarzaniu pakietów jest skuteczny tylko wtedy, gdy pakiety są wysyłane przez klienta, który został pomyślnie "uwierzytelniony" i przypisany do pkt. dostępowego.

aireplay-ng -3 -b E8:94:F6:62:1E:8E -h 20:10:7A:45:36:61

15. Niemal od razu po uruchomieniu powyższego polecenia rozpocznie się przechwytywanie pierwszych pakietów ARP i wstrzykiwanie ich ponownie do sieci. Jeżeli po uruchomieniu tego polecenia na ekranie zaczną pojawiać się błędy, spróbuj ponownie uruchomić polecenie aireplay-ng, tym razem dodając jednak w wierszu wywołania opcję --ignore-negative-one.

16. Teraz po uruchomieniu powyższego polecenia rozpoczynamy przechwytywanie dużej liczby pakietów danych. Wszystkie przechwycone pakiety zostają zapisane na dysku w plikach WEPCrackingDemo-*, które widziałeś już przed chwilą.

17. Teraz wreszcie możesz przystąpić do właściwego procesu "łamania" zabezpieczeń protokołu WEP. Aby to zrobić, otwórz nowe okno terminala i uruchom polecenie aircrack-ng, podając jako argument wywołania nazwę pliku WEPCrackingDemo-01.cap. Polecenie aircrack-ng rozpocznie analizę i próbę złamania klucza WEP na podstawie pakietów danych zapisanych w pliku. Zwróć uwagę, że dobrym rozwiązaniem jest jednoczesne uruchomienie polecenia airodump-ng przechwytującego i zapisującego pakiety WEP, polecenia aireplay-ng przeprowadzającego atak metodą powtarzania przechwyconych do tej pory pakietów. W tym doświadczeniu każde z tych poleceń zostało uruchomione w osobnym oknie terminala.

18. Liczby pakietów danych niezbędnych do przeprowadzenia pomyślnego ataku na klucz WEP nie można wyznaczyć w prosty i powtarzalny sposób, ale z doświadczeń wynika, że powinno to być mniej więcej sto tysięcy lub więcej pakietów. W przypadku szybkich sieci o dużym natężeniu ruchu ( lub w przypadku użycia polecenia aireplay-ng ) czas niezbędny do zebrania takiej liczby pakietów to od 5 do 10 minut.

Jeżeli liczba pakietów danych zapisanych w danej chwili w pliku jest niewystarczająca polecenie aircrack-ng zawiesi pracę do czasu zebrania większej liczby pakietów. Po przechwyceniu odpowiedniej liczby nowych pakietów polecenie automatycznie wznowi działanie.

19. Po przechwyceniu i zapisaniu odpowiedniej liczby pakietów polecenie aircrack-ng zazwyczaj będzie w stanie bez trudności złamać klucz WEP. Kiedy tak się stanie, na ekranie pojawi się odpowiedni komunikat zawierający odkryty klucz i polecenia zakończy działanie.

20. Warto zauważyć, że protokół WEP jest całkowicie podatny na taki atak i dowolny klucz WEP ( niezależnie od tego, jak bardzo złożony) prędzej czy później zostanie złamany przez polecenia aircrack-ng. Jedynym elementem potrzebnym do przeprowadzenia takiego ataku jest zebranie odpowiedniej liczby pakietów zaszyfrowanych przy użyciu tego klucza, zapisanie ich w pliku i podanie tego pliku jako argumentu wywołania polecenia aircrack-ng.

Łamanie słabych haseł w sieciach z szyfrowaniem WPA-PSK

1. Najpierw przy użyciu przeglądarki sieciowej podłącz się do terminala konfiguracyjnego pkt. dostępowego sieci laboratoryjnej Wireless Lab i skonfiguruj pkt. dostępowy tak, aby korzystał z szyfrowania WPA-PSK. Jako hasła WPA-PSK użyj ciągu znaków abcdefgh, dzięki czemu będzie ono podatne na atak słownikowy

No automatic alt text available.

2. W oknie terminala wykonaj przedstawione poniżej polecenie, które rozpocznie przechwytywanie i zapisywanie na dysku pakietów przesyłanych w sieci Wireless Lab.

airodump-ng --bssid 00:21:91:D2:8E:25 --channel 11 --write WPACrackingDemo wlan1mon

Wyniki działania tego polecenia macie poniżej:

No automatic alt text available.

3. Teraz musimy poczekać, aż jakiś uprawniony klient podłączy się do pkt. dostępowego, dzięki czemu będziemy w stanie przechwycić pakiety czteroetapowej negocjacji uwierzytelniania. Zamiast tego możemy wstrzyknąć do sieci pakiet anulowania uwierzytelnienia, który wymusi rozłączenie i ponowne przyłączenie się klientów. Aby nie czekać na nowego klienta sieci i przyspieszyć cały atak, skorzystaj z tego drugiego rozwiązania. Podobnie jak w poprzednim ćwiczeniu, w przypadku napotkania problemów powinieneś spróbować ponownie uruchomić polecenie, dodając w wierszu wywołania opcję --ignore-negative-one. Warto zauważyć, że w takiej sytuacji może okazać się konieczne wykonanie co najmniej kilku prób uruchomienia tego polecenia.

No automatic alt text available.

4. Po przechwyceniu przebiegu czteroetapowej negocjacji uwierzytelnienia polecenie airodump-ng poinformuje Cię o tym, wyświetlając w prawym górnym rogu ekranu komunikat WPA Handshake, a następnie identyfikator BSSID pkt. dostępowego. Jeżeli używałeś opcji --ignore-negative-one, komunikat ten może zostać zastąpiony innym. W takiej sytuacji powinieneś po prostu uważnie obserwować wyniki działania polecenia, aby zauważyć moment przechwycenia całego procesu uwierzytelniania.

5. Teraz możesz zatrzymać polecenie airodump-ng. Następnie uruchom program Wireshark, otwórz w nim plik pcap zawierający przechwycone pakiety i przyjrzyj sie przebiegowi czteroetapowej negocjacji uwierzytelnienia. Pakiety w oknie programu Wireshark powinny wyglądać mniej więcej tak, jak na rysunku zamieszczonym poniżej. Pierwszy pakiet negocjacji został zaznaczony. Pakiety biorące udział w negocjacjach uwierzytelniania w kolumnie Protocol mają wartość EAPOL a w kolumnie Info - wartość Key.

No automatic alt text available.

6. W tym momencie możesz rozpocząć właściwy proces łamania klucza. Aby to zrobić, będzie Ci potrzebny słownik zawierający listę najczęściej wykorzystywanych haseł. W systemie Kali Linux znajdziesz wiele plików ze słownikami haseł, które znajdują się w katalogu metasploit (ja osobiście używam rockyou.txt ), tak jak to zostało przedstawione na rysunku poniżej. Warto zauważyć, że szanse powodzenia ataku na sieci z szyfrowaniem WPA zależą głównie od tego, jak dobry słownik haseł posiadasz. Jak już wspominaliśmy, Kali Linux ma całkiem sporo gotowych do użycia słowników haseł, aczkolwiek w wielu sytuacjach będą one niewystarczające. Hasła wybierane przez administratorów sieci bezprzewodowych zależą od wielu różnych czynników, na przykład elementem hasła mogą być ulubione tematy administratora, nazwa kraju, w którym działa dana sieć, nazwy powszechnie występujące w danym regionie itp. Oprócz tego duży wpływ na siłę hasła ma również to, jaką znajomość zagadnień związanych z bezpieczeństwem sieci posiadają administratorzy i użytkownicy sieci. Przed przeprowadzeniem audytu bezpieczeństwa, w skład którego wchodzą testy penetracyjne sieci bezprzewodowych, warto przygotować sobie wcześniej obszerne słowniki uwzględniające lokalną specyfikę danej sieci.

No automatic alt text available.

7. Uruchom polecenie aircrack-ng i jako argumenty wywołania podaj nazwę pliku pcap zawierającego przechwycone pakiety oraz ścieżkę do pliku słownika. W naszym przypadku użyliśmy pliku nmap.lst, tak jak to zostało przedstawione poniżej.

No automatic alt text available.

8. Polecenia aircrack-ng będzie używało pliku słownika do sprawdzania kolejnych haseł i złamania klucza szyfrowania. Jeżeli hasło używane w sieci znajduje sie w pliku słownika, po pewnym czasie zostanie odszukane i polecenie aircrack-ng powiadomi Cię o tym, wyświetlając na ekranie odpowiednie informacje, co zostało pokazane poniżej.

No automatic alt text available.

9. Warto w tym miejscu zwrócić uwagę, że ponieważ przeprowadzamy atak słownikowy, warunkiem jego powodzenia jest to, że właściwe hasło musi znajdować się w słowniku, który przekazujesz jako argument wywołania polecenia aircrack-ng. Jeżeli hasła nie ma w słowniku, atak zakończy się niepowodzeniem!

Przyspieszenie procesu łamania kluczy

1. Jeżeli chcesz wcześniej obliczyć wartości kluczy PMK dla danego słownika i danego identyfikatora SSID sieci, możesz użyć polecenia genpmk. Aby to zrobić, w oknie terminala wpisz polecenie:

genpmk -f <nazwa_pliku_słownika> -d PMK-Wireless-Lab -s "Wireless Lab"

W wyniku działania polecenia zostanie utworzony plik o nazwie PMK-Wireless-Lab, zawierający obliczone wartości kluczy PMK.

No automatic alt text available.

2. Teraz skonfigurujemy pkt. dostępowy tak, aby sieć bezprzewodowa wykorzystywała szyfrowanie WPA-PSK z hasłem abcdefgh (obecne w naszym słowniku), a następnie przechwycimy wymianę pakietów, która będzie miała miejsce podczas czteroetapowej negocjacji uwierzytelniania uprawnionego klienta. Po zakończeniu przechwytywania użyjemy pakietu Cowpatty do złamania hasła WPA (rysunek poniżej). 

No automatic alt text available.

Złamanie naszego hasła przy użyciu pakietu Cowpatty oraz wcześniej obliczonych tablic wartości kluczy PMK zajęło nieco ponad 7 sekund.

3. Dla porównania użyj teraz polecenia aircrack-ng z tym samym plikiem słownika, ale bez wcześniejszego obliczania wartości kluczy PMK. W naszym przypadku razem cała operacja zajęła ponad 22 minut, co doskonale obrazuje złożoność wykonywanych obliczeń oraz zysk, jaki daje wcześniejsze obliczenie wartości kluczy PMK.

4. Jeżeli chciałbyś użyć obliczonych wcześniej wartości kluczy PMK do łamania haseł przy użyciu polecenia aircrack-ng, będziesz musiał skorzystać z narzędzia o nazwie airolib-ng PMK-Aircrack --import cowpatty PMK-Wireless-Lab, gdzie PMK-Aircrack to nazwa bazy kluczy PMK w formacie akceptowanym przez polecenia aircrack-ng, która zostanie utworzona na podstawie danych z bazy cowpatty PMK-Wireless-Lab, zapisanej obecnie w formacie genpmk.

5. Po zakończeniu konwersji bazy kluczy PMK możesz użyć jej podczas łamania haseł przy użyciu polecenia aircrack-ng, co oczywiście znacząco przyspieszy cały proces. Aby się o tym przekonać, wykonaj polecenie: aircrack-ng -r PMK-Aircrack WPACrackingDemo2-01.cap

6. Są też w Kali Linux inne narzędzia, przykładowo Pyrit, które pozwolą Ci na użycie do łamania haseł systemów wyposażonych w wiele procesorów. Aby skorzystać z tego polecenia, powinieneś użyć opcji -r od podania nawy pliku pcap, zawierającego przechwycone pakiety, oraz opcji -i do zdefiniowania bazy kluczy PMK zapisanej w formacie genpmk. W tym samym systemie, którego wcześniej używaliśmy do pracy z innymi narzędziami, złamanie klucza przy użyciu pakiety Pyrit zajęło około 3 sekund (oczywiście korzystając z tej samej bazy kluczy PMK, którą utworzyliśmy wcześniej poleceniem genpmk).

Deszyfrowanie pakietów WEP i WPA

1. Procesowi deszyfrowania zostaną teraz poddane pakiety zapisane w pliku WEPCrackingDemo-01.cap, z którego korzystałeś podczas procesu łamania klucza WEP. W ćwiczeniu użyjemy kolejnego narzędzia z pakietu Aircrack-ng, które nosi nazwę airdecap-ng. Aby to zrobić, w oknie terminala wykonaj polecenie przestawione poniżej ( używając klucza WEP, który złamaliśmy w jednym z poprzednich ćwiczeń) :

airdecap-ng -w abcdefabcdefabcdefabcdef12 WEPCrackingDemo-02.cap

 

2. Odszyfrowane pakiety zostaną zapisane w pliku o nazwie WEPCrackingDemo-02-dec.cap. Do wyświetlenia pierwszych dziesięciu pakietów z tego pliku użyj narzędzia o nazwie tshark. Pamiętaj, że w Twoim przypadku zawartość przechwyconych pakietów może być zupełnie inna.

No automatic alt text available.

3. Deszyfrowane pakiety WPA/WPA2 PSK przy użyciu złamanych wcześniej kluczy i polecenia airdecap-ng odbywa się dokładnie w taki sam sposób. Aby się o tym przekonać, przejdź do okna terminala i wykonaj polecenie przedstawione poniżej:

airdecap-ng -p abcdefgh WPACrackingDemo-02.cap -e "Wireless Lab"

No automatic alt text available.

Podłączanie się do sieci wykorzystującej szyfrowanie WEP

1. Po złamaniu klucza WEP możesz się podłączyć do takiej sieci, wykonując polecenie iwconfig. Aby to zrobić, użyj klucza WEP, który uzyskałeś w jednym z poprzednich ćwiczeń - abcdefabcdefabcdefabcdef12

Podłączanie się od sieci wykorzystującej szyfrowanie WPA

1. W przypadku sieci wykorzystującej szyfrowanie WPA proces podłączania się jest nieco bardziej złożony. Polecenie iwconfig nie może być używane do podłączania się do prywatnych i korporacyjnych sieci WPA/WPA2, ponieważ po prostu nie obsługuje takich połączeń.  Z tego powodu w tym ćwiczeniu należy skorzystać z nowego narzędzia, o nazwie WPA_supplicant. Aby użyć go do podłączenia się do wybranej sieci bezprzewodowej, najpierw musisz utworzyć odpowiedni plik konfiguracyjny, tak jak przedstawiono na rysunku poniżej. Plikowi nadaj nazwę wpa-supp.conf.

No automatic alt text available.

2. Po utworzeniu pliku pliku konfiguracyjnego możesz podłączyć się do sieci WPA. Aby to zrobić, przejdź do okna terminala i wykonaj polecenie wpa_supplicant -D wext -i wlan0 -c wpa-supp.conf. Gdy uzyskasz poprawne połączenie, polecenie wpa_supplicant poinformuje Cię o tym, wyświetlając na ekranie komunikat: Connection to XXXX completed.

3. Po uzyskaniu połączenia zarówno w przypadku sieci WEP, jak i WPA, powinieneś użyć polecenia dhcpclient3 do uzyskania odpowiedniego adresu IP z serwera DHCP. Aby to osiągnąć, powinieneś w oknie terminala wykonać polecenie dhcpclient3 wlan0.

 

Podsumowanie

Tutaj nauczyliśmy się łamać szyfrowania WEP i WPA/WPA2 PSK. A także że szyfrowania WPA/WPA2 nie można złamać istniejącymi metodami kryptograficznymi, aczkolwiek w sytuacji, kiedy sieć WPA/WPA2 PSK korzysta ze słabego, źle dobranego hasła, możliwe jest jego złamanie po przeprowadzeniu ataku metodą słownikową.

 

 

WolfMan12333






# **Ataki na infrastrukturę sieci WLAN("uroczyście przysięgam że knuję coś niedobrego") cz.5**

Łamanie domyślnych fabrycznych haseł pkt. dostępowych

1. Uruchom przeglądarkę sieciową i połącz się z interfejsem zarządzania punktem dostępowym sieci Wireless Lab. 

No automatic alt text available.

2. Ze strony internetowej producenta pkt. dostępowego możesz dowiedzieć się że domyślne poświadczenia logowania dla admina to admin/password. Dzięki temu po zainstalowaniu i włączeniu nowego routera możesz od razu zalogować się do niego na prawach admina. To doskonale pokazuje jak łatwo można się "włamać" do pkt. dostępowego, którego administrator nie zmienił domyślnego, fabrycznego hasła. Przygotowując się do przeprowadzenia testów penetracyjnych, powinieneś zawsze pobrać ze strony producenta podręcznik użytkownika danego modelu pkt. dostępowego. Dzięki temu zobaczysz, z jakim urządzeniem masz do czynienia i być może będziesz w stanie znaleźć jego potencjalnie słabe strony, które później wykorzystasz podczas testowania.

No automatic alt text available.

Ataki DoS

WLAN są bardzo podatne na ataki DoS, przeprowadzanie przy użyciu poniższych technik:

    Ataki typu anulowanie uwierzytelnienia (ang. Deauthentication attacks)
    Ataki typu anulowanie skojarzenia (ang. Disassociation attacks)
    Ataki typu CTS-RTS (ang. Clear-to-Send/Ready-to-Send)
    Zakłócanie lub zagłuszanie sygnału sieci bezprzewodowej.

Atak DoS typu anulowanie uwierzytelnienia

1. Używając przeglądarki sieciowej, połącz się z interfejsem zarządzania Twojego pkt. dostępowego i skonfiguruj go tak, aby sieć korzystała z uwierzytelnienia z otwartym dostępem, bez szyfrowania. Dzięki temu będziesz mógł bez problemu obserwować zawartość przesyłanych pakietów przy użyciu programu Wireshark.

No automatic alt text available.

2. Teraz podłącz uprawnionego klienta do pkt. dostępowego. W oknie terminala, w którym działa polecenie airodump-ng, możesz zobaczyć, że połączenie jest aktywne.

Image may contain: text

3. Przejdź do komputera, którego używasz do przeprowadzania ataków, i przy użyciu polecenia aireplay-ng wykonaj selektywny atak typu anulowanie uwierzytelnienia.

Image may contain: text

4. Zwróć uwagę, że wybrany klient całkowicie odłącza się od pkt. dostępowego. W razie potrzeby możesz to łatwo zweryfikować w oknie terminala, w którym działa polecenie airodump-ng.

No automatic alt text available.

5. Jeżeli do przeglądania ruchu w sieci używasz programu Wireshark, powinieneś zauważyć dużą liczbę pakietów typu anulowanie uwierzytelnienia (ang. Deauthentication), które przed chwilą wysłałeś, co zostało pokazane na pierwszym rysunku niżej.

No automatic alt text available.

6. W razie potrzeby można dokonać podobnego ataku na wszystkie klienty danej sieci. Aby to zrobić, powinieneś, podszywając się pod pkt. dostępowy, wysłać rozgłoszeniowy pakiet anulowania uwierzytelnienia (ang. broadcast deauthentication packet), co w efekcie spowoduje wymuszenie rozłączenia wszystkich klientów.

Image may contain: text

Złośliwy bliźniak i fałszowanie adresów MAC

1. Użyj polecenia airodump-ng do odszukania identyfikatorów BSSID oraz ESSID pkt. dostępowego, który będzie emulował nasz złośliwy bliźniak.

Image may contain: text

2. Podłącz uprawnionego klienta do pkt. dostępowego.

Image may contain: text

3. Korzystając z uzyskanych informacji, utwórz teraz nowy pkt. dostępowy, który będzie miał taki sam identyfikator ESSID, ale inny identyfikator BSSID oraz inny adres MAC. Aby to zrobić, użyj polecenia airbase-ng, tak jak przedstawiono niżej.

No automatic alt text available.

4. Nowy pkt. dostępowy pojawi się również w oknie terminala, w którym będzie działać polecenie airodump-ng. Aby je uruchomić, otwórz nowe okno terminala i wpisz polecenie przedstawione poniżej:

airodump-ng --channel 11 wlan1mon

Image may contain: text

 

5. Teraz wyślij do klienta pakiet anulowania uwierzytelnienia, dzięki czemu odłączy się on od pkt. dostępowego i natychmiast będzie próbował połączyć się jeszcze raz.

Image may contain: text

6. Jeżeli nowy pkt. dostępowy (złośliwy bliźniak) znajduje się bliżej klienta niż oryginalny, sygnał naszego nowego pkt. będzie silniejszy i klient podłączy się do złośliwego bliźniaka.

7. W razie potrzeby możesz również sfałszować identyfikator BSSID oraz adres MAC oryginalnego pkt. dostępowego, co sprawi że złośliwy bliźniak będzie jeszcze trudniejszy do wykrycia. Aby to zrobić, powinieneś wykonać polecenie przedstawione poniżej:

airbase-ng <router_mac> --essid "Wireless Lab" -c 11 wlan1mon

8. Jeżeli teraz spojrzysz na wyniki działania polecenie airodump-ng, przekonasz się że naszego złośliwego bliźniaka praktycznie nie da się wykryć.

No automatic alt text available.

9. Nawet używając polecenia airodump-ng, nie jesteś w stanie zauważyć, że na tym samym kanale działają dwa różne fizycznie pkt. dostępowe. Jak widać, taka konfiguracja jest najbardziej efektywną i jednocześnie najbardziej niebezpieczną formą złośliwego bliźniaka.

Nieautoryzowany pkt. dostępowy

1. Najpierw przy użyciu polecenia airbase-ng uruchom nieautoryzowany pkt. dostępowy i nadaj mu identyfikator ESSID Rogue.

Image may contain: text

2. Teraz powinieneś utworzyć most sieciowy pomiędzy interfejsem sieci Ethernet(będący częścią sieci autoryzowanej) i naszym nieautoryzowanym pkt. dostępowym. W tym celu najpierw musimy zainstalować pakiet narzędziowy bridge-utils, a następnie utworzyć interfejs sieciowy pełniący funkcję mostu, któremu nadamy nazwę WiFi-Bridge. Aby to zrobić wykonaj:

apt-get install bridge-utils

brctl addbr Wifi-Bridge

Image may contain: text

 

3. Następnie dodaj do mostu zarówno interfejs Ethernet, jak i wirtualny interfejs at0 utworzony przez polecenie airbase-ng. Aby to zrobić wykonaj:

brctl addif Wifi-Bridge eth0

brctl addif Wifi-Bridge at0

No automatic alt text available.

 

4. W kolejnym etapie musimy uaktywnić oba interfejsy, co spowoduje uaktywnienie naszego mostu sieciowego. Aby to zrobić wykonaj:

ifconfig eth0 0.0.0.0 up

ifconfig at0 0.0.0.0 up

No automatic alt text available.

5. Teraz pozostaje jeszcze tylko uaktywnić przekazywanie pakietów IP (ang. IP forwarding) w jądrze systemu, aby upewnić się, że pakiety są przesyłane tak, jak sobie tego życzysz. Wykonaj:

echo 1 >/proc/sys/net/ipv4/ip_forward

No automatic alt text available.

6. Od teraz każdy klient bezprzewodowy, który podłączy się do naszego nieautoryzowanego pkt. dostępowego, będzie miał pełny dostęp do autoryzowanej sieci komputerowej za pośrednictwem mostu sieciowego Wifi-Bridge, łączącego sieć kablową z nieautoryzowanym połączeniem bezprzewodowym. Aby to zweryfikować, podłącz klienta do nieautoryzowanego pkt. dostępowego Rogue. W systemie Win 7 takie połączenie może wygląda tak jak na poniżej.

Image may contain: text

7. Zwróć uwagę, że klient otrzymuje teraz adres IP z serwera DHCP działającego w autoryzowanej sieci LAN.

No automatic alt text available.

8. Od tej chwili możesz z poziomu nieautoryzowanego klienta bezprzewodowego uzyskać dostęp do dowolnego hosta znajdującego się w autoryzowanej sieci kablowej. W przykładzie przedstawionym poniżej używamy polecenia ping do sprawdzenia połączenia domyślną bramą sieciową.

No automatic alt text available.

 

Podsumowując

Przerobiliśmy:

    Wykorzystywanie domyślnych kont dostępu i haseł w pkt. dostępowych.
    Ataki typu odmowa usługi (DoS)
    Podstawione pkt. dostępowe udające legalne urządzenia (ataki typu evil twins) oraz fałszowanie adresów MAC pkt. dostępowych.
    Nieautoryzowane pkt. dostępowe w sieciach korporacyjnych.

 

 

 

WolfMan12333

 

 

# **Ataki na klienta sieci WLAN("uroczyście przysięgam że knuję coś niedobrego") cz.6**

Przeprowadzanie ataków typu Misassociation

1. W poprzednich ćwiczeniach używałeś klienta, który łączył się z punktem dostępowym sieci Wireless Lab. W tym ćwiczeniu włącz samego klienta,  bez włączania punktu dostępowego sieci Wireless Lab. Po uruchomieniu klienta otwórz okno terminala, wykonaj polecenie airodump-ng wlan1mon i sprawdź wyniki jego działania. Bardzo szybko przekonasz się, że klient nie jest skojarzony z żadnym punktem dostępowym (ang. not associated mode) i sonduje dostępne sieci w poszukiwaniu punktu dostępowego sieci Wireless Lab oraz innych sieci, których identyfikatory są przechowywane w zapisanym profilu.

Image may contain: text

2. Aby lepiej zrozumieć, co tutaj się dzieje, uruchom program Wireshark i rozpocznij nasłuchiwanie pakietów na interfejsie wlan1mon. Jak można się było spodziewać, zapewne zobaczysz całą masę najróżniejszych pakietów, które nie mają żadnego związku z naszą analizą. Aby wyświetlić tylko to, co Cię interesuje, powinieneś w programie Wireshark utworzyć filtr pokazujący wyłącznie pakiety sondowania (ang. Probe Requests packets) nadchodzące z klienta o adresie MAC, którego właśnie używasz.

No automatic alt text available.

3. W naszym przypadku wspomniany filtr będzie wyglądał następująco: wlan.fc.type_subtype == 0x04 && wlan.sa == . Po jego uaktywnieniu w oknie programu Wireshark powinny się pojawiać wyłącznie pakiety z identyfikatorami SSID poprzednio używanych sieci.

4. Teraz spróbuj uruchomić fałszywy pkt. dostępowy sieci Wireless Lab. Aby to zrobić, na komputerze wykorzystywanym do testów penetracyjnych otwórz okno terminala i wykonaj polecenie przedstawione poniżej:

airbase-ng -c 3 -e "Wireless lab" wlan1mon

No automatic alt text available.

5. W ciągu kilku najbliższych minut poszukujący sieci klient automatycznie podłączy się do naszego podstawionego pkt. dostępowego. To doświadczenie pokazuje, jak łatwo można przechwycić takiego nieskojarzonego klienta.

No automatic alt text available.

6. Drugim scenariuszem, jaki wypróbujesz w tym ćwiczeniu, jest utworzenie fałszywego pkt. dostępowego sieci Wireless Lab w obecności prawdziwego autoryzowanego pkt. dostępowego. W tym celu włącz punkt dostępowy i upewnij się, że sieć Wireless Lab jest dostępna dla klientów. Na potrzeby tego doświadczenia ustawimy pkt. dostępowy do pracy na kanale 3. Pozwól teraz klientowi podłączyć się do pkt. dostępowego.  Aby sprawdzić, czy próba połączenia zakończyła się sukcesem, możesz użyć polecenia airodump-ng, tak jak to zostało zilustrowane na kolejnym rysunku.

Image may contain: text

7. Teraz włącz fałszywy pkt. dostępowy sieci Wireless Lab.

Image may contain: text

8. Zwróć uwagę, że nasz klient jest nadal podłączony do prawdziwego pkt. dostępowego sieci Wireless Lab.

Image may contain: text

9. Aby przeprowadzić atak, podszyj się teraz pod prawdziwy pkt. dostępowy i wyślij do klienta komunikat o anulowaniu uwierzytelnienia, co wymusi rozłączenie klienta.

Image may contain: text

10. Jeśli sygnał przez nasz pkt. dostępowy jest silniejszy niż oryginalnego pkt. dostępowego, klient podczas próby przywrócenia połączenia automatycznie podłączy się do fałszywego pkt. dostępowego.

Image may contain: text

11. Aby zweryfikować połączenie, możesz uruchomić polecenie airodump-ng, a w wynikach jego działania zobaczysz, że atakowany klient jest teraz skojarzony z naszym fałszywym pkt. dostępowym.

Image may contain: text

Przeprowadzanie ataku typu Caffe Latte

1. Najpierw musisz skonfigurować pkt. dostępowy sieci Wireless Lab tak, aby używał protokołu WEP z kluczem ABCDEFABCDEFABCDEF12 (hex).

2. Następnie podłącz naszego klienta do tej sieci i przy użyciu polecenia airodump-ng upewnij się , że próba połączenia zakończyła się sukcesem.

3. Teraz odłącz pkt. dostępowy i upewnij się, że klient nie jest skojarzony z żadnym pkt. dostępowym i sonduje dostępne sieci w poszukiwaniu sieci Wireless Lab(wykorzystuje protokół WEP).

4. Poleceniem airbase-ng uaktywnij fałszywy pkt. dostępowy z identyfikatorem SSID sieci Wireless Lab, używając argumentów wywołania.

airbase-ng -c 3 -a <adres_mac> -e "Wireless Lab" -L -W 1 wlan1mon

5. Natychmiast po podłączeniu się klienta do pkt. dostępowego polecenie airbase-ng rozpoczyna atak typu Caffe Latte.

6. Teraz wykonaj polecenie airodump-ng i rozpocznij zbieranie pakietów z fałszywego pkt. dostępowego, tak jak robiłeś wcześniej, w ćwiczeniu omawiającym metody łamania klucza WEP.

airodump-ng wlan1mon --bssid <adres_mac> -w keystream

7. Uruchom również polecenie aircrack-ng, podobnie jak robiłeś wcześniej, aby rozpocząć proces łamania klucza WEP. Aby to zrobić, w oknie terminala wpisz polecenie aircrack-ng nazwa_pliku, gdzie nazwa_pliku to nazwa pliku utworzonego poleceniem airodump-ng.

Anulowanie uwierzytelnienia klienta

1. Zanim rozpoczniesz ćwiczenie, musisz ponownie włączyć pkt. dostępowy sieci Wireless Lab, który po poprzednim ćwiczeniu powinien być skonfigurowany do korzystania z protokołu WEP. Pozostaw taką konfigurację, aby udowodnić, że atak na połączenie między klientem a pkt. dostępowym jest możliwy nawet w sytuacji, kiedy takie połączenie jest szyfrowane. Po włączeniu pkt. dostępowego otwórz okno terminala i przy użyciu polecenie airodump-ng sprawdź, czy pkt. dostępowy działa poprawnie.

2. Podłącz teraz klienta do pkt. dostępowego i sprawdź połączenie przy użyciu polecenia airodump-ng.

3. Uruchom polecenie aireplay-ng, za pomocą którego przeprowadzisz atak na połączenie między klientem a pkt. dostępowym.

4. Klient zostaje odłączony od pkt. dostępowego i próbuje ponownie nawiązać połączenie, co można zweryfikować przy użyciu programu Wireshark, tak jak to robiłeś poprzednio.

wlan.addr == <adres_mac>

5. Jak widać, nawet w przypadku szyfrowania WEP jest możliwe przeprowadzenie ataku polegającego na anulowaniu uwierzytelnienia klienta i odłączeniu go od pkt. dostępowego. Co ciekawe, dokładnie w taki sam sposób możesz przeprowadzić ten atak na sieć wykorzystującą szyfrowanie WPA/WPA2. Aby się o tym przekonać zmień teraz konfigurację pkt. dostępowego tak, aby korzystał z szyfrowania WPA, i sprawdź, czy uda Ci Się pomyślnie przeprowadzić atak.

No automatic alt text available.

6. Podłącz klienta do pkt. dostępowego i upewnij się , że połączenie działa poprawnie.

No automatic alt text available.

7. Następnie uruchom polecenie aireplay-ng, za pomocą którego ponownie przeprowadzisz atak na połączenie między klientem a pkt. dostępowym.

Image may contain: text

Łamanie klucza WEP poprzez atak typu Hirte

1. Używając polecenia airbase-ng, utwórz pkt. dostępowy wykorzystujący protokół WEP, dokładnie tak, jak to zrobiliśmy podczas omawiania ataku typu Caffe Latte. Jedyna zmiana polega na tym, że zamiast opcji -L należy użyć opcji -N, która powoduje uruchomienie ataku typu Hirte.

Image may contain: text

2. Otwórz osobne okno terminala i uruchom w nim polecenie airodump-ng, którego zadaniem będzie przechwytywanie pakietów sieci Wireless Lab pkt. dostępowego (Honeypot).

Image may contain: text

3. Polecenie airodump-ng rozpocznie monitorowanie ruchu sieciowego i zapisywanie przechwytywanych pakietów w pliku Hirte-01.cap

Image may contain: text

4. Kiedy klient podłączy się do podstawionego pkt. dostępowego, polecenie airbase-ng automatycznie rozpocznie przeprowadzanie ataku typu Hirte.

Image may contain: text

5. Teraz uruchom polecenie aircrack-ng, tak jak podczas ataku typu Caffe Latte, które po przechwyceniu i przetworzeniu odpowiedniej liczby pakietów złamie klucz szyfrowania WEP.

Łamanie klucza WPA bez obecności pkt. dostępowego

1. Najpierw utwórz podstawiony pkt. dostępowy (Honeypot) sieci Wireless Lab, wykorzystujący szyfrowanie WPA PSK. Opcja -z 2 powoduje utworzenie pkt. dostępowego WPA PSK korzystającego z protokołu TKIP.

Image may contain: text

2. Następnie uruchom w nowym oknie terminala polecenie airodump-ng, którego zadaniem będzie przechwytywanie pakietów przesyłanych w sieci.

               airodump-ng -c 3 --bssid <adres_mac> --write AP-now wlan1mon

Image may contain: text

3. Teraz, kiedy klient poszukujący połączenia podłączy się, do pkt. dostępowego, rozpocznie się proces czteroetapowej negocjacji uwierzytelnienia, który jednak zostanie przerwany po wysłaniu drugiego komunikatu negocjacji, tak jak to opisywaliśmy nieco wcześniej - jednak na tym etapie udało nam się już przechwycić wszystkie pakiety niezbędne do przeprowadzenia ataku.

4. Teraz uruchom polecenie aircrack-ng, używając do przeprowadzenia ataku tego samego pliku słownika, co poprzednio. Po pewnym czasie hasło PSK zostanie złamane (o ile znajdowało się w użytym słowniku).

Podsumowanie

W tej lekcji dowiedziałeś się, że klienty bezprzewodowe są bardzo podatne na ataki takie jak Honeypot oraz Misassociation (wymuszanie podstawionego skojarzenia), ataki typu Caffe Latte (pozwalające na pozyskanie klucza sieci bezpośrednio od klienta), ataki typu anulowanie uwierzytelnienia oraz anulowanie skojarzenia (odmowa usługi, atak DoS), ataki typu Hirte (alternatywny sposób pozyskania klucza WEP bezpośrednio od klienta poszukującego połączenia) i wreszcie ataki pozwalające na złamanie hasła WPA PSK bez obecności punktu dostępowego.

 

 

WolfMan12333






# **Szyfrowanie WPS i sondowanie sieci ("uroczyście przysięgam że knuję coś niedobrego") cz. 7**

WPS ma wiele luk,  między innymi luka odkryta w 2011 roku umożliwiająca przeprowadzenie skutecznych ataków brute-force na sieci bezprzewodowe wykorzystujące to uwierzytelnienie.  Jest możliwość fałszowania ruchu sieciowego niezbędnego do wynegocjowania uwierzytelnienia, a kod PIN wykorzystywany w algorytmie WPS składa się jedynie z ośmiu cyfr z zakresu od 0 do 9, co daje jedynie 100 000 000 możliwych kombinacji. Dla porównania, ośmioznakowe hasło wykorzystujące małe i wielkie litery oraz cyfry daje tylko 218 340 105 584 896 możliwych kombinacji. Oprócz tego, wyszło że algorytm WPS posiada również takie słabe strony jak:

    W ośmioznakowym kodzie PIN algorytm WPS ostatni znak to suma kontrolna pierwszych siedmiu cyfr, co powoduje, że jest łatwy do wyliczenia i tym samym redukuje liczbę możliwych kodów PIN do maksymalnie 10 000 000 kombinacji.
    Dodatkowo, pierwsze cztery, a następnie kolejne trzy cyfry kodu PIN weryfikowane są osobno, co w efekcie powoduje dalsze zredukowanie liczby możliwych kodów PIN do 104 + 103 kombinacji, czyli inaczej mówiąc, do 11 000 kombinacji.

 

Dzięki taki rozwiązaniom wprowadzonym w mechanizmie uwierzytelniania liczba możliwych kodów PIN została efektywnie zredukowana ze 100 000 000 do zaledwie 11 000, co odpowiada około sześciogodzinnej różnicy czasu podczas przeprowadzania ataku typu brute-force. W praktyce wprowadzenie takich rozwiązań spowodowało, że przeprowadzenie skutecznych ataków na sieci wykorzystujące szyfrowanie WPS stało się wykonalne.

Atakowanie sieci z szyfrowaniem WPS

1. Najpierw musimy utworzyć w naszym laboratorium odpowiedni pkt. dostępowy sieci z szyfrowaniem WPS. W naszym przykładowym routerze TP-Link mechanizm WPS jest włączony domyślnie, co jest trochę niepokojące, ale jednocześnie bardzo wygodne. Aby się jednak upewnić zalogujemy się do naszego routera i przejdziemy do opcji WPS. Ustawienia szyfrowania WPS zostały przedstawione na pierwszym rysunku na kolejnej stronie.

2. Skoro już wiemy, że WPS jest skonfigurowany poprawnie, możemy przystąpić do konfigurowania naszego środowiska testowego. DO przeprowadzenia ataku będziemy używać narzędzia o nazwie Wash, które do poprawnego działania potrzebuje interfejsu sieciowego pracującego w trybie monitora. Aby utworzyć taki interfejs, powinieneś z poziomu okna terminala wykonać polecenie przedstawione poniżej:

airmon-ng start wlan1

3. Nasz interfejs sieciowy pracujący w trybie monitora nosi nazwę wlan1mon, zatem możemy teraz uruchomić program Wash. Aby to zrobić, powinieneś w oknie terminala wykonać następujące

polecenie:

wash --ignore-fcs -i wlan1mon

Dodanie opcji --ignore-fcs jest niezbędne ze względu na problemy z oczekiwanym formatem żądań, jakie powoduje polecenie wash.

4. Program Wash wyświetli na ekranie listę wszystkich znajdujących się w zasięgu urządzeń obsługujących szyfrowanie WPS, wraz z informacjami o wersji oraz o tym, czy WPS jest aktywny i odblokowany.

5. W wynikach działania programu widać, że nasza sieć Wireless Lab obsługuje połączenia WPS w wersji 1 i że nie są one zablokowane. Zanotujmy teraz adres MAC, który będzie na potrzebny do pracy z kolejnym narzędziem, programem Reaver.

6. Program Reaver pozwala na łamanie kodu PIN szyfrowania WPS dla pkt. dostępowego o danym adresie MAC za pomocą metody brute-force.

reaver -i wlan1mon -b <mac> -vv

7. Po uruchomieniu program sprawdza wszystkie możliwe kombinacje kodu PIN szyfrowania WPS i dla każdego z nich dokonuje próby uwierzytelnienia. Kiedy taka próba zakończy się powodzeniem, program wyświetla na ekranie odnaleziony kod PIN oraz hasło, tak jak to zostało przedstawione na rysunku poniżej.

8. Znając klucz WPA-PSK, możesz bez problemów podłączyć się do atakowanej sieci. W naszym przypadku pozostawiliśmy domyślne ustawienia klucza WPA-PSK, które odpowiadają PIN-owi WPS. Jeżeli jednak chcesz dokonać uwierzytelnienia za pomocą samego PIN-u WPS, możesz to zrobić, podając kod PIN w wierszu wywołania polecenia reaver, tak jak to zostało przedstawione poniżej:

reaver -i wlan1mon -b <mac> -vv -p <pin>

Pamiętaj, aby zastąpić kod PIN naszego routera odpowiednim kodem Twojego urządzenia.

Gromadzenie danych

1. Przede wszystkim będzie nam potrzebne urządzenie, które łączy się do wielu sieci bezprzewodowych. Zazwyczaj w takiej roli znakomicie sprawdzają się urządzenia takie jak iPhone czy smartfony działające pod kontrolą systemu Android. Komputery stacjonarne zwykle nie będą dobrymi celami, ponieważ nie są przenośne i przez większość czasu znajdują się w jednym miejscu. W nowszych modelach iPhone czy smartfonów z systemem Android sondowanie sieci może być domyślnie wyłączone lub kodowane, więc zanim się poddasz, powinieneś to sprawdzić w dokumentacji danego urządzenia.

2. Kiedy masz już wybrane urządzenie pod ręką, upewnij się, że jest na nim włączona obsługa połączeń Wi-Fi.

3. Teraz utwórz interfejs sieciowy pracujący w trybie monitorowania, tak jak to już robiliśmy wielokrotnie.

4. W kolejnym etapie postępowania użyjemy programu tshark do monitorowania pakietów sondowania. Aby to zrobić, powinieneś wykonać polecenie przedstawione poniżej:

tshark -n -i wlan1mon subtype probereq

5. Wyniki działania tego polecenia mogą być dosyć niezrozumiałe, ponieważ domyślny format wyników działania programu tshark nie był projektowany pod kątem czytelności, ale ilości zamieszczanych w nich danych. Przykładowe wyniki działania zostały przedstawione poniżej:

6. W wynikach działania programu wyraźnie widać pakiety sondowania z adresem MAC oraz nazwą SSID sieci, aczkolwiek w razie potrzeby możesz nieco zmodyfikować format wyświetlanych danych. Aby to zrobić, powinieneś wykonać polecenie przedstawione poniżej:

tshark -n -i wlan1mon subtype probereq -T fields -e separator= -e wlan.sa -e wlan.mgt.ssid

7. Tym razem wyniki działania polecenia tshark są znacznie bardziej czytelne.

8. Skoro mamy już wyniki działania programu tshark wyświetlone w bardzo przejrzystym, czytelnym formacie, możemy utworzyć w języku Python odpowiedni skrypt, który będzie wykonywał takie polecenie i zapisywał jego wyniki działania w pliku na dysku do celów dalszej analizy. Zanim uruchomimy skrypt, musimy się upewnić, że interfejs sieciowy pracujący w trybie monitora jest gotowy do działania oraz że w bieżącym katalogu roboczym został utworzony plik o nazwie results.txt. Kod źródłowy:

import subprocess

import datetime

results = open("results.txt", "a")

while 1:

blah = subprocess.check_output(["tshark -n -i wlan1mon subtype probereq -T fields -e separator= -e wlan.sa -e wlan_mgt.ssid -c 100"], shell=True)

splitblah = blah.split("\n")

for alue in splitblah[:-1]:

splitvalue = value.split("\t")

MAC = str(splitvalue[1])

SSID = str(splitvalue[2])

time = str(datetime.datetime.now())                                                                      

I krótki opis kodu:

    Instrukcje  import subprocess oraz import datetime - zaimportowanie obu bibliotek. Biblioteka subprocess  umożliwia monitorowanie interfejsów sieciowych z poziomu wiersza poleceń konsoli systemu Linux, natomiast w bibliotece datetime znajdują się funkcje pozwalające na pobieranie dokładnych wartości czasu i daty.
    Instrukcja while 1 - powoduje, że program działa w niekończącej się pętli (dopóki nie zostanie zatrzymany przez użytkownika)
    Instrukcje results = open("results.txt", "a") - wykonanie tej instrukcji programu powoduje otwarcie pliku results.txt z prawami dołączania do niego nowych danych i przypisanie pliku do zmiennej results. Prawo dołączania danych do pliku powoduje, że skrypt może tylko dodawać nową zawartość do pliku, dzięki czemu jego dotychczasowa zawartość nie zostanie nadpisana.
    Instrukcja blah = subprocess.check-output(["tshark -n -i wlan1mon subtype probereq -T fields -e separator= -e wlan.sa -e wlan_mgt.ssid -c 100"], i wykonuje w niej testowane przez nas wcześniej polecenie tshark. Jedyną różnicą jest tym razem dodatkowa opcja -c 100, która powoduje ograniczenie działania programu do 100 zapytań. Dzięki takiemu rozwiązaniu po przechwyceniu 100 zapytań program sam zakończy działanie i będziemy mogli automatycznie przejść do analizy wyników działania bez konieczności ręcznego zatrzymywania programu. Ponieważ nasz skrypt działa w nieskończonej pętli, po zapisaniu wyników polecenia tshark działania skryptu zostanie wznowione.
    Wykonanie całej instrukcji przedstawionej powyżej spowoduje pobranie wyników działania polecenia tshark i przypisanie ich do zmiennej o nazwie blah.
    Instrukcja splitblah = blah.split("\n") - powoduje, że zawartość zmiennej blah zostaje podzielona na wiersze i przypisana do zmienne o nazwie splitblah
    Instrukcja for value in splitblah[:-1] - to pętla, która wykonuje instrukcje przedstawione poniżej dla każdego wiersza zawartości zmiennej splitblah, z pominięciem pierwszego, zawierającego nagłówki.
    Instrukcja splitvalue = value.split("\t") - powoduje podzielnie kolejnych wierszy na mniejsze fragmenty; jako separator poszczególnych pól używany jest znak tabulatora.

Następne trzy wiersze kodu pobierają kolejne pola wiersza wyników i przypisują je do -odpowiednich zmiennych:

MAC = str(splitvalue[1])

SSID = str(splitvalue[2])

time = str(datetime.datetime.now())

    Instrukcja results.write(MAC + " " + SSID + " " + time "\r\n")  - łączy poszczególne pola w jeden wiersz, oddzielając je od siebie znakami spacji, dopisuje na końcu wiersza sekwencję znaków reprezentujących powrót karetki i utworzenie nowego wiersza, a następnie zapisuje całość do pliku na dysku.

Wynikiem działania skryptu będzie plik tekstowy zawierający czytelnie sformatowane wyniki działania polecenia tshark.

 

Podsumowanie

Nauczyliśmy przeprowadzać ataki na sieci wykorzystujące szyfrowanie WPS. Pokazaliśmy też jak za pomocą języka Python możesz integrować różne narzędzia przeznaczone do testowania i monitorowania sieci bezprzewodowych. To była ostatnia już lekcja mam nadzieję że sie podobało i proszę lajkujcie stronę, dawajcie komentarze( bez hate'ów) i dzielcie się tą stroną z kolegami, przyjaciółmi itd. wszystkimi co interesują się testami penetracyjnymi. Teraz będę miał miesiąc przerwy bo przez te tutoriale nie mam czasu na inne rzeczy ale cierpliwości reszta strony zacznie się z pustych robić pełna.

 

P.S "Koniec psot"

WolfMan12333 






# **Ataki na sieci WLAN z szyfrowaniem WPA-Enterprise i serwerami Radius ("uroczyście przysięgam że knuję coś niedobrego") cz.8**

Konfiguracja serwera FreeRadius WPE

1. Uruchom przeglądarkę internetową i przejdź na stronę https://github.com/brad-anton/freeradius-wpe, gdzie znajdziesz opis projektu i wiele innych informacji. Pakiet instalacyjny możesz również pobrać bezpośrednio pod adresem https://github.com/brad-anton/freeradius-wpe/raw/master/freeradius-server-wpe_2.1.12-1_i386.deb.

2. Po zakończeniu pobierania powinieneś zainstalować pobrany pakiet. Aby to zrobić, z poziomu okna terminala wykonaj polecenie dpkg -i freeradius-server-wpe_2.1.12-1_i386.deb, a następnie polecenie ldconfig.

Konfigurowanie pkt. dostępowego wykorzystującego serwer FreeRadius WPE

1. Podłącz jeden z portów LAN pkt. dostępowego do portu Ethernet komputera, na którym działa system Kali Linux. W naszym przypadku będzie to interfejs eth0. Uaktywnij interfejs i przy użyciu DHCP przypisz mu odpowiedni adres IP, tak jak przedstawiono na rysunku poniżej.

2. Zaloguj się do terminala konfiguracyjnego pkt. dostępowego i ustaw go do pracy w trybie WPA/WPA2-Enterprise. Opcję Version ustaw na WPA2, a algorytm szyfrowania (opcja Encryption) na AES. Następnie w polu Radius Server IP wpisz adres IP Twojego systemu Kali Linux. Hasłem dostępu do serwera Radius (opcja Radius Password) będzie w naszym przypadku słowo test.

3. Teraz otwórz nowe okno terminala i przejdź do katalogu /usr/local/etc/raddb, w którym znajdują się wszystkie pliki konfiguracyjne serwera FreeRadius-WPE.

4. Otwórz plik eap.conf i poszukaj opcji default_eap_type. Domyślnie opcja ta jest ustawiona na wartość md5, zatem powinieneś zmienić ją na peap i zapisać plik.

5. Otwórz plik clients.conf. W tym pliku można zdefiniować listę klientów, które są uprawnione do połączenia z serwerem Radius. Zwróć uwagę, że hasło klientów (ang. secret) dla podsieci 192.168.0.0/16 jest domyślnie ustawione na test. Dokładnie takiego hasła użyliśmy w pkt. 2.

6. Teraz jesteś już gotowy do uruchomienia serwera Radius. Aby to zrobić, powinieneś z poziomu okna terminala wykonać polecenie radiusd -s -X.

7. Po uruchomieniu tego polecenia na ekranie będzie pojawiała się duża ilość informacji diagnostycznych, ale po chwili serwer rozpocznie działanie i nasłuchiwanie w oczekiwaniu na napływające żądania. Świetnie! Konfiguracja jest już gotowa do użycia w kolejnych doświadczeniach, o których powiemy za chwilę.

Ataki na protokół PEAP

Protokół PEAP (ang. Protected Extensible Authentication Protocol) jest najczęściej używaną wersją protokołu EAP. Protokół PEAP to mechanizm uwierzytelniania domyślnie zaimplementowany i wykorzystywany w systemie Windows.

Protokół PEAP występuje w dwóch wersjach:

    PEAPv0 z uwierzytelnianiem EAP-MSCHAPv2 (ang. Extensible Authentication Protocol - Microsoft Challenge Handshake Authentication Protocol) - jest używany najczęściej, ponieważ system Windows posiada wbudowaną obsługę tego protokołu.
    PEAPv1 z uwierzytelnianiem EAP-GTC (ang. Extensible Authentication Protocol - Generic Token Card).

 

Protokół PEAP do uwierzytelniania serwera wykorzystuje certyfikat pobierany z magazynu certyfikatów serwera Radius. Niemal wszystkie ataki na protokół PEAP wykorzystują błędy w konfiguracji uwierzytelniania certyfikatów.

 

Łamanie zabezpieczeń protokołu PEAP

1. Zanim rozpoczniesz, musisz jeszcze raz upewnić się, że protokół PEAP jest włączony. W tym celu zajrzyj do pliku eap.conf.

2. Uruchom serwer Radius, wpisując w oknie terminala polecenie radiusd -s -X.

 

3. Rozpocznij monitorowanie pliku dziennika utworzonego przez serwer FreeRadius WPE, wpisując w oknie terminala polecenie przestawione przedstawione na rysunku zamieszczonym poniżej.

4. System Windows ma wbudowaną obsługę protokołu PEAP. Upewnij się, że weryfikacja certyfikatów została wyłączona. 

5. Naciśnij przycisk Configure (konfiguruj), znajdujący się po prawej stronie listy rozwijanej Select Authentication Method (wybierz metodę uwierzytelniania), i poinformuj system Windows, aby automatycznie nie używał Twoich poświadczeń logowania (nazwy konta użytkownika i hasła dostępu). 

6. Przejdź do okna Advanced settings (ustawienia zaawansowane) i w sekcji Specify authentication mode (określ tryb uwierzytelnianie użytkownika), tak jak to zostało przedstawione poniżej. 

7. Kiedy klient Windows podłączy się do pkt. dostępowego, na ekranie pojawi się okno dialogowe z żądaniem podania nazwy użytkownika i hasła. Jako nazwę użytkownika wpisz Monster, a jako hasło abcdefghi: 

8. Natychmiast po podaniu nazwy użytkownika i hasła możesz zobaczyć, że w pliku dziennika serwera Radius pojawiły się ciąg wezwania i odpowiedzi na wezwanie, wygenerowane podczas uwierzytelniania MSCHAP v2: 

9. Teraz możesz użyć polecenia asleap do przeprowadzenia ataku słownikowego na hasło uwierzytelniania. Jeżeli użyty plik słownika zawiera hasło abcdefghi, to będziesz w stanie je odszukać i złamać!

np: asleap -C fe:94:f3:d9:9b:13:54:b9 -R db:68:44:c6:7b:6d:f8:05:b2:1c:86:2f:0a:18:3b:d0:13:e0:21:00:f1:69:17:fc -W list

Dobre praktyki zabezpieczania korporacyjnych sieci bezprzewodowych

Do tej pory omówiliśmy wiele różnych ataków na protokoły WPA/WPA2, zarówno w wersji PSK, jak i Enterprise. Dzięki naszym doświadczeniom możemy zarekomendować następujące rozwiązania:

    W małych i średnich przedsiębiorstwach i organizacjach powinieneś używać protokołu WPA2 PSK z silnym hasłem. Do dyspozycji masz aż 63 znaki  zrób z nich dobry użytek.
    W przypadku dużych firm i korporacji rekomendowane będzie zastosowanie protokołu WPA-Enterprise z uwierzytelnianiem EAP-TLS. Takie rozwiązanie wykorzystuje do uwierzytelniania certyfikaty po stronie zarówno serwera, jak i klienta i obecnie uchodzi za praktycznie niemożliwe do złamania.
    Jeżeli z takiego czy innego powodu jesteś zmuszony do użycia protokołu WPA2-Enterprise z uwierzytelnianiem PEAP lub EAP-TTLS, powinieneś upewnić się, że weryfikacja certyfikatów jest włączona, korzystasz z odpowiednich, zaufanych urzędów certyfikacji, używasz wyłącznie autoryzowanych serwerów Radius oraz że wszystkie pozostałe opcje, pozwalające użytkownikowi na zaakceptowanie nowego  serwera Radius, innych certyfikatów czy urzędów certyfikacji, są wyłączone.

Podsumowanie

Przerobiliśmy konfigurację serwera FreeRadius i wykonywaliśmy atak na protokół WPA-Enterprise z uwierzytelnieniem PEAP lub EAP-TTLS.

 

WolfMan12333






# **Zaawansowane ataki na sieci WLAN("uroczyście przysięgam że knuję coś niedobrego") cz.9**

Atak typu Man-in-the-Middle

1. Aby przygotować środowisko do przeprowadzenia ataku Man-in-the-Middle, musisz na komputerze, którego używasz do przeprowadzania ataków, utworzyć programowy punkt dostępowy sieci o nazwie mitm. W tym celu powinieneś otworzyć okno terminala i wykonać polecenie przedstawione poniżej:

airbase-ng --essid mitm -c 11 wlan1mon

Wyniki działania tego polecenia widać poniżej:

2. Należy zauważyć, że polecenie airbase-ng po uruchomieniu tworzy interfejs at0 (interfejs TAP), który powinieneś traktować jako "kablową" stronę interfejsu programowego punktu dostępowego mitm.

3. Teraz na komputerze, którego używasz do przeprowadzenia ataku, musisz utworzyć most sieciowy, składający się z interfejsu kablowego (eth0) oraz interfejsu bezprzewodowego (at0). Aby to zrobić, powinieneś kolejno wykonać następujące polecenia:

brctl addbr mitm-bridge

brctl addif mitm-bridge eth0

brctl addif mitm-bridge at0

ifconfig eth0 0.0.0.0 up

ifconfig at0 0.0.0.0 up

4. Do mostu sieciowego można przypisać adres IP i sprawdzić, czy połączenie z domyślną bramą sieciową działa prawidłowo. Warto zauważyć, że dokładnie to samo można zrobić przy użyciu DHCP. Aby przypisać adres IP do mostu sieciowego, w oknie terminala wpisz polecenie przedstawione poniżej:

ifconfig mitm-bridge 192.168.0.199 up

Następnie za pomocą polecenia ping sprawdź połączenie z bramą domyślną 192.168.0.1, dzięki czemu możemy się upewnić, że mamy połączenie z resztą sieci.

5. Kolejnym krokiem jest włączenie w jądrze systemu opcji przekazywania pakietów IP (ang. IP Forwarding), dzięki której możliwe będzie routowanie i przekazywanie pakietów IP między sieciami. Aby to zrobić, wykonaj polecenie przedstawione poniżej:

echo > 1 /proc/sys/net/ipv4/ip_forward

6. Teraz możesz podłączyć klienta bezprzewodowego do pkt. dostępowego o nazwie mitm. Po uzyskaniu połączenia klient za pośrednictwem DHCP automatycznie otrzyma adres IP (serwer działa po kablowej stronie bramy sieciowej). W naszym przypadku klient otrzymał adres 192.168.0.197. Aby sprawdzić funkcjonowanie połączenia z bramą sieciową, możesz teraz użyć polecenia ping 192.168.0.1, tak jak pokazano na kolejnym rysunku. 

7. Jak widać poniżej, host 192.168.0.1 odpowiada na ping, zatem połączenie z bramą sieciową działa poprawnie.

8. Po sprawdzeniu połączenia z bramą sieciową musimy sprawdzić, czy klient jest podłączony do pkt. dostępowego. Aby to zrobić, powinieneś zajrzeć do okna terminala, w którym działa polecenie airbase-ng

9. Warto tutaj zauważyć, że ponieważ cały ruch sieciowy jest przekazywany z interfejsu bezprzewodowego do sieci kablowej, masz pełną kontrolę nad tym ruchem. Możesz się o tym przekonać, uruchamiając program Wireshark i rozpoczynając nasłuch pakietów na interfejs at0.

10. Teraz z poziomu klienta wykonaj polecenie ping 192.168.0.1 i zwróć uwagę, że w oknie programu Wireshark są widoczne wszystkie pakiety przesyłane między klientem a bramą sieciową (włącz filtr pozwalający na wyświetlanie tylko pakietów ICMP), pomimo iż pakiety  te nie są przeznaczone dla Ciebie. To jest właśnie prawdziwa siłą ataku typu Man-in-the-Middle! ( Niestety mnie tutaj nie udało się wstępnie na tyle połączyć w tym miejscu by pokazać wam przechwycone pakiety ICMP, mam nadzieję że was to nie zniechęci do próbowania ).

Podsłuchiwanie ruchu w sieci bezprzewodowej

1. Odtwórz całą konfigurację wykorzystywaną w  poprzednim ćwiczeniu. Uruchom program Wireshark - obserwowanie ruchu sieciowego jeszcze przed uruchomieniem mostu mitm-bridge może być całkiem interesującym ćwiczeniem. Wireshark posłuży nam później do obserwowania całego ruchu przechodzącego przez most sieciowy.

2. Rozpocznij nasłuchiwanie ruchu na interfejsie at0, dzięki czemu będziesz mógł monitorować wszystkie pakiety wysyłane i odbierane przez klienta bezprzewodowego.

3. Przejdź na klienta, uruchom przeglądarkę sieciową i wejdź na dowolną stronę internetową. W naszym przypadku pkt. dostępowy jest podłączony do sieci LAN, stąd możemy otworzyć jego terminal konfiguracyjny, wpisujący w pasku adresu przeglądarki adres https://192.168.0.1

4. Aby zalogować się do pkt. dostępowego, podaj nazwę usera i hasło.

5. W oknie programu Wireshark powinieneś już zaobserwować dużą liczbę pakietów przesyłanych w sieci bezprzewodowej.

6. Ustaw filtr tak, aby Wireshark wyświetlał wyłącznie pakiety HTTP.

7. Jak widać, z łatwością możesz zlokalizować żądania HTTP POST, które zostały użyte do przesłania hasła do terminala konfiguracyjnego pkt. dostępowego.

8. Poniżej przedstawiono zawartość pakietu wyróżnionego na poprzednim rysunku.

9. Rozwinięcie zawartości nagłówka HTTP pozwala zauważyć, że samo hasło, które zostało wprowadzone podczas logowania się do pkt. dostępowego, nie jest przesyłane - zamiast niego przesyłana jest wartość funkcji skrótu tego hasła (ang. hash). Jeżeli przyjrzysz się zawartości pakietu oznaczonego na poprzednim rysunku numerem [do wpisania], zauważysz że żądanie zostało przesłane za pomocą skryptu /md5.js, co pozwala podejrzewać, że funkcja skrótu hasła wykorzystuje algorytm md5. Warto tutaj zauważyć, że jeżeli algorytm tworzenia funkcji skrótu nie używa soli kryptograficznej (ang. cryptographic salt), zwanej inaczej ciągiem zaburzającym, to taka technika może być podatna na atak oparty na powtarzaniu pakietów. Odnalezienie niezbędnych szczegółów możesz potraktować jako zadanie samodzielne, gdyż nie jest to bezpośrednio związane z bezp. sieci bezprzewodowych i szczegółowe omawianie tego zagadnienia wykracza daleko poza ten kurs.

Przechwytywanie sesji w sieciach bezprzewodowych

1. Przygotuj laboratorium w takiej konfiguracji, jakiej używaliśmy w poprzednich ćwiczeniach do ataków Man-in-the-Middle. Na komputerze ofiary uruchom przeglądarkę sieciową i przejdź na stronę https://www.google.com, monitorując jednocześnie cały generowany w ten sposób ruch przy użyciu programu Wireshark. Okno tego programu powinno wyglądać mniej więcej tak, jak niżej:

2. W programie Wireshark ustaw filtr tak, aby wyświetlane były wyłącznie ramki protokołu DNS. Jak widać na niżej, komputer ofiary wysyła żądania DNS dla adresu https://google.com

3. Aby przechwycić sesje przeglądarki, musisz przesłać do ofiary fałszywe odpowiedzi DNS, które będą pokazywać, że stronie https://google.com odpowiada adres IP 192.168.0.199, będący w rzeczywistości adresem IP napastnika. Do tych niecnych celów należy użyć narzędzia dnsspoof. Aby to zrobić, w oknie terminala musisz wpisać polecenie przedstawione poniżej:

dnsspoof -i mitm-bridge

Wyniki działania tego polecenia zostały przedstawione poniżej:

4. Odśwież okno przeglądarki sieciowej. Od tej chwili, jak to doskonale widać w oknie programu Wireshark, za każdym razem, kiedy ofiara wysyła żądanie DNS dla dowolnego hosta (włącznie z google.com), odpowiedź jest przesyłana przez program Dnsspoof.

5. W oknie przeglądarki na komputerze ofiary widać teraz komunikat o wystąpieniu błędu, informujący o odmowie realizacji połączenia. Dzieje się tak dlatego, że komputer ofiary, próbując połączyć się z serwisem google.com, w rzeczywistości łączy się z komputerem napastnika o adresie 192.168.0.199, z tym że na razie na porcie 80 tego komputera nie została jeszcze uruchomiona żadna usługa.

6. Aby to zmienić, uruchom teraz serwer Apache (dostarczany wraz dystrybucją Kali Linux). Otwórz okno terminala i wykonaj polecenie przedstawione poniżej:

apache2ctl start

Wyniki działania tego polecenia zostały przedstawione poniżej:

7. Jeżeli teraz ponownie odświeżysz okno przeglądarki sieciowej na komputerze ofiary , na ekranie pojawi się domyślna strona serwera Apache. 

Odkrywanie profili zabezpieczeń klientów bezprzewodowych

1. Ćwiczenie rozpocznij od przyjęcia założenia, że klient będący celem ataku był skonfigurowany pod kątem sieci o nazwie Wireless Lab i kiedy nie jest podłączony do żadnego pkt. dostępowego, aktywnie rozsyła pakiety sondujące w poszukiwaniu tej sieci. Aby odkryć konfigurację zabezpieczeń tej sieci, musisz utworzyć kilka pkt. dostępowych o różnych konfiguracjach. Na potrzeby tego ćwiczenia przyjmij, że klient jest przygotowany do pracy w jednej z następujących konfiguracji:

uwierzytelnianie z otwartym dostępem, szyfrowanie WEP, szyfrowanie WPA PSK, szyfrowanie WPA2 PSK. Oznacza to, że trzeba utworzyć cztery pkt. dostępowe. Aby to zrobić, musisz najpierw utworzyć cztery wirtualne interfejsy sieciowe, o nazwach odpowiednio wlan1mon, wlan2mon, wlan3mon, wlan4mon. Dokonasz tego poprzez kilkukrotne wykonanie airmon-ng start wlan1, tak jak pokazano poniżej:

2. Aby wyświetlić na ekranie wszystkie nowo utworzone interfejsy, powinieneś wykonać polecenie ifconfig -a, tak jak to zostało przedstawione poniżej:

( Powinny być to inne interfejsy ale na potrzeby praktycznego podejścia do zagadnienia pokazałem to co udało mi się ostatnio utworzyć )

3. Teraz możesz przystąpić do utworzenia pierwszego pkt. dostępowego, wykorzystującego interfejs wlan1mon i uwierzytelnianie z otwartym dostępem.

4. Na interfejsie wlan1mon utwórz pkt. dostępowy z szyfrowaniem WEP.

5. Interfejsu wlan2mon użyj do utworzenia pkt. dostępowego z szyfrowaniem WPA PSK.

6. Wreszcie ostatni interfejs, wlan3mon, zostanie użyty do utworzenia pkt. dostępowego z szyfrowaniem WPA2 PSK.

7. Aby sprawdzić, czy wszystkie 4 pkt. dostępowe działają poprawnie użyj polecenia airodump-ng do nasłuchiwania na tym samym kanale.

8. Po utworzeniu wszystkich pkt. dostępowych możesz włączyć bezprzewodową kartę sieciową w kliencie. W zależności od tego, z jakiej sieci Wireless Lab klient ostatnio korzystał, automatycznie podłączy się do pkt. dostępowego o takiej konfiguracji zabezpieczeń. W naszym przypadku klient podłączył się do pkt. dostępowego sieci z szyfrowaniem WPA PSK.

 

Podsumowanie

Przerobiliśmy MitM, podsłuchiwaliśmy ruch i przechwytywaliśmy sesję aplikacji(przeglądarki sieciowej) za pomocą ataku opartego o fałszowanie odpowiedzi serwera DNS.

 

 

WolfMan12333