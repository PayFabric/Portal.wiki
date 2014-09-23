| Code | Source | Source Error Code| Short Message | Long Message |
| -----|:------|:----------------|:----------------|:------|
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
|1036|AuthorizeNet|36|The authorization was approved, but settlement failed.||
|1037|AuthorizeNet|37|The credit card number is invalid.||
|1038|AuthorizeNet|38|The Global Payment System identification numbers are incorrect. Call Merchant Service Provider.|The merchant was incorrectly set up at the processor.|
|1039|AuthorizeNet|40|This transaction must be encrypted.||
|1040|AuthorizeNet|41|This transaction has been declined.|Only merchants set up for the FraudScreen.Net service would receive this decline. This code will be returned if a given transaction’s fraud score is higher than the threshold set by the merchant.|
|1041|AuthorizeNet|43|The merchant was incorrectly set up at the processor. Call your Merchant Service Provider.|The merchant was incorrectly set up at the processor.|
|1042|AuthorizeNet|44|This transaction has been declined.|The card code submitted with the transaction did not match the card code on file at the card issuing bank and the transaction was declined.|
|1043|AuthorizeNet|45|This transaction has been declined.|This error would be returned if the transaction received a code from the processor that matched the rejection criteria set by the merchant for both the AVS and Card Code filters.|
|1044|AuthorizeNet|46|Your session has expired or does not exist. You must log in to continue working.||
|1045|AuthorizeNet|47|The amount requested for settlement may not be greater than the original amount authorized.|This occurs if the merchant tries to capture funds greater than the amount of the original authorization-only transaction.|
|1046|AuthorizeNet|48|This processor does not accept partial reversals.|The merchant attempted to settle for less than the originally authorized amount.|
|1047|AuthorizeNet|49|A transaction amount greater than $[amount] will not be accepted.|The transaction amount submitted was greater than the maximum amount allowed.|
|1048|AuthorizeNet|50|This transaction is awaiting settlement and cannot be refunded.|Credits or refunds can only be performed against settled transactions. The transaction against which the credit/refund was submitted has not been settled, so a credit cannot be issued.|
|1049|AuthorizeNet|51|The sum of all credits against this transaction is greater than the original transaction amount.||
|1050|AuthorizeNet|52|The transaction was authorized, but the client could not be notified; the transaction will not be settled.||
|1051|AuthorizeNet|53|The transaction type was invalid for ACH transactions.|If x_method = ECHECK, x_type cannot be set to CAPTURE_ONLY.|
|1052|AuthorizeNet|54|The referenced transaction does not meet the criteria for issuing a credit.||
|1053|AuthorizeNet|55|The sum of credits against the referenced transaction would exceed the original debit amount.|The transaction is rejected if the sum of this credit and prior credits exceeds the original debit amount|
|1054|AuthorizeNet|56|This merchant accepts ACH transactions only; no credit card transactions are accepted.|The merchant processes eCheck.Net transactions only and does not accept credit cards.|
|1055|AuthorizeNet|57|An error occurred in processing. Please try again in 5 minutes.||
|1056|AuthorizeNet|58|An error occurred in processing. Please try again in 5 minutes.||
|1057|AuthorizeNet|59|An error occurred in processing. Please try again in 5 minutes.||
|1058|AuthorizeNet|60|An error occurred in processing. Please try again in 5 minutes.||
|1059|AuthorizeNet|61|An error occurred in processing. Please try again in 5 minutes.||
|1060|AuthorizeNet|62|An error occurred in processing. Please try again in 5 minutes.||
|1061|AuthorizeNet|63|An error occurred in processing. Please try again in 5 minutes.||
|1062|AuthorizeNet|65|This transaction has been declined.|The transaction was declined because the merchant configured their account through the Merchant Interface to reject transactions with certain values for a Card Code mismatch.|
|1063|AuthorizeNet|66|This transaction cannot be accepted for processing.|The transaction did not meet gateway security guidelines.|
|1064|AuthorizeNet|68|The version parameter is invalid.|The value submitted in x_version was invalid.|
|1065|AuthorizeNet|69|The transaction type is invalid.|The value submitted in x_type was invalid.|
|1066|AuthorizeNet|70|The transaction method is invalid.|The value submitted in x_method was invalid.|
|1067|AuthorizeNet|71|The bank account type is invalid.|The value submitted in x_bank_acct_type was invalid.|
|1068|AuthorizeNet|72|The authorization code is invalid.|The value submitted in x_auth_code was more than six characters in length.|
|1069|AuthorizeNet|73|The driver’s license date of birth is invalid.|The format of the value submitted in x_drivers_license_dob was invalid.|
|1070|AuthorizeNet|74|The duty amount is invalid.|The value submitted in x_duty failed format validation.|
|1071|AuthorizeNet|75|The freight amount is invalid.|The value submitted in x_freight failed format validation.|
|1072|AuthorizeNet|76|The tax amount is invalid.|The value submitted in x_tax failed format validation.|
|1073|AuthorizeNet|77|The SSN or tax ID is invalid.|The value submitted in x_customer_tax_id failed validation.|
|1074|AuthorizeNet|78|The Card Code (CVV2/CVC2/CID) is invalid.|The value submitted in x_card_code failed format validation.|
|1075|AuthorizeNet|79|The driver’s license number is invalid.|The value submitted in x_drivers_license_num failed format validation.|
|1076|AuthorizeNet|80|The driver’s license state is invalid.|The value submitted in x_drivers_license_state failed format validation.|
|1077|AuthorizeNet|81|The requested form type is invalid.|The merchant requested an integration method not compatible with the AIM API.|
|1078|AuthorizeNet|82|Scripts are only supported in version 2.5.|The system no longer supports version 2.5; requests cannot be posted to scripts.|
|1079|AuthorizeNet|83|The requested script is either invalid or no longer supported.|The system no longer supports version 2.5; requests cannot be posted to scripts.|
|1080|AuthorizeNet|84|This reason code is reserved or not applicable to this API.||
|1081|AuthorizeNet|85|This reason code is reserved or not applicable to this API.||
|1082|AuthorizeNet|86|This reason code is reserved or not applicable to this API.||
|1083|AuthorizeNet|87|This reason code is reserved or not applicable to this API.||
|1084|AuthorizeNet|88|This reason code is reserved or not applicable to this API.||
|1085|AuthorizeNet|89|This reason code is reserved or not applicable to this API.||
|1086|AuthorizeNet|90|This reason code is reserved or not applicable to this API.||
|1087|AuthorizeNet|91|Version 2.5 is no longer supported.||
|1088|AuthorizeNet|92|The gateway no longer supports the requested method of integration.||
|1089|AuthorizeNet|97|This transaction cannot be accepted.|Applicable only to SIM API. Fingerprints are valid only for a short period of time. If the fingerprint is more than one hour old or more than 15 minutes into the future, it will be rejected. This code indicates that the transaction fingerprint has expired|
|1090|AuthorizeNet|98|This transaction cannot be accepted.|Applicable only to SIM API. The transaction fingerprint has already been used.|
|1091|AuthorizeNet|99|This transaction cannot be accepted.|Applicable only to SIM API. The server-generated fingerprint does not match the merchant-specified fingerprint in the x_fp_hash field.|
|1092|AuthorizeNet|100|The eCheck.Net type is invalid.|Applicable only to eCheck.Net. The value specified in the x_echeck_type field is invalid.|
|1093|AuthorizeNet|101|The given name on the account and/or the account type does not match the actual account.|Applicable only to eCheck.Net. The specified name on the account and/or the account type do not match the NOC record for this account.|
|1094|AuthorizeNet|102|This request cannot be accepted.|A password or Transaction Key was submitted with this WebLink request. This is a high security risk.|
|1095|AuthorizeNet|103|This transaction cannot be accepted.|A valid fingerprint, Transaction Key, or password is required for this transaction.|
|1096|AuthorizeNet|104|This transaction is currently under review.|Applicable only to eCheck.Net. The value submitted for country failed validation.|
|1097|AuthorizeNet|105|This transaction is currently under review.|Applicable only to eCheck.Net. The values submitted for city and country failed validation.|
|1098|AuthorizeNet|106|This transaction is currently under review.|Applicable only to eCheck.Net. The value submitted for company failed validation.|
|1099|AuthorizeNet|107|This transaction is currently under review.|Applicable only to eCheck.Net. The value submitted for bank account name failed validation.|
|1100|AuthorizeNet|108|This transaction is currently under review.|Applicable only to eCheck.Net. The values submitted for first name and last name failed validation.|
|1101|AuthorizeNet|109|This transaction is currently under review.|Applicable only to eCheck.Net. The values submitted for first name and last name failed validation.|
|1102|AuthorizeNet|110|This transaction is currently under review.|Applicable only to eCheck.Net. The value submitted for bank account name does not contain valid characters.|
|1103|AuthorizeNet|116|The authentication indicator is invalid.|This error applies only to Verified by Visa and MasterCard SecureCode transactions. The ECI value for a Visa transaction; or the UCAF indicator for a MasterCard transaction submitted in the x_authentication_indicator field is invalid.|
|1104|AuthorizeNet|117|The cardholder authentication value is invalid.|This error applies only to Verified by Visa and MasterCard SecureCode transactions. The CAVV for a Visa transaction; or the AVV/UCAF for a MasterCard transaction is invalid.|
|1105|AuthorizeNet|118|The combination of authentication indicator and cardholder authentication value is invalid.|This error applies only to Verified by Visa and MasterCard SecureCode transactions. The combination of authentication indicator and cardholder authentication value for a Visa or MasterCard transaction is invalid. For more information, see theCardholder Au|
|1106|AuthorizeNet|119|Transactions having cardholder authentication values cannot be marked as recurring.|This error applies only to Verified by Visa and MasterCard SecureCode transactions. Transactions submitted with a value in x_authentication_indicator andx_recurring_billing=YES will be rejected.|
|1107|AuthorizeNet|120|An error occurred during processing. Please try again.|The system-generated void for the original timed-out transaction failed. (The original transaction timed out while waiting for a response from the authorizer.)|
|1108|AuthorizeNet|121|An error occurred during processing. Please try again.|The system-generated void for the original errored transaction failed. (The original transaction experienced a database error.)|
|1109|AuthorizeNet|122|An error occurred during processing. Please try again.|The system-generated void for the original errored transaction failed. (The original transaction experienced a processing error.)|
|1110|AuthorizeNet|123|This account has not been given the permission(s) required for this request.|The transaction request must include the API Login ID associated with the payment gateway account.|
|1111|AuthorizeNet|127|The transaction resulted in an AVS mismatch. The address provided does not match billing address of cardholder.|The system-generated void for the original AVS-rejected transaction failed.|
|1112|AuthorizeNet|128|This transaction cannot be processed.|The customer’s financial institution does not currently allow transactions for this account.|
|1113|AuthorizeNet|130|This payment gateway account has been closed.|IFT: The payment gateway account status is Blacklisted.|
|1114|AuthorizeNet|131|This transaction cannot be accepted at this time.|IFT: The payment gateway account status is Suspended-STA.|
|1115|AuthorizeNet|132|This transaction cannot be accepted at this time.|IFT: The payment gateway account status is Suspended-Blacklist.|
|1116|AuthorizeNet|141|This transaction has been declined.|The system-generated void for the original FraudScreen-rejected transaction failed.|
|1117|AuthorizeNet|145|This transaction has been declined.|The system-generated void for the original card code-rejected and AVS-rejected transaction failed.|
|1118|AuthorizeNet|152|The transaction was authorized, but the client could not be notified; the transaction will not be settled.|The system-generated void for the original transaction failed. The response for the original transaction could not be communicated to the client.|
|1119|AuthorizeNet|165|This transaction has been declined.|The system-generated void for the original card code-rejected transaction failed.|
|1120|AuthorizeNet|170|An error occurred during processing. Please contact the merchant.|Concord EFS – Provisioning at the processor has not been completed.|
|1121|AuthorizeNet|171|An error occurred during processing. Please contact the merchant.|Concord EFS—This request is invalid.|
|1122|AuthorizeNet|172|An error occurred during processing. Please contact the merchant.|Concord EFS—The store ID is invalid.|
|1123|AuthorizeNet|173|An error occurred during processing. Please contact the merchant.|Concord EFS—The store key is invalid.|
|1124|AuthorizeNet|174|The transaction type is invalid. Please contact the merchant.|Concord EFS—This transaction type is not accepted by the processor.|
|1125|AuthorizeNet|175|The processor does not allow voiding of credits.|Concord EFS—This transaction is not allowed. The Concord EFS processing platform does not support voiding credit transactions. Debit the credit card instead of voiding the credit.|
|1126|AuthorizeNet|180|An error occurred during processing. Please try again.|The processor response format is invalid.|
|1127|AuthorizeNet|181|An error occurred during processing. Please try again.|The system-generated void for the original invalid transaction failed. (The original transaction included an invalid processor response format.)|
|1128|AuthorizeNet|185|This reason code is reserved or not applicable to this API.||
|1129|AuthorizeNet|193|The transaction is currently under review.|The transaction was placed under review by the risk management system.|
|1130|AuthorizeNet|200|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The credit card number is invalid.|
|1131|AuthorizeNet|201|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The expiration date is invalid.|
|1132|AuthorizeNet|202|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The transaction type is invalid.|
|1133|AuthorizeNet|203|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The value submitted in the amount field is invalid.|
|1134|AuthorizeNet|204|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The department code is invalid.|
|1135|AuthorizeNet|205|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The value submitted in the merchant number field is invalid.|
|1136|AuthorizeNet|206|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The merchant is not on file.|
|1137|AuthorizeNet|207|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The merchant account is closed.|
|1138|AuthorizeNet|208|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The merchant is not on file.|
|1139|AuthorizeNet|209|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. Communication with the processor could not be established.|
|1140|AuthorizeNet|210|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The merchant type is incorrect.|
|1141|AuthorizeNet|211|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The cardholder is not on file.|
|1142|AuthorizeNet|212|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The bank configuration is not on file|
|1143|AuthorizeNet|213|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The merchant assessment code is incorrect.|
|1144|AuthorizeNet|214|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. This function is currently unavailable.|
|1145|AuthorizeNet|215|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The encrypted PIN field format is invalid.|
|1146|AuthorizeNet|216|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The ATM term ID is invalid.|
|1147|AuthorizeNet|217|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. This transaction experienced a general message format problem.|
|1148|AuthorizeNet|218|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The PIN block format or PIN availability value is invalid.|
|1149|AuthorizeNet|219|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The ETC void is unmatched.|
|1150|AuthorizeNet|220|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The primary CPU is not available.|
|1151|AuthorizeNet|221|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. The SE number is invalid.|
|1152|AuthorizeNet|222|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. Duplicate auth request (from INAS).|
|1153|AuthorizeNet|223|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. This transaction experienced an unspecified error.|
|1154|AuthorizeNet|224|This transaction has been declined.|This error code applies only to merchants on FDC Omaha. Re-enter the transaction.|
|1155|AuthorizeNet|243|Recurring billing is not allowed for this eCheck.Net type.|The combination of values submitted for x_recurring_billing and x_echeck_type is not allowed.|
|1156|AuthorizeNet|244|This eCheck.Net type is not allowed for this Bank Account Type.|The combination of values submitted for x_bank_acct_type and x_echeck_type is not allowed.|
|1157|AuthorizeNet|245|This eCheck.Net type is not allowed when using the payment gateway hosted payment form.|The value submitted for x_echeck_type is not allowed when using the payment gateway hosted payment form.|
|1158|AuthorizeNet|246|This eCheck.Net type is not allowed.|The merchant’s payment gateway account is not enabled to submit the eCheck.Net type.|
|1159|AuthorizeNet|247|This eCheck.Net type is not allowed.|The combination of values submitted for x_type and x_echeck_type is not allowed.|
|1160|AuthorizeNet|248|The check number is invalid.|Invalid check number. Check number is limited to15 alphanumeric characters.|
|1161|AuthorizeNet|250|This transaction has been declined.|This transaction was submitted from a blocked IP address.|
|1162|AuthorizeNet|251|This transaction has been declined.|The transaction was declined as a result of triggering a Fraud Detection Suite filter.|
|1163|AuthorizeNet|252|Your order has been received. Thank you for your business!|The transaction was accepted, but is being held for merchant review. The merchant can customize the customer response in the Merchant Interface.|
|1164|AuthorizeNet|253|Your order has been received. Thank you for your business!|The transaction was accepted and was authorized, but is being held for merchant review. The merchant can customize the customer response in the Merchant Interface.|
|1165|AuthorizeNet|254|Your transaction has been declined.|The transaction was declined after manual review.|
|1166|AuthorizeNet|261|An error occurred during processing. Please try again.|The transaction experienced an error during sensitive data encryption and was not processed. Try again.|
|1167|AuthorizeNet|270|The line item [item number] is invalid.|A value submitted in x_line_item for the item referenced is invalid.|
|1168|AuthorizeNet|271|The number of line items submitted is not allowed. A maximum of 30 line items can be submitted.|The number of line items submitted exceeds the allowed maximum of 30.|
|1169|AuthorizeNet|288|Merchant is not registered as a Cardholder Authentication participant. This transaction cannot be accepted.|The merchant has not indicated participation in any Cardholder Authentication Programs in the Merchant Interface.|
|1170|AuthorizeNet|289|This processor does not accept zero dollar authorization for this card type.|Your credit card processing service does not yet accept zero dollar authorizations for Visa credit cards. You can find your credit card processor listed on your merchant profile.|
|1171|AuthorizeNet|290|One or more required AVS values for zero dollar authorization were not submitted.|When submitting authorization requests for Visa, you must enter the address and zip code fields.|
|1172|AuthorizeNet|295|The amount of this request was only partially approved on the given prepaid card. Additional payments are required to complete the balance of this transaction.|The merchant must have partial authorization enabled in the Merchant Interface in order to receive this error.|
|1173|AuthorizeNet|296|The specified SplitTenderId is not valid.||
|1174|AuthorizeNet|297|A Transaction ID and a Split Tender ID cannot both be used in a single transaction request.||
|1175|AuthorizeNet|300|The device ID is invalid.|The value submitted for x_device_id is invalid.|
|1176|AuthorizeNet|301|The device batch ID is invalid.|The value submitted for x_device_batch_id is invalid.|
|1177|AuthorizeNet|302|The reversal flag is invalid.|The value submitted for x_reversal is invalid.|
|1178|AuthorizeNet|303|The device batch is full. Please close the batch.|The current device batch must be closed manually from the POS device.|
|1179|AuthorizeNet|304|The original transaction is in a closed batch.|The original transaction has been settled and cannot be reversed.|
|1180|AuthorizeNet|305|The merchant is configured for auto-close.|This merchant is configured for auto-close and cannot manually close batches.|
|1181|AuthorizeNet|306|The batch is already closed.|The batch is already closed.|
|1182|AuthorizeNet|307|The reversal was processed successfully.|The reversal was processed successfully.|
|1183|AuthorizeNet|308|Original transaction for reversal not found.|The transaction submitted for reversal was not found.|
|1184|AuthorizeNet|309|The device has been disabled.|The device has been disabled.|
|1185|AuthorizeNet|310|This transaction has already been voided.|This transaction has already been voided.|
|1186|AuthorizeNet|311|This transaction has already been captured|This transaction has already been captured.|
|1187|AuthorizeNet|315|The credit card number is invalid.|This is a processor-issued decline.|
|1188|AuthorizeNet|316|The credit card expiration date is invalid.|This is a processor-issued decline.|
|1189|AuthorizeNet|317|The credit card has expired.|This is a processor-issued decline.|
|1190|AuthorizeNet|318|A duplicate transaction has been submitted.|This is a processor-issued decline.|
|1191|AuthorizeNet|319|The transaction cannot be found.|This is a processor-issued decline.|
|1192|Litle|100|Processing Network Unavailable|There is a problem with the card network. Contact the network for more information.|
|1193|Litle|101|Issuer Unavailable|There is a problem with the issuer network. Please contact the issuing bank.|
|1194|Litle|102|Re-submit Transaction|There is a temporary problem with your submission. Please re-submit the transaction.|
|1195|Litle|110|Insufficient Funds|The card does not have enough funds to cover the transaction.|
|1196|Litle|111|Authorization amount has already been depleted|The total amount of the original Authorization has been used.|
|1197|Litle|120|Call Issuer|There is an unspecified problem, contact the issuing bank.|
|1198|Litle|121|Call AMEX|There is an unspecified problem; contact AMEX.|
|1199|Litle|122|Call Diners Club|There is an unspecified problem; contact Diners Club.|
|1200|Litle|123|Call Discover|There is an unspecified problem; contact Discover.|
|1201|Litle|124|Call JBS|There is an unspecified problem; contact JBS.|
|1202|Litle|125|Call Visa/MasterCard|There is an unspecified problem; contact Visa or MasterCard.|
|1203|Litle|126|Call Issuer - Update Cardholder Data|Some data is out of date; contact the issuer to update this information.|
|1204|Litle|127|Exceeds Approval Amount Limit|This transaction exceeds the daily approval limit for the card.|
|1205|Litle|130|Call Indicated Number|There is an unspecified problem; contact the phone number provided.|
|1206|Litle|140|Update Cardholder Data|Cardholder data is incorrect; contact the issuing bank.|
|1207|Litle|191|The merchant is not registered in the update program.|This is an Account Updater response indicating a set-up problem that must be resolved prior to submitting another request file. Escalate this to your Litle Relationship Manager.|
|1208|Litle|192|Merchant not certified/enabled for IIAS|Your organization is not certified or enabled for IIAS/FSA transactions.|
|1209|Litle|301|Invalid Account Number|The account number is not valid; contact the cardholder to confirm information or inquire about another form of payment.|
|1210|Litle|302|Account Number Does Not Match Payment Type|The payment type was selected as one card type (e.g. Visa), but the card number indicates a different card type (e.g. MasterCard).|
|1211|Litle|303|Pick Up Card|This is a card present response, but in a card not present environment. Do not process the transaction and contact the issuing bank.|
|1212|Litle|304|Lost/Stolen Card|The card has been designated as lost or stolen; contact the issuing bank.|
|1213|Litle|305|Expired Card|The card is expired.|
|1214|Litle|306|Authorization has expired; no need to reverse|The original Authorization is no longer valid, because it has expired. You can not perform an Authorization Reversal for an expired Authorization.|
|1215|Litle|307|Restricted Card|The card has a restriction preventing approval for this transaction. Please contact the issuing bank for a specific reason.|
|1216|Litle|308|Restricted Card - Chargeback|The card has a restriction preventing approval if there are any chargebacks against it.|
|1217|Litle|309|Restricted Card - Prepaid Card Filtering Service|This transaction is being declined due the operation of the Litle Prepaid Card Filtering service.|
|1218|Litle|310|Invalid track data|The track data is not valid.|
|1219|Litle|311|Deposit is already referenced by a chargeback|The deposit is already referenced by a chargeback; therefore, a refund cannot be processed against the original transaction.|
|1220|Litle|312|Restricted Card - International Card Filtering Service|This transaction is being declined due the operation of the Litle International Card Filtering Service.|
|1221|Litle|315|Restricted Card - Auth Fraud Velocity Filtering Service|This transaction is being declined due the operation of the Litle Auth Fraud Velocity Filtering Service.|
|1222|Litle|316|Automatic Refund Already Issued|This refund transaction is a duplicate for one already processed automatically by the Litle Fraud Chargeback Prevention Service (FCPS).|
|1223|Litle|320|Invalid Expiration Date|The expiration date is invalid|
|1224|Litle|322|Invalid Transaction|The transaction is not permitted; contact the issuing bank.|
|1225|Litle|323|No such issuer|The card number references an issuer that does not exist. Do not process the transaction.|
|1226|Litle|324|Invalid Pin|The PIN provided is invalid.|
|1227|Litle|325|Transaction not allowed at terminal|The transaction is not permitted; contact the issuing bank.|
|1228|Litle|326|Exceeds number of PIN entries|(Referring to a debit card) The incorrect PIN has been entered excessively and the card is locked.|
|1229|Litle|327|Cardholder transaction not permitted|Merchant does not allow that card type or specific transaction.|
|1230|Litle|328|Cardholder requested that recurring or installment payment be stopped|Recurring/Installment Payments no longer accepted by the card issuing bank.|
|1231|Litle|330|Invalid Payment Type|This payment type is not accepted by the issuer.|
|1232|Litle|335|This method of payment does not support authorization reversals|You can not perform an Authorization Reversal transaction for this payment type.|
|1233|Litle|336|Reversal amount does not match Authorization amount.|For a merchant initiated reversal against an American Express authorization, the reversal amount must match the authorization amount exactly.|
|1234|Litle|340|Invalid Amount|The transaction amount is invalid (too high or too low). For example, less than 0 for an authorization, or less than .01 for other payment types.|
|1235|Litle|341|Invalid Healthcare Amounts|The amount submitted with this FSA/Healthcare transaction is invalid. The FSA amount must be greater than 0, and cannot be greater than the transaction amount.|
|1236|Litle|346|Invalid billing descriptor prefix|The billing descriptor prefix submitted is not valid.|
|1237|Litle|347|Invalid billing descriptor|The billing descriptor is not valid because you are not authorized to send transactions with custom billing fields.|
|1238|Litle|349|Do Not Honor|The issuing bank has put a temporary hold on the card.|
|1239|Litle|350|Generic Decline|There is an unspecified problem; contact the issuing bank for more details. Note: This code can be a hard or soft decline, depending on the method of payment, and other variables.|
|1240|Litle|351|Decline - Request Positive ID|Card Present transaction that requires a picture ID match.|
|1241|Litle|352|Decline CVV2/CID Fail|The CVV2/CID is invalid.|
|1242|Litle|354|3-D Secure transaction not supported by merchant|You are not certified to submit 3-D Secure transactions.|
|1243|Litle|356|Invalid purchase level III, the transaction contained bad or missing data|Submitted Level III data is bad or missing.|
|1244|Litle|357|Missing healthcareIIAS tag for an FSA transaction|The FSA Transactions submitted does not contain the data element.|
|1245|Litle|360|No transaction found with specified litleTxnId|There were no transactions found with the specified litleTxnId.|
|1246|Litle|361|Authorization no longer available|The authorization for this transaction is no longer available; the authorization has already been consumed by another capture.|
|1247|Litle|362|Transaction Not Voided - Already Settled|This transaction cannot be voided; it has already been delivered.|
|1248|Litle|363|Auto-void on refund|This transaction (both capture and refund) has been voided.|
|1249|Litle|364|Invalid Account Number - original or NOC updated eCheck account required|The submitted account number is invalid. Confirm the original account number or check NOC for new account number.|
|1250|Litle|365|Total credit amount exceeds capture amount|The amount of the credit is greater than the capture, or the amount of this credit plus other credits already referencing this capture are greater than the capture amount.|
|1251|Litle|366|Exceed the threshold for sending redeposits|NACHA rules allow two redeposit attempts within 180 days of the settlement date of the initial deposit attempt. This threshold has been exceeded.|
|1252|Litle|367|Deposit has not been returned for insufficient/non-sufficient funds|NACHA rules only allow redeposit attempts against deposits returned for Insufficient or Uncollected Funds.|
|1253|Litle|368|Invalid check number|The check number is invalid.|
|1254|Litle|369|Redeposit against invalid transaction type|The redeposit attempted against an invalid transaction type.|
|1255|Litle|370|Internal System Error - Call Litle|There is a problem with the Litle System. Contact support@litle.com.|
|1256|Litle|372|Soft Decline - Auto Recycling In Progress|The transaction was intercepted because it is being auto recycled by the Recycling Engine.|
|1257|Litle|373|Hard Decline - Auto Recycling Complete|The transaction was intercepted because auto recycling has completed with a final decline.|
|1258|Litle|500|The account number was changed|An Account Updater response indicating the Account Number changed from the original number.|
|1259|Litle|501|The account was closed|An Account Updater response indicating the account was closed. Contact the cardholder directly for updated information.|
|1260|Litle|502|The expiration date was changed|An Account Updater response indicating the Expiration date for the card has changed.|
|1261|Litle|503|The issuing bank does not participate in the update program|An Account Updater response indicating the issuing bank does not participate in the update program|
|1262|Litle|504|Contact the cardholder for updated information|An Account Updater response indicating you should contact the cardholder directly for updated information.|
|1263|Litle|505|No match found|An Account Updater response indicating no match was found in the updated information.|
|1264|Litle|506|No changes found|An Account Updater response indicating there have been no changes to the account information.|
|1265|Litle|601|Soft Decline - Primary Funding Source Failed|A PayPal response indicating the transaction failed due to an issue with primary funding source (e.g. expired Card, insufficient funds, etc.).|
|1266|Litle|602|Soft Decline - Buyer has alternate funding source|A PayPal response indicating the merchant may resubmit the transaction immediately, and the use of an alternate funding source will be attempted.|
|1267|Litle|610|Hard Decline - Invalid Billing Agreement Id|A PayPal response indicating the Billing Agreement ID is invalid.|
|1268|Litle|611|Hard Decline - Primary Funding Source Failed|A PayPal response indicating the issuer is unavailable.|
|1269|Litle|612|Hard Decline - Issue with Paypal Account|A PayPal response indicating the transaction failed due to an issue with the buyer account.|
|1270|Litle|613|Hard Decline - PayPal authorization ID missing|A PayPal response indicating the need to correct the authorization ID before resubmitting.|
|1271|Litle|614|Hard Decline - confirmed email address is not available|A PayPal response indicating your account is configured to decline transactions without a confirmed address. request another payment method or contact support@litle.com to modify your account settings.|
|1272|Litle|615|Hard Decline - PayPal buyer account denied|A PayPal response indicating account unauthorized payment risk.|
|1273|Litle|616|Hard Decline - PayPal buyer account restricted|A PayPal response indicating PayPal is unable to process the payment. Buyer should contact PayPal with questions.|
|1274|Litle|617|Hard Decline - PayPal order has been voided, expired, or completed|A PayPal response indicating no further authorizations/captures can be processed against this order. A new order must be created.|
|1275|Litle|618|Hard Decline - issue with PayPal refund|A PayPal response indicating one of these potential refund related issues: duplicate partial refund must be less than or equal to original or remaining amount, past time limit, not allowed for transaction type, consumer account locked/inactive, or complai|
|1276|Litle|619|Hard Decline - PayPal credentials issue|A PayPal response indicating you do not have permissions to make this API call.|
|1277|Litle|620|Hard Decline - PayPal authorization voided or expired|A PayPal response indicating you cannot capture against this authorization. You need to perform a brand new authorization for the transaction.|
|1278|Litle|621|Hard Decline - required PayPal parameter missing|A PayPal response indicating missing parameters are required. Contact support@litle.com for specific details.|
|1279|Litle|622|Hard Decline - PayPal transaction ID or auth ID is invalid|A PayPal response indicating the need to check the validity of the authorization ID prior to reattempting the transaction.|
|1280|Litle|623|Hard Decline - Exceeded maximum number of PayPal authorization attempts|A PayPal response indicating you should capture against a previous authorization.|
|1281|Litle|624|Hard Decline - Transaction amount exceeds merchant’s PayPal account limit.|A PayPal response indicating the transaction amount exceeds the merchant’s account limit. Contact support@litle.com to modify your account settings.|
|1282|Litle|625|Hard Decline - PayPal funding sources unavailable.|A PayPal response indicating the buyer needs to add another funding sources to their account.|
|1283|Litle|626|Hard Decline - issue with PayPal primary funding source.|A PayPal response indicating there are issues with the buyer’s primary funding source.|
|1284|Litle|627|Hard Decline - PayPal profile does not allow this transaction type.|Contact Litle to adjust your PayPal merchant profile preferences.|
|1285|Litle|628|Internal System Error with PayPal - Contact Litle|There is a problem with Litle’s username and password. Contact support@litle.com.|
|1286|Litle|629|Hard Decline - Contact PayPal consumer for another payment method|A PayPal response indicating you should contact the consumer for another payment method.|
|1287|Litle|701|Under 18 years old|A Bill Me Later (BML) response indicating the customer is under 18 years of age based upon the date of birth.|
|1288|Litle|702|Bill to outside USA|A BML response indicating the billing address is outside the United States.|
|1289|Litle|703|Bill to address is not equal to ship to address|A BML response indicating that the billing address does not match the shipping address.|
|1290|Litle|704|Declined, foreign currency, must be USD|A BML response indicating the transaction is declined, because it is not in US dollars.|
|1291|Litle|705|On negative file|A BML response indicating the account is on the negative file.|
|1292|Litle|706|Blocked agreement|A BML response indicating a blocked agreement account status.|
|1293|Litle|707|Insufficient buying power|A BML response indicating that the account holder does not have sufficient credit available for the transaction amount.|
|1294|Litle|708|Invalid Data|A BML response indicating that there are one or more problems with the submitted data.|
|1295|Litle|709|Invalid Data - data elements missing|A BML response indicating one or more required data elements are missing.|
|1296|Litle|710|Invalid Data - data format error|A BML response indicating that some data was formatted incorrectly.|
|1297|Litle|711|Invalid Data - Invalid T&C version|A BML response indicating the T&C version is invalid.|
|1298|Litle|712|Duplicate transaction|A BML response indicating that the transaction is a duplicate.|
|1299|Litle|713|Verify billing address|A BML response indicating that you should verify the billing address.|
|1300|Litle|714|Inactive Account|A BML response indicating the customer account is inactive.|
|1301|Litle|716|Invalid Auth|A BML response indicating that the referenced authorization is invalid.|
|1302|Litle|717|Authorization already exists for the order|A BML response indicating that an authorization already exists for the transaction.|
|1303|Litle|801|Account number was successfully registered|The card number was successfully registered and a token number was returned.|
|1304|Litle|802|Account number was previously registered|The card number was previously registered for tokenization.|
|1305|Litle|820|Credit card number was invalid|The card number submitted for tokenization is invalid.|
|1306|Litle|821|Merchant is not authorized for tokens|Your organization is not authorized to use tokens.|
|1307|Litle|822|Token was not found|The token number submitted with this transaction was not found.|
|1308|Litle|850|Tax Billing only allowed for MCC 9311|Tax Billing elements are allowed only for MCC 9311.|
|1309|Litle|851|Incomplete Tax Billing|Missing taxType element|
|1310|Litle|877|Invalid Pay Page Registration Id|A Pay Page response indicating that the Pay Page Registration ID submitted is invalid.|
|1311|Litle|878|Expired Pay Page Registration Id|A Pay Page response indicating that the Pay Page Registration ID has expired (Pay Page Registration IDs expire 24 hours after being issued).|
|1312|Litle|879|Merchant is not authorized for Pay Page|Your organization is not authorized to use the Pay Page.|
|1313|Litle|898|Generic token registration error|There is an unspecified token registration error; contact Litle & Co.|
|1314|Litle|899|Generic token use error|There is an unspecified token use error; contact Litle & Co.|
|1315|Litle|900|Invalid Bank Routing Number|The eCheck routing number submitted with this transaction has failed validation.|
|1316|Litle|950|Decline - Negative Information on File|An eCheck response indicating the account is on the negative file.|
|1317|Litle|951|Absolute Decline|An eCheck response indicating that this transaction was declined.|
|1318|Litle|952|The Merchant Profile does not allow the requested operation|An eCheck response indicating that your Merchant Profile does not allow the requested operation. Contact your Litle & Co. Relationship Manager for additional information.|
|1319|Litle|953|The account cannot accept ACH transactions|An eCheck response indicating the customer’s checking account does not accept ACH transactions.|
|1320|Litle|954|The account cannot accept ACH transactions or site drafts|An eCheck response indicating the customer’s checking account does not accept ACH transactions or site drafts.|
|1321|Litle|955|Amount greater than limit specified in the Merchant Profile|An eCheck response indicating that the dollar amount of this transaction exceeds the maximum amount specified in your Merchant Profile. Contact your Litle & Co. Relationship Manager for additional information.|
|1322|Litle|956|Merchant is not authorized to perform eCheck Verification transactions|An eCheck response indicating that your organization is not authorized to perform eCheck verifications. Contact your Litle & Co. Relationship Manager for additional information.|
|1323|Litle|957|First Name and Last Name required for eCheck Verifications|An eCheck response indicating that the first and last name of the customer is required for eCheck verifications.|
|1324|Litle|958|Company Name required for corporate account for eCheck Verifications|An eCheck response indicating that the company name is required for verifications on corporate accounts.|
|1325|Moneris|50|Decline||
|1326|Moneris|51|Expired Card||
|1327|Moneris|52|PIN Retries Exceeded||
|1328|Moneris|53|No Sharing||
|1329|Moneris|54|No Security Module||
|1330|Moneris|55|Invalid Transaction||
|1331|Moneris|56|No Support||
|1332|Moneris|57|Lost Or Stolen Card||
|1333|Moneris|58|Invalid Status||
|1334|Moneris|59|Restricted Card||
|1335|Moneris|60|No Chequing Account||
|1336|Moneris|61|No PBF||
|1337|Moneris|62|PBF Update Error||
|1338|Moneris|63|Invalid Authorization Type||
|1339|Moneris|64|Bad TRACK 2||
|1340|Moneris|65|Adjustment Not Allowed||
|1341|Moneris|66|Invalid Credit Card Advance Increment||
|1342|Moneris|67|Invalid Transaction Date||
|1343|Moneris|68|PTLF Error||
|1344|Moneris|69|Bad Message Error||
|1345|Moneris|70|No IDF||
|1346|Moneris|71|Invalid Route Authorization||
|1347|Moneris|72|Card On National NEG File||
|1348|Moneris|73|Invalid Route Service||
|1349|Moneris|74|Unable To Authorize||
|1350|Moneris|75|Invalid PAN Length||
|1351|Moneris|76|Low Funds||
|1352|Moneris|77|Pre-Auth Full||
|1353|Moneris|78|Duplicate Transaction||
|1354|Moneris|79|Maximum Online Refund Reached||
|1355|Moneris|80|Maximum Offline Refund Reached||
|1356|Moneris|81|Maximum Credit Per Refund Reached||
|1357|Moneris|82|Number Of Times Used Exceeded||
|1358|Moneris|83|Maximum Refund Credit Reached||
|1359|Moneris|84|Duplicate Transaction - Authorization Number Has Already Been Corrected By Host.||
|1360|Moneris|85|Inquiry Not Allowed||
|1361|Moneris|86|Over Floor Limit||
|1362|Moneris|87|Maximum Number Of Refund Credit By Retailer||
|1363|Moneris|88|Place Call||
|1364|Moneris|89|CAF Status Inactive Or Closed||
|1365|Moneris|90|Referral File Full||
|1366|Moneris|91|NEG File Problem||
|1367|Moneris|92|Advance Less Than Minimum||
|1368|Moneris|93|Delinquent||
|1369|Moneris|94|Over Table Limit||
|1370|Moneris|95|Amount Over Maximum||
|1371|Moneris|96|PIN Required||
|1372|Moneris|97|Mod 10 Check Failure||
|1373|Moneris|98|Force Post||
|1374|Moneris|99|Bad PBF||
|1375|Moneris|100|Unable To Process Transaction - Invalid Request||
|1376|Moneris|101|Place Call||
|1377|Moneris|102|System Problem ###/||
|1378|Moneris|103|NEG File Problem||
|1379|Moneris|104|CAF Problem||
|1380|Moneris|105|Card Not Supported||
|1381|Moneris|106|Amount Over Maximum||
|1382|Moneris|107|Over Daily Limit||
|1383|Moneris|108|CAF Problem||
|1384|Moneris|109|Advance Less Than Minimum||
|1385|Moneris|110|Number Of Times Used Exceeded||
|1386|Moneris|111|Delinquent||
|1387|Moneris|112|Over Table Limit||
|1388|Moneris|113|Time-out||
|1389|Moneris|115|PTLF Error||
|1390|Moneris|121|Administration File Problem||
|1391|Moneris|122|Unable To Validate PIN: Security Module Down||
|1392|Moneris|150|Merchant Not On File||
|1393|Moneris|200|Invalid Account||
|1394|Moneris|201|Incorrect PIN||
|1395|Moneris|202|Advance Less Than Minimum||
|1396|Moneris|203|Administrative Card Needed||
|1397|Moneris|204|Amount Over Maximum||
|1398|Moneris|205|Invalid Advance Amount||
|1399|Moneris|206|CAF Not Found||
|1400|Moneris|207|Invalid Transaction Date||
|1401|Moneris|208|Invalid Expiration Date||
|1402|Moneris|209|Invalid Transaction Code||
|1403|Moneris|210|PIN Key Sync Error||
|1404|Moneris|212|Destination Not Available||
|1405|Moneris|251|Error On Cash Amount||
|1406|Moneris|252|Debit Not Supported||
|1407|Moneris|426|AMEX - Denial 12||
|1408|Moneris|427|AMEX - Invalid Merchant||
|1409|Moneris|429|AMEX - Account Error||
|1410|Moneris|430|AMEX - Expired Card||
|1411|Moneris|431|AMEX - Call Amex||
|1412|Moneris|434|AMEX - Call 03||
|1413|Moneris|435|AMEX - System Down||
|1414|Moneris|436|AMEX - Call 05||
|1415|Moneris|437|AMEX - Declined, Call||
|1416|Moneris|438|AMEX - Declined, Call||
|1417|Moneris|439|AMEX - Service Error||
|1418|Moneris|440|AMEX - Call Amex||
|1419|Moneris|441|AMEX - Amount Error||
|1420|Moneris|475|CREDIT CARD - Invalid Expiratio Date||
|1421|Moneris|476|CREDIT CARD - Invalid Transaction, Rejected||
|1422|Moneris|477|CREDIT CARD - Refer Call||
|1423|Moneris|478|CREDIT CARD - Decline, Pick Up Card, Call||
|1424|Moneris|479|CREDIT CARD - Decline, Pick Up Card||
|1425|Moneris|480|CREDIT CARD - Decline, Pick Up Card||
|1426|Moneris|481|CREDIT CARD - Decline||
|1427|Moneris|482|CREDIT CARD - Expired Card||
|1428|Moneris|483|CREDIT CARD - Refer||
|1429|Moneris|484|CREDIT CARD - Expired Card ­ Refer||
|1430|Moneris|485|CREDIT CARD - Not Authorized||
|1431|Moneris|486|CREDIT CARD - CVV Cryptographic Error||
|1432|Moneris|487|CREDIT CARD - Invalid CVV||
|1433|Moneris|489|CREDIT CARD - Invalid CVV||
|1434|Moneris|490|CREDIT CARD - Invalid CVV||
|1435|Moneris|800|Bad Format||
|1436|Moneris|801|Bad Data||
|1437|Moneris|802|Invalid Clerk ID||
|1438|Moneris|809|Bad Close||
|1439|Moneris|810|System Timeout No response from Moneris Host||
|1440|Moneris|811|System Error||
|1441|Moneris|821|Bad Response Length||
|1442|Moneris|877|Invalid PIN Block||
|1443|Moneris|878|PIN Length Error||
|1444|Moneris|880|Final Response Packet of a Multi Packet Transaction||
|1445|Moneris|881|Continuation Response Packet of Multi-Packet Transaction||
|1446|Moneris|882|Download Aborted||
|1447|Moneris|889|MAC Key Sync Error||
|1448|Moneris|898|Bad MAC Value||
|1449|Moneris|899|Bad Sequence number ­ Terminal must handle this internally ­ Resend transaction||
|1450|Moneris|900|Capture - PIN Tries Exceeded||
|1451|Moneris|901|Capture - Expired Card||
|1452|Moneris|902|Capture - NEG Capture||
|1453|Moneris|903|Capture - CAF Status 3||
|1454|Moneris|904|Capture - Advance less than Minimum||
|1455|Moneris|905|Capture - Num Times Used||
|1456|Moneris|906|Capture - Delinquent||
|1457|Moneris|907|Capture - Over Limit Table||
|1458|Moneris|908|Capture - Amount Over Maximum||
|1459|Moneris|909|Capture - Capture||
|1460|Moneris|960|Initialization Failure - No Match on Merchant ID||
|1461|Moneris|961|Initialization Failure - No Match on PINPad||
|1462|Moneris|962|Initialization Failure - No Match on Printer ID||
|1463|Moneris|963|Initialization Failure - No Match on Poll Code||
|1464|Moneris|964|Initialization Failure - No Match on Concentrator ID||
|1465|Moneris|965|Invalid Software Version Number||
|1466|Moneris|966|Duplicate Terminal Name||
|1467|Moneris|970|Terminal/Clerk Table Full||
|1468|Moneris|983|Clerk Totals Unavailable: selected Clerk IDs do not exist or have zero totals.||
|1469|Moneris|989|MAC Error on Transaction 95||
|1470|Paymentech|1|PWS_UNKNOWN_ERROR||
|1471|Paymentech|2|PWS_NETWORK_ERROR||
|1472|Paymentech|3|PWS_DB_ERROR||
|1473|Paymentech|5|DTD Error||
|1474|Paymentech|40|Cannot Get to Authorizer Service||
|1475|Paymentech|54|Industry Type is Currently Not Supported for Merchant and BIN||
|1476|Paymentech|205|PWS_DB_EXCEPTION_ERROR||
|1477|Paymentech|208|PWS_ERROR_FAILED_TO_CONNECT||
|1478|Paymentech|301|PWS_NW_OPEN_ERROR||
|1479|Paymentech|303|PWS_NW_READ_ERROR||
|1480|Paymentech|328|PWS_ERROR_BAD_REVERSAL_AMOUNT||
|1481|Paymentech|329|PWS_ERROR_BAD_REQUEST_AMOUNT||
|1482|Paymentech|330|PWS_ERROR_ALREADY_CAPTURED||
|1483|Paymentech|331|PWS_ERROR_INVALID_ACTION||
|1484|Paymentech|333|PWS_ERROR_MISSING_TRANSACTION_REFERENCE_INDEX||
|1485|Paymentech|335|PWS_ERROR_SPLIT_AUTH_NOT_ALLOWED_ALREADY_MARKED||
|1486|Paymentech|348|PWS_DID_NOT_ALLOW_A_CAPTURE_REQUEST_BECAUSE_THE_ORIGINAL_AUTH_WAS_NOT_SUCCESSFUL||
|1487|Paymentech|350|The amount requested cannot be zero||
|1488|Paymentech|351|This industry type does not allow a capture greater than the value of the auth||
|1489|Paymentech|354|Re-Auth failed. This error is returned when a re-auth is attempted behind-the-scenes by the Gateway (usually in the case of a split transaction) and fails at the host.||
|1490|Paymentech|355|There is nothing to capture||
|1491|Paymentech|400|PWS_MANDATORY_FIELDS_ERROR||
|1492|Paymentech|410|FE_NETWORK_ERROR (cannot connect to eHost)||
|1493|Paymentech|411|FE_INTERRUPTED_SESSION (i/o problem while connecting to eHost)||
|1494|Paymentech|516|The Merchant ID/Acquiring BIN ID is invalid or missing. Message rejected||
|1495|Paymentech|518|This merchant is not active until … [This error is returned when a Merchant Account has been setup, but with an Activation date in the future of the present date].||
|1496|Paymentech|519|This merchant is inactive||
|1497|Paymentech|521|eHost has received a badly formatted message [This error is returned when required fields are missing]||
|1498|Paymentech|523|An invalid TID was received [Terminal ID]||
|1499|Paymentech|801|PWS_ERR_VALIDATION_AMOUNT||
|1500|Paymentech|803|PWS_ERR_VALIDATION_AVSADDRESS||
|1501|Paymentech|804|PWS_ERR_VALIDATION_AVSZIPCODE||
|1502|Paymentech|806|PWS_ERR_VALIDATION_BIN||
|1503|Paymentech|811|PWS_ERR_VALIDATION_CUSTOMERADDR||
|1504|Paymentech|812|PWS_ERR_VALIDATION_CUSTOMEREMAIL||
|1505|Paymentech|814|PWS_ERR_VALIDATION_CUSTOMERNAME||
|1506|Paymentech|817|PWS_ERR_VALIDATION_CUSTOMERPHONE||
|1507|Paymentech|818|PWS_ERR_VALIDATION_CVV2||
|1508|Paymentech|822|PWS_ERR_VALIDATION_ISSUENUM||
|1509|Paymentech|823|PWS_ERR_VALIDATION_LANGUAGE||
|1510|Paymentech|825|PWS_ERR_VALIDATION_MERCHANTID||
|1511|Paymentech|826|PWS_ERR_VALIDATION_ORDERDESCRIPTION||
|1512|Paymentech|827|PWS_ERR_VALIDATION_ORDERID||
|1513|Paymentech|831|PWS_ERR_VALIDATION_TAXAMT||
|1514|Paymentech|832|PWS_ERR_VALIDATION_TAXINCLUDED||
|1515|Paymentech|833|PWS_ERR_VALIDATION_TERMINALID||
|1516|Paymentech|834|PWS_ERR_VALIDATION_TRANSDATE||
|1517|Paymentech|835|PWS_ERR_VALIDATION_TRANSTIME||
|1518|Paymentech|836|PWS_ERR_VALIDATION_ECOM||
|1519|Paymentech|838|PWS_ERR_VALIDATION_ACNUMBER||
|1520|Paymentech|839|PWS_ERR_VALIDATION_PAN_LUHN||
|1521|Paymentech|840|PWS_ERR_VALIDATION_PAN_LENGTH||
|1522|Paymentech|841|PWS_ERR_VALIDATION_PAN_RANGE||
|1523|Paymentech|842|PWS_ERR_VALIDATION_EXP_DATE_FORMAT||
|1524|Paymentech|844|PWS_ERR_VALIDATION_EXP_DATE_TOO_NEW||
|1525|Paymentech|845|PWS_ERR_VALIDATION_START_DATE_FORMAT||
|1526|Paymentech|846|PWS_ERR_VALIDATION_START_DATE_TOO_NEW||
|1527|Paymentech|847|PWS_ERR_VALIDATION_PAN_FORMAT||
|1528|Paymentech|848|PWS_ERR_VALIDATION_CURRENCY_FORMAT||
|1529|Paymentech|849|PWS_ERR_VALIDATION_CURRENCY_UNSUPPORTED||
|1530|Paymentech|850|PWS_ERR_VALIDATION_CURRENCY_BAD_EXPONENT||
|1531|Paymentech|851|PWS_ERR_VALIDATION_MERCHANT_UNSUPPORTED||
|1532|Paymentech|852|PWS_ERR_VALIDATION_BRAND_UNSUPPORTED||
|1533|Paymentech|853|PWS_ERR_VALIDATION_BRAND_PAN_MISMATCH||
|1534|Paymentech|881|The LIDM you supplied # does not match with any existing transaction (Cannot void or Mark a Transaction because the TxRefNum does match a transaction)||
|1535|Paymentech|882|LOCKED_DOWN (Cannot mark or unmark transaction)||
|1536|Paymentech|885|Error Validating Amount. Must be Numeric, Equal to Zero or Greater||
|1537|Paymentech|886|Zero Dollar Auth: ZIP is Mandatory||
|1538|Paymentech|887|Reversal: Invalid Reversal Indicator [%s]. Must be one of the following values: [YN]||
|1539|Paymentech|9550|Invalid Customer Reference Number From Order Indicator||
|1540|Paymentech|9551|Invalid Customer Reference Number||
|1541|Paymentech|9552|System Failure. Unable To Perform Customer Profile Request at This Time.||
|1542|Paymentech|9553|Invalid Action Indicator||
|1543|Paymentech|9555|Invalid BIN||
|1544|Paymentech|9556|Invalid Merchant ID||
|1545|Paymentech|9557|Invalid Name||
|1546|Paymentech|9558|Invalid Address||
|1547|Paymentech|9559|Invalid Address 2||
|1548|Paymentech|9560|Invalid City||
|1549|Paymentech|9561|Invalid State||
|1550|Paymentech|9562|Invalid ZIP||
|1551|Paymentech|9563|Invalid Email||
|1552|Paymentech|9564|Invalid Phone||
|1553|Paymentech|9565|Invalid Order Description||
|1554|Paymentech|9566|Invalid Amount||
|1555|Paymentech|9567|Invalid Account Type Indicator||
|1556|Paymentech|9568|Invalid Account Number||
|1557|Paymentech|9569|Invalid Account Expire Date||
|1558|Paymentech|9570|Invalid ECP Account DDA||
|1559|Paymentech|9571|Invalid ECP Account Type Indicator||
|1560|Paymentech|9572|Invalid ECP Account Route||
|1561|Paymentech|9573|Invalid ECP Bank Payment Delivery Method||
|1562|Paymentech|9574|Invalid Switch Solo Start Date||
|1563|Paymentech|9575|Invalid Switch Solo Issue Number||
|1564|Paymentech|9576|Unable to Perform Profile Transaction. The Associated Transaction Failed.||
|1565|Paymentech|9577|Invalid Order Override Indicator||
|1566|Paymentech|9578|Merchant-Bin combination is not allowed to perform profile transactions.||
|1567|Paymentech|9579|Merchant-Bin is not active.||
|1568|Paymentech|9580|Cannot process profile for Cust Ref Num and MID combination. A database error has occurred||
|1569|Paymentech|9581|Cannot process profile. Profile does not exist for Cust Ref Num and MID.||
|1570|Paymentech|9582|Cannot process profile. Profile already exists for Cust Ref Num and MID.||
|1571|Paymentech|9583|Missing Switch Solo Account Information. Either start date or issue number is required.||
|1572|Paymentech|9584|Missing Electronic Check Account Information.||
|1573|Paymentech|9585|Missing Credit Card Account Information.||
|1574|Paymentech|9587|Auto-Gen Cust Ref Num Error.||
|1575|Paymentech|9588|Unable to Determine Profile Action from Auth Request||
|1576|Paymentech|9589|Cannot Create Profile: A Customer Profile Name is Required||
|1577|Paymentech|9592|Invalid Profile Status Requested||
|1578|Paymentech|9594|The Profile’s status prohibits the type of transaction being attempted.||
|1579|Paymentech|9595|Schedule Date – The Future Schedule Date Is Invalid||
|1580|Paymentech|9596|Schedule Date – The Future Schedule Date Is In The Past||
|1581|Paymentech|9710|Message expired during retry||
|1582|Paymentech|9711|Too many transactions to process||
|1583|Paymentech|9712|Request timeout - Please try again||
|1584|Paymentech|9713|Invalid MIME header - Merchant ID in MIME does not match XML message||
|1585|Paymentech|9714|Invalid MIME header- Trace number must be between 1 and 9999999999999999||
|1586|Paymentech|9715|The retry request did not match the original request for this trace number||
|1587|Paymentech|9716|Security Information is Missing||
|1588|Paymentech|9717|Security Information - agent/chain/merchant is missing||
|1589|Paymentech|9718|Invalid AVS Country Code [%s]. Supported values are [CA], [GB], [UK], or [US]||
|1590|Paymentech|9719|Invalid Date Length: Format is YYYYMM||
|1591|Paymentech|9719|Invalid Date Length: Format is YYYYMM||
|1592|Paymentech|9720|Soft Desc: Merchant not activated for soft descriptors||
|1593|Paymentech|9721|Soft Desc: Merchant Name is required if soft descriptor data is sent||
|1594|Paymentech|9722|Soft Desc: Merchant Name exceeds max length of [%s] for %s transactions||
|1595|Paymentech|9723|Soft Desc: [%s] cannot contain leading spaces||
|1596|Paymentech|9724|Soft Desc: [%s] exceeds max length of [%s]||
|1597|Paymentech|9725|Soft Desc: Product Description cannot be present if Merchant Name is > %s||
|1598|Paymentech|9726|Soft Desc: Product Description length cannot exceed [%s] if Merchant Name length is between %s and %s||
|1599|Paymentech|9727|Soft Desc: Too many Merchant descriptors. Never send more than one of the following: City, phone, url OR email||
|1600|Paymentech|9728|Soft Desc: [%s] is not allowed for ECP transactions||
|1601|Paymentech|9729|Soft Desc: Invalid format for Merchant Phone. Must be nnn-nnn-aaaa or nnn-aaaaaaaa||
|1602|Paymentech|9737|Gateway is Down||
|1603|Paymentech|9738|Database Connection Problem: Cannot acquire Database Connection||
|1604|Paymentech|9743|Pcard 3 data was sent in parent split, but is missing in current request||
|1605|Paymentech|9744|If Alt Tax is sent Alt Tax ID is required||
|1606|Paymentech|9745|Three reasons could result in this error:||
|Pcard 3 data can only be sent with MC and VI cards.|||||
|Pcard 3 data cannot be sent on this request type.|||||
|Pcard 3 data can only be sent with US or Canadian currency.|admin|NULL|NULL|1|
|1607|Paymentech|9746|Line item count must be between 1 and 98 inclusive||
|1608|Paymentech|9747|Line item detail number [%s] is missing||
|1609|Paymentech|9748|Cannot send Pcard 3 data without sending Pcard 2 field||
|1610|Paymentech|9749|Minimal Pcard 3 base data missing or invalid||
|1611|Paymentech|9750|Minimal Pcard 3 line item data missing or invalid on index||
|1612|Paymentech|9751|Line Item Count does not match the number of line items sent||
|1613|Paymentech|9752|Invalid debit indicator for Bin 000002 in index. Must be 'D' or 'C'||
|1614|Paymentech|9753|Invalid Gross/Net for Bin 000002 in index. Must be 'Y' or 'N'||
|1615|Paymentech|9754|Amount hash error, negative total on line item data index||
|1616|Paymentech|9755|Amount hash error on line item data index. Total = [%s] Hash = [%s]||
|1617|Paymentech|9756|Detail totals do not match requested amount||
|1618|Paymentech|9757|Invalid Country Code||
|1619|Paymentech|9758|Invalid Unit of Measure in index||
|1620|Paymentech|9763|Invalid [%s]:[%s]. The field is missing, invalid, or has exceeded the max length of: [%s].||
|1621|Paymentech|9764|Invalid Currency: [%s]. Currency Must Be Euro [978] or GB Pound Sterling [826].||
|1622|Paymentech|9765|The field is missing, invalid, or has exceeded the max length||
|1623|Paymentech|9766|The Bill Me Later Card Type [BL] is Not Allowed with this transaction.||
|1624|Paymentech|9767|Bill Me Later Generic Error Code||
|1625|Paymentech|9768|Invalid [Values. Must be one of the following values: XXX or empty||
|1626|Paymentech|9769|BML: Mandatory Field [Customer Birth Date] is missing for [New (N)] Customer Type||
|1627|Paymentech|9781|Unknown SOAP version||
|1628|Paymentech|9793|PINless Debit: Invalid. The field is missing, invalid, or has exceeded the max length.||
|1629|Paymentech|9794|PINless Debit: The PINless Debit Card Type [DP] is Not Allowed with [%s] Transactions.||
|1630|Paymentech|9795|PINless Debit: The PINless Debit Card Type [DP] is Only Allowed with [%s] Transactions||
|1631|Paymentech|9796|PINless Debit: The PINless Debit Card Type [DP] must be sent with Industry Type of [%s].||
|1632|Paymentech|9797|PINless Debit: Card Number Not Eligible for PINless Debit Processing||
|1633|Paymentech|9811|Online reversals are not allowed for cardtype [x].||
|1634|Paymentech|9812|Age of auth is [x] minutes, max age for online reversal of this method of payment is [x] minutes.||
|1635|Paymentech|9850|Managed Billing features are not supported for Bill Me Later or Pinless Debit transaction types||
|1636|Paymentech|9851|Merchant account is not configured to use Managed Billing features||
|1637|Paymentech|9852|Profile level for merchant account is set to ‘chain-level.’ In order to use Managed Billing, the profile level must be set to ‘merchant-level’||
|1638|Paymentech|9853|Invalid Order ID Generation Method. Use a valid value.||
|1639|Paymentech|9854|Invalid Managed Billing Type for merchant||
|1640|Paymentech|9861|Deferred Billing Date must be a valid date (at least 1 day in the future – and at most 365 days in the future)||
|1641|Paymentech|9862|Recurring Start Date must be a valid date at least 1 day in the future||
|1642|Paymentech|9863|Only one Recurring End Date Trigger can be selected||
|1643|Paymentech|9864|Invalid Recurring No End Date flag. Must be ‘Y’ or ‘N’.||
|1644|Paymentech|9865|Invalid Max Number of Recurring Billings.||
|1645|Paymentech|9866|Recurring End Date must be a valid date at least 1 day greater than Recurring Start Date||
|1646|Paymentech|9867|One of the 3 available Recurring Triggers must be set||
|1647|Paymentech|9868|Invalid Recurring Format||
|1648|Paymentech|9869|Industry Type of ‘IN’ can only be used when merchant is configured for a Managed Billing type of Recurring||
|1649|Paymentech|9871|Missing Default Managed Billing values. All values must be set in transaction payload||
|1650|Paymentech|9873|Cancel Date must be a valid date||
|1651|Paymentech|9874|Daily Frequency Patterns are not accepted||
|1652|Paymentech|9875|Scheduling is not complete. Contact Gateway Support.||
|1653|Paymentech|9876|Profile is locked for update in progress||
|1654|Paymentech|9877|Cancel or Restore Payment requests must be made separately from other Managed Billing Profile updates||
|1655|Paymentech|9878|Future payment date could not be found to cancel||
|1656|Paymentech|9879|Cancelled payment date could not be found to restore||
|1657|Paymentech|9880|Start Date and End Date range is too small for selected recurring frequency (there are no possible future billings)||
|1658|Paymentech|9881|Existing deferred payment is already in progress||
|1659|Paymentech|9882|User does not have proper privileges to set-up a Managed Billing profile||
|1660|Paymentech|9883|Industry type of Recurring is not allowed to be set-up as Deferred Managed Billing type||
|1661|Paymentech|9884|Error occurred while searching for transaction related to retry trace ID||
|1662|Paymentech|9885|Failed to find transaction associated with retry trace ID||
|1663|Paymentech|10005|Error communicating with the host||
|1664|Paymentech|10011|Response timed out waiting for Authorization Host||
|1665|Paymentech|10096|Invalid Card Number||
|1666|Paymentech|10204|Invalid AVS ZIP Code||
|1667|Paymentech|10332|Invalid Message Format. Transaction was flagged as an eCommerce Industry Type but No ECOrderNum was sent||
|1668|Paymentech|10333|The ECOrderNum or MailOrderNum was all Zero’s or All Spaces. These are not valid||
|1669|Paymentech|10334|Invalid Card Number||
|1670|Paymentech|10336|Transaction Amount to Large||
|1671|Paymentech|10337|Transaction Amount to Small||
|1672|Paymentech|10349|Host eFalcon check requested from PNS [BIN 000002] – This functionality is not supported on this platform||
|1673|Paymentech|11001|Locked Down: Unable to Perform a Partial Void on Industry Type: [RE].||
|1674|Paymentech|19720|Either mcSecureCodeAAV or useStoredAAVInd [but not both] must be present||
|1675|Paymentech|19721|Static AAV is not on file for merchantID [%s]||
|1676|Paymentech|19722|Industry type must be one of [%s] for Card Brand [%s]||
|1677|Paymentech|19723|Managed Billing type must be [%s] for Account Type [%s]||
|1678|Paymentech|19724|Static AAV must be on file for merchantID [%s] when Managed Billing type is [%s] and Account Type is [%s]||
|1679|Paymentech|19725|Invalid EUDD Country Code: [%s] for Currency: [%s], Valid values are: [%s]||
|1680|PayflowPro|1|User authentication failed. |Error is caused by one or more of the following:Invalid Processor information entered. Contact merchant bank to verify.Allowed IP Address security feature implemented. The transaction is coming from an unknown IP address. For more information, refer to Allowed IP Addresses.You are using a test (not active) account to submit a transaction to the live PayPal servers. Change the URL from pilot-payflowpro.paypal.com to payflowpro.paypal.com.|
|1681|PayflowPro|2|Invalid tender type. Your merchant bank account does not support the following credit card type that was submitted.||
|1682|PayflowPro|3|Invalid transaction type. Transaction type is not appropriate for this transaction. For example, you cannot credit an authorization-only transaction.||
|1683|PayflowPro|4|Invalid amount format. Use the format: “#####.##”  Do not include currency symbols or commas. For processors that do not support Account Verification, you will receive this RESULT code if you process a $0 transaction.||
|1684|PayflowPro|5|Invalid merchant information. Processor does not recognize your merchant account information. Contact your bank account acquirer to resolve this problem.||
|1685|PayflowPro|6|Invalid or unsupported currency code||
|1686|PayflowPro|7|Field format error. Invalid information entered. See RESPMSG.||
|1687|PayflowPro|8|Not a transaction server||
|1688|PayflowPro|9|Too many parameters or invalid stream||
|1689|PayflowPro|10|Too many line items||
|1690|PayflowPro|11|Client time-out waiting for response||
|1691|PayflowPro|12|Declined. Check the credit card number, expiration date, and transaction information to make sure they were entered correctly. If this does not resolve the problem, have the customer call their card issuing bank to resolve.||
|1692|PayflowPro|13|Referral. Transaction cannot be approved electronically but can be approved with a verbal authorization. Contact your merchant bank to obtain an authorization and submit a manual Voice Authorization transaction.  ||
|1693|PayflowPro|14|Invalid Client Certification ID. Check the HTTP header. If the tag, X-VPS-VIT-CLIENT-CERTIFICATION-ID, is missing, RESULT code 14 is returned.||
|1694|PayflowPro|19|Original transaction ID not found. The transaction ID you entered for this transaction is not valid. See RESPMSG.||
|1695|PayflowPro|20|Cannot find the customer reference number||
|1696|PayflowPro|22|Invalid ABA number||
|1697|PayflowPro|23|Invalid account number. Check credit card number and re-submit.||
|1698|PayflowPro|24|Invalid expiration date. Check and re-submit.||
|1699|PayflowPro|25|Invalid Host Mapping. You are trying to process a tender type such as Discover Card, but you are not set up with your merchant bank to accept this card type.||
|1700|PayflowPro|26|Invalid vendor account||
|1701|PayflowPro|27|Insufficient partner permissions||
|1702|PayflowPro|28|Insufficient user permissions||
|1703|PayflowPro|29|Invalid XML document. This could be caused by an unrecognized XML tag or a bad XML format that cannot be parsed by the system.||
|1704|PayflowPro|30|Duplicate transaction||
|1705|PayflowPro|31|Error in adding the recurring profile||
|1706|PayflowPro|32|Error in modifying the recurring profile||
|1707|PayflowPro|33|Error in canceling the recurring profile||
|1708|PayflowPro|34|Error in forcing the recurring profile||
|1709|PayflowPro|35|Error in reactivating the recurring profile||
|1710|PayflowPro|36|OLTP Transaction failed||
|1711|PayflowPro|37|Invalid recurring profile ID||
|1712|PayflowPro|50|Insufficient funds available in account||
|1713|PayflowPro|51|Exceeds per transaction limit||
|1714|PayflowPro|99|General error. See RESPMSG.||
|1715|PayflowPro|100|Transaction type not supported by host||
|1716|PayflowPro|101|Time-out value too small||
|1717|PayflowPro|102|Processor not available||
|1718|PayflowPro|103|Error reading response from host||
|1719|PayflowPro|104|Timeout waiting for processor response. Try your transaction again.||
|1720|PayflowPro|105|Credit error. Make sure you have not already credited this transaction, or that this transaction ID is for a creditable transaction. (For example, you cannot credit an authorization.)||
|1721|PayflowPro|106|Host not available||
|1722|PayflowPro|107|Duplicate suppression time-out||
|1723|PayflowPro|108|Void error. |See RESPMSG. Make sure the transaction ID entered has not already been voided. If not, then look at the Transaction Detail screen for this transaction to see if it has settled. (The Batch field is set to a number greater than zero if the transaction has been settled). If the transaction has already settled, your only recourse is a reversal (credit a payment or submit a payment for a credit).|
|1724|PayflowPro|109|Time-out waiting for host response||
|1725|PayflowPro|110|Referenced auth (against order) Error||
|1726|PayflowPro|111|Capture error. Either an attempt to capture a transaction that is not an authorization transaction type, or an attempt to capture an authorization transaction that has already been captured.||
|1727|PayflowPro|112|Failed AVS check. Address and ZIP code do not match. An authorization may still exist on the cardholder’s account.||
|1728|PayflowPro|113|Merchant sale total will exceed the sales cap with current transaction. ACH transactions only.||
|1729|PayflowPro|114|Card Security Code mismatch. An authorization may still exist on the cardholder’s account.||
|1730|PayflowPro|115|System busy, try again later||
|1731|PayflowPro|116|PayPal Internal error. Failed to lock terminal number||
|1732|PayflowPro|117|Failed merchant rule check. ||
|1733|PayflowPro|118|Invalid keywords found in string fields||
|1734|PayflowPro|119|General failure within PIM Adapter||
|1735|PayflowPro|120|Attempt to reference a failed transaction||
|1736|PayflowPro|121|Not enabled for feature||
|1737|PayflowPro|122|Merchant sale total will exceed the credit cap with current transaction. ACH transactions only.||
|1738|PayflowPro|125|Fraud Protection Services Filter — Declined by filters||
|1739|PayflowPro|126|Fraud Protection Services Filter — Flagged for review by filters||
|1740|PayflowPro|127|Fraud Protection Services Filter — Not processed by filters||
|1741|PayflowPro|128|Fraud Protection Services Filter — Declined by merchant after being flagged for review by filters||
|1742|PayflowPro|131|Version 1 Payflow SDK client no longer supported. Upgrade to the most recent version of the Payflow client.||
|1743|PayflowPro|132|Card has not been submitted for update||
|1744|PayflowPro|133|Data mismatch in HTTP retry request||
|1745|PayflowPro|150|Issuing bank timed out||
|1746|PayflowPro|151|Issuing bank unavailable||
|1747|PayflowPro|200|Reauth error||
|1748|PayflowPro|201|Order error||
|1749|PayflowPro|402|PIM Adapter Unavailable||
|1750|PayflowPro|403|PIM Adapter stream error||
|1751|PayflowPro|404|PIM Adapter Timeout||
|1752|PayflowPro|600|Cybercash Batch Error||
|1753|PayflowPro|601|Cybercash Query Error||
|1754|PayflowPro|1000|Generic host error. This is a generic message returned by your credit card processor. The RESPMSG will contain more information describing the error.||
|1755|PayflowPro|1001|Buyer Authentication unavailable||
|1756|PayflowPro|1002|Buyer Authentication — Transaction timeout||
|1757|PayflowPro|1003|Buyer Authentication — Invalid client version||
|1758|PayflowPro|1004|Buyer Authentication — Invalid timeout value||
|1759|PayflowPro|1011|Buyer Authentication unavailable||
|1760|PayflowPro|1012|Buyer Authentication unavailable||
|1761|PayflowPro|1013|Buyer Authentication unavailable||
|1762|PayflowPro|1014|Buyer Authentication — Merchant is not enrolled for Buyer Authentication Service (3-D Secure).||
|1763|PayflowPro|1016|Buyer Authentication — 3-D Secure error response received. Instead of receiving a PARes response to a Validate Authentication transaction, an error response was received.||
|1764|PayflowPro|1017|Buyer Authentication — 3-D Secure error response is invalid. An error response is received and the response is not well formed for a Validate Authentication transaction.||
|1765|PayflowPro|1021|Buyer Authentication — Invalid card type||
|1766|PayflowPro|1022|Buyer Authentication — Invalid or missing currency code||
|1767|PayflowPro|1023|Buyer Authentication — merchant status for 3D secure is invalid||
|1768|PayflowPro|1041|Buyer Authentication — Validate Authentication failed: missing or invalid PARES||
|1769|PayflowPro|1042|Buyer Authentication — Validate Authentication failed: PARES format is invalid||
|1770|PayflowPro|1043|Buyer Authentication — Validate Authentication failed: Cannot find successful Verify Enrollment||
|1771|PayflowPro|1044|Buyer Authentication — Validate Authentication failed: Signature validation failed for PARES||
|1772|PayflowPro|1045|Buyer Authentication — Validate Authentication failed: Mismatched or invalid amount in PARES||
|1773|PayflowPro|1046|Buyer Authentication — Validate Authentication failed: Mismatched or invalid acquirer in PARES||
|1774|PayflowPro|1047|Buyer Authentication — Validate Authentication failed: Mismatched or invalid Merchant ID in PARES||
|1775|PayflowPro|1048|Buyer Authentication — Validate Authentication failed: Mismatched or invalid card number in PARES||
|1776|PayflowPro|1049|Buyer Authentication — Validate Authentication failed: Mismatched or invalid currency code in PARES||
|1777|PayflowPro|1050|Buyer Authentication — Validate Authentication failed: Mismatched or invalid XID in PARES||
|1778|PayflowPro|1051|Buyer Authentication — Validate Authentication failed: Mismatched or invalid order date in PARES||
|1779|PayflowPro|1052|Buyer Authentication — Validate Authentication failed: This PARES was already validated for a previous Validate Authentication transaction||
|1780|FirstDataGGe4|0|No Answer|First Data received no answer from auth network|
|1781|FirstDataGGe4|100|Approved|Successfully approved|
|1782|FirstDataGGe4|101|Validated|Account Passed edit checks|
|1783|FirstDataGGe4|102|Verified|Account Passed external negative file|
|1784|FirstDataGGe4|103|Pre-Noted|Passed Pre-Note|
|1785|FirstDataGGe4|104|No Reason to Decline|Successfully approved|
|1786|FirstDataGGe4|105|Received and Stored|Successfully approved|
|1787|FirstDataGGe4|106|Provided Auth|Successfully approved Note: Indicates customized code was used in processing|
|1788|FirstDataGGe4|107|Request Received|Successfully approved Note: Indicates customized code was used in processing|
|1789|FirstDataGGe4|108|Approved for Activation|Successfully Activated|
|1790|FirstDataGGe4|109|Previously Processed Transaction|Transaction was not re-authorized with the Debit Network because it was previously processed|
|1791|FirstDataGGe4|110|BIN Alert|Successfully approved Note: Indicates customized code was used in processing|
|1792|FirstDataGGe4|111|Approved for Partial|Successfully approved Note: Indicates customized code was used in processing|
|1793|FirstDataGGe4|164|Conditional Approval|Conditional Approval - Hold shipping for 24 hours|
|1794|FirstDataGGe4|201|Invalid CC Number|Bad check digit, length, or other credit card problem|
|1795|FirstDataGGe4|202|Bad Amount Nonnumeric Amount|Amount sent was zero, unreadable, over ceiling limit, or exceeds maximum allowable amount.|
|1796|FirstDataGGe4|203|Zero Amount|Amount sent was zero|
|1797|FirstDataGGe4|204|Other Error|Unidentifiable error|
|1798|FirstDataGGe4|205|Bad Total Auth Amount|The sum of the authorization amount from extended data information does not equal detail record authorization Amount. Amount sent was zero, unreadable, over ceiling limit, or exceeds Maximum allowable amount.|
|1799|FirstDataGGe4|218|Invalid SKU Number|Non‐numeric value was sent|
|1800|FirstDataGGe4|219|Invalid Credit Plan|Non‐numeric value was sent|
|1801|FirstDataGGe4|220|Invalid Store Number|Non‐numeric value was sent|
|1802|FirstDataGGe4|225|Invalid Field Data|Data within transaction is incorrect|
|1803|FirstDataGGe4|227|Missing Companion Data|Specific and relevant data within transaction is absent|
|1804|FirstDataGGe4|229|Percents do not total 100|FPO monthly payments do not total 100 Note: FPO only|
|1805|FirstDataGGe4|230|Payments do not total 100|FPO monthly payments do not total 100 Note: FPO only|
|1806|FirstDataGGe4|231|Invalid Division Number|Division number incorrect|
|1807|FirstDataGGe4|233|Does not match MOP|Credit card number does not match method of payment type or invalid BIN|
|1808|FirstDataGGe4|234|Duplicate Order Number|Unique to authorization recycle transactions. Order number already exists in system Note: Auth Recycle only|
|1809|FirstDataGGe4|235|FPO Locked|FPO change not allowed Note: FPO only|
|1810|FirstDataGGe4|236|Auth Recycle Host System Down|Authorization recycle host system temporarily unavailable Note: Auth Recycle only|
|1811|FirstDataGGe4|237|FPO Not Approved|Division does not participate in FPO. Contact your First Data Representative for information on getting set up for FPO Note: FPO only|
|1812|FirstDataGGe4|238|Invalid Currency|Currency does not match First Data merchant setup for division|
|1813|FirstDataGGe4|239|Invalid MOP for Division|Method of payment is invalid for the division|
|1814|FirstDataGGe4|240|Auth Amount for Division|Used by FPO|
|1815|FirstDataGGe4|241|Illegal Action|Invalid action attempted|
|1816|FirstDataGGe4|243|Invalid Purchase Level 3|Data is inaccurate or missing, or the BIN is ineligible for P‐card|
|1817|FirstDataGGe4|244|Invalid Encryption Format|Invalid encryption flag. Data is Inaccurate.|
|1818|FirstDataGGe4|245|Missing or Invalid Secure Payment Data|Visa or MasterCard authentication data not in appropriate Base 64 encoding format or data provided on A non‐e‐Commerce transaction.|
|1819|FirstDataGGe4|246|Merchant not MasterCard Secure code Enabled|Division does not participate in MasterCard Secure Code. Contact your First Data Representative for information on getting setup for MasterCard SecureCode.|
|1820|FirstDataGGe4|247|Check conversion Data Error|Proper data elements were not sent|
|1821|FirstDataGGe4|248|Blanks not passed in reserved field|Blanks not passed in Reserved Field|
|1822|FirstDataGGe4|249|Invalid (MCC)|Invalid Merchant Category (MCC) sent|
|1823|FirstDataGGe4|251|Invalid Start Date|Incorrect start date or card may require an issue number, but a start date was submitted.|
|1824|FirstDataGGe4|252|Invalid Issue Number|Issue number invalid for this BIN.|
|1825|FirstDataGGe4|253|Invalid Tran. Type|If an “R” (Retail Indicator) is sent for a transaction with a MOTO Merchant Category Code (MCC)|
|1826|FirstDataGGe4|257|Missing Cust Service Phone|Card was authorized, but AVS did not match. The 100 was overwritten with a 260 per the merchant’s request Note: Conditional deposits only|
|1827|FirstDataGGe4|258|Not Authorized to Send Record|Division does not participate in Soft Merchant Descriptor.Contact your First Data Representative for information on getting set up for Soft Merchant Descriptor.|
|1828|FirstDataGGe4|260|Soft AVS|Authorization network could not reach the bank which issued the card|
|1829|FirstDataGGe4|261|Account Not Eligible For Division’s Setup|Account number not eligible for division’s Account Updater program setup|
|1830|FirstDataGGe4|262|Authorization Code Response Date Invalid|Authorization code and/or response date are invalid. Note: MOP = MC, MD, VI only|
|1831|FirstDataGGe4|263|Partial Authorization Not Allowed or Partial Authorization Request Note Valid|Action code or division does not allow partial authorizations or partial authorization request is not valid.|
|1832|FirstDataGGe4|264|Duplicate Deposit Transaction|Transaction is a duplicate of a previously deposited transaction. Transaction will not be processed.|
|1833|FirstDataGGe4|265|Missing QHP Amount|Missing QHP Amount|
|1834|FirstDataGGe4|266|Invalid QHP Amount|QHP amount greater than transaction amount|
|1835|FirstDataGGe4|274|Transaction Not Supported|The requested transaction type is blocked from being used with this card.Note:  This may be the result of either an association rule, or a merchant boarding option.|
|1836|FirstDataGGe4|301|Issuer unavailable|Authorization network could not reach the bank which issued the card|
|1837|FirstDataGGe4|302|Credit Floor|Insufficient funds|
|1838|FirstDataGGe4|303|Processor Decline|Generic decline – No other information is being provided by the Issuer|
|1839|FirstDataGGe4|304|Not On File|No card record, or invalid/nonexistent to account specified|
|1840|FirstDataGGe4|305|Already Reversed|Transaction previously reversed. Note: MOP = any Debit MOP, SV, MC, MD, VI only|
|1841|FirstDataGGe4|306|Amount Mismatch|Requested reversal amount does not match original approved authorization amount. Note:MOP = MC, MD, VI only|
|1842|FirstDataGGe4|307|Authorization Not Found|Transaction cannot be matched to an authorization that was stored in the database. Note: MOP = MC, MD, VI only|
|1843|FirstDataGGe4|351|TransArmor Service Unavailable|TransArmor Service temporarily unavailable.|
|1844|FirstDataGGe4|352|Expired Lock|ValueLink - Lock on funds has expired.|
|1845|FirstDataGGe4|353|TransArmor Invalid Token or PAN|TransArmor Service encountered a problem converting the given Token or PAN with the given Token Type.|
|1846|FirstDataGGe4|354|TransArmor Invalid Result|TransArmor Service encountered a problem with the resulting Token/PAN.|
|1847|FirstDataGGe4|401|Call|Issuer wants voice contact with cardholder|
|1848|FirstDataGGe4|402|Default Call|Decline|
|1849|FirstDataGGe4|501|Pickup|Card Issuer wants card returned|
|1850|FirstDataGGe4|502|Lost/Stolen|Card reported as lost/stolen Note: Does not apply to American Express|
|1851|FirstDataGGe4|503|Fraud/ Security Violation|CID did not match Note: Discover only|
|1852|FirstDataGGe4|505|Negative File|On negative file|
|1853|FirstDataGGe4|508|Excessive PIN try|Allowable number of PIN tries exceeded|
|1854|FirstDataGGe4|509|Over the limit|Exceeds withdrawal or activity amount limit|
|1855|FirstDataGGe4|510|Over Limit Frequency|Exceeds withdrawal or activity count limit|
|1856|FirstDataGGe4|519|On negative file|Account number appears on negative file|
|1857|FirstDataGGe4|521|Insufficient funds|Insufficient funds/over credit limit|
|1858|FirstDataGGe4|522|Card is expired|Card has expired|
|1859|FirstDataGGe4|524|Altered Data|Altered Data\Magnetic stripe incorrect|
|1860|FirstDataGGe4|530|Do Not Honor|Generic Decline – No other information is being provided by the issuer. Note: This is a hard decline for BML (will never pass with recycle attempts)|
|1861|FirstDataGGe4|531|CVV2/VAK Failure|Issuer has declined auth request because CVV2 or VAK failed|
|1862|FirstDataGGe4|534|Do Not Honor - High Fraud|The transaction has failed PayPal or Google Checkout risk models|
|1863|FirstDataGGe4|570|Stop payment order one time recurring/ installment|Cardholder has requested this one recurring/installment payment be stopped.|
|1864|FirstDataGGe4|571|Revocation of Authorization for All Recurring / Installments|Cardholder has requested all recurring/installment payments be stopped|
|1865|FirstDataGGe4|572|Revocation of All Authorizations – Closed Account|Cardholder has requested that all authorizations be stopped for this account due to closed account. Note: Visa only|
|1866|FirstDataGGe4|580|Account previously activated|Account previously activated|
|1867|FirstDataGGe4|581|Unable to void|Unable to void|
|1868|FirstDataGGe4|582|Block activation failed|Reserved for Future Use|
|1869|FirstDataGGe4|583|Block Activation Failed|Reserved for Future Use|
|1870|FirstDataGGe4|584|Issuance Does Not Meet Minimum Amount|Issuance does not meet minimum amount|
|1871|FirstDataGGe4|585|No Original Authorization Found|No original authorization found|
|1872|FirstDataGGe4|586|Outstanding Authorization, Funds on Hold|Outstanding Authorization, funds on hold|
|1873|FirstDataGGe4|587|Activation Amount Incorrect|Activation amount incorrect|
|1874|FirstDataGGe4|588|Block Activation Failed|Reserved for Future Use|
|1875|FirstDataGGe4|589|CVD Value Failure|Magnetic stripe CVD value failure|
|1876|FirstDataGGe4|590|Maximum Redemption Limit Met|Maximum redemption limit met|
|1877|FirstDataGGe4|591|Invalid CC Number|Bad check digit, length or other credit card problem. Issuer generated|
|1878|FirstDataGGe4|592|Bad Amount|Amount sent was zero or unreadable. Issuer generated|
|1879|FirstDataGGe4|594|Other Error|Unidentifiable error. Issuer generated|
|1880|FirstDataGGe4|595|New Card Issued|New Card Issued|
|1881|FirstDataGGe4|596|Suspected Fraud|Issuer has flagged account as suspected fraud|
|1882|FirstDataGGe4|599|Refund Not Allowed|Refund Not Allowed|
|1883|FirstDataGGe4|602|Invalid Institution Code|Card is bad, but passes MOD 10 check digit routine, wrong BIN|
|1884|FirstDataGGe4|603|Invalid Institution|Institution not valid (i.e. possible merger)|
|1885|FirstDataGGe4|605|Invalid Expiration Date|Card has expired or bad date sent. Confirm proper date|
|1886|FirstDataGGe4|606|Invalid Transaction Type|Issuer does not allow this type of transaction|
|1887|FirstDataGGe4|607|Invalid Amount|Amount not accepted by network. (This response is provided by the card issuer.)|
|1888|FirstDataGGe4|610|BIN Block|Merchant has requested First Data not process credit cards with this BIN|
|1889|FirstDataGGe4|704|FPO Accepted|Stored in FPO database|
|1890|FirstDataGGe4|740|Match Failed|Unable to validate the debit.Authorization Record - based on amount, action code, and MOP (Batch response reason code for Debit Only)|
|1891|FirstDataGGe4|741|Validation Failed|Unable to validate the Debit.Authorization Record - based on amount, action code, and MOP (Batch response reason code for Debit Only)|
|1892|FirstDataGGe4|750|Invalid Transit Routing Number|EC - ABA transit routing number is invalid, failed check digit|
|1893|FirstDataGGe4|751|Transit Routing Number Unknown|Transit routing number not on list of current acceptable numbers.|
|1894|FirstDataGGe4|752|Missing Name|Pertains to deposit transactions only|
|1895|FirstDataGGe4|753|Invalid Account Type|Pertains to deposit transactions only|
|1896|FirstDataGGe4|754|Account Closed|Bank account has been closed For PayPal and GoogleCheckout – the customer’s account was closed / restricted|
|1897|FirstDataGGe4|755|Subscriber Number Does Not Exist|No Account/Unable to Locate|
|1898|FirstDataGGe4|758|Subscriber Number Not Active|Account Frozen|
|1899|FirstDataGGe4|760|ACH Non-Participant|EC – Banking Institution does not accept|
|1900|FirstDataGGe4|776|Duplicate Check|Duplicate Transaction|
|1901|FirstDataGGe4|777|Original transaction was not approved|Original not approved|
|1902|FirstDataGGe4|787|Rejected Code 3 (Risk)|Decline High Risk|
|1903|FirstDataGGe4|788|Refund or partial amount is > original sale amount|Refund Greater than original sale|
|1904|FirstDataGGe4|802|Positive ID|Issuer requires further information|
|1905|FirstDataGGe4|806|Restraint|Card has been restricted|
|1906|FirstDataGGe4|811|Invalid Security Code|American Express CID is incorrect|
|1907|FirstDataGGe4|813|Invalid PIN|PIN for online debit transactions is incorrect|
|1908|FirstDataGGe4|825|No Account|Account does not exist|
|1909|FirstDataGGe4|833|Invalid Merchant|Service Established (SE) number is incorrect, closed or Issuer does not allow this type of transaction|
|1910|FirstDataGGe4|834|Unauthorized User|Method of payment is invalid for the division|
|1911|FirstDataGGe4|902|Process Unavailable|System error/malfunction with Issuer For Debit – The link is down or setup issue; contact your First Data Representative.|
|1912|FirstDataGGe4|903|Invalid Expiration|Invalid or expired expiration date|
|1913|FirstDataGGe4|904|Invalid Effective|Card not active|
|1914|FirstDataGGe4|997|Acquirer Error|Acquiring bank configuration problem. Contact your First Data representative.|
|1915|PayFuse|D|Declined. The authorizer has declined the purchase request.||
|1916|PayFuse|E|Error. A data entry error of some kind has occurred.||
|1917|PayFuse|F|Failure. A system failure of some kind has occurred.||
|1918|PayFuse|S|Same. The DTS has detected a possible duplicate transaction. You can treat this as a decline, or you can send the transaction again after adding the following special field with the AddSpecialField method: AddSpecialField("DUPEOK", "Y");.||
|1919|PayFuse|U|Unknown. An unknown processor or issuer error has occurred.||
|1920|PayFuse|X|Expired. The card has expired.||
|1921|Cybersource|DAVSNO|The credit card was accepted by the bank but refused by CyberSource because it did not.pass the AVS check. AVS result is N.||
|1922|Cybersource|DCALL|Indicates that you must call the issuing bank to proceed with the transaction.||
|1923|Cybersource|DCARDEXPIRED|CyberSource declined the request because the credit card has expired. ||
|1924|Cybersource|DCARDREFUSED|The bank declined the transaction.||
|1925|Cybersource|DCV|The credit card was accepted by the bank but refused by CyberSource because it did not pass the CVN check. ||
|1926|Cybersource|DINVALIDCARD|The credit card number did not pass CyberSource basic checks.||
|1927|Cybersource|DINVALIDDATA|Data provided is not consistent with the request. ||
|1928|Cybersource|DMISSINGFIELD|The request is missing a required field.||
|1929|Cybersource|DNOAUTH|A request was made to capture or reverse an order for which there is no corresponding, unused authorization record. ||
|1930|Cybersource|DNOTVOIDABLE|The capture or credit is not voidable because the capture or credit information has already been submitted to your processor. Or, you requested a void for a type of transaction that cannot be voided.||
|1931|Cybersource|ESYSTEM|System error.||
|1932|Cybersource|ETIMEOUT|The request timed out.||
