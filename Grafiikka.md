# Grafiikka osana käyttöliittymää

Graafinen käyttöliittymässä grafiikan avulla voidaan helpottaa sovelluksen käyttämistä, jakaa informaatiota tai ainoastaan tehdä sovelluksesta mielenkiintoisempi. Seuraavassa esimerkissä kuntoilusovelluksen kehon mittojen syöttäminen tapahtuu `QFrame`-elementiin, jonka taustakuvaa voidaan vaihtaa kuntoilijan sukupuolen mukaan.

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/afa67c6f-0112-4cc3-baa8-7d5f35420d72)

Koodia on myös muutettu siten, että lantion ympärys piilotetaan kokonaan miespuolisilta käyttäjiltä:

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/3e685fe1-c935-4292-a51f-1c81c95d8f06)

Kuvien käyttäminen PyQT-sovelluksessa vaatii joitakin esitöitä itse piirtämisen lisäksi. Käyttöliittymäelementtien taustakuvat tai kuvakkeet (ikonit) on tallennettava resurssitiedostoon.

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/98d1e8f6-86ef-453a-a519-7d8eee71cb3e)

Avaa resurssiselain (1) ja siirry muokkaustilaan (2). Resurssin muokkausikkunassa luodaan ensin uusi resurssitiedosto (3), joka kuvan esimerkissä on mimetty `BGPictures.grc`:ksi. Resurssitiedoston sisälle luodaan ns. virtuaalikansoita (prefix) (4). Kuvassa virtuaalikansiolle on annettu nimeksi `png`, koska resursseina käytettävät kuvat on tallennettu png-muotoon. Kansion sisälle on tuotu lisäyspainikkeella (5) kaksi kuvatiedostoa. Jos kuvatiedosto ei sijaitse projektin hakemistossa,  QtDesigner tarjoutuu kopioimaan tiedostot. Kopiointien jälkeen dialogi suljetaan OK-painikkeella (6).

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/1724bb40-6752-4874-8fba-fbf28ae925df)

Käyttöliittymäelementtien taustakuvat määritelään tyyliasetusten `Style Sheet` avulla. Se saadaan auki hiiren 2-painikeen valikosta.

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/fff83808-136e-4259-a6ed-c55429b9a0aa)

Tämän jälkeen valitaan resurssitiedostosta haluttu kuva:

![image](https://github.com/TiViOpetus/FitnessGUI/assets/24242044/dbf40b09-9e9a-4d4e-bab9-9fefccfb8ae1)

> :warning: Tyylin muokkaamisessa on valittava vaihtoehto ikkunan valikon nuolisymbolista. Jos vain painaa näkyvää vaihtoehtoa, tyyli määritys jää vajaaksi ja ohjelma antaa siitä virheilmoituksen.


