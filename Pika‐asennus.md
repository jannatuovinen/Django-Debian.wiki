# Tiivistetyt asennusohjeet
Jos palvelinta ollaan asentamassa aimmin luotuun virtuaalikoneeseen, asennus voidaan tehdä tämän tiivistetyn ohjeen mukaisesti. Ohjeessa ne tehdään sudo-komennon avulla

## Käyttäjän luominen
Tehdään ensimmäisestä käyttäjästä `sudoers`-ryhmän jäsen. Jos kirjautunut pääkäyttäjätunnuksella (`root`) voit tehdä luonnin suoraan. Jos olet tavallisena käyttäjänä, vaihda pääkäyttäjäksi ensin. Korvaa `janna` käyttämälläsi tunnuksella.

```shell
su -l
```

```shell
usermod -aG sudo janna
```

Käynnistä kone uudelleen ja kirjaudu ensimmäisen käyttäjän tunnuksella.

## Tarvittavien pakettien asennus

```shell
sudo apt-get install postgresql postgresql-contrib
```

```shell
sudo apt-get install nginx
```

```shell
sudo apt install git
```

```shell
sudo apt install python3-pip
```

```
apt install python3-venv
```
## Tietokannan luonti
Aseta postgres-käyttäjän salasana
```
sudo passwd postgres
```
Vaihda käyttäjäksi postgres
```
sudo su postgres
```
Käynnistä SQL-tulkki
```
psql
```
Luo tietokanta varasto ja käyttäjä stockuser sekä määrittele käyttöoikeudet:
```
CREATE USER stockuser WITH PASSWORD 'Q2werty7';
CREATE DATABASE varasto;
ALTER DATABASE varasto OWNER TO stockuser;
GRANT ALL PRIVILEGES ON DATABASE varasto TO postgres;
```
Poistu tulkista ja palaa takaisin ensimmäiseksi käyttäjäksi:
```
\q
exit
```
## Repositorion kloonaus
Varmista, että olet ensimmäisenä käyttäjänä (janna) kotihakemistossa.
Koloonaa Githubista sovelluksen repositorio:
```
git clone https://github.com/dildorababaerova/varasto
```
Siirry varasto-hakemistoon:
```
cd varasto
```
## Virtuaaliympäristön luonti
Luo Python-virtuaaliympäristö:
```
python3 -m venv .venv
```
Aktivoi virtuaaliympäristö:
```
source .venv/bin/activate
```

``` 
pip install -r requirements.txt
```
## Migraatio
Avaa .env-tiedosto nano editorilla:
```
nano .env
```
Tee seuraavat tiedostoon seuraavat asetukset:
```
DB_NAME=varasto
DB_USER=stockuser
DB_PASSWORD=Q2werty7
DB_HOST=localhost
DB_PORT=5432
```
Venvin sisällä aja seuraava komento
```
python manage.py migrate
```
## Staattiset elementit
edelleen venvin sisällä 
```
python manage.py collectstatic
```

## Gunicorn asennus
```
pip install gunicorn
```
## Django
Asenna Django:
```
## Staattiset elementit

## Gunicorn-asennus

## Palveluiden automaattinen käynnistys

# NGINX-konfiguraatio
````