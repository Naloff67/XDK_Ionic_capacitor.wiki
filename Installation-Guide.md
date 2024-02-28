Welcome to the XDK_Ionic_capacitor wiki!


# How to install ! 


1. open the terminal in your IDE or you can use your system terminal console, navigate to the root of your project and input the command below : 

```
 npm install molpay-mobile-xdk-cordova

```


#### Sample : 

![image](https://github.com/Naloff67/XDK_Ionic_capacitor/assets/89504625/bd040501-5719-406a-b383-6322686ab6cf)


2. After installing the plugin, sync your Capacitor project with the native iOS and Android projects by running the following :

```
npx cap sync

```
Note : This command copies the necessary files to the native projects.For IOS after inputting the above command, go to your terminal, navigate to the iOS file, then do `pod install` 

3. add the below `div` into your `.html` file where you would like to use payment UI.

```
<div id="molpay" class="molpay"/>
```

# Prepare the Payment detail object

To Use rms-mobile-xdk-ionic_capacitor, you will need the method below.

Note : text with <> you will need to remove and place your String.


```
declare var molpay: {
  startMolpay: (
    arg0: {
      // Mandatory String. Values obtained from MOLPay.
      mp_username: string;
      mp_password: string;
      mp_merchant_ID: string;
      mp_app_name: string;
      mp_verification_key: string;

      // Mandatory String. Payment values.
      mp_amount: string; // Minimum 1.01
      mp_order_ID: string;
      mp_currency: string;
      mp_country: string;
      // Optional String.
      mp_channel: string;
      mp_bill_description: string;
      mp_bill_name: string;
      mp_bill_email: string;
      mp_bill_mobile: string;

     // Optional, String
        'mp_channel' : string;
        'mp_bill_description' : string;
        'mp_bill_name' : string;
        'mp_bill_email' : string;
        'mp_bill_mobile' : string;

    // Optional, boolean
       'mp_channel_editing' : boolean;
       'mp_editing_enabled' : boolean;

   // Optional, String.
        'mp_is_escrow': string;

// Optional, for credit card BIN restrictions and campaigns.
        'mp_bin_lock' : Array;   
    
        // Optional, for mp_bin_lock alert error.
        'mp_bin_lock_err_msg': string;
        
        // WARNING! FOR TRANSACTION QUERY USE ONLY, DO NOT USE THIS ON PAYMENT PROCESS.
        // Optional, String
        mp_request_type is string;
        'mp_transaction_id': string;        
        'mp_request_type': string;
        'mp_custom_css_url': string;
        'mp_preferred_token': string;
        'mp_tcctype': string;
    
        // Optional, boolean 
        'mp_is_recurring': boolean;
    
        // Optional, String
        'mp_allowed_channels': string;
    
        // Optional, boolean 
        'mp_sandbox_mode': boolean
    
        // Optional, boolean
        'mp_express_mode': boolean;
    
        // Optional, boolean
        'mp_advanced_email_validation_enabled': boolean;
    
        // Optional, boolean
        'mp_advanced_phone_validation_enabled': boolean;
    
        // Optional, boolean
        'mp_bill_name_edit_disabled': boolean;
        'mp_bill_email_edit_disabled': boolean;
        'mp_bill_mobile_edit_disabled': boolean;
        'mp_bill_description_edit_disabled': boolean;
    
        // Optional, String,
        'mp_language': string;
    
        // Optional,Number
        'mp_cash_waittime': number
        
        // Optional, boolean
        'mp_non_3DS': boolean;
    
        // Optional boolean
        'mp_card_list_disabled': boolean;
    
        //Optional, String
        'mp_disabled_channels': array;



    },
    arg1: (response: string) => void
  ) => void;
  closeMolpay: () => void;
};


    this.platform.ready().then((readySource) => {
      if (readySource === 'cordova') {
        // MOLPay payment details
        var paymentDetails = {
         // Optional, REQUIRED when use online Sandbox environment and account credentials.
        'mp_dev_mode': false,
    
        // Mandatory String. Values obtained from MOLPay.
        'mp_username' : 'username',
        'mp_password' : 'password',
        'mp_merchant_ID' : 'merchantid',
        'mp_app_name' : 'appname',
        'mp_verification_key' : 'vkey123', 
    
        // Mandatory String. Payment values.
        'mp_amount' : '1.10',, // Minimum 1.01
        'mp_order_ID' : 'orderid123', 
        'mp_currency' : 'MYR',
        'mp_country' : 'MY',  
     };
    });
 ```


Below are the optional fields, depending on your business preference you may add to the  `var paymentDetails` object for you to use. 

```
       
        // Optional String.but required payment values. User input will be required when values not passed.
        'mp_channel' : '', // Use 'multi' for all available channels option. For individual channel seletion, please refer to https://github.com/RazerMS/rms-mobile-xdk-examples/blob/master/channel_list.tsv.
        'mp_bill_description' : '',
        'mp_bill_name' : '',
        'mp_bill_email' : '',
        'mp_bill_mobile' : '',
        'mp_channel_editing' : false, // Option to allow channel selection.
        'mp_editing_enabled' : false, // Option to allow billing information editing.
    
        // Optional, allow channel selection. 
        'mp_channel_editing' : false,
    
        // Optional, allow billing information editing.
        'mp_editing_enabled' : false,
    
        // Optional, for Escrow.
        'mp_is_escrow': '0', // Put "1" to enable escrow
    
        // Optional, for credit card BIN restrictions and campaigns.
        'mp_bin_lock' : ['414170', '414171'],   
    
        // Optional, for mp_bin_lock alert error.
        'mp_bin_lock_err_msg': 'Only UOB allowed',
        
        // WARNING! FOR TRANSACTION QUERY USE ONLY, DO NOT USE THIS ON PAYMENT PROCESS.
        // Optional, provide a valid cash channel transaction id here will display a payment instruction screen. Required if mp_request_type is 'Receipt'.
        'mp_transaction_id': '',
        // Optional, use 'Receipt' for Cash channels, and 'Status' for transaction status query.
        'mp_request_type': '',
    
        // Optional, use this to customize the UI theme for the payment info screen, the original XDK custom.css file can be obtained at https://github.com/RazerMS/rms-mobile-xdk-examples/blob/master/custom.css.
        'mp_custom_css_url': cordova.file.applicationDirectory + 'www/custom.css',
    
        // Optional, set the token id to nominate a preferred token as the default selection, set "new" to allow new card only.
        'mp_preferred_token': '',
    
        // Optional, credit card transaction type, set "AUTH" to authorize the transaction.
        'mp_tcctype': '',
    
        // Optional, required valid credit card channel, set true to process this transaction through the recurring api, please refer the MOLPay Recurring API pdf. 
        'mp_is_recurring': false,
    
        // Optional, show nominated channels.
        'mp_allowed_channels': ['credit', 'credit3'],
    
        // Optional, simulate offline payment, set boolean value to enable. 
        'mp_sandbox_mode': true,
    
        // Optional, required a valid mp_channel value, this will skip the payment info page and go direct to the payment screen.
        'mp_express_mode': true,
    
        // Optional, extended email format validation based on W3C standards.
        'mp_advanced_email_validation_enabled': true,
    
        // Optional, extended phone format validation based on Google i18n standards.
        'mp_advanced_phone_validation_enabled': true,
    
        // Optional, explicitly force disable user input.
        'mp_bill_name_edit_disabled': true,
        'mp_bill_email_edit_disabled': true,
        'mp_bill_mobile_edit_disabled': true,
        'mp_bill_description_edit_disabled': true,
    
        // Optional, EN, MS, VI, TH, FIL, MY, KM, ID, ZH.
        'mp_language': 'EN',
    
        // Optional, Cash channel payment request expiration duration in hour.
        'mp_cash_waittime': 48,
        
        // Optional, allow bypass of 3DS on some credit card channels.
        'mp_non_3DS': true,
    
        // Optional, disable card list option.
        'mp_card_list_disabled': true,
    
        // Optional for channels restriction, this option has less priority than mp_allowed_channels.
        'mp_disabled_channels': ['credit']  
```
For more descriptive explanation on each parameter fields, you can view the provided file below : 

[XDK parameters reference](https://github.com/Naloff67/Mobile-XDK-RazerMS_Flutter/files/14415257/XDK.parameters.reference.-.Sheet1.pdf)

# Start the Payment UI 

```
molpay.startMolpay(paymentDetails, molpayCallback);

```

# Close the payment module UI


```
  closeMolpay() {
    molpay.closeMolpay();
  }
```

# Callback Function

Add the result callback function to get return results when the payment activity ended
```
        var molpayCallback = (response: string) => {
          this.presentAlert(response);
        };
```

## XDK built-in checksum validator caveats

All XDK come with a built-in checksum validator to validate all incoming checksums and return the validation result through the mp_secured_verified parameter. However, this mechanism will fail and always return false if merchants are implementing the private secret key (which the latter is highly recommended and preferable.) If you would choose to implement the private secret key, you may ignore the mp_secured_verified and send the checksum back to your server for validation.


## Private Secret Key checksum validation formula

```
chksum = MD5(mp_merchant_ID + results.msgType + results.txn_ID + results.amount + results.status_code + merchant_private_secret_key)
```

## Sample Result 

#### Sample Transaction result in JSON String :

```

{"status_code":"11","amount":"1.01","chksum":"34a9ec11a5b79f31a15176ffbcac76cd","pInstruction":0,"msgType":"C6","paydate":1459240430,"order_id":"3q3rux7dj","err_desc":"","channel":"Credit","app_code":"439187","txn_ID":"6936766"}

```

#### Parameter and meaning

- "status_code" - "00" for Success, "11" for Failed, "22" for *Pending.(*Pending status only applicable to cash channels only)
- "amount" - The transaction amount
- "paydate" - The transaction date
- "order_id" - The transaction order id
- "channel" - The transaction channel description
- "txn_ID" - The transaction id generated by Razer Merchant Services

Note : You can ignore other parameters and values not stated above and it will still show results.

#### Sample Transaction result in JSON String :

```
{"Error":"Communication Error"}
```

#### Parameter and meaning:

- "Communication Error" - Error starting a payment process due to several possible reasons, please contact Razer Merchant Services support should the error persists.


#### Possible reasons

- Internet not available
- API credentials (username, password, merchant id, verify key)
- Razer Merchant Services server offline.

### The End

That's it! You've successfully added the `Mobile-XDK-RazerMS_Ionic_Capacitor` package to your project and can now leverage its features within your application !

Note : If you ever get lost you can use the example project provided in this git so you can follow along.

