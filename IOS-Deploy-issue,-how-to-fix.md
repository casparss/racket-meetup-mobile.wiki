The versions: 10.3.2, 10.3, and 10 are the DeviceSupport folders it is trying to find, in my case -- use the --verbose flag to see what it is trying to find for yours.

In /Applications/Xcode.app/Contents/Developer/platforms/iPhoneOS.platform/DeviceSupport folder, I did:

ln -s 10.3.1\ \(14E8301\) 10.3.2
... to create a symlink of 10.3.2 to the latest DeviceSupport version available in 10.x.


**This is the latest work around to the problem:
```
cd `xcode-select --print-path`/Platforms/iPhoneOS.platform/DeviceSupport
ln -sfn "`find . -type d -maxdepth 1 -exec basename {} \; | sort -n | tail -1`" Latest
```