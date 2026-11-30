# Praktikum 11 - Sissejuhatus võrgutehnoloogiasse
Operatsioonisüsteemide kursuse üheteistkümnes praktikum. Aega kulus 1.5 tundi.

Praktikumi käigus tegelesin virtuaalvõrkude ja mitme võrguliidesega virtuaalmasinate ülesseadmisega.  
Juhend: https://courses.cs.ut.ee/2026/os/fall/Main/Praktikum11

## Tõestus
### Ülesanne 1: Võrguaadresside arvutamine ja konfigureerimine
Martiklinumber: 18

#### Masin `ruuter1`:
```
eth1:
staatiline IP: 192.168.18.1
võrguaadress (network): 192.168.18.0
võrgumask (netmask): 255.255.255.0
leviaadress (broadcast): 192.168.18.255
```
<img width="936" height="750" alt="image" src="https://github.com/user-attachments/assets/5777a266-a353-4a54-936d-96c30cb6262b" />

#### Masin `ruuter2`:
```
eth0:
staatiline IP: 192.168.18.2
võrguaadress (network): 192.168.18.0
võrgumask (netmask): 255.255.255.0
leviaadress (broadcast): 192.168.18.255

eth1:
staatiline IP: 192.168.19.65
võrguaadress (network): 192.168.19.64
võrgumask (netmask): 255.255.255.192
leviaadress (broadcast): 192.168.19.127
```
<img width="822" height="773" alt="image" src="https://github.com/user-attachments/assets/7b4a1da1-1862-464a-af63-118743fedaee" />

#### Masin `klient`:
```
eth0:
staatiline IP: 192.168.19.66
võrguaadress (network): 192.168.19.64
võrgumask (netmask): 255.255.255.192
leviaadress (broadcast): 192.168.19.127
```
<img width="852" height="778" alt="image" src="https://github.com/user-attachments/assets/eb6e8976-1912-4a0b-baa2-53b75e0f7a04" />

### Ülesanne 2: Kohalike ühenduste testimine
<img width="674" height="631" alt="image" src="https://github.com/user-attachments/assets/bf6f1199-a616-465c-8782-e8615cf645c8" />
<img width="823" height="783" alt="image" src="https://github.com/user-attachments/assets/ce9f7d7c-d5a5-4005-8065-67488e1bdce3" />

Neljas test ebaõnnestub, sest ruuter2 masinal pole vaikelüüs seadistatud. Kuna masin ei tea, kuidas Internetti
suunatud pakette edasi saata, siis tagastatakse veateade "Network is unreachable" ilma, et isegi proovitaks.

### Ülesanne 3: NAT-i roll
Enne NAT-i seadistamist jõudsid paketid masinani ruuter1 ning sealt edasi välisvõrku, kuid väline võrk ei osanud vastuseid ruuter1 masinale tagasi saata.
NAT lahendab selle, asendades väljuvate pakettide lähteaadressi ruuter1 enda eth0 omaga ning suunates vastused hiljem õigele masinale tagasi.

### Ülesanne 4: DNS seadistamine ja testimine
<img width="838" height="793" alt="image" src="https://github.com/user-attachments/assets/d078b063-d035-4229-a8bf-4f032b674956" />
