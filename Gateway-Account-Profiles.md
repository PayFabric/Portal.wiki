# Summary

PayFabric support multiple and growing payment gateways. Each gateway will have their own setup information , therefore PayFabric support these setup with a flexible way. As you are switching the "Connector" field on the Gateway Account Profiles page, the "Gateway Fields" section will be refreshed in accordance with your selection.

![gateway](http://repo.payfabric.com/userguide/gateway3.jpg)

And currently, PayFabric support setup of below gateways.
* Payflowpro (Paypal)
* FirstData
* FristData GGe4
* USAePey
* Authorize.Net
* WorldPay

Below we will explain more by each gateway. We only listed the minimum required fields for **sandbox** environment to get the testing running. Live environment will have same fields but different field values. You might want to go back [Setup Gateway Account](https://github.com/PayFabric/Portal/wiki#setup-gateway-account) to review the process on PayFabric Portal.

## Payflowpro

| Field         | Test Value                   | 
| ------------- |:---------------------------- | 
| Server.Address| pilot-payflowpro.paypal.com  | 
| Server.Port| 443      |
| Partner  | Allocated by Gateway      |
| Vendor   | Allocated by Gateway      |
| UserID   | Allocated by Gateway      |
| Password | Allocated by Gateway      |

## FirstData

| Field         | Test Value                   | 
| ------------- |:---------------------------- | 
| Server.Url    | https://ws.merchanttest.firstdataglobalgateway.com/fdggwsapi/services/order.wsdl | 
| Username      | Allocated by Gateway      |
| Password      | Allocated by Gateway      |
| Result        | Live     |
| Origin        | ECI      |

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
| AcctID               | 443 |
| SubID                | Allocated by Gateway      |
| MerchantPIN          | Allocated by Gateway      |
