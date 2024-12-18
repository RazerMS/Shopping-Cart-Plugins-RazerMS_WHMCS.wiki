Installations

- Download this plugin, Extract/Unzip the files. ( 
[Shopping-Cart-Plugins-Fiuu_WHMCS.zip](https://github.com/user-attachments/files/18176151/Shopping-Cart-Plugins-Fiuu_WHMCS.zip)
 )


- Upload or copy those file and folder into your cart root folder

```
<WHMCS Root Directory>/images/logo_rms.gif
  
<WHMCS Root Directory>/modules/gateways/rms.php
  
<WHMCS Root Directory>/modules/gateways/callback/fiuu_callback.php
```
- Login to WHMCS Admin Site.

- Click on Setup > Payments > Payment Gateways. 

- On “Activate Gateway” drop down menu, Choose “RMS Online Payment Gateway” and click the [Activate] button.

- Fill in your RazerMS Merchant ID and RazerMS Verify Key. You can have the verify key from RazerMS Merchant Profile
 
- Now, access your RazerMS merchant account using the loginID and password provided to you.

- Click on the "Merchant Profile" tab above.

- In the Return URL field enter the following URL:
  
```
<WHMCS Root Directory>/modules/gateways/return/fiuu_return.php
```
- Tick Enable Return URL with IPN to enable IPN on return URL [Optional]

- In the Notification URL field enter the following URL:
  
```
<WHMCS Root Directory>/modules/gateways/notify/fiuu_notify.php
```
- Tick Enable Notification URL with IPN to enable IPN on notification [Optional]

- In the Callback URL field enter the following URL:
  
```
<WHMCS Root Directory>/modules/gateways/callback/fiuu_callback.php
```

- Tick Enable Callback URL with IPN to enable IPN on callback [Optional]

- Click on "Update"

- You are done! 