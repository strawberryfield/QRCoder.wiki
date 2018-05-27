1. [Introduction to the "Payload Generator"](#1-introduction-to-the-payload-generator)   
2. [Overview of the different payload types](#2-overview-of-the-different-payload-types)   
3. [Usage of the payload generators](#3-usage-of-the-payload-generators)   
   3.1 [BezahlCode](#31-bezahlcode)   
   3.2 [Bitcoin Payment Address](#32-bitcoin-payment-address)   
   3.3 [Bookmark](#33-bookmark)   
   3.4 [Calendar events (iCal/vEvent)](#34-calendar-events-icalvevent)   
   3.5 [ContactData (MeCard/vCard)](#35-contactdata-mecardvcard)   
   3.6 [Geolocation](#36-geolocation)   
   3.7 [Girocode](#37-girocode)   
   3.8 [Mail](#38-mail)   
   3.9 [MMS](#39-mms)   
   3.10 [Monero address/payment](#310-monero-addresspayment)   
   3.11 [One-Time-Password](#311-one-time-password)   
   3.12 [Phonenumber](#312-phonenumber)   
   3.13 [Shadowsocks configuration](#313-shadowsocks-configuration)   
   3.14 [Skype call](#314-skype-call)   
   3.15 [Slovenian QR Code for UPN QR Forms](#315-slovenianupnqr)   
   3.16 [SMS](#316-sms)   
   3.17 [SwissQrCode (ISO-20022)](#317-swissqrcode-iso-20022)   
   3.18 [URL](#318-url)   
   3.19 [WhatsAppMessage](#319-whatsappmessage)   
   3.20 [WiFi](#320-wifi)   
4. [Development of own payload types](#4-development-of-own-payload-types)


## 1. Introduction to the "Payload Generator"
The payload generator is one of the things, which make the QRCoder unique. It's a class which helps to generate special payloads (=the text encoded in QR codes) that will start different actions on the device which scans the QR code.

Indeed a QR code can only encode a string (of text), but if this string has a special format, most* QR code scanners will perform a predefined action.

To help you to create these special formatted payload strings, we implemented the payload generators. These are easy-to-use classes, which check your data for invalid inputs and "automagically" create the fitting payload strings for you.

**Info:** *Keep in mind, that all payload types stand and fall with the commitment between QR encoders and QR scanner apps. Special payload types aren't defined in the QR code standard (ISO/IEC 18004). Most of the QR code scanner apps are able to interpret the payload types described on this page. But in a real world application you should test your QR codes against the scanners your users will use.*

***

## 2. Overview of the different payload types
Right now there are 19 different payload generators. To get a quick overview, have a look at the following table.

| (Class-)Name | What does it do, when scanned? | Specification |
| --- | --- | --- |
|BezahlCode|Opens the banking app for bank transfers, debits and banker's order. It's common in German-speaking countries and competes with the more common GiroCode.|[Bezahlcode specification](http://www.bezahlcode.de/wp-content/uploads/BezahlCode_TechDok.pdf)|
|BitcoinAddress|Starts Bitcoin app for transfers.|[BIP 0021](https://github.com/bitcoin/bips/blob/master/bip-0021.mediawiki)|
|Bookmark|Saves a bookmark to the default webbrowser.|[NTTdocomo MEBKM](https://translate.google.com/translate?sl=auto&tl=en&js=y&prev=_t&hl=de&ie=UTF-8&u=https%3A%2F%2Fwww.nttdocomo.co.jp%2Fservice%2Fdeveloper%2Fmake%2Fcontent%2Fbarcode%2Ffunction%2Fapplication%2Fbookmark%2F&edit-text=)|
|CalendarEvent|Adds an event to the user's calendar. Supports iCal and vEvent format.|[RFC 5545](https://tools.ietf.org/html/rfc5545)|
|ContactData|Adds a contact to the user's address book. Supports MeCard, vCard 2.1, vCard 3.0 and vCard 4.0 format.|[NTTdocomo MeCard](https://web.archive.org/web/20160304025131/https://www.nttdocomo.co.jp/english/service/developer/make/content/barcode/function/application/addressbook/index.html), [RFC 2425 (vCard 2.1)](https://tools.ietf.org/html/rfc2425), [RFC 2426 (vCard 3.0)](https://tools.ietf.org/html/rfc2426), [RFC 6350 (vCard 4.0)](https://tools.ietf.org/html/rfc6350)|
|Geolocation|Opens the maps app and shows the given location or opens Google Maps in browser.|[RFC 5870](https://tools.ietf.org/rfc/rfc5870)|
|Girocode|Opens the banking app for bank transfers. It's common in the European region and competes with the less common BezahlCode.|[EPC069-12](http://www.europeanpaymentscouncil.eu/index.cfm/knowledge-bank/epc-documents/quick-response-code-guidelines-to-enable-data-capture-for-the-initiation-of-a-sepa-credit-transfer/epc069-12-quick-response-code-guidelines-to-enable-data-capture-for-the-initiation-of-a-sepa-credit-transfer1/)|
|Mail|Opens the default email app and composes a new message. Supports *mailto:*, *MATMSG:* and *smtp:* format.|[RFCRFC 6068](https://tools.ietf.org/html/rfc6068), [NTTdocomo MATMSG](https://translate.google.com/translate?hl=de&sl=ja&tl=en&u=https%3A%2F%2Fwww.nttdocomo.co.jp%2Fservice%2Fdeveloper%2Fmake%2Fcontent%2Fbarcode%2Ffunction%2Fapplication%2Fmail%2F), [smtp URI scheme](https://www.iana.org/assignments/uri-schemes/prov/smtp)|
|MMS|Opens the standard messaging app and composes a new MMS. Either in *mmsto:* or in *mms:* format.|[RFC draft (mmsto)](https://tools.ietf.org/html/draft-wugofski-mms-uri-scheme-00), [Data Services: Whitepaper (mms)](https://ns-cdn.neustar.biz/creative_services/biz/neustar/www/resources/whitepapers/data-services/npac-uri-format-whitepaper.pdf)|
|MoneroTransaction|Opens the Monero wallet with transaction details.|[Monero URI scheme](https://github.com/monero-project/monero/wiki/URI-Formatting)|
|OneTimePassword|Encoded secret keys. May be used in combination with Google Authenticator for example.|[Key URI Format](https://github.com/google/google-authenticator/wiki/Key-Uri-Format)|
|PhoneNumber|Opens the phone's dialer app with given number.|[RFC 3966](https://tools.ietf.org/html/rfc3966)|
|ShadowSocksConfig|Opens ShadowSocks app with given configuration.|[ShadowSocks URI scheme](https://github.com/shadowsocks/shadowsocks/wiki/Generate-QR-Code-for-Android-or-iOS-Clients)|
|SkypeCall|Opens Skype app and calls given contact.|[Skype URI API reference](https://msdn.microsoft.com/en-us/library/office/dn745882.aspx)|
|SlovenianUpnQr|Used for creation of Slovenian QR Code for UPN QR Forms (UPN = __Univerzalni plačilni nalog__ - Universal Payment Order).|[Technical description](https://www.upn-qr.si/uploads/files/Tehnicni%20standard%20UPN%20QR.pdf), [Advice for programmers](https://www.upn-qr.si/uploads/files/NavodilaZaProgramerjeUPNQR.pdf)|
|SMS|Open SMS app and composes new message. Supports *sms:*, *sms:* (for iOS) and *SMSTO:* format.|[RFC 5724 (sms)](https://tools.ietf.org/html/rfc5724), [sms URI for iOS](http://stackoverflow.com/a/39572784/251719), [SMSTO (not common)](https://books.google.de/books?id=znquwoVIPGwC&pg=PA319&lpg=PA319&dq=%22smsto%22+specification&source=bl&ots=y3M-NvOaY8&sig=9VmWcLLa1nhYh84PNfwL9-TIegY&hl=en&sa=X&ved=0ahUKEwjvxsfft_LTAhVDnRoKHeMBCUMQ6AEIWzAI#v=onepage&q=%22smsto%22%20specification&f=false)|
|SwissQrCode|Opens a banking app for bank transfer or donations. Mostly common in Switzerland. Will be part of the new "QR-Rechnung" (former Einzahlungsschein).|[ISO 20022](https://www.paymentstandards.ch/dam/downloads/ig-qr-bill-de.pdf)|
|Url|Opens the given URL in default webbrowser.|[RFC 3986](https://tools.ietf.org/html/rfc3986)|
|WhatsAppMessage|Open whatsapp, lets you choose a contact and composes a new message with given text.|[WhatsApp URL Scheme](https://www.whatsapp.com/faq/en/iphone/23559013)|
|WiFi|When scanned, the scanning device can login to the given WiFi without typing the credentials.|[Short description](https://www.reddit.com/r/InternetIsBeautiful/comments/33evqp/generate_a_qr_code_for_wifi_networks/cqkhhoa/)|

***

## 3. Usage of the payload generators
### 3.1 BezahlCode

**Classname/Classfile:** BezahlCode / PayloadGenerator.cs

#### When to use?
Use it for banking (inlcuding bank transfers, debits, bank contacts and banker's order). It's used in German-speaking countries and competes with the more common GiroCode.

#### How to use it - simple way
The following code generates a payload for a simple SEPA payment to Wikimedia.
```csharp
BezahlCode generator = new BezahlCode(BezahlCode.AuthorityType.singlepaymentsepa, "Wikimedia", iban: "DE33100205000001194700", bic: "BFSWDE33BER", amount: 25.00m);
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There are four overloads:

**Overload 1**   
Description: Creates a payload for SEPA-based payments and transfers

|Parameter name|Type|Default|Description|
|---|---|---|---|
|authority|AuthorityType||Type of the bank transfer|
|name|string||Name of the receiver (Empfänger)|
|iban|string||IBAN|
|bic|string||BIC|
|amount|decimal||Amount (Betrag)|
|periodicTimeunit|string|""|Unit of intervall for payment ('M' = monthly, 'W' = weekly)|
|periodicTimeunitRotation|int|0|Intervall for payment. This value is combined with 'periodicTimeunit'|
|periodicFirstExecutionDate|DateTime?|null|Date of first periodic execution|
|periodicLastExecutionDate|DateTime?|null|Date of last periodic execution|
|creditorId|string|""|Creditor id (Gläubiger ID)|
|mandateId|string|""|Manadate id (Mandatsreferenz)|
|dateOfSignature|DateTime?|null|Signature date (Erteilungsdatum des Mandats)|
|reason|string|""|Reason (Verwendungszweck)|
|sepaReference|string|""|SEPA reference (SEPA-Referenz)|
|currency|Currency|Currency.EUR|Currency (Währung)|
|executionDate|DateTime?|null|Execution date (Ausführungsdatum)||

**Overload 2**   
Description: Creates a payload for non SEPA-based payments and transfers

|Parameter name|Type|Default|Description|
|---|---|---|---|
|authority|AuthorityType||Type of the bank transfer|
|name|string||Name of the receiver (Empfänger)|
|account|string||Bank account (Kontonummer)|
|bnc|string||Bank institute (Bankleitzahl)|
|amount|decimal||Amount (Betrag)|
|periodicTimeunit|string|""|Unit of intervall for payment ('M' = monthly, 'W' = weekly)|
|periodicTimeunitRotation|int|0|Intervall for payment. This value is combined with 'periodicTimeunit'|
|periodicFirstExecutionDate|DateTime?|null|Date of first periodic execution|
|periodicLastExecutionDate|DateTime?|null|Date of last periodic execution|
|reason|string|""|Reason (Verwendungszweck)|
|postingKey|int|0|Transfer Key (Textschlüssel, z.B. Spendenzahlung = 69)|
|currency|Currency|Currency.EUR|Currency (Währung)|
|executionDate|DateTime?|null|Execution date (Ausführungsdatum)|


**Overload 3**   
Description: Creates a payload for exchange of bank/payment contact data

|Parameter name|Type|Default|Description|
|---|---|---|---|
|authority|AuthorityType||Type of the bank transfer|
|name|string||Name of the receiver (Empfänger)|
|account|string|""|Bank account (Kontonummer)|
|bnc|string|""|Bank institute (Bankleitzahl)|
|iban|string|""|IBAN|
|bic|string|""|BIC|
|reason|string|""|Reason (Verwendungszweck)|

**Overload 4**   
Description: Generic constructor used by overload 1 and 2. 

|Parameter name|Type|Default|Description|
|---|---|---|---|
|authority|AuthorityType||Type of the bank transfer|
|name|string||Name of the receiver (Empfänger)|
|account|string||Bank account (Kontonummer)|
|bnc|string||Bank institute (Bankleitzahl)|
|iban|string||IBAN|
|bic|string||BIC|
|amount|decimal||Amount (Betrag)|
|periodicTimeunit|string|""|Unit of intervall for payment ('M' = monthly, 'W' = weekly)|
|periodicTimeunitRotation|int|0|Intervall for payment. This value is combined with 'periodicTimeunit'|
|periodicFirstExecutionDate|DateTime?|null|Date of first periodic execution|
|periodicLastExecutionDate|DateTime?|null|Date of last periodic execution|
|creditorId|string|""|Creditor id (Gläubiger ID)|
|mandateId|string|""|Manadate id (Mandatsreferenz)|
|dateOfSignature|DateTime?|null|Signature date (Erteilungsdatum des Mandats)|
|reason|string|""|Reason (Verwendungszweck)|
|postingKey|int|0|Transfer Key (Textschlüssel, z.B. Spendenzahlung = 69)|
|sepaReference|string|""|SEPA reference (SEPA-Referenz)|
|currency|Currency|Currency.EUR|Currency (Währung)|
|executionDate|DateTime?|null|Execution date (Ausführungsdatum)|
|internalMode|int|0|Only used for internal state handdling|

#### Good to know
BezahlCode is a format which competes with the GiroCode. Both can be used for banking purposes but GiroCode is a little more common and newer. Nevertheless BezahlCode has some more features like periodic transfer and debits. So before choose one of both, check which one fits your needs and which one is better supported by your users and their QR code scanner apps.

***

### 3.2 Bitcoin Payment Address

**Classname/Classfile:** BitcoinAddress / PayloadGenerator.cs

#### When to use?
Use this payload to share Bitcoin addresses or initiate  Bitcoin payments.

#### How to use it - simple way

```csharp
BitcoinAddress generator = new PayloadGenerator.BitcoinAddress("175tWpb8K1S7NmH4Zx6rewF9WQrcZv245W", 1.5d);
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Creates a Bitcoin address with or without amount to transfer and message.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|address|string||Bitcoin address of the payment receiver|
|amount|double?||Amount of Bitcoins to transfer|
|label|string|null|Reference label|
|message|string|null|Referece text aka message|

#### Good to know
If you want to share only the Bitcoin address without any amount of Bitcoins, set the variable *amount* to *null*.

***

### 3.3 Bookmark

**Classname/Classfile:** Bookmark / PayloadGenerator.cs

#### When to use?
Use this payload, when you want to place a bookmark in the user's default webbrowser.

#### How to use it - simple way

```csharp
Bookmark generator = new Bookmark("http://code-bude.net", "Blog of QRCoder's father");
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Creates a bookmark payload including the bookmark title.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|url|string||Url of the bookmark|
|title|string||Title of the bookmark|

#### Good to know   
n/a

***

### 3.4 Calendar events (iCal/vEvent)

**Classname/Classfile:** CalendarEvent / PayloadGenerator.cs

#### When to use?
Use this payload to place an event to the user's calendar application.

#### How to use it - simple way

```csharp
CalendarEvent generator = new CalendarEvent("Birthday party", "Join QRCoder's fourth birthday!", "51.26118,6.6717", new DateTime(2017,10,13), new DateTime(2017,10,13), true);
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Creates an calendar event.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|subject|string||Subject/title of the calender event|
|description|string||Description of the event|
|location|string||Location (lat:long or address) of the event|
|start|DateTime||Start time of the event|
|end|DateTime||End time of the event|
|allDayEvent|bool||Is it a full day event?|
|encoding|EventEncoding|EventEncoding.Universal|Type of encoding (universal or iCal)|

#### Good to know
The parameters *description* and *location* are optional. They can be set to *null* or *string.Empty*. If you want to place an event to Apple users you should use *iCal* instead of *Universal* as *encoding*.

***

### 3.5 ContactData (MeCard/vCard)


**Classname/Classfile:** ContactData / PayloadGenerator.cs

#### When to use?
Use it, when you want to share contact data/business cards. A QR code with this payload type will add the contact data to the user's address book.

#### How to use it - simple way

```csharp
ContactData generator = new ContactData(ContactData.ContactOutputType.VCard3, "John", "Doe");
string payload = generator.ToString();


QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description:   Generates contact data payload in different formats.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|outputType|ContactOutputType||Payload output type|
|firstname|string||The firstname|
|lastname|string||The lastname|
|nickname|string|null|The displayname|
|phone|string|null|Normal phone number|
|mobilePhone|string|null|Mobile phone|
|workPhone|string|null|Office phone number|
|email|string|null|E-Mail address|
|birthday|DateTime?|null|Birthday|
|website|string|null|Website / Homepage|
|street|string|null|Street|
|houseNumber|string|null|Housenumber|
|city|string|null|City|
|zipCode|string|null|Zip code|
|country|string|null|Country|
|note|string|null|Memo text / notes|

#### Good to know
Via the parameter *outputType* you can choose between different formats. Supported formats are: vCard 2.1, vCard 3.0, vCard 4.0 and MeCard. Choose the format which fits your needs. Right now vCard 3.0 is the most used format.

***

### 3.6 Geolocation

**Classname/Classfile:** Geolocation / PayloadGenerator.cs

#### When to use?
Use this payload type when you want to share a location. You can choose between the geo-format and Google Maps links.

#### How to use it - simple way

```csharp
Geolocation generator = new Geolocation("51.26118", "6.6717");
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: The payload encodes a (geo-)location by its coordinates.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|latitude|string||Latitude with . as splitter|
|longitude|string||Longitude with . as splitter|
|encoding|GeolocationEncoding|GeolocationEncoding.GEO|Encoding type - GEO or GoogleMaps|

#### Good to know
If you use the geo-format the QR scanner app must support this tag. Most scanners do so. But if you want to be 100% on the safe side, choose Google Maps format because this generates a Google Maps (web-)link which can be interpreted by nearly any QR code scanner.

***

### 3.7 Girocode


**Classname/Classfile:** Girocode / PayloadGenerator.cs

#### When to use?
Use this payload type if you want to share payment contact information and/or bank transfer data. The Girocode is an European standard and supports SEPA payments.

#### How to use it - simple way

```csharp
Girocode generator = new Girocode("DE33100205000001194700", "BFSWDE33BER", "Wikimedia", 1337.99m);
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.M);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Generates the Girocode payload with different options.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|iban|string||Account number of the Beneficiary. Only IBAN is allowed.|
|bic|string||BIC of the Beneficiary Bank.|
|name|string||Name of the Beneficiary.|
|amount|decimal||Amount of the Credit Transfer in Euro. (Amount must be more than 0.01 and less than 999999999.99)|
|remittanceInformation|string|""|Remittance Information (Purpose-/reference text). (optional)|
|typeOfRemittance|TypeOfRemittance|TypeOfRemittance. Unstructured|Type of remittance information. Either structured (e.g. ISO 11649 RF Creditor Reference) and max. 35 chars or unstructured and max. 140 chars.|
|purposeOfCreditTransfer|string|""|Purpose of the Credit Transfer (optional)|
|messageToGirocodeUser|string|""|Beneficiary to originator information. (optional)|
|version|GirocodeVersion|GirocodeVersion. Version1|Girocode version. Either 001 or 002. Default: 001.|
|encoding|GirocodeEncoding|GirocodeEncoding. ISO_8859_1|Encoding of the Girocode payload. Default: ISO-8859-1|

#### Good to know
**Important:** As per official specification QR codes with Girocode payloads have to be generated with ECC-Level M (15%).

Girocode competes (atleast for German-speaking countries) with the Bezahlcode. Even if Girocode has less features, it is more common than Bezahlcode. So choose the right payload type in respect of your users and the features you want to use.

***

### 3.8 Mail

**Classname/Classfile:** Mail / PayloadGenerator.cs

#### When to use?
Use it when you want to prepare/compose an email. Once scanned the code opens the default mail client with the given information like receiver, subject and message.

#### How to use it - simple way

```csharp
Mail generator = new Mail("john@doe.com", "Look at this!", "Hi John, have a look at this QRCoder library!");
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table   
There are 3 overloads:

**Overload 1**   
Description: Composes an empty/new mail.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|mailReceiver|string||Receiver's email address|
|encoding|MailEncoding|MailEncoding.MAILTO|Payload encoding type. Choose dependent on your QR Code scanner app.|

**Overload 2**   
Description: Creates a new mail with subject.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|mailReceiver|string||Receiver's email address|
|subject|string||Subject line of the email|
|encoding|MailEncoding|MailEncoding.MAILTO|Payload encoding type. Choose dependent on your QR Code scanner app.|

**Overload 3**   
Description: Creates a new mail with subject and body/message.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|mailReceiver|string||Receiver's email address|
|subject|string||Subject line of the email|
|message|string||Message content of the email|
|encoding|MailEncoding|MailEncoding.MAILTO|Payload encoding type. Choose dependent on your QR Code scanner app.|

#### Good to know
n/a

***

### 3.9 MMS

**Classname/Classfile:** MMS / PayloadGenerator.cs

#### When to use?
Use it when you want to compose a MMS (message). You can choose if you want to prepare the message or just let the QR code open the messaging app with the correct phonenumber.

#### How to use it - simple way

```csharp
MMS generator = new MMS("+491701234567", "Hi John, have a look at this QRCoder library!");
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There are 2 overloads:

**Overload 1**   
Description: Generates a new MMS for the given contact.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|number|string||Receiver phone number|
|encoding|MMSEncoding|MMSEncoding.MMS|Encoding type|

**Overload 2**   
Description: (Pre-)composes a new MMS for the given contact with the given message (=subject).

|Parameter name|Type|Default|Description|
|---|---|---|---|
|number|string||Receiver phone number|
|subject|string||Text of the MMS|
|encoding|MMSEncoding|MMSEncoding.MMS|Encoding type|

#### Good to know
This payload type supports (as some of the other payload types, too) different output formats. In most cases/regions you should use the *MMSEncoding.MMS*-type.

***

### 3.10 Monero address/payment

**Classname/Classfile:** MoneroTransaction / PayloadGenerator.cs

#### When to use?
This payload opens the user's Monero client/app and prefills its dialog with the given data. Either you pass only the Monero address or you add complete payment/transaction details.

#### How to use it - simple way

```csharp
MoneroTransaction generator = new MoneroTransaction("46BeWrHpwXmHDpDEUmZBWZfoQpdc6HaERCNmx1pEYL2rAcuwufPN9rXHHtyUA4QVy66qeFQkn6sfK8aHYjA3jk3o1Bv16em");
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Generates a Monero payload.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|address|string||Receiver's monero address|
|txAmount|float?|null|Amount to transfer|
|txPaymentId|string|null|Payment id|
|recipientName|string|null|Receipient's name|
|txDescription|string|null|Reference text / payment description|

#### Good to know
n/a

***

### 3.11 One-Time-Password

**Classname/Classfile:** OneTimePassword / PayloadGenerator.cs

#### When to use?
This payload generates a one-time-password QR code which is used for credential-exchange and authentification. You may use it in combination with the Google Authenticator.

#### How to use it - simple way

```csharp
OneTimePassword generator = new OneTimePassword()
{
	Secret = "pwq6 5q55",
	Issuer = "Google",
	Label = "test@google.com",
};
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There are 0 special overloads. As can be seen in the example above these generator takes it values via properties.


|Property name|Type|Default|Description|
|---|---|---|---|
|Type|OneTimePassword AuthType|OneTimePasswordAuth Type.TOTP|Type of the one-time-password. Either TOTP or HOTP|
|Algorithm|OoneTimePassword AuthAlgorithm|OoneTimePasswordAuth Algorithm.SHA1|Algorith of the one-time-password. Either SHA1, SHA256 or SHA512|
|Issuer|string||The issuer's name|
|Secret|string||The Base32 encoded secret key|
|Label|string||The label|
|Digits|int|6|Number of digits |
|Counter|int?|null|Shall a counter be used?|
|Period|int?|30|Valid period|

#### Good to know
The payload generator builds the correct payload for you, but it can't/doesn't calculate the TOTP/HOTP secret for you.

***

### 3.12 Phonenumber

**Classname/Classfile:** PhoneNumber / PayloadGenerator.cs

#### When to use?
Use it, when you wan't to share a phonenumber or when you want to use the QR code as CTA (call-to-action). Once scanned, the code opens the dialer app on the phone.

#### How to use it - simple way

```csharp
PhoneNumber generator = new PhoneNumber("+491701234567");
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Generates a phone call payload.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|number|string||Phonenumber of the receiver|

#### Good to know
There is no right or wrong formatting of the given phonenumber. Type the number in this way, you would type it into your phone's dialer.

***

### 3.13 Shadowsocks configuration

**Classname/Classfile:** ShadowSocksConfig / PayloadGenerator.cs

#### When to use?
Use it to share ShadowSocks (Proxy) configurations. When scanned, the QR scanner app should start the ShadowSocks with the given configuration.

#### How to use it - simple way

```csharp
ShadowSocksConfig generator = new ShadowSocksConfig("45.78.47.87", 443, "laozhang", ShadowSocksConfig.Method.Aes256Cb);
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Generates a ShadowSocks configuration QR code payload.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|hostname|string||Hostname of the ShadowSocks proxy|
|port|int||Port of the ShadowSocks proxy|
|password|string||Password of the SS proxy|
|method|Method||Encryption type|
|tag|string|null|Optional tag line|

#### Good to know
The value of *port* must be in the range within 1 and 65535. The *tag* parameter is optional.

***

### 3.14 Skype call

**Classname/Classfile:** SkypeCall / PayloadGenerator.cs

#### When to use?
Use it when you want to initiate Skype calls. When scanned, the QR scanner app opens skype and calls the user given to the payload generator.

#### How to use it - simple way

```csharp
SkypeCall generator = new SkypeCall("johndoe");
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Creates a skype call action payload.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|skypeUsername|string||Skype username which will be called|

#### Good to know
n/a

***


### 3.15 SlovenianUpnQr

**Classname/Classfile:** SlovenianUpnQr / PayloadGenerator.cs

#### When to use?
Used for creation of Slovenian QR Code for UPN QR Forms (UPN = __Univerzalni plačilni nalog__ - Universal Payment Order)

#### How to use it - simple way

```csharp
var payload = new PayloadGenerator.SlovenianUpnQr(payerName, payerAddress, payerPlace, 
                                    recipientName, recipientAddress, recipientPlace, 
                                    recipientIban, 
                                    description, 
                                    amount, 
                                    recipientSiModel, recipientSiReference, 
                                    code);
//or if you need requested date of debitor’s payment (payment deadline) included
var payload = new PayloadGenerator.SlovenianUpnQr(payerName, payerAddress, payerPlace, 
                                    recipientName, recipientAddress, recipientPlace, 
                                    recipientIban, 
                                    description, 
                                    amount, 
                                    deadline,
                                    recipientSiModel, recipientSiReference, 
                                    code);

QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload.ToString(), QRCodeGenerator.ECCLevel.M, 
                                     false, false, 
                                     QRCodeGenerator.EciMode.Iso8859_2,
                                     15);
//or overloaded method                                     
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload);

QRCode qrCode = new QRCode(qrCodeData);
Bitmap qrCodeImage = qrCode.GetGraphic(5);
qrCodeImage.Save(@"GeneratedQRCode.bmp");
```

#### Parameter table

|Parameter name|Type|Max Length|Default|Description|
|---|---|---|---|---|
|payerName|string|33||Debitor (payer) name|
|payerAddress|string|33||Debitor (payer) address (Street name and house number)|
|payerPlace|string|33||Debitor (payer) place (Postal code and name)|
|recipientName|string|33||Creditor (payee) name|
|recipientAddress|string|33||Creditor (payee) address (Street name and house number)|
|recipientPlace|string|33||Creditor (payee) place (Postal code and name)|
|recipientIban|string|34||Creditor's IBAN|
|description|string|42||Description/Comment|
|amount|double|||Amount (in EUR)|
|deadline|DateTime?|||Requested date of debitor's payment|
|recipientSiModel|string|4|SI99|SI model|
|recipientSiReference|string|22||SI reference|
|code|string|4|OTHR|Purpose of Payment Code|

#### Good to know
**Important:** As per official specification Slovenian UPN QR codes have to be generated with ECC-Level M (15%), ECI Mode set to ISO8859-2, Byte mode and QR Version of 15. If you pass the Payload-class itself to the QRCoder (as shown in the last example) then you don't have to set this parameters, since the Payload-class does this automatically.

***

### 3.16 SMS

**Classname/Classfile:** SMS / PayloadGenerator.cs

#### When to use?
Use it when you want to compose a SMS (message). You can choose if you want to create the message including text or just let the QR code open the messaging app with the given phonenumber.

#### How to use it - simple way

```csharp
SMS generator = new SMS("+491701234567", "Hi John, do you remember SMS?");
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There are 2 overloads:

**Overload 1**   
Description: Generates a new SMS for the given contact.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|number|string||Receiver phone number|
|encoding|SMSEncoding|SMSEncoding.SMS|Encoding type|

**Overload 2**   
Description: (Pre-)composes a new SMS for the given contact with the given message (=subject).

|Parameter name|Type|Default|Description|
|---|---|---|---|
|number|string||Receiver phone number|
|subject|string||Text of the SMS|
|encoding|SMSEncoding|SMSEncoding.SMS|Encoding type|

#### Good to know
This payload supports different output formats. In most cases/regions you should use the *SMSEncoding.SMS*-type, which should work with the most scanner apps.

***

### 3.17 SwissQrCode (ISO-20022)

**Classname/Classfile:** SwissQRCode / PayloadGenerator.cs

#### When to use?
Opens a banking app for bank transfer or donations. Mostly common in Switzerland. Will be part of the new "QR-Rechnung" (former Einzahlungsschein). Note: Take care of the advices from the "Good to know" section.

#### How to use it - simple way

```csharp
SwissQrCode.Contact contactGeneral = new SwissQrCode.Contact("John Doe", "3003", "Bern", "CH", "Parlamentsgebäude", "1");
SwissQrCode.Iban iban = new SwissQrCode.Iban("CH2609000000857666015", PayloadGenerator.SwissQrCode.Iban.IbanType.Iban);
SwissQrCode.Reference reference = new SwissQrCode.Reference(SwissQrCode.Reference.ReferenceType.QRR, "990005000000000320071012303", SwissQrCode.Reference.ReferenceTextType.QrReference);
SwissQrCode.Currency currency = SwissQrCode.Currency.CHF;
decimal amount = 100.25m;

SwissQrCode generator = new SwissQrCode(iban, currency, contactGeneral, reference, null, amount, null, null);
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.M);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20, Color.Black, Color.White, (Bitmap)Bitmap.FromFile(Application.StartupPath + "\\CH-Kreuz_7mm.png"), 14, 1);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Generates a new Swiss Qr code.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|iban|Iban||IBAN object|
|currency|Currency||Currency (either EUR or CHF)|
|creditor|Contact||Creditor (payee) information|
|reference|Reference||Reference information|
|debitor|Contact|null|Debitor (payer) information|
|amount|decimal?|null|Amount|
|requestedDateOfPayment|DateTime?|null|Requested date of debitor's payment|
|ultimateCreditor|Contact|null|Ultimate creditor information (use only in consultation with your bank!)|
|alternativeProcedure1|string|null|Optional command for alternative processing mode - line 1|
|alternativeProcedure2|string|null|Optional command for alternative processing mode - line 2|


#### Good to know

- **Important:** As per official specification Swiss QR codes have to be generated with ECC-Level M (15%).
- **Important:** As per official specification a Swiss cross logo (can be downloaded [here](https://www.paymentstandards.ch/dam/downloads/swiss-cross.zip)) has to be drawn on the code with a size of ~14%. (Per spec the Swiss cross has to be 7mm per side and the Swiss Qr code should be printed with 46mm without queit zones or 49,2mm per side with quietzones. So we get 7/(49,2/100) = 14% icon size.)

***

### 3.18 URL

**Classname/Classfile:** Url / PayloadGenerator.cs

#### When to use?
Use it to share links/websites.

#### How to use it - simple way

```csharp
Url generator = new Url("https://github.com/strawberryfield/QRCoder/");
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Generates a link payload.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|url|string||Link url target|

#### Good to know
If you a domain (without http:// or https://) is given, the payload generater prefixes the given *url* with http://.

***

### 3.19 WhatsAppMessage

**Classname/Classfile:** WhatsAppMessage / PayloadGenerator.cs

#### When to use?
Use it to share your WhatApp pre-composed WhatsAppMessages. Once scanned, the QR code opens a WhatsApp chat with the given message.

#### How to use it - simple way

```csharp
WhatsAppMessage generator = new WhatsAppMessage("Hi John, what do you think about QR codes?");
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Generates a new WhatsApp message.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|message|string||The message text|

#### Good to know
Unfortunately it is impossible to handover a contact/phonenumber, because WhatsApp only accepts its internal contact ids, which can't be known at time of QR code creation.

***

### 3.20 WiFi

**Classname/Classfile:** WiFi / PayloadGenerator.cs

#### When to use?
Use it when you want to share WiFi credentials. Good for meetings, house partys and conventions.

#### How to use it - simple way

```csharp
WiFi generator = new WiFi("My-WiFis-Name", "s3cr3t-p4ssw0rd", WiFi.Authentication.WPA);
string payload = generator.ToString();

QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode(payload, QRCodeGenerator.ECCLevel.Q);
QRCode qrCode = new QRCode(qrCodeData);
var qrCodeAsBitmap = qrCode.GetGraphic(20);
```

#### Parameter table
There is 1 overload:

**Overload 1**   
Description: Generates WiFi login credentials.

|Parameter name|Type|Default|Description|
|---|---|---|---|
|ssid|string||SSID of the WiFi network|
|password|string||Password of the WiFi network|
|authenticationMode|Authentication||Authentification mode (WEP, WPA, WPA2)|
|isHiddenSSID|bool|false|Set flag, if the WiFi network hides its SSID|


#### Good to know
Don't get confused when choosing *authenticationMode*-parameter. The value *WiFi.Authentication.WPA* also includes not only WPA but also WPA2!

***

## 4. Development of own payload types