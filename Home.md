# Python-ohjelmoijan työasema

Työasema on toteutettu VMWare-virtuaalikoneena, jossa on seuraavat asetukset:

| Asetus | Arvo |
|---|---|
Keskusmuidti (RAM) | 8 GB
Kiintolevy (HDD) | 60 GB
Prosessoriytimiä | 4
Käyttöjärjestelmä (OS) | Windows 10 enterprise 64 bit 21H2

## Sovellukset

Koneeseen asennettiin seuraavat sovellukset:

| Nimi | Käyttötarkoitus | Latauslinkki |
|---|---|---|
Draw.io desktop | ICT-kaavioiden piirtäminen | [https://github.com/jgraph/drawio-desktop/releases](https://github.com/jgraph/drawio-desktop/releases)
ShareX | Kuvaruutukaappausten tekeminen ja muokkaaminen | [https://getsharex.com/downloads/](https://getsharex.com/downloads/)
Github Desktop | Graafinen versiohallinta | [https://desktop.github.com/](https://desktop.github.com/)
Visual Studio Code | Ohjelmistoeditori | [https://code.visualstudio.com/download](https://code.visualstudio.com/download)
Git | Versiohallinnan ydintoiminnot | [https://git-scm.com/downloads](https://git-scm.com/downloads)
Python 3.9.13 | Pyhton tulkki ja kehitystyökalut | [https://www.python.org/downloads/](https://www.python.org/downloads/)

Lisäksi asennettiin selaimia:
* Google Chrome
* Mozilla Firefox

## VisualStudio Code

Python-sovelluksia rakennettaessa kannattaa luoda virtuaaliympäristö, jolloin sovelluksella on oma erillinen Python-tulkki ja siihen liittyvät kirjastot. Virtuaaliympäristö luodaan komennolla: `python -m venv venv`.

```python
# MAIN APPLICATION 

# Ask user name
firstName = 'Mika'
likeCats = input('Pidätkö kissoista? (k/e)')
print('Morjensta', firstName)

if likeCats == 'k':
    print('Olet kissaihminen')

def nameLength(name):
    """Calculates length of the name

    Args:
        name (str): name of the person

    Returns:
        int: length of the name 
    """
    length = len(name)
    return length

# Calculate name lenght
length = nameLength(firstName)
print(firstName, 'sanassa on', length, 'kirjainta')
```
