# Getting Started

## Requirements

* Xcode 13.x
* Get Access Key from [https://app.clifty.io](https://app.clifty.io)

## Integrate SDK (4 Options)

### Option 1) Using .xcframework directly

1. Download the repo: From the Code tab then the green Code button and download the Zip file.
1. Add CliftyCore.xcframework to your app

### Option 2) Using SPM or Swift Package Manager

In your project dependencies, add CliftyCore using URL: https://github.com/clifty-io/ios-sdk.git

### Option 3) Using Cocoapods

1. Add Podfile if you don't have one following the guide
1. Include the following line inside the target and run "pod install"
```
pod "CliftyNFTPicker", git: "https://github.com/clifty-io/ios-sdk.git"
or
pod "CliftyNFTPicker"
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

Call picker method
```
let picker = CliftyNFTPicker()
        picker.getSelectedNFT(chain: "ETH", connectUrl:"wc", customerID: "1", parent:self) { metadata, err in
            print("Chosen account \(String(describing: metadata?.owner))");
            DispatchQueue.main.async { [self] in
                // Sample calls to fill UI elements
                self.ownerLabel.text = metadata?.owner;                                
                imageLoader.obtainImageWithPath(imagePath: (metadata?.asseturl)!) { (image) in
                    self.tokenImage.image = image
                }
            }
        }
```

## Supported Chains

* EthChain.ETHEREUM
* EthChain.POLYGON
* EthChain.OPTIMISM
* EthChain.ARBITRUM
