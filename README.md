# SHsystem

Na úpravu stránky je potrebné mať nainštalovaný desktopový editor **Nicepage**.

---

## Prvé otvorenie projektu

Po prvýkrát môžete projekt otvoriť **dvoma spôsobmi**:

### 1. Spôsob: Import projektu _(jednoduchší)_

> **Poznámka:** Táto verzia projektu môže byť o niečo staršia/zastaranejšia.

1. V hornej lište kliknite na tlačidlo **Export/Import**.
2. Vyberte možnosť **Import Project**.
3. Zvoľte `.zip` súbor z priečinka `exports/`.

### 2. Spôsob: Priame nakopírovanie do adresára _(aktuálna verzia)_

1. Nájdite v počítači lokálny adresár, do ktorého **Nicepage** ukladá projekty (napr. `C:\Users\admin\Documents\Nicepage`).
2. Skopírujte doň celý priečinok projektu (napr. `Site_132…`).
3. Reštartujte aplikáciu Nicepage (zatvorte a znova otvorte). Projekt sa automaticky zobrazí v ponuke.

---

## Import jednotlivých stránok

V aplikácii je možné importovať aj samostatné stránky:

1. V otvorenom projekte otvorte v ľavom paneli zoznam stránok.
2. Kliknite na požadovanú stránku a zvoľte **Import Page**.
3. Vyberte súbor stránky, ktorú chcete importovať.

**Dôležité upozornenia k importu stránok:**

- **Odkazy:** Import vytvorí novú stránku, na ktorú **nie sú naviazané pôvodné odkazy**. Preto je najlepším postupom skopírovať celé bloky z novej stránky a vložiť ich do pôvodnej (starej) stránky – tým sa zachovajú všetky existujúce prepojenia.
- **Štýly:** Pri importovaní stránky do **iného projektu** sa nemusí preniesť jej pôvodný štýl, prípadne bude prepísaný globálnym štýlom cieľového projektu.

---

## Export projektu a stránok

### Export HTML (stránky)

1. V pravom hornom rohu editora Nicepage kliknite na **Publish**.
2. Zvoľte možnosť **HTML**.
3. Stlačte **Export HTML**.
4. Potvrďte stlačením **Export**
   > **Upozornenie k licencii:** Na kompletný export celého Nicepage projektu, aby sa dal jednoducho importovať do iného Nicepage editoru, je potrebná **prémiová verzia** aplikácie (alebo aktívne mesačné skúšobné obdobie / Trial). Vďaka tomu je prenos projektov pomocou funkcie Export/Import jednoduchší.

## Práca s gitom a githubom

> **Poznámka:** S gitom sa dá pracovať aj cez konzolu po stiahnutí gitu, prejdenia do priečinka, kde chceme mať projekt a použitím týchto príkazov:
>
> 1. `git clone https://github.com/MatoXsvk/SHsystem.git` na prvotné stiahnutie projektu
> 2. `git pull` na stiahnutie zmien z githubu
> 3. `git add .` na zaznamenanie lokálnych zmien
> 4. `git commit -m` na uloženie zmien s komentárom na lokálny stroj
> 5. `git push` na nahranie na server githubu
>
> Najlepšie je exportovať jednotlivé stránky do `exports` a na koniec skopírovať priečinok projektu `Site_132296124` niekde v priečinku `Nicepage`.

### Stiahnutie a nahratie zmien

- Celý projekt stiahneme na stránke https://github.com/MatoXsvk/SHsystem/tree/main pomocou "Code" > "Download ZIP"
- Priečinky sa sťahovať nedajú, ale na stiahnutie jednoho súboru ho stačí rozkliknúť a napravo by mala byť ikona stiahnutia
- Nahrať súbory sa dá prejdením to priečinka, kam to chceme nahrať a pridaním súborov pomocou "Add file" > "Upload files". Po nahratí súboru je dole okno pre popis, čo sme zmenili
