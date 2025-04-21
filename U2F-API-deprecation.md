With the release of the Chrome 95 update and future releases, U2F API for interacting with the Ledger devices will be progressively deprecated.

The third-party wallets and decentralized applications that involve the connection of the Ledger device with the old standard will not be accessible when the full deprecation takes place, expected in February 2022 with the Chrome 98 release.

Affected third-party wallets and decentralized applications will have to migrate to the new standards. Popular wallets like Metamask, Yoroi, MyEtherWallet, and others already put in place [WebHID](https://developer.mozilla.org/en-US/docs/Web/API/WebHID_API) and/or [WebUSB](https://wicg.github.io/webusb/) connection methods that will replace the deprecated U2F in the future.

If you will face a U2F error while connecting to a third-party wallet, that could be a result of this standard deprecation. In that case, **reach out** to wallet support with the error screenshot and explain the steps you took.



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



## Solutions

While the developers of the third-party wallets or of decentralized applications will be adding the support of the new standards to their services, you can connect your Ledger device by using alternative solutions.

Switching connection method

Some wallets may offer to users manually choose amongst the connection options. For example, a third-party wallet [Adalite](https://adalite.io/) for Cardano (ADA) has an option to choose between U2F (which is going to be deprecated soon), WebUSB, and WebHID. In this case, **the most stable method** to connect your Ledger device will be **WebHID**. 

<img height="379" width="297" alt="images/adalite.png.png" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_360020669680A.png" />

If you encounter a U2F error during the connection to the third-party wallet, check in the wallet settings if the wallet provides an option to switch between different connection methods and choose WebHID as the most preferable option. 

Connecting with Metamask

You can connect to most decentralized applications by using the [Metamask](https://metamask.io/) extension in your Browser. An extensive guide is available on our [Help Center here.](https://support.ledger.com/article/4404366864657-zd) If you face a problem during the connection of your Ledger device to Metamask, make sure to check the [article](https://support.ledger.com/article/360020871157-zd) solving the most common issues during the connection.   

Using WalletConnect

Alternatively, you can use[ **WalletConnect** ](https://walletconnect.org/)in **Ledger Live**. **WalletConnect** is an open-source protocol that allows you to securely interact with any decentralized applications on desktop and mobile.

You can connect to decentralized applications through **WalletConnect** with Ledger Live mobile instead of using the native **Ledger** integration in third-party wallets. Learn how to use **WalletConnect** with **Ledger Live** in [this article.](https://support.ledger.com/article/360018444599-zd)

<img height="1260" width="726" alt="images/IMG_7681.jpeg.jpeg" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_360020669680B.jpg" />