
```
$ cd /Users/fenbei/Project/GitHub/xmfenbei/reactive-objc-demo/demo
```

```
$ pod init
```

```
$ vi Podfile
```

```
# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'demo' do
  # Uncomment the next line if you're using Swift or would like to use dynamic frameworks
  # use_frameworks!

  # Pods for demo
  pod 'ReactiveObjC'

end
```

```
$ pod install
Analyzing dependencies
Downloading dependencies
Installing ReactiveObjC (3.0.0)
Generating Pods project
Integrating client project

[!] Please close any current Xcode sessions and use `demo.xcworkspace` for this project from now on.
Sending stats
Pod installation complete! There is 1 dependency from the Podfile and 1 total pod installed.

[!] Automatically assigning platform ios with version 11.2 on target demo because no platform was specified. Please specify a platform for this target in your Podfile. See `https://guides.cocoapods.org/syntax/podfile.html#platform`.
```

```
$ open demo.xcworkspace
```