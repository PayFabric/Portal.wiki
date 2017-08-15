# Summary

PayFabric support multiple and growing payment gateways. Each gateway will have their own setup information , therefore PayFabric support these setup with a flexible way. As you are switching the "Connector" field on the Gateway Account Profiles page, the "Gateway Fields" section will be refreshed in accordance with your selection.

And currently, PayFabric support below gateways.
* Payflowpro (Paypal)
* FirstData GGe4 (Payeezy)
* USAePey
* Authorize.Net
* WorldPay
* Cybersource SOAP
* Cybersource
* Moneris
* Paymentech
* Forte
* FrontStream Fundraising Pro

We only listed the minimum required fields for **sandbox** environment to get the testing running. Live environment of gateways will have same field list but different field values. You might want to go back [Setup Gateway Account](https://github.com/PayFabric/Portal/wiki#setup-gateway-account) to review the process of creating a gateway account profile on PayFabric.

## Payflowpro

| Field         | Test Value                   | 
| ------------- |:---------------------------- | 
| Server.Address| pilot-payflowpro.paypal.com  | 
| Server.Port| 443      |
| Partner  | `<Obtain account info from gateway provider>`      |
| Vendor   | `<Obtain account info from gateway provider>`      |
| UserID   | `<Obtain account info from gateway provider>`      |
| Password | `<Obtain account info from gateway provider>`      |

## FirstData GGe4

| Field         | Test Value                   | 
| ------------- |:---------------------------- | 
| Server.Url      | https://api.demo.globalgatewaye4.firstdata.com/transaction/v12 | 
| APIKeyID        | `<Obtain account info from gateway provider>`      |
| HMACKey         | `<Obtain account info from gateway provider>`      |
| GatewayID       | `<Obtain account info from gateway provider>`      |
| GatewayPassword | `<Obtain account info from gateway provider>`      |

## USAePay

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address      | test | 
| Server.Port         | 443 |
| SourceKey           | `<Obtain account info from gateway provider>`      |
| TestMode            | False      |

## Authorize.Net

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address      | https://test.authorize.net/gateway/transact.dll | 
| Server.Port         | 443 |
| LoginID             | `<Obtain account info from gateway provider>`      |
| TransactionKey      | `<Obtain account info from gateway provider>`      |
| TestMode            | False|
| Version             | 3.1|

## WorldPay

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Url           | https://trans.worldpay.us/Web/services/TransactionService | 
| AcctID               | `<Obtain account info from gateway provider>`      |
| SubID                | `<Obtain account info from gateway provider>`      |
| MerchantPIN          | `<Obtain account info from gateway provider>`      |

## Cybersource SOAP

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address       | https://ics2wstesta.ic3.com:443/commerce/1.x/transactionProcessor | 
| MerchantID           | `<Obtain account info from gateway provider>` |
| TRANSACTION_Key      | `<Obtain account info from gateway provider>` |
| CurrencyCode         | `<Obtain account info from gateway provider>` |

For gateway cybersource, there's a small difference. Gateway requires merchant use X509 certification file. You will see the two file uploading textbox on PayFabric like below:

![fileuploading](https://s3-us-west-1.amazonaws.com/github-screenshot-repository/v2/gateway_cybersource.png)

You will have to upload your X509 files allocated from gateway.

## Cybersource

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address       | ics2test.ic3.com | 
| MerchantID           | `<Obtain account info from gateway provider>` |
| CurrencyCode         | `<Obtain account info from gateway provider>` |

For gateway cybersource, there's a small difference. Gateway requires merchant use X509 certification file. You will see the two file uploading textbox on PayFabric like below:

![fileuploading](https://s3-us-west-1.amazonaws.com/github-screenshot-repository/v2/gateway_cybersource.png)

You will have to upload your X509 files allocated from gateway.

## Moneris

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address       | https://esqa.moneris.com:43924/gateway2/servlet/MpgRequest | 
| Server.Port          | Leave Blank          |
| StoreID              | `<Obtain account info from gateway provider>` |
| APIToken             | `<Obtain account info from gateway provider>` |
| eCommerceIndicator   | `<Obtain account info from gateway provider>` |

## Paymentech

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address       | https://orbitalvar1.paymentech.net/authorize | 
| MerchantID           | `<Obtain account info from gateway provider>`|
| BIN                  | `<Obtain account info from gateway provider>` |
| TerminalID           | `<Obtain account info from gateway provider>` |
| IndustryType         | `<Obtain account info from gateway provider>` |
| CurrencyCode         | `<Obtain account info from gateway provider>` |
| CurrencyExponent     | `<Obtain account info from gateway provider>` |

## Forte

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address       | https://sandbox.forte.net/api/v3 | 
| OrganizationID       | `<Obtain account info from gateway provider>`|
| LocationID           | `<Obtain account info from gateway provider>` |
| APIAccessID          | `<Obtain account info from gateway provider>` |
| APISecureKey         | `<Obtain account info from gateway provider>` |

## FrontStream Fundraising Pro

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Url           | https://secureuat.artezhq.com/api/ | 
| UserName             | `<Obtain account info from gateway provider>`|
| Password             | `<Obtain account info from gateway provider>` |
| EventID              | `<Obtain account info from gateway provider>` |
| CurrencyID           | `<Obtain account info from gateway provider>` |
| OrganizationNameUDFID| `<Obtain account info from gateway provider>` |
| CustomerIDUDFID      | `<Obtain account info from gateway provider>` |
| InvoiceNumbersUDFID  | `<Obtain account info from gateway provider>` |
