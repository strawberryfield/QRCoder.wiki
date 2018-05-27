1. [Introduction](#1-introduction)
2. [Installation](#2-installation)   
   2.1. [Via NuGet Package Manager](#21-via-nuget-package-manager)    
   2.2. [Latest/Nightly Builds](#22-latestnightly-builds)    
   2.3. [Development and sourcecode](#23-development-and-sourcecode)
3. [Basic usage](#3-basic-usage)
4. [Advanced usage](#4-advanced-usage)

## 1. Introduction

As described on the wiki's [home page](/home#how-does-qrcoders-architecture-look) the usage of QRCoder is really easy. To produce a QR Code you need only some lines of code. But if you want, you can parametrize nearly every thing. So this part of the wiki is split into simple- and advanced usage. For a quick start just read the next two paragraphs. If you want to go in detail, just have a look at the [advanced usage examples](#4-advanced-usage).

## 2. Installation
#### 2.1 Via NuGet Package Manager

For common usage just install QRCoder via NuGet. You can do this either via the graphical NuGet package manager in Visiual Studio or by using the following command in the NuGet Package Manager console:

```bash 
PM> Install-Package QRCoder 
```

#### 2.2 Latest/Nightly Builds

If you're living on the edge and want to use the really latest release, you can use the development NuGet feeds which are available under the following urls:

*NuGet V3 feed URL (Visual Studio 2015+):* ``` https://www.myget.org/F/qrcoder/api/v3/index.json ```

*NuGet V2 feed URL (Visual Studio 2012+):* ``` https://www.myget.org/F/qrcoder/api/v2 ```

#### 2.3 Development and sourcecode

If you want to have a look into the source or develop a new feature, just fork the repository or download the source code from the [repository's main page](https://github.com/strawberryfield/QRCoder).

## 3. Basic usage
After successful installtion of the QRCoder binary you can create your first QRCode with just a few lines of code. First import QRCoder via *using*-statement.

	using QRCoder;

Then create an instance of the *QRCodeGenerator*-class and call the *CreateQrCode*-method with the payload (text) you want to encode into the QR Code.

```csharp
QRCodeGenerator qrGenerator = new QRCodeGenerator();
QRCodeData qrCodeData = qrGenerator.CreateQrCode("The payload aka the text which should be encoded.", QRCodeGenerator.ECCLevel.Q);
```

Now you have the nearly ready to use QR Code inside the *qrCodeData*-variable. Now let's choose a "renderer", a Class which helps to represent this QR Code data as Graphic.

```csharp
QRCode qrCode = new QRCode(qrCodeData);
Bitmap qrCodeImage = qrCode.GetGraphic(20);
```
And that's it! now you have a Bitmap-object called "qrCodeImage" which can be saved to disk, printed, shown on an application form, etc.

### Parameters of the CreateQrCode method
You may have wondered about the *QRCodeGenerator.ECCLevel.Q*-parameter in the *CreateQrCode*-function call. So let's talk about the parameters of this function. The *CreateQrCode*-function has six parameters whereby two are mandatory and four are optional.

| Parameter name | Type | Default| Description |
| --- | --- | --- | --- |
|plainText|string||The text which shall be encoded in the QR Code. Write whatever you want. Use *PayloadGenerater*-class to make the QR Code "special"|
|eccLevel|QRCodeGenerator.ECCLevel||The error correction level. Either L (7%), M (15%), Q (25%) or H (30%). Tells how much of the QR Code can get corrupted before the code isn't readable any longer. |
|forceUtf8|bool|false|This parameter enables you to force text encoding in UTF-8. Be default (and as required by QR code ISO/IEC standard) text in Byte mode will be encoded in ISO-8859-1. Only if chars are detected, which can't be encoded in ISO-8859-1, QRCoder will switch to UTF-8.|
|utf8BOM|bool|false|This parameter enables you to set ByteOrderMark (BOM) when QRCoder uses UTF-8 for text-encoding.|
|eciMode|EciMode|EciMode.Default|This parameter allows you to specify a fixed EciMode. Possible values are: *EciMode.Default, EciMode.Iso8859_1, EciMode.Iso8859_2, EciMode.Utf8*. Use this only if you really need to. Otherwise keep the value default.|
|requestedVersion|int|-1|If set other than default (= -1), it will set a fixed QR code version. When doing so, keep in mind to choose a version that has enough space to save your payload. Otherwise use -1 and QRCoder will automatically choose the right version.|

That is everything you have to know, when creating simple QR Codes. If you want more special code, have a look at the next paragraph regarding the "advanced usage".

## 4. Advanced usage

Now, since you know the basic usage, let's have a look at the advanced "skills" of the QRCoder library. For further reading we divide these into two categories:

### Graphics related articles
- [Advanced usage: Different output formats / the renderers](Advanced-usage---QR-Code-renderers)
- [Advanced usage: QR Code raw data export](Advanced-usage---QR-Code-raw-data-export)
- Advanced usage: How to write your own QR Code renderer (*coming soon*)

### Content (payload) related articles
- [Advanced usage: The PayloadGenerator-class](Advanced-usage---Payload-generators)
- Advanced usage: How to add new payload generators (*coming soon*)

Choose one of the links above to become a QRCoder expert! And don't forget - we appreciate your feedback.