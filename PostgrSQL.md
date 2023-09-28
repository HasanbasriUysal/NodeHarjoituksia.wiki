# Tietokantapalvelimen asennus

Tietokantapalvelimen perusasetukset ilmenevät seuraavasta taulukosta: 

| Asetus | Arvo |
|---|---|
Asennushakemisto | C:\Program Files\PostgreSQL\15
Datahakemisto | C:\Program Files\PostgreSQL\15\data
Pääkäyttäjätunnus | postgres
Pääkäyttäjän salasana |Q2werty
TCP-portti | 5432
Kansallistus | Finnish-Finland
Database Service | postgresql-x64-15
Command Line Tools Installation Directory | C:\Program Files\PostgreSQL\15
pgAdmin4 Installation Directory | C:\Program Files\PostgreSQL\15\pgAdmin 4
Stack Builder Installation Directory | C:\Program Files\PostgreSQL\15
.net-tietokanta-ajurin hakemisto | C:\Program Files (x86)\PostgreSQL\Npgsql
JDBC-tietokanta-ajurin hakemisto | C:\Program Files (x86)\PostgreSQL\pgJDBC
64 bit ODBC-tietokanta-ajurin hakemisto | C:\Program Files\PostgreSQL\psqlODBC
pgAgent-palvelun Windows-kayttajatunnus | postgres
pgAgent-palvelun salasana | Q2werty
PgBouncer-hakemisto | C:\Program Files\PgBouncer
PgBouncer-portti | 6432

## Suojausmuutokset
Windows-palomuuriin luotiin saantö, joka sallii TCP-liikenteen porttiin 5432. Se tallennettiin nimella PostgreSQL sisaan tulevan liikente saantöihin ( Inbound rules).
![Screenshot 2023-09-28 115333](https://github.com/HasanbasriUysal/NodeHarjoituksia/assets/122529625/fa1d99e4-c9aa-4756-bbf6-0a5a802268cc)
Valitse sisään tulevan liikenteen säännöt (1) ja luo uusi sääntö.

Sääntö kannattaa tehdä portille, jolloin mikä tahansa sovellus voi käyttää tietokantapalvelimen TCP-porttia.

![Screenshot 2023-09-28 115507](https://github.com/HasanbasriUysal/NodeHarjoituksia/assets/122529625/756a692d-aad8-4fcf-b719-7c52c670d92d)
Oletusasennuksena tehty palvelin kuuntelee TCP-porttia 5432

Salli yhteydet
![Screenshot 2023-09-28 115623](https://github.com/HasanbasriUysal/NodeHarjoituksia/assets/122529625/b2989fd9-1269-4713-9012-766e66f68c8c)
Määrittele, missä verkoissa yhteys sallitaan: 1. Kun kone on liitetty toimialueeseen, 2. yksityisissä verkoissa, kuten työryhmissä kotona tai työpaikalla, tai julkisissa verkoissa. Huomaa, että VMWarea käytettäessä saattaa käydä niin, että toimialueverkko (domain) voi muuttua yksityiseksi verkoksi (private) koneen sammuttamisen jälkeen. Tästä syystä kannattaa aina rastittaa vaihtoehdot 1 ja 2.

Paikallisen lahiverkon (192.168.196.x) koneiden liikennöinti  sallittiin lisäämällä `pg_hba.conf` ­-tiedostoon seuraava asetus:

```
# Allow connections from local network
host    all		all		192.168.196.0/24	scram-sha-256
```
Vanhemmissa versioissa saattaa olla tarpeen myös määritellä palvelin käyttämään kaikkia verkkokortteja. Tämä tehdään postgresql.conf-tiedostoon:
```
#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -

listen_addresses = '*'		# what IP address(es) to listen on;
					# comma-separated list of addresses;
					# defaults to 'localhost'; use '*' for all
					# (change requires restart)
port = 5432				# (change requires restart)
max_connections = 100			# (change requires restart)
#superuser_reserved_connections = 3	# (change requires restart)
```