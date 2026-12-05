# Moja infrastruktura homelabowa

Jak wygląda moja własna infrastruktura sieciowo-serwerowa? Co jest do czego podłączone i jak to wszystko ze sobą współpracuje?

W tym projekcie pokazuję swój homelab od strony fizycznej i konfiguracyjnej. To środowisko, w którym mogę samodzielnie sprawdzać działanie sieci, konfigurować urządzenia, eksperymentować z Linuksem i szukać przyczyn problemów. Nie jest to ukończona infrastruktura. Rozbudowuję ją wraz z kolejnymi pomysłami i doświadczeniami.

## 1. Od szafy RACK do Internetu

Sercem homelabu jest szafa **RACK 19", 9U**. Znajdują się w niej najważniejsze elementy mojej infrastruktury sieciowej i serwerowej.

<p align="center">
  <img src="images/rack-front.jpg" alt="Widok szafy RACK od przodu" width="440">
  <img src="images/rack-perspektywa.jpg" alt="Szafa RACK z boku" width="440">
</p>

W górnej części szafy znajdują się router i switch, niżej umieściłem terminale oraz Raspberry Pi. Na dole jest listwa zasilająca, a na szafie stoi punkt dostępowy Wi-Fi.

![Router ER7206 i switch TL-SG1016DE w szafie RACK](images/rack-router-switch.jpg)

Dostęp do Internetu zapewnia router **Huawei 4G LTE B535-232** z kartą SIM. To on łączy się z siecią operatora. Z jego portu LAN1 poprowadziłem przewód do portu **WAN2 routera TP-Link ER7206**. Dalej ER7206 obsługuje cztery sieci lokalne, a switch TP-Link TL-SG1016DE rozprowadza połączenia do urządzeń końcowych.

<p align="center">
  <img src="images/huawei-lte.jpg" alt="Router Huawei B535-232 zapewniający dostęp do Internetu" width="360">
</p>

## 2. Topologia i podłączone urządzenia

Chciałem, żeby na diagramie dało się prześledzić drogę od połączenia z operatorem aż do konkretnego hosta. Dlatego przygotowuję odwzorowanie topologii w **Cisco Packet Tracerze**. Diagram przedstawia rzeczywiste połączenia, choć symbole urządzeń w programie mogą różnić się od moich modeli.

<!-- Tutaj wstawię diagram z Cisco Packet Tracera: ![Topologia homelabu](images/topologia.png) -->

### Urządzenia w homelabie

| Urządzenie | Rola |
| --- | --- |
| Huawei B535-232 | Dostęp do Internetu przez sieć komórkową |
| TP-Link ER7206 | Router główny: podsieci LAN, routing i DHCP |
| TP-Link TL-SG1016DE | Zarządzalny switch i segmentacja VLAN |
| Mercusys AC12G | Punkt dostępowy Wi-Fi |
| Laptop z Windows 11 | Główna stacja robocza i administracyjna |
| Dell Wyse 5010 (v1 i v2) | Hosty testowe z Linuksem |
| HP T60 Thin Client | Host testowy z Linuksem |
| Raspberry Pi 4B | Serwer do testowania usług i narzędzi sieciowych |

### Połączenia fizyczne

| Port switcha | Połączone urządzenie lub port |
| --- | --- |
| 1 | ER7206 LAN1 |
| 2 | Laptop Windows 11 |
| 4 | Dell Wyse 5010 v1 |
| 6 | Dell Wyse 5010 v2 |
| 7 | ER7206 LAN2 |
| 8 | HP T60 Thin Client |
| 11 | ER7206 LAN3 |
| 12 | Mercusys AC12G |
| 15 | ER7206 LAN4 |
| 16 | Raspberry Pi 4B |

Pozostałe porty nie są wykorzystywane w obecnej topologii i mają przypisany domyślny VLAN 1.

## 3. Adresacja i segmentacja sieci

Podzieliłem infrastrukturę na **cztery podsieci IPv4**, każdą z maską **/28** (255.255.255.240). Taka maska daje 16 adresów w każdym bloku, w tym 14 adresów możliwych do przypisania interfejsom, z których jeden wykorzystuję jako bramę domyślną. Dla mojego niewielkiego homelabu jest to na razie wystarczające, a przy okazji mogę praktycznie ćwiczyć adresację i podział sieci.

| Interfejs ER7206 | Podsieć | Brama domyślna | Zakres adresów pozostałych hostów | VLAN |
| --- | --- | --- | --- | --- |
| LAN1 | 192.168.10.0/28 | 192.168.10.1 | 192.168.10.2–192.168.10.14 | 10 (Biurko) |
| LAN2 | 192.168.10.16/28 | 192.168.10.17 | 192.168.10.18–192.168.10.30 | 20 (Serwery) |
| LAN3 | 192.168.10.32/28 | 192.168.10.33 | 192.168.10.34–192.168.10.46 | 30 (AP) |
| LAN4 | 192.168.10.48/28 | 192.168.10.49 | 192.168.10.50–192.168.10.62 | 40 (CentralRP) |

