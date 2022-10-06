# SQL Server
Verkkoon on asennettu tietokantapalvelin **DBserver1**, joka käyttää Microsoft SQL Server Standard 2019 tietokantamoottori.

![image](https://user-images.githubusercontent.com/77729495/194236375-132c5d7f-df4b-4959-947b-3e5c72b8aed7.png)


## SQL Server -palvelutilit
Tietokantapalvelemien keskitettyä hallintaa varten luotiin seuraavat työkalut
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
Tietokantapalvelimien paikalliseen palomuuriin on tehty sääntö 'SQL Server', joka sallii sisään tulevan liikenteen 'TPC' -portin '1433'.

Name | Group | Profile | Enable | Action | Overribe | Program | Local Address | Remote Address | Protocol | Local Port | Remote Port | Authorized
SQL Server | Domain | Yes |  

SQL Server |   |  Domain | Yes | Allow | No | Any | Any | Any  

Palomuurinsäänön asetukset

## SQL Server protokollat

Palvelimella on käytössä seuraavat protokollat:

| Protocol Name | Status |
|---|---|
Shared Memory | Enable
Named Pipes | Enable
TPC/IP | Enable
Named Pipes | Enable
Protocol Name | 