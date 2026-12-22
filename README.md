# WebBér (Novitax) – Taskt RPA aláíró script

Automatikus **taskt** RPA script a [Novitax WebBér](https://webber.novitax.hu/) felületén található jelenléti ív beküldéséhez/aláírásához (`attendance_edit_submit`), Firefox (Selenium) böngészőn keresztül.

## Előfeltételek

- **taskt** RPA (a script **3.5.2.78** verzióval készült)
- **Mozilla Firefox** és a taskt Selenium/WebDriver környezete
- Érvényes **WebBér** fiók (e-mail cím és jelszó)

## Beállítás futtatás előtt (KÖTELEZŐ)

A belépési adatokat a scriptben lévő **Set Text To WebElement** parancsoknál kell átírni (a fájlban jelenleg helyőrzők szerepelnek):

1. Nyisd meg a scriptet a **taskt** szerkesztőjében.
2. Keresd meg a **12. sor** parancsát (`SeleniumBrowserSetTextToWebElementCommand`, `v_WebElement="⦃inputEmail⦄"`), és cseréld le a `your@email.com` értéket a saját e-mail címedre.
3. Keresd meg a **13. sor** parancsát (`SeleniumBrowserSetTextToWebElementCommand`, `v_WebElement="⦃inputPassword⦄"`), és cseréld le a `password` értéket a saját jelszavadra.

> **Biztonsági megjegyzés:** A jelszó sima szövegként (`v_EncryptedText="No"`) szerepel a scriptben[cite: 1]. Ha megosztod a fájlt (pl. GitHubon), előtte mindenképp töröld vagy anonimizáld a belépési adatokat.

## Használat

1. Végezd el a fenti e-mail és jelszó cserét.
2. Futtasd a scriptet a **taskt** alkalmazásban.
3. A futás után ellenőrizd a WebBér felületén, hogy az adott hónap jelenléti íve sikeresen aláírva/rögzítve lett-e.[cite: 1]

## Futtatás szolgáltatásként / automatizált háttérben

A **taskt** RPA script (`.xml`, Selenium/Firefox UI-alapú) alapvetően **nem natív háttérszolgáltatás** (Windows Service / systemd daemon), mert Session 0-ban a böngészőablak és az interaktív UI gyakran elakad[cite: 1].

### Windows – Feladatütemező (Task Scheduler)

A Selenium + Firefox miatt a Task Scheduler a legstabilabb, ha bejelentkezett felhasználói munkamenetben fut[cite: 1].

1. Nyisd meg a **Feladatütemező**t (`taskschd.msc`), majd kattints a **Feladat létrehozása…** menüre.
2. **Általános:** Add meg a nevet, válaszd a *Futás csak a felhasználó bejelentkezésekor* opciót, és pipáld be a *Legmagasabb jogosultsággal való futtatás* lehetőséget.
3. **Eseményindítók:** Állítsd be az ütemezést (pl. havi rendszerességgel).
4. **Műveletek:** Program indítása → add meg a `taskt.exe` elérési útját, argumentumként pedig a `webber_github.xml` fájlt.
- *Ellenőrzés:* Kattints jobb gombbal a feladatra → **Futtatás**, és ellenőrizd, hogy a `RPABrowser` (Firefox) elindul-e, valamint a **Last Run Result** `0x0`-e[cite: 1].

### Linux (`systemd`)

A `webber_github.xml` a **taskt** (`TasktVersion: 3.5.2.78`) parancsait használja, ezért natív Linuxon általában nem fut közvetlenül; ha VM, Wine vagy konténer mögött futtatsz egy wrapper-t, azt tudod `systemd`-vel felügyelni[cite: 1].

1. Hozz létre egy unit fájlt: `/etc/systemd/system/webber-taskt.service`.
2. Illeszd be a wrapperedhez igazított konfigurációt:
   ```ini
   [Unit]
   Description=WebBer Taskt RPA runner
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=simple
   User=rpa
   WorkingDirectory=/opt/webber-taskt
   ExecStart=/opt/webber-taskt/run-webber.sh
   Restart=on-failure
   RestartSec=30

   [Install]
   WantedBy=multi-user.target
