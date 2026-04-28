### LLDP-MED 
Is an extension of LLDP and is commonly used by devices such as APs, VoIP phones, computers, and others. A very common use of LLDP-MED is to detect VoIP phones and place them on a voice VLAN because this lets you configure an access port with a data VLAN for computers and a voice VLAN for VoIP phones.

The LLDP information is transferred in an LLDPDU (Link Layer Discovery Protocol Data Unit). Inside the LLDPDU is a TLV (type-length-value). The TLV holds most of the information about the device.


### Jak przebiega proces "dogadywania się"?:

Gdy podłączasz urządzenie (np. zaawansowaną kamerę obrotową PTZ) do przełącznika (switcha) PoE, proces zasilania przebiega w dwóch fazach:
1. Faza Sprzętowa (L1): Switch wykrywa obecność urządzenia i klasyfikuje je do jednej z ogólnych grup (klas) mocy (np. Klasa 4 – do 30W). To dzieje się błyskawicznie na poziomie fizycznym.
2. Faza Programowa (L2 - LLDP): Gdy urządzenie już „odpali” i uruchomi swój system operacyjny, zaczyna wysyłać ramki LLDP. Wtedy mówi do switcha: „Hejo, wrzuciłeś mnie do klasy 4 (30W), ale ja tak naprawdę w tej chwili potrzebuję tylko 12.8W. Możesz resztę oddać innym urządzeniom?”.

### POE Types
<img width="416" height="272" alt="obraz" src="https://github.com/user-attachments/assets/3e5f9e42-2757-4de1-8a00-9c8a2081ea58" />

### PoE Classes
In addition to PoE types, there are a few PoE classes. Classes dictate the PoE type they need and how much power could be required. 
Below is a chart of the PoE classes.

<img width="477" height="503" alt="obraz" src="https://github.com/user-attachments/assets/086ee677-8cd5-499c-b44b-32f1f6cc78d3" />


### Rola urządzenia w sieci.

PSE to "dawca" energii (np. switch, injektor).

PD (Powered Device) to "biorca" energii (np. kamera, punkt dostępowy).

