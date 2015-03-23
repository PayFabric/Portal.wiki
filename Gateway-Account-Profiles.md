# Summary

PayFabric support multiple and growing payment gateways. Each gateway will have their own setup information , therefore PayFabric support these setup with a flexible way. As you are switching the "Connector" field on the Gateway Account Profiles page, the "Gateway Fields" section will be refreshed in accordance with your selection.

And currently, PayFabric support below gateways.
* Payflowpro (Paypal)
* FristData GGe4
* USAePey
* Authorize.Net
* WorldPay
* Cybersource
* Moneris
* PayFuse
* Paymentech

We only listed the minimum required fields for **sandbox** environment to get the testing running. Live environment of gateways will have same field list but different field values. You might want to go back [Setup Gateway Account](https://github.com/PayFabric/Portal/wiki#setup-gateway-account) to review the process of creating a gateway account profile on PayFabric.

## Payflowpro

| Field         | Test Value                   | 
| ------------- |:---------------------------- | 
| Server.Address| pilot-payflowpro.paypal.com  | 
| Server.Port| 443      |
| Partner  | Allocated by Gateway      |
| Vendor   | Allocated by Gateway      |
| UserID   | Allocated by Gateway      |
| Password | Allocated by Gateway      |

## FirstData GGe4

| Field         | Test Value                   | 
| ------------- |:---------------------------- | 
| Server.Url      | https://api.demo.globalgatewaye4.firstdata.com/transaction/v12 | 
| APIKeyID        | Allocated by Gateway      |
| HMACKey         | Allocated by Gateway      |
| GatewayID       | Allocated by Gateway      |
| GatewayPassword | Allocated by Gateway      |

## USAePay

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address      | test | 
| Server.Port         | 443 |
| SourceKey           | Allocated by Gateway      |
| TestMode            | False      |

## Authorize.Net

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address      | https://test.authorize.net/gateway/transact.dll | 
| Server.Port         | 443 |
| LoginID             | Allocated by Gateway      |
| TransactionKey      | Allocated by Gateway|
| TestMode            | False|
| Version             | 3.1|

## WorldPay

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Url           | https://trans.worldpay.us/Web/services/TransactionService | 
| AcctID               | Allocated by Gateway      |
| SubID                | Allocated by Gateway      |
| MerchantPIN          | Allocated by Gateway      |

## Cybersource

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address       | ics2test.ic3.com | 
| MerchantID           | Allocated by Gateway |
| CurrencyCode         | Allocated by Gateway |

For gateway cybersource, there's a small difference. Gateway requires merchant use X509 certification file. You will see the two file uploading textbox on PayFabric like below:

![fileuploading](https://s3-us-west-1.amazonaws.com/github-screenshot-repository/v2/gateway_cybersource.png)

You will have to upload your X509 files allocated from gateway.

## Moneris

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address       | https://esqa.moneris.com:43924/gateway2/servlet/MpgRequest | 
| Server.Port          | Leave Blank          |
| StoreID              | Allocated by Gateway |
| APIToken             | Allocated by Gateway |
| eCommerceIndicator   | Allocated by Gateway |

## PayFuse

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address       | https://xmlic.cts.payfuse.com | 
| Server.Port          | 443          |
| UserName             | Allocated by Gateway |
| Password             | Allocated by Gateway |
| Alias                | Allocated by Gateway |
| Mode                 | Y                    |
| CurrencyCode         | 840                  |

Please note the "CurrencyCode" field is for US Dollar. If you are using PayFuse collecting money from other countries, you may consult to your gateway support to get the actual currency code. PayFabric will use the currency code on transaction when processing transaction.

## Paymentech

| Field                | Test Value                   | 
| -------------------- |:---------------------------- | 
| Server.Address       | https://orbitalvar1.paymentech.net/authorize | 
| MerchantID           | Allocated by Gateway|
| BIN                  | Allocated by Gateway |
| TerminalID           | Allocated by Gateway |
| IndustryType         |  Allocated by Gateway |
| CurrencyCode         |  Allocated by Gateway |
| CurrencyExponent    |  Allocated by Gateway |