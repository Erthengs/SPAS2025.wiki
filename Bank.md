# Procedure Load_Bank_Transactions

## Functionality
Extracts bank transactions from csv banks that are downloaded from Banking environment, transforms the transactions and loads them into the table `bank`. It detect and handles different formats (comma seperated, semicolon separated) correctly.

It has the following functionality:
1. Check whether the file contains bank statements (using mapping file)
2. Determines the name of the bank and the csv-format
3. Checks whether the banks contains records that follows up on already imported statements.
4. Extracts the csv statements and stores them into the table `bank`, starting from next csv-record that is not yet imported
5. Insert the bank data into the SPAS database `bank`
 
## Mapping table
This mapping table contains a csv mapping from the Rabobank, but should be expandable for mapping of other banks as well 
|Table|Bank|Csv1|
|---|---|---|
|iban|Rabo|IBAN/BBAN|
|currency|Rabo|Munt|
|seqorder|Rabo|Volgnr|
|date|Rabo|Datum|
|credit|Rabo|Bedrag|if positive|
|debit|Rabo|Bedraf|if negative|
|name|Rabo|Naam tegenpartij|
|iban2|Rabo|Tegenrekening IBAN/BBAN|
|code|Rabo|Code|
|description|Rabo|"Batch ID","Omschrijving-1","Omschrijving-2","Omschrijving-3","Reden retour"|Concat, remove unnecesary spaces|
