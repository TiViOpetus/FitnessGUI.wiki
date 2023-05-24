# Grafiikka osana käyttöliittymää
Käyttöliittymässä grafiikan avulla voidaan helpottaa sovelluksen käyttämistä, jakaa informaatiota tai ainoastaan tehdä sovelluksesta mielenkiintoisempi. Seuraavassa esimerkissä kuntoilusovelluksen kehon mittojen syöttäminen tapahtuu `QFrame`-elementiin, jonka taustakuvaa voidaan vaihtaa kuntoilijan sukupuolen mukaan.

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/afa67c6f-0112-4cc3-baa8-7d5f35420d72)

Koodia on myös muutettu siten, että lantion ympärys piilotetaan kokonaan miespuolisilta käyttäjiltä:

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/3e685fe1-c935-4292-a51f-1c81c95d8f06)

## Kuvaresurssien määrittely QtDesigner-ohjelmassa

Kuvien käyttäminen PyQT-sovelluksessa vaatii joitakin esitöitä itse piirtämisen lisäksi. Käyttöliittymäelementtien taustakuvat tai kuvakkeet (ikonit) on tallennettava resurssitiedostoon.

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/98d1e8f6-86ef-453a-a519-7d8eee71cb3e)

Avaa resurssiselain (1) ja siirry muokkaustilaan (2). Resurssin muokkausikkunassa luodaan ensin uusi resurssitiedosto (3), joka kuvan esimerkissä on mimetty `BGPictures.grc`:ksi. Resurssitiedoston sisälle luodaan ns. virtuaalikansoita (prefix) (4). Kuvassa virtuaalikansiolle on annettu nimeksi `png`, koska resursseina käytettävät kuvat on tallennettu png-muotoon. Kansion sisälle on tuotu lisäyspainikkeella (5) kaksi kuvatiedostoa. Jos kuvatiedosto ei sijaitse projektin hakemistossa,  QtDesigner tarjoutuu kopioimaan tiedostot. Kopiointien jälkeen dialogi suljetaan OK-painikkeella (6).

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/1724bb40-6752-4874-8fba-fbf28ae925df)

Käyttöliittymäelementtien taustakuvat määritelään tyyliasetusten `Style Sheet` avulla. Se saadaan auki hiiren 2-painikeen valikosta.

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/fff83808-136e-4259-a6ed-c55429b9a0aa)

Tämän jälkeen valitaan resurssitiedostosta haluttu kuva:

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/dbf40b09-9e9a-4d4e-bab9-9fefccfb8ae1)

> :warning: Tyylin muokkaamisessa on valittava vaihtoehto ikkunan valikon nuolisymbolista. Jos vain painaa näkyvää vaihtoehtoa, tyyli määritys jää vajaaksi ja ohjelma antaa siitä virheilmoituksen.

### Staattiset kuvat
Jos kuvaa ei tarvitse käsitellä ohjelmallisesti, sen voi lisätä käyttöliittymään `Qlabel`-elementtinä. Silloin ei ole tarvetta luoda resurssitiedostoa, vaan kuvan voi ladata QtDesigner-ohjelmassa suoraan:

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/5d23c2f8-0ada-4aa4-90e7-11c4bd68091b)

Vedä otsake (QLabel) käyttöliittymään ja suurenna se sopivan kokoiseksi (1). Valitse sen ominaisuuksista `pixmap` ja avaa nuolipainikkeella (2) vaihtoehto `Choose File...` (3). Valitse dialogi-ikkunasta haluttu tiedosto porjektin hakemistosta ja rastita tarvittaessa sisällön skaalaus (4).


## Resurssien käyttäminen ohjelmakoodissa
PyQt ei suoraan osaa käyttää resurssitiedoston kuvia, vaan resurssitiedosto on käännettävä Python-moduuliksi. Se tehdään komennolla:
`pyrcc5 BGPictures.qrc -o BGPictures.py` esimerkin `BGPictures.qrc`-resurssitiedostosta.

Pääohjelmassa tai muussa moduulissa, joka käyttää resurssietiedostoon määriteltyjä kuvatiedostoja lisätäään tarvittavat viittaukset:

