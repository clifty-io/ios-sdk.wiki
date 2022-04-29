# Getting Started

## Requirements

* Xcode 13.x
* Get Access Key from [https://app.clifty.io](https://app.clifty.io)

## Integrate SDK (there are 4 options

### Option 1) Using .xcframework directly

1. Download the repo: From the Code tab then the green Code button and download the Zip file.
1. Add CliftyCore.xcframework to your app

### Option 2) Using SPM or Swift Package Manager

In your project dependencies, add CliftyCore using URL: https://github.com/clifty-io/ios-sdk.git

### Option 3) Using Cocoapods

1. Add Podfile if you don't have one following the guide
1. Include the following line inside the target and run "pod install"
```
pod "CliftyCore", git: "https://github.com/clifty-io/ios-sdk.git"
or
pod "CliftyCore"
```

### Option 4) Using Carthage

* Install Carthage v0.38+.
* Open project directory in terminal. Run the following command:
```sh
echo 'github "clifty-io/ios-sdk"' >> Cartfile
```

* Run the following command:
```sh
carthage update --use-xcframeworks --platform iOS
```

## Integration guide

Set access key in AppDelegate
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        Clifty.shared.setAccessKey(key: "YOUR_API_KEY")
```

Call methods supported by SDK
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

## Supported Chains

* EthChain.ETHEREUM
* EthChain.POLYGON
* EthChain.OPTIMISM
* EthChain.ARBITRUM
