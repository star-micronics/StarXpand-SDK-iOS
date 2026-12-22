- [日本語](Documents/CHANGELOG_JP.md)

# Change Log

## 2.15.1 (2026/12/22)

#### Fixed

* Fixed an issue where `inputDevice(printer:didReceive:)` of `InputDeviceDelegate` could be called repeatedly with the same data when a barcode was scanned once with an mPOP.

## 2.15.0 (2026/11/30)

#### Added

* Added API to set the 1.41x height font, available on mC-Label2 (firmware Ver 3.0 or later).
  * Enum `BaseMagnification.x1_41_height`
* Added the following Options classes, used as arguments for methods of the `StarPrinter` class.
  * `OpenOptions`
  * `PrintOptions`
  * `SpoolPrintOptions`
  * `GetStatusOptions`
  * `GetSpoolJobStatusOptions`
  * `GetSpoolJobStatusListOptions`
  * `GetStarConfigurationOptions`
  * `SetStarConfigurationOptions`
* Added a property to allow sending data to the printer even when the printer is in an error state, such as paper empty or cover open.
  * `PrintOptions.enableCheckStatus`
* Added API to notify the progress of the print process, errors, and waiting until the printer is ready to print.
  * `StarPrinter.printProgressDelegate`
  * `PrintProgressDelegate`
  * Enum `PrintProgressStep`
  * `PrintOptions.requestId`: Allows specifying an identifier included in the notifications.
* Added values to Enum `FirmwareUpdateStep`, which represents the firmware update status, to allow checking the progress in more detail.
* Added an error that is thrown when memory cannot be allocated on the device.
  * `StarIO10Error.memoryAllocationFailed`

#### Deprecated

* Deprecated the following APIs. These APIs are planned to be removed in a feature release in or after November 2028.
  * `StarPrinter.openTimeout`
  * `StarPrinter.getStatusTimeout`
  * `StarPrinter.printTimeout`
  * `StarPrinter.template`
  * `StarPrinter.starConfigurationTimeout`
  * `StarPrinter.getStarConfiguration(password: String? = nil)`

#### Fixed

* Fixed an issue where the application crashed when memory allocation for image processing failed while creating print data with the following APIs. In this case, `StarPrinter.print()` now throws `StarIO10Error.memoryAllocationFailed`. This also applies when the print data is specified as a template.
  * `PrinterBuilder.actionPrintImage`
  * `PageModeBuilder.actionPrintImage`
  * `DisplayBuilder.actionShowImage`
* Fixed an issue where StarIO10 framework APIs could become unresponsive when approximately 2.5 MB or more of data was sent to the printer at once during log collection by the `StarIO10Logger` class.

## 2.14.1 (2026/10/21)

#### Changed

* Changed the minimum supported OS version declared in the Swift Package from 12.0 to 15.0.

#### Fixed

