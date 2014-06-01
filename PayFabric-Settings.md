# Summary
Merchant navigate through `Main > Configuration > PayFabric Settings` to load web page of PayFabric Settings. We will go over them one by on in following sections.

### Accept Card Types
By Default, PayFabric can support those card types listed on Page. However, merchant can disable one or more of them by clear the selections.

### Fail On Address Mismatch
Payment gateway will check the billing address and response flags to PayFabric. By checking this option, PayFabric will write off your payment once the payment gateway doesn't pass the address verfication. PayFabric will submit a VOID payment automatically right after the previous "Sale" or "Book" transaction. 
