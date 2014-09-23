| Code | Source | Source Error Code| Short Message | Long Message |
|-----|:------|:----------------|:----------------|:------|
|1000|PayFabric|1000|Generic Error|PayFabric generic error|
|1001|AuthorizeNet|1|This transaction has been approved.||
|1002|AuthorizeNet|2|This transaction has been declined.||
|1003|AuthorizeNet|3|This transaction has been declined.||
|1004|AuthorizeNet|4|This transaction has been declined.|The code returned from the processor indicating that the card used needs to be picked up.|
|1005|AuthorizeNet|5|A valid amount is required.|The value submitted in the amount field did not pass validation for a number.|
|1006|AuthorizeNet|6|The credit card number is invalid.||
|1007|AuthorizeNet|7|The credit card expiration date is invalid.|The format of the date submitted was incorrect.|
|1008|AuthorizeNet|8|The credit card has expired.||
|1009|AuthorizeNet|9|The ABA code is invalid.|The value submitted in the x_bank_aba_code field did not pass validation or was not for a valid financial institution.|
|1010|AuthorizeNet|10|The account number is invalid.|The value submitted in the x_bank_acct_num field did not pass validation.|
|1011|AuthorizeNet|11|A duplicate transaction has been submitted.|A transaction with identical amount and credit card information was submitted two minutes prior.|
|1012|AuthorizeNet|12|An authorization code is required but not present.|A transaction that required x_auth_code to be present was submitted without a value.|
|1013|AuthorizeNet|13|The merchant API Login ID is invalid or the account is inactive.||
|1014|AuthorizeNet|14|The Referrer or Relay Response URL is invalid.|The Relay Response or Referrer URL does not match the merchant’s configured value(s) or is absent. Applicable only to SIM and WebLink APIs.|
|1015|AuthorizeNet|15|The transaction ID is invalid.|The transaction ID value is non-numeric or was not present for a transaction that requires it (i.e., VOID, PRIOR_AUTH_CAPTURE, and CREDIT).|
