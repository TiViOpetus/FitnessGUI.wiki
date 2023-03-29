# UI-tiedoston kääntäminen
Komennolla `pyuic6 mainwindow.ui -o MainWindow.py` luodaan Python-tiedosto ohjelman pääikkunaa varten käyttöliittymätiedostosta (ui)

![image](https://user-images.githubusercontent.com/24242044/227513157-366c5e32-61bf-486d-8318-9ae1aaec106b.png)

`.ui- tiedostosta käännetyn Python-sovelluksen heikkoutena on se, että tiedostoon käsin kirjoitetut ohjelmarivit häviävät, mikäli `.ui`-tiedostoa muokataan ja se käännetään uudelleen. Tämän voi estää jakamalla sovellus moduuleiksi, jossa käyttöliittymän elementit tuodaan `import`-komennolla varsinaisen toiminnallisen ohjelmakoodin sisältämään tiedostoon. Toinen vaihtoehto on se, että `.ui`-tiedostoa ei käännetä, vaan se ladataan erillisellä komennolla sovelluksen määrittelevässä luokassa.

# UI-tiedoston lataaminen sovellukseen
Monimutkaisemmissa sovelluksissa saatetaan käyttää useita eri tiedoissa määriteltyjä `.ui`-tiedostoja erilaisten ikkunoiden muodostamiseen. Seuraavassa koodikatkelmassa on minimalistinen esimerkki, miten käyttöliittymä ladataan ja sen kontrollit ja indikaattorit määritellään. Kontrollilla (Control) tarkoitetaan käyttöliittymän elementtiä, johon syötetään tietoa tai jonka avulla hallitaan sovelluksen toimintaa. Indikaattori taas on elementti, joka näyttää käyttäjälle tietoja datasta tai sovelluksen tilasta.

```python
# LABEL FOR THE PURPOSE OF THIS APPLICATION
# =========================================

# LIBRARIES AND MODULES
from PyQt5 import QtWidgets, uic # Elements and a tool to load the UI from ui file
import sys # For accessing system parameters


# CLASS DEFINITIONS

# Class for the main window
class MainWindow(QtWidgets.QMainWindow):

    # Constructor method
    def __init__(self):
        super().__init__()

        # Load the ui file
        uic.loadUi('mainWindow.ui', self)

        # UI OBJECTS

        # Controls
        self.controlName = self.uiFileConntrolName # Direct assignment, the simple way
        self.anotherControlName = self.findChild(QtWidgets.QLineEdit, 'anotherUiFileControlName') # Assignment by pointer for a line edit

        # Indicators
        self.indicatorName = self.findChild(QtWidgets.QLabel , 'uiFileIndicatorName')

        # SIGNALS
        # Signals are triggered when something happens

        # When a button has been clicked by the user call a method (slot)
        self.controlName.clicked.connect(self.someMethod)  

        # MAKE UI VISIBLE
        self.show() # Ui can be made visible also later in main part of the program

    # SLOTS
    # Methods to execute when the corresponding signal is emitted
    
    def someMethod(self)
        self.indicatorName.setText('Hippopotamus') # Sets the text of label

# CREATE & RUN UI
if __name__ == '__main__':
    app = QtWidgets.QApplication(sys.argv) # Create the application
    mainwindow = MainWindow() # Create the ui
    app.exec_() # Start the app

```
# Tärkeimmät elementit
Qt Designerin avulla voi luoda käyttöliittymän eli ns. lomakkeen (form) peruselementit sekä joukon erikoiselementtejä. Tärkeimmät kontrollit, jotka löytyvät kaikista muistakin käyttöliittymätyökaluista ovat:

* Line Edit - tekstikenttä, johon yleensä syötetään yksirivinen merkkijono (1)
* Plain Text Edit - tekstikenttä monirivisten merkkijonojen syöttämiseen ilman muotoiluja (2)
* Text Edit - monirivinen tekstikenttä, jossa on tekstin muotoiluominaisuudet (3)
* Combo Box - yhdistelmäruutu, valintojen tekeminen avattavasta vaihtoehtojen luettelosta (4)
* Check Box - valintaruutu, yhden tai useamman valinnan tekemiseen (6)
* Radio Button - valintapainike toisensa poissulkevien valintojen tekemiseen (5)
* Push Button - painike toimintojen käynnistämiseen (7)

![image](https://user-images.githubusercontent.com/24242044/228517098-055e68ed-1c51-42d3-85b5-91a03658ca75.png)
