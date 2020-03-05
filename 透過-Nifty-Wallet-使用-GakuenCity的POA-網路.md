#### 安裝適用於Google Chrome的Nifty Wallet擴充插件
從 [Google Chrome線上應用程式商店
](https://chrome.google.com/webstore/detail/nifty-wallet/jbdaocneiiinmjbjlgalhcelgbejmnid) 安裝Nifty Wallet

Nifty Wallet 的 [Github](https://github.com/poanetwork/nifty-wallet/releases)

### 連接到POA網路

1. 單擊瀏覽器擴充插件區域上面的紫色錢包，打開功能頁，然後點擊功能頁左上角的網路下拉選單，從下拉選單中選擇“Custom RPC”

2. 輸入一個RPC連接URL（但是如果MoC明確為您提供了另一個RPC URL，則應使用它）。

- 主網: `https://infura.xyd4.com`
- 測試網: `https://infura.pzhacm.org`

注意: _以下螢幕擷取畫面中的url只是一個示例_

![Connect Nifty Wallet to POA Network](https://github.com/GakuenCity/wiki/blob/master/assets/imgs/getting-started/wallets/niftywallet/nw-rpc.gif)


### 密鑰匯入
1. 單擊右上角的帳戶圖標，然後單擊“Import Account”。

2. 您可以透過兩種方式導入帳戶：使用私鑰或透過導入KeyStore JSON檔。 您可以使用“Select Type”下拉選單在選項之間切換。

- 要使用私鑰，請將您錢包的私鑰貼在“Paste your private key string here”中，然後點擊“Import”
- 要透過KeyStoreJSON檔導入，請轉到“Select Type”下拉列表，然後選擇“JSON File”選項。 然後單擊“Choose File”並瀏覽您的文件系統以找到KeyStore。 輸入密鑰庫文件的密碼，然後單擊“Import”。