Każda podsieć ma swój VLAN na switchu. **VLAN rozdziela ruch Ethernet na warstwie łącza danych**, a podsieć IP porządkuje adresację na warstwie internetowej modelu TCP/IP. W tym projekcie trzymam się prostego układu: jeden VLAN, jedna podsieć IP i jedna domena rozgłoszeniowa.

Nie korzystam jeszcze z trunkingu pomiędzy switchem a routerem. Każdy VLAN ma osobny przewód prowadzący do dedykowanego interfejsu LAN w ER7206. To wykorzystuje więcej portów i kabli, ale ułatwia mi śledzenie połączeń oraz diagnostykę.

W przyszłości chcę poeksperymentować z **VLSM**, czyli dobieraniem różnych długości masek do faktycznego zapotrzebowania poszczególnych segmentów. Obecnie wszystkie cztery podsieci mają tę samą maskę /28.

## 4. Konfiguracja urządzeń sieciowych

### Huawei B535-232: połączenie z operatorem

Huawei obsługuje sieć **192.168.8.0/24**, a jego adres LAN to **192.168.8.1**. Interfejs WAN2 routera ER7206 ma po stronie tej sieci adres **192.168.8.124**. Dzięki temu ER7206 może korzystać z łącza internetowego udostępnianego przez Huawei.

<!-- Tutaj mogę dodać zrzut konfiguracji WAN2. -->

### TP-Link ER7206: cztery podsieci i routing

ER7206 pełni rolę routera głównego dla czterech podsieci LAN. Obsługuje też **DHCP**, dzięki czemu urządzenia mogą otrzymywać konfigurację adresową automatycznie.

Router posiada trasy do sieci bezpośrednio podłączonych do jego interfejsów LAN. Kiedy pakiet musi przejść z jednej podsieci do drugiej, ER7206 sprawdza adres docelowy i wybiera właściwy interfejs wyjściowy. W ten sposób możliwy jest routing między moimi segmentami. Sam podział na VLAN-y nie blokuje takiej komunikacji na poziomie routera: do jej ograniczania służą osobne reguły firewalla i ACL.

Poniżej można zobaczyć tablicę routingu. Trasa domyślna `0.0.0.0/0` prowadzi przez WAN2 do routera Huawei (`192.168.8.1`).

![Tablica routingu ER7206, część WAN](images/routing-wan.png)

Pozostałe wpisy pokazują cztery bezpośrednio podłączone podsieci LAN. W ich przypadku pole Next Hop ma wartość `0.0.0.0`, ponieważ router nie potrzebuje kolejnego routera, aby dotrzeć do tych sieci.

![Tablica routingu ER7206, cztery podsieci LAN](images/routing-lan.png)

Na kolejnym zrzucie widać adresy interfejsów, przypisane identyfikatory VLAN i włączony serwer DHCP dla każdej z czterech sieci. Dla LAN1 pula DHCP obejmuje adresy od `192.168.10.2` do `192.168.10.14`, a czas dzierżawy wynosi 120 minut.

![Konfiguracja sieci LAN i DHCP na ER7206](images/router-lan-dhcp.png)

Ustawiłem również rezerwacje DHCP dla **Access Pointa, switcha i Raspberry Pi**. Chcę, żeby te urządzenia zachowywały przewidywalne adresy podczas administracji.

<!-- Tutaj mogę dodać zrzut rezerwacji DHCP. -->

### TP-Link TL-SG1016DE: VLAN-y bez trunkingu

Na switchu skonfigurowałem cztery VLAN-y użytkowe. Ruch pomiędzy switchem a routerem przechodzi przez **osobne połączenia Untagged**. Switch wewnętrznie wie, do którego VLAN-u należy ramka, ale nie musi przesyłać tagu 802.1Q do routera, bo każde połączenie obsługuje tylko jeden VLAN.

| VLAN | Porty Untagged | Port do ER7206 | PVID wszystkich wymienionych portów |
| --- | --- | --- | --- |
| 10 (Biurko) | 1, 2 | 1 → LAN1 | 10 |
| 20 (Serwery) | 4, 6, 7, 8 | 7 → LAN2 | 20 |
| 30 (AP) | 11, 12 | 11 → LAN3 | 30 |
| 40 (CentralRP) | 15, 16 | 15 → LAN4 | 40 |
| 1 (Default) | 3, 5, 9, 10, 13, 14 | Brak | 1 |

Tak wygląda przypisanie portów do VLAN-ów. Kolumna Tagged Ports jest pusta, a wszystkie porty należące do moich segmentów są ustawione jako Untagged.

![Przynależność portów do VLAN-ów na TL-SG1016DE](images/switch-vlan.png)

**PVID** przypisuje przychodzącą, nieotagowaną ramkę do odpowiedniego VLAN-u. Konfiguracja portu wyjściowego określa natomiast, czy ramka opuści switch z tagiem, czy bez niego. W moim przypadku połączenia z routerem są nieotagowane. Porty 1, 7, 11 i 15 mają odpowiednie PVID również dla ramek wracających z routera.

<p align="center">
  <img src="images/switch-pvid.png" alt="Konfiguracja PVID wszystkich szesnastu portów switcha" width="346">
