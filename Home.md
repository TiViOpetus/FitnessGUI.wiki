# Alkutoimet
Sovelluksen käyttöliittymä tehdään Qt6-työkaluilla. Niiden asennusta varten tehdään Python-virtuaaliympäristö. Sen pitää käyttää Python versiota 3.9, uudempia versioita ei ole tuettu PyQt6-kirjastoa käytettäessä.

## Virtuaaliympäristön luominen
Virtuaaliympäristön luominen vaatii PowerShell-skriptien suoritusoikeudet Visual Studio Codea käytettäessä. Ne annetaan Powershell-ikkunassa, joka on avattava järjestelmänvalvojana. Oikeus annetaan seuraavasti: 
`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned` (komento tarvitsee antaa vain kerran).

Virtuaaliympäristö luodaan Visual Studio Coden Powershell Terminaali-ikkunassa komennolla:
`python -m venv venv` joka luo projektin hakemistoon alihakemiston `venv`, jonne tarvittavat ulkoiset kirjastot ladataan. Virtuaaliympäristö aktivoidaan luonnin jälkeen `venv\Scripts`-hakemistosta löytyvän `Activate.ps1`-skriptin avulla. Terminaalissa voi antaa Skripts-kansiossa komennon `.\Activate`, jolloin virtuaaliympäristö on aktiivinen. Tämän lisäksi kannattaa tarkistaa, mitä Pyhton-tulkkia VS Code käyttää.

![image](https://user-images.githubusercontent.com/24242044/227456856-c7cd5ee6-35cf-46da-92db-57528ac0d1bc.png)

## PyQt6-kirjastojen asennus
PyQt6 on työpöytäsovellusten luomiseen tarkoitettu kirjasto, joka hyödyntää Qt Designer -ohjelmalla piirrettyjä käyttöliittymiä.

Varsinainen kirjasto asennetaan komennolla `pip install PyQt6` ja työkalut `pip install pyqt6-tools`

**Qt Designer**-ohjelma, jolla käyttöliittymät luodaan löytyy virtuaaliympäristön hakemistosta `Lib\site-packages\qt6_applications\Qt\bin\designer.exe`
