# 1   Používateľská príručka
Používateľská príručka pre diplomový projekt detegovanie významných tvárových charakteristík/doplnkov.

## 1.1   O čom je téma?
Téma sa zoberá detegovanie významných tvárových charakteristík/doplnkov na tvári. Detegovanie týchto charakteristík/doplnkov, môže pomôcť napríklad k lepšej presnosti identifíkácie.
## 1.2   Naimplementované riešenia
Navrhli sme detegovanie týchto charakteristík/doplnkov:
1. Plešina
1. Fúzy
1. Kozia briadka
1. Okuliare
1. Náušnice

#### 1.2.1 Detegovanie plešiny
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/gauss.png" width="500">

#### 1.2.2 Detegovanie fúzov
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/saltpepper.png" width="500">

#### 1.2.3 Detegovanie kozej briadky
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/Brada.png" width="500">

#### 1.2.4 Detegovanie okuliarov
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/okuliare.png" width="500">

#### 1.2.5 Detegovanie náušníc
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/otocenie.png" width="500">


## Prerekvizity
**Tensorflow Object Detection API** <br/>
**Python 3.2**

Návod na inštáláciu [tu](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md).<br/>
## Download
Stiahnuť program môžete [tu](https://github.com/permmo/Detecting-significant-facial-features-or-supplements/archive/master.zip):<br/>alebo si ho môžeme naklonovať z github-u:
```
git clone https://github.com/permmo/Detecting-significant-facial-features-or-supplements.git
```
## Príklady použitia
Program sa spúšta cez príkazoví riadok.
Choďte do prienčinka Scripts v stiahnutom priečinku. 
```
cd "C:\adresar\kde\supython\skripty\Scripts"
```
#### Povinné parametre
```
--filter
```
Zvolte čislo filtra ktorý sa ma aplikovať: <br/>
1. Pridanie brady <br/>
2. Gaussov filter <br/>
3. Salt-pepper filter <br/>
4. Otočenie <br/>
5. Pridanie okuliarov <br/>
6. Prekrytie obrázkov<br/>
___
```
--infile
```
Zadaje cestu k priečinku, s ktorého sa budú čerpať obrázky. <br/>
___
```
--outfile
```
Zadaje cestu k priečinku, do ktorého sa budú zapisovať výsledky.
#### Nepovinné parametre
```
--uhol
```
Voliteľný pri filtry **4**, týmto parametrom zvolíme uhol otočenia, defaultna hodnota je **60** stupňov.
___
```
--gauss
```
Voliteľný pri filtry **2**, týmto parametrom zvolíme použitú maticu pri gaussovom filtry, defaultna hodnota je **99**. Pozor čislo musí byť nepárne.
___
```
--saltpepper
```
Voliteľný pri filtry **3**, týmto parametrom zvolíme hustotu salt-pepper filtra, defaultna hodnota je **5** tzn. 5%. 
___
```
--prekrytie
```
Voliteľný pri filtry **6**, týmto parametrom zvolíme percentuálne prekrytie, defaultna hodnota je **50** tzn. 50%. 

**Help**
```
main.py -h
```
```
main.py -help
```
Príklad výstupu:  
<img src="https://github.com/permmo/Generate-images/blob/master/Images/wiki/priklad.png" width="600">

#### Pridanie brady
```
main.py --filter 1 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
```
#### Pridanie okuliarov
```
main.py --filter 5 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
```
#### Prekrytie obrazka
```
main.py --filter 6 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
        --prekrytie 70
```
#### Gauss filter
```
main.py --filter 2 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
        --gauss 199
```
#### Salt-pepper filter
```
main.py --filter 3 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
        --saltpepper 20
```
#### Otočenie obrazka
```
main.py --filter 4 
        --infile "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vstup" 
        --outfile  "C:\Users\Matus Lukac\Documents\Python\Project\Bakalarka\Vystup" 
        --uhol 120
```




