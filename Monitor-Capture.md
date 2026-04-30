### 1. Definiowanie Bufora
> monitor capture mycap buffer size <1-100>  - max do 100MB

> monitor capture mycap buffer circular - opcja do nadpisywania przy zapełnieniu bufora

### 2. Definiowanie Punktu Przechwytywania
> monitor capture mycap interface GigabitEthernet0/1 both

### 3. Filtrowanie ruchu
> ip access-list extended MY_FILTER

> permit tcp host 192.168.1.10 any eq 80
>  
> monitor capture mycap access-list MY_FILTER

> lub 

> monitor capture mycap match any 

### 4. Start/Stop pcap

> monitor capture mycap start

> monitor capture mycap stop

### 5. Podgląd i export 

> show monitor capture mycap buffer dump

> monitor capture mycap export location flash:capture.pcap


### 6. Export do servera 
> copy flash:capture.pcap scp://login@adres_ip/


