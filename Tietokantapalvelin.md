# SQL Server
Verkkoon on asennettu tietokantapalvelin **DBserver1**, joka käyttää Microsoft SQL Server Standard 2019 tietokantamoottori.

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