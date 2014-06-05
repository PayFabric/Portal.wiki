# Quick Start in 5 mins
To start integration with PayFabric, developers will have to pre-configure something on PayFabric portal. The simplest scenario is you are just consuming the **Payment APIs**, in this case, you have to
* [Register a PayFabric Account](https://github.com/PayFabric/Portal/wiki#register-payfabric-account)
* [Define Devices](https://github.com/PayFabric/Portal/wiki#define-devices)
* [Setup a Gateway Account](https://github.com/PayFabric/Portal/wiki#setup-gateway-account)

## [Register PayFabric Account](#register)
The process of registering an account of PayFabric is almost the same with other web applications in general. You will navigate your browser to ``https://sandbox.payfabric.com`` or ``https://www.payfabric.com``, click sign up link, and populate all necessary fields of registration form to submit. Later, you will receive an activation email from support@payfabric.com, which contains an activation link you have to confirm your registration. If everything goes fine, you can login PayFabric portal with your activated account.

## [Define Devices](#definedevice)
You may want to go back [Glossary](https://github.com/PayFabric/Portal#glossary) to review the concepts of "Device ID" and "Device Password". Developers have to create at least one device before consuming Payment APIs. To populate a new Device ID, navigate through **Main > DEV Central > Devices**. Below screen is what you will get if everything goes fine.

![device id](http://repo.payfabric.com/quickstart/deviceid.jpg)

By clicking "Generate" button on the top left corner, the data entry form will be displayed. And you will populate the "Device Name", "Password", and "Confirm Password". Once you successfully submitting the new record, a Device ID will be created and displayed in the gridview below. 

> Please keep your device id and password secure. If it's possible, you will want to change the device password periodically to improve the security level.


## [Setup Gateway Account](#gatewayaccount)
Merchant's gateway account information has to be encrypted and stored into PayFabric before any payment transaction can be successfully submitted onto. By navigating through **Main > Configuration > Gateway Account Profiles**, you can open the page to create new gateway account profile just like below.

![gateway](http://repo.payfabric.com/quickstart/gateway1.jpg)

By clicking the button "Create", the below screen is displayed to you. You will populate all fields in the form.

![gateway 2](http://repo.payfabric.com/quickstart/gateway2.png)

The 4 fields above the section "Gateway Fields" are required by PayFabric system, whereas, those fields within the "Gateway Fields" section are required by gateway. So that, for different gateways, the gateway fields are totally different. The explanation of PayFabric fields are as below, and we will introduce the gateway fields in seperate chapters.

| Field                | Definition   | 
| :--------------------|:-------------| 
| Name          | Gateway account profile name to identify the record. Must be unique. | 
| Connector     | Corresponding to payment gateways supported by PayFabric | 
| Processor     | Filtered by Connector. These are corresponding to the bank processors belong to a specific payment gateway. |
| Card Class    | Credit or ECheck. These are tender types this connector and process can support.|  

By picking up one connector, "Gateway Fields" section is displayed right away, which merchant will populate the neccessary fields. The details for the gateway fields are beyond the scope of this page, however you can drill down to them in [Gateway Account Profiles](https://github.com/PayFabric/Portal/wiki/Gateway-Account-Profiles).

# Advance Settings
* [PayFabric Settings](https://github.com/PayFabric/Portal/wiki/PayFabric-Settings)
* [L2/3 Fields Default](https://github.com/PayFabric/Portal/wiki/L2-and-L3-Fields-Default)
* [Receipt Email](https://github.com/PayFabric/Portal/wiki/Payment-Receipt)
* [Themes](https://github.com/PayFabric/Themes)