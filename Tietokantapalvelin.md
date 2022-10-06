# SQL Server
Verkkoon on asennettu tietokantapalvelin **DBserver1**, joka käyttää Microsoft SQL Server Standard 2019 tietokantamoottori.

Asennushakemisto: C:\Program Files\Microsoft SQL Server\
Instanssi: MSSQLSERVER
Järjestelmätietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA
Tavalliset tietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA
Tapahtumaloki: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA
Varmuuskopiot: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\BACKUP

Analysis service
Datahakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
Lokihakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log
Väliaikaishakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp
Varmuuskopiot: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup

Asennuksen initialisaatiotiedosto: C:\Program Files\Microsoft SQL Server\150\Setup Boostrap\Log\20220922_112529\ConfigurationFile.ini



## SQL Server -palvelutilit
Tietokantapalvelemien keskitettyä hallintaa varten luotiin seuraavat tunnukset:

| Name | Type |Description |
|---|---|---|
 DBAgent | User | Hallinta-agentti
 DBAnalysis | User | SQL Server Analysis Service |
 DBIntergration | User | SQL Integration Services (SIS) |
 DBServer | User | SQL Server Database engine |

Kaikkien tunnusten salasana on `Q2werty`

Palvelutunnukset voidaan luoda käyttämällä

| Name | Type | Description
|---|---|---|
DBAgent | User
DBAnalysis | User
DBIntegration | User 
DBServer | User

## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö 'SQLServe', joka sallii sisääntulevan liikenteen 'TPC'- portin '1433'.

| Name | Type | Desciption |
|---|---|---|
DBAgent User | Hallinta-agentti
DBAnalysis      User | SQL Server Analysis Service
DBIntegration   User | SQL Integration Services (SIS)
DBServer        User | SQL Server Database engine

Kaikkien palvelutunnusten salasana on 'Q2werty'

## Palomuuri
Tietokantapalvelimien paikalliseen palomuuriin on tehty sääntö `SQL Server`, joka sallii sisään tulevan liikenteen 'TPC' -portin '1433'.

|**Name** | SQL Server | **Group** | **Profile** | Domain | **Enable** | Yes | **Action**| Allow | **Overribe** | No | **Program** | Any | **Local Address** | Any | **Remote Address** | Any | **Protocol** | TCP | **Local Port** | 1433 | **Remote Port** | Any | **Authorized Users** | Any | **Authorized Computers** | Any | **Authorized Local Principals** | Any | **Local User Owner** | Any | **Application Package** | Any |
**SQL Server** | **Domain | Yes |  

Palomuurinsäänön asetukset

Name,Group,Profile,Enabled,Action,Override,Program,Local Address,Remote Address,Protocol,Local Port,Remote Port,Authorized Users,Authorized Computers,Authorized Local Principals,Local User Owner,Application Package,
SQL Server,,Domain,Yes,Allow,No,Any,Any,Any,TCP,1433,Any,Any,Any,Any,Any,Any,

**SQL Server protokollat**

Palvelimella on käytössä seuraavat protokollat

| **Protocol Name** | **Status**
|---|---|---|
Shared Memory | Enable
Named Pipes | Enable
TCP/IP | Enable

Management Studio ja muut asiakasohjelmistot käyttävät seuraavia protokollia:
|---|---|---|
|**Name** | **Order** | **Enabled** |
| Shared Memory | 1 | Enabled |
| TCP/IP | 2 | Enabled |
| Named Pipes | 3 | Enabled |
