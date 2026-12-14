# Praktikum 13 - Skriptimine Linuxis
Operatsioonisüsteemide kursuse kolmeteistkümnes praktikum. Aega kulus 2 tundi.

Praktikumi käigus tegelesin Linuxis käsureaskriptide loomise ja kontrollimisega ning proovisin,
kuidas Gemini ja lokaalne SLM sellega hakkama saavad.  
Juhend: https://courses.cs.ut.ee/2026/os/fall/Main/Praktikum13

## Tõestus
### Ülesanne 3: Sisendi töötlemine
```bash
#!/bin/sh
echo "Sisesta oma nimi:"
read nimi
echo "Sisesta oma eriala:"
read eriala
echo "Sisesta oma matriklinumber:"
read martiklinumber
echo "Kasutaja nimi on $nimi, ta eriala on $eriala ning martiklinumber $martiklinumber."
```
<img width="673" height="189" alt="image" src="https://github.com/user-attachments/assets/b5bc4a97-e5ad-418d-a4e1-ea6ff02ca28b" />

### Ülesanne 4: Faililaiendite muutmine
```bash
#!/bin/bash

A=".txt"
B=".csv"

for i in *
do
    if [ "${i##*.}" = "txt" ]
    then
        uus=${i/%"$A"/"$B"}
        mv -- "$i" "$uus"
    fi
done
```
<img width="836" height="218" alt="image" src="https://github.com/user-attachments/assets/3ae07d8e-6111-4d91-b8d1-130d3ca870ae" />

### Ülesanne 5: Sobivate protsesside PID ja nime väljastamine
```bash
#!/bin/bash

echo "Sisesta otsitava protsessi nimi:"
read nimi

IFS=$'\n'

for line in $(ps -A | grep -- "$nimi")
do
     p_id=$(echo " "$line | tr -s ' ' | cut -d ' ' -f2)
     p_nimi=$(echo " "$line | tr -s ' ' | cut -d ' ' -f5-)
     echo "PID: $p_id, nimi: $p_nimi"
done
```
<img width="380" height="137" alt="image" src="https://github.com/user-attachments/assets/c1956c34-0c4e-4b89-a7e7-ed452bf0b1bb" />

### Ülesanne 6: Rekursiivne astendamine
```bash
#!/bin/bash
aste () {
  if [ $2 = 0 ]
  then
    echo 1
  else
    echo $(($1 * $(aste "$1" $(($2 - 1)))))
  fi
}

a=$(aste 9 5)
echo "$a"
```
<img width="354" height="80" alt="image" src="https://github.com/user-attachments/assets/132b65fd-4fa3-4b6d-9714-95e979522022" />

### Ülesanne 7: AI eelmise ülesande lahendus
<img width="1919" height="1124" alt="image" src="https://github.com/user-attachments/assets/6fe138fe-0805-4a1e-bf33-5b600dc71e41" />
<img width="1919" height="943" alt="image" src="https://github.com/user-attachments/assets/a200ad25-27dc-48b6-a16f-86abf5659d08" />
<img width="1919" height="931" alt="image" src="https://github.com/user-attachments/assets/c3f6c957-9d4e-4ef9-895a-bc5da804e76e" />
<img width="1919" height="1013" alt="image" src="https://github.com/user-attachments/assets/60abf51e-fe47-406c-9a08-4c2783607fbc" />

### Ülesanne 8: Skripti parandamine
<img width="959" height="1124" alt="image" src="https://github.com/user-attachments/assets/5015427e-1337-4aae-a402-322472e93607" />

### Ülesanne 9: Lokaalse SLM'i lahendus
<img width="1092" height="806" alt="image" src="https://github.com/user-attachments/assets/2d957997-e4cd-4483-be98-43aee8070695" />
<img width="575" height="128" alt="image" src="https://github.com/user-attachments/assets/da84d28e-30d0-4057-a689-55c5c2b23675" />
