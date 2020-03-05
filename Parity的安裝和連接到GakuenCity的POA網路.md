運行與GakuenCity的區塊鏈同步的完整節點，要求您安裝Parity以太坊客戶端，並使用spec.json配置以額外的參數啟動客戶端。 這使您可以在GakuenCity的POA網路中發送/接收交易，並與已部署的智慧型合約/Dapps進行交互，簽署交易以及在GUI界面中進行更多操作。

請按照以下說明安裝Parity客戶端並連接到所需的網絡。

## 安裝Parity

### Ubuntu/Debian CentOS/Fedora 和 MacOS的Homebrew 的一鍵安裝
此方法適用於基於Ubuntu/Debian的OS 和 安裝了Homebrew的MacOS終端。 比從源代碼構建更方便。 如果您想從[源代碼](https://github.com/OpenEthereum/open-ethereum)構建或下載二進制發行版，請參見官方的[Parity發佈頁](https://github.com/OpenEthereum/open-ethereum/releases) ）。

**請使用最新版本的Parity版本**。

- 打開bash終端並在下面輸入命令，如果客戶端需要更新，只需再次運行該命令即可。

```
bash <(curl https://get.parity.io -L) -r stable
```

這將為您安裝最新正式版本的Parity客戶端。 

#### 直接下載二進制文件運行

導航到 [Parity的發佈頁](https://github.com/OpenEthereum/open-ethereum/releases) 找到最新版本，使用wget之類的工具下載相應的二進制文件
Linux可能需要爲其添加可執行權限

``` 
chmod +x parity
```
### 在Windows上安裝Parity

OpenEthereum目前已經不提供視窗操作系統現下的安裝向導，正常情況下，我們可以導航到 [Parity的發佈頁](https://github.com/OpenEthereum/open-ethereum/releases) 找到最新的 parity.exe 二進制文件，將其下載下來以後可以無需安裝直接運行

## 連接到GakuenCity的POA網路並與之同步

1. 獲取最新的 [spec.json](https://github.com/GakuenCity/chain-spec/blob/core/spec.json) 和 [bootnodes.txt](https://github.com/GakuenCity/chain-spec/blob/core/bootnodes.txt) 文件從 GakuenCity的Github.  

針對主網(live)
```
git clone -b core https://github.com/GakuenCity/chain-spec.git
```
針對測試網(test)
```
git clone -b test https://github.com/GakuenCity/chain-spec.git
```

2. 打開終端，並定位當前路徑到chain-spec資料夾

```
parity --chain /path/to/spec.json --reserved-peers /path/to/bootnodes.txt
```

如果是Windows操作系統

```
parity --chain x:\path\to\spec.json --reserved-peers x:\path\to\bootnodes.txt
```

稍等片刻即可開始同步，同步速度因當前的網路差異會有所不同。