* Fixed an issue where the application rarely crashed when disconnecting from a printer with LAN interface communication. [#48](https://github.com/star-micronics/StarXpand-SDK-iOS/issues/48)

## 2.14.0 (2026/9/15)

#### Added

* Added API to retrieve and reset the maintenance information of the printer.
  * `maintenance` property of `StarPrinterSetting`
  * `StarPrinterSettingMaintenance`
  * `MaintenanceInformationType`

#### Changed

* Changed `StarIO10.xcframework` from dynamic to static. No configuration changes are required if you added `StarIO10.xcframework` using Swift Package Manager.

## 2.13.0 (2026/7/10)

#### Added

* Added the `rssi` property to the Bluetooth LE communication information retrieval API (`StarPrinterInformationBluetoothLE`).
* Added the `isEnabledFindSameDevice` property to the device discovery API (`StarDeviceDiscoveryManager`) to allow repeated discovery notifications (`didFind printer`) for the same device.

## 2.12.1 (2026/05/22)

#### Added

* Added support for arm64e architecture.

#### Fixed

* Fixed an issue where the connection failure reason stored in `StarPrinter.errorDetail` was not set to `StarIO10Error.inUse` in some cases when a target LAN printer was being used by another host device and a connection cannot be established.

## 2.12.0 (2026/03/31)

#### Added

* Added MCD10-UEWB (mC-Connect Drawer) support.
* Added support for Bluetooth Low Energy (Bluetooth LE) interface communication for mC-Label2.
* Added binary data send/receive API (`write()` / `read()`) to StarPrinter class.
* Added support for the following APIs for external device 2 port:
  * Detail status retrieval API (`StarPrinterStatusDetail`)
  * Cash drawer channel (`stario10.starxpandcommand.drawer.Channel`)
  * Buzzer channel (`stario10.starxpandcommand.buzzer.Channel`).  
* Added support for detailed information retrieval such as connection status to the cash drawer status event retrieval API (`DrawerDelegate`).
* Added `uniqueId` property to LAN communication information retrieval API (`StarPrinterInformationLan`).
* Added `deviceName` property to Bluetooth Low Energy communication information retrieval API (`StarPrinterInformationBluetoothLE`).

#### Changed

* Changed minimum supported OS version from 14 to 15.
* Removed methods that take completion as an argument provided for iOS 12. For migration procedures, please refer to [here](https://star-m.jp/products/s_print/sdk/starxpand/manual/en/migration.html).
* Changed sample code implementation to SwiftUI.

#### Fixed

* Fixed an issue where LAN interface communication rarely failed when interface auto-switching feature was enabled (default).
* Fixed an issue where communication rarely failed when reconnecting immediately after disconnection with LAN interface communication when interface auto-switching feature was disabled.

## 2.10.0 (2025/7/14)

* Added API to update printer firmware.
* Added the following printers support (Maintenance support)
  * TSP100LAN
  * TSP650II (LAN : IFBD-HE05)
  * SP700 (LAN : IFBD-HE06)
* Added some properties for printer detail status API (StarPrinterStatusDetail).
* Added supported models for PrinterBuilder actionSeparatorFeed() method.
* Bug Fix:
  * StarPrinter.print() method may crashes depending on StarXpandCommandBuilder API parameters specified.
  * Fixed an issue related to Bluetooth and USB interface communication.

## 2.9.0 (2025/05/19)

* Added mC-Label2 support.
* Added the actionSeparatorFeed method to execute paper feeding per black mark and gap for die-cut label paper, etc.
* Added the styleBaseMagnification method to set the base print size.
* Added [Printing Samples](example/StarXpandSDK/PrintingSamples/README.md) for mC-Label2 (300dpi model).
* Changed minimum supported OS version from 13 to 14.
* Bug Fix:
  * Fixed an issue where the execution of StarPrinter.print() occasionally failed immediately after the printer came back online (when PrinterDelegate onReady() was called) with the LAN interface of TSP650II, TSP700II, TSP800II, and SP700. 

## 2.8.0 (2024/10/18)

* Added TSP100IV-UEWB and TSP100IV-UEWB SK support.
* Added API to get detail information of printer.
* Added API to get detail information of error.
* Preparing for update to Swift6. (modified the sample app so that it can be built with Swift6)
* Bug Fix:
  * Fixed an issue where StarIO10 failed to open and discover printer via LAN with the Xcode16 and iOS 18. [#31](https://github.com/star-micronics/StarXpand-SDK-iOS/issues/31)

## 2.7.0 (2024/06/24)

* Added BSC10II support.
* Added tearOff (feed to tear bar) to the CutType enum.
* Added india to the Printer.InternationalCharacterType enum.
* Changed so that StarIO10Error.inUse is thrown immediately when StarPrinter.open() is executed for a LAN printer that has already been opened by another device if autoSwitchInterface is false.
* Bug Fix:
  * Fixed an issue where occasionally caused a crash when executing print operations on multiple printers at the same time.
  * Fixed an issue where StarIO10Error.illegalDeviceState(message: "Network Unavailable.") could occasionally be thrown even though the iOS device is actually connected to the network.

## 2.6.1 (2024/03/27)

* Bug Fix
  * Fixed privacy manifest file according to Apple's App Review. (StarIO10 does not use Required Reason API.)

## 2.6.0 (2024/02/09)

* Added POP10CBI support.
* Added API for template printing function.
* Added a screen for template printing to the sample app.
* Added API for specifying number of character function.
* Added API for setting full/half-width of Unicode ambiguous characters.
* Changed the Auto Switch Interface function to enabled by default.
* Improved switching speed of the Auto Switch Interface function.
* Added several samples of printing patterns using template printing function.
* Added privacy manifest file according to Apple's guidelines. (StarIO10 does not use Required Reason API.)

## 2.5.0 (2023/10/27)

* Added MCP31CI/CBI support.
* Added a sample to generate receipt images from text data.

* Bug Fix:
  * Fixed to be able to print to printers on different segment networks by specifying IP address. [#14](https://github.com/star-micronics/StarXpand-SDK-iOS/issues/14)
  * Fixed an issue where decorations (methods starting with `style`) set with `DocumentBuilder.addPrinter()` were not reset when the method ended.

## 2.4.0 (2023/09/08)

* Added TSP100IV SK support.
* Changed minimum supported OS version from 12 to 13.
  * The methods for iOS 12 in the StarPrinter class are deprecated. The following methods are provided only for compatibility of applications supporting iOS 12 and will be removed in the future when the minimum supported OS version of this SDK is raised to iOS 15.
    - open(completion: @escaping (Error?) -> Void) 　　
    - print(command: String, completion: @escaping (Error?) -> Void) 　　
    - print(command: String, starSpoolJobSettings: StarSpoolJobSettings, completion: @escaping (Int?, Error?) -> Void) 　　
    - print(raw: Data, completion: @escaping (Error?) -> Void) 　　
    - getStatus(completion: @escaping (StarIO10.StarPrinterStatus?, Error?) -> Void) 　　
    - getSpoolJobStatus(jobId: Int, completion: @escaping (StarSpoolJobStatus?, Error?) -> Void) 　　
    - getSpoolJobStatusList(size: Int, completion: @escaping ([StarSpoolJobStatus]?, Error?) -> Void) 　　
    - getStarConfiguration(completion: @escaping (String?, Error?) -> Void) 　　
    - getDefaultStarConfiguration(completion: @escaping (String?, Error?) -> Void) 　　
    - setStarConfiguration(starConfiguration: String, completion: @escaping (Error?) -> Void) 　　
    - close(completion: @escaping () -> Void)

## 2.3.0 (2023/03/31)

* Added mC-Label3 support.
* Added API for spooler function.
* Added API for Page Mode.
* Added API for setting/getting Star Configuration.
* Added API for getting detailed status.
* Added printing samples of the spooler function and several samples of printing patterns for labels to the example app.
* Supported for Xcode 14.
  * Changed to not include Bitcode based on Apple policy.

* Bug Fix:
  * Fixed an issue that command generation does not execute when adding a Builder immediately after instantiation.

## 2.2.0 (2022/05/10)

* Added POP10CI support.

## 2.0.0 (2022/04/07)

* Confirmed that the issue has been resolved in Xcode13.3, which is unable to run applications built with Xcode13.2/13.2.1 on iOS 12 devices. #1

* Change
    - Methods that use async in StarPrinter class are now available in iOS 13 and later.
* Breaking change
    - Methods that take completion as an argument in StarPrinter class are now supported only in iOS 12.
        - For detailed information and migration procedures, please refer to the "[Migration Procedures from v1.0.0](https://star-m.jp/products/s_print/sdk/starxpand/manual/en/ios-swift/migration/index.html)" page.
      
## 1.0.0 (2022/01/31)

* First release
