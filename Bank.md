# Procedure Load_Bank_Transactions

Extracts bank transactions from csv banks that are downloaded from Banking environment, transforms the transactions and loads them into the table `bank`. It detect and handles different formats (comma seperated, semicolon separated) correctly.

It has the following functionality:
1. Check whether the file contains bank statements
2. Determines the name of the bank and the csv-format
3. Checks whether the banks contains records that follows up on already imported statements.
4. Extracts the csv statements and stores them into the table `bank`, starting from next csv-record that is not yet imported
 