</p>

### Mercusys AC12G: sieć bezprzewodowa

Mercusys pracuje jako **Access Point**. Skonfigurowałem na nim trzy aktywne sieci WLAN. Z punktu dostępowego korzystają na co dzień dwa moje telefony.

| SSID | Pasmo | Kanał |
| --- | --- | --- |
| AP_Netlab2.4 | 2,4 GHz | 13 |
| AP_Netlab5 | 5 GHz | 48 |
| Guest_Netlab | 5 GHz | Nie podano osobno na zrzucie |

Na zrzucie widać również, że przewodowe połączenie AP działa z prędkością 1000 Mb/s w trybie Full Duplex. Hasła Wi-Fi ukryłem przed publikacją.

![Konfiguracja Wi-Fi i sieci gościnnej na Mercusys AC12G](images/wlan.png)

Docelowo sieć gościnna ma zapewniać wyłącznie dostęp do Internetu, bez możliwości otwierania paneli administracyjnych i łączenia się z urządzeniami homelabu. To ważne rozróżnienie: **sama osobna nazwa SSID nie oznacza jeszcze osobnego VLAN-u ani potwierdzonej izolacji**. Obecnie AP jest podłączony do portu 12 w VLAN 30, dlatego skuteczność izolacji Guest Network wymaga osobnego sprawdzenia na urządzeniu klienckim.

## 5. Serwery Linux i środowisko testowe

![Terminale Dell Wyse, HP i Raspberry Pi w szafie RACK](images/rack-serwery.jpg)

### Raspberry Pi 4B

Raspberry Pi z systemem Raspberry Pi OS jest moim serwerem laboratoryjnym. Wykorzystuję go do eksperymentów z usługami i mechanizmami sieciowymi, między innymi **DNS, firewallem UFW i diagnostyką połączeń**. Łączę się z nim z laptopa z Windows 11 przez **SSH**, więc większość pracy mogę wykonywać zdalnie w terminalu.

![Terminal Raspberry Pi i lokalny Windows PowerShell](images/terminal-ssh.png)

Nie przypisuję mu jednej stałej roli usługowej. To maszyna, na której mogę uruchomić usługę, sprawdzić jej działanie, przeanalizować ruch, zmienić konfigurację i wyciągnąć wnioski.

### Dell Wyse 5010 i HP T60

Dwa terminale **Dell Wyse 5010** i **HP T60 Thin Client** działają jako dodatkowe hosty z Linuksem. Dzięki nim mogę testować komunikację między urządzeniami, obserwować działanie sieci i odtwarzać sytuacje, które nie wystąpiłyby w środowisku z jednym komputerem.

W przyszłości planuję objąć te urządzenia monitoringiem w **Zabbixie**. Na razie jest to plan, a nie działające wdrożenie.

## 6. Administracja, diagnostyka i weryfikacja

Sam montaż i konfiguracja urządzeń to dopiero początek. Chcę również rozumieć, jak infrastruktura zachowuje się podczas normalnej pracy i co dzieje się, gdy pojawia się problem.

Z tego powodu ważne są dla mnie: zdalne zarządzanie przez SSH, sprawdzanie adresacji, analiza tras, testowanie połączeń między segmentami i weryfikacja działania DHCP. Raspberry Pi oraz dodatkowe hosty pozwalają mi wykonywać takie testy bez ingerowania w główny laptop.

## 7. Co dalej?

Homelab traktuję jako projekt, który będzie zmieniał się razem z moją wiedzą. Na najbliższy etap mam kilka pomysłów:

1. **Trunking 802.1Q.** Chcę sprawdzić przesyłanie kilku VLAN-ów jednym połączeniem, a potem porównać to z obecnym układem osobnych kabli.
2. **Osobny VLAN dla sieci gościnnej.** Docelowo chciałbym wyraźnie oddzielić gości od prywatnego Wi-Fi, o ile pozwolą na to możliwości punktu dostępowego.
3. **Reguły ACL na ER7206.** Planuję kontrolować, które podsieci mogą inicjować połączenia do innych segmentów, i zweryfikować działanie reguł testami.
4. **Monitoring w Zabbixie.** Chcę obserwować dostępność i parametry hostów Linux oraz urządzeń sieciowych.
5. **VLSM.** Zamierzam sprawdzić, czy różne maski podsieci lepiej odpowiadają rzeczywistej liczbie urządzeń w segmentach.

Tak wygląda panel, w którym będę konfigurował ACL. Na tym etapie lista reguł jest jeszcze pusta, a widoczny formularz jest przykładem otwartej konfiguracji, nie działającą regułą. Docelowe reguły będą zależały od tego, które segmenty mają mieć do siebie dostęp.

![Formularz konfiguracji ACL na ER7206 przed wdrożeniem reguł](images/acl-formularz.png)

W miarę kolejnych konfiguracji i eksperymentów będę uzupełniał dokumentację o wyniki, zdjęcia i własne obserwacje. Zależy mi nie tylko na tym, żeby infrastruktura działała, ale też żebym potrafił wyjaśnić **dlaczego działa właśnie w taki sposób**.
