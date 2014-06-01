# Summary
Merchant navigate through `Main > Configuration > PayFabric Settings` to load web page of PayFabric Settings. We will go over them one by on in following sections.

### Accept Card Types
By Default, PayFabric can support those card types listed on Page. However, merchant can disable one or more of them by clear the selections.

### Fail On Address Mismatch
Payment gateways will verify the billing address. By checking this option, PayFabric will write off your payment once the address verification failed by submitting a VOID transaction automatically.

### Fail On CVV2 Mismatch
Payment gateways will verify the CSC(Card Security Code). By checking this option, PayFabric will write off your payment once the CSC verification failed by submitting a VOID transaction automatically.

### Fail On Zip Mismatch
Payment gateways will verify the Zip code. By checking this option, PayFabric will write off your payment once the zip code verification failed by submitting a VOID transaction automatically.

> Some gateways with good fraud protection service could be able to configured to deny those transactions when the billing address, zip or cvv2 verification fail. In this case, merchants don't have to check these options.

### Partial Shipping
This option is for capturing a pre-authorized transaction. By default, the capturing amount must be same with pre-authorization. By checking this option, merchant allow the capturing amount less than the original pre-authorization transaction.

### Remove Declined Batch
This setting affects the behavior that PayFabric handling [Batch Processing](). By checking this option, PayFabric will remove the declined or denied transaction from batch automatically. 

### Shipping Address Required
By default, shipping address is not required as processing transactions. Checking this option to enable this logic. But please notes this logic only applies to "Sale" and "Book" transaction types.

### Batch Number Prefix
User defined prefix for batch number.

### Maximum Amount per Transaction
Apply an up limit onto the maximum amount for each transaction

### Post URL
A URL address on public internet that PayFabric can POST to. Once a transaction is processed, no matter approved or denied, PayFabric will post the transaction status to this URL. So that the merchant's applications can get notified.

### Return URL
A URL address that PayFabric can redirect to once a transaction is processed. the response fields will be encoded and attached into query string.

### Transaction Key Prefix
User defined prefix for transaction.
