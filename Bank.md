# Procedure Load_Bank_Transactions

## Functionality
Extracts bank transactions from csv banks that are downloaded from Banking environment, transforms the transactions and loads them into the table `bank`. It detect and handles different formats (comma seperated, semicolon separated) correctly.

It has the following functionality:
1. Check whether the file contains bank statements (using mapping file)
2. Determines the name of the bank and the csv-format
3. Checks whether the banks contains records that follows up on already imported statements.
4. Extracts the csv statements and stores them into the table `bank`, starting from next csv-record that is not yet imported
 
## Mapping table

|Table|Bank|Csv1|
|---|---|---|
|iban|IBAN/BBAN||
|currency|Munt||
|seqorder|Volgnr||
|date|Datum||
|credit|Bedrag|if positive|
|debit|Bedraf|if negative|
|name|Naam tegenpartij||
|iban2|Tegenrekening IBAN/BBAN||
|code|Code||
|description|"Omschrijving-1","Omschrijving-2","Omschrijving-3","Reden retour"|Concat, remove double spacing|

||||