```python
# LIBRARIES AND MODULES
import sys # For system arguments if needed to run the app
from PyQt5 import QtCore # Core functionality of Qt
from PyQt5 import QtWidgets as QW # UI elements functionality
from PyQt5.uic import loadUi # Reads the UI file
import BGPictures # Compiled resources for background images

...

class MainWindow(QW.QMainWindow):

    """MainWindow for the fitness app"""

    # Constructor for the main window
    def __init__(self):
        super().__init__()

        # Load the UI file
        loadUi('main.ui', self)

        ...
        
        # Background image for body dimensions is a QFrame with a background image (by default a woman)
        self.dimensionBox = self.dimensionFrame

        ...

   def activateCalculatePB(self):
        self.calculatePB.setEnabled(True)
        if self.nameLE.text() == '':
            self.calculatePB.setEnabled(False)

        if self.genderCB.currentText() == 'Nainen' or self.genderCB.currentText() == '':
            self.hipsSB.show() # Show Hips spinbox
            self.dimensionBox.setStyleSheet("background-image : url(NaisSlice.png)") # Change the bg image

        if self.hipsSB.value() == 50:
                self.calculatePB.setEnabled(False)
        else:
            self.hipsSB.hide() # Hide Hips spinbox
            self.dimensionBox.setStyleSheet("background-image : url(MiesSlice.png)") # Change the bg image
       
```

### QLabel:n ohjelmallinen käsittely

Otsakkeen kuvan voi määritellä myös käytön aikana ohjelmallisesti. Tällöin sovellus vaatii `PyQt5.QtGui`kirjastosta `QPixmap`-luokan tuonnin.

Seuraavassa koodikatkelmassa ladataan png-kuva näytettäväksi:

```python
# LIBRARIES AND MODULES
import sys # For system arguments if needed to run the app
from PyQt5 import QtCore # Core functionality of Qt
from PyQt5 import QtWidgets as QW # UI elements functionality
from PyQt5.uic import loadUi # Reads the UI file
from PyQt5.QtGui import QPixmap # For converting picture files to pixmaps

...

        self.sloganLbl = self.sloganLabel
        pixmapToShow = QPixmap('Kuntoillaan.png') # Create a pixmap from a png file
        self.sloganLbl.setPixmap(pixmapToShow) # Put the pixmap to the label

```
# Harjoituksia

## Toistuva taustakuvio
Luo kuvatiedosto, jonka avulla voidaan luoda toistuva taustakuvio (repeating pattern, wall paper) käyttöliittymäelementin taustaksi, seuraavassa kuvassa esimerkki ns. tapetista (wall paper), joka toistaa peruskuviota (tile, pattern):

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/12b565a0-d3ee-48ff-ac55-cc5c460bd7c7)

Toistuvat kuviot tehdään yleensä siten, että luodaan nelilön muotoinen alue, jonka keskelle sijoitetaan kokonainen kuvaobjekti. Kulmiin ja reunojen keskipisteisiin sijoitetaan kuvia, siten, että ne leikkautuvat alueen ulkopuolelta, kun tausta rajataan neliön sivuihin (kuvan punaiset viivat).

![TaustaPuolivalmis](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/8e924817-b9b2-4260-b3b8-a42d5cf9febe)

Esim. Krita-piirto-ohjelman Transform-työkalun keski- ja kulmapisteiden avulla kuvaelementit pystytään kohdistamaan riittävän tarkasti.

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/46da0701-f5b9-414c-bc2d-aa408ae688c6)

> :warning: Elementin sisällä olevan elementin tyyliasetukset korvautuvat isäntäelementin asetuksilla. Edellisen esimerkin Panic-painike ei ole Frame-elementin sisällä, jolloin sillä on oman tyylimäärityksensä mukainen punainen väri. Esimerkissä on luotu ensin pieni Frame-elementti ja sen jälkeen painike elementin ulkopuolelle. Lopuksi Frame-elementin kokoa on muutettu siten, että painike jää elementin sisälle vasta koon muutoksen jälkeen. Muussa tapauksessa tyylimääritys periytyy isäntäelementiltä:

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/5b93c326-c25b-461e-a38f-c90bccd65dff)

Oikein tehtynä elementtipuu näyttää seuraavalta:

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/79a83b38-3738-4aeb-b28d-05dfaea32d01)


## Rasterin ja vektorin yhdistelmät
Yhdistele perusmuotoja ja kuvia maskien tai valintatyökalujen avulla luodaksesi seuraavan kuvan:

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/a29ad744-e004-43af-86fa-458ccbca69a3)

Kuvassa on käytetty vektorina piirrettyä ympyrää, sisävarjoa tehosteena sekä erilaisia valintatyökaluja alkuperäisessä kuvassa olevan taustan poistamiseen.

Käyttöliittymästä voi luoda useita versioita ja esitellä niitä tilaajalle. `Form`-valikosta löytyvällä `Preview`-toiminnolla voi katsella eri versioita ja Signal-Slot -editorin avulla voi myös simuloida kontrollien ja indikaattorien toimintaa. Seuraavassa kuvassa on toinen versio käyttöliittymästä:

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/dbcae3c1-eaa4-44ca-b339-8777514d8982)


