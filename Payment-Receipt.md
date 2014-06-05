# Summary
Merchant can turn on the feature that send payment receipt to end customer after a transaction is processed. To do this, navigate through **Main > Configuration > Receipt Email**. Below is the screen:

![receipt](http://repo.payfabric.com/userguide/emailreceipt.jpg)

### Send to Customer
Once checked, PayFabric will send receipt to customer once a transaction is processed. The email address of customer which will receive receipts is the email address in the billing address. The billing email address must be present for each transaction.

### Send to
The purpose of this field is to setup the addtional email addresses which are able to receive the copy of receipt. Normally, it's a staff in merchant's company.

### Subject
Setup email subject.

### Body
Setup the email template. PayFabric support to setup seperate email templates for different transaction types and different tender types. The textboxes accepts html tags. PayFabric automatically setup a simple email template as below, you can preivew the email template by clicking the "preview" button on the right bottom corner of each textbox.

![sample](http://repo.payfabric.com/userguide/emailreceipt2.png)

### Template Parameters
Following parameters are able to be embeded into email templates:
* \[\[Customer Name\]\]
* \[\[Company Name\]\]
* \[\[Company Address\]\]
* \[\[Transaction Key\]\]
* \[\[Transaction Date\]\]
* \[\[Transaction Amount\]\]
* \[\[Transaction Status\]\]
* \[\[Transaction Type\]\]
* \[\[Masked Account Number\]\]
* \[\[Line Items\]\]