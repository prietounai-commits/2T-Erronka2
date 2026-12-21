# DATU-BASEEN DOKUMENTAZIOA — ERRONKA 2

Bigarren erronka honetan, lehenengo erronkan sortutako datu-basea ordenagailura pasatzea eskatu digute, MySQL/MariaDB (XAMPP) erabiliz. Dokumentazio honetan, datu-basearen egitura, diseinu fisikoa eta egindako kontsultak azalduko ditugu.


---

## AURKIBIDEA

- [DATU BASEA](#datu-basea)
- [DATU-BASEAREN DISEINU FISIKOA ETA INPLEMENTAZIOA](#datu-basearen-diseinu-fisikoa-eta-inplementazioa)
  - [Eredu erlazionaleko taulak](#eredu-erlazionaleko-taulak)
  - [Erabilitako erramintak](#erabilitako-erramintak)
  - [Osotasun arauak (PK eta FK kontatu gabe)](#osotasun-arauak-pk--eta-fk-kontatu-gabe)
  - [Datuak sortzeko erabilitako Prompt-a](#datuak-sortzeko-erabilitako-prompt-a)
  - [PLANA](#plana)
  - [HARPIDETZA](#harpidetza)
  - [ERABILTZAILEA](#erabiltzailea)
  - [PERFIL](#perfil)
  - [SERIEAK](#serieak)
  - [EDUKIAK](#edukiak)
  - [IKUSI](#ikusi)
- [SORTU DITUGUN KONTSULTAK](#sortu-ditugun-kontsultak)
  - [1. Zuen datubaseko seriei buruzko informazioa atera (edukiaren_id, kapituloaren tituloa, kapituloaren xehetasunak, seriearen denboraldia edo tituloa, seriearen izena).](#1-zuen-datubaseko-seriei-buruzko-informazioa-atera-edukiaren_id-kapituloaren-tituloa-kapituloaren-xehetasunak-seriearen-denboraldia-edo-tituloa-seriearen-izena)
  - [2. Erabiltzaile bakoitzak egin dituen ikustaldi kopuru totala.](#2-erabiltzaile-bakoitzak-egin-dituen-ikustaldi-kopuru-totala)
  - [3. Edukien zerrenda, ikustaldien arabera ordenatuta. Gehienetik gutxienera. (soilik bost ikusienak)](#3-edukien-zerrenda-ikustaldien-arabera-ordenatuta-gehienetik-gutxienera-soilik-bost-ikusienak)
  - [4. 0 ikustaldi dituzten eduki guztien zerrenda. Eduki denek ikustaldiak badauzkate, sartu ezazu eduki berri bat](#4-0-ikustaldi-dituzten-eduki-guztien-zerrenda-eduki-denek-ikustaldiak-badauzkate-sartu-ezazu-eduki-berri-bat)
  - [5. Plan bakoitzeko egon diren ikustaldi kopurua.](#5-plan-bakoitzeko-egon-diren-ikustaldi-kopurua)
  - [6. Suskripzioa kadukatuta edo inaktibo daukaten erabiltzaileen zerrenda (halakorik ez balego, sartu beste erabiltzaile bat)](#6-suskripzioa-kadukatuta-edo-inaktibo-daukaten-erabiltzaileen-zerrenda-halakorik-ez-balego-sartu-beste-erabiltzaile-bat)
  - [7. Erabiltzaile bakoitzak suskripziotan gastatu duen diru kopuru totala azken hiru hilabetetan. (ez du bakio MONTH eta horrelako funtzioak erabiltzea)](#7-erabiltzaile-bakoitzak-suskripziotan-gastatu-duen-diru-kopuru-totala-azken-hiru-hilabetetan-ez-du-bakio-month-eta-horrelako-funtzioak-erabiltzea)
  - [8. Erabiltzaile bakoitzak suskripziotan gastatu duen diru kopuru totala, baina 20 € baino gehiago gastatu dutenak soilik.](#8-erabiltzaile-bakoitzak-suskripziotan-gastatu-duen-diru-kopuru-totala-baina-20--baino-gehiago-gastatu-dutenak-soilik)
  - [9. Erabiltzaile bakoitzak suskripziotan gastatu duen diru kopuru totala, baina 20 € baino gehiago gastatu dutenak soilik eta abizena A edo B letraz hasten bada.](#9-erabiltzaile-bakoitzak-suskripziotan-gastatu-duen-diru-kopuru-totala-baina-20--baino-gehiago-gastatu-dutenak-soilik-eta-abizena-a-edo-b-letraz-hasten-bada)
  - [10. Guztira gure plataforman ikusi diren minutu kopurua.](#10-guztira-gure-plataforman-ikusi-diren-minutu-kopurua-horretarako-honek-lagundu-zaitzake-httpswwwdatacampcomesdocmysqlmysql-timestampdiff)
  - [11. Erabiltzaile bakoitzak denera ikusi dituen minutu kopurua](#11-erabiltzaile-bakoitzak-denera-ikusi-dituen-minutu-kopurua)
  - [12. Zenbat minutu egon da telebista gehien ikusi dituen erabiltzailea?](#12-zenbat-minutu-egon-da-telebista-gehien-ikusi-dituen-erabiltzailea)
  - [13. Zenbat minutu egon da telebista gutxien ikusi dituen erabiltzailea?](#13-zenbat-minutu-egon-da-telebista-gutxien-ikusi-dituen-erabiltzailea)
  - [14. Zenbat eduki ezberdin ikusi ditu erabiltzaile bakoitzak?](#14-zenbat-eduki-ezberdin-ikusi-ditu-erabiltzaile-bakoitzak)
  - [15. Kalkulatu ezazu zenbat ikustaldi izan diren guztira eduki motaren arabera (zenbat film ikustaldi, episodio ikustaldi…). Ez baduzu zure datubasearekin dato hori ateratzea, azaldu nola egin ahal izango zitekeen.](#15-kalkulatu-ezazu-zenbat-ikustaldi-izan-diren-guztira-eduki-motaren-arabera-zenbat-film-ikustaldi-episodio-ikustaldi-ez-baduzu-zure-datubasearekin-dato-hori-ateratzea-azaldu-nola-egin-ahal-izango-zitekeen)
  - [16. Sortu itzazu beste 5 kontsulta, gutxienez 3 taula kontsultako eta klasean landutako tresnak erabiliz.](#16-sortu-itzazu-beste-5-kontsulta-gutxienez-3-taula-kontsultako-eta-klasean-landutako-tresnak-erabilizgroup-by-count-order-by-left-join-having-where-like-and-or-as-not-)
    - [16.1 Premium plana duten erabiltzaileak eta haien profilak](#161-premium-plana-duten-erabiltzaileak-eta-haien-profilak)
    - [16.2 Serie bakoitzeko bistaratzeak guztiak](#162-serie-bakoitzeko-bistaratzeak-guztiak)
    - [16.3 2020tik aurrera ikusitako filmak](#163-2020tik-aurrera-ikusitako-filmak)
    - [16.4 Dokumentalak ikusi dituzten A hasten diren erabiltzaileak](#164-dokumentalak-ikusi-dituzten-a-hasten-diren-erabiltzaileak)
    - [16.5 2 eduki edo gehiago ikusi dituzten profilak](#165-2-eduki-edo-gehiago-ikusi-dituzten-profilak)
- [TRANSAKZIOAK (HAINBAT TAULETAN BATERA DATUAK SARTZEA)](#transakzioak-hainbat-tauletan-batera-datuak-sartzea)
  - [1. Transakzioa (EDUKIAK + DOKU)](#1-transakzioa-edukiak--doku)
  - [2. Transakzioa (ERABILTZAILEA + PERFIL)](#2-transakzioa-erabiltzailea--perfil)

---

## DATU BASEA:

Hasteko, lehenengo erronkan sortutako datu-basea aurkeztuko dugu. Bertan, erabilitako entitateak, haien atributuak, arteko erlazioak eta kardinalitateak.

![image1](Argazkiak%20DatuBaseak/image1.png)

**Taulen gako nagusiak (PK) eta kanpo-gakoak (FK):**

| Taula | Gako nagusia (PK) | Kanpo-gakoa(k) (FK) |
| --- | --- | --- |
| HARPIDETZA | ID_HARPIDETZA | Bat ere ez |
| PLANA | ID_PLANA | ID_HARPIDETZA |
| ERABILTZAILEA | NAN | ID_PLANA |
| PERFIL | ID_IZENA | NAN |
| IKUSI | ID_IZENA + ID_EDUKIAK | ID_IZENA, ID_EDUKIAK |
| EDUKIAK | ID_EDUKIAK | Bat ere ez |
| PELIKULAK | ID_EDUKIAK | ID_EDUKIAK |
| DOKU | ID_EDUKIAK | ID_EDUKIAK |
| SERIEAK | ID_EDUKIAK | ID_EDUKIAK |
| DENBORALDIAK | ID_DENBORALDIA | ID_EDUKIAK |
| KAPITULUAK | ID_KAPITULUA | ID_DENBORALDIA |

Integritate referentziala bermatzeko, **FOREIGN KEY** gakoak erabili ditugu. Gako horien bidez, taula bateko datuak beste taula bateko erregistroekin lotu ditugu. Adibidez, PERFIL taulako NAN eremua ERABILTZAILEA taulako NAN eremuarekin lotuta dago. Gainera, ON UPDATE CASCADE eta ON DELETE CASCADE/RESTRICT aukerak erabili ditugu lotutako datuak aldatzean edo ezabatzean zer gertatuko den zehazteko.

![image2](Argazkiak%20DatuBaseak/image2.png)

## DATU-BASEAREN DISEINU FISIKOA ETA INPLEMENTAZIOA:

Datu-basea XAMPPeko MySQL/MariaDB zerbitzarian sortu da.

### Eredu erlazionaleko taulak:

11 taula sortu ditugu, E-R diagramako entitateak eta erlazioak adierazteko. Horien artean, **IKUSI** taula eta **EDUKIAK-en azpimotak** daude: **PELIKULAK, DOKU** eta **SERIEAK.**

```sql
    CREATE DATABASE streaming_erronka2

USE streaming_erronka2;

CREATE TABLE PLANA (
    ID_PLANA INT AUTO_INCREMENT PRIMARY KEY,
    Mota VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE HARPIDETZA (
    ID_HARPIDETZA INT AUTO_INCREMENT PRIMARY KEY,
    Hasiera_data DATE NOT NULL,
    Amaiera_data DATE NOT NULL,
    ID_PLANA INT NOT NULL,
    CONSTRAINT fk_harpidetza_plana
        FOREIGN KEY (ID_PLANA) REFERENCES PLANA(ID_PLANA)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT chk_harpidetza_datak
        CHECK (Amaiera_data >= Hasiera_data)
);

CREATE TABLE ERABILTZAILEA (
    NAN VARCHAR(9) PRIMARY KEY,
    Izena VARCHAR(50) NOT NULL,
    Abizena VARCHAR(80) NOT NULL,
    Emaila VARCHAR(100) NOT NULL UNIQUE,
    Pasahitza VARCHAR(255) NOT NULL,
    ID_PLANA INT NOT NULL,
    CONSTRAINT fk_erabiltzailea_plana
        FOREIGN KEY (ID_PLANA) REFERENCES PLANA(ID_PLANA)
        ON UPDATE CASCADE ON DELETE RESTRICT
);

CREATE TABLE PERFIL (
    ID_PERFIL INT AUTO_INCREMENT PRIMARY KEY,
    Mota VARCHAR(30) NOT NULL,
    NAN VARCHAR(9) NOT NULL,
    CONSTRAINT fk_perfil_erabiltzailea
        FOREIGN KEY (NAN) REFERENCES ERABILTZAILEA(NAN)
        ON UPDATE CASCADE ON DELETE CASCADE
);
```

```sql
CREATE TABLE EDUKIAK (
    ID_EDUKIAK INT AUTO_INCREMENT PRIMARY KEY,
    Izenburua VARCHAR(120) NOT NULL,
    Deskribapena TEXT NOT NULL,
    Urtea SMALLINT NOT NULL,
    Adin_sailkapena VARCHAR(15) NOT NULL,
    Mota ENUM('Pelikula', 'Dokua', 'Seriea') NOT NULL,
    CONSTRAINT chk_edukiak_urtea
        CHECK (Urtea >= 1900 AND Urtea <= 2100)
);

CREATE TABLE IKUSI (
    ID_PERFIL INT NOT NULL,
    ID_EDUKIAK INT NOT NULL,
    Bistaratzeko VARCHAR(40) NOT NULL DEFAULT 'Zerrendan',
    PRIMARY KEY (ID_PERFIL, ID_EDUKIAK),
    CONSTRAINT fk_ikusi_perfil
        FOREIGN KEY (ID_PERFIL) REFERENCES PERFIL(ID_PERFIL)
        ON UPDATE CASCADE ON DELETE CASCADE,
    CONSTRAINT fk_ikusi_edukiak
        FOREIGN KEY (ID_EDUKIAK) REFERENCES EDUKIAK(ID_EDUKIAK)
        ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE PELIKULAK (
    ID_EDUKIAK INT PRIMARY KEY,
    Zuzendaria VARCHAR(100) NOT NULL,
    Iraupena_min INT NOT NULL,
    CONSTRAINT chk_pelikulak_iraupena CHECK (Iraupena_min > 0),
    CONSTRAINT fk_pelikulak_edukiak
        FOREIGN KEY (ID_EDUKIAK) REFERENCES EDUKIAK(ID_EDUKIAK)
        ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE DOKU (
    ID_EDUKIAK INT PRIMARY KEY,
    Iraupena_min INT NOT NULL,
    Gaia VARCHAR(80) NOT NULL,
    CONSTRAINT chk_doku_iraupena CHECK (Iraupena_min > 0),
    CONSTRAINT fk_doku_edukiak
        FOREIGN KEY (ID_EDUKIAK) REFERENCES EDUKIAK(ID_EDUKIAK)
        ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE SERIEAK (
    ID_EDUKIAK INT PRIMARY KEY,
    CONSTRAINT fk_serieak_edukiak
        FOREIGN KEY (ID_EDUKIAK) REFERENCES EDUKIAK(ID_EDUKIAK)
        ON UPDATE CASCADE ON DELETE CASCADE
);
```

```sql
CREATE TABLE DENBORALDIAK (
    ID_DENBORALDIA INT AUTO_INCREMENT PRIMARY KEY,
    Zenbakia INT NOT NULL,
    ID_EDUKIAK INT NOT NULL,
    CONSTRAINT chk_denboraldiak_zenbakia CHECK (Zenbakia > 0),
    CONSTRAINT uq_serie_denboraldia UNIQUE (ID_EDUKIAK, Zenbakia),
    CONSTRAINT fk_denboraldiak_serieak
        FOREIGN KEY (ID_EDUKIAK) REFERENCES SERIEAK(ID_EDUKIAK)
        ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE KAPITULOAK (
    ID_KAPITULUAK INT AUTO_INCREMENT PRIMARY KEY,
    Izena VARCHAR(120) NOT NULL,
    ID_DENBORALDIA INT NOT NULL,
    CONSTRAINT fk_kapituloak_denboraldia
        FOREIGN KEY (ID_DENBORALDIA) REFERENCES DENBORALDIAK(ID_DENBORALDIA)
        ON UPDATE CASCADE ON DELETE CASCADE
);
```

![image3](Argazkiak%20DatuBaseak/image3.png)

![image4](Argazkiak%20DatuBaseak/image4.png)

![image5](Argazkiak%20DatuBaseak/image5.png)

![image6](Argazkiak%20DatuBaseak/image6.png)

![image7](Argazkiak%20DatuBaseak/image7.png)

![image8](Argazkiak%20DatuBaseak/image8.png)

![image9](Argazkiak%20DatuBaseak/image9.png)

![image10](Argazkiak%20DatuBaseak/image10.png)

![image11](Argazkiak%20DatuBaseak/image11.png)

![image12](Argazkiak%20DatuBaseak/image12.png)

![image13](Argazkiak%20DatuBaseak/image13.png)

### Erabilitako erramintak:

| TRESNA | ZERTARAKO ERABILI DUGU? |
| --- | --- |
| XAMPP | Tokiko zerbitzaria abiarazteko eta datu-basearekin ordenagailuan lan egiteko. |
| MySQL/MariaDB | streaming_erronka2 datu-basea eta haren taulak sortu eta kudeatzeko. |
| SQL | Datu-basea sortzeko, 11 taulak definitzeko eta haien arteko erlazioak ezartzeko. |
| CREATE DATABASE | streaming_erronka2 izeneko datu-basea sortzeko. |
| USE | Ondorengo aginduak zein datu-basetan exekutatu behar diren hautatzeko. |
| CREATE TABLE | Proiektuko taulak sortzeko, hala nola ERABILTZAILEA, PERFIL, EDUKIAK eta IKUSI. |
| Lehen mailako gakoak (PRIMARY KEY) | Taula bakoitzeko erregistroak modu bakarrean identifikatzeko. |
| Kanpoko gakoak (FOREIGN KEY) | Taulen arteko erlazioak ezartzeko; adibidez, profilak erabiltzaileekin eta edukiekin lotzeko. |
| AUTO_INCREMENT | Identifikatzaile zenbakidunak automatikoki sortzeko, adibidez ID_PLANA eta ID_PERFIL. |
| Murriztapenak<br>(NOT NULL, UNIQUE eta CHECK) | Datuak balioztatzeko: derrigorrezko eremuak ezartzeko, balio bikoiztuak saihesteko eta baldintzak betetzen direla egiaztatzeko. |
| ON UPDATE CASCADE eta ON DELETE CASCADE/RESTRICT | Lotutako erregistroekin zer egin zehazteko datu bat aldatzen edo ezabatzen denean. |
| Datu motak (INT, VARCHAR, DATE, TEXT, ENUM…) | Eremu bakoitzean zer informazio mota gorde daitekeen zehazteko. |

### Osotasun arauak (PK  eta FK kontatu gabe):

Osotasun-arauak; Datu-basean gordetzen den informazioa koherentea, zuzena eta baliozkoa izatea bermatzen duten murrizketak dira (baliogabeko datuak, bikoiztuak edo hutsik egon behar ez duten eremuak sartzea eragozten dute).

PK eta FK murrizketez gain, 8 osotasun-arau ezarri dira datu-basean:

|  | Taula | Murrizketaren izena / mota | Araua eta helburua |
| --- | --- | --- | --- |
| 1 | PLANA | UNIQUE (Mota) | Plan mota bera (Oinarrizkoa, Estandarra, Premium) ezin da bitan erregistratu. |
| 2 | HARPIDETZA | harpidetza_datak (CHECK) | Amaiera_data >= Hasiera_data: amaiera-data ezin da hasiera-data baino lehenagokoa izan. |
| 3 | ERABILTZAILEA | UNIQUE (Emaila) | Erabiltzaile bakoitzak posta elektroniko bakarra izan behar du (ezin da errepikatu). |
| 4 | EDUKIAK | edukiak_urtea (CHECK) | Urtea >= 1900 AND Urtea <= 2100: argitaratze-urtea tarte logiko batean egon behar da. |
| 5 | EDUKIAK | ENUM (Mota) | Mota IN ('Pelikula', 'Dokua', 'Seriea'): soilik onartutako 3 mota horiek sar daitezke. |
| 6 | PELIKULAK | pelikulak_iraupena (CHECK) | Iraupena_min > 0: iraupenak positiboa izan behar du. |
| 7 | DOKU | doku_iraupena (CHECK) | Iraupena_min > 0: dokumentalaren iraupenak positiboa izan behar du. |
| 8 | DENBORALDIAK | denboraldiak_zenbakia (CHECK) + serie_denboraldia (UNIQUE) | Denboraldi zenbakia > 0 izan behar da eta serie berean ezin da denboraldi zenbaki bera errepikatu. |

### Datuak sortzeko erabilitako Prompt-a:

Erronkak eskatzen duen gutxieneko datu-bolumena betetzeko (gutxienez 50 erabiltzaile, 50 eduki eta 50 ikustaldi), Adimen Artifiziala (IA) erabili dugu INSERT aginduak sortzeko, ondoren PowerShell eta XAMPPeko MySQL shell-aren bidez exekutatzeko.

**2.4.1 Erabilitako Prompt-a:**

*“Sortu streaming_erronka2 datu-basea betetzeko SQL INSERT aginduak PowerShell bidez exekutatzeko. Gutxienez 50 erabiltzaile, 50 eduki (pelikulak, dokumentalak eta kapituluak) eta gutxienez 50 ikustaldi sartu behar dira, taulen arteko gako nagusiak eta kanpo-gakoak errespetatuz, E-R diagrama pasatuko dizut”*

**2.4.2 Exekuzioa (PowerShell / MySQL Shell):**

Sortutako SQL aginduak streaming_erronka2 datu-basean txertatu ditugu, taulen arteko dependentzia-ordena eta kanpo-gakoak errespetatuz (PLANA → HARPIDETZA → ERABILTZAILEA → PERFIL → SERIEAK → EDUKIAK → PELIKULAK / DOKU / KAPITULOAK → IKUSI):

**2.4.3 Sartutako datuak:**

| TAULA | ERREGISTRO KOPURUA |
| --- | --- |
| PLANA | 3 |
| HARPIDETZA | 12 |
| ERABILTZAILEA | 50 |
| PERFIL | 60 |
| SERIEAK | 5 |
| EDUKIAK | 50 (20 pelikula, 15 doku, 15 kapitulu) |
| IKUSI | 60 |

![image14](Argazkiak%20DatuBaseak/image14.png)

### PLANA:

![image15](Argazkiak%20DatuBaseak/image15.png)

### HARPIDETZA:

![image16](Argazkiak%20DatuBaseak/image16.png)

### ERABILTZAILEA:

![image17](Argazkiak%20DatuBaseak/image17.png)

![image18](Argazkiak%20DatuBaseak/image18.png)

![image19](Argazkiak%20DatuBaseak/image19.png)

![image20](Argazkiak%20DatuBaseak/image20.png)

### PERFIL

![image21](Argazkiak%20DatuBaseak/image21.png)

![image22](Argazkiak%20DatuBaseak/image22.png)

![image23](Argazkiak%20DatuBaseak/image23.png)

### SERIEAK

![image24](Argazkiak%20DatuBaseak/image24.png)

### EDUKIAK

![image25](Argazkiak%20DatuBaseak/image25.png)

![image26](Argazkiak%20DatuBaseak/image26.png)

### IKUSI

![image27](Argazkiak%20DatuBaseak/image27.png)

![image28](Argazkiak%20DatuBaseak/image28.png)

![image29](Argazkiak%20DatuBaseak/image29.png)

## SORTU DITUGUN KONTSULTAK:

### 1. Zuen datubaseko seriei buruzko informazioa atera (edukiaren_id, kapituloaren tituloa, kapituloaren xehetasunak, seriearen denboraldia edo tituloa, seriearen izena).

*Extract information about the series in your database (content_id, episode title, episode details, series season or title, series name).*

```sql
SELECT e.ID_EDUKIAK, e.Izenburua AS Kapitulo_tituloa, e.Deskribapena AS Kapitulo_xehetasunak, k.Zenb AS Kapitulo_zenbakia, s.Izena AS Serie_izena
FROM EDUKIAK e
INNER JOIN KAPITULOAK k ON e.ID_EDUKIAK = k.ID_EDUKIAK
INNER JOIN SERIEAK s ON k.ID_SERIE = s.ID_SERIE;
```

![image30](Argazkiak%20DatuBaseak/image30.png)

![image31](Argazkiak%20DatuBaseak/image31.png)

### 2. Erabiltzaile bakoitzak egin dituen ikustaldi kopuru totala.

*Total number of views by user.*

```sql
SELECT e.NAN, e.Izena, e.Abizena, COUNT(i.ID_EDUKIAK) AS Ikustaldi_kopurua
FROM ERABILTZAILEA e
LEFT JOIN PERFIL p ON e.NAN = p.NAN
LEFT JOIN IKUSI i ON p.ID_PERFIL = i.ID_PERFIL
GROUP BY e.NAN, e.Izena, e.Abizena;
```

![image32](Argazkiak%20DatuBaseak/image32.png)

![image33](Argazkiak%20DatuBaseak/image33.png)

![image34](Argazkiak%20DatuBaseak/image34.png)

### 3. Edukien zerrenda, ikustaldien arabera ordenatuta. Gehienetik gutxienera. (soilik bost ikusienak)

*List all the content, ordered by views. From highest to lowest. (only the five most viewed)*

```sql
SELECT e.ID_EDUKIAK, e.Izenburua, e.Mota, COUNT(i.ID_PERFIL) AS Ikustaldiak
FROM EDUKIAK e
LEFT JOIN IKUSI i ON e.ID_EDUKIAK = i.ID_EDUKIAK
GROUP BY e.ID_EDUKIAK, e.Izenburua, e.Mota
ORDER BY Ikustaldiak DESC
LIMIT 5;
```

![image35](Argazkiak%20DatuBaseak/image35.png)

![image36](Argazkiak%20DatuBaseak/image36.png)

### 4. 0 ikustaldi dituzten eduki guztien zerrenda. Eduki denek ikustaldiak badauzkate, sartu ezazu eduki berri bat

*List of all contents that have 0 views. If every content has at least one view, insert a new one.*

**eduki berria sartzeko:**

```sql
INSERT INTO EDUKIAK (Izenburua, Deskribapena, Urtea, Adin_sailkapena, Mota)
```

VALUES ('Erronka Berria', 'Ikustaldirik gabeko proba edukia.', 2026, 'TP', 'PELIKULAK');

![image37](Argazkiak%20DatuBaseak/image37.png)

```sql
SELECT e.ID_EDUKIAK, e.Izenburua, e.Mota
FROM EDUKIAK e
LEFT JOIN IKUSI i ON e.ID_EDUKIAK = i.ID_EDUKIAK
WHERE i.ID_EDUKIAK IS NULL;
```

![image38](Argazkiak%20DatuBaseak/image38.png)

![image39](Argazkiak%20DatuBaseak/image39.png)

### 5. Plan bakoitzeko egon diren ikustaldi kopurua.

*Number of views there have been for each plan*

```sql
SELECT p.ID_PLANA, p.Mota AS Plana, COUNT(i.ID_EDUKIAK) AS Ikustaldi_kopurua
FROM PLANA p
LEFT JOIN ERABILTZAILEA e ON p.ID_PLANA = e.ID_PLANA
LEFT JOIN PERFIL pf ON e.NAN = pf.NAN
LEFT JOIN IKUSI i ON pf.ID_PERFIL = i.ID_PERFIL
GROUP BY p.ID_PLANA, p.Mota;
```

![image40](Argazkiak%20DatuBaseak/image40.png)

![image41](Argazkiak%20DatuBaseak/image41.png)

### 6. Suskripzioa kadukatuta edo inaktibo daukaten erabiltzaileen zerrenda (halakorik ez balego, sartu beste erabiltzaile bat)

*List of users whose subscription is expired or inactive (if there are none, insert another user).*

```sql
SELECT e.NAN, e.Izena, e.Abizena, p.Mota AS Plana, h.Hasiera_data, h.Amaiera_data
FROM ERABILTZAILEA e
INNER JOIN PLANA p ON e.ID_PLANA = p.ID_PLANA
INNER JOIN HARPIDETZA h ON p.ID_PLANA = h.ID_PLANA
WHERE h.Amaiera_data < CURDATE();
```

![image42](Argazkiak%20DatuBaseak/image42.png)

![image43](Argazkiak%20DatuBaseak/image43.png)

### 7. Erabiltzaile bakoitzak suskripziotan gastatu duen diru kopuru totala azken hiru hilabetetan. (ez du bakio MONTH eta horrelako funtzioak erabiltzea)

*Total amount of money each user has spent on subscriptions. (Function such as MONTH are not allowed)*

```sql
SELECT e.NAN, e.Izena, e.Abizena, SUM(p.Prezioa) AS Gastu_totala
FROM ERABILTZAILEA e
INNER JOIN PLANA p ON e.ID_PLANA = p.ID_PLANA
INNER JOIN HARPIDETZA h ON p.ID_PLANA = h.ID_PLANA
WHERE h.Hasiera_data >= '2026-09-16'
GROUP BY e.NAN;
```

![image44](Argazkiak%20DatuBaseak/image44.png)

![image45](Argazkiak%20DatuBaseak/image45.png)

![image46](Argazkiak%20DatuBaseak/image46.png)

### 8. Erabiltzaile bakoitzak suskripziotan gastatu duen diru kopuru totala, baina 20 € baino gehiago gastatu dutenak soilik.

*Total amount of money each user has spent on subscriptions, but only those who have spent more than €20.*

```sql
SELECT e.NAN, e.Izena, e.Abizena, SUM(p.Prezioa) AS Gastu_totala
FROM ERABILTZAILEA e
INNER JOIN PLANA p ON e.ID_PLANA = p.ID_PLANA
INNER JOIN HARPIDETZA h ON p.ID_PLANA = h.ID_PLANA
GROUP BY e.NAN, e.Izena, e.Abizena
HAVING SUM(p.Prezioa) > 20;
```

![image47](Argazkiak%20DatuBaseak/image47.png)

![image48](Argazkiak%20DatuBaseak/image48.png)

![image49](Argazkiak%20DatuBaseak/image49.png)

### 9. Erabiltzaile bakoitzak suskripziotan gastatu duen diru kopuru totala, baina 20 € baino gehiago gastatu dutenak soilik eta abizena A edo B letraz hasten bada.

*Total amount of money each user has spent on subscriptions, but only those who have spent more than €20 and whose surname starts with the letter A or B.*

```sql
SELECT e.NAN, e.Izena, e.Abizena, SUM(p.Prezioa) AS Gastu_totala
FROM ERABILTZAILEA e
INNER JOIN PLANA p ON e.ID_PLANA = p.ID_PLANA
INNER JOIN HARPIDETZA h ON p.ID_PLANA = h.ID_PLANA
WHERE e.Abizena LIKE 'A%' OR e.Abizena LIKE 'B%'
GROUP BY e.NAN, e.Izena, e.Abizena
HAVING SUM(p.Prezioa) > 20;
```

![image50](Argazkiak%20DatuBaseak/image50.png)

![image51](Argazkiak%20DatuBaseak/image51.png)

### 10. Guztira gure plataforman ikusi diren minutu kopurua. Horretarako honek lagundu zaitzake: https://www.datacamp.com/es/doc/mysql/mysql-timestampdiff

*Total number of minutes watched on our platform. This might help you:*

[https://www.datacamp.com/es/doc/mysql/mysql-timestampdiff](https://www.datacamp.com/es/doc/mysql/mysql-timestampdiff)

```sql
SELECT SUM(IFNULL(p.Iraupena_min, 0) + IFNULL(d.Iraupena_min, 0)) AS Minutu_totalak
FROM IKUSI i
LEFT JOIN PELIKULAK p ON i.ID_EDUKIAK = p.ID_EDUKIAK
LEFT JOIN DOKU d ON i.ID_EDUKIAK = d.ID_EDUKIAK;
```

![image52](Argazkiak%20DatuBaseak/image52.png)

![image53](Argazkiak%20DatuBaseak/image53.png)

### 11. Erabiltzaile bakoitzak denera ikusi dituen minutu kopurua

*Total number of minutes each user has watched in total.*

```sql
SELECT e.NAN, e.Izena, e.Abizena, SUM(IFNULL(p.Iraupena_min, 0) + IFNULL(d.Iraupena_min, 0)) AS Minutu_totalak
FROM ERABILTZAILEA e
LEFT JOIN PERFIL pf ON e.NAN = pf.NAN
LEFT JOIN IKUSI i ON pf.ID_PERFIL = i.ID_PERFIL
LEFT JOIN PELIKULAK p ON i.ID_EDUKIAK = p.ID_EDUKIAK
LEFT JOIN DOKU d ON i.ID_EDUKIAK = d.ID_EDUKIAK
GROUP BY e.NAN, e.Izena, e.Abizena;
```

![image54](Argazkiak%20DatuBaseak/image54.png)

![image55](Argazkiak%20DatuBaseak/image55.png)

![image56](Argazkiak%20DatuBaseak/image56.png)

### 12. Zenbat minutu egon da telebista gehien ikusi dituen erabiltzailea?

*How many minutes did the user who watched the most TV spend watching?*

```sql
SELECT e.NAN, e.Izena, e.Abizena, IFNULL(SUM(p.Iraupena_min), 0) + IFNULL(SUM(d.Iraupena_min), 0) AS Minutuak
FROM ERABILTZAILEA e
INNER JOIN PERFIL pf ON e.NAN = pf.NAN
INNER JOIN IKUSI i ON pf.ID_PERFIL = i.ID_PERFIL
LEFT JOIN PELIKULAK p ON i.ID_EDUKIAK = p.ID_EDUKIAK
LEFT JOIN DOKU d ON i.ID_EDUKIAK = d.ID_EDUKIAK
GROUP BY e.NAN
ORDER BY Minutuak DESC
LIMIT 1;
```

![image57](Argazkiak%20DatuBaseak/image57.png)

![image58](Argazkiak%20DatuBaseak/image58.png)

### 13. Zenbat minutu egon da telebista gutxien ikusi dituen erabiltzailea?

*How many minutes did the user who watched the least TV spend watching?*

```sql
SELECT e.NAN, e.Izena, e.Abizena, SUM(IFNULL(p.Iraupena_min, 0) + IFNULL(d.Iraupena_min, 0)) AS Minutu_totalak
FROM ERABILTZAILEA e
LEFT JOIN PERFIL pf ON e.NAN = pf.NAN
LEFT JOIN IKUSI i ON pf.ID_PERFIL = i.ID_PERFIL
LEFT JOIN PELIKULAK p ON i.ID_EDUKIAK = p.ID_EDUKIAK
LEFT JOIN DOKU d ON i.ID_EDUKIAK = d.ID_EDUKIAK
GROUP BY e.NAN, e.Izena, e.Abizena
ORDER BY Minutu_totalak ASC
LIMIT 1;
```

![image59](Argazkiak%20DatuBaseak/image59.png)

![image60](Argazkiak%20DatuBaseak/image60.png)

### 14. Zenbat eduki ezberdin ikusi ditu erabiltzaile bakoitzak?

Laguntza: [https://www.mariadbtutorial.com/mariadb-aggregate-functions/mariadb-count/](https://www.mariadbtutorial.com/mariadb-aggregate-functions/mariadb-count/)

[https://mariadb.com/docs/server/reference/sql-functions/aggregate-functions/count-distinct](https://mariadb.com/docs/server/reference/sql-functions/aggregate-functions/count-distinct)

*How many different pieces of content has each user watched? Help:* [https://www.mariadbtutorial.com/mariadb-aggregate-functions/mariadb-count/](https://www.mariadbtutorial.com/mariadb-aggregate-functions/mariadb-count/) [https://mariadb.com/docs/server/reference/sql-functions/aggregate-functions/count-distinct](https://mariadb.com/docs/server/reference/sql-functions/aggregate-functions/count-distinct)

```sql
SELECT e.NAN, e.Izena, e.Abizena, COUNT(DISTINCT i.ID_EDUKIAK) AS Eduki_ezberdinak
FROM ERABILTZAILEA e
LEFT JOIN PERFIL pf ON e.NAN = pf.NAN
LEFT JOIN IKUSI i ON pf.ID_PERFIL = i.ID_PERFIL
GROUP BY e.NAN, e.Izena, e.Abizena;
```

![image61](Argazkiak%20DatuBaseak/image61.png)

![image62](Argazkiak%20DatuBaseak/image62.png)

![image63](Argazkiak%20DatuBaseak/image63.png)

### 15. Kalkulatu ezazu zenbat ikustaldi izan diren guztira eduki motaren arabera (zenbat film ikustaldi, episodio ikustaldi…). Ez baduzu zure datubasearekin dato hori ateratzea, azaldu nola egin ahal izango zitekeen.

*Calculate how many views there have been in total by content type (how many movie views, episode views…). If you cannot get that data with your database, explain how it could be done.*

```sql
SELECT e.Mota AS Eduki_mota, COUNT(i.ID_PERFIL) AS Ikustaldi_kopurua
FROM EDUKIAK e
LEFT JOIN IKUSI i ON e.ID_EDUKIAK = i.ID_EDUKIAK
GROUP BY e.Mota;
```

![image64](Argazkiak%20DatuBaseak/image64.png)

![image65](Argazkiak%20DatuBaseak/image65.png)

### 16. Sortu itzazu beste 5 kontsulta, gutxienez 3 taula kontsultako eta klasean landutako tresnak erabiliz.(GROUP BY, COUNT, ORDER BY, LEFT JOIN, HAVING, WHERE, LIKE, AND, OR, AS, NOT …..)

*Create 5 more queries, using at least 3 tables per query and the tools covered in class (GROUP BY, COUNT, ORDER BY, LEFT JOIN, HAVING, WHERE, LIKE, AND, OR, AS, NOT …..).*

#### 16.1 Premium plana duten erabiltzaileak eta haien profilak:

```sql
SELECT e.Izena, e.Abizena, p.Mota AS Plana, pf.Mota AS Perfila
FROM ERABILTZAILEA e
INNER JOIN PLANA p ON e.ID_PLANA = p.ID_PLANA
INNER JOIN PERFIL pf ON e.NAN = pf.NAN
WHERE p.Mota = 'Premium'
ORDER BY e.Abizena;
```

![image66](Argazkiak%20DatuBaseak/image66.png)

![image67](Argazkiak%20DatuBaseak/image67.png)

#### 16.2 Serie bakoitzeko bistaratzeak guztiak:

```sql
SELECT s.Izena AS Seriea, COUNT(i.ID_PERFIL) AS Ikustaldiak
FROM SERIEAK s
LEFT JOIN KAPITULOAK k ON s.ID_SERIE = k.ID_SERIE
LEFT JOIN IKUSI i ON k.ID_EDUKIAK = i.ID_EDUKIAK
GROUP BY s.ID_SERIE
ORDER BY Ikustaldiak DESC;
```

![image68](Argazkiak%20DatuBaseak/image68.png)

![image69](Argazkiak%20DatuBaseak/image69.png)

#### 16.3 2020tik aurrera ikusitako filmak:

```sql
SELECT e.Izenburua, e.Urtea, p.Zuzendaria
FROM EDUKIAK e
INNER JOIN PELIKULAK p ON e.ID_EDUKIAK = p.ID_EDUKIAK
INNER JOIN IKUSI i ON e.ID_EDUKIAK = i.ID_EDUKIAK
WHERE e.Urtea >= 2020
GROUP BY e.ID_EDUKIAK;
```

![image70](Argazkiak%20DatuBaseak/image70.png)

![image71](Argazkiak%20DatuBaseak/image71.png)

#### 16.4 Dokumentalak ikusi dituzten A hasten diren erabiltzaileak:

```sql
SELECT e.Izena, e.Abizena, ed.Izenburua AS Dokumentala
FROM ERABILTZAILEA e
INNER JOIN PERFIL pf ON e.NAN = pf.NAN
INNER JOIN IKUSI i ON pf.ID_PERFIL = i.ID_PERFIL
INNER JOIN EDUKIAK ed ON i.ID_EDUKIAK = ed.ID_EDUKIAK
WHERE ed.Mota = 'DOKU' AND e.Izena LIKE 'A%';
```

![image72](Argazkiak%20DatuBaseak/image72.png)

![image73](Argazkiak%20DatuBaseak/image73.png)

#### 16.5 2 eduki edo gehiago ikusi dituzten profilak:

```sql
SELECT pf.ID_PERFIL, e.Izena, COUNT(i.ID_EDUKIAK) AS Ikusitakoak
FROM PERFIL pf
INNER JOIN ERABILTZAILEA e ON pf.NAN = e.NAN
INNER JOIN IKUSI i ON pf.ID_PERFIL = i.ID_PERFIL
GROUP BY pf.ID_PERFIL
HAVING COUNT(i.ID_EDUKIAK) >= 2;
```

![image74](Argazkiak%20DatuBaseak/image74.png)

![image75](Argazkiak%20DatuBaseak/image75.png)

## TRANSAKZIOAK (HAINBAT TAULETAN BATERA DATUAK SARTZEA):

Transakzio bat; datu-basean erlazionatutako SQL eragiketen multzoa da: denak ondo amaitzen badira, COMMIT bidez gordetzen dira; erroreren bat badago, ROLLBACK bidez desegiten dira, datu-basea koherente mantentzeko.

Datu-basean bi transakzio erabili ditugu taula ezberdinetan datuak batera sartzeko:

#### 1. Transakzioa (EDUKIAK + DOKU):

```sql
START TRANSACTION;
INSERT INTO EDUKIAK (ID_EDUKIAK, Izenburua, Deskribapena, Urtea, Adin_sailkapena, Mota)
VALUES (11, 'Zubiak Eraikiz', 'Aniztasun funtzionala eta gizarteratzea lantzen dituen dokumentala.', 2026, 'TP', 'Dokua');

INSERT INTO DOKU (ID_EDUKIAK, Iraupena_min, Gaia)
VALUES (11, 70, 'Giza eskubideak eta inklusioa');
COMMIT;
```

#### 2. Transakzioa (ERABILTZAILEA + PERFIL):

```sql
START TRANSACTION;
INSERT INTO ERABILTZAILEA (NAN, Izena, Abizena, Emaila, Pasahitza, ID_PLANA)
VALUES ('51234987F', 'Oihane', 'Lizarralde', 'oihane.l@ikasle.eus', 'Oihane_2026!', 3);

INSERT INTO PERFIL (ID_PERFIL, Mota, NAN)
VALUES (9, 'Heldua', '51234987F');
COMMIT;
```

