# Getting Started

1. Download the repo
1. Add CliftyCore.xcframework to your app
1. Get Access Key from [https://app.clifty.io](https://app.clifty.io)
1. Set access key in AppDelegate
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        Clifty.shared.setAccessKey(key: "YOUR_API_KEY")
```
5. Call methods supported by SDK
```
NFT.getMetadata(chain: EthChain.ETHEREUM, address: "0xcF849856FAb31Bbe2510ae143722B7e67130E545", tokenid: 2) { (metadata, resp, err) in
            // Let's see it
            let toDisplay = (metadata?.name)! + "\n" + (metadata!.details ?? "") + "\n" + (metadata?.symbol)!;
            ...
        }
```


## Supported calls

* getAccountNFTs(chain: EthChain, account: String)
* getContractNFTs(chain: EthChain, contract: String)
* getMetadata(chain: EthChain, address: String, tokenid: Int)
