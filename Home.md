# Quick Start in Five Minutes
To begin integrating with PayFabric, developers will first need to pre-configure a few thing on their PayFabric portal. In the simplest scenario where you are just consuming the **Payment APIs**, you must
* [Sign up a PayFabric Account](https://github.com/PayFabric/Portal/wiki#Sign-up)
* [Define Devices](https://github.com/PayFabric/Portal/wiki#define-devices)
* [Setup a Gateway Account](https://github.com/PayFabric/Portal/wiki#setup-gateway-account)


## Sign Up

The process of registering an account for Sandbox PayFabric is similar to other web applications in general. You will navigate your browser to ``https://www.payfabric.com``, click 'Sign up' link, and populate all necessary fields of registration form before submitting. Soon you will receive an activation email from support@payfabric.com containing an activation link which you must click on to confirm your registration.


## Sign In

Click on the 'click here' link on the activation page to login to PayFabric portal with your activated account.  You may log back in by navigating to ``https://www.payfabric.com`` then clicking the 'Sign in' link, or by navigating to ``https://www.payfabric.com/portal`` directly.


## Access PayFabric Service
Click 'Access PayFabric Sandbox' to start using test PayFabric payment service.

## Define Devices
You must create at least one device ([Glossary](https://github.com/PayFabric/Portal/#glossary)) before consuming Payment APIs. To populate a new Device ID, navigate through **Settings > DEV Central > Devices**, then you will be redirected to "Device Management" page. Initially, this screen has only one **Generate** button. Click that button, populate "Device Name", "Password" and "Confirm Password", then click "Save". Next you will see this screen. 

![device id](https://s3-us-west-1.amazonaws.com/github-screenshot-repository/v2/deviceid.png)

You may continue adding multiple devices based on the business needs of your company. Normally, there will be one device corresponding to each kind of application. Different applications may have different demands when displaying the PayFabric hosted payment page. This is where **PayFabric Theme** coming into the picture. A "Theme" can be assigned to a device enabling the PayFabric hosted page to get a specific UI when loading at that device. Notice the column named "Default Theme" in the grid pictured above. Until you've created your first theme, you will see the message "You don't have a theme, you can go to Theme page to create one". 

The "Themes" page can be displayed by navigating to **Settings > DEV Central > Themes** on the left menu. You will be landing on below page. To create a new theme, you can click the button "Create New" and save. The below screen demos the simplest example, that is, change all the hyperlink's font color to red. And of course, you can add more css code here to affect the PayFabric hosted payment/wallet page. However, if you don't utilize the PayFabric hosted payment/wallet page, you can feel free to leave it blank.

![themes](https://s3-us-west-1.amazonaws.com/github-screenshot-repository/v2/themes.png)

After this step you can go back to "Device Management" page to configure the "Default Theme" for your device. Besides configuring the theme for this device, you can also "Change" device name, "Reset" device password, "Revoke" the device, or "Delete" this device. "Revoke" device will regenerate a new GUID is the case of a security concerns.

> Please keep your device id and password secure.  To keep your device secure it is recommended to periodically change your device password.


## Setup Gateway Account
Merchant's gateway account information must be encrypted and stored on PayFabric before any transactions can be submitted for processing. By navigating through **Settings > Gateway Account**, you can open the page to create new gateway account profiles.  By clicking "+ Add New Gateway" link > "Use your Existing Gateway" button, the screen below will be displayed. Use the credentials provided by your payment gateway to populate all of the necessary fields on this form.

![gateway 2](https://s3-us-west-1.amazonaws.com/github-screenshot-repository/v2/gateway_profile.png)

The four fields above the "Gateway Fields" section are required by PayFabric system, whereas, those fields within the "Gateway Fields" section are required by gateway.  Each different gateway will have its own required fields. The explanation of PayFabric fields are described below.  We introduce the gateway fields in a separate section.

| Field                | Definition   | 
| :--------------------|:-------------| 
| Name                 | Gateway account profile name to identify the record. Must be unique. | 
| Connector            | Corresponding to payment gateways supported by PayFabric. | 
| Processor            | Filtered by Connector. These are corresponding to the bank processors belonging to a specific payment gateway. |
| Card Class           | Credit or ECheck. These are tender types which this connector and processor can support.|  

After choosing a connector the "Gateway Fields" section will be displayed.  There the merchant will populate the necessary fields. For in-depth details about the required fields for each gateway, refer to the [Gateway Account Profiles](https://github.com/PayFabric/Portal/wiki/Gateway-Account-Profiles) page.

That's it! You are now ready to call the PayFabric Payment API. See more details [here](https://github.com/PayFabric/APIs/tree/master) on the functionalities of our PayFabric API.

# Advanced Settings
For those developers who want to integrate **PayFabric Hosted Payment Page (PCI DSS Certified)** 
* [PayFabric Settings](https://github.com/PayFabric/Portal/wiki/PayFabric-Settings)
* [L2/3 Fields Default](https://github.com/PayFabric/Portal/wiki/L2-and-L3-Fields-Default)
* [Receipt Email](https://github.com/PayFabric/Portal/wiki/Payment-Receipt)
* [Themes](https://github.com/PayFabric/Portal/wiki/Themes)