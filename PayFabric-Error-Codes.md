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
|1016|AuthorizeNet|16|The transaction was not found.|The transaction ID sent in was properly formatted but the gateway had no record of the transaction.|
|1017|AuthorizeNet|17|The merchant does not accept this type of credit card.|The merchant was not configured to accept the credit card submitted in the transaction.|
|1018|AuthorizeNet|18|ACH transactions are not accepted by this merchant.|The merchant does not accept electronic checks.|
|1019|AuthorizeNet|19|An error occurred during processing. Please try again in 5 minutes.||
|1020|AuthorizeNet|20|An error occurred during processing. Please try again in 5 minutes.||
|1021|AuthorizeNet|21|An error occurred during processing. Please try again in 5 minutes.||
|1022|AuthorizeNet|22|An error occurred during processing. Please try again in 5 minutes.||
|1023|AuthorizeNet|23|An error occurred during processing. Please try again in 5 minutes.||
|1024|AuthorizeNet|24|The Nova Bank Number or Terminal ID is incorrect. Call Merchant Service Provider.||
|1025|AuthorizeNet|25|An error occurred during processing. Please try again in 5 minutes.||
|1026|AuthorizeNet|26|An error occurred during processing. Please try again in 5 minutes.||
|1027|AuthorizeNet|27|The transaction resulted in an AVS mismatch. The address provided does not match billing address of cardholder.||
|1028|AuthorizeNet|28|The merchant does not accept this type of credit card.|The Merchant ID at the processor was not configured to accept this card type.|
|1029|AuthorizeNet|29|The Paymentech identification numbers are incorrect. Call Merchant Service Provider.||
|1030|AuthorizeNet|30|The configuration with the processor is invalid. Call Merchant Service Provider.||
|1031|AuthorizeNet|31|The FDC Merchant ID or Terminal ID is incorrect. Call Merchant Service Provider.|The merchant was incorrectly set up at the processor.|
|1032|AuthorizeNet|32|This reason code is reserved or not applicable to this API.||
|1033|AuthorizeNet|33|FIELD cannot be left blank.|The word FIELD will be replaced by an actual field name. This error indicates that a field the merchant specified as required was not filled in. See the Form Fields section of the Merchant Integration Guide for details.|
|1034|AuthorizeNet|34|The VITAL identification numbers are incorrect. Call Merchant Service Provider.|The merchant was incorrectly set up at the processor.|
|1035|AuthorizeNet|35|An error occurred during processing. Call Merchant Service Provider.|The merchant was incorrectly set up at the processor.|

