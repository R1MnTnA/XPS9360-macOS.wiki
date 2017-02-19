# **Welcome to the XPS9360-macOS wiki!**

Credit goes out to Bozman88 for instructions gathered from https://www.tonymacx86.com/threads/guide-dell-xps-13-9360-on-macos-sierra-10-12-x-lts-long-term-support-guide.213141/
and to fv316 for his guide as well. - https://www.tonymacx86.com/threads/guide-dell-xps13-9360-2016-sierra-10-12-2.212335/
And of course @syscl, @Rehabman, @Pike, and many more that I will add here for all of their hard work and dedication and help creating all the fine tools, files, scripts and patches.

## XPS 13 9360 Specs & ID Info:
* Full ioreg output-
+-o Root  <class IORegistryEntry, id 0x100000100, retain 15>
  | {
  |   "IOKitBuildVersion" = "Darwin Kernel Version 16.4.0: Thu Dec 22 22:53:21 PST 2016; root:xnu-3$
  |   "OS Build Version" = "16D32"
  |   "IOBluetoothActive" = Yes
  |   "OSKernelCPUSubtype" = 3
  |   "OSKernelCPUType" = 16777223
  |   "OSPrelinkKextCount" = 285
  |   "IOConsoleLocked" = No
  |   "IORegistryPlanes" = {"IOPower"="IOPower","IOService"="IOService","IO80211Plane"="IO80211Plan$
  |   "IOConsoleUsers" = ({"kCGSSessionOnConsoleKey"=Yes,"kCGSSessionIDKey"=257,"kSCSecuritySession$
  |   "IOKitDiagnostics" = {"Container allocation"=4824446,"Instance allocation"=5279520,"Pageable $
  | }
  | 
  +-o MacBookAir7  <class IOPlatformExpertDevice, id 0x100000114, registered, matched, active, busy$
    | {
    |   "compatible" = <"MacBookAir7">
    |   "version" = <"1.0">
    |   "board-id" = <"Mac-937CB26E2E02BB01">
    |   "IOInterruptSpecifiers" = (<0900000005000000>)
    |   "IOPolledInterface" = "SMCPolledInterface is not serializable"
    |   "serial-number" = 
    |     00000000: 48 35 36 39 00 00 00 00 00 00 00 00 00 43 30 32 50 58 44 H569.........C02PXD
    |     00000013: 51 56 48 35 36 39 00 00 00 00 00 00 00 00 00 00 00 00 00 QVH569.............
    |     00000026: 00 00 00 00 00                                           .....
    |   "IOInterruptControllers" = ("io-apic-0")
    |   "IOPlatformUUID" = "B385322F-3D7E-5267-BF91-E278539CA538"
    |   "target-type" = <"Mac">
    |   "clock-frequency" = <0084d717>
    |   "manufacturer" = <"Apple Inc.">
    |   "IOPlatformSerialNumber" = "C02PXDQVH569"
    |   "system-type" = <02>
    |   "product-name" = <"MacBookAir7">
    |   "model" = <"MacBookAir7">
    |   "name" = <"/">
    |   "IOBusyInterest" = "IOCommand is not serializable"
    | }
    | 
    +-o AppleACPIPlatformExpert  <class AppleACPIPlatformExpert, id 0x100000115, registered, matche$
    | | {
    | |   "IOClass" = "AppleACPIPlatformExpert"
    | |   "CFBundleIdentifier" = "com.apple.driver.AppleACPIPlatform"
    | |   "IOProviderClass" = "IOPlatformExpertDevice"
    | |   "IOProbeScore" = 10000
    | |   "IONameMatch" = "ACPI"
    | |   "acpi-mmcfg-seg0" = 3758096384
    | |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   "IOPolledInterface" = "AppleACPIEventPoller is not serializable"
    | |   "IOPlatformMaxBusDelay" = (18446744073709551615,0)
    | |   "IOPlatformMaxInterruptDelay" = (18446744073709551615,0)
    | |   "IONameMatched" = "ACPI"
    | |   "Platform Memory Ranges" = (0,4294967295)
    | |   "ACPI Statistics" = {"GpeLastDispatched"=20,"MethodCount"=6785,"SciCount"=4709,"GpeCount"$
    | | }
    | | 
    | +-o IOPMrootDomain  <class IOPMrootDomain, id 0x100000118, registered, matched, active, busy $
    | | | {
    | | |   "Wake Type" = "Lid Open"
    | | |   "Supported Features" = {"PowerRelativeToShutdown"=33226759,"AdaptiveDimming"=33554439,"$
    | | |   "PCITopLevel" = ("IGPU","B0D4","XHC","I2C0","I2C1","IMEI","RP01","RP05","RP06","RP09","$
    | | |   "IOHibernateState" = <00000000>
    | | |   "IOPowerManagement" = {"ChildrenPowerState"=0,"DevicePowerState"=3,"CurrentPowerState"=$
    | | |   "Hibernate Mode" = 3
    | | |   "IOAppPowerStateInterest" = "IOCommand is not serializable"
    | | |   "System Capabilities" = 15
    | | |   "IOUserClientClass" = "RootDomainUserClient"
    | | |   "Hibernate File" = "/var/vm/sleepimage"
    | | |   "BootSessionUUID" = "993C2A07-29DB-4F50-93D0-6C1218E98D83"
    | | |   "AppleClamshellCausesSleep" = Yes
    | | |   "AppleClamshellState" = No
    | | |   "SleepDisabled" = No
    | | |   "DestroyFVKeyOnStandby" = No
    | | |   "SystemPowerProfileOverrideDict" = {"Hibernate Mode"=3}
    | | |   "DriverPMAssertions" = 0
    | | |   "Hibernate File Min" = 8589934592
    | | |   "IOPMUserIsActive" = Yes
    | | |   "IOPriorityPowerStateInterest" = "IOCommand is not serializable"
    | | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | | |   "IOSleepSupported" = Yes
    | | | }
    | | | 
    | | +-o IORootParent  <class IORootParent, id 0x100000119, !registered, !matched, active, busy $
    | | |   {
    | | |     "IOPowerManagement" = {"WQ-CheckForWork"=863,"WQ-ScanEntries"=181,"CapabilityFlags"=0$
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000318, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 52, logd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000319, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 83, securityd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000031d, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 47, powerd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000031e, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 47, powerd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000031f, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 75, opendirectoryd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000320, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 47, powerd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000328, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 46, configd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000380, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 82, usbmuxd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000038c, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 98, hidd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000390, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 168, coreaudiod"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000391, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 47, powerd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000392, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 69, coreduetd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x1000003a1, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 190, symptomsd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x1000003a3, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 87, DuetHeuristic-BM"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x1000003a4, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 89, blued"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x1000003a6, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 81, sleepwatcher"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x1000003a7, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 85, locationd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x1000003b6, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 194, awdd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x1000003f4, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 128, WindowServer"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000403, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 185, VDCAssistant"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000040a, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 89, blued"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000040b, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 185, VDCAssistant"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000040e, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 94, loginwindow"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000414, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 219, diagnosticd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000418, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 225, systemsoundserve"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000041f, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 233, watchdogd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000420, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 240, netbiosd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000428, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 94, loginwindow"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000429, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 94, loginwindow"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000042b, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 254, SystemUIServer"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000042e, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 251, CommCenter"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000042f, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 281, identityservices"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000430, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 251, CommCenter"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000431, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 278, callservicesd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000432, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 255, Finder"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000433, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 303, imagent"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000435, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 338, IDSKeychainSynci"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000437, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 251, CommCenter"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000043c, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 335, IMDPersistenceAg"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000043d, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 285, soagent"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000443, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 254, SystemUIServer"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000444, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 289, cloudphotosd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000445, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 306, CalendarAgent"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000446, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 323, AirPlayUIAgent"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000447, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 265, fontd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000044a, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 315, NotificationCent"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000450, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 285, soagent"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000451, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 275, sharingd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000452, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 275, sharingd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000454, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 275, sharingd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000045c, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 352, mapspushd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000460, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 246, UserEventAgent"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000462, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 329, passd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000467, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 341, CalNCService"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000468, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 341, CalNCService"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000469, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 356, fmfd"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000046c, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 371, IMRemoteURLConne"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000046e, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 324, cloudpaird"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x100000470, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 328, diagnostics_agen"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x10000047d, !registered, !matche$
    | | |   {
    | | |     "IOUserClientCreator" = "pid 395, waterfox"
    | | |   }
    | | |   
    | | +-o RootDomainUserClient  <class RootDomainUserClient, id 0x1000004ab, !registered, !matche$
    | |     {
    | |       "IOUserClientCreator" = "pid 87, DuetHeuristic-BM"
    | |     }
    | |     
    | +-o cpus  <class IOPlatformDevice, id 0x10000011b, registered, matched, active, busy 0 (1 ms)$
    | |   {
    | |     "name" = <"cpus">
    | |   }
    | |   
    | +-o CPU0@0  <class IOACPIPlatformDevice, id 0x10000011c, registered, matched, active, busy 0 $
    | | | {
    | | |   "processor-lapic" = 0
    | | |   "clock-frequency" = <00bbeea0>
    | | |   "processor-number" = 0
    | | |   "timebase-frequency" = <00ca9a3b>
    | | |   "processor-id" = 1
    | | |   "bus-frequency" = <0084d717>
    | | |   "cpu-type" = <0607>
    | | |   "device_type" = <"processor">
    | | |   "processor-index" = 0
    | | |   "name" = <"CPU0">
    | | | }
    | | | 
    | | +-o AppleACPICPU  <class AppleACPICPU, id 0x10000012d, registered, matched, active, busy 0 $
    | |   | {
    | |   |   "IOClass" = "AppleACPICPU"
    | |   |   "CFBundleIdentifier" = "com.apple.driver.AppleACPIPlatform"
    | |   |   "IOProviderClass" = "IOACPIPlatformDevice"
    | |   |   "IOProbeScore" = 1000
    | |   |   "IONameMatch" = "processor"
    | |   |   "IOInterruptSpecifiers" = (<00000000>,<01000000>)
    | |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   "IOCPUID" = 4294967597
    | |   |   "IOInterruptControllers" = ("IOPlatformInterruptController","IOPlatformInterruptContr$
    | |   |   "IONameMatched" = "processor"
    | |   |   "IOCPUState" = "Running"
    | |   |   "IOCPUNumber" = 0
    | |   | }
    | |   | 
    | |   +-o AppleACPICPUInterruptController  <class AppleACPICPUInterruptController, id 0x1000001$
    | |   |   {
    | |   |   }
    | |   |   
    | |   +-o ACPI_SMC_PlatformPlugin  <class ACPI_SMC_PlatformPlugin, id 0x10000032e, registered, $
    | |       {
    | |         "IOClass" = "ACPI_SMC_PlatformPlugin"
    | |         "CFBundleIdentifier" = "com.apple.driver.ACPI_SMC_PlatformPlugin"
    | |         "IOProviderClass" = "AppleACPICPU"
    | |         "IOPropertyMatch" = {"IOCPUNumber"=0}
    | |         "IOPowerManagement" = {"CapabilityFlags"=32768,"MaxPowerState"=1,"CurrentPowerState$
    | |         "IOHWControls" = ()
    | |         "IOPPFDiagDict" = {"UpstreamASPM"={"handlerRegistered"=Yes},"ResourceName"="MacBook$
    | |         "IOProbeScore" = 1000
    | |         "IOResourceMatch" = "ACPI"
    | |         "IOMatchCategory" = "IODefaultMatchCategory"
    | |         "IOHWCtrlLoops" = ()
    | |         "IOHWSensors" = ()
    | |         "IOEnvironment" = {"ctrlloop-output-at-max"=(),"internal-overtemp"=(),"external-ove$
    | |         "PerformanceStateArray" = (<ac0d0000983a00000a0000000a0000000023000000230000>,<480d$
    | |       }
    | |       
    | +-o CPU1@2  <class IOACPIPlatformDevice, id 0x10000011d, registered, matched, active, busy 0 $
    | | | {
    | | |   "processor-lapic" = 2
    | | |   "clock-frequency" = <00bbeea0>
    | | |   "processor-number" = 2
    | | |   "timebase-frequency" = <00ca9a3b>
    | | |   "processor-id" = 2
    | | |   "bus-frequency" = <0084d717>
    | | |   "cpu-type" = <0607>
    | | |   "device_type" = <"processor">
    | | |   "processor-index" = 1
    | | |   "name" = <"CPU1">
    | | | }
    | | | 
    | | +-o AppleACPICPU  <class AppleACPICPU, id 0x10000012e, registered, matched, active, busy 0 $
    | |     {
    | |       "IOClass" = "AppleACPICPU"
    | |       "CFBundleIdentifier" = "com.apple.driver.AppleACPIPlatform"
    | |       "IOProviderClass" = "IOACPIPlatformDevice"
    | |       "IOProbeScore" = 1000
    | |       "IONameMatch" = "processor"
    | |       "IOInterruptSpecifiers" = (<00020000>,<01020000>)
    | |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |       "IOCPUID" = 4294967598
    | |       "IOInterruptControllers" = ("IOPlatformInterruptController","IOPlatformInterruptContr$
    | |       "IONameMatched" = "processor"
    | |       "IOCPUState" = "Running"
    | |       "IOCPUNumber" = 1
    | |     }
    | |     
    | +-o CPU2@1  <class IOACPIPlatformDevice, id 0x10000011e, registered, matched, active, busy 0 $
    | | | {
    | | |   "processor-lapic" = 1
    | | |   "clock-frequency" = <00bbeea0>
    | | |   "processor-number" = 1
    | | |   "timebase-frequency" = <00ca9a3b>
    | | |   "processor-id" = 3
    | | |   "bus-frequency" = <0084d717>
    | | |   "cpu-type" = <0607>
    | | |   "device_type" = <"processor">
    | | |   "processor-index" = 2
    | | |   "name" = <"CPU2">
    | | | }
    | | | 
    | | +-o AppleACPICPU  <class AppleACPICPU, id 0x10000012f, registered, matched, active, busy 0 $
    | |     {
    | |       "IOClass" = "AppleACPICPU"
    | |       "CFBundleIdentifier" = "com.apple.driver.AppleACPIPlatform"
    | |       "IOProviderClass" = "IOACPIPlatformDevice"
    | |       "IOProbeScore" = 1000
    | |       "IONameMatch" = "processor"
    | |       "IOInterruptSpecifiers" = (<00010000>,<01010000>)
    | |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |       "IOCPUID" = 4294967599
    | |       "IOInterruptControllers" = ("IOPlatformInterruptController","IOPlatformInterruptContr$
    | |       "IONameMatched" = "processor"
    | |       "IOCPUState" = "Running"
    | |       "IOCPUNumber" = 2
    | |     }
    | |     
    | +-o CPU3@3  <class IOACPIPlatformDevice, id 0x10000011f, registered, matched, active, busy 0 $
    | | | {
    | | |   "processor-lapic" = 3
    | | |   "clock-frequency" = <00bbeea0>
    | | |   "processor-number" = 3
    | | |   "timebase-frequency" = <00ca9a3b>
    | | |   "processor-id" = 4
    | | |   "bus-frequency" = <0084d717>
    | | |   "cpu-type" = <0607>
    | | |   "device_type" = <"processor">
    | | |   "processor-index" = 3
    | | |   "name" = <"CPU3">
    | | | }
    | | | 
    | | +-o AppleACPICPU  <class AppleACPICPU, id 0x100000130, registered, matched, active, busy 0 $
    | |     {
    | |       "IOClass" = "AppleACPICPU"
    | |       "CFBundleIdentifier" = "com.apple.driver.AppleACPIPlatform"
    | |       "IOProviderClass" = "IOACPIPlatformDevice"
    | |       "IOProbeScore" = 1000
    | |       "IONameMatch" = "processor"
    | |       "IOInterruptSpecifiers" = (<00030000>,<01030000>)
    | |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |       "IOCPUID" = 4294967600
    | |       "IOInterruptControllers" = ("IOPlatformInterruptController","IOPlatformInterruptContr$
    | |       "IONameMatched" = "processor"
    | |       "IOCPUState" = "Running"
    | |       "IOCPUNumber" = 3
    | |     }
    | |     
    | +-o CPU4  <class IOACPIPlatformDevice, id 0x100000120, registered, matched, active, busy 0 (1$
    | |   {
    | |     "processor-index" = 4
    | |     "processor-id" = 5
    | |     "name" = <"CPU4">
    | |     "cpu-type" = <0607>
    | |     "device_type" = <"processor">
    | |   }
    | |   
    | +-o CPU5  <class IOACPIPlatformDevice, id 0x100000121, registered, matched, active, busy 0 (1$
    | |   {
    | |     "processor-index" = 5
    | |     "processor-id" = 6
    | |     "name" = <"CPU5">
    | |     "cpu-type" = <0607>
    | |     "device_type" = <"processor">
    | |   }
    | |   
    | +-o CPU6  <class IOACPIPlatformDevice, id 0x100000122, registered, matched, active, busy 0 (1$
    | |   {
    | |     "processor-index" = 6
    | |     "processor-id" = 7
    | |     "name" = <"CPU6">
    | |     "cpu-type" = <0607>
    | |     "device_type" = <"processor">
    | |   }
    | |   
    | +-o CPU7  <class IOACPIPlatformDevice, id 0x100000123, registered, matched, active, busy 0 (1$
    | |   {
    | |     "processor-index" = 7
    | |     "processor-id" = 8
    | |     "name" = <"CPU7">
    | |     "cpu-type" = <0607>
    | |     "device_type" = <"processor">
    | |   }
    | |   
    | +-o io-apic@fec00000  <class IOACPIPlatformDevice, id 0x100000124, registered, matched, activ$
    | | | {
    | | |   "Physical Address" = 18446744073688580096
    | | |   "Vector Limit" = 112
    | | |   "InterruptControllerName" = "io-apic-0"
    | | |   "Destination APIC ID" = 0
    | | |   "Base Vector Number" = 64
    | | |   "IOInterruptControllers" = ("IOPlatformInterruptController")
    | | |   "IOInterruptSpecifiers" = (<00000000>)
    | | |   "APIC ID" = 2
    | | | }
    | | | 
    | | +-o AppleAPICInterruptController  <class AppleAPICInterruptController, id 0x100000136, regi$
    | |     {
    | |       "IOProbeScore" = 0
    | |       "CFBundleIdentifier" = "com.apple.driver.AppleAPIC"
    | |       "IOProviderClass" = "IOPlatformDevice"
    | |       "IOClass" = "AppleAPICInterruptController"
    | |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |       "Vector Count" = 48
    | |       "IONameMatch" = "io-apic"
    | |       "IONameMatched" = "io-apic"
    | |       "Base Vector Number" = 64
    | |     }
    | |     
    | +-o AppleACPIEventController  <class AppleACPIEventController, id 0x100000137, !registered, !$
    | |   {
    | |     "InterruptControllerName" = "ACPIEventController"
    | |   }
    | |   
    | +-o bios  <class IOPlatformDevice, id 0x100000138, registered, matched, active, busy 0 (1 ms)$
    | | | {
    | | |   "IOName" = "bios"
    | | | }
    | | | 
    | | +-o AppleSMBIOS  <class AppleSMBIOS, id 0x100000139, registered, matched, active, busy 0 (0$
    | |     {
    | |       "IOProbeScore" = 0
    | |       "CFBundleIdentifier" = "com.apple.driver.AppleSMBIOS"
    | |       "IOMatchCategory" = "AppleSMBIOS"
    | |       "IOClass" = "AppleSMBIOS"
    | |       "IOProviderClass" = "IOPlatformDevice"
    | |       "SMBIOS" = 
    | |         00000000: 00 18 00 00 01 02 00 00 03 FF 00 9A 99 3F 01 00 13 00 .............?....
    | |         00000012: 83 0F 00 01 FF FF 41 70 70 6C 65 20 49 6E 63 2E 00 4D ......Apple Inc..M
    | |         00000024: 42 41 37 31 2E 38 38 5A 2E 30 31 36 36 2E 42 31 36 2E BA71.88Z.0166.B16.
    | |         00000036: 31 36 31 32 32 33 30 32 35 32 00 31 32 2F 32 33 2F 32 1612230252.12/23/2
    | |         00000048: 30 31 36 00 00 01 1B 01 00 02 03 06 05 46 EA B0 D0 57 016..........F...W
    | |         0000005A: B0 4E 8F 9C 67 E9 1C E7 AC 69 05 06 04 01 4D 61 63 42 .N..g....i....MacB
    | |         0000006C: 6F 6F 6B 20 41 69 72 00 41 70 70 6C 65 20 49 6E 63 2E ook Air.Apple Inc.
    | |         0000007E: 00 4D 61 63 42 6F 6F 6B 41 69 72 37 20 20 00 4D 61 63 .MacBookAir7  .Mac
    | |         00000090: 2D 39 33 37 43 42 32 36 20 20 20 20 20 20 20 20 20 00 -937CB26         .
    | |         000000A2: 43 30 32 50 58 44 51 56 48 35 36 39 00 31 2E 30 00 00 C02PXDQVH569.1.0..
    | |         000000B4: 02 10 02 00 01 02 03 04 00 09 05 03 00 0A 00 00 41 70 ................Ap
    | |         000000C6: 70 6C 65 20 49 6E 63 2E 00 4D 61 63 2D 39 33 37 43 42 ple Inc..Mac-937CB
    | |         000000D8: 32 36 45 32 45 30 32 42 42 30 31 00 4D 61 63 42 6F 6F 26E2E02BB01.MacBoo
    | |         000000EA: 6B 41 69 72 37 2C 32 00 43 30 32 31 34 30 33 30 32 44 kAir7,2.C02140302D
    | |         000000FC: 35 44 4D 54 33 31 4D 00 50 61 72 74 20 43 6F 6D 70 6F 5DMT31M.Part Compo
    | |         0000010E: 6E 65 6E 74 00 00 03 16 03 00 01 10 04 02 05 03 03 01 nent..............
    | |         00000120: 01 00 00 00 00 00 01 00 00 03 41 70 70 6C 65 20 49 6E ..........Apple In
    | |         00000132: 63 2E 00 43 30 32 50 58 44 51 56 48 35 36 39 00 4C 61 c..C02PXDQVH569.La
    | |         00000144: 70 74 6F 70 00 4D 61 63 2D 39 33 37 43 42 32 36 45 32 ptop.Mac-937CB26E2
    | |         00000156: 45 30 32 42 42 30 31 00 41 69 72 2D 45 6E 63 6C 6F 73 E02BB01.Air-Enclos
    | |         00000168: 75 72 65 00 00 07 13 3C 00 01 80 01 80 00 80 00 20 00 ure....<........ .
    | |         0000017A: 20 00 00 04 05 07 4C 31 20 43 61 63 68 65 00 00 07 13  .....L1 Cache....
    | |         0000018C: 3D 00 01 81 01 00 02 00 02 20 00 20 00 00 05 05 05 4C =........ . .....L
    | |         0000019E: 32 20 43 61 63 68 65 00 00 07 13 3E 00 01 82 01 00 10 2 Cache....>......
    | |         000001B0: 00 10 20 00 20 00 00 06 05 08 4C 33 20 43 61 63 68 65 .. . .....L3 Cache
    | |         000001C2: 00 00 04 30 3F 00 01 03 C6 02 E9 06 08 00 FF FB EB BF ...0?.............
    | |         000001D4: 03 88 64 00 8C 0A 28 0A 41 01 3C 00 3D 00 3E 00 04 05 ..d...(.A.<.=.>...
    | |         000001E6: 06 02 01 04 FC 00 C6 00 02 00 02 00 04 00 55 32 45 31 ..............U2E1
    | |         000001F8: 00 49 6E 74 65 6C 28 52 29 20 43 6F 72 70 6F 72 61 74 .Intel(R) Corporat
    | |         0000020A: 69 6F 6E 00 49 6E 74 65 6C 28 52 29 20 43 6F 72 65 28 ion.Intel(R) Core(
    | |         0000021C: 54 4D 29 20 69 37 2D 37 35 30 30 55 20 43 50 55 20 40 TM) i7-7500U CPU @
    | |         0000022E: 20 32 2E 37 30 47 48 7A 00 34 38 00 49 6E 74 65 6C 28  2.70GHz.48.Intel(
    | |         00000240: 52 29 20 43 6F 72 65 28 54 4D 29 20 69 37 2D 37 35 30 R) Core(TM) i7-750
    | |         00000252: 30 55 20 43 50 55 20 40 20 32 2E 37 30 47 48 7A 00 54 0U CPU @ 2.70GHz.T
    | |         00000264: 6F 20 42 65 20 46 69 6C 6C 65 64 20 42 79 20 4F 2E 45 o Be Filled By O.E
    | |         00000276: 2E 4D 2E 00 00 09 11 06 09 01 A6 08 03 03 00 00 04 02 .M................
    | |         00000288: 00 00 3A 00 41 69 72 70 6F 72 74 00 00 08 09 04 00 01 ..:.Airport.......
    | |         0000029A: 00 02 12 10 4A 55 53 42 31 00 55 53 42 31 00 00 08 09 ....JUSB1.USB1....
    | |         000002AC: 05 00 01 00 02 12 10 4A 55 53 42 32 00 55 53 42 32 00 .......JUSB2.USB2.
    | |         000002BE: 00 08 09 06 00 01 00 02 FF 00 4A 53 44 31 00 43 61 72 ..........JSD1.Car
    | |         000002D0: 64 72 65 61 64 65 72 00 00 08 09 07 00 01 00 02 1F 1D dreader...........
    | |         000002E2: 4A 48 50 31 00 41 75 64 69 6F 20 4A 61 63 6B 00 00 08 JHP1.Audio Jack...
    | |         000002F4: 09 08 00 01 00 02 12 10 4A 54 79 70 65 43 00 55 53 42 ........JTypeC.USB
    | |         00000306: 33 00 00 08 09 09 00 01 00 00 00 FF 4A 65 44 50 31 20 3...........JeDP1 
    | |         00000318: 2D 20 65 44 50 00 00 08 09 0A 00 01 00 00 00 FF 4A 4E - eDP...........JN
    | |         0000032A: 47 46 46 31 20 2D 20 57 4C 41 4E 2F 42 54 2F 57 69 67 GFF1 - WLAN/BT/Wig
    | |         0000033C: 69 67 20 43 4F 4E 4E 00 00 08 09 0B 00 01 00 00 00 FF ig CONN...........
    | |         0000034E: 4A 4E 47 46 46 32 20 2D 20 48 44 44 00 00 08 09 0C 00 JNGFF2 - HDD......
    | |         00000360: 01 00 00 00 0D 4A 4B 42 54 50 31 20 2D 20 4B 65 79 62 .....JKBTP1 - Keyb
    | |         00000372: 6F 61 72 64 00 00 08 09 0D 00 01 00 00 00 FF 4A 46 41 oard...........JFA
    | |         00000384: 4E 31 20 2D 20 43 50 55 20 46 41 4E 00 00 08 09 0E 00 N1 - CPU FAN......
    | |         00000396: 01 1F 00 00 1D 4A 53 50 4B 31 20 2D 20 53 70 65 61 6B .....JSPK1 - Speak
    | |         000003A8: 65 72 00 00 08 09 0F 00 01 00 00 00 FF 4A 58 44 50 31 er...........JXDP1
    | |         000003BA: 20 2D 20 43 50 55 20 58 44 50 20 50 6F 72 74 00 00 08  - CPU XDP Port...
    | |         000003CC: 09 10 00 01 00 00 00 FF 4A 41 50 53 31 20 2D 20 41 75 ........JAPS1 - Au
    | |         000003DE: 74 6F 6D 61 74 69 63 20 50 6F 77 65 72 00 00 08 09 11 tomatic Power.....
    | |         000003F0: 00 01 00 00 00 FF 4A 4C 50 44 45 31 20 2D 20 38 30 20 ......JLPDE1 - 80 
    | |         00000402: 50 4F 52 54 00 00 08 09 12 00 01 00 00 00 FF 4A 44 45 PORT...........JDE
    | |         00000414: 47 31 20 2D 20 44 65 62 75 67 20 50 4F 52 54 00 00 08 G1 - Debug PORT...
    | |         00000426: 09 13 00 01 00 00 00 FF 4A 52 54 43 31 20 2D 20 52 54 ........JRTC1 - RT
    | |         00000438: 43 00 00 0A 06 1C 00 83 01 22 49 6E 74 65 6C 20 48 44 C........"Intel HD
    | |         0000044A: 20 47 72 61 70 68 69 63 73 22 00 00 0D 16 3D F0 02 00  Graphics"....=...
    | |         0000045C: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 01 65 6E ................en
    | |         0000046E: 7C 55 53 7C 69 73 6F 38 38 35 39 2D 31 00 00 15 07 20 |US|iso8859-1.... 
    | |         00000480: 00 07 07 02 00 00 16 1A 00 16 01 02 03 04 05 02 6F 17 ................o.
    | |         00000492: B0 1D 06 09 9A 0C 5F 49 07 0A 01 08 00 00 53 79 73 2E ......_I......Sys.
    | |         000004A4: 20 42 61 74 74 65 72 79 20 42 61 79 00 53 4D 50 00 31  Battery Bay.SMP.1
    | |         000004B6: 30 2F 33 31 2F 32 30 31 36 00 30 43 39 41 00 44 45 4C 0/31/2016.0C9A.DEL
    | |         000004C8: 4C 20 54 50 31 47 54 36 31 00 31 2E 30 00 4C 69 50 00 L TP1GT61.1.0.LiP.
    | |         000004DA: 43 4E 30 54 50 31 47 54 53 4C 57 30 30 36 42 31 49 32 CN0TP1GTSLW006B1I2
    | |         000004EC: 48 4E 41 30 30 00 20 20 20 20 20 20 20 20 20 20 20 00 HNA00.           .
    | |         000004FE: 00 1B 0F 00 1B 00 1C 65 00 00 DD 00 00 70 17 01 43 50 .......e.....p..CP
    | |         00000510: 55 20 46 61 6E 00 00 1C 16 00 1C 01 67 F6 04 0A FB E8 U Fan.......g.....
    | |         00000522: 03 00 80 00 80 00 DC 00 00 64 00 43 50 55 20 50 72 6F .........d.CPU Pro
    | |         00000534: 62 65 00 00 1C 16 01 1C 01 67 F6 04 0A FB E8 03 00 80 be.......g........
    | |         00000546: 00 80 01 DC 00 00 64 00 54 72 75 65 20 41 6D 62 69 65 ......d.True Ambie
    | |         00000558: 6E 74 00 00 1C 16 02 1C 01 67 F6 04 0A FB E8 03 00 80 nt.......g........
    | |         0000056A: 00 80 02 DC 00 00 64 00 4D 65 6D 6F 72 79 20 4D 6F 64 ......d.Memory Mod
    | |         0000057C: 75 6C 65 00 00 1C 16 03 1C 01 63 F6 04 0A FB E8 03 00 ule.......c.......
    | |         0000058E: 80 00 80 03 DC 00 00 64 00 4F 74 68 65 72 20 50 72 6F .......d.Other Pro
    | |         000005A0: 62 65 00 00 20 14 26 00 00 00 00 00 00 00 00 00 00 00 be.. .&...........
    | |         000005B2: 00 00 00 00 00 00 00 00 D9 08 00 D9 01 02 01 03 55 53 ................US
    | |         000005C4: 2D 31 30 31 00 50 72 6F 70 72 69 65 74 61 72 79 00 00 -101.Proprietary..
    | |         000005D6: 11 28 00 11 00 10 FF FF 40 00 40 00 00 20 0D 01 01 02 .(......@.@.. ....
    | |         000005E8: 18 80 40 4B 07 03 04 00 06 02 00 00 00 00 4B 07 E2 04 ..@K..........K...
    | |         000005FA: E2 04 B0 04 44 49 4D 4D 30 00 42 41 4E 4B 30 00 53 4B ....DIMM0.BANK0.SK
    | |         0000060C: 20 48 79 6E 69 78 00 30 30 30 30 30 30 30 30 00 39 38  Hynix.00000000.98
    | |         0000061E: 37 36 35 34 33 32 31 30 00 48 39 43 43 4E 4E 4E 43 4C 76543210.H9CCNNNCL
    | |         00000630: 54 4D 4C 41 52 2D 4E 55 44 00 00 11 28 01 11 00 10 FF TMLAR-NUD...(.....
    | |         00000642: FF 40 00 40 00 00 20 0D 01 01 02 18 80 40 4B 07 03 04 .@.@.. ......@K...
    | |         00000654: 00 06 02 00 00 00 00 4B 07 E2 04 E2 04 B0 04 44 49 4D .......K.......DIM
    | |         00000666: 4D 30 00 42 41 4E 4B 31 00 53 4B 20 48 79 6E 69 78 00 M0.BANK1.SK Hynix.
    | |         00000678: 30 30 30 30 30 30 30 30 00 39 38 37 36 35 34 33 32 31 00000000.987654321
    | |         0000068A: 30 00 48 39 43 43 4E 4E 4E 43 4C 54 4D 4C 41 52 2D 4E 0.H9CCNNNCLTMLAR-N
    | |         0000069C: 55 44 00 00 10 17 00 10 03 03 03 00 00 00 01 FF FF 02 UD................
    | |         000006AE: 00 00 00 00 00 00 00 00 00 00 00 13 1F 00 13 00 00 00 ..................
    | |         000006C0: 00 FF FF FF 00 00 10 02 00 00 00 00 00 00 00 00 00 00 ..................
    | |         000006D2: 00 00 00 00 00 00 00 00 14 23 40 00 00 00 00 00 FF FF .........#@.......
    | |         000006E4: 7F 00 00 11 00 13 01 01 01 00 00 00 00 00 00 00 00 00 ..................
    | |         000006F6: 00 00 00 00 00 00 00 00 00 14 23 41 00 00 00 80 00 FF ..........#A......
    | |         00000708: FF FF 00 01 11 00 13 01 02 01 00 00 00 00 00 00 00 00 ..................
    | |         0000071A: 00 00 00 00 00 00 00 00 00 00 80 58 00 80 01 00 00 00 ...........X......
    | |         0000072C: 37 F5 01 E0 37 FF 03 C0 02 00 00 00 00 00 00 00 00 00 7...7.............
    | |         0000073E: E0 FF FF FF EF FF 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | |         00000750: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | |         00000762: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | |         00000774: 00 00 00 00 00 00 00 00 00 00 82 14 26 F0 24 41 4D 54 ............&.$AMT
    | |         00000786: 00 00 00 00 00 A5 AF 02 C0 00 00 00 00 00 83 06 00 83 ..................
    | |         00000798: 06 07 00 00 84 06 00 84 00 00 00 00 7F 04 7E 00 00 00 ..............~...
    | |       "IONameMatch" = "bios"
    | |       "IONameMatched" = "bios"
    | |       "SMBIOS-EPS" = 
    | |         00000000: 5F 53 4D 5F C6 1F 02 04 B7 00 00 00 00 00 00 00 5F 44 _SM_............_D
    | |         00000012: 4D 49 5F 1F AA 07 1F 00 AE 78 2F 00 24                MI_......x/.$
    | |     }
    | |     
    | +-o PCI0@0  <class IOACPIPlatformDevice, id 0x10000013d, registered, matched, active, busy 0 $
    | | | {
    | | |   "compatible" = <"PNP0A03">
    | | |   "IODTPersist" = <>
    | | |   "_STA" = 18446744073709551615
    | | |   "IOPCIConfigured" = Yes
    | | |   "acpi-address-spaces" = 
    | | |     00000000: 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000012: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 FE 00 00 00 ..................
    | | |     00000024: 00 00 00 00 00 00 00 00 00 00 00 00 FF 00 00 00 00 00 ..................
    | | |     00000036: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000048: 00 00 00 00 00 00 00 00 01 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000005A: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000006C: 00 00 00 00 F7 0C 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000007E: 00 00 F8 0C 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000090: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 01 00 ..................
    | | |     000000A2: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000000B4: 00 00 00 00 00 0D 00 00 00 00 00 00 FF FF 00 00 00 00 ..................
    | | |     000000C6: 00 00 00 00 00 00 00 00 00 00 00 F3 00 00 00 00 00 00 ..................
    | | |     000000D8: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000000EA: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000000FC: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 0A 00 00 00 ..................
    | | |     0000010E: 00 00 FF FF 0B 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000120: 00 00 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000132: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000144: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000156: 00 00 00 00 0C 00 00 00 00 00 FF 3F 0C 00 00 00 00 00 ...........?......
    | | |     00000168: 00 00 00 00 00 00 00 00 00 40 00 00 00 00 00 00 00 00 .........@........
    | | |     0000017A: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000018C: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000019E: 00 00 00 00 00 00 00 00 00 00 00 40 0C 00 00 00 00 00 ...........@......
    | | |     000001B0: FF 7F 0C 00 00 00 00 00 00 00 00 00 00 00 00 00 00 40 .................@
    | | |     000001C2: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000001D4: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000001E6: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000001F8: 00 80 0C 00 00 00 00 00 FF BF 0C 00 00 00 00 00 00 00 ..................
    | | |     0000020A: 00 00 00 00 00 00 00 40 00 00 00 00 00 00 00 00 00 00 .......@..........
    | | |     0000021C: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000022E: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000240: 00 00 00 00 00 00 00 00 00 C0 0C 00 00 00 00 00 FF FF ..................
    | | |     00000252: 0C 00 00 00 00 00 00 00 00 00 00 00 00 00 00 40 00 00 ...............@..
    | | |     00000264: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000276: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000288: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000029A: 0D 00 00 00 00 00 FF 3F 0D 00 00 00 00 00 00 00 00 00 .......?..........
    | | |     000002AC: 00 00 00 00 00 40 00 00 00 00 00 00 00 00 00 00 00 00 .....@............
    | | |     000002BE: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000002D0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000002E2: 00 00 00 00 00 00 00 40 0D 00 00 00 00 00 FF 7F 0D 00 .......@..........
    | | |     000002F4: 00 00 00 00 00 00 00 00 00 00 00 00 00 40 00 00 00 00 .............@....
    | | |     00000306: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000318: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000032A: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 80 0D 00 ..................
    | | |     0000033C: 00 00 00 00 FF BF 0D 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000034E: 00 00 00 40 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ...@..............
    | | |     00000360: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000372: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000384: 00 00 00 00 00 C0 0D 00 00 00 00 00 FF FF 0D 00 00 00 ..................
    | | |     00000396: 00 00 00 00 00 00 00 00 00 00 00 40 00 00 00 00 00 00 ...........@......
    | | |     000003A8: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000003BA: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000003CC: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 80 7F 00 00 ..................
    | | |     000003DE: 00 00 FF FF FF DF 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     000003F0: 00 00 80 60 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ...`..............
    | | |     00000402: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000414: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     00000426: 00 00 00 00 00 FD 00 00 00 00 FF FF 7F FE 00 00 00 00 ..................
    | | |     00000438: 00 00 00 00 00 00 00 00 00 00 80 01 00 00 00 00 00 00 ..................
    | | |     0000044A: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000045C: 00 00 00 00                                           ....
    | | |   "IODeviceMemory" = (({"address"=3320,"length"=8}))
    | | |   "#size-cells" = <02000000>
    | | |   "_UID" = "0"
    | | |   "acpi-pci-routing-table" = 
    | | |     00000000: 18 00 00 00 00 00 00 00 FF FF 01 00 00 00 00 00 10 00 ..................
    | | |     00000012: 00 00 00 00 00 00 18 00 00 00 01 00 00 00 FF FF 01 00 ..................
    | | |     00000024: 00 00 00 00 11 00 00 00 00 00 00 00 18 00 00 00 02 00 ..................
    | | |     00000036: 00 00 FF FF 01 00 00 00 00 00 12 00 00 00 00 00 00 00 ..................
    | | |     00000048: 18 00 00 00 03 00 00 00 FF FF 01 00 00 00 00 00 13 00 ..................
    | | |     0000005A: 00 00 00 00 00 00 18 00 00 00 00 00 00 00 FF FF 04 00 ..................
    | | |     0000006C: 00 00 00 00 10 00 00 00 00 00 00 00 18 00 00 00 00 00 ..................
    | | |     0000007E: 00 00 FF FF 05 00 00 00 00 00 10 00 00 00 00 00 00 00 ..................
    | | |     00000090: 18 00 00 00 00 00 00 00 FF FF 08 00 00 00 00 00 10 00 ..................
    | | |     000000A2: 00 00 00 00 00 00 18 00 00 00 00 00 00 00 FF FF 1F 00 ..................
    | | |     000000B4: 00 00 00 00 10 00 00 00 00 00 00 00 18 00 00 00 01 00 ..................
    | | |     000000C6: 00 00 FF FF 1F 00 00 00 00 00 11 00 00 00 00 00 00 00 ..................
    | | |     000000D8: 18 00 00 00 02 00 00 00 FF FF 1F 00 00 00 00 00 12 00 ..................
    | | |     000000EA: 00 00 00 00 00 00 18 00 00 00 03 00 00 00 FF FF 1F 00 ..................
    | | |     000000FC: 00 00 00 00 13 00 00 00 00 00 00 00 18 00 00 00 00 00 ..................
    | | |     0000010E: 00 00 FF FF 1E 00 00 00 00 00 14 00 00 00 00 00 00 00 ..................
    | | |     00000120: 18 00 00 00 01 00 00 00 FF FF 1E 00 00 00 00 00 15 00 ..................
    | | |     00000132: 00 00 00 00 00 00 18 00 00 00 02 00 00 00 FF FF 1E 00 ..................
    | | |     00000144: 00 00 00 00 16 00 00 00 00 00 00 00 18 00 00 00 03 00 ..................
    | | |     00000156: 00 00 FF FF 1E 00 00 00 00 00 17 00 00 00 00 00 00 00 ..................
    | | |     00000168: 18 00 00 00 00 00 00 00 FF FF 1D 00 00 00 00 00 10 00 ..................
    | | |     0000017A: 00 00 00 00 00 00 18 00 00 00 01 00 00 00 FF FF 1D 00 ..................
    | | |     0000018C: 00 00 00 00 11 00 00 00 00 00 00 00 18 00 00 00 02 00 ..................
    | | |     0000019E: 00 00 FF FF 1D 00 00 00 00 00 12 00 00 00 00 00 00 00 ..................
    | | |     000001B0: 18 00 00 00 03 00 00 00 FF FF 1D 00 00 00 00 00 13 00 ..................
    | | |     000001C2: 00 00 00 00 00 00 18 00 00 00 00 00 00 00 FF FF 1C 00 ..................
    | | |     000001D4: 00 00 00 00 10 00 00 00 00 00 00 00 18 00 00 00 01 00 ..................
    | | |     000001E6: 00 00 FF FF 1C 00 00 00 00 00 11 00 00 00 00 00 00 00 ..................
    | | |     000001F8: 18 00 00 00 02 00 00 00 FF FF 1C 00 00 00 00 00 12 00 ..................
    | | |     0000020A: 00 00 00 00 00 00 18 00 00 00 03 00 00 00 FF FF 1C 00 ..................
    | | |     0000021C: 00 00 00 00 13 00 00 00 00 00 00 00 18 00 00 00 00 00 ..................
    | | |     0000022E: 00 00 FF FF 1B 00 00 00 00 00 10 00 00 00 00 00 00 00 ..................
    | | |     00000240: 18 00 00 00 01 00 00 00 FF FF 1B 00 00 00 00 00 11 00 ..................
    | | |     00000252: 00 00 00 00 00 00 18 00 00 00 02 00 00 00 FF FF 1B 00 ..................
    | | |     00000264: 00 00 00 00 12 00 00 00 00 00 00 00 18 00 00 00 03 00 ..................
    | | |     00000276: 00 00 FF FF 1B 00 00 00 00 00 13 00 00 00 00 00 00 00 ..................
    | | |     00000288: 18 00 00 00 00 00 00 00 FF FF 19 00 00 00 00 00 20 00 ................ .
    | | |     0000029A: 00 00 00 00 00 00 18 00 00 00 01 00 00 00 FF FF 19 00 ..................
    | | |     000002AC: 00 00 00 00 21 00 00 00 00 00 00 00 18 00 00 00 02 00 ....!.............
    | | |     000002BE: 00 00 FF FF 19 00 00 00 00 00 22 00 00 00 00 00 00 00 ..........".......
    | | |     000002D0: 18 00 00 00 00 00 00 00 FF FF 16 00 00 00 00 00 10 00 ..................
    | | |     000002E2: 00 00 00 00 00 00 18 00 00 00 01 00 00 00 FF FF 16 00 ..................
    | | |     000002F4: 00 00 00 00 11 00 00 00 00 00 00 00 18 00 00 00 02 00 ..................
    | | |     00000306: 00 00 FF FF 16 00 00 00 00 00 12 00 00 00 00 00 00 00 ..................
    | | |     00000318: 18 00 00 00 03 00 00 00 FF FF 16 00 00 00 00 00 13 00 ..................
    | | |     0000032A: 00 00 00 00 00 00 18 00 00 00 00 00 00 00 FF FF 15 00 ..................
    | | |     0000033C: 00 00 00 00 10 00 00 00 00 00 00 00 18 00 00 00 01 00 ..................
    | | |     0000034E: 00 00 FF FF 15 00 00 00 00 00 11 00 00 00 00 00 00 00 ..................
    | | |     00000360: 18 00 00 00 02 00 00 00 FF FF 15 00 00 00 00 00 12 00 ..................
    | | |     00000372: 00 00 00 00 00 00 18 00 00 00 03 00 00 00 FF FF 15 00 ..................
    | | |     00000384: 00 00 00 00 13 00 00 00 00 00 00 00 18 00 00 00 00 00 ..................
    | | |     00000396: 00 00 FF FF 14 00 00 00 00 00 10 00 00 00 00 00 00 00 ..................
    | | |     000003A8: 18 00 00 00 03 00 00 00 FF FF 14 00 00 00 00 00 13 00 ..................
    | | |     000003BA: 00 00 00 00 00 00 18 00 00 00 01 00 00 00 FF FF 14 00 ..................
    | | |     000003CC: 00 00 00 00 11 00 00 00 00 00 00 00 18 00 00 00 02 00 ..................
    | | |     000003DE: 00 00 FF FF 14 00 00 00 00 00 12 00 00 00 00 00 00 00 ..................
    | | |     000003F0: 18 00 00 00 00 00 00 00 FF FF 13 00 00 00 00 00 14 00 ..................
    | | |     00000402: 00 00 00 00 00 00 18 00 00 00 00 00 00 00 FF FF 02 00 ..................
    | | |     00000414: 00 00 00 00 10 00 00 00 00 00 00 00 18 00 00 00 00 00 ..................
    | | |     00000426: 00 00 FF FF 17 00 00 00 00 00 10 00 00 00 00 00 00 00 ..................
    | | |     00000438: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | | |     0000044A: 00 00 00 00 00 00                                     ......
    | | |   "_ADR" = 0
    | | |   "device-properties" = {"acpi-device"="IOACPIPlatformDevice is not serializable","acpi-p$
    | | |   "#address-cells" = <03000000>
    | | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0"
    | | |   "name" = <"PNP0A08">
    | | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | | | }
    | | | 
    | | +-o AppleACPIPCI  <class AppleACPIPCI, id 0x100000263, registered, matched, active, busy 0 $
    | |   | {
    | |   |   "IOProbeScore" = 5000
    | |   |   "CFBundleIdentifier" = "com.apple.driver.AppleACPIPlatform"
    | |   |   "IOProviderClass" = "IOACPIPlatformDevice"
    | |   |   "IOClass" = "AppleACPIPCI"
    | |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   "IONameMatch" = "PNP0A03"
    | |   |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CapabilityFlags"=258,"CurrentPowerStat$
    | |   |   "IONameMatched" = "PNP0A03"
    | |   | }
    | |   | 
    | |   +-o pci8086,5904@0  <class IOPCIDevice, id 0x10000027c, registered, matched, active, busy$
    | |   |   {
    | |   |     "compatible" = <"pci1028,75b","pci8086,5904","pciclass,060000">
    | |   |     "subsystem-vendor-id" = <28100000>
    | |   |     "IOName" = "pci8086,5904"
    | |   |     "reg" = 
    | |   |       00000000: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   |       00000011: 00 00 00                                           ...
    | |   |     "device-id" = <04590000>
    | |   |     "IOPowerManagement" = {"CapabilityFlags"=258,"CurrentPowerState"=2,"ChildProxyPower$
    | |   |     "IOPCIResourced" = Yes
    | |   |     "revision-id" = <02000000>
    | |   |     "vendor-id" = <86800000>
    | |   |     "pcidebug" = "0:0:0"
    | |   |     "class-code" = <00000600>
    | |   |     "name" = <"pci8086,5904">
    | |   |     "subsystem-id" = <5b070000>
    | |   |   }
    | |   |   
    | |   +-o IGPU@2  <class IOPCIDevice, id 0x1000001e3, registered, matched, active, busy 0 (1932$
    | |   | | {
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | |   "AAPL00,PanelPowerOn" = <19010000>
    | |   | |   "assigned-addresses" = 
    | |   | |     00: phys.hi: 82001010 phys.mid: 0000007f phys.lo: 90000000
    | |   | |         size.hi: 00000000 size.lo: 01000000
    | |   | |         bus: 0 dev: 2 func: 0 reg: 16
    | |   | |         type: Mem flags: abs
    | |   | |     01: phys.hi: c2001018 phys.mid: 0000007f phys.lo: 80000000
    | |   | |         size.hi: 00000000 size.lo: 10000000
    | |   | |         bus: 0 dev: 2 func: 0 reg: 24
    | |   | |         type: Mem flags: abs, prefetch
    | |   | |     02: phys.hi: 81001020 phys.mid: 00000000 phys.lo: 0000f000
    | |   | |         size.hi: 00000000 size.lo: 00000040
    | |   | |         bus: 0 dev: 2 func: 0 reg: 32
    | |   | |         type: I/O flags: abs
    | |   | |   "class-code" = <00000300>
    | |   | |   "subsystem-vendor-id" = <28100000>
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "hda-gfx" = <"onboard-1">
    | |   | |   "IOPCIExpressLinkCapabilities" = 0
    | |   | |   "AAPL,ig-platform-id" = <00001619>
    | |   | |   "IOName" = "display"
    | |   | |   "IOPCIMSIMode" = Yes
    | |   | |   "AAPL00,DualLink" = <01>
    | |   | |   "pcidebug" = "0:2:0"
    | |   | |   "IOPCIExpressLinkStatus" = 0
    | |   | |   "AAPL,GfxYTile" = <01000000>
    | |   | |   "IOPCIExpressCapabilities" = 146
    | |   | |   "pci-aspm-default" = 0
    | |   | |   "IOInterruptControllers" = ("io-apic-0","IOPCIMessagedInterruptController")
    | |   | |   "AAPL00,PanelPowerDown" = <"<">
    | |   | |   "AAPL,gray-value" = <00000000>
    | |   | |   "built-in" = <00>
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "IODeviceMemory" = (({"address"=547876765696,"length"=16777216}),({"address"=547608$
    | |   | |   "AAPL00,PanelPowerOff" = <11000000>
    | |   | |   "name" = <"display">
    | |   | |   "graphic-options" = <0c000000>
    | |   | |   "model" = <"Intel HD Graphics 620">
    | |   | |   "subsystem-id" = <5b070000>
    | |   | |   "AAPL,gray-page" = <01000000>
    | |   | |   "AAPL00,PanelPowerUp" = <"0">
    | |   | |   "RM,device-id" = <12190000>
    | |   | |   "compatible" = <"pci1028,75b","pci8086,5916","pciclass,030000","IGPU">
    | |   | |   "AAPL00,PanelCycleDelay" = <fa000000>
    | |   | |   "IOReportLegendPublic" = Yes
    | |   | |   "reg" = 
    | |   | |     00000000: 00 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00 10 10 00 02 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000022: 00 00 00 00 00 01 18 10 00 42 00 00 00 00 00 00 00 .........B.......
    | |   | |     00000033: 00 00 00 00 00 00 00 00 10 20 10 00 01 00 00 00 00 ......... .......
    | |   | |     00000044: 00 00 00 00 00 00 00 00 40 00 00 00                ........@...
    | |   | |   "AAPL,Gfx324" = <01000000>
    | |   | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IORepor$
    | |   | |   "device-id" = <16190000>
    | |   | |   "revision-id" = <02000000>
    | |   | |   "IOInterruptSpecifiers" = (<1000000007000000>,<0100000000000100>)
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/IGPU@20000"
    | |   | | }
    | |   | | 
    | |   | +-o FakePCIID  <class FakePCIID, id 0x100000283, !registered, !matched, active, busy 0,$
    | |   | |   {
    | |   | |     "IOPCIPrimaryMatch" = "0x19068086 0x19138086 0x191e8086 0x19168086 0x191b8086 0x1$
    | |   | |     "CFBundleIdentifier" = "org.rehabman.driver.FakePCIID"
    | |   | |     "IOMatchCategory" = "FakePCIID"
    | |   | |     "IOClass" = "FakePCIID"
    | |   | |     "FakeProperties" = {"RM,device-id"=<12190000>}
    | |   | |     "IOPCIClassMatch" = "0x03000000&0xff000000"
    | |   | |     "IOProbeScore" = 9001
    | |   | |     "IOProviderClass" = "IOPCIDevice"
    | |   | |     "IOPersonalityPublisher" = "org.rehabman.injector.FakePCIID-Intel-HD-Graphics"
    | |   | |     "RM,Version" = "org.rehabman.driver.FakePCIID 1.3.3"
    | |   | |     "RM,Build" = "Release-rehabman"
    | |   | |   }
    | |   | |   
    | |   | +-o AppleIntelFramebufferController  <class AppleIntelFramebufferController, id 0x10000$
    | |   | | | {
    | |   | | |   "IOClass" = "AppleIntelFramebufferController"
    | |   | | |   "CFBundleIdentifier" = "com.apple.driver.AppleIntelSKLGraphicsFramebuffer"
    | |   | | |   "IOProviderClass" = "IOPCIDevice"
    | |   | | |   "FeatureControl" = {"SpreadON"=1,"EDPDownSpreadDisable"=0,"YTiling"=1,"SupportDyn$
    | |   | | |   "IOPCIClassMatch" = "0x03000000&0xff000000"
    | |   | | |   "IOSourceVersion" = "0.0.0.0.0"
    | |   | | |   "FBCControl" = {"Compression"=1}
    | |   | | |   "IOProbeScore" = 80005
    | |   | | |   "NumFrameBuffer" = <03>
    | |   | | |   "dpm" = <01000000>
    | |   | | |   "IOMatchCategory" = "IOFramebuffer"
    | |   | | |   "IOReportLegend" = ({"IOReportChannels"=((5391152,6442450945,"RC0"),(5391153,6442$
    | |   | | |   "IOReportLegendPublic" = Yes
    | |   | | |   "IOPCIPrimaryMatch" = "0x19168086 0x191E8086 0x19268086 0x19278086 0x19128086 0x1$
    | |   | | |   "FBMemControl" = 11
    | |   | | |   "PMTControl" = {"DisplayEngineCounting"=0}
    | |   | | |   "Debug" = {"LogEnable"=Yes,"LogHeader"={"Module"=Yes,"Tag"=No,"File"=No,"StackLev$
    | |   | | |   "VRAM,totalMB" = <0006000000000000>
    | |   | | | }
    | |   | | | 
    | |   | | +-o IntelFBClientControl  <class IntelFBClientControl, id 0x10000036d, registered, ma$
    | |   | | | | {
    | |   | | | |   "IOUserClientClass" = "AppleGraphicsDeviceControlClient"
    | |   | | | | }
    | |   | | | | 
    | |   | | | +-o AppleGraphicsDeviceControlPlugin  <class AppleGraphicsDeviceControlPlugin, id 0$
    | |   | | | |   {
    | |   | | | |   }
    | |   | | | |   
    | |   | | | +-o AppleGraphicsDevicePolicy  <class AppleGraphicsDevicePolicy, id 0x100000371, !r$
    | |   | | | | | {
    | |   | | | | |   "IOClass" = "AppleGraphicsDevicePolicy"
    | |   | | | | |   "CFBundleIdentifier" = "com.apple.driver.AppleGraphicsDevicePolicy"
    | |   | | | | |   "IOProviderClass" = "AppleGraphicsDeviceControl"
    | |   | | | | |   "IOPowerManagement" = {"CapabilityFlags"=32768,"MaxPowerState"=1,"CurrentPowe$
    | |   | | | | |   "IOProbeScore" = 1000
    | |   | | | | |   "Config2" = {"GFX0"={"EDID"={"index"=0},"FeatureControl"=12,"unload"=No}}
    | |   | | | | |   "Default" = {"none"=""}
    | |   | | | | |   "IOMatchCategory" = "AppleGraphicsDevicePolicy"
    | |   | | | | |   "IOResourceMatch" = "IOKit"
    | |   | | | | |   "ConfigMap" = {"Mac-F60DEB81FF30ACF6"="Config1","Mac-C9CF552659EA9913"="none"$
    | |   | | | | |   "Config1" = {"GFX1"={"unload"=Yes}}
    | |   | | | | |   "Config3" = {"IGPU"={"unload"=Yes},"GFX0"={"EDID"={"index"=0},"FeatureControl$
    | |   | | | | | }
    | |   | | | | | 
    | |   | | | | +-o AGDPClientControl  <class AGDPClientControl, id 0x100000372, registered, matc$
    | |   | | | |   | {
    | |   | | | |   |   "NeedsPolicyDriver" = No
    | |   | | | |   |   "IOUserClientClass" = "AppleGraphicsDeviceControlClient"
    | |   | | | |   |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   | | | |   | }
    | |   | | | |   | 
    | |   | | | |   +-o AppleGraphicsDeviceControlClient  <class AppleGraphicsDeviceControlClient, $
    | |   | | | |       {
    | |   | | | |         "IOUserClientCreator" = "pid 88, displaypolicyd"
    | |   | | | |       }
    | |   | | | |       
    | |   | | | +-o AppleGraphicsDeviceControlClient  <class AppleGraphicsDeviceControlClient, id 0$
    | |   | | | |   {
    | |   | | | |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   | | | |   }
    | |   | | | |   
    | |   | | | +-o AppleGraphicsDeviceControlClient  <class AppleGraphicsDeviceControlClient, id 0$
    | |   | | | |   {
    | |   | | | |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   | | | |   }
    | |   | | | |   
    | |   | | | +-o AppleGraphicsDeviceControlClient  <class AppleGraphicsDeviceControlClient, id 0$
    | |   | | |     {
    | |   | | |       "IOUserClientCreator" = "pid 128, WindowServer"
    | |   | | |     }
    | |   | | |     
    | |   | | +-o AppleIntelMEClientController  <class AppleIntelMEClientController, id 0x100000370$
    | |   | |     {
    | |   | |       "IOUserClientClass" = "AppleSNBFBUserClient"
    | |   | |       "IOPowerManagement" = {"CapabilityFlags"=32768,"MaxPowerState"=1,"CurrentPowerS$
    | |   | |     }
    | |   | |     
    | |   | +-o AppleIntelFramebuffer@0  <class AppleIntelFramebuffer, id 0x100000358, registered, $
    | |   | | | {
    | |   | | |   "IOI2CTransactionTypes" = 19
    | |   | | |   "IOFBScalerInfo" = 
    | |   | | |     00000000: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 0E .................
    | |   | | |     00000011: 00 00 00 FF 1F 00 00 FF 1F 00 00 00 00 00 00 00 00 .................
    | |   | | |     00000022: 00 00 00 00 00 00 00 00 00 00 00 00 00 00          ..............
    | |   | | |   "IOPMStrictTreeOrder" = Yes
    | |   | | |   "av-signal-type" = <00000000>
    | |   | | |   "IOFBMemorySize" = 268435456
    | |   | | |   "IOFBDependentIndex" = 0
    | |   | | |   "IOFBUIScale" = <01000000>
    | |   | | |   "audio-codec-info" = <00000000>
    | |   | | |   "boot-gamma-restored" = <00000000>
    | |   | | |   "IOFBGammaCount" = 1024
    | |   | | |   "IOFBCurrentPixelCount" = 6222720
    | |   | | |   "IOFBCLUTDefer" = Yes
    | |   | | |   "IOFramebufferOpenGLIndex" = 0
    | |   | | |   "AAPL,DisplayPipe" = <00000000>
    | |   | | |   "IOFBI2CInterfaceInfo" = ({"IOI2CInterfaceID"=0,"IOI2CTransactionTypes"=19})
    | |   | | |   "connector-type" = <02000000>
    | |   | | |   "IODisplayParameters" = "IOFramebufferParameterHandler is not serializable"
    | |   | | |   "startup-timing" = 
    | |   | | |     00000000: 00 00 00 00 00 00 00 80 10 10 00 80 00 00 00 00 00 .................
    | |   | | |     00000011: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 08 .................
    | |   | | |     00000022: 00 00 80 04 00 00 00 00 00 00 01 00 00 00 D0 57 3F ...............W?
    | |   | | |     00000033: 16 00 00 00 00 D0 57 3F 16 00 00 00 00 D0 57 3F 16 ......W?......W?.
    | |   | | |     00000044: 00 00 00 00 80 0C 00 00 A0 00 00 00 30 00 00 00 20 ............0... 
    | |   | | |     00000055: 00 00 00 08 07 00 00 34 00 00 00 03 00 00 00 05 00 .......4.........
    | |   | | |     00000066: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     00000077: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     00000088: 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     00000099: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00       ...............
    | |   | | |   "AAPL,boot-display" = Yes
    | |   | | |   "IOAccelTypes" = "IOService:/AppleACPIPlatformExpert/PCI0@0/AppleACPIPCI/IGPU@2/I$
    | |   | | |   "built-in" = <>
    | |   | | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"MaxPowerState"=2,"CurrentPowerStat$
    | |   | | |   "IOFBCurrentPixelClock" = 373250000
    | |   | | |   "IOFBGammaWidth" = 10
    | |   | | |   "IOFBDependentID" = 4294968145
    | |   | | |   "IOFBConfig" = {"IOFBDetailedTimings"=(<00100080000000000000000000000000000000000$
    | |   | | |   "IOAccelIndex" = 0
    | |   | | |   "IOFBWaitCursorFrames" = 29
    | |   | | |   "IOFBIntegrated" = Yes
    | |   | | |   "IOFBProbeOptions" = 1025
    | |   | | |   "IOFBNeedsRefresh" = No
    | |   | | |   "IOFBWaitCursorPeriod" = 33333333
    | |   | | |   "IOFBTransform" = 0
    | |   | | |   "IOFBCursorInfo" = (<010000000001000000010000200000000000000000000000000000000000$
    | |   | | |   "IOFBI2CInterfaceIDs" = (0)
    | |   | | |   "IOAccelRevision" = 2
    | |   | | |   "IOCFPlugInTypes" = {"ACCF0000-0000-0000-0000-000a2789904e"="IOAccelerator2D.plug$
    | |   | | |   "IOFBDetailedTimings" = (<0010008000000000000000000000000000000000000000000000000$
    | |   | | |   "IOFBTimingRange" = 
    | |   | | |     00000000: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     00000011: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 2D ................-
    | |   | | |     00000022: 31 01 00 00 00 00 80 74 D2 1A 00 00 00 00 00 00 00 1......t.........
    | |   | | |     00000033: 00 0F 00 00 00 0F 00 00 00 08 00 00 00 00 00 00 00 .................
    | |   | | |     00000044: FF FF FF FF 00 00 00 00 FF FF FF FF FF 1F 00 00 FF .................
    | |   | | |     00000055: 1F 00 00 00 00 00 00 00 00 00 00 01 01 01 01 01 01 .................
    | |   | | |     00000066: 01 01 01 01 01 01 01 01 00 00 00 00 00 00 00 20 00 ............... .
    | |   | | |     00000077: 00 00 00 00 00 FF 1F 00 00 00 00 00 00 FF 1F 00 00 .................
    | |   | | |     00000088: 00 00 00 00 FF 1F 00 00 00 00 00 00 00 0C 00 00 00 .................
    | |   | | |     00000099: 00 00 00 FF 1F 00 00 00 00 00 00 FF 1F 00 00 00 00 .................
    | |   | | |     000000AA: 00 00 FF 1F 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000BB: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000CC: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000DD: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000EE: 00 00                                              ..
    | |   | | |   "IOFBCurrentPixelCountReal" = 6222720
    | |   | | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   | | |   "port-number" = 0
    | |   | | | }
    | |   | | | 
    | |   | | +-o AppleMCCSControlModule  <class AppleMCCSControlModule, id 0x100000373, registered$
    | |   | | | | {
    | |   | | | |   "IOProbeScore" = 0
    | |   | | | |   "CFBundleIdentifier" = "com.apple.driver.AppleMCCSControl"
    | |   | | | |   "IOMatchCategory" = "AppleMCCSControlFamily"
    | |   | | | |   "IOClass" = "AppleMCCSControlModule"
    | |   | | | |   "IOProviderClass" = "IOFramebuffer"
    | |   | | | |   "IOKitDebug" = 0
    | |   | | | |   "IOUserClientClass" = "AppleMCCSUserClient"
    | |   | | | |   "IOResourceMatch" = "IOKit"
    | |   | | | | }
    | |   | | | | 
    | |   | | | +-o AppleMCCSParameterHandler  <class AppleMCCSParameterHandler, id 0x100000375, re$
    | |   | | |     {
    | |   | | |       "IOProbeScore" = 0
    | |   | | |       "CFBundleIdentifier" = "com.apple.driver.AppleMCCSControl"
    | |   | | |       "IOMatchCategory" = "IODisplayParameters"
    | |   | | |       "IOClass" = "AppleMCCSParameterHandler"
    | |   | | |       "IOProviderClass" = "AppleMCCSControlFamily"
    | |   | | |       "IOKitDebug" = 0
    | |   | | |       "AppleMCCSFeatures" = 1
    | |   | | |       "IOResourceMatch" = "IOKit"
    | |   | | |     }
    | |   | | |     
    | |   | | +-o AppleUpstreamUserClientDriver  <class AppleUpstreamUserClientDriver, id 0x1000003$
    | |   | | |   {
    | |   | | |     "IOProbeScore" = 0
    | |   | | |     "CFBundleIdentifier" = "com.apple.driver.AppleUpstreamUserClient"
    | |   | | |     "IOProviderClass" = "IOFramebuffer"
    | |   | | |     "IOClass" = "AppleUpstreamUserClientDriver"
    | |   | | |     "IOMatchCategory" = "AppleUpstreamUserClientDriver"
    | |   | | |     "IOUserClientClass" = "AppleUpstreamUserClient"
    | |   | | |     "IOResourceMatch" = "IOKit"
    | |   | | |   }
    | |   | | |   
    | |   | | +-o IOFramebufferI2CInterface  <class IOFramebufferI2CInterface, id 0x1000003d0, regi$
    | |   | | |   {
    | |   | | |     "IOI2CTransactionTypes" = 19
    | |   | | |     "IOI2CSupportedCommFlags" = 2
    | |   | | |     "IOI2CBusType" = 1
    | |   | | |     "IOI2CInterfaceID" = 0
    | |   | | |   }
    | |   | | |   
    | |   | | +-o display0  <class IODisplayConnect, id 0x1000003d1, registered, matched, active, b$
    | |   | | | | {
    | |   | | | | }
    | |   | | | | 
    | |   | | | +-o AppleBacklightDisplay  <class AppleBacklightDisplay, id 0x1000003d2, registered$
    | |   | | |     {
    | |   | | |       "IOClass" = "AppleBacklightDisplay"
    | |   | | |       "CFBundleIdentifier" = "com.apple.iokit.IOGraphicsFamily"
    | |   | | |       "IOProviderClass" = "IODisplayConnect"
    | |   | | |       "DisplayProductID" = 5194
    | |   | | |       "IODisplayEDID" = 
    | |   | | |         00000000: 00 FF FF FF FF FF FF 00 4D 10 4A 14 00 00 00 00 ........M.J.....
    | |   | | |         00000010: 17 19 01 04 A5 1D 11 78 0E DE 50 A3 54 4C 99 26 .......x..P.TL.&
    | |   | | |         00000020: 0F 50 54 00 00 00 01 01 01 01 01 01 01 01 01 01 .PT.............
    | |   | | |         00000030: 01 01 01 01 01 01 CD 91 80 A0 C0 08 34 70 30 20 ............4p0 
    | |   | | |         00000040: 35 00 26 A5 10 00 00 18 A4 74 80 A0 C0 08 34 70 5.&......t....4p
    | |   | | |         00000050: 30 20 35 00 26 A5 10 00 00 18 00 00 00 FE 00 52 0 5.&..........R
    | |   | | |         00000060: 58 4E 34 39 14 4C 51 31 33 33 5A 31 00 00 00 00 XN49.LQ133Z1....
    | |   | | |         00000070: 00 02 41 03 28 00 12 00 00 0B 01 0A 20 20 00 40 ..A.(.......  .@
    | |   | | |       "IODisplayPrefsKey" = "IOService:/AppleACPIPlatformExpert/PCI0@0/AppleACPIPCI$
    | |   | | |       "IODisplayParameters" = {"commit"={"reg"=0},"fade-time2"={"min"=0,"max"=10000$
    | |   | | |       "IOProbeScore" = 3000
    | |   | | |       "IOPowerManagement" = {"CapabilityFlags"=49152,"MaxPowerState"=3,"CurrentPowe$
    | |   | | |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |   | | |       "IODisplayAttributes" = {"IODisplayAttributes"=<676174760000000073676c6600000$
    | |   | | |       "IODisplayConnectFlags" = <00080000>
    | |   | | |       "DisplayVendorID" = 19728
    | |   | | |       "DisplaySerialNumber" = 0
    | |   | | |     }
    | |   | | |     
    | |   | | +-o IOFramebufferUserClient  <class IOFramebufferUserClient, id 0x1000003db, !registe$
    | |   | | |   {
    | |   | | |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   | | |   }
    | |   | | |   
    | |   | | +-o IOFramebufferSharedUserClient  <class IOFramebufferSharedUserClient, id 0x1000004$
    | |   | |     {
    | |   | |       "IOUserClientSharedInstance" = Yes
    | |   | |       "IOUserClientCreator" = "pid 395, waterfox"
    | |   | |     }
    | |   | |     
    | |   | +-o AppleIntelFramebuffer@1  <class AppleIntelFramebuffer, id 0x100000359, registered, $
    | |   | | | {
    | |   | | |   "IOFBGammaCount" = 1024
    | |   | | |   "IOFBConfig" = {"IOFB0Hz"=Yes,"IOFBModes"=({"ID"=18446744073709551360,"DM"=<01000$
    | |   | | |   "IOFBIntegrated" = Yes
    | |   | | |   "IOPMStrictTreeOrder" = Yes
    | |   | | |   "IOI2CTransactionTypes" = 19
    | |   | | |   "IOFBGammaWidth" = 10
    | |   | | |   "IOPowerManagement" = {"MaxPowerState"=2,"CurrentPowerState"=2,"CapabilityFlags"=$
    | |   | | |   "AAPL,DisplayPipe" = <ffff0000>
    | |   | | |   "IOFramebufferOpenGLIndex" = 1
    | |   | | |   "connector-type" = <00040000>
    | |   | | |   "IOFBI2CInterfaceIDs" = (4294967296)
    | |   | | |   "IOFBCursorInfo" = ()
    | |   | | |   "IOFBWaitCursorFrames" = 29
    | |   | | |   "IOFBDependentID" = 4294968145
    | |   | | |   "IOFBUIScale" = <00000000>
    | |   | | |   "IOAccelRevision" = 2
    | |   | | |   "IOFBNeedsRefresh" = Yes
    | |   | | |   "IOCFPlugInTypes" = {"ACCF0000-0000-0000-0000-000a2789904e"="IOAccelerator2D.plug$
    | |   | | |   "IOFBCLUTDefer" = Yes
    | |   | | |   "IOFBTimingRange" = 
    | |   | | |     00000000: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     00000011: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 2D ................-
    | |   | | |     00000022: 31 01 00 00 00 00 80 74 D2 1A 00 00 00 00 00 00 00 1......t.........
    | |   | | |     00000033: 00 0F 00 00 00 0F 00 00 00 08 00 00 00 00 00 00 00 .................
    | |   | | |     00000044: FF FF FF FF 00 00 00 00 FF FF FF FF FF 1F 00 00 FF .................
    | |   | | |     00000055: 1F 00 00 00 00 00 00 00 00 00 00 01 01 01 01 01 01 .................
    | |   | | |     00000066: 01 01 01 01 01 01 01 01 00 00 00 00 00 00 00 20 00 ............... .
    | |   | | |     00000077: 00 00 00 00 00 FF 1F 00 00 00 00 00 00 FF 1F 00 00 .................
    | |   | | |     00000088: 00 00 00 00 FF 1F 00 00 00 00 00 00 00 0C 00 00 00 .................
    | |   | | |     00000099: 00 00 00 FF 1F 00 00 00 00 00 00 FF 1F 00 00 00 00 .................
    | |   | | |     000000AA: 00 00 FF 1F 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000BB: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000CC: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000DD: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000EE: 00 00                                              ..
    | |   | | |   "IOAccelIndex" = 1
    | |   | | |   "IOFBTransform" = 0
    | |   | | |   "IOFBDependentIndex" = 1
    | |   | | |   "IOFBI2CInterfaceInfo" = ({"IOI2CInterfaceID"=0,"IOI2CTransactionTypes"=19})
    | |   | | |   "IODisplayParameters" = "IOFramebufferParameterHandler is not serializable"
    | |   | | |   "port-number" = 5
    | |   | | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   | | |   "IOFBScalerInfo" = 
    | |   | | |     00000000: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 3E ................>
    | |   | | |     00000011: 00 00 00 FF 1F 00 00 FF 1F 00 00 00 00 00 00 00 00 .................
    | |   | | |     00000022: 00 00 00 00 00 00 00 00 00 00 00 00 00 00          ..............
    | |   | | |   "IOFBWaitCursorPeriod" = 33333333
    | |   | | |   "IOFBProbeOptions" = 1025
    | |   | | |   "IOAccelTypes" = "IOService:/AppleACPIPlatformExpert/PCI0@0/AppleACPIPCI/IGPU@2/I$
    | |   | | | }
    | |   | | | 
    | |   | | +-o AppleMCCSControlModule  <class AppleMCCSControlModule, id 0x100000376, registered$
    | |   | | | | {
    | |   | | | |   "IOProbeScore" = 0
    | |   | | | |   "CFBundleIdentifier" = "com.apple.driver.AppleMCCSControl"
    | |   | | | |   "IOMatchCategory" = "AppleMCCSControlFamily"
    | |   | | | |   "IOClass" = "AppleMCCSControlModule"
    | |   | | | |   "IOProviderClass" = "IOFramebuffer"
    | |   | | | |   "IOKitDebug" = 0
    | |   | | | |   "IOUserClientClass" = "AppleMCCSUserClient"
    | |   | | | |   "IOResourceMatch" = "IOKit"
    | |   | | | | }
    | |   | | | | 
    | |   | | | +-o AppleMCCSParameterHandler  <class AppleMCCSParameterHandler, id 0x100000378, re$
    | |   | | |     {
    | |   | | |       "IOProbeScore" = 0
    | |   | | |       "CFBundleIdentifier" = "com.apple.driver.AppleMCCSControl"
    | |   | | |       "IOMatchCategory" = "IODisplayParameters"
    | |   | | |       "IOClass" = "AppleMCCSParameterHandler"
    | |   | | |       "IOProviderClass" = "AppleMCCSControlFamily"
    | |   | | |       "IOKitDebug" = 0
    | |   | | |       "AppleMCCSFeatures" = 1
    | |   | | |       "IOResourceMatch" = "IOKit"
    | |   | | |     }
    | |   | | |     
    | |   | | +-o AppleUpstreamUserClientDriver  <class AppleUpstreamUserClientDriver, id 0x1000003$
    | |   | | |   {
    | |   | | |     "IOProbeScore" = 0
    | |   | | |     "CFBundleIdentifier" = "com.apple.driver.AppleUpstreamUserClient"
    | |   | | |     "IOProviderClass" = "IOFramebuffer"
    | |   | | |     "IOClass" = "AppleUpstreamUserClientDriver"
    | |   | | |     "IOMatchCategory" = "AppleUpstreamUserClientDriver"
    | |   | | |     "IOUserClientClass" = "AppleUpstreamUserClient"
    | |   | | |     "IOResourceMatch" = "IOKit"
    | |   | | |   }
    | |   | | |   
    | |   | | +-o IOFramebufferI2CInterface  <class IOFramebufferI2CInterface, id 0x1000003d8, regi$
    | |   | | |   {
    | |   | | |     "IOI2CTransactionTypes" = 19
    | |   | | |     "IOI2CSupportedCommFlags" = 2
    | |   | | |     "IOI2CBusType" = 1
    | |   | | |     "IOI2CInterfaceID" = 4294967296
    | |   | | |   }
    | |   | | |   
    | |   | | +-o IOFramebufferUserClient  <class IOFramebufferUserClient, id 0x1000003df, !registe$
    | |   | |     {
    | |   | |       "IOUserClientCreator" = "pid 128, WindowServer"
    | |   | |     }
    | |   | |     
    | |   | +-o AppleIntelFramebuffer@2  <class AppleIntelFramebuffer, id 0x10000035a, registered, $
    | |   | | | {
    | |   | | |   "IOFBGammaCount" = 1024
    | |   | | |   "IOFBConfig" = {"IOFB0Hz"=Yes,"IOFBModes"=({"ID"=18446744073709551360,"DM"=<01000$
    | |   | | |   "IOFBIntegrated" = Yes
    | |   | | |   "IOPMStrictTreeOrder" = Yes
    | |   | | |   "IOI2CTransactionTypes" = 19
    | |   | | |   "IOFBGammaWidth" = 10
    | |   | | |   "IOPowerManagement" = {"MaxPowerState"=2,"CurrentPowerState"=2,"CapabilityFlags"=$
    | |   | | |   "AAPL,DisplayPipe" = <ffff0000>
    | |   | | |   "IOFramebufferOpenGLIndex" = 2
    | |   | | |   "connector-type" = <00040000>
    | |   | | |   "IOFBI2CInterfaceIDs" = (8589934592)
    | |   | | |   "IOFBCursorInfo" = ()
    | |   | | |   "IOFBWaitCursorFrames" = 29
    | |   | | |   "IOFBDependentID" = 4294968145
    | |   | | |   "IOFBUIScale" = <00000000>
    | |   | | |   "IOAccelRevision" = 2
    | |   | | |   "IOFBNeedsRefresh" = Yes
    | |   | | |   "IOCFPlugInTypes" = {"ACCF0000-0000-0000-0000-000a2789904e"="IOAccelerator2D.plug$
    | |   | | |   "IOFBCLUTDefer" = Yes
    | |   | | |   "IOFBTimingRange" = 
    | |   | | |     00000000: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     00000011: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 2D ................-
    | |   | | |     00000022: 31 01 00 00 00 00 80 74 D2 1A 00 00 00 00 00 00 00 1......t.........
    | |   | | |     00000033: 00 0F 00 00 00 0F 00 00 00 08 00 00 00 00 00 00 00 .................
    | |   | | |     00000044: FF FF FF FF 00 00 00 00 FF FF FF FF FF 1F 00 00 FF .................
    | |   | | |     00000055: 1F 00 00 00 00 00 00 00 00 00 00 01 01 01 01 01 01 .................
    | |   | | |     00000066: 01 01 01 01 01 01 01 01 00 00 00 00 00 00 00 20 00 ............... .
    | |   | | |     00000077: 00 00 00 00 00 FF 1F 00 00 00 00 00 00 FF 1F 00 00 .................
    | |   | | |     00000088: 00 00 00 00 FF 1F 00 00 00 00 00 00 00 0C 00 00 00 .................
    | |   | | |     00000099: 00 00 00 FF 1F 00 00 00 00 00 00 FF 1F 00 00 00 00 .................
    | |   | | |     000000AA: 00 00 FF 1F 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000BB: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000CC: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000DD: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | | |     000000EE: 00 00                                              ..
    | |   | | |   "IOAccelIndex" = 2
    | |   | | |   "IOFBTransform" = 0
    | |   | | |   "IOFBDependentIndex" = 2
    | |   | | |   "IOFBI2CInterfaceInfo" = ({"IOI2CInterfaceID"=0,"IOI2CTransactionTypes"=19})
    | |   | | |   "IODisplayParameters" = "IOFramebufferParameterHandler is not serializable"
    | |   | | |   "port-number" = 6
    | |   | | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   | | |   "IOFBScalerInfo" = 
    | |   | | |     00000000: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 3E ................>
    | |   | | |     00000011: 00 00 00 FF 1F 00 00 FF 1F 00 00 00 00 00 00 00 00 .................
    | |   | | |     00000022: 00 00 00 00 00 00 00 00 00 00 00 00 00 00          ..............
    | |   | | |   "IOFBWaitCursorPeriod" = 33333333
    | |   | | |   "IOFBProbeOptions" = 1025
    | |   | | |   "IOAccelTypes" = "IOService:/AppleACPIPlatformExpert/PCI0@0/AppleACPIPCI/IGPU@2/I$
    | |   | | | }
    | |   | | | 
    | |   | | +-o AppleMCCSControlModule  <class AppleMCCSControlModule, id 0x10000037a, registered$
    | |   | | | | {
    | |   | | | |   "IOProbeScore" = 0
    | |   | | | |   "CFBundleIdentifier" = "com.apple.driver.AppleMCCSControl"
    | |   | | | |   "IOMatchCategory" = "AppleMCCSControlFamily"
    | |   | | | |   "IOClass" = "AppleMCCSControlModule"
    | |   | | | |   "IOProviderClass" = "IOFramebuffer"
    | |   | | | |   "IOKitDebug" = 0
    | |   | | | |   "IOUserClientClass" = "AppleMCCSUserClient"
    | |   | | | |   "IOResourceMatch" = "IOKit"
    | |   | | | | }
    | |   | | | | 
    | |   | | | +-o AppleMCCSParameterHandler  <class AppleMCCSParameterHandler, id 0x10000037c, re$
    | |   | | |     {
    | |   | | |       "IOProbeScore" = 0
    | |   | | |       "CFBundleIdentifier" = "com.apple.driver.AppleMCCSControl"
    | |   | | |       "IOMatchCategory" = "IODisplayParameters"
    | |   | | |       "IOClass" = "AppleMCCSParameterHandler"
    | |   | | |       "IOProviderClass" = "AppleMCCSControlFamily"
    | |   | | |       "IOKitDebug" = 0
    | |   | | |       "AppleMCCSFeatures" = 1
    | |   | | |       "IOResourceMatch" = "IOKit"
    | |   | | |     }
    | |   | | |     
    | |   | | +-o AppleUpstreamUserClientDriver  <class AppleUpstreamUserClientDriver, id 0x1000003$
    | |   | | |   {
    | |   | | |     "IOProbeScore" = 0
    | |   | | |     "CFBundleIdentifier" = "com.apple.driver.AppleUpstreamUserClient"
    | |   | | |     "IOProviderClass" = "IOFramebuffer"
    | |   | | |     "IOClass" = "AppleUpstreamUserClientDriver"
    | |   | | |     "IOMatchCategory" = "AppleUpstreamUserClientDriver"
    | |   | | |     "IOUserClientClass" = "AppleUpstreamUserClient"
    | |   | | |     "IOResourceMatch" = "IOKit"
    | |   | | |   }
    | |   | | |   
    | |   | | +-o IOFramebufferI2CInterface  <class IOFramebufferI2CInterface, id 0x1000003da, regi$
    | |   | | |   {
    | |   | | |     "IOI2CTransactionTypes" = 19
    | |   | | |     "IOI2CSupportedCommFlags" = 2
    | |   | | |     "IOI2CBusType" = 1
    | |   | | |     "IOI2CInterfaceID" = 8589934592
    | |   | | |   }
    | |   | | |   
    | |   | | +-o IOFramebufferUserClient  <class IOFramebufferUserClient, id 0x1000003de, !registe$
    | |   | |     {
    | |   | |       "IOUserClientCreator" = "pid 128, WindowServer"
    | |   | |     }
    | |   | |     
    | |   | +-o IntelBacklightHandler2  <class IntelBacklightHandler2, id 0x100000353, registered, $
    | |   | |   {
    | |   | |     "IOProbeScore" = 4000
    | |   | |     "CFBundleIdentifier" = "com.rehabman.driver.IntelBacklight"
    | |   | |     "IOMatchCategory" = "IntelBacklightHandler2"
    | |   | |     "IOClass" = "IntelBacklightHandler2"
    | |   | |     "Configuration" = {"PWMMax"=0,"Options"=2,"BacklightLevelsScale"=2777,"BacklightL$
    | |   | |     "IOPCIPrimaryMatch" = "0x0d268086 0x0a268086 0x04128086 0x04168086 0x0a168086 0x0$
    | |   | |     "IOProviderClass" = "IOPCIDevice"
    | |   | |     "kFrameBufferType" = 2
    | |   | |   }
    | |   | |   
    | |   | +-o IntelAccelerator  <class IntelAccelerator, id 0x100000354, registered, matched, act$
    | |   |   | {
    | |   |   |   "IOClass" = "IntelAccelerator"
    | |   |   |   "IOVARendererID" = 17301520
    | |   |   |   "AccelCaps" = 15
    | |   |   |   "IODVDBundleName" = "AppleIntelSKLGraphicsVADriver"
    | |   |   |   "IOGLBundleName" = "AppleIntelSKLGraphicsGLDriver"
    | |   |   |   "Development" = {"SamplerDataFetchThrottle"=0,"SingleChannelIndex"=2,"PPGTT"=1,"S$
    | |   |   |   "IOProviderClass" = "IOPCIDevice"
    | |   |   |   "AGCInfo" = {"fLastSubmissionPID"=128,"fSubmissionsSinceLastCheck"=49063,"fBusyCo$
    | |   |   |   "MetalPluginName" = "AppleIntelSKLGraphicsMTLDriver"
    | |   |   |   "IOProbeScore" = 1000
    | |   |   |   "SurfaceList" = ({"surfaceType"="ctx","width"=2048,"height"=1125,"pid"=395})
    | |   |   |   "IOSourceVersion" = "0.0.0.0.0"
    | |   |   |   "PerformanceStatisticsAccum" = {"orphanedReusableVidMemoryHitRate"=0,"texturePage$
    | |   |   |   "IOAccelRevision" = 2
    | |   |   |   "IOCFPlugInTypes" = {"ACCF0000-0000-0000-0000-000a2789904e"="IOAccelerator2D.plug$
    | |   |   |   "IOAccelDisplayPipeCapabilities" = {"DisplayPipeSupported"=Yes,"TransactionsSuppo$
    | |   |   |   "IOPCIPrimaryMatch" = "0x09018086 0x09028086 0x09038086 0x09048086 0x19328086 0x1$
    | |   |   |   "IOMatchCategory" = "IOAccelerator"
    | |   |   |   "CFBundleIdentifier" = "com.apple.driver.AppleIntelSKLGraphics"
    | |   |   |   "IOGVAScaler" = "Gen9"
    | |   |   |   "IOGVABGRAEnc" = "Gen9"
    | |   |   |   "VRAM,totalMB" = 1536
    | |   |   |   "PerformanceStatistics" = {"orphanedReusableVidMemoryHitRate"=0,"texturePageOutBy$
    | |   |   |   "InternalStatistics" = {}
    | |   |   |   "InternalStatisticsAccm" = {}
    | |   |   |   "IOGVACodec" = "Gen9"
    | |   |   |   "IOPCIClassMatch" = "0x03000000&0xff000000"
    | |   |   | }
    | |   |   | 
    | |   |   +-o IGAccel2DContext  <class IGAccel2DContext, id 0x1000003e6, !registered, !matched,$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccel2DContext  <class IGAccel2DContext, id 0x1000003e7, !registered, !matched,$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccel2DContext  <class IGAccel2DContext, id 0x1000003e8, !registered, !matched,$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSurface  <class IGAccelSurface, id 0x1000003eb, !registered, !matched, act$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x1000003ec, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x1000003ed, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSurface  <class IGAccelSurface, id 0x1000003ef, !registered, !matched, act$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSurface  <class IGAccelSurface, id 0x1000003f0, !registered, !matched, act$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSurface  <class IGAccelSurface, id 0x1000003f1, !registered, !matched, act$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSurface  <class IGAccelSurface, id 0x1000003f2, !registered, !matched, act$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x1000003f6, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x1000003f7, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelGLContext  <class IGAccelGLContext, id 0x1000003f8, !registered, !matched,$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x1000003fe, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 185, VDCAssistant"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IOAccelDisplayPipeUserClient2  <class IOAccelDisplayPipeUserClient2, id 0x1000004$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSurface  <class IGAccelSurface, id 0x10000041c, !registered, !matched, act$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSurface  <class IGAccelSurface, id 0x10000041d, !registered, !matched, act$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x100000438, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 264, Spotlight"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x100000439, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 264, Spotlight"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x10000043a, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 264, Spotlight"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelCommandQueue  <class IGAccelCommandQueue, id 0x10000043b, !registered, !ma$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 264, Spotlight"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x10000043f, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 254, SystemUIServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x100000440, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 254, SystemUIServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x100000441, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 254, SystemUIServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelCommandQueue  <class IGAccelCommandQueue, id 0x100000442, !registered, !ma$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 254, SystemUIServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x10000044b, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 255, Finder"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x10000044c, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 255, Finder"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x10000044d, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 255, Finder"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelCommandQueue  <class IGAccelCommandQueue, id 0x10000044e, !registered, !ma$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 255, Finder"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSurface  <class IGAccelSurface, id 0x10000044f, !registered, !matched, act$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x100000458, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 315, NotificationCent"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x100000459, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 315, NotificationCent"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x10000045a, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 315, NotificationCent"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelCommandQueue  <class IGAccelCommandQueue, id 0x10000045b, !registered, !ma$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 315, NotificationCent"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x100000477, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 394, OSDUIHelper"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x100000478, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 394, OSDUIHelper"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x100000479, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 394, OSDUIHelper"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelCommandQueue  <class IGAccelCommandQueue, id 0x10000047a, !registered, !ma$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 394, OSDUIHelper"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x10000047f, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 395, waterfox"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x100000480, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 395, waterfox"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x100000481, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 395, waterfox"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelCommandQueue  <class IGAccelCommandQueue, id 0x100000482, !registered, !ma$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 395, waterfox"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x100000483, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 395, waterfox"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelGLContext  <class IGAccelGLContext, id 0x100000484, !registered, !matched,$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 395, waterfox"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x100000485, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 395, waterfox"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelGLContext  <class IGAccelGLContext, id 0x100000486, !registered, !matched,$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 395, waterfox"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSurface  <class IGAccelSurface, id 0x100000487, !registered, !matched, act$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x100000489, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 395, waterfox"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelGLContext  <class IGAccelGLContext, id 0x10000048a, !registered, !matched,$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 395, waterfox"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x100000490, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 421, Terminal"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x100000491, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 421, Terminal"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x100000492, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 421, Terminal"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelCommandQueue  <class IGAccelCommandQueue, id 0x100000493, !registered, !ma$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 421, Terminal"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x1000004a0, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 444, TextEdit"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelDevice  <class IGAccelDevice, id 0x1000004a1, !registered, !matched, activ$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 444, TextEdit"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelSharedUserClient  <class IGAccelSharedUserClient, id 0x1000004a2, !registe$
    | |   |   |   {
    | |   |   |     "IOUserClientCreator" = "pid 444, TextEdit"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o IGAccelCommandQueue  <class IGAccelCommandQueue, id 0x1000004a3, !registered, !ma$
    | |   |       {
    | |   |         "IOUserClientCreator" = "pid 444, TextEdit"
    | |   |       }
    | |   |       
    | |   +-o B0D4@4  <class IOPCIDevice, id 0x1000001ec, registered, matched, active, busy 0 (0 ms$
    | |   |   {
    | |   |     "assigned-addresses" = 
    | |   |       00: phys.hi: 82002010 phys.mid: 0000007f phys.lo: 91020000
    | |   |           size.hi: 00000000 size.lo: 00008000
    | |   |           bus: 0 dev: 4 func: 0 reg: 16
    | |   |           type: Mem flags: abs
    | |   |     "IOInterruptSpecifiers" = (<1000000007000000>,<0000000000000100>)
    | |   |     "IODeviceMemory" = (({"address"=547893673984,"length"=32768}))
    | |   |     "class-code" = <00801100>
    | |   |     "IOPowerManagement" = {"CapabilityFlags"=258,"CurrentPowerState"=2,"ChildProxyPower$
    | |   |     "subsystem-vendor-id" = <28100000>
    | |   |     "built-in" = <00>
    | |   |     "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   |     "IOInterruptControllers" = ("io-apic-0","IOPCIMessagedInterruptController")
    | |   |     "name" = <"pci8086,1903">
    | |   |     "vendor-id" = <86800000>
    | |   |     "device-id" = <03190000>
    | |   |     "IOPCIResourced" = Yes
    | |   |     "compatible" = <"pci1028,75b","pci8086,1903","pciclass,118000","B0D4">
    | |   |     "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/B0D4@40000"
    | |   |     "subsystem-id" = <5b070000>
    | |   |     "revision-id" = <02000000>
    | |   |     "pcidebug" = "0:4:0"
    | |   |     "IOName" = "pci8086,1903"
    | |   |     "reg" = 
    | |   |       00000000: 00 20 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 . ...............
    | |   |       00000011: 00 00 00 10 20 00 02 00 00 00 00 00 00 00 00 00 00 .... ............
    | |   |       00000022: 00 00 00 80 00 00                                  ......
    | |   |   }
    | |   |   
    | |   +-o XHC@14  <class IOPCIDevice, id 0x100000233, registered, matched, active, busy 0 (5912$
    | |   | | {
    | |   | |   "assigned-addresses" = 
    | |   | |     00: phys.hi: 8200a010 phys.mid: 0000007f phys.lo: 91010000
    | |   | |         size.hi: 00000000 size.lo: 00010000
    | |   | |         bus: 0 dev: 20 func: 0 reg: 16
    | |   | |         type: Mem flags: abs
    | |   | |   "IOInterruptSpecifiers" = (<1000000007000000>,<0200000000000100>)
    | |   | |   "AAPL,current-extra-in-sleep" = 1600
    | |   | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IORepor$
    | |   | |   "class-code" = <30030c00>
    | |   | |   "IODeviceMemory" = (({"address"=547893608448,"length"=65536}))
    | |   | |   "IOReportLegendPublic" = Yes
    | |   | |   "built-in" = <00>
    | |   | |   "subsystem-vendor-id" = <86800000>
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | |   "AAPL,current-extra" = 2200
    | |   | |   "IOPCIMSIMode" = Yes
    | |   | |   "AAPL,device-internal" = 2
    | |   | |   "IOInterruptControllers" = ("io-apic-0","IOPCIMessagedInterruptController")
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "name" = <"pci8086,9d2f">
    | |   | |   "device-id" = <2f9d0000>
    | |   | |   "acpi-pmcap-offset" = 112
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "AAPL,current-available" = 2100
    | |   | |   "AAPL,max-port-current-in-sleep" = 2100
    | |   | |   "compatible" = <"pci1028,75b","pci8086,9d2f","pciclass,0c0330","XHC">
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/XHC@140000"
    | |   | |   "AAPL,current-in-sleep" = <e803>
    | |   | |   "subsystem-id" = <"pr">
    | |   | |   "revision-id" = <"!">
    | |   | |   "pcidebug" = "0:20:0"
    | |   | |   "device_type" = <"XHCI">
    | |   | |   "AAPL,clock-id" = <00>
    | |   | |   "reg" = 
    | |   | |     00000000: 00 A0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00 10 A0 00 02 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000022: 00 00 00 00 01 00                                  ......
    | |   | |   "IOName" = "pci8086,9d2f"
    | |   | | }
    | |   | | 
    | |   | +-o XHC@14000000  <class AppleUSBXHCISPTLP, id 0x100000286, registered, matched, active$
    | |   |   | {
    | |   |   |   "IOClass" = "AppleUSBXHCISPTLP"
    | |   |   |   "CFBundleIdentifier" = "com.apple.driver.usb.AppleUSBXHCIPCI"
    | |   |   |   "IOProviderClass" = "IOPCIDevice"
    | |   |   |   "kUSBSleepSupported" = Yes
    | |   |   |   "IOPowerManagement" = {"ChildrenPowerState"=3,"DevicePowerState"=2,"CurrentPowerS$
    | |   |   |   "IOPCITunnelCompatible" = Yes
    | |   |   |   "Revision" = <0003>
    | |   |   |   "IOProbeScore" = 1000
    | |   |   |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |   "IOPCIPauseCompatible" = Yes
    | |   |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |   "locationID" = 335544320
    | |   |   |   "controller-statistics" = {"kControllerStatIOCount"=458,"kControllerStatPowerStat$
    | |   |   |   "IOPCIPrimaryMatch" = "0x9d2f8086"
    | |   |   |   "device-properties" = {"built-in"=<00>,"subsystem-vendor-id"=<86800000>,"AAPL,dev$
    | |   |   |   "64bit" = Yes
    | |   |   |   "name" = <"XHC">
    | |   |   | }
    | |   |   | 
    | |   |   +-o HS01@14100000  <class AppleUSB20XHCIPort, id 0x1000002c5, registered, matched, ac$
    | |   |   |   {
    | |   |   |     "port" = <01000000>
    | |   |   |     "port-status" = 2
    | |   |   |     "port-statistics" = {"kPortStatEOF2ViolationCurrentConnectCount"=0,"kPortStatEO$
    | |   |   |     "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |     "device-properties" = {"acpi-device"="IOACPIPlatformDevice is not serializable"$
    | |   |   |     "UsbConnector" = 255
    | |   |   |     "kUSBHostPortPropertyOffset" = 0
    | |   |   |     "IOPowerManagement" = {"DevicePowerState"=1,"CurrentPowerState"=1,"CapabilityFl$
    | |   |   |     "locationID" = 336592896
    | |   |   |     "name" = "HS01"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o HSP2@14200000  <class AppleUSB20XHCIPort, id 0x1000002c6, registered, matched, ac$
    | |   |   |   {
    | |   |   |     "port" = <02000000>
    | |   |   |     "port-status" = 2
    | |   |   |     "port-statistics" = {"kPortStatEOF2ViolationCurrentConnectCount"=0,"kPortStatEO$
    | |   |   |     "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |     "device-properties" = {"acpi-device"="IOACPIPlatformDevice is not serializable"$
    | |   |   |     "UsbConnector" = 255
    | |   |   |     "kUSBHostPortPropertyOffset" = 0
    | |   |   |     "IOPowerManagement" = {"DevicePowerState"=1,"CurrentPowerState"=1,"CapabilityFl$
    | |   |   |     "locationID" = 337641472
    | |   |   |     "name" = "HSP2"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o HSP3@14300000  <class AppleUSB20XHCIPort, id 0x1000002c7, registered, matched, ac$
    | |   |   | | {
    | |   |   | |   "port" = <03000000>
    | |   |   | |   "port-status" = 12546
    | |   |   | |   "port-statistics" = {"kPortStatEOF2ViolationCurrentConnectCount"=0,"kPortStatEO$
    | |   |   | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   | |   "device-properties" = {"acpi-device"="IOACPIPlatformDevice is not serializable"$
    | |   |   | |   "UsbConnector" = 255
    | |   |   | |   "kUSBHostPortPropertyOffset" = 0
    | |   |   | |   "IOPowerManagement" = {"ChildrenPowerState"=1,"DevicePowerState"=1,"CurrentPowe$
    | |   |   | |   "locationID" = 338690048
    | |   |   | |   "name" = "HSP3"
    | |   |   | | }
    | |   |   | | 
    | |   |   | +-o BCM920703 Bluetooth 4.1@14300000  <class IOUSBHostDevice, id 0x1000002f6, regis$
    | |   |   |   | {
    | |   |   |   |   "sessionID" = 1948333132
    | |   |   |   |   "USBSpeed" = 1
    | |   |   |   |   "IOServiceLegacyMatchingRegistryID" = 4294968059
    | |   |   |   |   "idProduct" = 25616
    | |   |   |   |   "IOReportLegendPublic" = Yes
    | |   |   |   |   "IOPowerManagement" = {"ChildrenPowerState"=1,"DevicePowerState"=1,"CurrentPo$
    | |   |   |   |   "bcdDevice" = 274
    | |   |   |   |   "bDeviceClass" = 255
    | |   |   |   |   "USB Product Name" = "Dell Wireless 1830 Bluetooth 4.1 LE"
    | |   |   |   |   "AppleUSBAlternateServiceRegistryID" = 4294968059
    | |   |   |   |   "RM,FirmwareLoaded" = Yes
    | |   |   |   |   "locationID" = 338690048
    | |   |   |   |   "kUSBSerialNumberString" = "441CA8E26EA0"
    | |   |   |   |   "bDeviceSubClass" = 1
    | |   |   |   |   "kUSBCurrentConfiguration" = 1
    | |   |   |   |   "IOCFPlugInTypes" = {"9dc7b780-9ec0-11d4-a54f-000a27052861"="IOUSBFamily.kext$
    | |   |   |   |   "bDeviceProtocol" = 1
    | |   |   |   |   "USBPortType" = 2
    | |   |   |   |   "USB Vendor Name" = "Broadcom Corp"
    | |   |   |   |   "idVendor" = 2652
    | |   |   |   |   "USB Serial Number" = "441CA8E26EA0"
    | |   |   |   |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |   |   "IOReportLegend" = ({"IOReportGroupName"="Power","IOReportChannels"=((5795982$
    | |   |   |   |   "kUSBVendorString" = "Broadcom Corp"
    | |   |   |   |   "IOClassNameOverride" = "IOUSBDevice"
    | |   |   |   | }
    | |   |   |   | 
    | |   |   |   +-o AppleUSBHostLegacyClient  <class AppleUSBHostLegacyClient, id 0x1000002fc, !r$
    | |   |   |   |   {
    | |   |   |   |     "IOPowerManagement" = {"DevicePowerState"=0,"CurrentPowerState"=1,"Capabili$
    | |   |   |   |   }
    | |   |   |   |   
    | |   |   |   +-o IOUSBHostInterface@0  <class IOUSBHostInterface, id 0x1000003c0, registered, $
    | |   |   |   |   {
    | |   |   |   |     "USBPortType" = 2
    | |   |   |   |     "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.ke$
    | |   |   |   |     "bcdDevice" = 274
    | |   |   |   |     "USBSpeed" = 1
    | |   |   |   |     "idProduct" = 25616
    | |   |   |   |     "IOReportLegend" = ({"IOReportGroupName"="Power","IOReportChannels"=((52884$
    | |   |   |   |     "bConfigurationValue" = 1
    | |   |   |   |     "bInterfaceSubClass" = 1
    | |   |   |   |     "locationID" = 338690048
    | |   |   |   |     "IOReportLegendPublic" = Yes
    | |   |   |   |     "IOServiceLegacyMatchingRegistryID" = 4294968260
    | |   |   |   |     "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |   |     "IOClassNameOverride" = "IOUSBInterface"
    | |   |   |   |     "AppleUSBAlternateServiceRegistryID" = 4294968260
    | |   |   |   |     "idVendor" = 2652
    | |   |   |   |     "bInterfaceProtocol" = 1
    | |   |   |   |     "bAlternateSetting" = 0
    | |   |   |   |     "bInterfaceNumber" = 0
    | |   |   |   |     "bInterfaceClass" = 255
    | |   |   |   |   }
    | |   |   |   |   
    | |   |   |   +-o IOUSBHostInterface@1  <class IOUSBHostInterface, id 0x1000003c1, registered, $
    | |   |   |   |   {
    | |   |   |   |     "USBPortType" = 2
    | |   |   |   |     "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.ke$
    | |   |   |   |     "bcdDevice" = 274
    | |   |   |   |     "USBSpeed" = 1
    | |   |   |   |     "idProduct" = 25616
    | |   |   |   |     "IOReportLegend" = ({"IOReportGroupName"="Power","IOReportChannels"=((52884$
    | |   |   |   |     "bConfigurationValue" = 1
    | |   |   |   |     "bInterfaceSubClass" = 1
    | |   |   |   |     "locationID" = 338690048
    | |   |   |   |     "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |   |     "IOServiceLegacyMatchingRegistryID" = 4294968261
    | |   |   |   |     "IOReportLegendPublic" = Yes
    | |   |   |   |     "IOClassNameOverride" = "IOUSBInterface"
    | |   |   |   |     "AppleUSBAlternateServiceRegistryID" = 4294968261
    | |   |   |   |     "idVendor" = 2652
    | |   |   |   |     "bInterfaceProtocol" = 1
    | |   |   |   |     "bAlternateSetting" = 0
    | |   |   |   |     "bInterfaceNumber" = 1
    | |   |   |   |     "bInterfaceClass" = 255
    | |   |   |   |   }
    | |   |   |   |   
    | |   |   |   +-o IOUSBHostInterface@2  <class IOUSBHostInterface, id 0x1000003c2, registered, $
    | |   |   |   |   {
    | |   |   |   |     "USBPortType" = 2
    | |   |   |   |     "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.ke$
    | |   |   |   |     "bcdDevice" = 274
    | |   |   |   |     "USBSpeed" = 1
    | |   |   |   |     "idProduct" = 25616
    | |   |   |   |     "bConfigurationValue" = 1
    | |   |   |   |     "bInterfaceSubClass" = 255
    | |   |   |   |     "locationID" = 338690048
    | |   |   |   |     "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |   |     "IOServiceLegacyMatchingRegistryID" = 4294968262
    | |   |   |   |     "IOClassNameOverride" = "IOUSBInterface"
    | |   |   |   |     "AppleUSBAlternateServiceRegistryID" = 4294968262
    | |   |   |   |     "idVendor" = 2652
    | |   |   |   |     "bInterfaceProtocol" = 255
    | |   |   |   |     "bAlternateSetting" = 0
    | |   |   |   |     "bInterfaceNumber" = 2
    | |   |   |   |     "bInterfaceClass" = 255
    | |   |   |   |   }
    | |   |   |   |   
    | |   |   |   +-o IOUSBHostInterface@3  <class IOUSBHostInterface, id 0x1000003c3, registered, $
    | |   |   |   |   {
    | |   |   |   |     "USBPortType" = 2
    | |   |   |   |     "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.ke$
    | |   |   |   |     "bcdDevice" = 274
    | |   |   |   |     "USBSpeed" = 1
    | |   |   |   |     "idProduct" = 25616
    | |   |   |   |     "bConfigurationValue" = 1
    | |   |   |   |     "bInterfaceSubClass" = 1
    | |   |   |   |     "locationID" = 338690048
    | |   |   |   |     "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |   |     "IOServiceLegacyMatchingRegistryID" = 4294968263
    | |   |   |   |     "IOClassNameOverride" = "IOUSBInterface"
    | |   |   |   |     "AppleUSBAlternateServiceRegistryID" = 4294968263
    | |   |   |   |     "idVendor" = 2652
    | |   |   |   |     "bInterfaceProtocol" = 1
    | |   |   |   |     "bAlternateSetting" = 0
    | |   |   |   |     "bInterfaceNumber" = 3
    | |   |   |   |     "bInterfaceClass" = 254
    | |   |   |   |   }
    | |   |   |   |   
    | |   |   |   +-o BroadcomBluetoothHostControllerUSBTransport  <class BroadcomBluetoothHostCont$
    | |   |   |       {
    | |   |   |         "IOClass" = "BroadcomBluetoothHostControllerUSBTransport"
    | |   |   |         "CFBundleIdentifier" = "com.apple.iokit.BroadcomBluetoothHostControllerUSBT$
    | |   |   |         "IOProviderClass" = "IOUSBHostDevice"
    | |   |   |         "ActiveBluetoothControllerVendor" = "Broadcom"
    | |   |   |         "IOPowerManagement" = {"CapabilityFlags"=65536,"CurrentPowerState"=1,"MaxPo$
    | |   |   |         "idProduct" = 25616
    | |   |   |         "IOProbeScore" = 90000
    | |   |   |         "LMPLoggingEnabled" = No
    | |   |   |         "SupportPowerOff" = Yes
    | |   |   |         "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |         "LocationID" = 338690048
    | |   |   |         "Remote-Wake" = Yes
    | |   |   |         "LMPLoggingAvailable" = No
    | |   |   |         "SupportNewIdlePolicy" = No
    | |   |   |         "idVendor" = 2652
    | |   |   |         "Built-In" = Yes
    | |   |   |         "InterfaceMatched" = No
    | |   |   |       }
    | |   |   |       
    | |   |   +-o HS04@14400000  <class AppleUSB20XHCIPort, id 0x1000002c8, registered, matched, ac$
    | |   |   | | {
    | |   |   | |   "port" = <04000000>
    | |   |   | |   "port-status" = 4354
    | |   |   | |   "port-statistics" = {"kPortStatEOF2ViolationCurrentConnectCount"=0,"kPortStatEO$
    | |   |   | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   | |   "device-properties" = {"acpi-device"="IOACPIPlatformDevice is not serializable"$
    | |   |   | |   "UsbConnector" = 255
    | |   |   | |   "kUSBHostPortPropertyOffset" = 0
    | |   |   | |   "IOPowerManagement" = {"ChildrenPowerState"=3,"DevicePowerState"=1,"CurrentPowe$
    | |   |   | |   "locationID" = 339738624
    | |   |   | |   "name" = "HS04"
    | |   |   | | }
    | |   |   | | 
    | |   |   | +-o Touchscreen@14400000  <class IOUSBHostDevice, id 0x10000030b, registered, match$
    | |   |   |   | {
    | |   |   |   |   "sessionID" = 2092234591
    | |   |   |   |   "USBSpeed" = 1
    | |   |   |   |   "IOServiceLegacyMatchingRegistryID" = 4294968077
    | |   |   |   |   "idProduct" = 8400
    | |   |   |   |   "IOReportLegendPublic" = Yes
    | |   |   |   |   "IOPowerManagement" = {"PowerOverrideOn"=Yes,"CapabilityFlags"=32768,"MaxPowe$
    | |   |   |   |   "bcdDevice" = 4370
    | |   |   |   |   "bDeviceClass" = 0
    | |   |   |   |   "USB Product Name" = "Touchscreen"
    | |   |   |   |   "AppleUSBAlternateServiceRegistryID" = 4294968077
    | |   |   |   |   "locationID" = 339738624
    | |   |   |   |   "bDeviceSubClass" = 0
    | |   |   |   |   "kUSBCurrentConfiguration" = 1
    | |   |   |   |   "IOCFPlugInTypes" = {"9dc7b780-9ec0-11d4-a54f-000a27052861"="IOUSBFamily.kext$
    | |   |   |   |   "bDeviceProtocol" = 0
    | |   |   |   |   "USBPortType" = 2
    | |   |   |   |   "USB Vendor Name" = "ELAN"
    | |   |   |   |   "idVendor" = 1267
    | |   |   |   |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |   |   "IOReportLegend" = ({"IOReportGroupName"="Power","IOReportChannels"=((5795982$
    | |   |   |   |   "kUSBVendorString" = "ELAN"
    | |   |   |   |   "IOClassNameOverride" = "IOUSBDevice"
    | |   |   |   | }
    | |   |   |   | 
    | |   |   |   +-o AppleUSBHostLegacyClient  <class AppleUSBHostLegacyClient, id 0x10000030e, !r$
    | |   |   |   |   {
    | |   |   |   |     "IOPowerManagement" = {"DevicePowerState"=0,"CurrentPowerState"=1,"Capabili$
    | |   |   |   |   }
    | |   |   |   |   
    | |   |   |   +-o AppleUSBHostCompositeDevice  <class AppleUSBHostCompositeDevice, id 0x1000003$
    | |   |   |   |   {
    | |   |   |   |     "IOProbeScore" = 50000
    | |   |   |   |     "CFBundleIdentifier" = "com.apple.driver.usb.AppleUSBHostCompositeDevice"
    | |   |   |   |     "IOProviderClass" = "IOUSBHostDevice"
    | |   |   |   |     "IOClass" = "AppleUSBHostCompositeDevice"
    | |   |   |   |     "bDeviceSubClass" = 0
    | |   |   |   |     "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |   |     "kUSBPreferredConfiguration" = 1
    | |   |   |   |     "bDeviceClass" = 0
    | |   |   |   |   }
    | |   |   |   |   
    | |   |   |   +-o IOUSBHostInterface@0  <class IOUSBHostInterface, id 0x100000313, registered, $
    | |   |   |     | {
    | |   |   |     |   "USBPortType" = 2
    | |   |   |     |   "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.ke$
    | |   |   |     |   "bcdDevice" = 4370
    | |   |   |     |   "USBSpeed" = 1
    | |   |   |     |   "idProduct" = 8400
    | |   |   |     |   "IOReportLegend" = ({"IOReportGroupName"="Power","IOReportChannels"=((52884$
    | |   |   |     |   "bConfigurationValue" = 1
    | |   |   |     |   "bInterfaceSubClass" = 0
    | |   |   |     |   "locationID" = 339738624
    | |   |   |     |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |     |   "IOServiceLegacyMatchingRegistryID" = 4294968084
    | |   |   |     |   "IOReportLegendPublic" = Yes
    | |   |   |     |   "IOClassNameOverride" = "IOUSBInterface"
    | |   |   |     |   "AppleUSBAlternateServiceRegistryID" = 4294968084
    | |   |   |     |   "idVendor" = 1267
    | |   |   |     |   "bInterfaceProtocol" = 0
    | |   |   |     |   "bAlternateSetting" = 0
    | |   |   |     |   "bInterfaceNumber" = 0
    | |   |   |     |   "bInterfaceClass" = 3
    | |   |   |     | }
    | |   |   |     | 
    | |   |   |     +-o IOUSBHostHIDDevice@14400000,0  <class IOUSBHostHIDDevice, id 0x10000033a, r$
    | |   |   |       | {
    | |   |   |       |   "IOClass" = "IOUSBHostHIDDevice"
    | |   |   |       |   "Transport" = "USB"
    | |   |   |       |   "BootProtocol" = 0
    | |   |   |       |   "IOPersonalityPublisher" = "com.apple.driver.usb.IOUSBHostHIDDeviceSafeBo$
    | |   |   |       |   "HIDDefaultBehavior" = ""
    | |   |   |       |   "MaxInputReportSize" = 116
    | |   |   |       |   "IOProviderClass" = "IOUSBHostInterface"
    | |   |   |       |   "Manufacturer" = "ELAN"
    | |   |   |       |   "Product" = "Touchscreen"
    | |   |   |       |   "DeviceUsagePairs" = ({"DeviceUsagePage"=13,"DeviceUsage"=4},{"DeviceUsag$
    | |   |   |       |   "IOProbeScore" = 50000
    | |   |   |       |   "MaxOutputReportSize" = 32
    | |   |   |       |   "ReportDescriptor" = 
    | |   |   |       |     00000000: 05 0D 09 04 A1 01 85 01 09 22 A1 02 09 42 15 ........."...B.
    | |   |   |       |     0000000F: 00 25 01 75 01 95 01 81 02 75 01 81 03 75 06 .%.u.....u...u.
    | |   |   |       |     0000001E: 09 51 25 3F 81 02 26 FF 00 75 08 09 48 81 02 .Q%?..&..u..H..
    | |   |   |       |     0000002D: 09 49 81 02 95 01 05 01 A4 26 20 0D 75 10 55 .I.......& .u.U
    | |   |   |       |     0000003C: 0F 65 11 09 30 35 00 46 26 01 95 02 81 02 26 .e..05.F&.....&
    | |   |   |       |     0000004B: 50 07 46 A6 00 09 31 81 02 B4 C0 05 0D 09 22 P.F...1......."
    | |   |   |       |     0000005A: A1 02 05 0D 09 42 15 00 25 01 75 01 95 01 81 .....B..%.u....
    | |   |   |       |     00000069: 02 75 01 81 03 75 06 09 51 25 3F 81 02 26 FF .u...u..Q%?..&.
    | |   |   |       |     00000078: 00 75 08 09 48 81 02 09 49 81 02 95 01 05 01 .u..H...I......
    | |   |   |       |     00000087: A4 26 20 0D 75 10 55 0F 65 11 09 30 35 00 46 .& .u.U.e..05.F
    | |   |   |       |     00000096: 26 01 95 02 81 02 26 50 07 46 A6 00 09 31 81 &.....&P.F...1.
    | |   |   |       |     000000A5: 02 B4 C0 05 0D 09 22 A1 02 05 0D 09 42 15 00 ......".....B..
    | |   |   |       |     000000B4: 25 01 75 01 95 01 81 02 75 01 81 03 75 06 09 %.u.....u...u..
    | |   |   |       |     000000C3: 51 25 3F 81 02 26 FF 00 75 08 09 48 81 02 09 Q%?..&..u..H...
    | |   |   |       |     000000D2: 49 81 02 95 01 05 01 A4 26 20 0D 75 10 55 0F I.......& .u.U.
    | |   |   |       |     000000E1: 65 11 09 30 35 00 46 26 01 95 02 81 02 26 50 e..05.F&.....&P
    | |   |   |       |     000000F0: 07 46 A6 00 09 31 81 02 B4 C0 05 0D 09 22 A1 .F...1.......".
    | |   |   |       |     000000FF: 02 05 0D 09 42 15 00 25 01 75 01 95 01 81 02 ....B..%.u.....
    | |   |   |       |     0000010E: 75 01 81 03 75 06 09 51 25 3F 81 02 26 FF 00 u...u..Q%?..&..
    | |   |   |       |     0000011D: 75 08 09 48 81 02 09 49 81 02 95 01 05 01 A4 u..H...I.......
    | |   |   |       |     0000012C: 26 20 0D 75 10 55 0F 65 11 09 30 35 00 46 26 & .u.U.e..05.F&
    | |   |   |       |     0000013B: 01 95 02 81 02 26 50 07 46 A6 00 09 31 81 02 .....&P.F...1..
    | |   |   |       |     0000014A: B4 C0 05 0D 09 22 A1 02 05 0D 09 42 15 00 25 .....".....B..%
    | |   |   |       |     00000159: 01 75 01 95 01 81 02 75 01 81 03 75 06 09 51 .u.....u...u..Q
    | |   |   |       |     00000168: 25 3F 81 02 26 FF 00 75 08 09 48 81 02 09 49 %?..&..u..H...I
    | |   |   |       |     00000177: 81 02 95 01 05 01 A4 26 20 0D 75 10 55 0F 65 .......& .u.U.e
    | |   |   |       |     00000186: 11 09 30 35 00 46 26 01 95 02 81 02 26 50 07 ..05.F&.....&P.
    | |   |   |       |     00000195: 46 A6 00 09 31 81 02 B4 C0 05 0D 09 22 A1 02 F...1......."..
    | |   |   |       |     000001A4: 05 0D 09 42 15 00 25 01 75 01 95 01 81 02 75 ...B..%.u.....u
    | |   |   |       |     000001B3: 01 81 03 75 06 09 51 25 3F 81 02 26 FF 00 75 ...u..Q%?..&..u
    | |   |   |       |     000001C2: 08 09 48 81 02 09 49 81 02 95 01 05 01 A4 26 ..H...I.......&
    | |   |   |       |     000001D1: 20 0D 75 10 55 0F 65 11 09 30 35 00 46 26 01  .u.U.e..05.F&.
    | |   |   |       |     000001E0: 95 02 81 02 26 50 07 46 A6 00 09 31 81 02 B4 ....&P.F...1...
    | |   |   |       |     000001EF: C0 05 0D 09 22 A1 02 05 0D 09 42 15 00 25 01 ....".....B..%.
    | |   |   |       |     000001FE: 75 01 95 01 81 02 75 01 81 03 75 06 09 51 25 u.....u...u..Q%
    | |   |   |       |     0000020D: 3F 81 02 26 FF 00 75 08 09 48 81 02 09 49 81 ?..&..u..H...I.
    | |   |   |       |     0000021C: 02 95 01 05 01 A4 26 20 0D 75 10 55 0F 65 11 ......& .u.U.e.
    | |   |   |       |     0000022B: 09 30 35 00 46 26 01 95 02 81 02 26 50 07 46 .05.F&.....&P.F
    | |   |   |       |     0000023A: A6 00 09 31 81 02 B4 C0 05 0D 09 22 A1 02 05 ...1......."...
    | |   |   |       |     00000249: 0D 09 42 15 00 25 01 75 01 95 01 81 02 75 01 ..B..%.u.....u.
    | |   |   |       |     00000258: 81 03 75 06 09 51 25 3F 81 02 26 FF 00 75 08 ..u..Q%?..&..u.
    | |   |   |       |     00000267: 09 48 81 02 09 49 81 02 95 01 05 01 A4 26 20 .H...I.......& 
    | |   |   |       |     00000276: 0D 75 10 55 0F 65 11 09 30 35 00 46 26 01 95 .u.U.e..05.F&..
    | |   |   |       |     00000285: 02 81 02 26 50 07 46 A6 00 09 31 81 02 B4 C0 ...&P.F...1....
    | |   |   |       |     00000294: 05 0D 09 22 A1 02 05 0D 09 42 15 00 25 01 75 ...".....B..%.u
    | |   |   |       |     000002A3: 01 95 01 81 02 75 01 81 03 75 06 09 51 25 3F .....u...u..Q%?
    | |   |   |       |     000002B2: 81 02 26 FF 00 75 08 09 48 81 02 09 49 81 02 ..&..u..H...I..
    | |   |   |       |     000002C1: 95 01 05 01 A4 26 20 0D 75 10 55 0F 65 11 09 .....& .u.U.e..
    | |   |   |       |     000002D0: 30 35 00 46 26 01 95 02 81 02 26 50 07 46 A6 05.F&.....&P.F.
    | |   |   |       |     000002DF: 00 09 31 81 02 B4 C0 05 0D 09 22 A1 02 05 0D ..1......."....
    | |   |   |       |     000002EE: 09 42 15 00 25 01 75 01 95 01 81 02 75 01 81 .B..%.u.....u..
    | |   |   |       |     000002FD: 03 75 06 09 51 25 3F 81 02 26 FF 00 75 08 09 .u..Q%?..&..u..
    | |   |   |       |     0000030C: 48 81 02 09 49 81 02 95 01 05 01 A4 26 20 0D H...I.......& .
    | |   |   |       |     0000031B: 75 10 55 0F 65 11 09 30 35 00 46 26 01 95 02 u.U.e..05.F&...
    | |   |   |       |     0000032A: 81 02 26 50 07 46 A6 00 09 31 81 02 B4 C0 05 ..&P.F...1.....
    | |   |   |       |     00000339: 0D 09 56 55 00 65 00 27 FF FF FF 7F 95 01 75 ..VU.e.'......u
    | |   |   |       |     00000348: 20 81 02 09 54 25 7F 95 01 75 08 81 02 85 0A  ...T%...u.....
    | |   |   |       |     00000357: 09 55 25 0A B1 02 85 44 06 00 FF 09 C5 15 00 .U%....D.......
    | |   |   |       |     00000366: 26 FF 00 75 08 96 00 01 B1 02 C0 06 FF 01 09 &..u...........
    | |   |   |       |     00000375: 01 A1 01 85 02 15 00 26 FF 00 75 08 95 40 09 .......&..u..@.
    | |   |   |       |     00000384: 00 81 02 C0 06 00 FF 09 01 A1 01 85 03 75 08 .............u.
    | |   |   |       |     00000393: 95 1F 09 01 91 02 C0 06 01 FF 09 01 A1 01 85 ...............
    | |   |   |       |     000003A2: 04 15 00 26 FF 00 75 08 95 13 09 00 81 02 C0 ...&..u........
    | |   |   |       |   "IOUserClientClass" = "IOHIDLibUserClient"
    | |   |   |       |   "bInterfaceSubClass" = 0
    | |   |   |       |   "bInterfaceClass" = 3
    | |   |   |       |   "IOCFPlugInTypes" = {"7DDEECA8-A7B4-11DA-8A0E-0014519758EF"="IOHIDFamily.$
    | |   |   |       |   "CountryCode" = 0
    | |   |   |       |   "VendorID" = 1267
    | |   |   |       |   "VersionNumber" = 4370
    | |   |   |       |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |       |   "CFBundleIdentifier" = "com.apple.driver.usb.IOUSBHostHIDDevice"
    | |   |   |       |   "PrimaryUsage" = 4
    | |   |   |       |   "LocationID" = 339738624
    | |   |   |       |   "ProductID" = 8400
    | |   |   |       |   "Elements" = ({"ReportID"=0,"ElementCookie"=1,"CollectionType"=1,"Type"=5$
    | |   |   |       |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |       |   "PrimaryUsagePage" = 13
    | |   |   |       |   "ReportInterval" = 8000
    | |   |   |       |   "MaxFeatureReportSize" = 257
    | |   |   |       |   "InputReportElements" = ({"ReportID"=1,"ElementCookie"=492,"Size"=928,"Re$
    | |   |   |       | }
    | |   |   |       | 
    | |   |   |       +-o IOHIDInterface  <class IOHIDInterface, id 0x100000350, registered, matche$
    | |   |   |       | | {
    | |   |   |       | |   "VendorID" = 1267
    | |   |   |       | |   "CountryCode" = 0
    | |   |   |       | |   "Product" = "Touchscreen"
    | |   |   |       | |   "VersionNumber" = 4370
    | |   |   |       | |   "PrimaryUsage" = 4
    | |   |   |       | |   "LocationID" = 339738624
    | |   |   |       | |   "BootProtocol" = 0
    | |   |   |       | |   "ProductID" = 8400
    | |   |   |       | |   "DeviceUsagePairs" = ({"DeviceUsagePage"=13,"DeviceUsage"=4},{"DeviceUs$
    | |   |   |       | |   "Transport" = "USB"
    | |   |   |       | |   "ReportInterval" = 8000
    | |   |   |       | |   "HIDDefaultBehavior" = ""
    | |   |   |       | |   "PrimaryUsagePage" = 13
    | |   |   |       | |   "Manufacturer" = "ELAN"
    | |   |   |       | | }
    | |   |   |       | | 
    | |   |   |       | +-o IOHIDEventDriver  <class IOHIDEventDriver, id 0x100000356, registered, $
    | |   |   |       |   | {
    | |   |   |       |   |   "IOUserClientClass" = "IOHIDEventServiceUserClient"
    | |   |   |       |   |   "VersionNumber" = 4370
    | |   |   |       |   |   "VendorID" = 1267
    | |   |   |       |   |   "DebugState" = {"LastReportTime"=1473161355478}
    | |   |   |       |   |   "HIDPointerResolution" = 26214400
    | |   |   |       |   |   "RelativePointer" = {"Elements"=()}
    | |   |   |       |   |   "Scroll" = {"Elements"=()}
    | |   |   |       |   |   "BootProtocol" = 0
    | |   |   |       |   |   "Product" = "Touchscreen"
    | |   |   |       |   |   "Digitizer" = {"Transducers"=({"Elements"=({"UnitExponent"=0,"IsRelat$
    | |   |   |       |   |   "Transport" = "USB"
    | |   |   |       |   |   "GameControllerType" = 0
    | |   |   |       |   |   "Keyboard" = {"Elements"=()}
    | |   |   |       |   |   "Manufacturer" = "ELAN"
    | |   |   |       |   |   "LED" = {"Elements"=()}
    | |   |   |       |   |   "ProductID" = 8400
    | |   |   |       |   |   "IOPersonalityPublisher" = "com.apple.iokit.IOHIDEventDriverSafeBoot"
    | |   |   |       |   |   "DisplayIntegrated" = Yes
    | |   |   |       |   |   "DeviceUsagePairs" = ({"DeviceUsagePage"=13,"DeviceUsage"=4},{"Device$
    | |   |   |       |   |   "GameControllerPointer" = {"Elements"=(),"GameControllerCapabilities"$
    | |   |   |       |   |   "MultiAxisPointer" = {"Elements"=(),"AxisCapabilities"=0}
    | |   |   |       |   |   "ReportInterval" = 8000
    | |   |   |       |   |   "HIDPointerButtonCount" = 10
    | |   |   |       |   |   "VendorIDSource" = 0
    | |   |   |       |   |   "HIDEventServiceProperties" = {"HIDMouseKeysOptionToggles"=0,"JitterN$
    | |   |   |       |   |   "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
    | |   |   |       |   |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFam$
    | |   |   |       |   |   "IOProviderClass" = "IOHIDInterface"
    | |   |   |       |   |   "HIDAccelCurves" = ({"HIDAccelGainLinear"=65536,"HIDAccelIndex"=0,"HI$
    | |   |   |       |   |   "LocationID" = 339738624
    | |   |   |       |   |   "IOClass" = "IOHIDEventDriver"
    | |   |   |       |   |   "HIDServiceSupport" = Yes
    | |   |   |       |   |   "HIDDefaultBehavior" = ""
    | |   |   |       |   |   "CountryCode" = 0
    | |   |   |       |   |   "SupportsInk" = 1
    | |   |   |       |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |       |   |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |       |   |   "IOProbeScore" = 1150
    | |   |   |       |   | }
    | |   |   |       |   | 
    | |   |   |       |   +-o IOHIDEventServiceUserClient  <class IOHIDEventServiceUserClient, id 0$
    | |   |   |       |       {
    | |   |   |       |         "DebugState" = {"LastEventTime"=1473165089789,"LastEventType"=17}
    | |   |   |       |         "IOUserClientCreator" = "pid 98, hidd"
    | |   |   |       |       }
    | |   |   |       |       
    | |   |   |       +-o IOHIDLibUserClient  <class IOHIDLibUserClient, id 0x10000040c, !registere$
    | |   |   |       |   {
    | |   |   |       |     "IOUserClientCreator" = "pid 94, loginwindow"
    | |   |   |       |   }
    | |   |   |       |   
    | |   |   |       +-o IOHIDLibUserClient  <class IOHIDLibUserClient, id 0x100000463, !registere$
    | |   |   |           {
    | |   |   |             "IOUserClientCreator" = "pid 246, UserEventAgent"
    | |   |   |           }
    | |   |   |           
    | |   |   +-o HS05@14500000  <class AppleUSB20XHCIPort, id 0x1000002c9, registered, matched, ac$
    | |   |   | | {
    | |   |   | |   "port" = <05000000>
    | |   |   | |   "port-status" = 4866
    | |   |   | |   "port-statistics" = {"kPortStatEOF2ViolationCurrentConnectCount"=0,"kPortStatEO$
    | |   |   | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   | |   "device-properties" = {"acpi-device"="IOACPIPlatformDevice is not serializable"$
    | |   |   | |   "UsbConnector" = 255
    | |   |   | |   "kUSBHostPortPropertyOffset" = 0
    | |   |   | |   "IOPowerManagement" = {"ChildrenPowerState"=3,"DevicePowerState"=1,"CurrentPowe$
    | |   |   | |   "locationID" = 340787200
    | |   |   | |   "name" = "HS05"
    | |   |   | | }
    | |   |   | | 
    | |   |   | +-o Integrated_Webcam_HD@14500000  <class IOUSBHostDevice, id 0x1000002ff, register$
    | |   |   |   | {
    | |   |   |   |   "sessionID" = 2038724481
    | |   |   |   |   "USBSpeed" = 3
    | |   |   |   |   "IOServiceLegacyMatchingRegistryID" = 4294968065
    | |   |   |   |   "idProduct" = 22155
    | |   |   |   |   "IOReportLegendPublic" = Yes
    | |   |   |   |   "IOPowerManagement" = {"PowerOverrideOn"=Yes,"CapabilityFlags"=32768,"MaxPowe$
    | |   |   |   |   "bcdDevice" = 25368
    | |   |   |   |   "bDeviceClass" = 239
    | |   |   |   |   "USB Product Name" = "Integrated_Webcam_HD"
    | |   |   |   |   "AppleUSBAlternateServiceRegistryID" = 4294968065
    | |   |   |   |   "locationID" = 340787200
    | |   |   |   |   "kUSBSerialNumberString" = "200901010001"
    | |   |   |   |   "bDeviceSubClass" = 2
    | |   |   |   |   "kUSBCurrentConfiguration" = 1
    | |   |   |   |   "IOCFPlugInTypes" = {"9dc7b780-9ec0-11d4-a54f-000a27052861"="IOUSBFamily.kext$
    | |   |   |   |   "bDeviceProtocol" = 1
    | |   |   |   |   "USBPortType" = 2
    | |   |   |   |   "USB Vendor Name" = "CKFGH10M392030021672"
    | |   |   |   |   "idVendor" = 3034
    | |   |   |   |   "USB Serial Number" = "200901010001"
    | |   |   |   |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |   |   "IOReportLegend" = ({"IOReportGroupName"="Power","IOReportChannels"=((5795982$
    | |   |   |   |   "kUSBVendorString" = "CKFGH10M392030021672"
    | |   |   |   |   "IOClassNameOverride" = "IOUSBDevice"
    | |   |   |   | }
    | |   |   |   | 
    | |   |   |   +-o AppleUSBHostLegacyClient  <class AppleUSBHostLegacyClient, id 0x100000302, !r$
    | |   |   |   |   {
    | |   |   |   |     "kUSBHostDeviceForceSuspend" = No
    | |   |   |   |     "IOPowerManagement" = {"DevicePowerState"=0,"CurrentPowerState"=1,"Capabili$
    | |   |   |   |   }
    | |   |   |   |   
    | |   |   |   +-o AppleUSBHostCompositeDevice  <class AppleUSBHostCompositeDevice, id 0x1000003$
    | |   |   |   |   {
    | |   |   |   |     "IOProbeScore" = 60000
    | |   |   |   |     "CFBundleIdentifier" = "com.apple.driver.usb.AppleUSBHostCompositeDevice"
    | |   |   |   |     "IOProviderClass" = "IOUSBHostDevice"
    | |   |   |   |     "IOClass" = "AppleUSBHostCompositeDevice"
    | |   |   |   |     "bDeviceSubClass" = 2
    | |   |   |   |     "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |   |     "kUSBPreferredConfiguration" = 1
    | |   |   |   |     "bDeviceClass" = 239
    | |   |   |   |     "bDeviceProtocol" = 1
    | |   |   |   |   }
    | |   |   |   |   
    | |   |   |   +-o Integrated Webcam@0  <class IOUSBHostInterface, id 0x100000307, registered, m$
    | |   |   |   |   {
    | |   |   |   |     "USBPortType" = 2
    | |   |   |   |     "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.ke$
    | |   |   |   |     "bcdDevice" = 25368
    | |   |   |   |     "USBSpeed" = 3
    | |   |   |   |     "idProduct" = 22155
    | |   |   |   |     "bConfigurationValue" = 1
    | |   |   |   |     "bInterfaceSubClass" = 1
    | |   |   |   |     "locationID" = 340787200
    | |   |   |   |     "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |   |     "IOServiceLegacyMatchingRegistryID" = 4294968073
    | |   |   |   |     "IOClassNameOverride" = "IOUSBInterface"
    | |   |   |   |     "AppleUSBAlternateServiceRegistryID" = 4294968073
    | |   |   |   |     "idVendor" = 3034
    | |   |   |   |     "bInterfaceProtocol" = 0
    | |   |   |   |     "bAlternateSetting" = 0
    | |   |   |   |     "bInterfaceNumber" = 0
    | |   |   |   |     "bInterfaceClass" = 14
    | |   |   |   |   }
    | |   |   |   |   
    | |   |   |   +-o IOUSBHostInterface@1  <class IOUSBHostInterface, id 0x100000308, registered, $
    | |   |   |       {
    | |   |   |         "USBPortType" = 2
    | |   |   |         "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.ke$
    | |   |   |         "bcdDevice" = 25368
    | |   |   |         "USBSpeed" = 3
    | |   |   |         "idProduct" = 22155
    | |   |   |         "IOReportLegend" = ()
    | |   |   |         "bConfigurationValue" = 1
    | |   |   |         "bInterfaceSubClass" = 2
    | |   |   |         "locationID" = 340787200
    | |   |   |         "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |         "IOServiceLegacyMatchingRegistryID" = 4294968074
    | |   |   |         "IOReportLegendPublic" = Yes
    | |   |   |         "IOClassNameOverride" = "IOUSBInterface"
    | |   |   |         "AppleUSBAlternateServiceRegistryID" = 4294968074
    | |   |   |         "idVendor" = 3034
    | |   |   |         "bInterfaceProtocol" = 0
    | |   |   |         "bAlternateSetting" = 0
    | |   |   |         "bInterfaceNumber" = 1
    | |   |   |         "bInterfaceClass" = 14
    | |   |   |       }
    | |   |   |       
    | |   |   +-o SS01@14600000  <class AppleUSB30XHCIPort, id 0x1000002ca, registered, matched, ac$
    | |   |   |   {
    | |   |   |     "port" = <0d000000>
    | |   |   |     "port-status" = 2
    | |   |   |     "port-statistics" = {"kPortStatEOF2ViolationCurrentConnectCount"=0,"kPortStatEO$
    | |   |   |     "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   |     "device-properties" = {"acpi-device"="IOACPIPlatformDevice is not serializable"$
    | |   |   |     "UsbConnector" = 255
    | |   |   |     "kUSBHostPortPropertyOffset" = 12
    | |   |   |     "IOPowerManagement" = {"DevicePowerState"=1,"CurrentPowerState"=1,"CapabilityFl$
    | |   |   |     "locationID" = 341835776
    | |   |   |     "name" = "SS01"
    | |   |   |   }
    | |   |   |   
    | |   |   +-o SS02@14700000  <class AppleUSB30XHCIPort, id 0x1000002cb, registered, matched, ac$
    | |   |       {
    | |   |         "port" = <0e000000>
    | |   |         "port-status" = 2
    | |   |         "port-statistics" = {"kPortStatEOF2ViolationCurrentConnectCount"=0,"kPortStatEO$
    | |   |         "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |         "device-properties" = {"acpi-device"="IOACPIPlatformDevice is not serializable"$
    | |   |         "UsbConnector" = 255
    | |   |         "kUSBHostPortPropertyOffset" = 12
    | |   |         "IOPowerManagement" = {"DevicePowerState"=1,"CurrentPowerState"=1,"CapabilityFl$
    | |   |         "locationID" = 342884352
    | |   |         "name" = "SS02"
    | |   |       }
    | |   |       
    | |   +-o pci8086,9d31@14,2  <class IOPCIDevice, id 0x10000027d, registered, matched, active, b$
    | |   |   {
    | |   |     "compatible" = <"pci1028,75b","pci8086,9d31","pciclass,118000">
    | |   |     "subsystem-vendor-id" = <28100000>
    | |   |     "IOName" = "pci8086,9d31"
    | |   |     "reg" = 
    | |   |       00000000: 00 A2 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   |       00000011: 00 00 00 10 A2 00 02 00 00 00 00 00 00 00 00 00 00 .................
    | |   |       00000022: 00 00 00 10 00 00                                  ......
    | |   |     "device-id" = <319d0000>
    | |   |     "assigned-addresses" = 
    | |   |       00: phys.hi: 8200a210 phys.mid: 0000007f phys.lo: 9102f000
    | |   |           size.hi: 00000000 size.lo: 00001000
    | |   |           bus: 0 dev: 20 func: 2 reg: 16
    | |   |           type: Mem flags: abs
    | |   |     "IOPowerManagement" = {"CapabilityFlags"=258,"CurrentPowerState"=2,"ChildProxyPower$
    | |   |     "IOPCIResourced" = Yes
    | |   |     "IODeviceMemory" = (({"address"=547893735424,"length"=4096}))
    | |   |     "revision-id" = <"!">
    | |   |     "IOInterruptControllers" = ("io-apic-0","IOPCIMessagedInterruptController")
    | |   |     "vendor-id" = <86800000>
    | |   |     "pcidebug" = "0:20:2"
    | |   |     "class-code" = <00801100>
    | |   |     "IOInterruptSpecifiers" = (<1200000007000000>,<0300000000000100>)
    | |   |     "subsystem-id" = <5b070000>
    | |   |     "name" = <"pci8086,9d31">
    | |   |   }
    | |   |   
    | |   +-o I2C0@15  <class IOPCIDevice, id 0x10000025b, registered, matched, active, busy 0 (8 m$
    | |   | | {
    | |   | |   "assigned-addresses" = 
    | |   | |     00: phys.hi: 8200a810 phys.mid: 0000007f phys.lo: 9102e000
    | |   | |         size.hi: 00000000 size.lo: 00001000
    | |   | |         bus: 0 dev: 21 func: 0 reg: 16
    | |   | |         type: Mem flags: abs
    | |   | |   "IOInterruptSpecifiers" = (<1000000007000000>)
    | |   | |   "IODeviceMemory" = (({"address"=547893731328,"length"=4096}))
    | |   | |   "class-code" = <00801100>
    | |   | |   "IOReportLegendPublic" = Yes
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "subsystem-vendor-id" = <28100000>
    | |   | |   "built-in" = <00>
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | |   "IOInterruptControllers" = ("io-apic-0")
    | |   | |   "name" = <"pci8086,9d60">
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "device-id" = <609d0000>
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "compatible" = <"pci1028,75b","pci8086,9d60","pciclass,118000","I2C0">
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/I2C0@150000"
    | |   | |   "subsystem-id" = <5b070000>
    | |   | |   "revision-id" = <"!">
    | |   | |   "pcidebug" = "0:21:0"
    | |   | |   "IOName" = "pci8086,9d60"
    | |   | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IORepor$
    | |   | |   "reg" = 
    | |   | |     00000000: 00 A8 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00 10 A8 00 02 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000022: 00 00 00 10 00 00                                  ......
    | |   | | }
    | |   | | 
    | |   | +-o AppleIntelLpssI2C@-1  <class AppleIntelLpssI2C, id 0x10000028b, registered, matched$
    | |   |   | {
    | |   |   |   "IOProbeScore" = 100
    | |   |   |   "CFBundleIdentifier" = "com.apple.driver.AppleIntelLpssI2C"
    | |   |   |   "IOProviderClass" = "IOPCIDevice"
    | |   |   |   "IOClass" = "AppleIntelLpssI2C"
    | |   |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |   "IOPCIMatch" = "0x80608086&0xc278ffff"
    | |   |   |   "IOKitDebug" = 0
    | |   |   |   "registerServiceTime" = 1270941773
    | |   |   |   "IOPowerManagement" = {"CapabilityFlags"=2,"MaxPowerState"=1,"CurrentPowerState"=$
    | |   |   | }
    | |   |   | 
    | |   |   +-o AppleIntelLpssI2CController@-1  <class AppleIntelLpssI2CController, id 0x10000028$
    | |   |       {
    | |   |         "IOProbeScore" = 100
    | |   |         "CFBundleIdentifier" = "com.apple.driver.AppleIntelLpssI2CController"
    | |   |         "IOProviderClass" = "AppleIntelLpssI2C"
    | |   |         "IOClass" = "AppleIntelLpssI2CController"
    | |   |         "OSBundleEnableKextLogging" = 6
    | |   |         "IOKitDebug" = 0
    | |   |         "fPollingMode" = No
    | |   |         "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |         "addMatchingNotificationI2CTime" = 1271906947
    | |   |         "Stats" = {"TypeSimpleStartWriteError"=0,"PowerStateWaitMiss"=0,"SetPowerStateS$
    | |   |         "matchingMsec" = 32000
    | |   |       }
    | |   |       
    | |   +-o I2C1@15,1  <class IOPCIDevice, id 0x10000025c, registered, matched, active, busy 0 (6$
    | |   | | {
    | |   | |   "assigned-addresses" = 
    | |   | |     00: phys.hi: 8200a910 phys.mid: 0000007f phys.lo: 9102d000
    | |   | |         size.hi: 00000000 size.lo: 00001000
    | |   | |         bus: 0 dev: 21 func: 1 reg: 16
    | |   | |         type: Mem flags: abs
    | |   | |   "IOInterruptSpecifiers" = (<1100000007000000>)
    | |   | |   "IODeviceMemory" = (({"address"=547893727232,"length"=4096}))
    | |   | |   "class-code" = <00801100>
    | |   | |   "IOReportLegendPublic" = Yes
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "subsystem-vendor-id" = <28100000>
    | |   | |   "built-in" = <00>
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | |   "IOInterruptControllers" = ("io-apic-0")
    | |   | |   "name" = <"pci8086,9d61">
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "device-id" = <619d0000>
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "compatible" = <"pci1028,75b","pci8086,9d61","pciclass,118000","I2C1">
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/I2C1@150001"
    | |   | |   "subsystem-id" = <5b070000>
    | |   | |   "revision-id" = <"!">
    | |   | |   "pcidebug" = "0:21:1"
    | |   | |   "IOName" = "pci8086,9d61"
    | |   | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IORepor$
    | |   | |   "reg" = 
    | |   | |     00000000: 00 A9 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00 10 A9 00 02 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000022: 00 00 00 10 00 00                                  ......
    | |   | | }
    | |   | | 
    | |   | +-o AppleIntelLpssI2C@-1  <class AppleIntelLpssI2C, id 0x100000293, registered, matched$
    | |   |   | {
    | |   |   |   "IOProbeScore" = 100
    | |   |   |   "CFBundleIdentifier" = "com.apple.driver.AppleIntelLpssI2C"
    | |   |   |   "IOProviderClass" = "IOPCIDevice"
    | |   |   |   "IOClass" = "AppleIntelLpssI2C"
    | |   |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |   "IOPCIMatch" = "0x80608086&0xc278ffff"
    | |   |   |   "IOKitDebug" = 0
    | |   |   |   "registerServiceTime" = 1273034190
    | |   |   |   "IOPowerManagement" = {"CapabilityFlags"=2,"MaxPowerState"=1,"CurrentPowerState"=$
    | |   |   | }
    | |   |   | 
    | |   |   +-o AppleIntelLpssI2CController@-1  <class AppleIntelLpssI2CController, id 0x10000029$
    | |   |       {
    | |   |         "IOProbeScore" = 100
    | |   |         "CFBundleIdentifier" = "com.apple.driver.AppleIntelLpssI2CController"
    | |   |         "IOProviderClass" = "AppleIntelLpssI2C"
    | |   |         "IOClass" = "AppleIntelLpssI2CController"
    | |   |         "OSBundleEnableKextLogging" = 6
    | |   |         "IOKitDebug" = 0
    | |   |         "fPollingMode" = No
    | |   |         "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |         "addMatchingNotificationI2CTime" = 1273435193
    | |   |         "Stats" = {"TypeSimpleStartWriteError"=0,"PowerStateWaitMiss"=0,"SetPowerStateS$
    | |   |         "matchingMsec" = 32000
    | |   |       }
    | |   |       
    | |   +-o IMEI@16  <class IOPCIDevice, id 0x10000025f, registered, matched, active, busy 0 (4 m$
    | |   | | {
    | |   | |   "assigned-addresses" = 
    | |   | |     00: phys.hi: 8200b010 phys.mid: 0000007f phys.lo: 9102c000
    | |   | |         size.hi: 00000000 size.lo: 00001000
    | |   | |         bus: 0 dev: 22 func: 0 reg: 16
    | |   | |         type: Mem flags: abs
    | |   | |   "IOInterruptSpecifiers" = (<1000000007000000>,<0500000000000100>)
    | |   | |   "IODeviceMemory" = (({"address"=547893723136,"length"=4096}))
    | |   | |   "class-code" = <00800700>
    | |   | |   "IOReportLegendPublic" = Yes
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "subsystem-vendor-id" = <28100000>
    | |   | |   "built-in" = <00>
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | |   "IOPCIMSIMode" = Yes
    | |   | |   "IOInterruptControllers" = ("io-apic-0","IOPCIMessagedInterruptController")
    | |   | |   "name" = <"pci8086,9d3a">
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "acpi-pmcap-offset" = 80
    | |   | |   "device-id" = <3a9d0000>
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "compatible" = <"pci1028,75b","pci8086,9d3a","pciclass,078000","IMEI">
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/IMEI@160000"
    | |   | |   "subsystem-id" = <5b070000>
    | |   | |   "revision-id" = <"!">
    | |   | |   "pcidebug" = "0:22:0"
    | |   | |   "IOName" = "pci8086,9d3a"
    | |   | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IORepor$
    | |   | |   "reg" = 
    | |   | |     00000000: 00 B0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00 10 B0 00 02 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000022: 00 00 00 10 00 00                                  ......
    | |   | | }
    | |   | | 
    | |   | +-o AppleIntelMEIDriver  <class AppleIntelMEIDriver, id 0x100000368, registered, matche$
    | |   |     {
    | |   |       "IOPowerManagement" = {"ChildrenPowerState"=1,"CapabilityFlags"=2,"CurrentPowerSt$
    | |   |     }
    | |   |     
    | |   +-o RP01@1C  <class IOPCIDevice, id 0x100000201, registered, matched, active, busy 0 (2 m$
    | |   | | {
    | |   | |   "IOInterruptSpecifiers" = (<1000000007000000>)
    | |   | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IORepor$
    | |   | |   "#address-cells" = <03000000>
    | |   | |   "class-code" = <00040600>
    | |   | |   "IOReportLegendPublic" = Yes
    | |   | |   "IOPCIExpressSlotStatus" = 0
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "built-in" = <00>
    | |   | |   "pci-aspm-default" = 0
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | |   "IOInterruptControllers" = ("io-apic-0")
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "name" = <"pci-bridge">
    | |   | |   "device-id" = <109d0000>
    | |   | |   "acpi-pmcap-offset" = 160
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "IODTPersist" = <>
    | |   | |   "compatible" = <"pci8086,9d10","pciclass,060400","RP01">
    | |   | |   "ranges" = 
    | |   | |     -child-------------------- -parent------------------- -size------------ 
    | |   | |     82000000 00000000 00000000 82000000 00000000 00000000 00000000 00000000 
    | |   | |     c2000000 00000000 00000000 c2000000 00000000 00000000 00000000 00000000 
    | |   | |     81000000 00000000 00000000 81000000 00000000 00000000 00000000 00000000 
    | |   | |   "IOPCIExpressLinkCapabilities" = 24277027
    | |   | |   "IOPCIConfigured" = Yes
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/RP01@1c0000"
    | |   | |   "revision-id" = <f1000000>
    | |   | |   "IOPCIExpressLinkStatus" = 4097
    | |   | |   "IOPCIExpressCapabilities" = 322
    | |   | |   "pcidebug" = "0:28:0(1:57)"
    | |   | |   "IOName" = "pci-bridge"
    | |   | |   "#size-cells" = <02000000>
    | |   | |   "reg" = 
    | |   | |     00000000: 00 E0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00                                           ...
    | |   | |   "IOPCIExpressSlotCapabilities" = 2424160
    | |   | | }
    | |   | | 
    | |   | +-o IOPP  <class IOPCI2PCIBridge, id 0x10000029c, registered, matched, active, busy 0 ($
    | |   |     {
    | |   |       "IOProbeScore" = 18446744073709551516
    | |   |       "CFBundleIdentifier" = "com.apple.iokit.IOPCIFamily"
    | |   |       "IOProviderClass" = "IOPCIDevice"
    | |   |       "IOClass" = "IOPCI2PCIBridge"
    | |   |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |       "IOPCIClassMatch" = "0x06040000&0xffff0000"
    | |   |       "IOPowerManagement" = {"CapabilityFlags"=258,"CurrentPowerState"=2,"MaxPowerState$
    | |   |     }
    | |   |     
    | |   +-o RP05@1C,4  <class IOPCIDevice, id 0x100000212, registered, matched, active, busy 0 (5$
    | |   | | {
    | |   | |   "IOInterruptSpecifiers" = (<1000000007000000>)
    | |   | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IORepor$
    | |   | |   "#address-cells" = <03000000>
    | |   | |   "class-code" = <00040600>
    | |   | |   "IOReportLegendPublic" = Yes
    | |   | |   "IOPCIExpressSlotStatus" = 328
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "built-in" = <00>
    | |   | |   "pci-aspm-default" = 2
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | |   "IOInterruptControllers" = ("io-apic-0")
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "name" = <"pci-bridge">
    | |   | |   "device-id" = <149d0000>
    | |   | |   "acpi-pmcap-offset" = 160
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "IODTPersist" = <>
    | |   | |   "compatible" = <"pci8086,9d14","pciclass,060400","RP05">
    | |   | |   "ranges" = 
    | |   | |     -child-------------------- -parent------------------- -size------------ 
    | |   | |     82000000 00000000 dc000000 82000000 00000000 dc000000 00000000 00500000 
    | |   | |     c2000000 00000000 00000000 c2000000 00000000 00000000 00000000 00000000 
    | |   | |     81000000 00000000 00000000 81000000 00000000 00000000 00000000 00000000 
    | |   | |   "IOPCIExpressLinkCapabilities" = 91375635
    | |   | |   "IOPCIConfigured" = Yes
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/RP05@1c0004"
    | |   | |   "revision-id" = <f1000000>
    | |   | |   "IOPCIExpressLinkStatus" = 28689
    | |   | |   "IOPCIExpressCapabilities" = 322
    | |   | |   "pcidebug" = "0:28:4(58:58)"
    | |   | |   "IOName" = "pci-bridge"
    | |   | |   "#size-cells" = <02000000>
    | |   | |   "reg" = 
    | |   | |     00000000: 00 E4 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00                                           ...
    | |   | |   "IOPCIExpressSlotCapabilities" = 4502016
    | |   | | }
    | |   | | 
    | |   | +-o IOPP  <class IOPCI2PCIBridge, id 0x10000029e, registered, matched, active, busy 0 ($
    | |   |   | {
    | |   |   |   "IOProbeScore" = 18446744073709551516
    | |   |   |   "CFBundleIdentifier" = "com.apple.iokit.IOPCIFamily"
    | |   |   |   "IOProviderClass" = "IOPCIDevice"
    | |   |   |   "IOClass" = "IOPCI2PCIBridge"
    | |   |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |   "IOPCIClassMatch" = "0x06040000&0xffff0000"
    | |   |   |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFl$
    | |   |   | }
    | |   |   | 
    | |   |   +-o ARPT@0  <class IOPCIDevice, id 0x100000213, registered, matched, active, busy 0 ($
    | |   |     | {
    | |   |     |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   |     |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/RP05@1c0004/ARPT@0"
    | |   |     |   "assigned-addresses" = 
    | |   |     |     00: phys.hi: 823a0010 phys.mid: 00000000 phys.lo: dc400000
    | |   |     |         size.hi: 00000000 size.lo: 00008000
    | |   |     |         bus: 58 dev: 0 func: 0 reg: 16
    | |   |     |         type: Mem flags: abs
    | |   |     |     01: phys.hi: 823a0018 phys.mid: 00000000 phys.lo: dc000000
    | |   |     |         size.hi: 00000000 size.lo: 00400000
    | |   |     |         bus: 58 dev: 0 func: 0 reg: 24
    | |   |     |         type: Mem flags: abs
    | |   |     |   "class-code" = <00800200>
    | |   |     |   "subsystem-vendor-id" = <6b100000>
    | |   |     |   "vendor-id" = <e4140000>
    | |   |     |   "IOPCIExpressLinkCapabilities" = 4643857
    | |   |     |   "IOName" = "pci14e4,43ba"
    | |   |     |   "RM,subsystem-id" = <34010000>
    | |   |     |   "IOChildIndex" = 1
    | |   |     |   "pcidebug" = "58:0:0"
    | |   |     |   "IOPCIExpressLinkStatus" = 4113
    | |   |     |   "pci-aspm-default" = 2
    | |   |     |   "IOPCIExpressCapabilities" = 2
    | |   |     |   "IOInterruptControllers" = ("io-apic-0","IOPCIMessagedInterruptController")
    | |   |     |   "reg-ltrovr" = <0004000000000000>
    | |   |     |   "built-in" = <00>
    | |   |     |   "IOPCIResourced" = Yes
    | |   |     |   "IODeviceMemory" = (({"address"=3695181824,"length"=32768}),({"address"=3690987$
    | |   |     |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"Capability$
    | |   |     |   "acpi-pmcap-offset" = 72
    | |   |     |   "name" = <"pci14e4,43ba">
    | |   |     |   "subsystem-id" = <"$">
    | |   |     |   "compatible" = <"pci1028,24","pci14e4,43ba","pciclass,028000","ARPT">
    | |   |     |   "acpi-wake-type" = 2
    | |   |     |   "IOReportLegendPublic" = Yes
    | |   |     |   "reg" = 
    | |   |     |     00000000: 00 00 3A 00 00 00 00 00 00 00 00 00 00 00 00 00 ..:.............
    | |   |     |     00000010: 00 00 00 00 10 00 3A 02 00 00 00 00 00 00 00 00 ......:.........
    | |   |     |     00000020: 00 00 00 00 00 80 00 00 18 00 3A 02 00 00 00 00 ..........:.....
    | |   |     |     00000030: 00 00 00 00 00 00 00 00 00 00 40 00             ..........@.
    | |   |     |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IOR$
    | |   |     |   "device-id" = <ba430000>
    | |   |     |   "RM,subsystem-vendor-id" = <6b100000>
    | |   |     |   "revision-id" = <01000000>
    | |   |     |   "IOInterruptSpecifiers" = (<1000000007000000>,<0800000000000100>)
    | |   |     |   "IOPCIMSIMode" = Yes
    | |   |     | }
    | |   |     | 
    | |   |     +-o AirPort_Brcm4360  <class AirPort_Brcm4360, id 0x1000002ad, registered, matched,$
    | |   |     | | {
    | |   |     | |   "IOClass" = "AirPort_Brcm4360"
    | |   |     | |   "IOActiveMedium" = "00000080"
    | |   |     | |   "mDNS_KEY" = "2009-07-30"
    | |   |     | |   "TruePowerOff" = Yes
    | |   |     | |   "IO80211Family.BuildTag" = "AirPortFamily_kexts-1200.34"
    | |   |     | |   "mDNS_Keepalive" = Yes
    | |   |     | |   "IOReportLegendPublic" = Yes
    | |   |     | |   "IOPowerManagement" = {"DevicePowerState"=2,"CapabilityFlags"=61440,"CurrentP$
    | |   |     | |   "IOProviderClass" = "IOPCIDevice"
    | |   |     | |   "IOLinkStatus" = 3
    | |   |     | |   "APFeatures" = 1
    | |   |     | |   "APChipRev" = 1
    | |   |     | |   "APTAPD" = 1
    | |   |     | |   "IOProbeScore" = 1130
    | |   |     | |   "IOVendor" = "Apple"
    | |   |     | |   "IOMinPacketSize" = 64
    | |   |     | |   "IOPacketFilters" = {"IONetworkFilterGroup"=275,"IOEthernetDisabledWakeOnLANF$
    | |   |     | |   "IOMediumDictionary" = {"00000080"={"Index"=0,"Type"=128,"Flags"=0,"Speed"=11$
    | |   |     | |   "IONameMatch" = ("pci14e4,43ba","pci14e4,43a3","pci14e4,43a0","pci14e4,4331",$
    | |   |     | |   "IOMACAddress" = <441ca8e26e9f>
    | |   |     | |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |     | |   "CFBundleIdentifier" = "com.apple.driver.AirPort.Brcm4360"
    | |   |     | |   "IOFirmwareVersion" = "Broadcom BCM43xx 1.0 (7.21.171.68.1a5)"
    | |   |     | |   "IONameMatched" = "pci14e4,43ba"
    | |   |     | |   "IOSelectedMedium" = "00000080"
    | |   |     | |   "IO80211Family.BuildDate" = "Dec 22 2016 23:30:20"
    | |   |     | |   "IOModel" = "Wireless Network Adapter (802.11 a/b/g/n/ac)"
    | |   |     | |   "IOLinkSpeed" = 217000000
    | |   |     | |   "IO80211Family.BuildTagGit" = ""AirPortFamily_kexts-1200.34""
    | |   |     | |   "IOReportLegend" = ({"IOReportGroupName"="Chip","IOReportChannels"=((60866890$
    | |   |     | |   "IOMaxPacketSize" = 1518
    | |   |     | |   "IOFeatures" = 8
    | |   |     | | }
    | |   |     | | 
    | |   |     | +-o CCLogPipe  <class CCLogPipe, id 0x1000002e2, registered, matched, active, bus$
    | |   |     | | | {
    | |   |     | | |   "LogDataType" = 3
    | |   |     | | |   "IOClass" = "CCLogPipe"
    | |   |     | | |   "PipeSize" = 65536
    | |   |     | | |   "Filename" = "CCIOReporter"
    | |   |     | | |   "Name" = "OneStats"
    | |   |     | | |   "NumberOfFiles" = 2
    | |   |     | | |   "LogIdentifier" = "CCIOReporters"
    | |   |     | | |   "LogType" = 0
    | |   |     | | |   "MinLogSizeToNotify" = 26214
    | |   |     | | |   "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"=($
    | |   |     | | |   "LogPolicy" = 0
    | |   |     | | |   "Owner" = "com.apple.iokit.IO80211Family"
    | |   |     | | |   "FileOptions" = 0
    | |   |     | | |   "NotifyThreshold" = 1000
    | |   |     | | |   "IOReportLegendPublic" = Yes
    | |   |     | | |   "PipeType" = 0
    | |   |     | | |   "FileSize" = 2097152
    | |   |     | | | }
    | |   |     | | | 
    | |   |     | | +-o CCIOReporterLogStream  <class CCIOReporterLogStream, id 0x1000002e3, regist$
    | |   |     | |     {
    | |   |     | |       "IOClass" = "CCLogStream"
    | |   |     | |       "CoreCaptureLevel" = 5
    | |   |     | |       "Id" = 1
    | |   |     | |       "ConsoleFlag" = 0
    | |   |     | |       "LogIdentifier" = "CCIOReporters"
    | |   |     | |       "Name" = "IO80211 IOReporter Stream"
    | |   |     | |       "ConsoleLevel" = 18446744073709551615
    | |   |     | |       "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"$
    | |   |     | |       "MiscInfo" = 0
    | |   |     | |       "IOReportLegendPublic" = Yes
    | |   |     | |       "CoreCaptureFlag" = 0
    | |   |     | |       "CCIOReportRkey" = {"CCIOReportStream"=({"CCIOReportInterestSubscriptionI$
    | |   |     | |     }
    | |   |     | |     
    | |   |     | +-o CCLogPipe  <class CCLogPipe, id 0x1000002e5, registered, matched, active, bus$
    | |   |     | | | {
    | |   |     | | |   "LogDataType" = 0
    | |   |     | | |   "IOClass" = "CCLogPipe"
    | |   |     | | |   "PipeSize" = 65536
    | |   |     | | |   "Filename" = "ControlPath"
    | |   |     | | |   "Name" = "ControlPath"
    | |   |     | | |   "NumberOfFiles" = 2
    | |   |     | | |   "LogIdentifier" = "ControlPath"
    | |   |     | | |   "LogType" = 0
    | |   |     | | |   "MinLogSizeToNotify" = 26214
    | |   |     | | |   "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"=($
    | |   |     | | |   "LogPolicy" = 0
    | |   |     | | |   "Owner" = "com.apple.iokit.IO80211Family"
    | |   |     | | |   "FileOptions" = 0
    | |   |     | | |   "NotifyThreshold" = 1000
    | |   |     | | |   "IOReportLegendPublic" = Yes
    | |   |     | | |   "PipeType" = 0
    | |   |     | | |   "FileSize" = 2097152
    | |   |     | | | }
    | |   |     | | | 
    | |   |     | | +-o CCIOReporterLogStream  <class CCIOReporterLogStream, id 0x1000002e7, regist$
    | |   |     | | |   {
    | |   |     | | |     "IOClass" = "CCLogStream"
    | |   |     | | |     "StreamHeader" = <0600000000007373>
    | |   |     | | |     "Id" = 1
    | |   |     | | |     "CoreCaptureLevel" = 5
    | |   |     | | |     "LogIdentifier" = "ioctl"
    | |   |     | | |     "Name" = "IO80211 IOCTL Stream"
    | |   |     | | |     "ConsoleLevel" = 18446744073709551615
    | |   |     | | |     "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"$
    | |   |     | | |     "MiscInfo" = 150
    | |   |     | | |     "IOReportLegendPublic" = Yes
    | |   |     | | |     "CoreCaptureFlag" = 0
    | |   |     | | |     "ConsoleFlag" = 0
    | |   |     | | |   }
    | |   |     | | |   
    | |   |     | | +-o CCIOReporterLogStream  <class CCIOReporterLogStream, id 0x1000002e8, regist$
    | |   |     | |     {
    | |   |     | |       "IOClass" = "CCLogStream"
    | |   |     | |       "StreamHeader" = <0700000000007373>
    | |   |     | |       "Id" = 2
    | |   |     | |       "CoreCaptureLevel" = 5
    | |   |     | |       "LogIdentifier" = "event"
    | |   |     | |       "Name" = "IO80211 Event Stream"
    | |   |     | |       "ConsoleLevel" = 18446744073709551615
    | |   |     | |       "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"$
    | |   |     | |       "MiscInfo" = 150
    | |   |     | |       "IOReportLegendPublic" = Yes
    | |   |     | |       "CoreCaptureFlag" = 0
    | |   |     | |       "ConsoleFlag" = 0
    | |   |     | |     }
    | |   |     | |     
    | |   |     | +-o CCLogPipe  <class CCLogPipe, id 0x1000002f0, registered, matched, active, bus$
    | |   |     | | | {
    | |   |     | | |   "LogDataType" = 1
    | |   |     | | |   "IOClass" = "CCLogPipe"
    | |   |     | | |   "PipeSize" = 16777216
    | |   |     | | |   "Filename" = "AirPortBrcm4360_Logs"
    | |   |     | | |   "Name" = "DriverLogs"
    | |   |     | | |   "NumberOfFiles" = 8
    | |   |     | | |   "LogIdentifier" = "Brcm4360"
    | |   |     | | |   "LogType" = 0
    | |   |     | | |   "MinLogSizeToNotify" = 4096
    | |   |     | | |   "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"=($
    | |   |     | | |   "LogPolicy" = 0
    | |   |     | | |   "Owner" = "com.apple.driver.AirPort.Brcm4360.0"
    | |   |     | | |   "FileOptions" = 0
    | |   |     | | |   "NotifyThreshold" = 1000
    | |   |     | | |   "IOReportLegendPublic" = Yes
    | |   |     | | |   "PipeType" = 0
    | |   |     | | |   "FileSize" = 33554432
    | |   |     | | | }
    | |   |     | | | 
    | |   |     | | +-o CCLogStream  <class CCLogStream, id 0x1000002f1, registered, matched, activ$
    | |   |     | |     {
    | |   |     | |       "ConsoleFlag" = 0
    | |   |     | |       "Id" = 1
    | |   |     | |       "IOClass" = "CCLogStream"
    | |   |     | |       "CoreCaptureLevel" = 6
    | |   |     | |       "CoreCaptureFlag" = 0
    | |   |     | |       "ConsoleLevel" = 18446744073709551615
    | |   |     | |       "IOReportLegendPublic" = Yes
    | |   |     | |       "LogIdentifier" = "Brcm4360"
    | |   |     | |       "Name" = "DriverLogs"
    | |   |     | |       "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"$
    | |   |     | |       "MiscInfo" = 0
    | |   |     | |     }
    | |   |     | |     
    | |   |     | +-o CCDataPipe  <class CCDataPipe, id 0x1000002f2, registered, matched, active, b$
    | |   |     | | | {
    | |   |     | | |   "LogDataType" = 2
    | |   |     | | |   "IOClass" = "CCDataPipe"
    | |   |     | | |   "PipeSize" = 16777216
    | |   |     | | |   "Filename" = "StateSnapshots"
    | |   |     | | |   "Name" = "StateSnapshots"
    | |   |     | | |   "NumberOfFiles" = 8
    | |   |     | | |   "LogIdentifier" = "Brcm4360"
    | |   |     | | |   "LogType" = 2
    | |   |     | | |   "MinLogSizeToNotify" = 4096
    | |   |     | | |   "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"=($
    | |   |     | | |   "LogPolicy" = 0
    | |   |     | | |   "Owner" = "com.apple.driver.AirPort.Brcm4360.0"
    | |   |     | | |   "FileOptions" = 0
    | |   |     | | |   "NotifyThreshold" = 1000
    | |   |     | | |   "IOReportLegendPublic" = Yes
    | |   |     | | |   "PipeType" = 1
    | |   |     | | |   "FileSize" = 33554432
    | |   |     | | | }
    | |   |     | | | 
    | |   |     | | +-o CCDataStream  <class CCDataStream, id 0x1000002f3, registered, matched, act$
    | |   |     | |     {
    | |   |     | |       "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"$
    | |   |     | |       "LogIdentifier" = "Brcm4360"
    | |   |     | |       "Name" = "StateSnapshots"
    | |   |     | |       "IOReportLegendPublic" = Yes
    | |   |     | |       "IOClass" = "CCDataStream"
    | |   |     | |       "Id" = 1
    | |   |     | |     }
    | |   |     | |     
    | |   |     | +-o en0  <class AirPort_Brcm4360_Interface, id 0x1000002f4, registered, matched, $
    | |   |     | | | {
    | |   |     | | |   "IOMaxTransferUnit" = 1500
    | |   |     | | |   "IOInterfaceState" = 3
    | |   |     | | |   "IOPrimaryInterface" = Yes
    | |   |     | | |   "IONetworkData" = {"IOOutputQueueStatsKey"={"Size"=44,"Data"=<0001000000000$
    | |   |     | | |   "IOControllerEnabled" = Yes
    | |   |     | | |   "IO80211Channel" = 6
    | |   |     | | |   "IO80211Band" = "2.4 GHz"
    | |   |     | | |   "IO80211ChannelBandwidth" = 20
    | |   |     | | |   "IO80211SSID" = "RHome-2.4"
    | |   |     | | |   "IO80211BSSID" = <e4f4c61054ce>
    | |   |     | | |   "IOActivePacketFilters" = {"IONetworkFilterGroup"=19,"IOEthernetWakeOnLANFi$
    | |   |     | | |   "IO80211DriverVersion" = "Broadcom BCM43xx 1.0 (7.21.171.68.1a5)"
    | |   |     | | |   "IORequiredPacketFilters" = {"IONetworkFilterGroup"=19,"IOEthernetWakeOnLAN$
    | |   |     | | |   "IOMediaAddressLength" = 6
    | |   |     | | |   "IOInterfaceUnit" = 0
    | |   |     | | |   "IO80211Locale" = "FCC"
    | |   |     | | |   "IOInterfaceFlags" = 34915
    | |   |     | | |   "IOMACAddress" = <441ca8e26e9f>
    | |   |     | | |   "IOInterfaceType" = 6
    | |   |     | | |   "IOMediaHeaderLength" = 14
    | |   |     | | |   "IOInterfaceExtraFlags" = 18874560
    | |   |     | | |   "IOBuiltin" = Yes
    | |   |     | | |   "IOMulticastAddressList" = 
    | |   |     | | |     00000000: 01 00 5E 00 00 FB 33 33 00 00 00 FB 01 00 5E ..^...33......^
    | |   |     | | |     0000000F: 00 00 01 33 33 FF 3A 3B B7 33 33 00 00 00 01 ...33.:;.33....
    | |   |     | | |     0000001E: 33 33 FF E9 EC 8D 01 03 93 DF 0B 92          33..........
    | |   |     | | |   "IO80211CountryCode" = "US"
    | |   |     | | |   "BSD Name" = "en0"
    | |   |     | | |   "IO80211HardwareVersion" = "vendorid: 0x14e4 deviceid: 0x43ba radiorev: 0x7$
    | |   |     | | |   "IO80211ChannelFrequency" = 2437
    | |   |     | | |   "IO80211RSNDone" = Yes
    | |   |     | | |   "IOLocation" = ""
    | |   |     | | |   "IOInterfaceNamePrefix" = "en"
    | |   |     | | | }
    | |   |     | | | 
    | |   |     | | +-o IONetworkStack  <class IONetworkStack, id 0x1000002d6, registered, matched,$
    | |   |     | |   | {
    | |   |     | |   |   "IOProbeScore" = 0
    | |   |     | |   |   "CFBundleIdentifier" = "com.apple.iokit.IONetworkingFamily"
    | |   |     | |   |   "IOProviderClass" = "IOResources"
    | |   |     | |   |   "IOClass" = "IONetworkStack"
    | |   |     | |   |   "IOMatchCategory" = "IONetworkStack"
    | |   |     | |   |   "IOUserClientClass" = "IONetworkStackUserClient"
    | |   |     | |   |   "IOResourceMatch" = "IOBSD"
    | |   |     | |   | }
    | |   |     | |   | 
    | |   |     | |   +-o IONetworkStackUserClient  <class IONetworkStackUserClient, id 0x10000031a$
    | |   |     | |       {
    | |   |     | |         "IOUserClientCreator" = "pid 46, configd"
    | |   |     | |       }
    | |   |     | |       
    | |   |     | +-o CCDataPipe  <class CCDataPipe, id 0x10000031b, registered, matched, active, b$
    | |   |     | | | {
    | |   |     | | |   "LogDataType" = 5
    | |   |     | | |   "IOClass" = "CCDataPipe"
    | |   |     | | |   "PipeSize" = 64
    | |   |     | | |   "Filename" = "AssociationEventHistory"
    | |   |     | | |   "Name" = "AssociationEventHistory"
    | |   |     | | |   "NumberOfFiles" = 0
    | |   |     | | |   "LogIdentifier" = "AssociationEventHistory"
    | |   |     | | |   "LogType" = 2
    | |   |     | | |   "MinLogSizeToNotify" = 0
    | |   |     | | |   "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"=($
    | |   |     | | |   "LogPolicy" = 0
    | |   |     | | |   "Owner" = "com.apple.iokit.IO80211Family"
    | |   |     | | |   "FileOptions" = 0
    | |   |     | | |   "NotifyThreshold" = 0
    | |   |     | | |   "IOReportLegendPublic" = Yes
    | |   |     | | |   "PipeType" = 1
    | |   |     | | |   "FileSize" = 0
    | |   |     | | | }
    | |   |     | | | 
    | |   |     | | +-o CCIOReporterDataStream  <class CCIOReporterDataStream, id 0x10000031c, regi$
    | |   |     | |     {
    | |   |     | |       "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"$
    | |   |     | |       "LogIdentifier" = "AssociationEventHistory"
    | |   |     | |       "Name" = "com.apple.iokit.IO80211Family"
    | |   |     | |       "IOReportLegendPublic" = Yes
    | |   |     | |       "IOClass" = "CCDataStream"
    | |   |     | |       "Id" = 1
    | |   |     | |     }
    | |   |     | |     
    | |   |     | +-o AirPort_Brcm4360_P2PInterface  <class AirPort_Brcm4360_P2PInterface, id 0x100$
    | |   |     | |   {
    | |   |     | |     "IOMACAddress" = 
    | |   |     | |       00000000: 06 1C A8 E2 6E 9F 00 00 00 00                ....n.....
    | |   |     | |     "BSD Name" = "p2p0"
    | |   |     | |     "IO80211VirtualInterfaceRole" = "P2P Device"
    | |   |     | |   }
    | |   |     | |   
    | |   |     | +-o CCLogPipe  <class CCLogPipe, id 0x1000003a9, registered, matched, active, bus$
    | |   |     | | | {
    | |   |     | | |   "LogDataType" = 0
    | |   |     | | |   "IOClass" = "CCLogPipe"
    | |   |     | | |   "PipeSize" = 65536
    | |   |     | | |   "Filename" = "io80211Family"
    | |   |     | | |   "Name" = "IO80211AWDLPeerManager"
    | |   |     | | |   "NumberOfFiles" = 4
    | |   |     | | |   "LogIdentifier" = ""
    | |   |     | | |   "LogType" = 0
    | |   |     | | |   "MinLogSizeToNotify" = 26214
    | |   |     | | |   "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"=($
    | |   |     | | |   "LogPolicy" = 0
    | |   |     | | |   "Owner" = "com.apple.iokit.IO80211Family"
    | |   |     | | |   "FileOptions" = 0
    | |   |     | | |   "NotifyThreshold" = 1000
    | |   |     | | |   "IOReportLegendPublic" = Yes
    | |   |     | | |   "PipeType" = 0
    | |   |     | | |   "FileSize" = 5242880
    | |   |     | | | }
    | |   |     | | | 
    | |   |     | | +-o CCLogStream  <class CCLogStream, id 0x1000003aa, registered, matched, activ$
    | |   |     | |     {
    | |   |     | |       "IOClass" = "CCLogStream"
    | |   |     | |       "StreamHeader" = <0500000000007373>
    | |   |     | |       "Id" = 1
    | |   |     | |       "CoreCaptureLevel" = 4
    | |   |     | |       "LogIdentifier" = "IO80211Awdl"
    | |   |     | |       "Name" = "bpfIO80211Awdl"
    | |   |     | |       "ConsoleLevel" = 18446744073709551615
    | |   |     | |       "IOReportLegend" = ({"IOReportGroupName"="CoreCapture","IOReportChannels"$
    | |   |     | |       "MiscInfo" = 150
    | |   |     | |       "IOReportLegendPublic" = Yes
    | |   |     | |       "CoreCaptureFlag" = 0
    | |   |     | |       "ConsoleFlag" = 0
    | |   |     | |     }
    | |   |     | |     
    | |   |     | +-o AirPort_Brcm4360_P2PInterface  <class AirPort_Brcm4360_P2PInterface, id 0x100$
    | |   |     |     {
    | |   |     |       "IOMACAddress" = 
    | |   |     |         00000000: 6E 80 0B 6F 2B E0 00 00 00 00                n..o+.....
    | |   |     |       "BSD Name" = "awdl0"
    | |   |     |       "IO80211VirtualInterfaceRole" = "AirLink"
    | |   |     |     }
    | |   |     |     
    | |   |     +-o FakePCIID  <class FakePCIID, id 0x1000002ae, !registered, !matched, active, bus$
    | |   |         {
    | |   |           "IOProbeScore" = 0
    | |   |           "CFBundleIdentifier" = "org.rehabman.driver.FakePCIID"
    | |   |           "IOMatchCategory" = "FakePCIID"
    | |   |           "IOClass" = "FakePCIID"
    | |   |           "FakeProperties" = {"RM,subsystem-vendor-id"=<6b100000>,"RM,subsystem-id"=<34$
    | |   |           "IOProviderClass" = "IOPCIDevice"
    | |   |           "IOPersonalityPublisher" = "org.rehabman.injector.FakePCIID-Broadcom-WiFi"
    | |   |           "IONameMatch" = ("pci14e4,4357","pci14e4,43b1","pci14e4,43a0","pci14e4,4331",$
    | |   |           "RM,Version" = "org.rehabman.driver.FakePCIID 1.3.3"
    | |   |           "IONameMatched" = "pci14e4,43ba"
    | |   |           "RM,Build" = "Release-rehabman"
    | |   |         }
    | |   |         
    | |   +-o RP06@1C,5  <class IOPCIDevice, id 0x100000214, registered, matched, active, busy 0 (1$
    | |   | | {
    | |   | |   "IOInterruptSpecifiers" = (<1100000007000000>)
    | |   | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IORepor$
    | |   | |   "#address-cells" = <03000000>
    | |   | |   "class-code" = <00040600>
    | |   | |   "IOReportLegendPublic" = Yes
    | |   | |   "IOPCIExpressSlotStatus" = 328
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "built-in" = <00>
    | |   | |   "pci-aspm-default" = 2
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | |   "IOInterruptControllers" = ("io-apic-0")
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "name" = <"pci-bridge">
    | |   | |   "device-id" = <159d0000>
    | |   | |   "acpi-pmcap-offset" = 160
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "IODTPersist" = <>
    | |   | |   "compatible" = <"pci8086,9d15","pciclass,060400","RP06">
    | |   | |   "ranges" = 
    | |   | |     -child-------------------- -parent------------------- -size------------ 
    | |   | |     82000000 00000000 dc600000 82000000 00000000 dc600000 00000000 00100000 
    | |   | |     c2000000 00000000 00000000 c2000000 00000000 00000000 00000000 00000000 
    | |   | |     81000000 00000000 00000000 81000000 00000000 00000000 00000000 00000000 
    | |   | |   "IOPCIExpressLinkCapabilities" = 108152851
    | |   | |   "IOPCIConfigured" = Yes
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/RP06@1c0005"
    | |   | |   "revision-id" = <f1000000>
    | |   | |   "IOPCIExpressLinkStatus" = 28690
    | |   | |   "IOPCIExpressCapabilities" = 322
    | |   | |   "pcidebug" = "0:28:5(59:59)"
    | |   | |   "IOName" = "pci-bridge"
    | |   | |   "#size-cells" = <02000000>
    | |   | |   "reg" = 
    | |   | |     00000000: 00 E5 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00                                           ...
    | |   | |   "IOPCIExpressSlotCapabilities" = 5026304
    | |   | | }
    | |   | | 
    | |   | +-o IOPP  <class IOPCI2PCIBridge, id 0x1000002a0, registered, matched, active, busy 0 ($
    | |   |   | {
    | |   |   |   "IOProbeScore" = 18446744073709551516
    | |   |   |   "CFBundleIdentifier" = "com.apple.iokit.IOPCIFamily"
    | |   |   |   "IOProviderClass" = "IOPCIDevice"
    | |   |   |   "IOClass" = "IOPCI2PCIBridge"
    | |   |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |   "IOPCIClassMatch" = "0x06040000&0xffff0000"
    | |   |   |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFl$
    | |   |   | }
    | |   |   | 
    | |   |   +-o PXSX@0  <class IOPCIDevice, id 0x100000215, registered, matched, active, busy 0 ($
    | |   |       {
    | |   |         "assigned-addresses" = 
    | |   |           00: phys.hi: 823b0014 phys.mid: 00000000 phys.lo: dc600000
    | |   |               size.hi: 00000000 size.lo: 00001000
    | |   |               bus: 59 dev: 0 func: 0 reg: 20
    | |   |               type: Mem flags: abs
    | |   |         "IOInterruptSpecifiers" = (<1100000007000000>,<0600000000000100>)
    | |   |         "class-code" = <0000ff00>
    | |   |         "IODeviceMemory" = (({"address"=3697278976,"length"=4096}))
    | |   |         "IOPowerManagement" = {"CapabilityFlags"=258,"CurrentPowerState"=2,"ChildProxyP$
    | |   |         "subsystem-vendor-id" = <28100000>
    | |   |         "built-in" = <00>
    | |   |         "pci-aspm-default" = 2
    | |   |         "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   |         "IOInterruptControllers" = ("io-apic-0","IOPCIMessagedInterruptController")
    | |   |         "name" = <"pci10ec,525a">
    | |   |         "IOChildIndex" = 1
    | |   |         "device-id" = <"ZR">
    | |   |         "vendor-id" = <ec100000>
    | |   |         "acpi-pmcap-offset" = 128
    | |   |         "IOPCIResourced" = Yes
    | |   |         "compatible" = <"pci1028,75b","pci10ec,525a","pciclass,ff0000","PXSX">
    | |   |         "IOPCIExpressLinkCapabilities" = 4684818
    | |   |         "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/RP06@1c0005/PXSX@0"
    | |   |         "subsystem-id" = <5b070000>
    | |   |         "revision-id" = <01000000>
    | |   |         "IOPCIExpressLinkStatus" = 4114
    | |   |         "IOPCIExpressCapabilities" = 2
    | |   |         "pcidebug" = "59:0:0"
    | |   |         "IOName" = "pci10ec,525a"
    | |   |         "reg" = 
    | |   |           00000000: 00 00 3B 00 00 00 00 00 00 00 00 00 00 00 00 00 ..;.............
    | |   |           00000010: 00 00 00 00 14 00 3B 02 00 00 00 00 00 00 00 00 ......;.........
    | |   |           00000020: 00 00 00 00 00 10 00 00                         ........
    | |   |       }
    | |   |       
    | |   +-o RP09@1D  <class IOPCIDevice, id 0x1000001f7, registered, matched, active, busy 0 (501$
    | |   | | {
    | |   | |   "IOInterruptSpecifiers" = (<1000000007000000>)
    | |   | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IORepor$
    | |   | |   "#address-cells" = <03000000>
    | |   | |   "class-code" = <00040600>
    | |   | |   "IOReportLegendPublic" = Yes
    | |   | |   "IOPCIExpressSlotStatus" = 320
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "built-in" = <00>
    | |   | |   "pci-aspm-default" = 2
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | |   "IOInterruptControllers" = ("io-apic-0")
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "name" = <"pci-bridge">
    | |   | |   "device-id" = <189d0000>
    | |   | |   "acpi-pmcap-offset" = 160
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "IODTPersist" = <>
    | |   | |   "compatible" = <"pci8086,9d18","pciclass,060400","RP09">
    | |   | |   "ranges" = 
    | |   | |     -child-------------------- -parent------------------- -size------------ 
    | |   | |     82000000 00000000 dc500000 82000000 00000000 dc500000 00000000 00100000 
    | |   | |     c2000000 00000000 00000000 c2000000 00000000 00000000 00000000 00000000 
    | |   | |     81000000 00000000 00000000 81000000 00000000 00000000 00000000 00000000 
    | |   | |   "IOPCIExpressLinkCapabilities" = 158484547
    | |   | |   "IOPCIConfigured" = Yes
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/RP09@1d0000"
    | |   | |   "revision-id" = <f1000000>
    | |   | |   "IOPCIExpressLinkStatus" = 28739
    | |   | |   "IOPCIExpressCapabilities" = 322
    | |   | |   "pcidebug" = "0:29:0(60:60)"
    | |   | |   "IOName" = "pci-bridge"
    | |   | |   "#size-cells" = <02000000>
    | |   | |   "reg" = 
    | |   | |     00000000: 00 E8 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00                                           ...
    | |   | |   "IOPCIExpressSlotCapabilities" = 6618368
    | |   | | }
    | |   | | 
    | |   | +-o IOPP  <class IOPCI2PCIBridge, id 0x1000002a3, registered, matched, active, busy 0 ($
    | |   |   | {
    | |   |   |   "IOProbeScore" = 18446744073709551516
    | |   |   |   "CFBundleIdentifier" = "com.apple.iokit.IOPCIFamily"
    | |   |   |   "IOProviderClass" = "IOPCIDevice"
    | |   |   |   "IOClass" = "IOPCI2PCIBridge"
    | |   |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |   "IOPCIClassMatch" = "0x06040000&0xffff0000"
    | |   |   |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFl$
    | |   |   | }
    | |   |   | 
    | |   |   +-o PXSX@0  <class IOPCIDevice, id 0x1000001f8, registered, matched, active, busy 0 ($
    | |   |     | {
    | |   |     |   "assigned-addresses" = 
    | |   |     |     00: phys.hi: 823c0010 phys.mid: 00000000 phys.lo: dc500000
    | |   |     |         size.hi: 00000000 size.lo: 00004000
    | |   |     |         bus: 60 dev: 0 func: 0 reg: 16
    | |   |     |         type: Mem flags: abs
    | |   |     |   "IOInterruptSpecifiers" = (<1000000007000000>,<0700000000000100>)
    | |   |     |   "class-code" = <ff080100>
    | |   |     |   "IODeviceMemory" = (({"address"=3696230400,"length"=16384}))
    | |   |     |   "IOReportLegendPublic" = Yes
    | |   |     |   "built-in" = <00>
    | |   |     |   "subsystem-vendor-id" = <79110000>
    | |   |     |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"Capability$
    | |   |     |   "pci-aspm-default" = 2
    | |   |     |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   |     |   "IOPCIMSIMode" = Yes
    | |   |     |   "IOInterruptControllers" = ("io-apic-0","IOPCIMessagedInterruptController")
    | |   |     |   "name" = <"pci1179,115">
    | |   |     |   "IOChildIndex" = 1
    | |   |     |   "device-id" = <15010000>
    | |   |     |   "vendor-id" = <79110000>
    | |   |     |   "IOPCIResourced" = Yes
    | |   |     |   "compatible" = <"pci1179,1","pci1179,115","pciclass,010802","PXSX">
    | |   |     |   "IOPCIExpressLinkCapabilities" = 4290627
    | |   |     |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/RP09@1d0000/PXSX@0"
    | |   |     |   "subsystem-id" = <01000000>
    | |   |     |   "revision-id" = <01000000>
    | |   |     |   "IOPCIExpressLinkStatus" = 4163
    | |   |     |   "IOPCIExpressCapabilities" = 2
    | |   |     |   "pcidebug" = "60:0:0"
    | |   |     |   "IOName" = "pci1179,115"
    | |   |     |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IOR$
    | |   |     |   "reg" = 
    | |   |     |     00000000: 00 00 3C 00 00 00 00 00 00 00 00 00 00 00 00 00 ..<.............
    | |   |     |     00000010: 00 00 00 00 10 00 3C 02 00 00 00 00 00 00 00 00 ......<.........
    | |   |     |     00000020: 00 00 00 00 00 40 00 00                         .....@..
    | |   |     | }
    | |   |     | 
    | |   |     +-o HackrNVMeController  <class HackrNVMeController, id 0x1000002ac, registered, ma$
    | |   |       | {
    | |   |       |   "IOClass" = "HackrNVMeController"
    | |   |       |   "IOPolledInterface" = "IONVMeControllerPolledAdapter is not serializable"
    | |   |       |   "IOMaximumSegmentByteCountRead" = 4096
    | |   |       |   "IOReportLegendPublic" = Yes
    | |   |       |   "IOCommandPoolSize" = 127
    | |   |       |   "IOProviderClass" = "IOPCIDevice"
    | |   |       |   "Physical Interconnect Location" = "Internal"
    | |   |       |   "IOMaximumSegmentByteCountWrite" = 4096
    | |   |       |   "IOMaximumSegmentCountRead" = 256
    | |   |       |   "Model Number" = "THNSN5512GPUK NVMe TOSHIBA 512GB"
    | |   |       |   "IOProbeScore" = 8000
    | |   |       |   "IOPowerManagement" = {"DevicePowerState"=3,"CapabilityFlags"=32768,"CurrentP$
    | |   |       |   "IOMaximumSegmentCountWrite" = 256
    | |   |       |   "IOMinimumSaturationByteCount" = 8388608
    | |   |       |   "NVMe Revision Supported" = "1.10"
    | |   |       |   "IOPCIPauseCompatible" = Yes
    | |   |       |   "Serial Number" = "Y6MS11MGT19T"
    | |   |       |   "Physical Interconnect" = "PCI-Express"
    | |   |       |   "Chipset Name" = "SSD Controller"
    | |   |       |   "Controller Characteristics" = {"Preferred IO Size"=131072}
    | |   |       |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |       |   "CFBundleIdentifier" = "com.apple.hack.HackrNVMeFamily"
    | |   |       |   "Vendor Name" = "Apple"
    | |   |       |   "IOMinimumSegmentAlignmentByteCount" = 4
    | |   |       |   "Firmware Revision" = "5KDA4101"
    | |   |       |   "IOPCITunnelCompatible" = Yes
    | |   |       |   "IOReportLegend" = ({"IOReportChannels"=((5644784279684675442,17180000258,"NV$
    | |   |       |   "IOUnitName" = "disk"
    | |   |       |   "IOPCIClassMatch" = "0x0108ff00&0xFFFFFF00"
    | |   |       | }
    | |   |       | 
    | |   |       +-o IONVMeBlockStorageDevice@1  <class IONVMeBlockStorageDevice, id 0x1000002b0, $
    | |   |         | {
    | |   |         |   "IOCFPlugInTypes" = {"AA0FA6F9-C2D6-457F-B10B-59A13253292F"="NVMeSMARTLib.p$
    | |   |         |   "NamespaceUUID" = 11070153548343609344
    | |   |         |   "NamespaceID" = 1
    | |   |         |   "IOUnit" = 1
    | |   |         |   "ThermalThrottlingSupported" = No
    | |   |         |   "IOReportLegend" = ({"IOReportGroupName"="NVMe","IOReportChannels"=((608250$
    | |   |         |   "device-type" = "Generic"
    | |   |         |   "IOReportLegendPublic" = Yes
    | |   |         |   "Protocol Characteristics" = {"Physical Interconnect"="PCI-Express","Physic$
    | |   |         |   "Device Characteristics" = {"Serial Number"="Y6MS11MGT19T","Medium Type"="S$
    | |   |         |   "IOStorageFeatures" = {"Unmap"=Yes,"Priority"=No,"Barrier"=No}
    | |   |         |   "NVMe SMART Capable" = Yes
    | |   |         | }
    | |   |         | 
    | |   |         +-o IOBlockStorageDriver  <class IOBlockStorageDriver, id 0x1000002b1, register$
    | |   |           | {
    | |   |           |   "IOPropertyMatch" = {"device-type"="Generic"}
    | |   |           |   "IOProbeScore" = 0
    | |   |           |   "IOProviderClass" = "IOBlockStorageDevice"
    | |   |           |   "IOClass" = "IOBlockStorageDriver"
    | |   |           |   "CFBundleIdentifier" = "com.apple.iokit.IOStorageFamily"
    | |   |           |   "Statistics" = {"Operations (Write)"=11222,"Latency Time (Write)"=0,"Byte$
    | |   |           |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |           |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |           | }
    | |   |           | 
    | |   |           +-o THNSN5512GPUK NVMe TOSHIBA 512GB Media  <class IOMedia, id 0x1000002b2, r$
    | |   |             | {
    | |   |             |   "Removable" = No
    | |   |             |   "Content" = "GUID_partition_scheme"
    | |   |             |   "Whole" = Yes
    | |   |             |   "Leaf" = No
    | |   |             |   "BSD Name" = "disk0"
    | |   |             |   "Ejectable" = No
    | |   |             |   "Preferred Block Size" = 512
    | |   |             |   "IOMediaIcon" = {"IOBundleResourceFile"="Internal.icns","CFBundleIdenti$
    | |   |             |   "BSD Minor" = 0
    | |   |             |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |             |   "Writable" = Yes
    | |   |             |   "BSD Major" = 1
    | |   |             |   "Size" = 512110190592
    | |   |             |   "IOBusyInterest" = "IOCommand is not serializable"
    | |   |             |   "Open" = Yes
    | |   |             |   "Content Hint" = ""
    | |   |             |   "BSD Unit" = 0
    | |   |             | }
    | |   |             | 
    | |   |             +-o IOMediaBSDClient  <class IOMediaBSDClient, id 0x1000002b3, registered, $
    | |   |             |   {
    | |   |             |     "IOClass" = "IOMediaBSDClient"
    | |   |             |     "IOMatchCategory" = "IOMediaBSDClient"
    | |   |             |     "IOProbeScore" = 30000
    | |   |             |     "IOProviderClass" = "IOMedia"
    | |   |             |     "IOResourceMatch" = "IOBSD"
    | |   |             |     "CFBundleIdentifier" = "com.apple.iokit.IOStorageFamily"
    | |   |             |   }
    | |   |             |   
    | |   |             +-o IOGUIDPartitionScheme  <class IOGUIDPartitionScheme, id 0x1000002b5, !r$
    | |   |               | {
    | |   |               |   "IOProbeScore" = 4000
    | |   |               |   "IOPropertyMatch" = {"Whole"=Yes}
    | |   |               |   "IOMatchCategory" = "IOStorage"
    | |   |               |   "IOClass" = "IOGUIDPartitionScheme"
    | |   |               |   "IOProviderClass" = "IOMedia"
    | |   |               |   "CFBundleIdentifier" = "com.apple.iokit.IOStorageFamily"
    | |   |               |   "Content Mask" = "GUID_partition_scheme"
    | |   |               | }
    | |   |               | 
    | |   |               +-o EFI system partition@1  <class IOMedia, id 0x1000002dd, registered, m$
    | |   |               | | {
    | |   |               | |   "Removable" = No
    | |   |               | |   "Content" = "C12A7328-F81F-11D2-BA4B-00A0C93EC93B"
    | |   |               | |   "Whole" = No
    | |   |               | |   "Leaf" = Yes
    | |   |               | |   "BSD Name" = "disk0s1"
    | |   |               | |   "Ejectable" = No
    | |   |               | |   "Preferred Block Size" = 512
    | |   |               | |   "Base" = 1048576
    | |   |               | |   "BSD Minor" = 1
    | |   |               | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |               | |   "Writable" = Yes
    | |   |               | |   "UUID" = "BA2D2EA5-4C33-4260-8801-4B36C9D64918"
    | |   |               | |   "Partition ID" = 1
    | |   |               | |   "BSD Major" = 1
    | |   |               | |   "Size" = 268435456
    | |   |               | |   "IOBusyInterest" = "IOCommand is not serializable"
    | |   |               | |   "Open" = No
    | |   |               | |   "Content Hint" = "C12A7328-F81F-11D2-BA4B-00A0C93EC93B"
    | |   |               | |   "BSD Unit" = 0
    | |   |               | | }
    | |   |               | | 
    | |   |               | +-o IOMediaBSDClient  <class IOMediaBSDClient, id 0x1000002e6, register$
    | |   |               |     {
    | |   |               |       "IOClass" = "IOMediaBSDClient"
    | |   |               |       "IOMatchCategory" = "IOMediaBSDClient"
    | |   |               |       "IOProbeScore" = 30000
    | |   |               |       "IOProviderClass" = "IOMedia"
    | |   |               |       "IOResourceMatch" = "IOBSD"
    | |   |               |       "CFBundleIdentifier" = "com.apple.iokit.IOStorageFamily"
    | |   |               |     }
    | |   |               |     
    | |   |               +-o Basic data partition@2  <class IOMedia, id 0x1000002df, registered, m$
    | |   |               | | {
    | |   |               | |   "Removable" = No
    | |   |               | |   "Content" = "EBD0A0A2-B9E5-4433-87C0-68B6B72699C7"
    | |   |               | |   "Whole" = No
    | |   |               | |   "Leaf" = Yes
    | |   |               | |   "BSD Name" = "disk0s2"
    | |   |               | |   "Ejectable" = No
    | |   |               | |   "Preferred Block Size" = 512
    | |   |               | |   "Base" = 269484032
    | |   |               | |   "BSD Minor" = 2
    | |   |               | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |               | |   "Writable" = Yes
    | |   |               | |   "UUID" = "E02E8231-F819-4DC9-8E04-74DAECE85BD4"
    | |   |               | |   "Partition ID" = 2
    | |   |               | |   "BSD Major" = 1
    | |   |               | |   "Size" = 137438953472
    | |   |               | |   "IOBusyInterest" = "IOCommand is not serializable"
    | |   |               | |   "Open" = Yes
    | |   |               | |   "Content Hint" = "EBD0A0A2-B9E5-4433-87C0-68B6B72699C7"
    | |   |               | |   "BSD Unit" = 0
    | |   |               | | }
    | |   |               | | 
    | |   |               | +-o IOMediaBSDClient  <class IOMediaBSDClient, id 0x1000002e9, register$
    | |   |               |     {
    | |   |               |       "IOClass" = "IOMediaBSDClient"
    | |   |               |       "IOMatchCategory" = "IOMediaBSDClient"
    | |   |               |       "IOProbeScore" = 30000
    | |   |               |       "IOProviderClass" = "IOMedia"
    | |   |               |       "IOResourceMatch" = "IOBSD"
    | |   |               |       "CFBundleIdentifier" = "com.apple.iokit.IOStorageFamily"
    | |   |               |     }
    | |   |               |     
    | |   |               +-o Basic data partition@3  <class IOMedia, id 0x1000002e0, registered, m$
    | |   |               | | {
    | |   |               | |   "Removable" = No
    | |   |               | |   "Content" = "48465300-0000-11AA-AA11-00306543ECAC"
    | |   |               | |   "Whole" = No
    | |   |               | |   "Leaf" = Yes
    | |   |               | |   "BSD Name" = "disk0s3"
    | |   |               | |   "Ejectable" = No
    | |   |               | |   "Preferred Block Size" = 512
    | |   |               | |   "Base" = 137708437504
    | |   |               | |   "BSD Minor" = 3
    | |   |               | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |               | |   "Writable" = Yes
    | |   |               | |   "UUID" = "04686F22-AE18-44CB-89C4-79516F5E492F"
    | |   |               | |   "Partition ID" = 3
    | |   |               | |   "BSD Major" = 1
    | |   |               | |   "Size" = 373751730176
    | |   |               | |   "IOBusyInterest" = "IOCommand is not serializable"
    | |   |               | |   "Open" = Yes
    | |   |               | |   "Content Hint" = "48465300-0000-11AA-AA11-00306543ECAC"
    | |   |               | |   "BSD Unit" = 0
    | |   |               | | }
    | |   |               | | 
    | |   |               | +-o IOMediaBSDClient  <class IOMediaBSDClient, id 0x1000002ea, register$
    | |   |               |     {
    | |   |               |       "IOClass" = "IOMediaBSDClient"
    | |   |               |       "IOMatchCategory" = "IOMediaBSDClient"
    | |   |               |       "IOProbeScore" = 30000
    | |   |               |       "IOProviderClass" = "IOMedia"
    | |   |               |       "IOResourceMatch" = "IOBSD"
    | |   |               |       "CFBundleIdentifier" = "com.apple.iokit.IOStorageFamily"
    | |   |               |     }
    | |   |               |     
    | |   |               +-o Untitled 4@4  <class IOMedia, id 0x1000002e1, registered, matched, ac$
    | |   |                 | {
    | |   |                 |   "Removable" = No
    | |   |                 |   "Content" = "426F6F74-0000-11AA-AA11-00306543ECAC"
    | |   |                 |   "Whole" = No
    | |   |                 |   "Leaf" = Yes
    | |   |                 |   "BSD Name" = "disk0s4"
    | |   |                 |   "Ejectable" = No
    | |   |                 |   "Preferred Block Size" = 512
    | |   |                 |   "Base" = 511460167680
    | |   |                 |   "BSD Minor" = 4
    | |   |                 |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |                 |   "Writable" = Yes
    | |   |                 |   "UUID" = "C724DB19-C7A3-4466-A276-E1D9AA6114C2"
    | |   |                 |   "Partition ID" = 4
    | |   |                 |   "BSD Major" = 1
    | |   |                 |   "Size" = 650002432
    | |   |                 |   "IOBusyInterest" = "IOCommand is not serializable"
    | |   |                 |   "Open" = No
    | |   |                 |   "Content Hint" = "426F6F74-0000-11AA-AA11-00306543ECAC"
    | |   |                 |   "BSD Unit" = 0
    | |   |                 | }
    | |   |                 | 
    | |   |                 +-o IOMediaBSDClient  <class IOMediaBSDClient, id 0x1000002eb, register$
    | |   |                     {
    | |   |                       "IOClass" = "IOMediaBSDClient"
    | |   |                       "IOMatchCategory" = "IOMediaBSDClient"
    | |   |                       "IOProbeScore" = 30000
    | |   |                       "IOProviderClass" = "IOMedia"
    | |   |                       "IOResourceMatch" = "IOBSD"
    | |   |                       "CFBundleIdentifier" = "com.apple.iokit.IOStorageFamily"
    | |   |                     }
    | |   |                     
    | |   +-o LPCB@1F  <class IOPCIDevice, id 0x1000001f6, registered, matched, active, busy 0 (16 $
    | |   | | {
    | |   | |   "name" = <"pci8086,9d58">
    | |   | |   "compatible" = "pci8086,9cc1"
    | |   | |   "subsystem-vendor-id" = <28100000>
    | |   | |   "IOName" = "pci8086,9d58"
    | |   | |   "reg" = 
    | |   | |     00000000: 00 F8 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00                                           ...
    | |   | |   "device-id" = <589d0000>
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "built-in" = <00>
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "revision-id" = <"!">
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "pcidebug" = "0:31:0"
    | |   | |   "class-code" = <00010600>
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/LPCB@1f0000"
    | |   | |   "subsystem-id" = <5b070000>
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | | }
    | |   | | 
    | |   | +-o AppleLPC  <class AppleLPC, id 0x100000331, registered, matched, active, busy 0 (0 m$
    | |   |     {
    | |   |       "IOProbeScore" = 1000
    | |   |       "CFBundleIdentifier" = "com.apple.driver.AppleLPC"
    | |   |       "IOProviderClass" = "IOPCIDevice"
    | |   |       "IOClass" = "AppleLPC"
    | |   |       "LCTL_Offset" = 80
    | |   |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |       "IONameMatch" = ("pci8086,9cc1","pci8086,9cc2","pci8086,9cc3","pci8086,9cc5","pci$
    | |   |       "IOPowerManagement" = {"CapabilityFlags"=32768,"MaxPowerState"=1,"CurrentPowerSta$
    | |   |       "IONameMatched" = "pci8086,9cc1"
    | |   |     }
    | |   |     
    | |   +-o PPMC@1F,2  <class IOPCIDevice, id 0x100000230, registered, matched, active, busy 0 (3$
    | |   | | {
    | |   | |   "name" = <"pci8086,9d21">
    | |   | |   "subsystem-vendor-id" = <28100000>
    | |   | |   "compatible" = <"pci1028,75b","pci8086,9d21","pciclass,058000","PPMC">
    | |   | |   "IOName" = "pci8086,9d21"
    | |   | |   "reg" = 
    | |   | |     00000000: 00 FA 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00 10 FA 00 02 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000022: 00 00 00 40 00 00                                  ...@..
    | |   | |   "device-id" = <219d0000>
    | |   | |   "assigned-addresses" = 
    | |   | |     00: phys.hi: 8200fa10 phys.mid: 00000000 phys.lo: dc72c000
    | |   | |         size.hi: 00000000 size.lo: 00004000
    | |   | |         bus: 0 dev: 31 func: 2 reg: 16
    | |   | |         type: Mem flags: abs
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "built-in" = <00>
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "revision-id" = <"!">
    | |   | |   "IODeviceMemory" = (({"address"=3698507776,"length"=16384}))
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "pcidebug" = "0:31:2"
    | |   | |   "class-code" = <00800500>
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/PPMC@1f0002"
    | |   | |   "subsystem-id" = <5b070000>
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | | }
    | |   | | 
    | |   | +-o AppleIntelPCHPMC  <class AppleIntelPCHPMC, id 0x10000034d, registered, matched, act$
    | |   |     {
    | |   |       "IOProbeScore" = 0
    | |   |       "CFBundleIdentifier" = "com.apple.driver.AppleIntelPCHPMC"
    | |   |       "IOProviderClass" = "IOPCIDevice"
    | |   |       "IOClass" = "AppleIntelPCHPMC"
    | |   |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |       "IONameMatch" = ("pci8086,a121","pci8086,9d21")
    | |   |       "IOPowerManagement" = {"CapabilityFlags"=32768,"MaxPowerState"=1,"CurrentPowerSta$
    | |   |       "IONameMatched" = "pci8086,9d21"
    | |   |     }
    | |   |     
    | |   +-o HDEF@1F,3  <class IOPCIDevice, id 0x10000024e, registered, matched, active, busy 0 (4$
    | |   | | {
    | |   | |   "assigned-addresses" = 
    | |   | |     00: phys.hi: 8200fb10 phys.mid: 0000007f phys.lo: 91028000
    | |   | |         size.hi: 00000000 size.lo: 00004000
    | |   | |         bus: 0 dev: 31 func: 3 reg: 16
    | |   | |         type: Mem flags: abs
    | |   | |     01: phys.hi: 8200fb20 phys.mid: 0000007f phys.lo: 91000000
    | |   | |         size.hi: 00000000 size.lo: 00010000
    | |   | |         bus: 0 dev: 31 func: 3 reg: 32
    | |   | |         type: Mem flags: abs
    | |   | |   "IOInterruptSpecifiers" = (<1000000007000000>,<0400000000000100>)
    | |   | |   "class-code" = <80030400>
    | |   | |   "IODeviceMemory" = (({"address"=547893706752,"length"=16384}),({"address"=547893542$
    | |   | |   "IOReportLegendPublic" = Yes
    | |   | |   "PinConfigurations" = 
    | |   | |     00000000: 60 01 A6 90 F0 11 11 41 20 01 17 90 F0 11 11 41 F0 `......A ......A.
    | |   | |     00000011: 11 11 41 F0 11 11 41 F0 11 11 41 01 00 70 40 F0 11 ..A...A...A..p@..
    | |   | |     00000022: 11 41 30 10 21 02                                  .A0.!.
    | |   | |   "subsystem-vendor-id" = <28100000>
    | |   | |   "IOPowerManagement" = {"ChildrenPowerState"=2,"CurrentPowerState"=2,"CapabilityFlag$
    | |   | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |   | |   "built-in" = <00>
    | |   | |   "MaximumBootBeepVolume" = <00>
    | |   | |   "IOPCIMSIMode" = Yes
    | |   | |   "IOInterruptControllers" = ("io-apic-0","IOPCIMessagedInterruptController")
    | |   | |   "name" = <"pci8086,9d71">
    | |   | |   "vendor-id" = <86800000>
    | |   | |   "device-id" = <719d0000>
    | |   | |   "acpi-pmcap-offset" = 80
    | |   | |   "layout-id" = <0d000000>
    | |   | |   "IOPCIResourced" = Yes
    | |   | |   "compatible" = <"pci1028,75b","pci8086,9d71","pciclass,040380","HDEF">
    | |   | |   "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/HDEF@1f0003"
    | |   | |   "subsystem-id" = <5b070000>
    | |   | |   "revision-id" = <"!">
    | |   | |   "pcidebug" = "0:31:3"
    | |   | |   "IOName" = "pci8086,9d71"
    | |   | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IORepor$
    | |   | |   "reg" = 
    | |   | |     00000000: 00 FB 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000011: 00 00 00 10 FB 00 02 00 00 00 00 00 00 00 00 00 00 .................
    | |   | |     00000022: 00 00 00 40 00 00 20 FB 00 02 00 00 00 00 00 00 00 ...@.. ..........
    | |   | |     00000033: 00 00 00 00 00 00 00 01 00                         .........
    | |   | | }
    | |   | | 
    | |   | +-o AppleHDAController@1F,3  <class AppleHDAController, id 0x100000338, registered, mat$
    | |   |   | {
    | |   |   |   "IOClass" = "AppleHDAController"
    | |   |   |   "CFBundleIdentifier" = "com.apple.driver.AppleHDAController"
    | |   |   |   "IOProviderClass" = "IOPCIDevice"
    | |   |   |   "DPAudioDeviceExclusion" = ({"ManufacturerID"=1552,"ProductID"=10130})
    | |   |   |   "IOPCIClassMatch" = "0x04010000&0xFFFD0000"
    | |   |   |   "DPAlwaysDisplayRouting" = (3,33,35,88)
    | |   |   |   "HighFIFOLimitSupport" = ()
    | |   |   |   "IOProbeScore" = 1
    | |   |   |   "CodecAddressFilterArray" = ({"CodecAddressMask"=<01000000>,"PCIVendorDeviceID"=2$
    | |   |   |   "OutputLowPower" = Yes
    | |   |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   |   "IOPowerManagement" = {"ChildrenPowerState"=2,"DevicePowerState"=2,"CurrentPowerS$
    | |   |   |   "RequireMaxBusStall" = ({"Layouts"=(),"MaxBusStall"=15000})
    | |   |   |   "InputLowPower" = No
    | |   |   |   "HDAControllerIndex" = 0
    | |   |   |   "status-mask" = 5
    | |   |   |   "HwFactoryPrefixTranslation" = ({"LayoutID"=78,"StandInDID"=43568,"SourceDID"=435$
    | |   |   |   "CodecList" = ({"RevisionID"=1048578,"VendorProductID"=283902550})
    | |   |   |   "IOHDAClockStop" = Yes
    | |   |   | }
    | |   |   | 
    | |   |   +-o IOHDACodecDevice@1F,3,0  <class IOHDACodecDevice, id 0x10000035b, registered, mat$
    | |   |     | {
    | |   |     |   "IOHDACodecVendorID" = 283902550
    | |   |     |   "IOHDACodecRevisionID" = 1048578
    | |   |     |   "IOHDACodecAddress" = 0
    | |   |     | }
    | |   |     | 
    | |   |     +-o IOHDACodecDriver  <class IOHDACodecDriver, id 0x10000035f, !registered, !matche$
    | |   |       | {
    | |   |       |   "IOClass" = "IOHDACodecDriver"
    | |   |       |   "IOProviderClass" = "IOHDACodecDevice"
    | |   |       |   "IOProbeScore" = 0
    | |   |       |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |       |   "CFBundleIdentifier" = "com.apple.iokit.IOHDAFamily"
    | |   |       | }
    | |   |       | 
    | |   |       +-o IOHDACodecFunction@1F,3,0,1  <class IOHDACodecFunction, id 0x100000361, regis$
    | |   |         | {
    | |   |         |   "IOHDACodecFunctionGroupType" = 1
    | |   |         |   "IOHDACodecFunctionSubsystemID" = 271058779
    | |   |         | }
    | |   |         | 
    | |   |         +-o AppleHDACodecGeneric  <class AppleHDACodecGeneric, id 0x100000362, register$
    | |   |         | | {
    | |   |         | |   "IOClass" = "AppleHDACodecGeneric"
    | |   |         | |   "IOProviderClass" = "IOHDACodecFunction"
    | |   |         | |   "IOProbeScore" = 1
    | |   |         | |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |         | |   "IOHDACodecFunctionGroupType" = 1
    | |   |         | |   "CFBundleIdentifier" = "com.apple.driver.AppleHDA"
    | |   |         | | }
    | |   |         | | 
    | |   |         | +-o AppleHDADriver  <class AppleHDADriver, id 0x100000383, !registered, !matc$
    | |   |         |     {
    | |   |         |       "IOProbeScore" = 0
    | |   |         |       "CFBundleIdentifier" = "com.apple.driver.AppleHDA"
    | |   |         |       "IOProviderClass" = "AppleHDACodec"
    | |   |         |       "IOClass" = "AppleHDADriver"
    | |   |         |       "SystemSpecificSampleOffsetPad" = ({"SampleOffsetPad"=260,"LayoutID"=8}$
    | |   |         |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |         |       "SampleOffsetPad" = 0
    | |   |         |       "OutputSampleLatency" = 0
    | |   |         |       "IOAudioDeviceModelID" = "AppleHDA:13"
    | |   |         |       "MultiDisplayPorts" = (32,35,66)
    | |   |         |       "InputSampleLatency" = 0
    | |   |         |     }
    | |   |         |     
    | |   |         +-o CodecCommander  <class CodecCommander, id 0x100000363, registered, matched,$
    | |   |             {
    | |   |               "IOProbeScore" = 0
    | |   |               "CFBundleIdentifier" = "org.tw.CodecCommander"
    | |   |               "IOMatchCategory" = "CodecCommander"
    | |   |               "IOClass" = "CodecCommander"
    | |   |               "IOProviderClass" = "IOHDACodecFunction"
    | |   |               "IOHDACodecVendorID" = 283902550
    | |   |               "IOHDACodecAddress" = 0
    | |   |               "IOUserClientClass" = "CodecCommanderClient"
    | |   |               "IOPowerManagement" = {"CapabilityFlags"=32768,"MaxPowerState"=2,"Current$
    | |   |               "Codec Profile" = {"Realtek ALC3246"={"Send Delay"=10,"Custom Commands"=($
    | |   |               "IOHDACodecFunctionGroupType" = 1
    | |   |             }
    | |   |             
    | |   +-o SBUS@1F,4  <class IOPCIDevice, id 0x100000231, registered, matched, active, busy 0 (2$
    | |       {
    | |         "assigned-addresses" = 
    | |           00: phys.hi: 8200fc10 phys.mid: 0000007f phys.lo: 91030000
    | |               size.hi: 00000000 size.lo: 00000100
    | |               bus: 0 dev: 31 func: 4 reg: 16
    | |               type: Mem flags: abs
    | |           01: phys.hi: 8100fc20 phys.mid: 00000000 phys.lo: 0000f040
    | |               size.hi: 00000000 size.lo: 00000020
    | |               bus: 0 dev: 31 func: 4 reg: 32
    | |               type: I/O flags: abs
    | |         "IOInterruptSpecifiers" = (<1000000007000000>)
    | |         "IODeviceMemory" = (({"address"=547893739520,"length"=256}),"IOSubMemoryDescriptor $
    | |         "class-code" = <00050c00>
    | |         "IOPowerManagement" = {"CapabilityFlags"=258,"CurrentPowerState"=2,"ChildProxyPower$
    | |         "subsystem-vendor-id" = <28100000>
    | |         "built-in" = <00>
    | |         "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |         "IOInterruptControllers" = ("io-apic-0")
    | |         "name" = <"pci8086,9d23">
    | |         "vendor-id" = <86800000>
    | |         "device-id" = <239d0000>
    | |         "IOPCIResourced" = Yes
    | |         "compatible" = <"pci1028,75b","pci8086,9d23","pciclass,0c0500","SBUS">
    | |         "acpi-path" = "IOACPIPlane:/_SB/PCI0@0/SBUS@1f0004"
    | |         "subsystem-id" = <5b070000>
    | |         "revision-id" = <"!">
    | |         "pcidebug" = "0:31:4"
    | |         "IOName" = "pci8086,9d23"
    | |         "reg" = 
    | |           00000000: 00 FC 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 .................
    | |           00000011: 00 00 00 10 FC 00 02 00 00 00 00 00 00 00 00 00 00 .................
    | |           00000022: 00 00 00 01 00 00 20 FC 00 01 00 00 00 00 00 00 00 ...... ..........
    | |           00000033: 00 00 00 00 00 20 00 00 00                         ..... ...
    | |       }
    | |       
    | +-o FWHD  <class IOACPIPlatformDevice, id 0x100000152, registered, matched, active, busy 0 (0$
    | |   {
    | |     "name" = <"INT0800">
    | |     "_STA" = 18446744073709551615
    | |     "IODeviceMemory" = (({"address"=4278190080,"length"=16777216}))
    | |   }
    | |   
    | +-o HPET  <class IOACPIPlatformDevice, id 0x100000153, registered, matched, active, busy 0 (0$
    | | | {
    | | |   "_STA" = 15
    | | |   "IODeviceMemory" = (({"address"=4275044352,"length"=1024}))
    | | |   "_UID" = "0"
    | | |   "IOInterruptControllers" = ("io-apic-0","io-apic-0","io-apic-0","io-apic-0")
    | | |   "IOInterruptSpecifiers" = (<0200000000000000>,<0800000000000000>,<0b00000000000000>,<0f$
    | | |   "name" = <"PNP0103">
    | | | }
    | | | 
    | | +-o AppleHPET  <class AppleHPET, id 0x100000266, !registered, !matched, active, busy 0, ret$
    | |     {
    | |       "IOProbeScore" = 0
    | |       "CFBundleIdentifier" = "com.apple.driver.AppleHPET"
    | |       "IOProviderClass" = "IOACPIPlatformDevice"
    | |       "IOClass" = "AppleHPET"
    | |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |       "IONameMatch" = "PNP0103"
    | |       "IONameMatched" = "PNP0103"
    | |     }
    | |     
    | +-o IPIC  <class IOACPIPlatformDevice, id 0x100000154, registered, matched, active, busy 0 (0$
    | |   {
    | |     "name" = <"PNP0000">
    | |     "_STA" = 18446744073709551615
    | |     "IODeviceMemory" = (({"address"=32,"length"=2}),({"address"=36,"length"=2}),({"address"$
    | |   }
    | |   
    | +-o LDRC  <class IOACPIPlatformDevice, id 0x100000155, registered, matched, active, busy 0 (0$
    | |   {
    | |     "_STA" = 18446744073709551615
    | |     "_UID" = "2"
    | |     "IODeviceMemory" = (({"address"=46,"length"=2}),({"address"=78,"length"=2}),({"address"$
    | |     "name" = <"PNP0C02">
    | |   }
    | |   
    | +-o RTC  <class IOACPIPlatformDevice, id 0x100000156, registered, matched, active, busy 0 (11$
    | | | {
    | | |   "IODeviceMemory" = (({"address"=112,"length"=2}))
    | | |   "_STA" = 18446744073709551615
    | | |   "IOInterruptSpecifiers" = (<0400000000000000>)
    | | |   "acpi-wake-type" = 4
    | | |   "name" = <"PNP0B00">
    | | |   "IOInterruptControllers" = ("ACPIEventController")
    | | | }
    | | | 
    | | +-o AppleRTC  <class AppleRTC, id 0x100000272, registered, matched, active, busy 0 (0 ms), $
    | |     {
    | |       "IOProbeScore" = 0
    | |       "CFBundleIdentifier" = "com.apple.driver.AppleRTC"
    | |       "IOProviderClass" = "IOACPIPlatformDevice"
    | |       "IOClass" = "AppleRTC"
    | |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |       "IOPlatformWakeAction" = 10000
    | |       "IONameMatch" = "PNP0B00"
    | |       "IOPowerManagement" = {"CapabilityFlags"=0,"MaxPowerState"=2,"CurrentPowerState"=2}
    | |       "IONameMatched" = "PNP0B00"
    | |     }
    | |     
    | +-o TIMR  <class IOACPIPlatformDevice, id 0x100000157, registered, matched, active, busy 0 (0$
    | |   {
    | |     "name" = <"PNP0100">
    | |     "_STA" = 18446744073709551615
    | |     "IODeviceMemory" = (({"address"=64,"length"=4}),({"address"=80,"length"=4}))
    | |   }
    | |   
    | +-o CWDT  <class IOACPIPlatformDevice, id 0x100000158, registered, matched, active, busy 0 (1$
    | |   {
    | |     "_STA" = 15
    | |     "IODeviceMemory" = (({"address"=6228,"length"=4}))
    | |     "name" = <"INT3F0D">
    | |     "compatible" = <"PNP0C02">
    | |   }
    | |   
    | +-o ECDV  <class IOACPIPlatformDevice, id 0x100000159, registered, matched, active, busy 0 (2$
    | | | {
    | | |   "IODeviceMemory" = (({"address"=2352,"length"=1}),({"address"=2356,"length"=1}))
    | | |   "_UID" = "0"
    | | |   "IOReportLegendPublic" = Yes
    | | |   "IOInterruptControllers" = ("ACPIEventController")
    | | |   "_STA" = 15
    | | |   "IOInterruptSpecifiers" = (<1900000000000000>)
    | | |   "name" = <"PNP0C09">
    | | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IOReportCha$
    | | | }
    | | | 
    | | +-o AppleACPIEC  <class AppleACPIEC, id 0x100000267, !registered, !matched, active, busy 0,$
    | |     {
    | |       "IOProbeScore" = 0
    | |       "CFBundleIdentifier" = "com.apple.driver.AppleACPIEC"
    | |       "IOProviderClass" = "IOACPIPlatformDevice"
    | |       "IOClass" = "AppleACPIEC"
    | |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |       "Statistics" = {"OBFSciTimeout"=0,"SpuriousQuery"=0,"CommandCount"=2289,"MaxLatency"=$
    | |       "IONameMatch" = ("PNP0C09","boot-ec")
    | |       "IONameMatched" = "PNP0C09"
    | |     }
    | |     
    | +-o GEN1  <class IOACPIPlatformDevice, id 0x10000015a, registered, matched, active, busy 0 (0$
    | |   {
    | |     "_UID" = "GEN1"
    | |     "_STA" = 15
    | |     "name" = <"INT3403">
    | |   }
    | |   
    | +-o SEN1  <class IOACPIPlatformDevice, id 0x10000015b, registered, matched, active, busy 0 (0$
    | |   {
    | |     "_UID" = "SEN1"
    | |     "_STA" = 15
    | |     "name" = <"INT3403">
    | |   }
    | |   
    | +-o SEN2  <class IOACPIPlatformDevice, id 0x10000015c, registered, matched, active, busy 0 (0$
    | |   {
    | |     "_UID" = "SEN2"
    | |     "_STA" = 15
    | |     "name" = <"INT3403">
    | |   }
    | |   
    | +-o PS2K  <class IOACPIPlatformDevice, id 0x10000015d, registered, matched, active, busy 0 (9$
    | | | {
    | | |   "_STA" = 15
    | | |   "IODeviceMemory" = (({"address"=96,"length"=1}),({"address"=100,"length"=1}))
    | | |   "name" = <"DLLK075B">
    | | |   "IOInterruptControllers" = ("io-apic-0")
    | | |   "IOInterruptSpecifiers" = (<0100000000000000>)
    | | |   "compatible" = <"PNP0303">
    | | | }
    | | | 
    | | +-o ps2controller  <class AppleACPIPS2Nub, id 0x100000278, registered, matched, active, bus$
    | |   | {
    | |   |   "IOProbeScore" = 0
    | |   |   "CFBundleIdentifier" = "org.rehabman.voodoo.driver.PS2Controller"
    | |   |   "IOProviderClass" = "IOACPIPlatformDevice"
    | |   |   "IOClass" = "AppleACPIPS2Nub"
    | |   |   "MouseNameMatch" = ("PNP0F03","PNP0F0B","PNP0F0E","PNP0F13")
    | |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   "IONameMatch" = ("PNP0303","PNP030B")
    | |   |   "IOPowerManagement" = {"ChildrenPowerState"=1,"CapabilityFlags"=2,"CurrentPowerState"$
    | |   |   "IONameMatched" = "PNP0303"
    | |   |   "IOInterruptControllers" = ("io-apic-0","io-apic-0")
    | |   |   "IOInterruptSpecifiers" = (<0100000000000000>,<0c00000000000000>)
    | |   | }
    | |   | 
    | |   +-o ApplePS2Controller  <class ApplePS2Controller, id 0x10000027a, registered, matched, a$
    | |     | {
    | |     |   "IOClass" = "ApplePS2Controller"
    | |     |   "CFBundleIdentifier" = "org.rehabman.voodoo.driver.PS2Controller"
    | |     |   "IOProviderClass" = "IOPlatformDevice"
    | |     |   "RM,Build" = "Debug-"
    | |     |   "IOPowerManagement" = {"CapabilityFlags"=32768,"MaxPowerState"=2,"CurrentPowerState$
    | |     |   "IOProbeScore" = 0
    | |     |   "IONameMatch" = "ps2controller"
    | |     |   "Merged Configuration" = {"WakeDelay"=10,"MouseWakeFirst"=No}
    | |     |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |     |   "MouseWakeFirst" = No
    | |     |   "WakeDelay" = 10
    | |     |   "Platform Profile" = {"Default"={"WakeDelay"=10,"MouseWakeFirst"=No},"HPQOEM"={"17A$
    | |     |   "IONameMatched" = "ps2controller"
    | |     |   "RM,Version" = "org.rehabman.voodoo.driver.PS2Controller 1.8.25"
    | |     | }
    | |     | 
    | |     +-o ApplePS2KeyboardDevice  <class ApplePS2KeyboardDevice, id 0x1000002b9, registered, $
    | |     | | {
    | |     | | }
    | |     | | 
    | |     | +-o ApplePS2Keyboard  <class ApplePS2Keyboard, id 0x1000002bb, registered, matched, a$
    | |     |   | {
    | |     |   |   "ActionSwipeRight" = "37 d, 1e d, 1e u, 37 u"
    | |     |   |   "ActionSwipe4FingersRight" = "3b d, 7b d, 7b u, 3b u"
    | |     |   |   "HIDResetPointer" = Yes
    | |     |   |   "Action4FingersPinch" = "3b d, 37 d, 1a d, 1a u, 37 u, 3b u"
    | |     |   |   "ActionSwipeRightFromEdge" = "3b d, 37 d, 19 d, 19 u, 37 u, 3b u"
    | |     |   |   "HIDKind" = 1
    | |     |   |   "ActionZoomOut" = ""
    | |     |   |   "HIDVirtualDevice" = No
    | |     |   |   "ActionSwipeLeft" = "37 d, 21 d, 21 u, 37 u"
    | |     |   |   "Product" = "Keyboard"
    | |     |   |   "Transport" = "PS2"
    | |     |   |   "Action3FingersTap" = "3b d, 37 d, 2 d, 2 u, 37 u, 3b u"
    | |     |   |   "HIDKeyboardSupportedModifiers" = 0
    | |     |   |   "HIDDeviceEventID" = 699
    | |     |   |   "Platform Profile" = {"DELL"={"WN09"={"Breakless PS2"=("e01b","e008","e01e","e0$
    | |     |   |   "Action4FingersTap" = "3b d, 37 d, 2 d, 2 u, 37 u, 3b u"
    | |     |   |   "ActionZoomIn" = ""
    | |     |   |   "HIDInterfaceID" = 2
    | |     |   |   "RM,deliverNotifications" = Yes
    | |     |   |   "Make Application key into Apple Fn key" = No
    | |     |   |   "Action4FingersSpread" = "3b d, 37 d, 1c d, 1c u, 37 u, 3b u"
    | |     |   |   "ActionSwipeDown" = "3b d, 37 d, 7d d, 7d u, 37 u, 3b u"
    | |     |   |   "Merged Configuration" = {"ActionZoomOut"="","Use ISO layout keyboard"=No,"Acti$
    | |     |   |   "Action3FingersSpread" = "3b d, 37 d, 1c d, 1c u, 37 u, 3b u"
    | |     |   |   "Action3FingersPinch" = "3b d, 37 d, 1a d, 1a u, 37 u, 3b u"
    | |     |   |   "HIDSubinterfaceID" = 3
    | |     |   |   "HIDF12EjectDelay" = 250
    | |     |   |   "HIDKeyboardCapsLockDoesLock" = No
    | |     |   |   "Swap command and option" = Yes
    | |     |   |   "Swap capslock and left control" = No
    | |     |   |   "CFBundleIdentifier" = "org.rehabman.voodoo.driver.PS2Keyboard"
    | |     |   |   "ActionSwipe4FingersDown" = "37 d, 2e d, 2e u, 37 u"
    | |     |   |   "Make Application key into right windows" = Yes
    | |     |   |   "IOProviderClass" = "ApplePS2KeyboardDevice"
    | |     |   |   "LogScanCodes" = 0
    | |     |   |   "HIDKeyboardKeysDefined" = Yes
    | |     |   |   "HIDKeyMapping" = 
    | |     |   |     00000000: 00 00 0B 01 01 38 02 01 3B 03 01 3A 04 01 37 05 .....8..;..:..7.
    | |     |   |     00000010: 15 52 41 4C 53 54 55 45 58 57 56 5B 5C 43 4B 51 .RALSTUEXWV[\CKQ
    | |     |   |     00000020: 7B 7D 7E 7C 4E 59 06 01 72 07 01 3F 09 01 3C 0A {}~|NY..r..?..<.
    | |     |   |     00000030: 01 3E 0B 01 3D 0C 01 36 A2 0D 00 61 00 41 00 01 .>..=..6...a.A..
    | |     |   |     00000040: 00 01 00 CA 00 C7 00 01 00 01 0D 00 73 00 53 00 ............s.S.
    | |     |   |     00000050: 13 00 13 00 FB 00 A7 00 13 00 13 0D 00 64 00 44 .............d.D
    | |     |   |     00000060: 00 04 00 04 01 44 01 B6 00 04 00 04 0D 00 66 00 .....D........f.
    | |     |   |     00000070: 46 00 06 00 06 00 A6 01 AC 00 06 00 06 0D 00 68 F..............h
    | |     |   |     00000080: 00 48 00 08 00 08 00 E3 00 EB 00 00 18 00 0D 00 .H..............
    | |     |   |     00000090: 67 00 47 00 07 00 07 00 F1 00 E1 00 07 00 07 0D g.G.............
    | |     |   |     000000A0: 00 7A 00 5A 00 1A 00 1A 00 CF 01 57 00 1A 00 1A .z.Z.......W....
    | |     |   |     000000B0: 0D 00 78 00 58 00 18 00 18 01 B4 01 CE 00 18 00 ..x.X...........
    | |     |   |     000000C0: 18 0D 00 63 00 43 00 03 00 03 01 E3 01 D3 00 03 ...c.C..........
    | |     |   |     000000D0: 00 03 0D 00 76 00 56 00 16 00 16 01 D6 01 E0 00 ....v.V.........
    | |     |   |     000000E0: 16 00 16 02 00 3C 00 3E 0D 00 62 00 42 00 02 00 .....<.>..b.B...
    | |     |   |     000000F0: 02 01 E5 01 F2 00 02 00 02 0D 00 71 00 51 00 11 ...........q.Q..
    | |     |   |     00000100: 00 11 00 FA 00 EA 00 11 00 11 0D 00 77 00 57 00 ............w.W.
    | |     |   |     00000110: 17 00 17 01 C8 01 C7 00 17 00 17 0D 00 65 00 45 .............e.E
    | |     |   |     00000120: 00 05 00 05 00 C2 00 C5 00 05 00 05 0D 00 72 00 ..............r.
    | |     |   |     00000130: 52 00 12 00 12 01 E2 01 D2 00 12 00 12 0D 00 79 R..............y
    | |     |   |     00000140: 00 59 00 19 00 19 00 A5 01 DB 00 19 00 19 0D 00 .Y..............
    | |     |   |     00000150: 74 00 54 00 14 00 14 01 E4 01 D4 00 14 00 14 0A t.T.............
    | |     |   |     00000160: 00 31 00 21 01 AD 00 A1 0E 00 32 00 40 00 32 00 .1.!......2.@.2.
    | |     |   |     00000170: 00 00 B2 00 B3 00 00 00 00 0A 00 33 00 23 00 A3 ...........3.#..
    | |     |   |     00000180: 01 BA 0A 00 34 00 24 00 A2 00 A8 0E 00 36 00 5E ....4.$......6.^
    | |     |   |     00000190: 00 36 00 1E 00 B6 00 C3 00 1E 00 1E 0A 00 35 00 .6............5.
    | |     |   |     000001A0: 25 01 A5 00 BD 0A 00 3D 00 2B 01 B9 01 B1 0A 00 %......=.+......
    | |     |   |     000001B0: 39 00 28 00 AC 00 AB 0A 00 37 00 26 01 B0 01 AB 9.(......7.&....
    | |     |   |     000001C0: 0E 00 2D 00 5F 00 1F 00 1F 00 B1 00 D0 00 1F 00 ..-._...........
    | |     |   |     000001D0: 1F 0A 00 38 00 2A 00 B7 00 B4 0A 00 30 00 29 00 ...8.*......0.).
    | |     |   |     000001E0: AD 00 BB 0E 00 5D 00 7D 00 1D 00 1D 00 27 00 BA .....].}.....'..
    | |     |   |     000001F0: 00 1D 00 1D 0D 00 6F 00 4F 00 0F 00 0F 00 F9 00 ......o.O.......
    | |     |   |     00000200: E9 00 0F 00 0F 0D 00 75 00 55 00 15 00 15 00 C8 .......u.U......
    | |     |   |     00000210: 00 CD 00 15 00 15 0E 00 5B 00 7B 00 1B 00 1B 00 ........[.{.....
    | |     |   |     00000220: 60 00 AA 00 1B 00 1B 0D 00 69 00 49 00 09 00 09 `........i.I....
    | |     |   |     00000230: 00 C1 00 F5 00 09 00 09 0D 00 70 00 50 00 10 00 ..........p.P...
    | |     |   |     00000240: 10 01 70 01 50 00 10 00 10 10 00 0D 00 03 0D 00 ..p.P...........
    | |     |   |     00000250: 6C 00 4C 00 0C 00 0C 00 F8 00 E8 00 0C 00 0C 0D l.L.............
    | |     |   |     00000260: 00 6A 00 4A 00 0A 00 0A 00 C6 00 AE 00 0A 00 0A .j.J............
    | |     |   |     00000270: 0A 00 27 00 22 00 A9 01 AE 0D 00 6B 00 4B 00 0B ..'."......k.K..
    | |     |   |     00000280: 00 0B 00 CE 00 AF 00 0B 00 0B 0A 00 3B 00 3A 01 ............;.:.
    | |     |   |     00000290: B2 01 A2 0E 00 5C 00 7C 00 1C 00 1C 00 E3 00 EB .....\.|........
    | |     |   |     000002A0: 00 1C 00 1C 0A 00 2C 00 3C 00 CB 01 A3 0A 00 2F ......,.<....../
    | |     |   |     000002B0: 00 3F 01 B8 00 BF 0D 00 6E 00 4E 00 0E 00 0E 00 .?......n.N.....
    | |     |   |     000002C0: C4 01 AF 00 0E 00 0E 0D 00 6D 00 4D 00 0D 00 0D .........m.M....
    | |     |   |     000002D0: 01 6D 01 D8 00 0D 00 0D 0A 00 2E 00 3E 00 BC 01 .m..........>...
    | |     |   |     000002E0: B3 02 00 09 00 19 0C 00 20 00 00 00 80 00 00 0A ........ .......
    | |     |   |     000002F0: 00 60 00 7E 00 60 01 BB 02 00 7F 00 08 FF 02 00 .`.~.`..........
    | |     |   |     00000300: 1B 00 7E FF FF FF FF FF FF FF FF FF FF 00 FE 36 ..~............6
    | |     |   |     00000310: 00 00 2E FF 00 00 2A FF 00 00 2B FF 00 00 1B FF ......*...+.....
    | |     |   |     00000320: FF FF 0E 00 2F 00 5C 00 2F 00 1C 00 2F 00 5C 00 ..../.\./.../.\.
    | |     |   |     00000330: 00 0A 00 00 00 0D FF 00 00 2D 00 FE 37 00 FE 38 .........-..7..8
    | |     |   |     00000340: 0E 00 3D 00 7C 00 3D 00 1C 00 3D 00 7C 00 00 18 ..=.|.=...=.|...
    | |     |   |     00000350: 46 00 00 30 00 00 31 00 00 32 00 00 33 00 00 34 F..0..1..2..3..4
    | |     |   |     00000360: 00 00 35 00 00 36 00 00 37 00 FE 39 00 00 38 00 ..5..6..7..9..8.
    | |     |   |     00000370: 00 39 FF FF FF 00 FE 24 00 FE 25 00 FE 26 00 FE .9.....$..%..&..
    | |     |   |     00000380: 22 00 FE 27 00 FE 28 FF 00 FE 2A FF 00 FE 32 00 "..'..(...*...2.
    | |     |   |     00000390: FE 35 00 FE 33 FF 00 FE 29 FF 00 FE 2B FF 00 FE .5..3...)...+...
    | |     |   |     000003A0: 34 FF 00 FE 2E 00 FE 30 00 FE 2D 00 FE 23 00 FE 4......0..-..#..
    | |     |   |     000003B0: 2F 00 FE 21 00 FE 31 00 FE 20 00 01 AC 00 01 AE /..!..1.. ......
    | |     |   |     000003C0: 00 01 AF 00 01 AD 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     000003D0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     000003E0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     000003F0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     00000400: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     00000410: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     00000420: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 11 ................
    | |     |   |     00000430: 02 FF 04 00 31 02 FF 04 00 32 02 FF 04 00 33 02 ....1....2....3.
    | |     |   |     00000440: FF 04 00 34 02 FF 04 00 35 02 FF 04 00 36 02 FF ...4....5....6..
    | |     |   |     00000450: 04 00 37 02 FF 04 00 38 02 FF 04 00 39 02 FF 04 ..7....8....9...
    | |     |   |     00000460: 00 30 02 FF 04 00 2D 02 FF 04 00 3D 02 FF 04 00 .0....-....=....
    | |     |   |     00000470: 70 02 FF 04 00 5D 02 FF 04 00 5B 03 FF 04 FF 01 p....]....[.....
    | |     |   |     00000480: 00 5B 03 FF 04 FF 01 00 5D 0E 04 39 05 72 06 7F .[......]..9.r..
    | |     |   |     00000490: 07 4A 00 48 01 49 0A 47 0F 70 10 34 11 42 12 4D .J.H.I.G.p.4.B.M
    | |     |   |     000004A0: 02 90 03 91 0E 92                               ......
    | |     |   |   "SleepPressTime" = 0
    | |     |   |   "IOClass" = "ApplePS2Keyboard"
    | |     |   |   "ActionSwipe4FingersLeft" = "3b d, 7c d, 7c u, 3b u"
    | |     |   |   "Make right modifier keys into Hangul and Hanja" = No
    | |     |   |   "RM,Version" = "org.rehabman.voodoo.driver.PS2Keyboard 1.8.25"
    | |     |   |   "ActionSwipe4FingersUp" = "67 d, 67 u"
    | |     |   |   "RM,Build" = "Debug-"
    | |     |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |     |   |   "IOProbeScore" = 0
    | |     |   |   "ActionSwipeUp" = "3b d, 7e d, 7e u, 3b u"
    | |     |   |   "Use ISO layout keyboard" = No
    | |     |   |   "ActionSwipeLeftFromEdge" = "3b d, 37 d, 1d d, 1d u, 37 u, 3b u"
    | |     |   | }
    | |     |   | 
    | |     |   +-o IOHIDKeyboardEventDevice  <class IOHIDKeyboardEventDevice, id 0x1000002dc, regi$
    | |     |   | | {
    | |     |   | |   "Transport" = "PS2"
    | |     |   | |   "HIDDefaultBehavior" = Yes
    | |     |   | |   "Product" = "Keyboard"
    | |     |   | |   "Manufacturer" = "Apple"
    | |     |   | |   "MaxInputReportSize" = 14
    | |     |   | |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=6})
    | |     |   | |   "MaxOutputReportSize" = 1
    | |     |   | |   "IOUserClientClass" = "IOHIDLibUserClient"
    | |     |   | |   "ReportDescriptor" = 
    | |     |   | |     00000000: 05 01 09 06 A1 01 05 07 19 E0 29 E7 15 00 25 01 ..........)...%.
    | |     |   | |     00000010: 75 01 95 08 81 02 95 01 75 08 81 01 95 02 75 01 u.......u.....u.
    | |     |   | |     00000020: 05 08 19 01 29 02 91 02 95 01 75 06 91 01 95 06 ....).....u.....
    | |     |   | |     00000030: 75 08 15 00 26 FF 00 05 07 19 00 29 FF 81 00 05 u...&......)....
    | |     |   | |     00000040: 0C 19 00 2A FF 00 95 06 75 08 15 00 26 FF 00 81 ...*....u...&...
    | |     |   | |     00000050: 00 C0                                           ..
    | |     |   | |   "IOCFPlugInTypes" = {"7DDEECA8-A7B4-11DA-8A0E-0014519758EF"="IOHIDFamily.kext$
    | |     |   | |   "VendorID" = 1452
    | |     |   | |   "HIDCompatibilityInterface" = Yes
    | |     |   | |   "PrimaryUsage" = 6
    | |     |   | |   "ProductID" = 65535
    | |     |   | |   "Elements" = ({"ReportID"=0,"ElementCookie"=1,"CollectionType"=1,"Type"=513,"$
    | |     |   | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |     |   | |   "ReportInterval" = 8000
    | |     |   | |   "PrimaryUsagePage" = 1
    | |     |   | |   "MaxFeatureReportSize" = 0
    | |     |   | |   "InputReportElements" = ({"ReportID"=0,"ElementCookie"=538,"Size"=112,"Report$
    | |     |   | | }
    | |     |   | | 
    | |     |   | +-o IOHIDInterface  <class IOHIDInterface, id 0x1000002ed, registered, matched, a$
    | |     |   | | | {
    | |     |   | | |   "VendorID" = 1452
    | |     |   | | |   "Manufacturer" = "Apple"
    | |     |   | | |   "HIDDefaultBehavior" = Yes
    | |     |   | | |   "ReportInterval" = 8000
    | |     |   | | |   "Product" = "Keyboard"
    | |     |   | | |   "PrimaryUsage" = 6
    | |     |   | | |   "PrimaryUsagePage" = 1
    | |     |   | | |   "Transport" = "PS2"
    | |     |   | | |   "ProductID" = 65535
    | |     |   | | |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=6})
    | |     |   | | | }
    | |     |   | | | 
    | |     |   | | +-o IOHIDEventDriver  <class IOHIDEventDriver, id 0x1000002ee, registered, matc$
    | |     |   | |   | {
    | |     |   | |   |   "IOUserClientClass" = "IOHIDEventServiceUserClient"
    | |     |   | |   |   "VersionNumber" = 0
    | |     |   | |   |   "VendorID" = 1452
    | |     |   | |   |   "DebugState" = {"LastReportTime"=68246796}
    | |     |   | |   |   "RelativePointer" = {"Elements"=()}
    | |     |   | |   |   "Scroll" = {"Elements"=()}
    | |     |   | |   |   "Product" = "Keyboard"
    | |     |   | |   |   "Transport" = "PS2"
    | |     |   | |   |   "HIDKeyboardSupportedModifiers" = 18751743
    | |     |   | |   |   "GameControllerType" = 0
    | |     |   | |   |   "Keyboard" = {"Elements"=({"UnitExponent"=0,"IsRelative"=No,"UsagePage"=7$
    | |     |   | |   |   "Manufacturer" = "Apple"
    | |     |   | |   |   "LED" = {"Elements"=({"UnitExponent"=0,"IsRelative"=No,"UsagePage"=8,"Max$
    | |     |   | |   |   "ProductID" = 65535
    | |     |   | |   |   "IOPersonalityPublisher" = "com.apple.iokit.IOHIDEventDriver"
    | |     |   | |   |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=6})
    | |     |   | |   |   "GameControllerPointer" = {"Elements"=({"UnitExponent"=0,"IsRelative"=No,$
    | |     |   | |   |   "MultiAxisPointer" = {"Elements"=(),"AxisCapabilities"=0}
    | |     |   | |   |   "ReportInterval" = 8000
    | |     |   | |   |   "VendorIDSource" = 0
    | |     |   | |   |   "HIDEventServiceProperties" = {"HIDMouseKeysOptionToggles"=0,"JitterNoCli$
    | |     |   | |   |   "HIDKeyboardKeysDefined" = Yes
    | |     |   | |   |   "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
    | |     |   | |   |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.$
    | |     |   | |   |   "IOProviderClass" = "IOHIDInterface"
    | |     |   | |   |   "HIDAccelCurves" = ({"HIDAccelGainLinear"=65536,"HIDAccelIndex"=0,"HIDAcc$
    | |     |   | |   |   "LocationID" = 0
    | |     |   | |   |   "IOClass" = "IOHIDEventDriver"
    | |     |   | |   |   "HIDServiceSupport" = Yes
    | |     |   | |   |   "HIDDefaultBehavior" = ""
    | |     |   | |   |   "CountryCode" = 0
    | |     |   | |   |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |     |   | |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |     |   | |   |   "StandardType" = 0
    | |     |   | |   |   "IOProbeScore" = 1200
    | |     |   | |   | }
    | |     |   | |   | 
    | |     |   | |   +-o IOHIDEventServiceUserClient  <class IOHIDEventServiceUserClient, id 0x100$
    | |     |   | |       {
    | |     |   | |         "DebugState" = {"LastEventTime"=80574658,"LastEventType"=3}
    | |     |   | |         "IOUserClientCreator" = "pid 98, hidd"
    | |     |   | |       }
    | |     |   | |       
    | |     |   | +-o IOHIDLibUserClient  <class IOHIDLibUserClient, id 0x1000003a5, !registered, !$
    | |     |   | |   {
    | |     |   | |     "IOUserClientCreator" = "pid 81, sleepwatcher"
    | |     |   | |   }
    | |     |   | |   
    | |     |   | +-o IOHIDLibUserClient  <class IOHIDLibUserClient, id 0x10000040d, !registered, !$
    | |     |   | |   {
    | |     |   | |     "IOUserClientCreator" = "pid 94, loginwindow"
    | |     |   | |   }
    | |     |   | |   
    | |     |   | +-o IOHIDLibUserClient  <class IOHIDLibUserClient, id 0x100000464, !registered, !$
    | |     |   |     {
    | |     |   |       "IOUserClientCreator" = "pid 246, UserEventAgent"
    | |     |   |     }
    | |     |   |     
    | |     |   +-o IOHIDSystem  <class IOHIDSystem, id 0x1000002d4, registered, matched, active, b$
    | |     |     | {
    | |     |     |   "IOClass" = "IOHIDSystem"
    | |     |     |   "HIDScrollCountMaxTimeDeltaBetween" = 600
    | |     |     |   "IOResourceMatch" = "IOBSD"
    | |     |     |   "HIDServiceGlobalModifiersUsage" = 1
    | |     |     |   "IOProviderClass" = "IOResources"
    | |     |     |   "IOProbeScore" = 0
    | |     |     |   "HIDIdleTime" = 172001437
    | |     |     |   "HIDScrollCountIgnoreMomentumScrolls" = Yes
    | |     |     |   "HIDScrollCountAccelerationFactor" = 163840
    | |     |     |   "HIDServiceSupport" = Yes
    | |     |     |   "HIDScrollCountMouseCanReset" = Yes
    | |     |     |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.kext$
    | |     |     |   "HIDScrollCountMinDeltaToSustain" = 20
    | |     |     |   "CursorState" = {"SetCursorTime"=1778206896619,"MoveCursorTime"=19863070896,"$
    | |     |     |   "IOMatchCategory" = "IOHID"
    | |     |     |   "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
    | |     |     |   "HIDScrollCountBootDefault" = {"HIDScrollCountMinDeltaToStart"=30,"HIDScrollC$
    | |     |     |   "PrimaryUsage" = 23
    | |     |     |   "HIDPowerOnDelayNS" = 500000000
    | |     |     |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |     |     |   "PrimaryUsagePage" = 65280
    | |     |     |   "HIDScrollCountMinDeltaToStart" = 30
    | |     |     |   "HIDScrollCountMaxTimeDeltaToSustain" = 250
    | |     |     |   "HIDParameters" = {"HIDMouseKeysOptionToggles"=0,"JitterNoClick"=1,"ActuateDe$
    | |     |     |   "HIDScrollCountMax" = 2000
    | |     |     | }
    | |     |     | 
    | |     |     +-o IOHIDEventSystemUserClient  <class IOHIDEventSystemUserClient, id 0x100000381$
    | |     |     |   {
    | |     |     |     "IOUserClientCrossEndianCompatible" = Yes
    | |     |     |     "IOUserClientCreator" = "pid 98, hidd"
    | |     |     |   }
    | |     |     |   
    | |     |     +-o IOHIDUserClient  <class IOHIDUserClient, id 0x1000003cc, !registered, !matche$
    | |     |     |   {
    | |     |     |     "IOUserClientCrossEndianCompatible" = Yes
    | |     |     |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |     |     |   }
    | |     |     |   
    | |     |     +-o IOHIDParamUserClient  <class IOHIDParamUserClient, id 0x1000003cf, !registere$
    | |     |         {
    | |     |           "IOUserClientCrossEndianCompatible" = Yes
    | |     |           "IOUserClientCreator" = "pid 255, Finder"
    | |     |         }
    | |     |         
    | |     +-o ApplePS2MouseDevice  <class ApplePS2MouseDevice, id 0x1000002ba, registered, matche$
    | |       | {
    | |       | }
    | |       | 
    | |       +-o ApplePS2SynapticsTouchPad  <class ApplePS2SynapticsTouchPad, id 0x1000002bc, regi$
    | |         | {
    | |         |   "StickyMultiFingerScrolling" = No
    | |         |   "UnitsPerMMX" = 50
    | |         |   "DisableZoneBottom" = 4200
    | |         |   "HIDPointerConvertAbsolute" = <00>
    | |         |   "IOProviderClass" = "ApplePS2MouseDevice"
    | |         |   "HIDScrollResolution" = 26214400
    | |         |   "MomentumScrollTimer" = 10000000
    | |         |   "SwipeDeltaY" = 800
    | |         |   "HIDResetPointer" = Yes
    | |         |   "ScrollDeltaThreshY" = 0
    | |         |   "BogusDeltaThreshY" = 0
    | |         |   "HIDClickTime" = 800000000
    | |         |   "ZoneRight" = 5200
    | |         |   "IOClass" = "ApplePS2SynapticsTouchPad"
    | |         |   "FakeMiddleButton" = Yes
    | |         |   "StickyVerticalScrolling" = No
    | |         |   "UnsmoothInput" = Yes
    | |         |   "HIDInterfaceID" = 5
    | |         |   "DisableZoneRight" = 1700
    | |         |   "VendorID" = 1452
    | |         |   "MaxTapTime" = 130000000
    | |         |   "HIDPointerResolution" = 26214400
    | |         |   "MomentumScrollMultiplier" = 98
    | |         |   "UnitsPerMMY" = 50
    | |         |   "Platform Profile" = {"Default"={"CircularScrollTrigger"=0,"DisableZoneBottom"=$
    | |         |   "DoubleTapThresholdX" = 100
    | |         |   "RM,Build" = "Debug-"
    | |         |   "Revision" = 24
    | |         |   "EdgeLeft" = 1700
    | |         |   "MiddleClickTime" = 100000000
    | |         |   "PalmNoAction Permanent" = 1
    | |         |   "TrackpadSecondaryClickCorners" = Yes
    | |         |   "Clicking" = Yes
    | |         |   "DynamicEWMode" = No
    | |         |   "RightClickZoneTop" = 2000
    | |         |   "ScrollResolution" = 400
    | |         |   "ClickPadClickTime" = 300000000
    | |         |   "DisableZoneLeft" = 0
    | |         |   "MultiFingerWLimit" = 9
    | |         |   "TrackpadCornerSecondaryClick" = 0
    | |         |   "IOProbeScore" = 6000
    | |         |   "MouseScrollMultiplierY" = 20
    | |         |   "ButtonCount" = 3
    | |         |   "DragLock" = No
    | |         |   "HIDScrollZoomModifierMask" = 0
    | |         |   "SupportsGestureScrolling" = Yes
    | |         |   "ZLimit" = 115
    | |         |   "TrackpadScroll" = Yes
    | |         |   "MouseCount" = 0
    | |         |   "CenterX" = 3000
    | |         |   "ApplePreferenceIdentifier" = "com.apple.AppleMultitouchTrackpad"
    | |         |   "ZoneLeft" = 1700
    | |         |   "ZoneTop" = 99999
    | |         |   "HIDSubinterfaceID" = 2
    | |         |   "SkipPassThrough" = No
    | |         |   "RM,Version" = "org.rehabman.voodoo.driver.PS2Trackpad 1.8.25"
    | |         |   "HIDVirtualDevice" = No
    | |         |   "UseHighRate" = Yes
    | |         |   "TapThresholdY" = 50
    | |         |   "Merged Configuration" = {"CircularScrollTrigger"=0,"DisableZoneBottom"=4200,"D$
    | |         |   "CircularScrollTrigger" = 0
    | |         |   "WakeDelay" = 1000
    | |         |   "HIDPointerAccelerationType" = "HIDTrackpadAcceleration"
    | |         |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |         |   "HIDScrollAccelCurvesDebug" = ("Non Parametric: desired = 0x00008000; devScale $
    | |         |   "TrackpadThreeFingerDrag" = Yes
    | |         |   "CircularScrollDivisor" = 0
    | |         |   "Transport" = "PS2"
    | |         |   "HIDPointerContactToMove" = <00>
    | |         |   "MaxDragTime" = 180000000
    | |         |   "SmoothInput" = Yes
    | |         |   "ImmediateClick" = No
    | |         |   "HIDKind" = 2
    | |         |   "CFBundleIdentifier" = "org.rehabman.voodoo.driver.PS2Trackpad"
    | |         |   "DivisorX" = 5
    | |         |   "EdgeRight" = 5200
    | |         |   "Product" = "Trackpad"
    | |         |   "HIDScrollResolutionY" = 26214400
    | |         |   "DivisorY" = 5
    | |         |   "MultiFingerHorizontalDivisor" = 13
    | |         |   "MultiFingerVerticalDivisor" = 13
    | |         |   "HIDScrollAccelerationType" = "HIDTrackpadScrollAcceleration"
    | |         |   "SwapDoubleTriple" = No
    | |         |   "TrackpadRightClick" = Yes
    | |         |   "FingerZ" = 30
    | |         |   "ScrollDeltaThreshX" = 0
    | |         |   "RM,TrackpadInfo" = "type 0x47, version 8.2"
    | |         |   "DragLockTempMask" = 1048592
    | |         |   "RightClickZoneLeft" = 3800
    | |         |   "DisableZoneControl" = 0
    | |         |   "HIDDeviceEventID" = 700
    | |         |   "ZoneBottom" = 0
    | |         |   "FingerChangeIgnoreDeltas" = 3
    | |         |   "TrackpadEmbedded" = Yes
    | |         |   "MT Built-in" = Yes
    | |         |   "ClickPadTrackBoth" = Yes
    | |         |   "MTHIDDevice" = Yes
    | |         |   "DragExitDelayTime" = 750000000
    | |         |   "MouseMiddleScroll" = Yes
    | |         |   "OutsidezoneNoAction When Typing" = 1
    | |         |   "VerticalScrollDivisor" = 0
    | |         |   "StickyHorizontalScrolling" = No
    | |         |   "TapThresholdX" = 50
    | |         |   "HIDPointerAccelerationTable" = 
    | |         |     00000000: 00 00 80 00 55 53 42 2A 00 07 00 00 00 00 00 02 ....USB*........
    | |         |     00000010: 00 04 00 00 00 04 00 00 00 10 00 00 00 10 00 00 ................
    | |         |     00000020: 00 00 20 00 00 0D 00 00 80 00 00 00 80 00 00 01 .. .............
    | |         |     00000030: 40 00 00 01 80 00 00 02 00 00 00 02 E0 00 00 03 @...............
    | |         |     00000040: 00 00 00 04 E0 00 00 04 00 00 00 07 40 00 00 05 ............@...
    | |         |     00000050: 00 00 00 0A 00 00 00 06 00 00 00 0D 40 00 00 08 ............@...
    | |         |     00000060: 00 00 00 16 00 00 00 0A C0 00 00 23 00 00 00 0D ...........#....
    | |         |     00000070: 00 00 00 2F 00 00 00 0E C0 00 00 38 C0 00 00 10 .../.......8....
    | |         |     00000080: 40 00 00 41 00 00 00 11 C0 00 00 48 C0 00 00 00 @..A.......H....
    | |         |     00000090: 50 00 00 0F 00 00 80 00 00 00 80 00 00 01 00 00 P...............
    | |         |     000000A0: 00 01 40 00 00 01 80 00 00 02 40 00 00 02 00 00 ..@.......@.....
    | |         |     000000B0: 00 03 80 00 00 02 80 00 00 04 E0 00 00 03 00 00 ................
    | |         |     000000C0: 00 06 60 00 00 04 00 00 00 0A 00 00 00 05 00 00 ..`.............
    | |         |     000000D0: 00 0E 40 00 00 06 00 00 00 13 40 00 00 08 00 00 ..@.......@.....
    | |         |     000000E0: 00 1E C0 00 00 0A C0 00 00 2E C0 00 00 0D 00 00 ................
    | |         |     000000F0: 00 3C 80 00 00 0E C0 00 00 47 00 00 00 10 40 00 .<.......G....@.
    | |         |     00000100: 00 4F C0 00 00 11 C0 00 00 58 80 00 00 00 80 00 .O.......X......
    | |         |     00000110: 00 0F 00 00 80 00 00 00 80 00 00 01 00 00 00 01 ................
    | |         |     00000120: 60 00 00 01 80 00 00 02 A0 00 00 02 00 00 00 04 `...............
    | |         |     00000130: 40 00 00 02 80 00 00 06 00 00 00 03 00 00 00 08 @...............
    | |         |     00000140: 00 00 00 04 00 00 00 0D 00 00 00 05 00 00 00 12 ................
    | |         |     00000150: C0 00 00 06 00 00 00 19 00 00 00 08 00 00 00 28 ...............(
    | |         |     00000160: 00 00 00 0A C0 00 00 3B C0 00 00 0D 00 00 00 4B .......;.......K
    | |         |     00000170: 80 00 00 0E C0 00 00 57 40 00 00 10 40 00 00 60 .......W@...@..`
    | |         |     00000180: 40 00 00 11 C0 00 00 69 00 00 00 00 B0 00 00 0F @......i........
    | |         |     00000190: 00 00 80 00 00 00 80 00 00 01 00 00 00 01 A0 00 ................
    | |         |     000001A0: 00 01 80 00 00 03 00 00 00 02 00 00 00 05 00 00 ................
    | |         |     000001B0: 00 02 80 00 00 07 40 00 00 03 00 00 00 09 C0 00 ......@.........
    | |         |     000001C0: 00 04 00 00 00 10 40 00 00 05 00 00 00 17 80 00 ......@.........
    | |         |     000001D0: 00 06 00 00 00 1F C0 00 00 08 00 00 00 32 00 00 .............2..
    | |         |     000001E0: 00 0A C0 00 00 4A 00 00 00 0D 00 00 00 5C 80 00 .....J.......\..
    | |         |     000001F0: 00 0E C0 00 00 69 00 00 00 10 40 00 00 72 C0 00 .....i....@..r..
    | |         |     00000200: 00 11 C0 00 00 7A C0 00 00 00 E0 00 00 0F 00 00 .....z..........
    | |         |     00000210: 80 00 00 00 A0 00 00 01 00 00 00 01 C0 00 00 01 ................
    | |         |     00000220: 80 00 00 03 60 00 00 02 00 00 00 05 E0 00 00 02 ....`...........
    | |         |     00000230: 80 00 00 08 A0 00 00 03 00 00 00 0B C0 00 00 04 ................
    | |         |     00000240: 00 00 00 13 C0 00 00 05 00 00 00 1D 40 00 00 06 ............@...
    | |         |     00000250: 00 00 00 27 C0 00 00 08 00 00 00 3D C0 00 00 0A ...'.......=....
    | |         |     00000260: C0 00 00 59 00 00 00 0D 00 00 00 6D C0 00 00 0E ...Y.......m....
    | |         |     00000270: C0 00 00 7B 40 00 00 10 40 00 00 85 40 00 00 11 ...{@...@...@...
    | |         |     00000280: C0 00 00 8C 40 00 00 01 00 00 00 0F 00 00 80 00 ....@...........
    | |         |     00000290: 00 00 C0 00 00 01 00 00 00 02 00 00 00 01 80 00 ................
    | |         |     000002A0: 00 03 E0 00 00 02 00 00 00 06 C0 00 00 02 80 00 ................
    | |         |     000002B0: 00 0A 40 00 00 03 00 00 00 0E 60 00 00 04 00 00 ..@.......`.....
    | |         |     000002C0: 00 18 C0 00 00 05 00 00 00 24 C0 00 00 06 00 00 .........$......
    | |         |     000002D0: 00 32 C0 00 00 08 00 00 00 4D 40 00 00 0A C0 00 .2.......M@.....
    | |         |     000002E0: 00 6E 80 00 00 0D 00 00 00 83 00 00 00 0E C0 00 .n..............
    | |         |     000002F0: 00 8F 40 00 00 10 40 00 00 97 00 00 00 11 C0 00 ..@...@.........
    | |         |     00000300: 00 9C 40 00                                     ..@.
    | |         |   "CenterY" = 3000
    | |         |   "HorizontalScrollDivisor" = 0
    | |         |   "HIDScrollAccelerationTable" = 
    | |         |     00000000: 00 00 80 00 55 53 42 2A 00 07 00 00 00 00 00 01 ....USB*........
    | |         |     00000010: 00 01 00 00 00 01 00 00 00 00 20 00 00 10 00 00 .......... .....
    | |         |     00000020: 71 3B 00 00 4C E3 00 03 00 00 00 07 60 00 00 04 q;..L.......`...
    | |         |     00000030: C0 00 00 0E 80 00 00 06 F1 4A 00 17 E9 5E 00 09 .........J...^..
    | |         |     00000040: 57 82 00 23 10 5A 00 0B 67 A1 00 2C 11 7B 00 0D W..#.Z..g..,.{..
    | |         |     00000050: 8D D4 00 34 DD 3A 00 0F 7E 9A 00 3B D0 B8 00 12 ...4.:..~..;....
    | |         |     00000060: 58 A0 00 46 5D 35 00 15 00 00 00 4E D9 D8 00 17 X..F]5.....N....
    | |         |     00000070: C0 00 00 55 CA ED 00 1A B3 E5 00 5B 61 50 00 1D ...U.......[aP..
    | |         |     00000080: 90 00 00 5E D2 AA 00 20 BE F9 00 61 20 CB 00 24 ...^... ...a ..$
    | |         |     00000090: 2D 7B 00 62 75 EF 00 27 B0 00 00 63 46 5F 00 00 -{.bu..'...cF_..
    | |         |     000000A0: 80 00 00 13 00 00 71 3B 00 00 56 7F 00 01 00 00 ......q;..V.....
    | |         |     000000B0: 00 02 E0 00 00 02 00 00 00 09 60 00 00 03 00 00 ..........`.....
    | |         |     000000C0: 00 12 00 00 00 04 C0 00 00 20 C0 00 00 06 80 00 ......... ......
    | |         |     000000D0: 00 30 80 00 00 08 6A 79 00 41 FD B6 00 0A ED B5 .0....jy.A......
    | |         |     000000E0: 00 57 86 6E 00 0D 01 D8 00 6B 3D 39 00 0E FD 7F .W.n.....k=9....
    | |         |     000000F0: 00 81 04 70 00 10 CB 98 00 91 D4 56 00 12 68 B9 ...p.......V..h.
    | |         |     00000100: 00 9E DD 50 00 13 E7 3F 00 A8 A4 0A 00 17 02 E7 ...P...?........
    | |         |     00000110: 00 B6 7D 92 00 1A 2D DC 00 C0 44 4E 00 1D 58 D0 ..}...-...DN..X.
    | |         |     00000120: 00 C5 F8 3A 00 20 DF 92 00 CA DB 98 00 24 38 6E ...:. .......$8n
    | |         |     00000130: 00 CE EE 65 00 27 A0 97 00 D2 30 A3 00 00 B0 00 ...e.'....0.....
    | |         |     00000140: 00 14 00 00 71 3B 00 00 61 4E 00 00 C0 00 00 01 ....q;..aN......
    | |         |     00000150: C0 00 00 01 00 00 00 03 60 00 00 02 00 00 00 0C ........`.......
    | |         |     00000160: 20 00 00 03 00 00 00 16 E0 00 00 04 C0 00 00 29  ..............)
    | |         |     00000170: C0 00 00 06 40 00 00 3A C0 00 00 07 CE 82 00 4F ....@..:.......O
    | |         |     00000180: EC E7 00 0A 05 80 00 6A 3C AE 00 0B EB 9F 00 84 .......j<.......
    | |         |     00000190: C0 A4 00 0D 91 0B 00 9F 47 E1 00 0F 38 C8 00 B5 ........G...8...
    | |         |     000001A0: 83 6F 00 10 FE 4F 00 C6 A6 C4 00 12 CD 51 00 D4 .o...O.......Q..
    | |         |     000001B0: 78 23 00 15 EA 66 00 E4 CA C7 00 19 A1 56 00 F2 x#...f.......V..
    | |         |     000001C0: A1 66 00 1D 42 BF 00 FB 7D 7C 00 21 0B 82 01 01 .f..B...}|.!....
    | |         |     000001D0: 69 74 00 24 4B 6D 01 05 52 88 00 27 A0 00 01 08 it.$Km..R..'....
    | |         |     000001E0: 2B 8C 00 00 E0 00 00 14 00 00 71 3B 00 00 6D 77 +.........q;..mw
    | |         |     000001F0: 00 00 C0 00 00 01 E0 00 00 01 00 00 00 03 E0 00 ................
    | |         |     00000200: 00 02 00 00 00 0E 80 00 00 03 00 00 00 1C 40 00 ..............@.
    | |         |     00000210: 00 04 C0 00 00 34 00 00 00 06 00 00 00 47 40 00 .....4.......G@.
    | |         |     00000220: 00 07 37 8C 00 5C BE E1 00 09 00 00 00 80 C0 00 ..7..\..........
    | |         |     00000230: 00 0A 80 00 00 A1 80 00 00 0B CF B2 00 BD 4E D4 ..............N.
    | |         |     00000240: 00 0D 35 C9 00 DA 76 29 00 0E FB 4F 00 F2 85 E2 ..5...v)...O....
    | |         |     00000250: 00 11 2E EE 01 09 25 A2 00 15 25 0F 01 1F 57 C4 ......%...%...W.
    | |         |     00000260: 00 19 3F 68 01 2C D1 2A 00 1D 0A 19 01 35 0A C6 ..?h.,.*.....5..
    | |         |     00000270: 00 20 F3 E5 01 3A 71 1E 00 24 40 11 01 3D D7 76 . ...:q..$@..=.v
    | |         |     00000280: 00 27 9F 56 01 40 C1 D6 00 00 50 00 00 13 00 00 .'.V.@....P.....
    | |         |     00000290: 71 3B 00 00 4B B0 00 01 00 00 00 02 60 00 00 02 q;..K.......`...
    | |         |     000002A0: 00 00 00 06 E0 00 00 03 00 00 00 0C 60 00 00 04 ............`...
    | |         |     000002B0: C0 00 00 17 00 00 00 06 C0 00 00 24 00 00 00 09 ...........$....
    | |         |     000002C0: 00 00 00 32 00 00 00 0B 3D 6E 00 41 67 80 00 0D ...2....=n.Ag...
    | |         |     000002D0: 70 4F 00 50 C1 A1 00 0F AC 4D 00 60 49 33 00 11 pO.P.....M.`I3..
    | |         |     000002E0: A8 1D 00 6E 4D 4C 00 13 4F D6 00 77 D5 90 00 14 ...nML..O..w....
    | |         |     000002F0: D0 7E 00 7E DB A3 00 17 7A 1D 00 86 D8 5D 00 1A .~.~....z....]..
    | |         |     00000300: 82 87 00 8E 9F A5 00 1D 89 E9 00 93 BE 79 00 20 .............y. 
    | |         |     00000310: DF F2 00 97 5C 5B 00 24 3B 42 00 99 8B BD 00 27 ....\[.$;B.....'
    | |         |     00000320: A0 38 00 9A 71 D7 00 01 00 00 00 15 00 00 71 3B .8..q.........q;
    | |         |     00000330: 00 00 56 7F 00 00 C0 00 00 02 20 00 00 01 00 00 ..V....... .....
    | |         |     00000340: 00 04 80 00 00 01 80 00 00 0A 80 00 00 02 00 00 ................
    | |         |     00000350: 00 11 A0 00 00 03 00 00 00 21 80 00 00 04 C0 00 .........!......
    | |         |     00000360: 00 3E 80 00 00 05 C0 00 00 54 40 00 00 06 C0 00 .>.......T@.....
    | |         |     00000370: 00 6B 00 00 00 08 00 00 00 8C 40 00 00 09 00 00 .k........@.....
    | |         |     00000380: 00 A9 80 00 00 0A 40 00 00 CA C0 00 00 0B C0 00 ......@.........
    | |         |     00000390: 00 F4 C0 00 00 0D C0 00 01 24 00 00 00 10 00 00 .........$......
    | |         |     000003A0: 01 44 9F D2 00 14 40 00 01 5E 3D CC 00 19 00 00 .D....@..^=.....
    | |         |     000003B0: 01 6E BB 18 00 1C D0 00 01 73 EF C0 00 20 E0 00 .n.......s... ..
    | |         |     000003C0: 01 78 6F C0 00 24 20 00 01 7A 6F C0 00 27 A0 00 .xo..$ ..zo..'..
    | |         |     000003D0: 01 7C 24 68                                     .|$h
    | |         |   "EdgeBottom" = 1700
    | |         |   "TrackpadMomentumScroll" = Yes
    | |         |   "MouseMultiplierX" = 20
    | |         |   "BogusDeltaThreshX" = 0
    | |         |   "MouseScrollMultiplierX" = 20
    | |         |   "ProductID" = 547
    | |         |   "MomentumScrollDivisor" = 100
    | |         |   "Resolution" = 400
    | |         |   "SwipeDeltaX" = 800
    | |         |   "TrackpadFourFingerGestures" = No
    | |         |   "EdgeTop" = 4200
    | |         |   "PalmNoAction When Typing" = 1
    | |         |   "USBMouseStopsTrackpad" = 0
    | |         |   "RightClickZoneBottom" = 0
    | |         |   "RightClickZoneRight" = 99999
    | |         |   "HIDScrollResolutionX" = 13107200
    | |         |   "DisableZoneTop" = 99999
    | |         |   "MomentumScrollThreshY" = 18
    | |         |   "MouseMultiplierY" = 20
    | |         |   "MomentumScrollSamplesMin" = 3
    | |         |   "ApplePreferenceCapability" = Yes
    | |         |   "HIDPointerButtonCount" = 3
    | |         |   "QuietTimeAfterTyping" = 500000000
    | |         |   "Dragging" = No
    | |         |   "DoubleTapThresholdY" = 100
    | |         |   "TrackpadHorizScroll" = 1
    | |         | }
    | |         | 
    | |         +-o IOHIDPointingEventDevice  <class IOHIDPointingEventDevice, id 0x1000002ec, regi$
    | |         | | {
    | |         | |   "MaxOutputReportSize" = 0
    | |         | |   "InputReportElements" = ({"ReportID"=0,"ElementCookie"=15,"Size"=72,"ReportCo$
    | |         | |   "ReportInterval" = 8000
    | |         | |   "VendorID" = 1452
    | |         | |   "Product" = "Trackpad"
    | |         | |   "HIDCompatibilityInterface" = Yes
    | |         | |   "PrimaryUsage" = 2
    | |         | |   "ProductID" = 65535
    | |         | |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=2},{"DeviceUsagePage$
    | |         | |   "Transport" = "PS2"
    | |         | |   "HIDDefaultBehavior" = Yes
    | |         | |   "ReportDescriptor" = 
    | |         | |     00000000: 05 01 09 02 A1 01 05 09 19 01 29 08 15 00 25 01 ..........)...%.
    | |         | |     00000010: 95 08 75 01 81 02 95 00 75 01 81 00 05 01 09 01 ..u.....u.......
    | |         | |     00000020: A1 00 09 30 09 31 16 01 80 26 FF 7F 36 00 00 46 ...0.1...&..6..F
    | |         | |     00000030: 00 00 65 00 55 00 09 32 75 10 95 03 81 06 95 01 ..e.U..2u.......
    | |         | |     00000040: 75 10 16 01 80 26 FF 7F 09 38 81 06 C0 C0       u....&...8....
    | |         | |   "Elements" = ({"ReportID"=0,"ElementCookie"=1,"CollectionType"=1,"Type"=513,"$
    | |         | |   "MaxFeatureReportSize" = 0
    | |         | |   "Manufacturer" = "Apple"
    | |         | |   "PrimaryUsagePage" = 1
    | |         | |   "MaxInputReportSize" = 9
    | |         | | }
    | |         | | 
    | |         | +-o IOHIDInterface  <class IOHIDInterface, id 0x1000002ef, registered, matched, a$
    | |         |   | {
    | |         |   |   "VendorID" = 1452
    | |         |   |   "Manufacturer" = "Apple"
    | |         |   |   "HIDDefaultBehavior" = Yes
    | |         |   |   "ReportInterval" = 8000
    | |         |   |   "Product" = "Trackpad"
    | |         |   |   "PrimaryUsage" = 2
    | |         |   |   "PrimaryUsagePage" = 1
    | |         |   |   "Transport" = "PS2"
    | |         |   |   "ProductID" = 65535
    | |         |   |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=2},{"DeviceUsagePa$
    | |         |   | }
    | |         |   | 
    | |         |   +-o IOHIDEventDriver  <class IOHIDEventDriver, id 0x100000337, registered, matc$
    | |         |     | {
    | |         |     |   "IOUserClientClass" = "IOHIDEventServiceUserClient"
    | |         |     |   "VersionNumber" = 0
    | |         |     |   "VendorID" = 1452
    | |         |     |   "DebugState" = {"LastReportTime"=18617872971}
    | |         |     |   "HIDPointerResolution" = 26214400
    | |         |     |   "RelativePointer" = {"Elements"=({"UnitExponent"=0,"IsRelative"=Yes,"Usag$
    | |         |     |   "Scroll" = {"Elements"=({"UnitExponent"=0,"IsRelative"=Yes,"UsagePage"=1,$
    | |         |     |   "Product" = "Trackpad"
    | |         |     |   "Transport" = "PS2"
    | |         |     |   "HIDPointerAccelerationType" = "HIDMouseAcceleration"
    | |         |     |   "GameControllerType" = 0
    | |         |     |   "Keyboard" = {"Elements"=()}
    | |         |     |   "HIDScrollAccelerationType" = "HIDMouseScrollAcceleration"
    | |         |     |   "Manufacturer" = "Apple"
    | |         |     |   "LED" = {"Elements"=()}
    | |         |     |   "IOPersonalityPublisher" = "com.apple.iokit.IOHIDEventDriverSafeBoot"
    | |         |     |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=2},{"DeviceUsage$
    | |         |     |   "ProductID" = 65535
    | |         |     |   "HIDScrollResolution" = 589824
    | |         |     |   "GameControllerPointer" = {"Elements"=(),"GameControllerCapabilities"=0}
    | |         |     |   "MultiAxisPointer" = {"Elements"=(),"AxisCapabilities"=0}
    | |         |     |   "HIDCompatibilityInterface" = Yes
    | |         |     |   "ReportInterval" = 8000
    | |         |     |   "HIDPointerButtonCount" = 8
    | |         |     |   "VendorIDSource" = 0
    | |         |     |   "HIDEventServiceProperties" = {"HIDMouseKeysOptionToggles"=0,"JitterNoCli$
    | |         |     |   "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
    | |         |     |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.$
    | |         |     |   "IOProviderClass" = "IOHIDInterface"
    | |         |     |   "LocationID" = 0
    | |         |     |   "IOClass" = "IOHIDEventDriver"
    | |         |     |   "HIDServiceSupport" = Yes
    | |         |     |   "HIDDefaultBehavior" = ""
    | |         |     |   "CountryCode" = 0
    | |         |     |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |         |     |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |         |     |   "StandardType" = 0
    | |         |     |   "IOProbeScore" = 1200
    | |         |     | }
    | |         |     | 
    | |         |     +-o IOHIDEventServiceUserClient  <class IOHIDEventServiceUserClient, id 0x100$
    | |         |         {
    | |         |           "DebugState" = {"LastEventTime"=19672317642,"LastEventType"=17}
    | |         |           "IOUserClientCreator" = "pid 98, hidd"
    | |         |         }
    | |         |         
    | |         +-o IOHIDSystem  <class IOHIDSystem, id 0x1000002d4, registered, matched, active, b$
    | |           | {
    | |           |   "IOClass" = "IOHIDSystem"
    | |           |   "HIDScrollCountMaxTimeDeltaBetween" = 600
    | |           |   "IOResourceMatch" = "IOBSD"
    | |           |   "HIDServiceGlobalModifiersUsage" = 1
    | |           |   "IOProviderClass" = "IOResources"
    | |           |   "IOProbeScore" = 0
    | |           |   "HIDIdleTime" = 175182725
    | |           |   "HIDScrollCountIgnoreMomentumScrolls" = Yes
    | |           |   "HIDScrollCountAccelerationFactor" = 163840
    | |           |   "HIDServiceSupport" = Yes
    | |           |   "HIDScrollCountMouseCanReset" = Yes
    | |           |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.kext$
    | |           |   "HIDScrollCountMinDeltaToSustain" = 20
    | |           |   "CursorState" = {"SetCursorTime"=1778210077800,"MoveCursorTime"=19866252077,"$
    | |           |   "IOMatchCategory" = "IOHID"
    | |           |   "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
    | |           |   "HIDScrollCountBootDefault" = {"HIDScrollCountMinDeltaToStart"=30,"HIDScrollC$
    | |           |   "PrimaryUsage" = 23
    | |           |   "HIDPowerOnDelayNS" = 500000000
    | |           |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |           |   "PrimaryUsagePage" = 65280
    | |           |   "HIDScrollCountMinDeltaToStart" = 30
    | |           |   "HIDScrollCountMaxTimeDeltaToSustain" = 250
    | |           |   "HIDParameters" = {"HIDMouseKeysOptionToggles"=0,"JitterNoClick"=1,"ActuateDe$
    | |           |   "HIDScrollCountMax" = 2000
    | |           | }
    | |           | 
    | |           +-o IOHIDEventSystemUserClient  <class IOHIDEventSystemUserClient, id 0x100000381$
    | |           |   {
    | |           |     "IOUserClientCrossEndianCompatible" = Yes
    | |           |     "IOUserClientCreator" = "pid 98, hidd"
    | |           |   }
    | |           |   
    | |           +-o IOHIDUserClient  <class IOHIDUserClient, id 0x1000003cc, !registered, !matche$
    | |           |   {
    | |           |     "IOUserClientCrossEndianCompatible" = Yes
    | |           |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |           |   }
    | |           |   
    | |           +-o IOHIDParamUserClient  <class IOHIDParamUserClient, id 0x1000003cf, !registere$
    | |               {
    | |                 "IOUserClientCrossEndianCompatible" = Yes
    | |                 "IOUserClientCreator" = "pid 255, Finder"
    | |               }
    | |               
    | +-o PS2M  <class IOACPIPlatformDevice, id 0x10000015e, registered, matched, active, busy 0 (0$
    | | | {
    | | |   "_STA" = 18446744073709551615
    | | |   "name" = <"DLL075B">
    | | |   "IOInterruptControllers" = ("io-apic-0")
    | | |   "IOInterruptSpecifiers" = (<0c00000000000000>)
    | | |   "compatible" = <"PNP0F13">
    | | | }
    | | | 
    | | +-o ps2controller  <class AppleACPIPS2Nub, id 0x100000278, registered, matched, active, bus$
    | |   | {
    | |   |   "IOProbeScore" = 0
    | |   |   "CFBundleIdentifier" = "org.rehabman.voodoo.driver.PS2Controller"
    | |   |   "IOProviderClass" = "IOACPIPlatformDevice"
    | |   |   "IOClass" = "AppleACPIPS2Nub"
    | |   |   "MouseNameMatch" = ("PNP0F03","PNP0F0B","PNP0F0E","PNP0F13")
    | |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   "IONameMatch" = ("PNP0303","PNP030B")
    | |   |   "IOPowerManagement" = {"ChildrenPowerState"=1,"CapabilityFlags"=2,"CurrentPowerState"$
    | |   |   "IONameMatched" = "PNP0303"
    | |   |   "IOInterruptControllers" = ("io-apic-0","io-apic-0")
    | |   |   "IOInterruptSpecifiers" = (<0100000000000000>,<0c00000000000000>)
    | |   | }
    | |   | 
    | |   +-o ApplePS2Controller  <class ApplePS2Controller, id 0x10000027a, registered, matched, a$
    | |     | {
    | |     |   "IOClass" = "ApplePS2Controller"
    | |     |   "CFBundleIdentifier" = "org.rehabman.voodoo.driver.PS2Controller"
    | |     |   "IOProviderClass" = "IOPlatformDevice"
    | |     |   "RM,Build" = "Debug-"
    | |     |   "IOPowerManagement" = {"CapabilityFlags"=32768,"MaxPowerState"=2,"CurrentPowerState$
    | |     |   "IOProbeScore" = 0
    | |     |   "IONameMatch" = "ps2controller"
    | |     |   "Merged Configuration" = {"WakeDelay"=10,"MouseWakeFirst"=No}
    | |     |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |     |   "MouseWakeFirst" = No
    | |     |   "WakeDelay" = 10
    | |     |   "Platform Profile" = {"Default"={"WakeDelay"=10,"MouseWakeFirst"=No},"HPQOEM"={"17A$
    | |     |   "IONameMatched" = "ps2controller"
    | |     |   "RM,Version" = "org.rehabman.voodoo.driver.PS2Controller 1.8.25"
    | |     | }
    | |     | 
    | |     +-o ApplePS2KeyboardDevice  <class ApplePS2KeyboardDevice, id 0x1000002b9, registered, $
    | |     | | {
    | |     | | }
    | |     | | 
    | |     | +-o ApplePS2Keyboard  <class ApplePS2Keyboard, id 0x1000002bb, registered, matched, a$
    | |     |   | {
    | |     |   |   "ActionSwipeRight" = "37 d, 1e d, 1e u, 37 u"
    | |     |   |   "ActionSwipe4FingersRight" = "3b d, 7b d, 7b u, 3b u"
    | |     |   |   "HIDResetPointer" = Yes
    | |     |   |   "Action4FingersPinch" = "3b d, 37 d, 1a d, 1a u, 37 u, 3b u"
    | |     |   |   "ActionSwipeRightFromEdge" = "3b d, 37 d, 19 d, 19 u, 37 u, 3b u"
    | |     |   |   "HIDKind" = 1
    | |     |   |   "ActionZoomOut" = ""
    | |     |   |   "HIDVirtualDevice" = No
    | |     |   |   "ActionSwipeLeft" = "37 d, 21 d, 21 u, 37 u"
    | |     |   |   "Product" = "Keyboard"
    | |     |   |   "Transport" = "PS2"
    | |     |   |   "Action3FingersTap" = "3b d, 37 d, 2 d, 2 u, 37 u, 3b u"
    | |     |   |   "HIDKeyboardSupportedModifiers" = 0
    | |     |   |   "HIDDeviceEventID" = 699
    | |     |   |   "Platform Profile" = {"DELL"={"WN09"={"Breakless PS2"=("e01b","e008","e01e","e0$
    | |     |   |   "Action4FingersTap" = "3b d, 37 d, 2 d, 2 u, 37 u, 3b u"
    | |     |   |   "ActionZoomIn" = ""
    | |     |   |   "HIDInterfaceID" = 2
    | |     |   |   "RM,deliverNotifications" = Yes
    | |     |   |   "Make Application key into Apple Fn key" = No
    | |     |   |   "Action4FingersSpread" = "3b d, 37 d, 1c d, 1c u, 37 u, 3b u"
    | |     |   |   "ActionSwipeDown" = "3b d, 37 d, 7d d, 7d u, 37 u, 3b u"
    | |     |   |   "Merged Configuration" = {"ActionZoomOut"="","Use ISO layout keyboard"=No,"Acti$
    | |     |   |   "Action3FingersSpread" = "3b d, 37 d, 1c d, 1c u, 37 u, 3b u"
    | |     |   |   "Action3FingersPinch" = "3b d, 37 d, 1a d, 1a u, 37 u, 3b u"
    | |     |   |   "HIDSubinterfaceID" = 3
    | |     |   |   "HIDF12EjectDelay" = 250
    | |     |   |   "HIDKeyboardCapsLockDoesLock" = No
    | |     |   |   "Swap command and option" = Yes
    | |     |   |   "Swap capslock and left control" = No
    | |     |   |   "CFBundleIdentifier" = "org.rehabman.voodoo.driver.PS2Keyboard"
    | |     |   |   "ActionSwipe4FingersDown" = "37 d, 2e d, 2e u, 37 u"
    | |     |   |   "Make Application key into right windows" = Yes
    | |     |   |   "IOProviderClass" = "ApplePS2KeyboardDevice"
    | |     |   |   "LogScanCodes" = 0
    | |     |   |   "HIDKeyboardKeysDefined" = Yes
    | |     |   |   "HIDKeyMapping" = 
    | |     |   |     00000000: 00 00 0B 01 01 38 02 01 3B 03 01 3A 04 01 37 05 .....8..;..:..7.
    | |     |   |     00000010: 15 52 41 4C 53 54 55 45 58 57 56 5B 5C 43 4B 51 .RALSTUEXWV[\CKQ
    | |     |   |     00000020: 7B 7D 7E 7C 4E 59 06 01 72 07 01 3F 09 01 3C 0A {}~|NY..r..?..<.
    | |     |   |     00000030: 01 3E 0B 01 3D 0C 01 36 A2 0D 00 61 00 41 00 01 .>..=..6...a.A..
    | |     |   |     00000040: 00 01 00 CA 00 C7 00 01 00 01 0D 00 73 00 53 00 ............s.S.
    | |     |   |     00000050: 13 00 13 00 FB 00 A7 00 13 00 13 0D 00 64 00 44 .............d.D
    | |     |   |     00000060: 00 04 00 04 01 44 01 B6 00 04 00 04 0D 00 66 00 .....D........f.
    | |     |   |     00000070: 46 00 06 00 06 00 A6 01 AC 00 06 00 06 0D 00 68 F..............h
    | |     |   |     00000080: 00 48 00 08 00 08 00 E3 00 EB 00 00 18 00 0D 00 .H..............
    | |     |   |     00000090: 67 00 47 00 07 00 07 00 F1 00 E1 00 07 00 07 0D g.G.............
    | |     |   |     000000A0: 00 7A 00 5A 00 1A 00 1A 00 CF 01 57 00 1A 00 1A .z.Z.......W....
    | |     |   |     000000B0: 0D 00 78 00 58 00 18 00 18 01 B4 01 CE 00 18 00 ..x.X...........
    | |     |   |     000000C0: 18 0D 00 63 00 43 00 03 00 03 01 E3 01 D3 00 03 ...c.C..........
    | |     |   |     000000D0: 00 03 0D 00 76 00 56 00 16 00 16 01 D6 01 E0 00 ....v.V.........
    | |     |   |     000000E0: 16 00 16 02 00 3C 00 3E 0D 00 62 00 42 00 02 00 .....<.>..b.B...
    | |     |   |     000000F0: 02 01 E5 01 F2 00 02 00 02 0D 00 71 00 51 00 11 ...........q.Q..
    | |     |   |     00000100: 00 11 00 FA 00 EA 00 11 00 11 0D 00 77 00 57 00 ............w.W.
    | |     |   |     00000110: 17 00 17 01 C8 01 C7 00 17 00 17 0D 00 65 00 45 .............e.E
    | |     |   |     00000120: 00 05 00 05 00 C2 00 C5 00 05 00 05 0D 00 72 00 ..............r.
    | |     |   |     00000130: 52 00 12 00 12 01 E2 01 D2 00 12 00 12 0D 00 79 R..............y
    | |     |   |     00000140: 00 59 00 19 00 19 00 A5 01 DB 00 19 00 19 0D 00 .Y..............
    | |     |   |     00000150: 74 00 54 00 14 00 14 01 E4 01 D4 00 14 00 14 0A t.T.............
    | |     |   |     00000160: 00 31 00 21 01 AD 00 A1 0E 00 32 00 40 00 32 00 .1.!......2.@.2.
    | |     |   |     00000170: 00 00 B2 00 B3 00 00 00 00 0A 00 33 00 23 00 A3 ...........3.#..
    | |     |   |     00000180: 01 BA 0A 00 34 00 24 00 A2 00 A8 0E 00 36 00 5E ....4.$......6.^
    | |     |   |     00000190: 00 36 00 1E 00 B6 00 C3 00 1E 00 1E 0A 00 35 00 .6............5.
    | |     |   |     000001A0: 25 01 A5 00 BD 0A 00 3D 00 2B 01 B9 01 B1 0A 00 %......=.+......
    | |     |   |     000001B0: 39 00 28 00 AC 00 AB 0A 00 37 00 26 01 B0 01 AB 9.(......7.&....
    | |     |   |     000001C0: 0E 00 2D 00 5F 00 1F 00 1F 00 B1 00 D0 00 1F 00 ..-._...........
    | |     |   |     000001D0: 1F 0A 00 38 00 2A 00 B7 00 B4 0A 00 30 00 29 00 ...8.*......0.).
    | |     |   |     000001E0: AD 00 BB 0E 00 5D 00 7D 00 1D 00 1D 00 27 00 BA .....].}.....'..
    | |     |   |     000001F0: 00 1D 00 1D 0D 00 6F 00 4F 00 0F 00 0F 00 F9 00 ......o.O.......
    | |     |   |     00000200: E9 00 0F 00 0F 0D 00 75 00 55 00 15 00 15 00 C8 .......u.U......
    | |     |   |     00000210: 00 CD 00 15 00 15 0E 00 5B 00 7B 00 1B 00 1B 00 ........[.{.....
    | |     |   |     00000220: 60 00 AA 00 1B 00 1B 0D 00 69 00 49 00 09 00 09 `........i.I....
    | |     |   |     00000230: 00 C1 00 F5 00 09 00 09 0D 00 70 00 50 00 10 00 ..........p.P...
    | |     |   |     00000240: 10 01 70 01 50 00 10 00 10 10 00 0D 00 03 0D 00 ..p.P...........
    | |     |   |     00000250: 6C 00 4C 00 0C 00 0C 00 F8 00 E8 00 0C 00 0C 0D l.L.............
    | |     |   |     00000260: 00 6A 00 4A 00 0A 00 0A 00 C6 00 AE 00 0A 00 0A .j.J............
    | |     |   |     00000270: 0A 00 27 00 22 00 A9 01 AE 0D 00 6B 00 4B 00 0B ..'."......k.K..
    | |     |   |     00000280: 00 0B 00 CE 00 AF 00 0B 00 0B 0A 00 3B 00 3A 01 ............;.:.
    | |     |   |     00000290: B2 01 A2 0E 00 5C 00 7C 00 1C 00 1C 00 E3 00 EB .....\.|........
    | |     |   |     000002A0: 00 1C 00 1C 0A 00 2C 00 3C 00 CB 01 A3 0A 00 2F ......,.<....../
    | |     |   |     000002B0: 00 3F 01 B8 00 BF 0D 00 6E 00 4E 00 0E 00 0E 00 .?......n.N.....
    | |     |   |     000002C0: C4 01 AF 00 0E 00 0E 0D 00 6D 00 4D 00 0D 00 0D .........m.M....
    | |     |   |     000002D0: 01 6D 01 D8 00 0D 00 0D 0A 00 2E 00 3E 00 BC 01 .m..........>...
    | |     |   |     000002E0: B3 02 00 09 00 19 0C 00 20 00 00 00 80 00 00 0A ........ .......
    | |     |   |     000002F0: 00 60 00 7E 00 60 01 BB 02 00 7F 00 08 FF 02 00 .`.~.`..........
    | |     |   |     00000300: 1B 00 7E FF FF FF FF FF FF FF FF FF FF 00 FE 36 ..~............6
    | |     |   |     00000310: 00 00 2E FF 00 00 2A FF 00 00 2B FF 00 00 1B FF ......*...+.....
    | |     |   |     00000320: FF FF 0E 00 2F 00 5C 00 2F 00 1C 00 2F 00 5C 00 ..../.\./.../.\.
    | |     |   |     00000330: 00 0A 00 00 00 0D FF 00 00 2D 00 FE 37 00 FE 38 .........-..7..8
    | |     |   |     00000340: 0E 00 3D 00 7C 00 3D 00 1C 00 3D 00 7C 00 00 18 ..=.|.=...=.|...
    | |     |   |     00000350: 46 00 00 30 00 00 31 00 00 32 00 00 33 00 00 34 F..0..1..2..3..4
    | |     |   |     00000360: 00 00 35 00 00 36 00 00 37 00 FE 39 00 00 38 00 ..5..6..7..9..8.
    | |     |   |     00000370: 00 39 FF FF FF 00 FE 24 00 FE 25 00 FE 26 00 FE .9.....$..%..&..
    | |     |   |     00000380: 22 00 FE 27 00 FE 28 FF 00 FE 2A FF 00 FE 32 00 "..'..(...*...2.
    | |     |   |     00000390: FE 35 00 FE 33 FF 00 FE 29 FF 00 FE 2B FF 00 FE .5..3...)...+...
    | |     |   |     000003A0: 34 FF 00 FE 2E 00 FE 30 00 FE 2D 00 FE 23 00 FE 4......0..-..#..
    | |     |   |     000003B0: 2F 00 FE 21 00 FE 31 00 FE 20 00 01 AC 00 01 AE /..!..1.. ......
    | |     |   |     000003C0: 00 01 AF 00 01 AD 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     000003D0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     000003E0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     000003F0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     00000400: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     00000410: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ................
    | |     |   |     00000420: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 11 ................
    | |     |   |     00000430: 02 FF 04 00 31 02 FF 04 00 32 02 FF 04 00 33 02 ....1....2....3.
    | |     |   |     00000440: FF 04 00 34 02 FF 04 00 35 02 FF 04 00 36 02 FF ...4....5....6..
    | |     |   |     00000450: 04 00 37 02 FF 04 00 38 02 FF 04 00 39 02 FF 04 ..7....8....9...
    | |     |   |     00000460: 00 30 02 FF 04 00 2D 02 FF 04 00 3D 02 FF 04 00 .0....-....=....
    | |     |   |     00000470: 70 02 FF 04 00 5D 02 FF 04 00 5B 03 FF 04 FF 01 p....]....[.....
    | |     |   |     00000480: 00 5B 03 FF 04 FF 01 00 5D 0E 04 39 05 72 06 7F .[......]..9.r..
    | |     |   |     00000490: 07 4A 00 48 01 49 0A 47 0F 70 10 34 11 42 12 4D .J.H.I.G.p.4.B.M
    | |     |   |     000004A0: 02 90 03 91 0E 92                               ......
    | |     |   |   "SleepPressTime" = 0
    | |     |   |   "IOClass" = "ApplePS2Keyboard"
    | |     |   |   "ActionSwipe4FingersLeft" = "3b d, 7c d, 7c u, 3b u"
    | |     |   |   "Make right modifier keys into Hangul and Hanja" = No
    | |     |   |   "RM,Version" = "org.rehabman.voodoo.driver.PS2Keyboard 1.8.25"
    | |     |   |   "ActionSwipe4FingersUp" = "67 d, 67 u"
    | |     |   |   "RM,Build" = "Debug-"
    | |     |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |     |   |   "IOProbeScore" = 0
    | |     |   |   "ActionSwipeUp" = "3b d, 7e d, 7e u, 3b u"
    | |     |   |   "Use ISO layout keyboard" = No
    | |     |   |   "ActionSwipeLeftFromEdge" = "3b d, 37 d, 1d d, 1d u, 37 u, 3b u"
    | |     |   | }
    | |     |   | 
    | |     |   +-o IOHIDKeyboardEventDevice  <class IOHIDKeyboardEventDevice, id 0x1000002dc, regi$
    | |     |   | | {
    | |     |   | |   "Transport" = "PS2"
    | |     |   | |   "HIDDefaultBehavior" = Yes
    | |     |   | |   "Product" = "Keyboard"
    | |     |   | |   "Manufacturer" = "Apple"
    | |     |   | |   "MaxInputReportSize" = 14
    | |     |   | |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=6})
    | |     |   | |   "MaxOutputReportSize" = 1
    | |     |   | |   "IOUserClientClass" = "IOHIDLibUserClient"
    | |     |   | |   "ReportDescriptor" = 
    | |     |   | |     00000000: 05 01 09 06 A1 01 05 07 19 E0 29 E7 15 00 25 01 ..........)...%.
    | |     |   | |     00000010: 75 01 95 08 81 02 95 01 75 08 81 01 95 02 75 01 u.......u.....u.
    | |     |   | |     00000020: 05 08 19 01 29 02 91 02 95 01 75 06 91 01 95 06 ....).....u.....
    | |     |   | |     00000030: 75 08 15 00 26 FF 00 05 07 19 00 29 FF 81 00 05 u...&......)....
    | |     |   | |     00000040: 0C 19 00 2A FF 00 95 06 75 08 15 00 26 FF 00 81 ...*....u...&...
    | |     |   | |     00000050: 00 C0                                           ..
    | |     |   | |   "IOCFPlugInTypes" = {"7DDEECA8-A7B4-11DA-8A0E-0014519758EF"="IOHIDFamily.kext$
    | |     |   | |   "VendorID" = 1452
    | |     |   | |   "HIDCompatibilityInterface" = Yes
    | |     |   | |   "PrimaryUsage" = 6
    | |     |   | |   "ProductID" = 65535
    | |     |   | |   "Elements" = ({"ReportID"=0,"ElementCookie"=1,"CollectionType"=1,"Type"=513,"$
    | |     |   | |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |     |   | |   "ReportInterval" = 8000
    | |     |   | |   "PrimaryUsagePage" = 1
    | |     |   | |   "MaxFeatureReportSize" = 0
    | |     |   | |   "InputReportElements" = ({"ReportID"=0,"ElementCookie"=538,"Size"=112,"Report$
    | |     |   | | }
    | |     |   | | 
    | |     |   | +-o IOHIDInterface  <class IOHIDInterface, id 0x1000002ed, registered, matched, a$
    | |     |   | | | {
    | |     |   | | |   "VendorID" = 1452
    | |     |   | | |   "Manufacturer" = "Apple"
    | |     |   | | |   "HIDDefaultBehavior" = Yes
    | |     |   | | |   "ReportInterval" = 8000
    | |     |   | | |   "Product" = "Keyboard"
    | |     |   | | |   "PrimaryUsage" = 6
    | |     |   | | |   "PrimaryUsagePage" = 1
    | |     |   | | |   "Transport" = "PS2"
    | |     |   | | |   "ProductID" = 65535
    | |     |   | | |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=6})
    | |     |   | | | }
    | |     |   | | | 
    | |     |   | | +-o IOHIDEventDriver  <class IOHIDEventDriver, id 0x1000002ee, registered, matc$
    | |     |   | |   | {
    | |     |   | |   |   "IOUserClientClass" = "IOHIDEventServiceUserClient"
    | |     |   | |   |   "VersionNumber" = 0
    | |     |   | |   |   "VendorID" = 1452
    | |     |   | |   |   "DebugState" = {"LastReportTime"=137315363}
    | |     |   | |   |   "RelativePointer" = {"Elements"=()}
    | |     |   | |   |   "Scroll" = {"Elements"=()}
    | |     |   | |   |   "Product" = "Keyboard"
    | |     |   | |   |   "Transport" = "PS2"
    | |     |   | |   |   "HIDKeyboardSupportedModifiers" = 18751743
    | |     |   | |   |   "GameControllerType" = 0
    | |     |   | |   |   "Keyboard" = {"Elements"=({"UnitExponent"=0,"IsRelative"=No,"UsagePage"=7$
    | |     |   | |   |   "Manufacturer" = "Apple"
    | |     |   | |   |   "LED" = {"Elements"=({"UnitExponent"=0,"IsRelative"=No,"UsagePage"=8,"Max$
    | |     |   | |   |   "ProductID" = 65535
    | |     |   | |   |   "IOPersonalityPublisher" = "com.apple.iokit.IOHIDEventDriver"
    | |     |   | |   |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=6})
    | |     |   | |   |   "GameControllerPointer" = {"Elements"=({"UnitExponent"=0,"IsRelative"=No,$
    | |     |   | |   |   "MultiAxisPointer" = {"Elements"=(),"AxisCapabilities"=0}
    | |     |   | |   |   "ReportInterval" = 8000
    | |     |   | |   |   "VendorIDSource" = 0
    | |     |   | |   |   "HIDEventServiceProperties" = {"HIDMouseKeysOptionToggles"=0,"JitterNoCli$
    | |     |   | |   |   "HIDKeyboardKeysDefined" = Yes
    | |     |   | |   |   "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
    | |     |   | |   |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.$
    | |     |   | |   |   "IOProviderClass" = "IOHIDInterface"
    | |     |   | |   |   "HIDAccelCurves" = ({"HIDAccelGainLinear"=65536,"HIDAccelIndex"=0,"HIDAcc$
    | |     |   | |   |   "LocationID" = 0
    | |     |   | |   |   "IOClass" = "IOHIDEventDriver"
    | |     |   | |   |   "HIDServiceSupport" = Yes
    | |     |   | |   |   "HIDDefaultBehavior" = ""
    | |     |   | |   |   "CountryCode" = 0
    | |     |   | |   |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |     |   | |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |     |   | |   |   "StandardType" = 0
    | |     |   | |   |   "IOProbeScore" = 1200
    | |     |   | |   | }
    | |     |   | |   | 
    | |     |   | |   +-o IOHIDEventServiceUserClient  <class IOHIDEventServiceUserClient, id 0x100$
    | |     |   | |       {
    | |     |   | |         "DebugState" = {"LastEventTime"=149538273,"LastEventType"=3}
    | |     |   | |         "IOUserClientCreator" = "pid 98, hidd"
    | |     |   | |       }
    | |     |   | |       
    | |     |   | +-o IOHIDLibUserClient  <class IOHIDLibUserClient, id 0x1000003a5, !registered, !$
    | |     |   | |   {
    | |     |   | |     "IOUserClientCreator" = "pid 81, sleepwatcher"
    | |     |   | |   }
    | |     |   | |   
    | |     |   | +-o IOHIDLibUserClient  <class IOHIDLibUserClient, id 0x10000040d, !registered, !$
    | |     |   | |   {
    | |     |   | |     "IOUserClientCreator" = "pid 94, loginwindow"
    | |     |   | |   }
    | |     |   | |   
    | |     |   | +-o IOHIDLibUserClient  <class IOHIDLibUserClient, id 0x100000464, !registered, !$
    | |     |   |     {
    | |     |   |       "IOUserClientCreator" = "pid 246, UserEventAgent"
    | |     |   |     }
    | |     |   |     
    | |     |   +-o IOHIDSystem  <class IOHIDSystem, id 0x1000002d4, registered, matched, active, b$
    | |     |     | {
    | |     |     |   "IOClass" = "IOHIDSystem"
    | |     |     |   "HIDScrollCountMaxTimeDeltaBetween" = 600
    | |     |     |   "IOResourceMatch" = "IOBSD"
    | |     |     |   "HIDServiceGlobalModifiersUsage" = 1
    | |     |     |   "IOProviderClass" = "IOResources"
    | |     |     |   "IOProbeScore" = 0
    | |     |     |   "HIDIdleTime" = 240952562
    | |     |     |   "HIDScrollCountIgnoreMomentumScrolls" = Yes
    | |     |     |   "HIDScrollCountAccelerationFactor" = 163840
    | |     |     |   "HIDServiceSupport" = Yes
    | |     |     |   "HIDScrollCountMouseCanReset" = Yes
    | |     |     |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.kext$
    | |     |     |   "HIDScrollCountMinDeltaToSustain" = 20
    | |     |     |   "CursorState" = {"SetCursorTime"=1778275847825,"MoveCursorTime"=19932022102,"$
    | |     |     |   "IOMatchCategory" = "IOHID"
    | |     |     |   "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
    | |     |     |   "HIDScrollCountBootDefault" = {"HIDScrollCountMinDeltaToStart"=30,"HIDScrollC$
    | |     |     |   "PrimaryUsage" = 23
    | |     |     |   "HIDPowerOnDelayNS" = 500000000
    | |     |     |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |     |     |   "PrimaryUsagePage" = 65280
    | |     |     |   "HIDScrollCountMinDeltaToStart" = 30
    | |     |     |   "HIDScrollCountMaxTimeDeltaToSustain" = 250
    | |     |     |   "HIDParameters" = {"HIDMouseKeysOptionToggles"=0,"JitterNoClick"=1,"ActuateDe$
    | |     |     |   "HIDScrollCountMax" = 2000
    | |     |     | }
    | |     |     | 
    | |     |     +-o IOHIDEventSystemUserClient  <class IOHIDEventSystemUserClient, id 0x100000381$
    | |     |     |   {
    | |     |     |     "IOUserClientCrossEndianCompatible" = Yes
    | |     |     |     "IOUserClientCreator" = "pid 98, hidd"
    | |     |     |   }
    | |     |     |   
    | |     |     +-o IOHIDUserClient  <class IOHIDUserClient, id 0x1000003cc, !registered, !matche$
    | |     |     |   {
    | |     |     |     "IOUserClientCrossEndianCompatible" = Yes
    | |     |     |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |     |     |   }
    | |     |     |   
    | |     |     +-o IOHIDParamUserClient  <class IOHIDParamUserClient, id 0x1000003cf, !registere$
    | |     |         {
    | |     |           "IOUserClientCrossEndianCompatible" = Yes
    | |     |           "IOUserClientCreator" = "pid 255, Finder"
    | |     |         }
    | |     |         
    | |     +-o ApplePS2MouseDevice  <class ApplePS2MouseDevice, id 0x1000002ba, registered, matche$
    | |       | {
    | |       | }
    | |       | 
    | |       +-o ApplePS2SynapticsTouchPad  <class ApplePS2SynapticsTouchPad, id 0x1000002bc, regi$
    | |         | {
    | |         |   "StickyMultiFingerScrolling" = No
    | |         |   "UnitsPerMMX" = 50
    | |         |   "DisableZoneBottom" = 4200
    | |         |   "HIDPointerConvertAbsolute" = <00>
    | |         |   "IOProviderClass" = "ApplePS2MouseDevice"
    | |         |   "HIDScrollResolution" = 26214400
    | |         |   "MomentumScrollTimer" = 10000000
    | |         |   "SwipeDeltaY" = 800
    | |         |   "HIDResetPointer" = Yes
    | |         |   "ScrollDeltaThreshY" = 0
    | |         |   "BogusDeltaThreshY" = 0
    | |         |   "HIDClickTime" = 800000000
    | |         |   "ZoneRight" = 5200
    | |         |   "IOClass" = "ApplePS2SynapticsTouchPad"
    | |         |   "FakeMiddleButton" = Yes
    | |         |   "StickyVerticalScrolling" = No
    | |         |   "UnsmoothInput" = Yes
    | |         |   "HIDInterfaceID" = 5
    | |         |   "DisableZoneRight" = 1700
    | |         |   "VendorID" = 1452
    | |         |   "MaxTapTime" = 130000000
    | |         |   "HIDPointerResolution" = 26214400
    | |         |   "MomentumScrollMultiplier" = 98
    | |         |   "UnitsPerMMY" = 50
    | |         |   "Platform Profile" = {"Default"={"CircularScrollTrigger"=0,"DisableZoneBottom"=$
    | |         |   "DoubleTapThresholdX" = 100
    | |         |   "RM,Build" = "Debug-"
    | |         |   "Revision" = 24
    | |         |   "EdgeLeft" = 1700
    | |         |   "MiddleClickTime" = 100000000
    | |         |   "PalmNoAction Permanent" = 1
    | |         |   "TrackpadSecondaryClickCorners" = Yes
    | |         |   "Clicking" = Yes
    | |         |   "DynamicEWMode" = No
    | |         |   "RightClickZoneTop" = 2000
    | |         |   "ScrollResolution" = 400
    | |         |   "ClickPadClickTime" = 300000000
    | |         |   "DisableZoneLeft" = 0
    | |         |   "MultiFingerWLimit" = 9
    | |         |   "TrackpadCornerSecondaryClick" = 0
    | |         |   "IOProbeScore" = 6000
    | |         |   "MouseScrollMultiplierY" = 20
    | |         |   "ButtonCount" = 3
    | |         |   "DragLock" = No
    | |         |   "HIDScrollZoomModifierMask" = 0
    | |         |   "SupportsGestureScrolling" = Yes
    | |         |   "ZLimit" = 115
    | |         |   "TrackpadScroll" = Yes
    | |         |   "MouseCount" = 0
    | |         |   "CenterX" = 3000
    | |         |   "ApplePreferenceIdentifier" = "com.apple.AppleMultitouchTrackpad"
    | |         |   "ZoneLeft" = 1700
    | |         |   "ZoneTop" = 99999
    | |         |   "HIDSubinterfaceID" = 2
    | |         |   "SkipPassThrough" = No
    | |         |   "RM,Version" = "org.rehabman.voodoo.driver.PS2Trackpad 1.8.25"
    | |         |   "HIDVirtualDevice" = No
    | |         |   "UseHighRate" = Yes
    | |         |   "TapThresholdY" = 50
    | |         |   "Merged Configuration" = {"CircularScrollTrigger"=0,"DisableZoneBottom"=4200,"D$
    | |         |   "CircularScrollTrigger" = 0
    | |         |   "WakeDelay" = 1000
    | |         |   "HIDPointerAccelerationType" = "HIDTrackpadAcceleration"
    | |         |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |         |   "HIDScrollAccelCurvesDebug" = ("Non Parametric: desired = 0x00008000; devScale $
    | |         |   "TrackpadThreeFingerDrag" = Yes
    | |         |   "CircularScrollDivisor" = 0
    | |         |   "Transport" = "PS2"
    | |         |   "HIDPointerContactToMove" = <00>
    | |         |   "MaxDragTime" = 180000000
    | |         |   "SmoothInput" = Yes
    | |         |   "ImmediateClick" = No
    | |         |   "HIDKind" = 2
    | |         |   "CFBundleIdentifier" = "org.rehabman.voodoo.driver.PS2Trackpad"
    | |         |   "DivisorX" = 5
    | |         |   "EdgeRight" = 5200
    | |         |   "Product" = "Trackpad"
    | |         |   "HIDScrollResolutionY" = 26214400
    | |         |   "DivisorY" = 5
    | |         |   "MultiFingerHorizontalDivisor" = 13
    | |         |   "MultiFingerVerticalDivisor" = 13
    | |         |   "HIDScrollAccelerationType" = "HIDTrackpadScrollAcceleration"
    | |         |   "SwapDoubleTriple" = No
    | |         |   "TrackpadRightClick" = Yes
    | |         |   "FingerZ" = 30
    | |         |   "ScrollDeltaThreshX" = 0
    | |         |   "RM,TrackpadInfo" = "type 0x47, version 8.2"
    | |         |   "DragLockTempMask" = 1048592
    | |         |   "RightClickZoneLeft" = 3800
    | |         |   "DisableZoneControl" = 0
    | |         |   "HIDDeviceEventID" = 700
    | |         |   "ZoneBottom" = 0
    | |         |   "FingerChangeIgnoreDeltas" = 3
    | |         |   "TrackpadEmbedded" = Yes
    | |         |   "MT Built-in" = Yes
    | |         |   "ClickPadTrackBoth" = Yes
    | |         |   "MTHIDDevice" = Yes
    | |         |   "DragExitDelayTime" = 750000000
    | |         |   "MouseMiddleScroll" = Yes
    | |         |   "OutsidezoneNoAction When Typing" = 1
    | |         |   "VerticalScrollDivisor" = 0
    | |         |   "StickyHorizontalScrolling" = No
    | |         |   "TapThresholdX" = 50
    | |         |   "HIDPointerAccelerationTable" = 
    | |         |     00000000: 00 00 80 00 55 53 42 2A 00 07 00 00 00 00 00 02 ....USB*........
    | |         |     00000010: 00 04 00 00 00 04 00 00 00 10 00 00 00 10 00 00 ................
    | |         |     00000020: 00 00 20 00 00 0D 00 00 80 00 00 00 80 00 00 01 .. .............
    | |         |     00000030: 40 00 00 01 80 00 00 02 00 00 00 02 E0 00 00 03 @...............
    | |         |     00000040: 00 00 00 04 E0 00 00 04 00 00 00 07 40 00 00 05 ............@...
    | |         |     00000050: 00 00 00 0A 00 00 00 06 00 00 00 0D 40 00 00 08 ............@...
    | |         |     00000060: 00 00 00 16 00 00 00 0A C0 00 00 23 00 00 00 0D ...........#....
    | |         |     00000070: 00 00 00 2F 00 00 00 0E C0 00 00 38 C0 00 00 10 .../.......8....
    | |         |     00000080: 40 00 00 41 00 00 00 11 C0 00 00 48 C0 00 00 00 @..A.......H....
    | |         |     00000090: 50 00 00 0F 00 00 80 00 00 00 80 00 00 01 00 00 P...............
    | |         |     000000A0: 00 01 40 00 00 01 80 00 00 02 40 00 00 02 00 00 ..@.......@.....
    | |         |     000000B0: 00 03 80 00 00 02 80 00 00 04 E0 00 00 03 00 00 ................
    | |         |     000000C0: 00 06 60 00 00 04 00 00 00 0A 00 00 00 05 00 00 ..`.............
    | |         |     000000D0: 00 0E 40 00 00 06 00 00 00 13 40 00 00 08 00 00 ..@.......@.....
    | |         |     000000E0: 00 1E C0 00 00 0A C0 00 00 2E C0 00 00 0D 00 00 ................
    | |         |     000000F0: 00 3C 80 00 00 0E C0 00 00 47 00 00 00 10 40 00 .<.......G....@.
    | |         |     00000100: 00 4F C0 00 00 11 C0 00 00 58 80 00 00 00 80 00 .O.......X......
    | |         |     00000110: 00 0F 00 00 80 00 00 00 80 00 00 01 00 00 00 01 ................
    | |         |     00000120: 60 00 00 01 80 00 00 02 A0 00 00 02 00 00 00 04 `...............
    | |         |     00000130: 40 00 00 02 80 00 00 06 00 00 00 03 00 00 00 08 @...............
    | |         |     00000140: 00 00 00 04 00 00 00 0D 00 00 00 05 00 00 00 12 ................
    | |         |     00000150: C0 00 00 06 00 00 00 19 00 00 00 08 00 00 00 28 ...............(
    | |         |     00000160: 00 00 00 0A C0 00 00 3B C0 00 00 0D 00 00 00 4B .......;.......K
    | |         |     00000170: 80 00 00 0E C0 00 00 57 40 00 00 10 40 00 00 60 .......W@...@..`
    | |         |     00000180: 40 00 00 11 C0 00 00 69 00 00 00 00 B0 00 00 0F @......i........
    | |         |     00000190: 00 00 80 00 00 00 80 00 00 01 00 00 00 01 A0 00 ................
    | |         |     000001A0: 00 01 80 00 00 03 00 00 00 02 00 00 00 05 00 00 ................
    | |         |     000001B0: 00 02 80 00 00 07 40 00 00 03 00 00 00 09 C0 00 ......@.........
    | |         |     000001C0: 00 04 00 00 00 10 40 00 00 05 00 00 00 17 80 00 ......@.........
    | |         |     000001D0: 00 06 00 00 00 1F C0 00 00 08 00 00 00 32 00 00 .............2..
    | |         |     000001E0: 00 0A C0 00 00 4A 00 00 00 0D 00 00 00 5C 80 00 .....J.......\..
    | |         |     000001F0: 00 0E C0 00 00 69 00 00 00 10 40 00 00 72 C0 00 .....i....@..r..
    | |         |     00000200: 00 11 C0 00 00 7A C0 00 00 00 E0 00 00 0F 00 00 .....z..........
    | |         |     00000210: 80 00 00 00 A0 00 00 01 00 00 00 01 C0 00 00 01 ................
    | |         |     00000220: 80 00 00 03 60 00 00 02 00 00 00 05 E0 00 00 02 ....`...........
    | |         |     00000230: 80 00 00 08 A0 00 00 03 00 00 00 0B C0 00 00 04 ................
    | |         |     00000240: 00 00 00 13 C0 00 00 05 00 00 00 1D 40 00 00 06 ............@...
    | |         |     00000250: 00 00 00 27 C0 00 00 08 00 00 00 3D C0 00 00 0A ...'.......=....
    | |         |     00000260: C0 00 00 59 00 00 00 0D 00 00 00 6D C0 00 00 0E ...Y.......m....
    | |         |     00000270: C0 00 00 7B 40 00 00 10 40 00 00 85 40 00 00 11 ...{@...@...@...
    | |         |     00000280: C0 00 00 8C 40 00 00 01 00 00 00 0F 00 00 80 00 ....@...........
    | |         |     00000290: 00 00 C0 00 00 01 00 00 00 02 00 00 00 01 80 00 ................
    | |         |     000002A0: 00 03 E0 00 00 02 00 00 00 06 C0 00 00 02 80 00 ................
    | |         |     000002B0: 00 0A 40 00 00 03 00 00 00 0E 60 00 00 04 00 00 ..@.......`.....
    | |         |     000002C0: 00 18 C0 00 00 05 00 00 00 24 C0 00 00 06 00 00 .........$......
    | |         |     000002D0: 00 32 C0 00 00 08 00 00 00 4D 40 00 00 0A C0 00 .2.......M@.....
    | |         |     000002E0: 00 6E 80 00 00 0D 00 00 00 83 00 00 00 0E C0 00 .n..............
    | |         |     000002F0: 00 8F 40 00 00 10 40 00 00 97 00 00 00 11 C0 00 ..@...@.........
    | |         |     00000300: 00 9C 40 00                                     ..@.
    | |         |   "CenterY" = 3000
    | |         |   "HorizontalScrollDivisor" = 0
    | |         |   "HIDScrollAccelerationTable" = 
    | |         |     00000000: 00 00 80 00 55 53 42 2A 00 07 00 00 00 00 00 01 ....USB*........
    | |         |     00000010: 00 01 00 00 00 01 00 00 00 00 20 00 00 10 00 00 .......... .....
    | |         |     00000020: 71 3B 00 00 4C E3 00 03 00 00 00 07 60 00 00 04 q;..L.......`...
    | |         |     00000030: C0 00 00 0E 80 00 00 06 F1 4A 00 17 E9 5E 00 09 .........J...^..
    | |         |     00000040: 57 82 00 23 10 5A 00 0B 67 A1 00 2C 11 7B 00 0D W..#.Z..g..,.{..
    | |         |     00000050: 8D D4 00 34 DD 3A 00 0F 7E 9A 00 3B D0 B8 00 12 ...4.:..~..;....
    | |         |     00000060: 58 A0 00 46 5D 35 00 15 00 00 00 4E D9 D8 00 17 X..F]5.....N....
    | |         |     00000070: C0 00 00 55 CA ED 00 1A B3 E5 00 5B 61 50 00 1D ...U.......[aP..
    | |         |     00000080: 90 00 00 5E D2 AA 00 20 BE F9 00 61 20 CB 00 24 ...^... ...a ..$
    | |         |     00000090: 2D 7B 00 62 75 EF 00 27 B0 00 00 63 46 5F 00 00 -{.bu..'...cF_..
    | |         |     000000A0: 80 00 00 13 00 00 71 3B 00 00 56 7F 00 01 00 00 ......q;..V.....
    | |         |     000000B0: 00 02 E0 00 00 02 00 00 00 09 60 00 00 03 00 00 ..........`.....
    | |         |     000000C0: 00 12 00 00 00 04 C0 00 00 20 C0 00 00 06 80 00 ......... ......
    | |         |     000000D0: 00 30 80 00 00 08 6A 79 00 41 FD B6 00 0A ED B5 .0....jy.A......
    | |         |     000000E0: 00 57 86 6E 00 0D 01 D8 00 6B 3D 39 00 0E FD 7F .W.n.....k=9....
    | |         |     000000F0: 00 81 04 70 00 10 CB 98 00 91 D4 56 00 12 68 B9 ...p.......V..h.
    | |         |     00000100: 00 9E DD 50 00 13 E7 3F 00 A8 A4 0A 00 17 02 E7 ...P...?........
    | |         |     00000110: 00 B6 7D 92 00 1A 2D DC 00 C0 44 4E 00 1D 58 D0 ..}...-...DN..X.
    | |         |     00000120: 00 C5 F8 3A 00 20 DF 92 00 CA DB 98 00 24 38 6E ...:. .......$8n
    | |         |     00000130: 00 CE EE 65 00 27 A0 97 00 D2 30 A3 00 00 B0 00 ...e.'....0.....
    | |         |     00000140: 00 14 00 00 71 3B 00 00 61 4E 00 00 C0 00 00 01 ....q;..aN......
    | |         |     00000150: C0 00 00 01 00 00 00 03 60 00 00 02 00 00 00 0C ........`.......
    | |         |     00000160: 20 00 00 03 00 00 00 16 E0 00 00 04 C0 00 00 29  ..............)
    | |         |     00000170: C0 00 00 06 40 00 00 3A C0 00 00 07 CE 82 00 4F ....@..:.......O
    | |         |     00000180: EC E7 00 0A 05 80 00 6A 3C AE 00 0B EB 9F 00 84 .......j<.......
    | |         |     00000190: C0 A4 00 0D 91 0B 00 9F 47 E1 00 0F 38 C8 00 B5 ........G...8...
    | |         |     000001A0: 83 6F 00 10 FE 4F 00 C6 A6 C4 00 12 CD 51 00 D4 .o...O.......Q..
    | |         |     000001B0: 78 23 00 15 EA 66 00 E4 CA C7 00 19 A1 56 00 F2 x#...f.......V..
    | |         |     000001C0: A1 66 00 1D 42 BF 00 FB 7D 7C 00 21 0B 82 01 01 .f..B...}|.!....
    | |         |     000001D0: 69 74 00 24 4B 6D 01 05 52 88 00 27 A0 00 01 08 it.$Km..R..'....
    | |         |     000001E0: 2B 8C 00 00 E0 00 00 14 00 00 71 3B 00 00 6D 77 +.........q;..mw
    | |         |     000001F0: 00 00 C0 00 00 01 E0 00 00 01 00 00 00 03 E0 00 ................
    | |         |     00000200: 00 02 00 00 00 0E 80 00 00 03 00 00 00 1C 40 00 ..............@.
    | |         |     00000210: 00 04 C0 00 00 34 00 00 00 06 00 00 00 47 40 00 .....4.......G@.
    | |         |     00000220: 00 07 37 8C 00 5C BE E1 00 09 00 00 00 80 C0 00 ..7..\..........
    | |         |     00000230: 00 0A 80 00 00 A1 80 00 00 0B CF B2 00 BD 4E D4 ..............N.
    | |         |     00000240: 00 0D 35 C9 00 DA 76 29 00 0E FB 4F 00 F2 85 E2 ..5...v)...O....
    | |         |     00000250: 00 11 2E EE 01 09 25 A2 00 15 25 0F 01 1F 57 C4 ......%...%...W.
    | |         |     00000260: 00 19 3F 68 01 2C D1 2A 00 1D 0A 19 01 35 0A C6 ..?h.,.*.....5..
    | |         |     00000270: 00 20 F3 E5 01 3A 71 1E 00 24 40 11 01 3D D7 76 . ...:q..$@..=.v
    | |         |     00000280: 00 27 9F 56 01 40 C1 D6 00 00 50 00 00 13 00 00 .'.V.@....P.....
    | |         |     00000290: 71 3B 00 00 4B B0 00 01 00 00 00 02 60 00 00 02 q;..K.......`...
    | |         |     000002A0: 00 00 00 06 E0 00 00 03 00 00 00 0C 60 00 00 04 ............`...
    | |         |     000002B0: C0 00 00 17 00 00 00 06 C0 00 00 24 00 00 00 09 ...........$....
    | |         |     000002C0: 00 00 00 32 00 00 00 0B 3D 6E 00 41 67 80 00 0D ...2....=n.Ag...
    | |         |     000002D0: 70 4F 00 50 C1 A1 00 0F AC 4D 00 60 49 33 00 11 pO.P.....M.`I3..
    | |         |     000002E0: A8 1D 00 6E 4D 4C 00 13 4F D6 00 77 D5 90 00 14 ...nML..O..w....
    | |         |     000002F0: D0 7E 00 7E DB A3 00 17 7A 1D 00 86 D8 5D 00 1A .~.~....z....]..
    | |         |     00000300: 82 87 00 8E 9F A5 00 1D 89 E9 00 93 BE 79 00 20 .............y. 
    | |         |     00000310: DF F2 00 97 5C 5B 00 24 3B 42 00 99 8B BD 00 27 ....\[.$;B.....'
    | |         |     00000320: A0 38 00 9A 71 D7 00 01 00 00 00 15 00 00 71 3B .8..q.........q;
    | |         |     00000330: 00 00 56 7F 00 00 C0 00 00 02 20 00 00 01 00 00 ..V....... .....
    | |         |     00000340: 00 04 80 00 00 01 80 00 00 0A 80 00 00 02 00 00 ................
    | |         |     00000350: 00 11 A0 00 00 03 00 00 00 21 80 00 00 04 C0 00 .........!......
    | |         |     00000360: 00 3E 80 00 00 05 C0 00 00 54 40 00 00 06 C0 00 .>.......T@.....
    | |         |     00000370: 00 6B 00 00 00 08 00 00 00 8C 40 00 00 09 00 00 .k........@.....
    | |         |     00000380: 00 A9 80 00 00 0A 40 00 00 CA C0 00 00 0B C0 00 ......@.........
    | |         |     00000390: 00 F4 C0 00 00 0D C0 00 01 24 00 00 00 10 00 00 .........$......
    | |         |     000003A0: 01 44 9F D2 00 14 40 00 01 5E 3D CC 00 19 00 00 .D....@..^=.....
    | |         |     000003B0: 01 6E BB 18 00 1C D0 00 01 73 EF C0 00 20 E0 00 .n.......s... ..
    | |         |     000003C0: 01 78 6F C0 00 24 20 00 01 7A 6F C0 00 27 A0 00 .xo..$ ..zo..'..
    | |         |     000003D0: 01 7C 24 68                                     .|$h
    | |         |   "EdgeBottom" = 1700
    | |         |   "TrackpadMomentumScroll" = Yes
    | |         |   "MouseMultiplierX" = 20
    | |         |   "BogusDeltaThreshX" = 0
    | |         |   "MouseScrollMultiplierX" = 20
    | |         |   "ProductID" = 547
    | |         |   "MomentumScrollDivisor" = 100
    | |         |   "Resolution" = 400
    | |         |   "SwipeDeltaX" = 800
    | |         |   "TrackpadFourFingerGestures" = No
    | |         |   "EdgeTop" = 4200
    | |         |   "PalmNoAction When Typing" = 1
    | |         |   "USBMouseStopsTrackpad" = 0
    | |         |   "RightClickZoneBottom" = 0
    | |         |   "RightClickZoneRight" = 99999
    | |         |   "HIDScrollResolutionX" = 13107200
    | |         |   "DisableZoneTop" = 99999
    | |         |   "MomentumScrollThreshY" = 18
    | |         |   "MouseMultiplierY" = 20
    | |         |   "MomentumScrollSamplesMin" = 3
    | |         |   "ApplePreferenceCapability" = Yes
    | |         |   "HIDPointerButtonCount" = 3
    | |         |   "QuietTimeAfterTyping" = 500000000
    | |         |   "Dragging" = No
    | |         |   "DoubleTapThresholdY" = 100
    | |         |   "TrackpadHorizScroll" = 1
    | |         | }
    | |         | 
    | |         +-o IOHIDPointingEventDevice  <class IOHIDPointingEventDevice, id 0x1000002ec, regi$
    | |         | | {
    | |         | |   "MaxOutputReportSize" = 0
    | |         | |   "InputReportElements" = ({"ReportID"=0,"ElementCookie"=15,"Size"=72,"ReportCo$
    | |         | |   "ReportInterval" = 8000
    | |         | |   "VendorID" = 1452
    | |         | |   "Product" = "Trackpad"
    | |         | |   "HIDCompatibilityInterface" = Yes
    | |         | |   "PrimaryUsage" = 2
    | |         | |   "ProductID" = 65535
    | |         | |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=2},{"DeviceUsagePage$
    | |         | |   "Transport" = "PS2"
    | |         | |   "HIDDefaultBehavior" = Yes
    | |         | |   "ReportDescriptor" = 
    | |         | |     00000000: 05 01 09 02 A1 01 05 09 19 01 29 08 15 00 25 01 ..........)...%.
    | |         | |     00000010: 95 08 75 01 81 02 95 00 75 01 81 00 05 01 09 01 ..u.....u.......
    | |         | |     00000020: A1 00 09 30 09 31 16 01 80 26 FF 7F 36 00 00 46 ...0.1...&..6..F
    | |         | |     00000030: 00 00 65 00 55 00 09 32 75 10 95 03 81 06 95 01 ..e.U..2u.......
    | |         | |     00000040: 75 10 16 01 80 26 FF 7F 09 38 81 06 C0 C0       u....&...8....
    | |         | |   "Elements" = ({"ReportID"=0,"ElementCookie"=1,"CollectionType"=1,"Type"=513,"$
    | |         | |   "MaxFeatureReportSize" = 0
    | |         | |   "Manufacturer" = "Apple"
    | |         | |   "PrimaryUsagePage" = 1
    | |         | |   "MaxInputReportSize" = 9
    | |         | | }
    | |         | | 
    | |         | +-o IOHIDInterface  <class IOHIDInterface, id 0x1000002ef, registered, matched, a$
    | |         |   | {
    | |         |   |   "VendorID" = 1452
    | |         |   |   "Manufacturer" = "Apple"
    | |         |   |   "HIDDefaultBehavior" = Yes
    | |         |   |   "ReportInterval" = 8000
    | |         |   |   "Product" = "Trackpad"
    | |         |   |   "PrimaryUsage" = 2
    | |         |   |   "PrimaryUsagePage" = 1
    | |         |   |   "Transport" = "PS2"
    | |         |   |   "ProductID" = 65535
    | |         |   |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=2},{"DeviceUsagePa$
    | |         |   | }
    | |         |   | 
    | |         |   +-o IOHIDEventDriver  <class IOHIDEventDriver, id 0x100000337, registered, matc$
    | |         |     | {
    | |         |     |   "IOUserClientClass" = "IOHIDEventServiceUserClient"
    | |         |     |   "VersionNumber" = 0
    | |         |     |   "VendorID" = 1452
    | |         |     |   "DebugState" = {"LastReportTime"=18686827884}
    | |         |     |   "HIDPointerResolution" = 26214400
    | |         |     |   "RelativePointer" = {"Elements"=({"UnitExponent"=0,"IsRelative"=Yes,"Usag$
    | |         |     |   "Scroll" = {"Elements"=({"UnitExponent"=0,"IsRelative"=Yes,"UsagePage"=1,$
    | |         |     |   "Product" = "Trackpad"
    | |         |     |   "Transport" = "PS2"
    | |         |     |   "HIDPointerAccelerationType" = "HIDMouseAcceleration"
    | |         |     |   "GameControllerType" = 0
    | |         |     |   "Keyboard" = {"Elements"=()}
    | |         |     |   "HIDScrollAccelerationType" = "HIDMouseScrollAcceleration"
    | |         |     |   "Manufacturer" = "Apple"
    | |         |     |   "LED" = {"Elements"=()}
    | |         |     |   "IOPersonalityPublisher" = "com.apple.iokit.IOHIDEventDriverSafeBoot"
    | |         |     |   "DeviceUsagePairs" = ({"DeviceUsagePage"=1,"DeviceUsage"=2},{"DeviceUsage$
    | |         |     |   "ProductID" = 65535
    | |         |     |   "HIDScrollResolution" = 589824
    | |         |     |   "GameControllerPointer" = {"Elements"=(),"GameControllerCapabilities"=0}
    | |         |     |   "MultiAxisPointer" = {"Elements"=(),"AxisCapabilities"=0}
    | |         |     |   "HIDCompatibilityInterface" = Yes
    | |         |     |   "ReportInterval" = 8000
    | |         |     |   "HIDPointerButtonCount" = 8
    | |         |     |   "VendorIDSource" = 0
    | |         |     |   "HIDEventServiceProperties" = {"HIDMouseKeysOptionToggles"=0,"JitterNoCli$
    | |         |     |   "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
    | |         |     |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.$
    | |         |     |   "IOProviderClass" = "IOHIDInterface"
    | |         |     |   "LocationID" = 0
    | |         |     |   "IOClass" = "IOHIDEventDriver"
    | |         |     |   "HIDServiceSupport" = Yes
    | |         |     |   "HIDDefaultBehavior" = ""
    | |         |     |   "CountryCode" = 0
    | |         |     |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |         |     |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |         |     |   "StandardType" = 0
    | |         |     |   "IOProbeScore" = 1200
    | |         |     | }
    | |         |     | 
    | |         |     +-o IOHIDEventServiceUserClient  <class IOHIDEventServiceUserClient, id 0x100$
    | |         |         {
    | |         |           "DebugState" = {"LastEventTime"=19741271034,"LastEventType"=17}
    | |         |           "IOUserClientCreator" = "pid 98, hidd"
    | |         |         }
    | |         |         
    | |         +-o IOHIDSystem  <class IOHIDSystem, id 0x1000002d4, registered, matched, active, b$
    | |           | {
    | |           |   "IOClass" = "IOHIDSystem"
    | |           |   "HIDScrollCountMaxTimeDeltaBetween" = 600
    | |           |   "IOResourceMatch" = "IOBSD"
    | |           |   "HIDServiceGlobalModifiersUsage" = 1
    | |           |   "IOProviderClass" = "IOResources"
    | |           |   "IOProbeScore" = 0
    | |           |   "HIDIdleTime" = 244136168
    | |           |   "HIDScrollCountIgnoreMomentumScrolls" = Yes
    | |           |   "HIDScrollCountAccelerationFactor" = 163840
    | |           |   "HIDServiceSupport" = Yes
    | |           |   "HIDScrollCountMouseCanReset" = Yes
    | |           |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.kext$
    | |           |   "HIDScrollCountMinDeltaToSustain" = 20
    | |           |   "CursorState" = {"SetCursorTime"=1778279031438,"MoveCursorTime"=19935205715,"$
    | |           |   "IOMatchCategory" = "IOHID"
    | |           |   "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
    | |           |   "HIDScrollCountBootDefault" = {"HIDScrollCountMinDeltaToStart"=30,"HIDScrollC$
    | |           |   "PrimaryUsage" = 23
    | |           |   "HIDPowerOnDelayNS" = 500000000
    | |           |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |           |   "PrimaryUsagePage" = 65280
    | |           |   "HIDScrollCountMinDeltaToStart" = 30
    | |           |   "HIDScrollCountMaxTimeDeltaToSustain" = 250
    | |           |   "HIDParameters" = {"HIDMouseKeysOptionToggles"=0,"JitterNoClick"=1,"ActuateDe$
    | |           |   "HIDScrollCountMax" = 2000
    | |           | }
    | |           | 
    | |           +-o IOHIDEventSystemUserClient  <class IOHIDEventSystemUserClient, id 0x100000381$
    | |           |   {
    | |           |     "IOUserClientCrossEndianCompatible" = Yes
    | |           |     "IOUserClientCreator" = "pid 98, hidd"
    | |           |   }
    | |           |   
    | |           +-o IOHIDUserClient  <class IOHIDUserClient, id 0x1000003cc, !registered, !matche$
    | |           |   {
    | |           |     "IOUserClientCrossEndianCompatible" = Yes
    | |           |     "IOUserClientCreator" = "pid 128, WindowServer"
    | |           |   }
    | |           |   
    | |           +-o IOHIDParamUserClient  <class IOHIDParamUserClient, id 0x1000003cf, !registere$
    | |               {
    | |                 "IOUserClientCrossEndianCompatible" = Yes
    | |                 "IOUserClientCreator" = "pid 255, Finder"
    | |               }
    | |               
    | +-o PDRC  <class IOACPIPlatformDevice, id 0x100000198, registered, matched, active, busy 0 (0$
    | |   {
    | |     "_STA" = 18446744073709551615
    | |     "_UID" = "1"
    | |     "IODeviceMemory" = (({"address"=4275109888,"length"=32768}),({"address"=4275142656,"len$
    | |     "name" = <"PNP0C02">
    | |   }
    | |   
    | +-o PRRE  <class IOACPIPlatformDevice, id 0x100000199, registered, matched, active, busy 0 (0$
    | |   {
    | |     "_STA" = 3
    | |     "_UID" = "PCHRESV"
    | |     "IODeviceMemory" = (({"address"=4244635648,"length"=11272192}),({"address"=4255973376,"$
    | |     "name" = <"PNP0C02">
    | |   }
    | |   
    | +-o IOTR  <class IOACPIPlatformDevice, id 0x10000019a, registered, matched, active, busy 0 (0$
    | |   {
    | |     "_STA" = 18446744073709551615
    | |     "_UID" = "IoTraps"
    | |     "IODeviceMemory" = (({"address"=65280,"length"=255}))
    | |     "name" = <"PNP0C02">
    | |   }
    | |   
    | +-o SIRC  <class IOACPIPlatformDevice, id 0x1000001c6, registered, matched, active, busy 0 (0$
    | |   {
    | |     "_STA" = 3
    | |     "_UID" = "5"
    | |     "IODeviceMemory" = (({"address"=4261580800,"length"=4096}),({"address"=4261576704,"leng$
    | |     "name" = <"PNP0C02">
    | |   }
    | |   
    | +-o GPI0  <class IOACPIPlatformDevice, id 0x1000001c7, registered, matched, active, busy 0 (0$
    | |   {
    | |     "_STA" = 15
    | |     "IODeviceMemory" = (({"address"=4256104448,"length"=65536}),({"address"=4256038912,"len$
    | |     "IOInterruptControllers" = ("io-apic-0")
    | |     "IOInterruptSpecifiers" = (<0e00000007000000>)
    | |     "name" = <"INT344B">
    | |   }
    | |   
    | +-o WTBT  <class IOACPIPlatformDevice, id 0x1000001d8, registered, matched, active, busy 0 (1$
    | |   {
    | |     "_UID" = "TBFP"
    | |     "_STA" = 18446744073709551615
    | |     "name" = <"PNP0C14">
    | |   }
    | |   
    | +-o AMW0  <class IOACPIPlatformDevice, id 0x1000001d9, registered, matched, active, busy 0 (1$
    | |   {
    | |     "_UID" = "0"
    | |     "_STA" = 18446744073709551615
    | |     "name" = <"PNP0C14">
    | |   }
    | |   
    | +-o LID0  <class IOACPIPlatformDevice, id 0x1000001da, registered, matched, active, busy 0 (9$
    | | | {
    | | |   "name" = <"PNP0C0D">
    | | |   "acpi-wake-gpe" = 9
    | | |   "_STA" = 18446744073709551615
    | | | }
    | | | 
    | | +-o AppleACPILid  <class AppleACPILid, id 0x100000269, !registered, !matched, active, busy $
    | |     {
    | |       "IOProbeScore" = 0
    | |       "CFBundleIdentifier" = "com.apple.driver.AppleACPIButtons"
    | |       "IOProviderClass" = "IOACPIPlatformDevice"
    | |       "IOClass" = "AppleACPILid"
    | |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |       "IONameMatch" = "PNP0C0D"
    | |       "IONameMatched" = "PNP0C0D"
    | |     }
    | |     
    | +-o PBTN  <class IOACPIPlatformDevice, id 0x1000001db, registered, matched, active, busy 0 (1$
    | | | {
    | | |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IOReportCha$
    | | |   "acpi-wake-gpe" = 9
    | | |   "IOReportLegendPublic" = Yes
    | | |   "IOInterruptControllers" = ("ACPIEventController")
    | | |   "_STA" = 15
    | | |   "IOInterruptSpecifiers" = (<0200000000000000>)
    | | |   "name" = <"PNP0C0C">
    | | |   "acpi-wake-type" = 1
    | | | }
    | | | 
    | | +-o AppleACPIButton  <class AppleACPIButton, id 0x10000026a, registered, matched, active, b$
    | |   | {
    | |   |   "IOClass" = "AppleACPIButton"
    | |   |   "PressCountDoublePressTimeout" = 300000
    | |   |   "HIDDefaultBehavior" = ""
    | |   |   "HIDServiceGlobalModifiersUsage" = 2
    | |   |   "IOProviderClass" = "IOACPIPlatformDevice"
    | |   |   "Built-In" = Yes
    | |   |   "PressCountTrackingEnabled" = Yes
    | |   |   "power-button-usage" = 48
    | |   |   "DeviceUsagePairs" = ({"DeviceUsagePage"=12,"DeviceUsage"=1})
    | |   |   "IOProbeScore" = 0
    | |   |   "PressCountTriplePressTimeout" = 600000
    | |   |   "VendorIDSource" = 0
    | |   |   "power-button-usagepage" = 12
    | |   |   "IOUserClientClass" = "IOHIDEventServiceUserClient"
    | |   |   "HIDServiceSupport" = Yes
    | |   |   "IONameMatch" = ("PNP0C0C","power-button","PNP0C0E","sleep-button")
    | |   |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.kext/Content$
    | |   |   "CountryCode" = 0
    | |   |   "VendorID" = 0
    | |   |   "VersionNumber" = 0
    | |   |   "HIDEventServiceProperties" = {"HIDMouseKeysOptionToggles"=0,"JitterNoClick"=1,"Actua$
    | |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   "CFBundleIdentifier" = "com.apple.driver.AppleACPIButtons"
    | |   |   "IONameMatched" = "PNP0C0C"
    | |   |   "LocationID" = 0
    | |   |   "ProductID" = 0
    | |   |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   "ReportInterval" = 18000
    | |   | }
    | |   | 
    | |   +-o IOHIDEventServiceUserClient  <class IOHIDEventServiceUserClient, id 0x10000038b, !reg$
    | |       {
    | |         "DebugState" = {}
    | |         "IOUserClientCreator" = "pid 98, hidd"
    | |       }
    | |       
    | +-o SBTN  <class IOACPIPlatformDevice, id 0x1000001dc, registered, matched, active, busy 0 (9$
    | | | {
    | | |   "name" = <"PNP0C0E">
    | | |   "_STA" = 18446744073709551615
    | | | }
    | | | 
    | | +-o AppleACPIButton  <class AppleACPIButton, id 0x10000026b, registered, matched, active, b$
    | |   | {
    | |   |   "IOClass" = "AppleACPIButton"
    | |   |   "PressCountDoublePressTimeout" = 300000
    | |   |   "HIDDefaultBehavior" = ""
    | |   |   "HIDServiceGlobalModifiersUsage" = 2
    | |   |   "IOProviderClass" = "IOACPIPlatformDevice"
    | |   |   "Built-In" = Yes
    | |   |   "PressCountTrackingEnabled" = Yes
    | |   |   "power-button-usage" = 48
    | |   |   "DeviceUsagePairs" = ({"DeviceUsagePage"=12,"DeviceUsage"=1})
    | |   |   "IOProbeScore" = 0
    | |   |   "PressCountTriplePressTimeout" = 600000
    | |   |   "VendorIDSource" = 0
    | |   |   "power-button-usagepage" = 12
    | |   |   "IOUserClientClass" = "IOHIDEventServiceUserClient"
    | |   |   "HIDServiceSupport" = Yes
    | |   |   "IONameMatch" = ("PNP0C0C","power-button","PNP0C0E","sleep-button")
    | |   |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.kext/Content$
    | |   |   "CountryCode" = 0
    | |   |   "VendorID" = 0
    | |   |   "VersionNumber" = 0
    | |   |   "HIDEventServiceProperties" = {"HIDMouseKeysOptionToggles"=0,"JitterNoClick"=1,"Actua$
    | |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   "CFBundleIdentifier" = "com.apple.driver.AppleACPIButtons"
    | |   |   "IONameMatched" = "PNP0C0E"
    | |   |   "LocationID" = 0
    | |   |   "ProductID" = 0
    | |   |   "IOGeneralInterest" = "IOCommand is not serializable"
    | |   |   "ReportInterval" = 18000
    | |   | }
    | |   | 
    | |   +-o IOHIDEventServiceUserClient  <class IOHIDEventServiceUserClient, id 0x10000038a, !reg$
    | |       {
    | |         "DebugState" = {}
    | |         "IOUserClientCreator" = "pid 98, hidd"
    | |       }
    | |       
    | +-o AC  <class IOACPIPlatformDevice, id 0x1000001dd, registered, matched, active, busy 0 (1 m$
    | | | {
    | | |   "name" = <"ACPI0003">
    | | |   "_STA" = 15
    | | | }
    | | | 
    | | +-o rehab_ACPIACAdapter  <class rehab_ACPIACAdapter, id 0x10000026d, !registered, !matched,$
    | |     {
    | |       "IOProbeScore" = 1000
    | |       "CFBundleIdentifier" = "org.rehabman.driver.AppleSmartBatteryManager"
    | |       "IOProviderClass" = "IOACPIPlatformDevice"
    | |       "IOClass" = "rehab_ACPIACAdapter"
    | |       "IOMatchCategory" = "IODefaultMatchCategory"
    | |       "IONameMatch" = "ACPI0003"
    | |       "IONameMatched" = "ACPI0003"
    | |     }
    | |     
    | +-o BAT0  <class IOACPIPlatformDevice, id 0x1000001de, registered, matched, active, busy 0 (5$
    | | | {
    | | |   "_UID" = "1"
    | | |   "_STA" = 31
    | | |   "name" = <"PNP0C0A">
    | | | }
    | | | 
    | | +-o AppleSmartBatteryManager  <class rehab_ACPIBatteryManager, id 0x10000026f, registered, $
    | |   | {
    | |   |   "IOClass" = "rehab_ACPIBatteryManager"
    | |   |   "CFBundleIdentifier" = "org.rehabman.driver.AppleSmartBatteryManager"
    | |   |   "IOProviderClass" = "IOACPIPlatformDevice"
    | |   |   "RM,Build" = "Release-rehabman"
    | |   |   "IOPowerManagement" = {"CapabilityFlags"=2,"MaxPowerState"=1,"CurrentPowerState"=1}
    | |   |   "IOProbeScore" = 1000
    | |   |   "IONameMatch" = "PNP0C0A"
    | |   |   "Battery Information" = (1,7894,7894,1,7600,789,239,78,78,"DELL TP1GT61","3226","LiP"$
    | |   |   "IOMatchCategory" = "IODefaultMatchCategory"
    | |   |   "Battery Status" = (1,830,5968,8097)
    | |   |   "IONameMatched" = "PNP0C0A"
    | |   |   "Configuration" = {"Correct16bitSignedCurrentRate"=Yes,"UseDesignVoltageForDesignCapa$
    | |   |   "RM,Version" = "org.rehabman.driver.AppleSmartBatteryManager 1.70.2"
    | |   | }
    | |   | 
    | |   +-o AppleSmartBattery  <class rehab_ACPIBattery, id 0x100000271, registered, matched, act$
    | |       {
    | |         "ExternalConnected" = No
    | |         "TimeRemaining" = 408
    | |         "InstantTimeToEmpty" = 431
    | |         "ExternalChargeCapable" = No
    | |         "CellVoltage" = (2024,2024,2024,2025)
    | |         "AtWarnLevel" = No
    | |         "BatteryInvalidWakeSeconds" = 30
    | |         "PermanentFailureStatus" = 0
    | |         "MaxCapacity" = 7894
    | |         "Voltage" = 8097
    | |         "Quick Poll" = No
    | |         "Manufacturer" = "SMP"
    | |         "CurrentCapacity" = 5968
    | |         "LegacyBatteryInfo" = {"Amperage"=18446744073709550739,"Flags"=4,"Capacity"=7894,"C$
    | |         "FirmwareSerialNumber" = 12838
    | |         "BatteryInstalled" = Yes
    | |         "AvgTimeToFull" = 65535
    | |         "DesignCapacity" = 7894
    | |         "ManufactureDate" = 0
    | |         "AtCriticalLevel" = No
    | |         "BatteryType" = "LiP"
    | |         "InstantTimeToFull" = 65535
    | |         "BatterySerialNumber" = "DELL TP1GT61-3226"
    | |         "PostDischargeWaitSeconds" = 120
    | |         "Serial" = "3226"
    | |         "InstantAmperage" = 18446744073709550786
    | |         "MaxErr" = 0
    | |         "FullyCharged" = No
    | |         "DeviceName" = "DELL TP1GT61"
    | |         "IOGeneralInterest" = "IOCommand is not serializable"
    | |         "Amperage" = 18446744073709550739
    | |         "IsCharging" = No
    | |         "PostChargeWaitSeconds" = 120
    | |         "AvgTimeToEmpty" = 408
    | |       }
    | |       
    | +-o PNLF@0  <class IOACPIPlatformDevice, id 0x1000001df, registered, matched, active, busy 0 $
    | | | {
    | | |   "acpi-path" = "IOACPIPlane:/_SB/PNLF@0"
    | | |   "compatible" = <"backlight">
    | | |   "_UID" = "10"
    | | |   "device-properties" = {"acpi-device"="IOACPIPlatformDevice is not serializable","acpi-p$
    | | |   "_STA" = 11
    | | |   "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | | |   "_ADR" = 0
    | | |   "name" = <"APP0002">
    | | | }
    | | | 
    | | +-o IntelBacklightPanel  <class IntelBacklightPanel, id 0x10000032b, registered, matched, a$
    | |     {
    | |       "IOProbeScore" = 4000
    | |       "CFBundleIdentifier" = "com.rehabman.driver.IntelBacklight"
    | |       "IOMatchCategory" = "IODisplayParameters"
    | |       "IOClass" = "IntelBacklightPanel"
    | |       "IOProviderClass" = "IOACPIPlatformDevice"
    | |       "RM,Version" = "com.rehabman.driver.IntelBacklight 1.0.10"
    | |       "IONameMatch" = "backlight"
    | |       "RM,Build" = "Release-RehabMan"
    | |       "IONameMatched" = "backlight"
    | |       "IODisplayParameters" = {"brightness"={"min"=0,"max"=1024,"value"=512},"commit"={"reg$
    | |       "RawBrightness" = 252
    | |     }
    | |     
    | +-o PTID  <class IOACPIPlatformDevice, id 0x1000001e0, registered, matched, active, busy 0 (1$
    | |   {
    | |     "compatible" = <"PNP0C02">
    | |     "_STA" = 15
    | |     "name" = <"INT340E">
    | |   }
    | |   
    | +-o IETM  <class IOACPIPlatformDevice, id 0x1000001e1, registered, matched, active, busy 0 (1$
    | |   {
    | |     "name" = <"INT3400">
    | |     "_STA" = 15
    | |   }
    | |   
    | +-o RMNE@0  <class IOACPIPlatformDevice, id 0x1000001e2, registered, matched, active, busy 0 $
    | |   {
    | |     "IOName" = "ethernet"
    | |     "acpi-path" = "IOACPIPlane:/_SB/RMNE@0"
    | |     "acpi-device" = "IOACPIPlatformDevice is not serializable"
    | |     "built-in" = <00>
    | |     "device-properties" = {"acpi-path"="IOACPIPlane:/_SB/RMNE@0","IOName"="ethernet","model$
    | |     "model" = <"RM-NullEthernet-1001">
    | |     "_STA" = 18446744073709551615
    | |     "device_type" = <"ethernet">
    | |     "_ADR" = 0
    | |     "name" = <"NULE0000">
    | |   }
    | |   
    | +-o THM  <class IOACPIPlatformDevice, id 0x100000264, registered, matched, active, busy 0 (1 $
    | |   {
    | |     "device_type" = <"thermal-zone">
    | |   }
    | |   
    | +-o IOPCIMessagedInterruptController  <class IOPCIMessagedInterruptController, id 0x100000268$
    | |   {
    | |     "Vector Count" = 143
    | |     "MSIFree" = 114
    | |     "Base Vector Number" = 112
    | |     "InterruptControllerName" = "IOPCIMessagedInterruptController"
    | |   }
    | |   
    | +-o AppleEFIRuntime  <class AppleEFIRuntime, id 0x100000273, registered, matched, active, bus$
    | | | {
    | | |   "IOClass" = "AppleEFIRuntime"
    | | |   "IOProviderClass" = "AppleACPIPlatformExpert"
    | | |   "IOMatchCategory" = "AppleEFIRuntime"
    | | |   "IOResourceMatch" = "ACPI"
    | | |   "CFBundleIdentifier" = "com.apple.driver.AppleEFIRuntime"
    | | |   "IOProbeScore" = 0
    | | | }
    | | | 
    | | +-o AppleEFINVRAM  <class AppleEFINVRAM, id 0x100000276, registered, matched, active, busy $
    | |     {
    | |       "fakesmc-key-BEMB-flag" = <01>
    | |       "efi-boot-device-data" = 
    | |         00000000: 02 01 0C 00 D0 41 03 0A 00 00 00 00 01 01 06 00 00 1D .....A............
    | |         00000012: 01 01 06 00 00 00 03 17 10 00 01 00 00 00 00 08 0D 02 ..................
    | |         00000024: 00 16 A1 99 04 01 2A 00 03 00 00 00 00 08 08 10 00 00 ......*...........
    | |         00000036: 00 00 68 AB 82 2B 00 00 00 00 22 6F 68 04 18 AE CB 44 ..h..+...."oh....D
    | |         00000048: 89 C4 79 51 6F 5E 49 2F 02 02 7F FF 04 00             ..yQo^I/......
    | |       "fakesmc-key-RPlt-ch8*" = <"j113">
    | |       "fakesmc-key-RBr -ch8*" = <"j113","h">
    | |       "EFILoginHiDPI" = <00000000>
    | |       "efi-boot-device" = <"<array><dict><key>IOMatch</key><dict><key>IOProviderClass</key>$
    | |       "fakesmc-key-#KEY-ui32" = <00000000>
    | |       "intel-backlight-level" = <00020000>
    | |       "fakesmc-key-BATP-flag" = <00>
    | |       "EmuVariableUefiPresent" = <"Yes">
    | |       "fakesmc-key-MSTc-ui8" = <00>
    | |       "fakesmc-key-BNum-ui8" = <01>
    | |       "security-mode" = "none"
    | |       "csr-active-config" = <"g">
    | |       "fakesmc-key-$Num-ui8" = <01>
    | |       "fakesmc-key-MSFW-ui8" = <0100>
    | |       "fakesmc-key-REV -ch8*" = <02270f000002>
    | |       "fakesmc-key-MSPS-ui16" = <0003>
    | |       "fmm-computer-name" = <"Rob‚Äôs MacBook Pro">
    | |       "backlight-level" = <"2">
    | |       "bootercfg" = <"(">
    | |       "fakesmc-key-$Adr-ui32" = <00000300>
    | |       "fakesmc-key-EPCI-ui32" = <07b00700>
    | |       "bluetoothActiveControllerInfo" = 
    | |         00000000: 10 64 5C 0A 00 00 00 00 30 14 44 1C A8 E2 6E A0       .d\.....0.D...n.
    | |       "fakesmc-key-MSAc-ui16" = <0000>
    | |       "fakesmc-key-MSLD-ui8" = <00>
    | |       "fakesmc-key-RMde-char" = <41>
    | |       "fakesmc-key-BBIN-ui8" = <01>
    | |       "specialbootdevice" = 
    | |         00000000: 02 01 0C 00 D0 41 03 0A 00 00 00 00 01 01 06 00 00 1D .....A............
    | |         00000012: 01 01 06 00 00 00 03 17 10 00 01 00 00 00 00 08 0D 02 ..................
    | |         00000024: 00 16 A1 99 04 01 2A 00 03 00 00 00 00 08 08 10 00 00 ......*...........
    | |         00000036: 00 00 68 AB 82 2B 00 00 00 00 22 6F 68 04 18 AE CB 44 ..h..+...."oh....D
    | |         00000048: 89 C4 79 51 6F 5E 49 2F 02 02 7F FF 04 00             ..yQo^I/......
    | |       "flagstate" = 
    | |         00000000: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ..................
    | |         00000012: 00 00 00 00 00 00 00 00 00 00 00 00 00 00             ..............
    | |       "fakesmc-key-MSWr-ui8" = <00>
    | |     }
    | |     
    | +-o FSMC  <class FakeSMC, id 0x100000274, registered, matched, active, busy 0 (1 ms), retain $
    | |   {
    | |     "IOProbeScore" = 0
    | |     "CFBundleIdentifier" = "org.netkas.driver.FakeSMC"
    | |     "IOMatchCategory" = "FakeSMC"
    | |     "IOClass" = "FakeSMC"
    | |     "Configuration" = {"smc-compatible"="smc-huronriver","debug"=No,"Clover"={"REV"=("REV",$
    | |     "IOProviderClass" = "AppleACPIPlatformExpert"
    | |     "RM,Version" = "FakeSMC 1707"
    | |     "RM,Build" = "Release-RehabMan"
    | |     "firmware-vendor" = "American Megatrends"
    | |     "IOResourceMatch" = "FakeSMCKeyStore"
    | |   }
    | |   
    | +-o SMC  <class FakeSMCDevice, id 0x100000275, registered, matched, active, busy 0 (26 ms), r$
    |   | {
    |   |   "IODeviceMemory" = (({"address"=768,"length"=32}))
    |   |   "compatible" = "smc-huronriver"
    |   |   "IOReportLegendPublic" = Yes
    |   |   "IOInterruptControllers" = ("io-apic-0")
    |   |   "_STA" = 11
    |   |   "IOInterruptSpecifiers" = (<0600000000000000>)
    |   |   "name" = "APP0001"
    |   |   "IOReportLegend" = ({"IOReportGroupName"="Interrupt Statistics (by index)","IOReportCha$
    |   | }
    |   | 
    |   +-o AppleSMC  <class AppleSMC, id 0x10000032f, registered, matched, active, busy 0 (7 ms), $
    |     | {
    |     |   "IOClass" = "AppleSMC"
    |     |   "CFBundleIdentifier" = "com.apple.driver.AppleSMC"
    |     |   "IOProviderClass" = "IOACPIPlatformDevice"
    |     |   "NumIrqMissWithKeyStatOk" = 0
    |     |   "NumDirtyArbitration" = 0
    |     |   "IOUserClientClass" = "AppleSMCClient"
    |     |   "NumIrqMissing" = 0
    |     |   "IOProbeScore" = 20000
    |     |   "NumIrqMissWithKeyDoneSet" = 0
    |     |   "IONameMatch" = "APP0001"
    |     |   "IOMatchCategory" = "IODefaultMatchCategory"
    |     |   "NumIrqMissWithAttnSet" = 0
    |     |   "IOPowerManagement" = {"CapabilityFlags"=32768,"MaxPowerState"=1,"CurrentPowerState"=$
    |     |   "smc-version" = "2.27f2"
    |     |   "ShutdownCause" = "5"
    |     |   "IONameMatched" = "APP0001"
    |     |   "IOMode" = "PMIO"
    |     |   "smc-count" = 1
    |     | }
    |     | 
    |     +-o SMCWatchDogTimer  <class SMCWatchDogTimer, id 0x100000336, registered, matched, activ$
    |     | | {
    |     | |   "IOWatchDogEnabled" = Yes
    |     | | }
    |     | | 
    |     | +-o AppleOSXWatchdog  <class AppleOSXWatchdog, id 0x10000033c, registered, matched, act$
    |     |   | {
    |     |   |   "IOProbeScore" = 0
    |     |   |   "CFBundleIdentifier" = "com.apple.driver.AppleOSXWatchdog"
    |     |   |   "IOMatchCategory" = "AppleOSXWatchdog"
    |     |   |   "IOClass" = "AppleOSXWatchdog"
    |     |   |   "IOProviderClass" = "IOWatchDogTimer"
    |     |   |   "IONameMatch" = ("SMCWatchDogTimer")
    |     |   |   "IOUserClientClass" = "AppleOSXWatchdogClient"
    |     |   |   "IONameMatched" = "SMCWatchDogTimer"
    |     |   |   "IOWatchDogEnabled" = No
    |     |   | }
    |     |   | 
    |     |   +-o AppleOSXWatchdogClient  <class AppleOSXWatchdogClient, id 0x10000041e, !registere$
    |     |       {
    |     |         "pid" = 233
    |     |         "IOUserClientCreator" = "pid 233, watchdogd"
    |     |       }
    |     |       
    |     +-o AppleSMCClient  <class AppleSMCClient, id 0x1000003b3, !registered, !matched, active,$
    |         {
    |           "IOUserClientCreator" = "pid 36, UserEventAgent"
    |         }
    |         
    +-o IOResources  <class IOResources, id 0x100000117, registered, matched, active, busy 0 (5437 $
      | {
      |   "intel_cpupm_matching" = 3
      |   "IOBSD" = "IOService"
      |   "IOResourceMatched" = ("intel_cpupm_matching","IOKit","FakeSMCKeyStore","AKSFileSystemKey$
      |   "ACPI" = "AppleACPIPlatformExpert is not serializable"
      |   "IONVRAM" = "IOService"
      |   "IOPlatformDeviceASPMEnable" = "ACPI_SMC_PlatformPlugin is not serializable"
      |   "com.apple.AppleFSCompression.Type10" = Yes
      |   "com.apple.AppleFSCompression.Type1" = Yes
      |   "FakeSMCKeyStore" = "FakeSMCKeyStore is not serializable"
      |   "com.apple.AppleFSCompression.Type11" = Yes
      |   "SMBIOS" = "IOService"
      |   "IORTC" = "AppleRTC is not serializable"
      |   "IOSerialManagerMustLoad" = Yes
      |   "com.apple.AppleFSCompression.Type3" = Yes
      |   "AKSFileSystemKeyServices" = "AppleKeyStore is not serializable"
      |   "IOPlatformPlugin" = "ACPI_SMC_PlatformPlugin is not serializable"
      |   "boot-uuid-media" = "IOMedia is not serializable"
      |   "com.apple.AppleFSCompression.Type12" = Yes
      |   "IOPlatformMonitor" = "ACPI_SMC_PlatformPlugin is not serializable"
      |   "com.apple.AppleFSCompression.Type4" = Yes
      |   "CCCapture" = "IOService"
      |   "com.apple.AppleFSCompression.Type5" = Yes
      |   "CCPipe" = "IOService"
      |   "efi-runtime" = "AppleEFIRuntime is not serializable"
      |   "com.apple.iokit.SCSISubsystemGlobals" = Yes
      |   "com.apple.AppleFSCompression.Type7" = Yes
      |   "WindowServer" = "IOService"
      |   "com.apple.AppleFSCompression.Type8" = Yes
      |   "IOKit" = "IOService"
      |   "IOPlatformUUID" = "B385322F-3D7E-5267-BF91-E278539CA538"
      |   "com.apple.AppleFSCompression.Type9" = Yes
      |   "IOConsoleUsers" = ({"kCGSSessionOnConsoleKey"=Yes,"kCGSSessionIDKey"=257,"kSCSecuritySes$
      |   "IOConsoleUsersSeed" = <07000000>
      | }
      | 
      +-o AppleFDEKeyStore  <class AppleFDEKeyStore, id 0x100000125, registered, matched, active, b$
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "com.apple.driver.AppleFDEKeyStore"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "AppleFDEKeyStore"
      |     "IOMatchCategory" = "AppleFDEKeyStore"
      |     "IOKitDebug" = 65535
      |     "IOUserClientClass" = "AppleFDEKeyStoreUserClient"
      |     "IOPowerManagement" = {"CapabilityFlags"=2,"MaxPowerState"=1,"CurrentPowerState"=1}
      |     "IOResourceMatch" = "IOKit"
      |   }
      |   
      +-o IOReportHub  <class IOReportHub, id 0x100000126, registered, matched, active, busy 0 (4 m$
      | | {
      | |   "IOProbeScore" = 0
      | |   "CFBundleIdentifier" = "com.apple.iokit.IOReportFamily"
      | |   "IOProviderClass" = "IOResources"
      | |   "IOClass" = "IOReportHub"
      | |   "IOMatchCategory" = "IOReportHub"
      | |   "IOUserClientClass" = "IOReportUserClient"
      | |   "IOResourceMatch" = "IOKit"
      | | }
      | | 
      | +-o IOReportUserClient  <class IOReportUserClient, id 0x1000003b1, !registered, !matched, a$
      | |   {
      | |     "IOUserClientCreator" = "pid 36, UserEventAgent"
      | |   }
      | |   
      | +-o IOReportUserClient  <class IOReportUserClient, id 0x1000003b2, !registered, !matched, a$
      | |   {
      | |     "IOUserClientCreator" = "pid 36, UserEventAgent"
      | |   }
      | |   
      | +-o IOReportUserClient  <class IOReportUserClient, id 0x1000003ce, !registered, !matched, a$
      | |   {
      | |     "IOUserClientCreator" = "pid 36, UserEventAgent"
      | |   }
      | |   
      | +-o IOReportUserClient  <class IOReportUserClient, id 0x10000048b, !registered, !matched, a$
      |     {
      |       "IOUserClientCreator" = "pid 36, UserEventAgent"
      |     }
      |     
      +-o IOHDIXController  <class IOHDIXController, id 0x100000127, registered, matched, active, b$
      |   {
      |     "IOClass" = "IOHDIXController"
      |     "CFBundleIdentifier" = "com.apple.driver.DiskImages"
      |     "IOProviderClass" = "IOResources"
      |     "Product Name" = "Disk Image Driver for MacOS X"
      |     "IOUserClientClass" = "IOHDIXControllerUserClient"
      |     "IOProbeScore" = 0
      |     "revision" = "10.12v444.41.1"
      |     "IOResourceMatch" = "IOKit"
      |     "IOMatchCategory" = "IOHDIXController"
      |     "Vendor Name" = "Apple"
      |     "Product Revision Level" = "10.12v444.41.1"
      |     "vendor" = "Apple"
      |     "model" = "Disk Image Driver for MacOS X"
      |   }
      |   
      +-o FakeSMCKeyStore  <class FakeSMCKeyStore, id 0x100000128, registered, matched, active, bus$
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "org.netkas.driver.FakeSMC"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "FakeSMCKeyStore"
      |     "IOMatchCategory" = "FakeSMCKeyStore"
      |     "manufacturer" = "Dell"
      |     "product-name" = "0839Y6"
      |     "IOUserClientClass" = "FakeSMCKeyStoreUserClient"
      |     "IOResourceMatch" = "IOKit"
      |   }
      |   
      +-o AppleCredentialManager  <class AppleCredentialManager, id 0x100000129, registered, matche$
      | | {
      | |   "IOClass" = "AppleCredentialManager"
      | |   "IOProviderClass" = "IOResources"
      | |   "IOMatchCategory" = "AppleCredentialManager"
      | |   "IOUserClientClass" = "AppleCredentialManagerUserClient"
      | |   "CFBundleIdentifier" = "com.apple.driver.AppleCredentialManager"
      | |   "IOProbeScore" = 0
      | | }
      | | 
      | +-o AppleCredentialManagerUserClient  <class AppleCredentialManagerUserClient, id 0x1000004$
      |     {
      |       "IOUserClientCreator" = "pid 229, coreauthd"
      |     }
      |     
      +-o AppleKeyStore  <class AppleKeyStore, id 0x10000012a, registered, matched, active, busy 0 $
      | | {
      | |   "IOProbeScore" = 0
      | |   "CFBundleIdentifier" = "com.apple.driver.AppleKeyStore"
      | |   "IOProviderClass" = "IOResources"
      | |   "IOClass" = "AppleKeyStore"
      | |   "IOMatchCategory" = "AppleKeyStore"
      | |   "IOPlatformWakeAction" = 1000
      | |   "IOKitDebug" = 65535
      | |   "IOGeneralInterest" = "IOCommand is not serializable"
      | |   "IOUserClientClass" = "AppleKeyStoreUserClient"
      | |   "IOResourceMatch" = "IOKit"
      | | }
      | | 
      | +-o AppleKeyStoreUserClient  <class AppleKeyStoreUserClient, id 0x10000038e, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 36, UserEventAgent"
      | |   }
      | |   
      | +-o AppleKeyStoreUserClient  <class AppleKeyStoreUserClient, id 0x100000426, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 245, securityd_servic"
      | |   }
      | |   
      | +-o AppleKeyStoreUserClient  <class AppleKeyStoreUserClient, id 0x100000427, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 94, loginwindow"
      | |   }
      | |   
      | +-o AppleKeyStoreUserClient  <class AppleKeyStoreUserClient, id 0x10000042a, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 260, secd"
      | |   }
      | |   
      | +-o AppleKeyStoreUserClient  <class AppleKeyStoreUserClient, id 0x100000434, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 337, CloudKeychainPro"
      | |   }
      | |   
      | +-o AppleKeyStoreUserClient  <class AppleKeyStoreUserClient, id 0x100000453, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 275, sharingd"
      | |   }
      | |   
      | +-o AppleKeyStoreUserClient  <class AppleKeyStoreUserClient, id 0x100000456, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 346, coreauthd"
      | |   }
      | |   
      | +-o AppleKeyStoreUserClient  <class AppleKeyStoreUserClient, id 0x10000045d, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 329, passd"
      | |   }
      | |   
      | +-o AppleKeyStoreUserClient  <class AppleKeyStoreUserClient, id 0x10000046a, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 338, IDSKeychainSynci"
      | |   }
      | |   
      | +-o AppleKeyStoreUserClient  <class AppleKeyStoreUserClient, id 0x10000046b, !registered, !$
      |     {
      |       "IOUserClientCreator" = "pid 275, sharingd"
      |     }
      |     
      +-o rehab_BatteryTracker  <class rehab_BatteryTracker, id 0x10000012b, registered, matched, a$
      |   {
      |     "IOClass" = "rehab_BatteryTracker"
      |     "IOProviderClass" = "IOResources"
      |     "IOMatchCategory" = "rehab_BatteryTracker"
      |     "IOResourceMatch" = "IOKit"
      |     "CFBundleIdentifier" = "org.rehabman.driver.AppleSmartBatteryManager"
      |     "IOProbeScore" = 0
      |   }
      |   
      +-o AppleUSBHostResources  <class AppleUSBHostResources, id 0x100000282, registered, matched,$
      | | {
      | |   "IOClass" = "AppleUSBHostResources"
      | |   "IOProviderClass" = "IOResources"
      | |   "IOMatchCategory" = "AppleUSBHostResources"
      | |   "IOResourceMatch" = "IORTC"
      | |   "CFBundleIdentifier" = "com.apple.iokit.IOUSBHostFamily"
      | |   "IOProbeScore" = 0
      | | }
      | | 
      | +-o AppleUSBLegacyRoot  <class AppleUSBLegacyRoot, id 0x1000002c0, registered, matched, act$
      | | | {
      | | |   "IOProbeScore" = 100
      | | |   "CFBundleIdentifier" = "com.apple.iokit.IOUSBFamily"
      | | |   "IOProviderClass" = "AppleUSBHostResources"
      | | |   "IOClass" = "AppleUSBLegacyRoot"
      | | |   "IOMatchCategory" = "IODefaultMatchCategory"
      | | |   "IOPowerManagement" = {"ChildrenPowerState"=4,"DevicePowerState"=0,"CurrentPowerState$
      | | |   "HIDVirtualDevice" = No
      | | | }
      | | | 
      | | +-o AppleUSBXHCI@14000000  <class AppleUSBController, id 0x1000002f8, registered, matched$
      | |   | {
      | |   |   "locationID" = 335544320
      | |   | }
      | |   | 
      | |   +-o Root Hub Simulation Simulation@14000000  <class AppleUSBRootHubDevice, id 0x1000002$
      | |   |   {
      | |   |     "iManufacturer" = 0
      | |   |     "bNumConfigurations" = 1
      | |   |     "idProduct" = 32775
      | |   |     "bMaxPacketSize0" = 8
      | |   |     "Built-In" = Yes
      | |   |     "iProduct" = 0
      | |   |     "USB Product Name" = "Root Hub Simulation Simulation"
      | |   |     "iSerialNumber" = 0
      | |   |     "bDeviceClass" = 9
      | |   |     "IOPowerManagement" = {"DevicePowerState"=0,"CurrentPowerState"=4,"CapabilityFlag$
      | |   |     "IOUserClientClass" = "IOUSBDeviceUserClientV2"
      | |   |     "locationID" = 335544320
      | |   |     "bDeviceSubClass" = 255
      | |   |     "bcdUSB" = 256
      | |   |     "non-removable" = "yes"
      | |   |     "IOCFPlugInTypes" = {"9dc7b780-9ec0-11d4-a54f-000a27052861"="IOUSBFamily.kext/Con$
      | |   |     "bDeviceProtocol" = 3
      | |   |     "USB Vendor Name" = "Apple Inc."
      | |   |     "Device Speed" = 3
      | |   |     "idVendor" = 1452
      | |   |     "IOGeneralInterest" = "IOCommand is not serializable"
      | |   |     "IOClassNameOverride" = "IOUSBRootHubDevice"
      | |   |   }
      | |   |   
      | |   +-o BCM920703 Bluetooth 4.1@14300000  <class AppleUSBDevice, id 0x1000002fb, registered$
      | |   | | {
      | |   | |   "sessionID" = 1948333132
      | |   | |   "iManufacturer" = 1
      | |   | |   "bNumConfigurations" = 1
      | |   | |   "idProduct" = 25616
      | |   | |   "bcdDevice" = 274
      | |   | |   "Bus Power Available" = 250
      | |   | |   "USB Address" = 1
      | |   | |   "bMaxPacketSize0" = 64
      | |   | |   "iProduct" = 2
      | |   | |   "iSerialNumber" = 3
      | |   | |   "bDeviceClass" = 255
      | |   | |   "Built-In" = Yes
      | |   | |   "locationID" = 338690048
      | |   | |   "bDeviceSubClass" = 1
      | |   | |   "bcdUSB" = 512
      | |   | |   "USB Product Name" = "BCM920703 Bluetooth 4.1"
      | |   | |   "PortNum" = 3
      | |   | |   "non-removable" = "yes"
      | |   | |   "IOCFPlugInTypes" = {"9dc7b780-9ec0-11d4-a54f-000a27052861"="IOUSBFamily.kext/Con$
      | |   | |   "bDeviceProtocol" = 1
      | |   | |   "IOUserClientClass" = "IOUSBDeviceUserClientV2"
      | |   | |   "IOPowerManagement" = {"DevicePowerState"=0,"CurrentPowerState"=3,"CapabilityFlag$
      | |   | |   "Device Speed" = 1
      | |   | |   "USB Vendor Name" = "Broadcom Corp"
      | |   | |   "idVendor" = 2652
      | |   | |   "IOGeneralInterest" = "IOCommand is not serializable"
      | |   | |   "USB Serial Number" = "441CA8E26EA0"
      | |   | |   "IOClassNameOverride" = "IOUSBDevice"
      | |   | | }
      | |   | | 
      | |   | +-o AppleUSBInterface@0  <class AppleUSBInterface, id 0x1000003c4, registered, matche$
      | |   | |   {
      | |   | |     "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.kext/C$
      | |   | |     "bcdDevice" = 274
      | |   | |     "IOUserClientClass" = "IOUSBInterfaceUserClientV3"
      | |   | |     "idProduct" = 25616
      | |   | |     "bInterfaceSubClass" = 1
      | |   | |     "bConfigurationValue" = 1
      | |   | |     "locationID" = 338690048
      | |   | |     "IOClassNameOverride" = "IOUSBInterface"
      | |   | |     "bInterfaceProtocol" = 1
      | |   | |     "idVendor" = 2652
      | |   | |     "bAlternateSetting" = 0
      | |   | |     "iInterface" = 0
      | |   | |     "bInterfaceNumber" = 0
      | |   | |     "bInterfaceClass" = 255
      | |   | |     "bNumEndpoints" = 3
      | |   | |   }
      | |   | |   
      | |   | +-o AppleUSBInterface@1  <class AppleUSBInterface, id 0x1000003c5, registered, matche$
      | |   | |   {
      | |   | |     "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.kext/C$
      | |   | |     "bcdDevice" = 274
      | |   | |     "IOUserClientClass" = "IOUSBInterfaceUserClientV3"
      | |   | |     "idProduct" = 25616
      | |   | |     "bInterfaceSubClass" = 1
      | |   | |     "bConfigurationValue" = 1
      | |   | |     "locationID" = 338690048
      | |   | |     "IOClassNameOverride" = "IOUSBInterface"
      | |   | |     "bInterfaceProtocol" = 1
      | |   | |     "idVendor" = 2652
      | |   | |     "bAlternateSetting" = 0
      | |   | |     "iInterface" = 0
      | |   | |     "bInterfaceNumber" = 1
      | |   | |     "bInterfaceClass" = 255
      | |   | |     "bNumEndpoints" = 2
      | |   | |   }
      | |   | |   
      | |   | +-o AppleUSBInterface@2  <class AppleUSBInterface, id 0x1000003c6, registered, matche$
      | |   | |   {
      | |   | |     "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.kext/C$
      | |   | |     "bcdDevice" = 274
      | |   | |     "IOUserClientClass" = "IOUSBInterfaceUserClientV3"
      | |   | |     "idProduct" = 25616
      | |   | |     "bInterfaceSubClass" = 255
      | |   | |     "bConfigurationValue" = 1
      | |   | |     "locationID" = 338690048
      | |   | |     "IOClassNameOverride" = "IOUSBInterface"
      | |   | |     "bInterfaceProtocol" = 255
      | |   | |     "idVendor" = 2652
      | |   | |     "bAlternateSetting" = 0
      | |   | |     "iInterface" = 0
      | |   | |     "bInterfaceNumber" = 2
      | |   | |     "bInterfaceClass" = 255
      | |   | |     "bNumEndpoints" = 2
      | |   | |   }
      | |   | |   
      | |   | +-o AppleUSBInterface@3  <class AppleUSBInterface, id 0x1000003c7, registered, matche$
      | |   |     {
      | |   |       "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.kext/C$
      | |   |       "bcdDevice" = 274
      | |   |       "IOUserClientClass" = "IOUSBInterfaceUserClientV3"
      | |   |       "idProduct" = 25616
      | |   |       "bInterfaceSubClass" = 1
      | |   |       "bConfigurationValue" = 1
      | |   |       "locationID" = 338690048
      | |   |       "IOClassNameOverride" = "IOUSBInterface"
      | |   |       "bInterfaceProtocol" = 1
      | |   |       "idVendor" = 2652
      | |   |       "bAlternateSetting" = 0
      | |   |       "iInterface" = 0
      | |   |       "bInterfaceNumber" = 3
      | |   |       "bInterfaceClass" = 254
      | |   |       "bNumEndpoints" = 0
      | |   |     }
      | |   |     
      | |   +-o Integrated_Webcam_HD@14500000  <class AppleUSBDevice, id 0x100000301, registered, m$
      | |   | | {
      | |   | |   "sessionID" = 2038724481
      | |   | |   "iManufacturer" = 3
      | |   | |   "bNumConfigurations" = 1
      | |   | |   "idProduct" = 22155
      | |   | |   "bcdDevice" = 25368
      | |   | |   "Bus Power Available" = 250
      | |   | |   "USB Address" = 2
      | |   | |   "bMaxPacketSize0" = 64
      | |   | |   "iProduct" = 1
      | |   | |   "iSerialNumber" = 2
      | |   | |   "bDeviceClass" = 239
      | |   | |   "Built-In" = Yes
      | |   | |   "locationID" = 340787200
      | |   | |   "bDeviceSubClass" = 2
      | |   | |   "bcdUSB" = 513
      | |   | |   "USB Product Name" = "Integrated_Webcam_HD"
      | |   | |   "PortNum" = 5
      | |   | |   "non-removable" = "yes"
      | |   | |   "IOCFPlugInTypes" = {"9dc7b780-9ec0-11d4-a54f-000a27052861"="IOUSBFamily.kext/Con$
      | |   | |   "bDeviceProtocol" = 1
      | |   | |   "IOUserClientClass" = "IOUSBDeviceUserClientV2"
      | |   | |   "IOPowerManagement" = {"DevicePowerState"=0,"CurrentPowerState"=3,"CapabilityFlag$
      | |   | |   "Device Speed" = 2
      | |   | |   "USB Vendor Name" = "CKFGH10M392030021672"
      | |   | |   "idVendor" = 3034
      | |   | |   "IOGeneralInterest" = "IOCommand is not serializable"
      | |   | |   "USB Serial Number" = "200901010001"
      | |   | |   "IOClassNameOverride" = "IOUSBDevice"
      | |   | | }
      | |   | | 
      | |   | +-o Integrated Webcam@0  <class AppleUSBInterface, id 0x100000309, registered, matche$
      | |   | | | {
      | |   | | |   "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.kext/C$
      | |   | | |   "bcdDevice" = 25368
      | |   | | |   "IOUserClientClass" = "IOUSBInterfaceUserClientV3"
      | |   | | |   "idProduct" = 22155
      | |   | | |   "bInterfaceSubClass" = 1
      | |   | | |   "bConfigurationValue" = 1
      | |   | | |   "locationID" = 340787200
      | |   | | |   "USB Interface Name" = "Integrated Webcam"
      | |   | | |   "IOClassNameOverride" = "IOUSBInterface"
      | |   | | |   "bInterfaceProtocol" = 0
      | |   | | |   "idVendor" = 3034
      | |   | | |   "bAlternateSetting" = 0
      | |   | | |   "iInterface" = 5
      | |   | | |   "bInterfaceNumber" = 0
      | |   | | |   "bInterfaceClass" = 14
      | |   | | |   "bNumEndpoints" = 1
      | |   | | | }
      | |   | | | 
      | |   | | +-o VDCAssistant  <class IOUSBInterfaceUserClientV3, id 0x100000405, !registered, !$
      | |   | |     {
      | |   | |       "IOUserClientCreator" = "pid 185, VDCAssistant"
      | |   | |     }
      | |   | |     
      | |   | +-o AppleUSBInterface@1  <class AppleUSBInterface, id 0x10000030a, registered, matche$
      | |   | | | {
      | |   | | |   "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.kext/C$
      | |   | | |   "bcdDevice" = 25368
      | |   | | |   "IOUserClientClass" = "IOUSBInterfaceUserClientV3"
      | |   | | |   "idProduct" = 22155
      | |   | | |   "bInterfaceSubClass" = 2
      | |   | | |   "bConfigurationValue" = 1
      | |   | | |   "locationID" = 340787200
      | |   | | |   "IOGeneralInterest" = "IOCommand is not serializable"
      | |   | | |   "IOClassNameOverride" = "IOUSBInterface"
      | |   | | |   "bInterfaceProtocol" = 0
      | |   | | |   "idVendor" = 3034
      | |   | | |   "bAlternateSetting" = 0
      | |   | | |   "iInterface" = 0
      | |   | | |   "bInterfaceNumber" = 1
      | |   | | |   "bInterfaceClass" = 14
      | |   | | |   "bNumEndpoints" = 1
      | |   | | | }
      | |   | | | 
      | |   | | +-o VDCAssistant  <class IOUSBInterfaceUserClientV3, id 0x100000406, !registered, !$
      | |   | |     {
      | |   | |       "IOUserClientCreator" = "pid 185, VDCAssistant"
      | |   | |     }
      | |   | |     
      | |   | +-o VDCAssistant  <class IOUSBDeviceUserClientV2, id 0x100000404, !registered, !match$
      | |   |     {
      | |   |       "IOUserClientCreator" = "pid 185, VDCAssistant"
      | |   |     }
      | |   |     
      | |   +-o Touchscreen@14400000  <class AppleUSBDevice, id 0x10000030d, registered, matched, a$
      | |     | {
      | |     |   "sessionID" = 2092234591
      | |     |   "iManufacturer" = 4
      | |     |   "bNumConfigurations" = 1
      | |     |   "idProduct" = 8400
      | |     |   "bcdDevice" = 4370
      | |     |   "Bus Power Available" = 250
      | |     |   "USB Address" = 3
      | |     |   "bMaxPacketSize0" = 8
      | |     |   "iProduct" = 14
      | |     |   "iSerialNumber" = 0
      | |     |   "bDeviceClass" = 0
      | |     |   "Built-In" = Yes
      | |     |   "locationID" = 339738624
      | |     |   "bDeviceSubClass" = 0
      | |     |   "bcdUSB" = 512
      | |     |   "USB Product Name" = "Touchscreen"
      | |     |   "PortNum" = 4
      | |     |   "non-removable" = "yes"
      | |     |   "IOCFPlugInTypes" = {"9dc7b780-9ec0-11d4-a54f-000a27052861"="IOUSBFamily.kext/Con$
      | |     |   "bDeviceProtocol" = 0
      | |     |   "IOUserClientClass" = "IOUSBDeviceUserClientV2"
      | |     |   "IOPowerManagement" = {"DevicePowerState"=0,"CurrentPowerState"=3,"CapabilityFlag$
      | |     |   "Device Speed" = 1
      | |     |   "USB Vendor Name" = "ELAN"
      | |     |   "idVendor" = 1267
      | |     |   "IOGeneralInterest" = "IOCommand is not serializable"
      | |     |   "IOClassNameOverride" = "IOUSBDevice"
      | |     | }
      | |     | 
      | |     +-o AppleUSBInterface@0  <class AppleUSBInterface, id 0x100000314, registered, matche$
      | |         {
      | |           "IOCFPlugInTypes" = {"2d9786c6-9ef3-11d4-ad51-000a27052861"="IOUSBFamily.kext/C$
      | |           "bcdDevice" = 4370
      | |           "IOUserClientClass" = "IOUSBInterfaceUserClientV3"
      | |           "idProduct" = 8400
      | |           "bInterfaceSubClass" = 0
      | |           "bConfigurationValue" = 1
      | |           "locationID" = 339738624
      | |           "IOClassNameOverride" = "IOUSBInterface"
      | |           "bInterfaceProtocol" = 0
      | |           "idVendor" = 1267
      | |           "bAlternateSetting" = 0
      | |           "iInterface" = 0
      | |           "bInterfaceNumber" = 0
      | |           "bInterfaceClass" = 3
      | |           "bNumEndpoints" = 2
      | |         }
      | |         
      | +-o AppleUSBHostPacketFilterService  <class AppleUSBHostPacketFilterService, id 0x1000002c2$
      |     {
      |       "IOClass" = "AppleUSBHostPacketFilterService"
      |       "IOProviderClass" = "AppleUSBHostResources"
      |       "IOMatchCategory" = "AppleUSBHostPacketFilterService"
      |       "IOProbeScore" = 0
      |       "CFBundleIdentifier" = "com.apple.driver.usb.AppleUSBHostPacketFilter"
      |     }
      |     
      +-o IOHIDResource  <class IOHIDResource, id 0x1000002d3, registered, matched, active, busy 0 $
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "IOHIDResource"
      |     "IOMatchCategory" = "IOHIDResource"
      |     "IOUserClientClass" = "IOHIDResourceDeviceUserClient"
      |     "IOResourceMatch" = "IOBSD"
      |   }
      |   
      +-o IOHIDSystem  <class IOHIDSystem, id 0x1000002d4, registered, matched, active, busy 0 (0 m$
      | | {
      | |   "IOClass" = "IOHIDSystem"
      | |   "HIDScrollCountMaxTimeDeltaBetween" = 600
      | |   "IOResourceMatch" = "IOBSD"
      | |   "HIDServiceGlobalModifiersUsage" = 1
      | |   "IOProviderClass" = "IOResources"
      | |   "IOProbeScore" = 0
      | |   "HIDIdleTime" = 251174571
      | |   "HIDScrollCountIgnoreMomentumScrolls" = Yes
      | |   "HIDScrollCountAccelerationFactor" = 163840
      | |   "HIDServiceSupport" = Yes
      | |   "HIDScrollCountMouseCanReset" = Yes
      | |   "IOCFPlugInTypes" = {"0516B563-B15B-11DA-96EB-0014519758EF"="IOHIDFamily.kext/Contents/$
      | |   "HIDScrollCountMinDeltaToSustain" = 20
      | |   "CursorState" = {"SetCursorTime"=1778286069706,"MoveCursorTime"=19942243983,"ChangeCurs$
      | |   "IOMatchCategory" = "IOHID"
      | |   "CFBundleIdentifier" = "com.apple.iokit.IOHIDFamily"
      | |   "HIDScrollCountBootDefault" = {"HIDScrollCountMinDeltaToStart"=30,"HIDScrollCountAccele$
      | |   "PrimaryUsage" = 23
      | |   "HIDPowerOnDelayNS" = 500000000
      | |   "IOGeneralInterest" = "IOCommand is not serializable"
      | |   "PrimaryUsagePage" = 65280
      | |   "HIDScrollCountMinDeltaToStart" = 30
      | |   "HIDScrollCountMaxTimeDeltaToSustain" = 250
      | |   "HIDParameters" = {"HIDMouseKeysOptionToggles"=0,"JitterNoClick"=1,"ActuateDetents"=1,"$
      | |   "HIDScrollCountMax" = 2000
      | | }
      | | 
      | +-o IOHIDEventSystemUserClient  <class IOHIDEventSystemUserClient, id 0x100000381, !registe$
      | |   {
      | |     "IOUserClientCrossEndianCompatible" = Yes
      | |     "IOUserClientCreator" = "pid 98, hidd"
      | |   }
      | |   
      | +-o IOHIDUserClient  <class IOHIDUserClient, id 0x1000003cc, !registered, !matched, active,$
      | |   {
      | |     "IOUserClientCrossEndianCompatible" = Yes
      | |     "IOUserClientCreator" = "pid 128, WindowServer"
      | |   }
      | |   
      | +-o IOHIDParamUserClient  <class IOHIDParamUserClient, id 0x1000003cf, !registered, !matche$
      |     {
      |       "IOUserClientCrossEndianCompatible" = Yes
      |       "IOUserClientCreator" = "pid 255, Finder"
      |     }
      |     
      +-o AppleMobileFileIntegrity  <class AppleMobileFileIntegrity, id 0x1000002d5, registered, ma$
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "com.apple.driver.AppleMobileFileIntegrity"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "AppleMobileFileIntegrity"
      |     "IOMatchCategory" = "AppleMobileFileIntegrity"
      |     "IOUserClientClass" = "AppleMobileFileIntegrityUserClient"
      |     "IOResourceMatch" = "IOBSD"
      |   }
      |   
      +-o IONetworkStack  <class IONetworkStack, id 0x1000002d6, registered, matched, active, busy $
      | | {
      | |   "IOProbeScore" = 0
      | |   "CFBundleIdentifier" = "com.apple.iokit.IONetworkingFamily"
      | |   "IOProviderClass" = "IOResources"
      | |   "IOClass" = "IONetworkStack"
      | |   "IOMatchCategory" = "IONetworkStack"
      | |   "IOUserClientClass" = "IONetworkStackUserClient"
      | |   "IOResourceMatch" = "IOBSD"
      | | }
      | | 
      | +-o IONetworkStackUserClient  <class IONetworkStackUserClient, id 0x10000031a, !registered,$
      |     {
      |       "IOUserClientCreator" = "pid 46, configd"
      |     }
      |     
      +-o com_apple_filesystems_hfs_encodings  <class com_apple_filesystems_hfs_encodings, id 0x100$
      |   {
      |     "IOClass" = "com_apple_filesystems_hfs_encodings"
      |     "IOProviderClass" = "IOResources"
      |     "IOMatchCategory" = "com_apple_filesystems_hfs_encodings"
      |     "IOResourceMatch" = "IOBSD"
      |     "CFBundleIdentifier" = "com.apple.filesystems.hfs.encodings.kext"
      |     "IOProbeScore" = 0
      |   }
      |   
      +-o com_apple_filesystems_hfs  <class com_apple_filesystems_hfs, id 0x1000002d8, !registered,$
      |   {
      |     "IOClass" = "com_apple_filesystems_hfs"
      |     "IOProviderClass" = "IOResources"
      |     "IOMatchCategory" = "com_apple_filesystems_hfs"
      |     "IOResourceMatch" = "IOBSD"
      |     "CFBundleIdentifier" = "com.apple.filesystems.hfs.kext"
      |     "IOProbeScore" = 0
      |   }
      |   
      +-o com_apple_BootCache  <class com_apple_BootCache, id 0x1000002d9, !registered, !matched, a$
      |   {
      |     "IOClass" = "com_apple_BootCache"
      |     "IOProviderClass" = "IOResources"
      |     "IOMatchCategory" = "com_apple_BootCache"
      |     "IOResourceMatch" = "IOBSD"
      |     "CFBundleIdentifier" = "com.apple.BootCache"
      |     "IOProbeScore" = 0
      |   }
      |   
      +-o com_apple_AppleFSCompression_AppleFSCompressionTypeZlib  <class com_apple_AppleFSCompress$
      |   {
      |     "IOClass" = "com_apple_AppleFSCompression_AppleFSCompressionTypeZlib"
      |     "CFBundleIdentifier" = "com.apple.AppleFSCompression.AppleFSCompressionTypeZlib"
      |     "IOProviderClass" = "IOResources"
      |     "com.apple.AppleFSCompression.providesType7" = Yes
      |     "com.apple.AppleFSCompression.providesType9" = Yes
      |     "IOResourceMatch" = "IOBSD"
      |     "IOProbeScore" = 0
      |     "IOMatchCategory" = "com_apple_AppleFSCompression_AppleFSCompressionTypeZlib"
      |     "com.apple.AppleFSCompression.providesType4" = Yes
      |     "com.apple.AppleFSCompression.providesType10" = Yes
      |     "com.apple.AppleFSCompression.providesType8" = Yes
      |     "com.apple.AppleFSCompression.providesType11" = Yes
      |     "com.apple.AppleFSCompression.providesType12" = Yes
      |     "com.apple.AppleFSCompression.providesType3" = Yes
      |   }
      |   
      +-o com_apple_AppleFSCompression_AppleFSCompressionTypeDataless  <class com_apple_AppleFSComp$
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "com.apple.AppleFSCompression.AppleFSCompressionTypeDataless"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "com_apple_AppleFSCompression_AppleFSCompressionTypeDataless"
      |     "IOMatchCategory" = "com_apple_AppleFSCompression_AppleFSCompressionTypeDataless"
      |     "com.apple.AppleFSCompression.providesType5" = Yes
      |     "IOResourceMatch" = "IOBSD"
      |   }
      |   
      +-o AppleIntelSlowAdaptiveClockingManager  <class AppleIntelSlowAdaptiveClockingManager, id 0$
      |   {
      |     "IOClass" = "AppleIntelSlowAdaptiveClockingManager"
      |     "IOMatchCategory" = "AppleIntelSlowAdaptiveClockingManager"
      |     "IOProbeScore" = 4000
      |     "IOProviderClass" = "IOResources"
      |     "CFBundleIdentifier" = "com.apple.driver.AppleIntelSlowAdaptiveClocking"
      |   }
      |   
      +-o AppleHV  <class AppleHV, id 0x10000033f, registered, matched, active, busy 0 (0 ms), reta$
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "com.apple.driver.AppleHV"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "AppleHV"
      |     "IOMatchCategory" = "AppleHV"
      |     "IOUserClientClass" = "AppleHVClient"
      |     "IOResourceMatch" = "IOKit"
      |   }
      |   
      +-o AppleSSE  <class AppleSSE, id 0x100000340, registered, matched, active, busy 0 (1 ms), re$
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "com.apple.driver.AppleSSE"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "AppleSSE"
      |     "IOMatchCategory" = "AppleSSE"
      |     "IOUserClientClass" = "AppleSSEUserClient"
      |     "IOPowerManagement" = {"CapabilityFlags"=2,"MaxPowerState"=1,"CurrentPowerState"=1}
      |   }
      |   
      +-o CodecCommanderResidency  <class CodecCommanderResidency, id 0x100000341, !registered, !ma$
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "org.tw.CodecCommander"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "CodecCommanderResidency"
      |     "IOMatchCategory" = "CodecCommanderResidency"
      |     "RM,Version" = "org.tw.CodecCommander 2.6.2"
      |     "RM,Build" = "Release-RehabMan"
      |   }
      |   
      +-o Dont_Steal_Mac_OS_X  <class Dont_Steal_Mac_OS_X, id 0x100000342, !registered, !matched, a$
      |   {
      |     "IOClass" = "Dont_Steal_Mac_OS_X"
      |     "IOProviderClass" = "IOResources"
      |     "IOMatchCategory" = "Dont_Steal_Mac_OS_X"
      |     "IOResourceMatch" = "IOKit"
      |     "CFBundleIdentifier" = "com.apple.Dont_Steal_Mac_OS_X"
      |     "IOProbeScore" = 0
      |   }
      |   
      +-o IOBluetoothHCIController  <class IOBluetoothHCIController, id 0x100000343, registered, ma$
      | | {
      | |   "SupportWoBT" = No
      | |   "HCIVersion" = 7
      | |   "ActiveControllerInfo" = {"ActiveControllerProductID"=25616,"ActiveControllerActiveConn$
      | |   "ConfigState" = 0
      | |   "BluetoothDeviceAddressData" = <441ca8e26ea0>
      | |   "PowerOptions" = 15
      | |   "Built-In" = Yes
      | |   "ChipsetID" = 102
      | |   "SupportConcurrentCreateConnection" = No
      | |   "IOResourceMatch" = "IOKit"
      | |   "SupportPowerOff" = Yes
      | |   "FirmwareVersion" = 5
      | |   "BluetoothTransportConnected" = Yes
      | |   "BluetoothDeviceAddress" = "44-1C-A8-E2-6E-A0"
      | |   "LMPLoggingEnabled" = No
      | |   "HCIControllerPowerIsOn" = Yes
      | |   "SupportDPLE" = No
      | |   "BluetoothVendor" = "AppleBroadcom"
      | |   "LocalDeviceScanState" = 0
      | |   "SupportDeepIdle" = No
      | |   "FirmwareVersionString" = "v5 c4518"
      | |   "ActiveBluetoothControllerVendor" = "Broadcom"
      | |   "SupportNewIdlePolicy" = No
      | |   "BluetoothLocalName" = "Rob’s MacBook Pro"
      | |   "FeatureFlags" = 7
      | |   "idVendor" = 2652
      | |   "ClassOfDevice" = 3670284
      | |   "idProduct" = 25616
      | |   "ManufacturerName" = 15
      | |   "LMPVersion" = 7
      | |   "HCISupportedFeatures" = <877bffdbfecffebf>
      | |   "CFBundleIdentifier" = "com.apple.iokit.IOBluetoothFamily"
      | |   "AllowedIncomingL2CAPChannels" = ({"PSM"=3},{"PSM"=1},{"PSM"=17},{"PSM"=19},{"PSM"=15},$
      | |   "IOProviderClass" = "IOResources"
      | |   "AllowedIncomingRFCOMMChannels" = ({"ChannelIsSecure"=0,"ChannelNumber"=4},{"ChannelIsS$
      | |   "TransportType" = "USB"
      | |   "IOReportLegendPublic" = Yes
      | |   "HCIRevision" = 4518
      | |   "IOClass" = "IOBluetoothHCIController"
      | |   "LocationID" = 338690048
      | |   "DefaultIdleTime" = 8356
      | |   "RemoteWakeEnabled" = Yes
      | |   "IOGeneralInterest" = "IOCommand is not serializable"
      | |   "IOReportLegend" = ({"IOReportChannels"=((4779480634386507122,17180000258,"Bluetooth In$
      | |   "IOMatchCategory" = "IOBluetoothHCIController"
      | |   "SupportBTRS" = No
      | |   "IOProbeScore" = 0
      | |   "LMPSubversion" = 8453
      | | }
      | | 
      | +-o AppleBroadcomBluetoothHostController  <class AppleBroadcomBluetoothHostController, id 0$
      | |   {
      | |     "SupportWoBT" = No
      | |     "HCIVersion" = 7
      | |     "ActiveControllerInfo" = {"ActiveControllerProductID"=25616,"ActiveControllerActiveCo$
      | |     "ConfigState" = 0
      | |     "BluetoothDeviceAddressData" = <441ca8e26ea0>
      | |     "Built-In" = Yes
      | |     "ChipsetID" = 102
      | |     "PowerOptions" = 15
      | |     "SupportConcurrentCreateConnection" = No
      | |     "SupportPowerOff" = Yes
      | |     "FirmwareVersion" = 5
      | |     "BluetoothTransportConnected" = Yes
      | |     "SupportDPLE" = No
      | |     "BluetoothDeviceAddress" = "44-1C-A8-E2-6E-A0"
      | |     "HCIControllerPowerIsOn" = Yes
      | |     "BluetoothVendor" = "AppleBroadcom"
      | |     "LocalDeviceScanState" = 0
      | |     "FirmwareVersionString" = "v5 c4518"
      | |     "ActiveBluetoothControllerVendor" = "Broadcom"
      | |     "SupportNewIdlePolicy" = No
      | |     "BluetoothLocalName" = "Rob’s MacBook Pro"
      | |     "FeatureFlags" = 7
      | |     "idVendor" = 2652
      | |     "ClassOfDevice" = 3670284
      | |     "idProduct" = 25616
      | |     "ManufacturerName" = 15
      | |     "LMPVersion" = 7
      | |     "HCISupportedFeatures" = <877bffdbfecffebf>
      | |     "AllowedIncomingL2CAPChannels" = ({"PSM"=3},{"PSM"=1},{"PSM"=17},{"PSM"=19},{"PSM"=15$
      | |     "RemoteWakeEnabled" = Yes
      | |     "AllowedIncomingRFCOMMChannels" = ({"ChannelIsSecure"=0,"ChannelNumber"=4},{"ChannelI$
      | |     "IOReportLegendPublic" = Yes
      | |     "HCIRevision" = 4518
      | |     "LocationID" = 338690048
      | |     "DefaultIdleTime" = 8356
      | |     "IOGeneralInterest" = "IOCommand is not serializable"
      | |     "IOReportLegend" = ({"IOReportChannels"=((4779480634386507122,17180000258,"Bluetooth $
      | |     "SupportBTRS" = No
      | |     "LMPSubversion" = 8453
      | |   }
      | |   
      | +-o IOBluetoothHCIUserClient  <class IOBluetoothHCIUserClient, id 0x1000003cd, !registered,$
      | |   {
      | |     "IOUserClientCreator" = "pid 89, blued"
      | |   }
      | |   
      | +-o IOBluetoothHCIUserClient  <class IOBluetoothHCIUserClient, id 0x10000042d, !registered,$
      | |   {
      | |     "IOUserClientCreator" = "pid 270, useractivityd"
      | |   }
      | |   
      | +-o IOBluetoothHCIUserClient  <class IOBluetoothHCIUserClient, id 0x100000455, !registered,$
      | |   {
      | |     "IOUserClientCreator" = "pid 275, sharingd"
      | |   }
      | |   
      | +-o IOBluetoothHCIUserClient  <class IOBluetoothHCIUserClient, id 0x10000045f, !registered,$
      | |   {
      | |     "IOUserClientCreator" = "pid 246, UserEventAgent"
      | |   }
      | |   
      | +-o IOBluetoothHCIUserClient  <class IOBluetoothHCIUserClient, id 0x10000046d, !registered,$
      | |   {
      | |     "IOUserClientCreator" = "pid 324, cloudpaird"
      | |   }
      | |   
      | +-o IOBluetoothHCIUserClient  <class IOBluetoothHCIUserClient, id 0x100000474, !registered,$
      |     {
      |       "IOUserClientCreator" = "pid 388, wifivelocityd"
      |     }
      |     
      +-o IOBluetoothSerialManager  <class IOBluetoothSerialManager, id 0x100000344, registered, ma$
      | | {
      | |   "IOPropertyMatch" = {"IOSerialManagerMustLoad"=Yes}
      | |   "CFBundleIdentifier" = "com.apple.iokit.IOBluetoothSerialManager"
      | |   "IOMatchCategory" = "IOBluetoothSerialManager"
      | |   "IOClass" = "IOBluetoothSerialManager"
      | |   "IOProviderClass" = "IOResources"
      | |   "IOProbeScore" = 0
      | |   "IOResourceMatch" = "IOKit"
      | | }
      | | 
      | +-o IOBluetoothSerialClient  <class IOBluetoothSerialClient, id 0x100000387, !registered, !$
      |   | {
      |   |   "BTName" = "incoming port - Bluetooth-Incoming-Port"
      |   |   "P49SerialPort" = 1
      |   |   "HiddenPort" = 1
      |   |   "IOTTYBaseName" = "Bluetooth-Incoming-Port"
      |   |   "BTRFCOMMChannel" = 3
      |   |   "BTAuthenticationRequired" = No
      |   |   "BTSerialConnectionType" = 0
      |   |   "BTPSM" = 3
      |   |   "BTEncryptionType" = No
      |   |   "BTTTYName" = "Bluetooth-Incoming-Port"
      |   | }
      |   | 
      |   +-o IOBluetoothSerialClientSerialStreamSync  <class IOBluetoothSerialClientSerialStreamSy$
      |     | {
      |     |   "IOTTYBaseName" = "Bluetooth-Incoming-Port"
      |     |   "IOTTYSuffix" = ""
      |     | }
      |     | 
      |     +-o IOSerialBSDClient  <class IOSerialBSDClient, id 0x100000389, registered, matched, a$
      |         {
      |           "IOClass" = "IOSerialBSDClient"
      |           "CFBundleIdentifier" = "com.apple.iokit.IOSerialFamily"
      |           "IOProviderClass" = "IOSerialStreamSync"
      |           "IOTTYBaseName" = "Bluetooth-Incoming-Port"
      |           "IOSerialBSDClientType" = "IORS232SerialStream"
      |           "IOProbeScore" = 1000
      |           "IOCalloutDevice" = "/dev/cu.Bluetooth-Incoming-Port"
      |           "IODialinDevice" = "/dev/tty.Bluetooth-Incoming-Port"
      |           "IOMatchCategory" = "IODefaultMatchCategory"
      |           "IOTTYDevice" = "Bluetooth-Incoming-Port"
      |           "IOResourceMatch" = "IOBSD"
      |           "IOTTYSuffix" = ""
      |         }
      |         
      +-o IODisplayWrangler  <class IODisplayWrangler, id 0x100000345, registered, matched, active,$
      | | {
      | |   "IOProbeScore" = 0
      | |   "CFBundleIdentifier" = "com.apple.iokit.IOGraphicsFamily"
      | |   "IOMatchCategory" = "IOGraphics"
      | |   "IOClass" = "IODisplayWrangler"
      | |   "IOProviderClass" = "IOResources"
      | |   "IOGeneralInterest" = "IOCommand is not serializable"
      | |   "IOGraphicsIgnoreParameters" = {"aupc"=Yes,"auph"=Yes," bpc"=Yes,"aums"=Yes,"aupp"=Yes}
      | |   "IOUserClientClass" = "IOAccelerationUserClient"
      | |   "IOPowerManagement" = {"CapabilityFlags"=32832,"MaxPowerState"=4,"ActivityTickles"=781,$
      | |   "IOGraphicsPrefsParameters" = {"thue"=Yes,"pscn"=Yes,"vbst"=Yes,"tbri"=Yes,"oscn"=Yes,"$
      | |   "IOResourceMatch" = "IOKit"
      | | }
      | | 
      | +-o IOAccelerationUserClient  <class IOAccelerationUserClient, id 0x1000003ea, !registered,$
      |     {
      |       "IOUserClientCreator" = "pid 128, WindowServer"
      |     }
      |     
      +-o IOSurfaceRoot  <class IOSurfaceRoot, id 0x100000346, registered, matched, active, busy 0 $
      | | {
      | |   "IOClass" = "IOSurfaceRoot"
      | |   "IOProviderClass" = "IOResources"
      | |   "IOMatchCategory" = "IOSurfaceRoot"
      | |   "IOResourceMatch" = "IOBSD"
      | |   "CFBundleIdentifier" = "com.apple.iokit.IOSurface"
      | |   "IOProbeScore" = 0
      | | }
      | | 
      | +-o IOSurfaceRootUserClient  <class IOSurfaceRootUserClient, id 0x1000003f3, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 128, WindowServer"
      | |   }
      | |   
      | +-o IOSurfaceRootUserClient  <class IOSurfaceRootUserClient, id 0x100000436, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 264, Spotlight"
      | |   }
      | |   
      | +-o IOSurfaceRootUserClient  <class IOSurfaceRootUserClient, id 0x10000043e, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 254, SystemUIServer"
      | |   }
      | |   
      | +-o IOSurfaceRootUserClient  <class IOSurfaceRootUserClient, id 0x100000449, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 255, Finder"
      | |   }
      | |   
      | +-o IOSurfaceRootUserClient  <class IOSurfaceRootUserClient, id 0x100000457, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 315, NotificationCent"
      | |   }
      | |   
      | +-o IOSurfaceRootUserClient  <class IOSurfaceRootUserClient, id 0x100000472, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 94, loginwindow"
      | |   }
      | |   
      | +-o IOSurfaceRootUserClient  <class IOSurfaceRootUserClient, id 0x100000476, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 394, OSDUIHelper"
      | |   }
      | |   
      | +-o IOSurfaceRootUserClient  <class IOSurfaceRootUserClient, id 0x10000047e, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 395, waterfox"
      | |   }
      | |   
      | +-o IOSurfaceRootUserClient  <class IOSurfaceRootUserClient, id 0x10000048f, !registered, !$
      | |   {
      | |     "IOUserClientCreator" = "pid 421, Terminal"
      | |   }
      | |   
      | +-o IOSurfaceRootUserClient  <class IOSurfaceRootUserClient, id 0x10000049f, !registered, !$
      |     {
      |       "IOUserClientCreator" = "pid 444, TextEdit"
      |     }
      |     
      +-o IOUserEthernetResource  <class IOUserEthernetResource, id 0x100000347, registered, matche$
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "com.apple.iokit.IOUserEthernet"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "IOUserEthernetResource"
      |     "IOMatchCategory" = "IOUserEthernetResource"
      |     "IOUserClientClass" = "IOUserEthernetResourceUserClient"
      |     "IOResourceMatch" = "IOKit"
      |   }
      |   
      +-o com_apple_driver_pmtelemetry  <class com_apple_driver_pmtelemetry, id 0x100000348, regist$
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "com.apple.driver.pmtelemetry"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "com_apple_driver_pmtelemetry"
      |     "IOMatchCategory" = "com_apple_driver_pmtelemetry"
      |     "IOReportLegendPublic" = Yes
      |     "IOReportLegend" = ({"IOReportChannels"=((5500111614299357440,4295098369,"SPA raw"),(55$
      |   }
      |   
      +-o BrcmFirmwareStore  <class BrcmFirmwareStore, id 0x100000367, registered, matched, active,$
      |   {
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "com.no-one.BrcmFirmwareStore"
      |     "IOProviderClass" = "IOResources"
      |     "IOClass" = "BrcmFirmwareStore"
      |     "IOMatchCategory" = "BrcmFirmwareStore"
      |     "RM,Version" = "com.no-one.BrcmFirmwareStore 2.2.7"
      |     "RM,Build" = "Release-RehabMan"
      |   }
      |   
      +-o BrcmPatchRAMResidency  <class BrcmPatchRAMResidency, id 0x10000036f, registered, matched,$
      |   {
      |     "IOClass" = "BrcmPatchRAMResidency"
      |     "IOProviderClass" = "IOResources"
      |     "IOMatchCategory" = "BrcmPatchRAMResidency"
      |     "IOProbeScore" = 0
      |     "CFBundleIdentifier" = "com.no-one.BrcmPatchRAM2"
      |   }
      |   
      +-o AppleSCSISubsystemGlobals  <class AppleSCSISubsystemGlobals, id 0x1000003bc, registered, $
          {
            "IOClass" = "AppleSCSISubsystemGlobals"
            "IOProviderClass" = "IOResources"
            "IOMatchCategory" = "com.apple.iokit.IOSCSIArchitectureModelFamily"
            "IOResourceMatch" = "com.apple.iokit.SCSISubsystemGlobals"
            "CFBundleIdentifier" = "com.apple.iokit.IOSCSIArchitectureModelFamily"
            "IOProbeScore" = 0
          }
          



<HTML>
<HEAD>
<META NAME="GENERATOR" CONTENT="HWiNFO64 v5.44-3070">
<STYLE>
A { text-decoration: none }
A:hover { text-decoration: underline }
TD    { font:       80% verdana, tahoma, ms sans serif, arial; color: #000000; vertical-align: text-center; text-align: left }
TD.dn { font:       70% verdana, tahoma, ms sans serif, arial; color: #000000; vertical-align: text-center }
TD.di { font: bold  80% verdana, tahoma, ms sans serif, arial; color: #000000; vertical-align: text-center }
TD.ds { font: bold  80% verdana, tahoma, ms sans serif, arial; color: #000080; vertical-align: text-center }
TD.dt { font: bold 110% verdana, tahoma, ms sans serif, arial; color: #000080; vertical-align: text-center }
TD.pt { font: bold 140% verdana, tahoma, ms sans serif, arial; color: #000080; vertical-align: text-center }
</STYLE>
<TITLE>HWiNFO64 Report</TITLE>
</HEAD>
<BODY BGCOLOR="#FFFFFF">
<TABLE WIDTH="100%"><TD CLASS=pt>HWiNFO64 v5.44-3070<TR><TD></TABLE>
<TABLE>
<TR><TD WIDTH=16>&nbsp;<TD WIDTH=16><TD><TD><TD>
<TR><TD><B>Creation Time</B><TD><TD>18.02.2017 23:04<TD><TD>
</TABLE><BR><BR>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Current Computer]</I>
<TR><TD><TD CLASS=di>Computer Brand Name:<TD CLASS=di>DELL XPS 13 9360
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Operating System]</I>
<TR><TD><TD>Operating System:<TD>Microsoft Windows 10 (x64) Build 14393 (RS1)
<TR><TD><TD>UEFI Boot:<TD>Present
<TR><TD>&nbsp;<TD><TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Central Processor(s)<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[CPU Unit Count]</I>
<TR><TD><TD CLASS=di>Number Of Processor Packages (Physical):<TD CLASS=di>1
<TR><TD><TD CLASS=di>Number Of Processor Cores:<TD CLASS=di>2
<TR><TD><TD CLASS=di>Number Of Logical Processors:<TD CLASS=di>4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Core i7-7500U<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Processor Name:<TD CLASS=di>Intel Core i7-7500U
<TR><TD><TD CLASS=di>Original Processor Frequency:<TD CLASS=di>2900.0 MHz
<TR><TD><TD CLASS=di>Original Processor Frequency [MHz]:<TD CLASS=di>2900
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>CPU ID:<TD>000806E9
<TR><TD><TD>CPU Brand Name:<TD>Intel(R) Core(TM) i7-7500U CPU @ 2.70GHz
<TR><TD><TD CLASS=dn>CPU Vendor:<TD CLASS=dn>GenuineIntel
<TR><TD><TD>CPU Stepping:<TD>H0
<TR><TD><TD>CPU Code Name:<TD>Kaby Lake-U
<TR><TD><TD>CPU S-Spec:<TD>SR2ZV, SR341
<TR><TD><TD>CPU Thermal Design Power (TDP):<TD>15.0 W
<TR><TD><TD>CPU Power Limits (Max):<TD>Power = Unlimited, Time = Unlimited
<TR><TD><TD>CPU Power Limit 1 - Long Duration:<TD> (15.00 W) (28.00 sec) [Unlocked]
<TR><TD><TD>CPU Power Limit 2 - Short Duration:<TD> (25.00 W) (2.44 ms) [Unlocked]
<TR><TD><TD>Configurable TDP Level 1 (Down):<TD>7.50 W (Unlimited range), 800 MHz
<TR><TD><TD>Configurable TDP Level 2 (Up):<TD>25.00 W (Unlimited range), 2900 MHz
<TR><TD><TD>Current Configurable TDP Level:<TD>Nominal [Unlocked]
<TR><TD><TD>CPU Type:<TD>Production Unit
<TR><TD><TD>CPU Platform:<TD>BGA1356/BGA1515
<TR><TD><TD>Microcode Update Revision:<TD>48
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>Number of CPU Cores:<TD>2
<TR><TD><TD>Number of Logical CPUs:<TD>4
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Operating Points]</I>
<TR><TD><TD>CPU MFM (LowPower):<TD>400.0 MHz = 4 x 100.0 MHz
<TR><TD><TD>CPU LFM (Minimum):<TD>400.0 MHz = 4 x 100.0 MHz
<TR><TD><TD>CPU HFM (Maximum):<TD>2900.0 MHz = 29 x 100.0 MHz
<TR><TD><TD>CPU Turbo:<TD>3500.0 MHz = 35 x 100.0 MHz [Unlocked]
<TR><TD><TD>CPU Current:<TD>3491.5 MHz = 35 x 99.8 MHz @ 1.0154 V
<TR><TD><TD>Ring Maximum:<TD>3300.0 MHz = 33.00 x 100.0 MHz
<TR><TD><TD>Ring Current:<TD>3291.9 MHz = 33.00 x 99.8 MHz
<TR><TD><TD>System Agent Current:<TD>798.0 MHz = 8.00 x 99.8 MHz
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>CPU Bus Type:<TD>Intel Direct Media Interface (DMI) v2.0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[IA Overclocking]</I>
<TR><TD><TD>Voltage Offset:<TD>Supported
<TR><TD><TD>Voltage Override:<TD>Supported
<TR><TD><TD>Ratio Overclocking:<TD>Not Supported
<TR><TD><TD>Fused Ratio Limit:<TD>35x
<TR><TD><TD>Voltage Mode:<TD>Interpolative
<TR><TD><TD>Voltage Offset:<TD>0 mV
<TR><TD><TD>IccMax:<TD>33.00 A
<TR><TD CLASS=ds COLSPAN=3><I>[GT Overclocking (Slice-EUs)]</I>
<TR><TD><TD>Voltage Offset:<TD>Supported
<TR><TD><TD>Voltage Override:<TD>Supported
<TR><TD><TD>Ratio Overclocking:<TD>Not Supported
<TR><TD><TD>Fused Ratio Limit:<TD>21x
<TR><TD><TD>Voltage Mode:<TD>Interpolative
<TR><TD><TD>Voltage Offset:<TD>0 mV
<TR><TD><TD>IccMax:<TD>35.00 A
<TR><TD CLASS=ds COLSPAN=3><I>[CLR (CBo/LLC/Ring Overclocking]</I>
<TR><TD><TD>Voltage Offset:<TD>Supported
<TR><TD><TD>Voltage Override:<TD>Supported
<TR><TD><TD>Ratio Overclocking:<TD>Not Supported
<TR><TD><TD>Fused Ratio Limit:<TD>33x
<TR><TD><TD>Voltage Mode:<TD>Interpolative
<TR><TD><TD>Voltage Offset:<TD>0 mV
<TR><TD><TD>IccMax:<TD>33.00 A
<TR><TD CLASS=ds COLSPAN=3><I>[GT Overclocking (Unslice-Fixed Functions)]</I>
<TR><TD><TD>Voltage Offset:<TD>Supported
<TR><TD><TD>Voltage Override:<TD>Supported
<TR><TD><TD>Ratio Overclocking:<TD>Not Supported
<TR><TD><TD>Fused Ratio Limit:<TD>21x
<TR><TD><TD>Voltage Mode:<TD>Interpolative
<TR><TD><TD>Voltage Offset:<TD>0 mV
<TR><TD><TD>IccMax:<TD>35.00 A
<TR><TD CLASS=ds COLSPAN=3><I>[Uncore/SA Overclocking]</I>
<TR><TD><TD>Voltage Offset:<TD>Supported
<TR><TD><TD>Voltage Override:<TD>Not Supported
<TR><TD><TD>Ratio Overclocking:<TD>Not Supported
<TR><TD><TD>Fused Ratio Limit:<TD>N/A
<TR><TD><TD>Voltage Mode:<TD>Interpolative
<TR><TD><TD>Voltage Offset:<TD>0 mV
<TR><TD><TD>IccMax:<TD>6.00 A
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Cache and TLB]</I>
<TR><TD><TD>L1 Cache:<TD>Instruction: 2 x 32 KBytes, Data: 2 x 32 KBytes
<TR><TD><TD>L2 Cache:<TD>Integrated: 2 x 256 KBytes
<TR><TD><TD>L3 Cache:<TD>4 MBytes
<TR><TD><TD CLASS=dn>Instruction TLB:<TD CLASS=dn>2MB/4MB Pages, Fully associative, 8 entries
<TR><TD><TD CLASS=dn>Data TLB:<TD CLASS=dn>4 KB Pages, 4-way set associative, 64 entries
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Enhanced Features]</I>
<TR><TD><TD CLASS=dn>Thermal Monitor 1:<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>Thermal Monitor 2:<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>Enhanced Intel SpeedStep (GV3):<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>Bi-directional PROCHOT#:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Extended Auto-HALT State C1E:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>MLC Streamer Prefetcher<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>MLC Spatial Prefetcher<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>DCU Streamer Prefetcher<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>DCU IP Prefetcher<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>Intel Dynamic Acceleration (IDA) Technology:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>Intel Dynamic FSB Switching:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>Intel Turbo Boost Technology:<TD CLASS=dn>Supported, Enabled
<TR><TD><TD CLASS=dn>Programmable Ratio Limits:<TD CLASS=dn>Supported, Disabled
<TR><TD><TD CLASS=dn>Programmable TDC/TDP Limits:<TD CLASS=dn>Supported, Disabled
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[CPU SKU Features]</I>
<TR><TD><TD CLASS=dn>Display HD Audio:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>DMI x4:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>DRAM ECC:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>DMI in Gen2 Mode:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>PEG in Gen2 Mode:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>1N Mode DDR Timings:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>2 DIMMs per Channel:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>X2APIC:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Dual Memory Channel:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Integrated GPU:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>DDR Overclocking:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>DDR3L:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Maximum Memory Size per Channel:<TD CLASS=dn>32 GB (unlimited)
<TR><TD><TD CLASS=dn>Overclocking:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Additive Graphics:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Additive Graphics:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>PCIe Gen 3:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>DMI Gen 3:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>DDR4:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>LPDDR3:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>BCLK OC Limit:<TD CLASS=dn>100 MHz
<TR><TD><TD CLASS=dn>Maximum Supported LPDDR3 Frequency:<TD CLASS=dn>1067 MHz
<TR><TD><TD CLASS=dn>Maximum Supported DDR4 Frequency:<TD CLASS=dn>1067 MHz
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Memory Ranges]</I>
<TR><TD><TD CLASS=dn>Maximum Physical Address Size:<TD CLASS=dn>39-bit (512 GBytes)
<TR><TD><TD CLASS=dn>Maximum Virtual Address Size:<TD CLASS=dn>48-bit (256 TBytes)
<TR><TD CLASS=ds COLSPAN=3><I>[MTRRs]</I>
<TR><TD><TD CLASS=dn>Range 80000000-100000000 (2048MB-4096MB) Type:<TD CLASS=dn>Uncacheable (UC)
<TR><TD><TD CLASS=dn>Range 7C000000-80000000 (1984MB-2048MB) Type:<TD CLASS=dn>Uncacheable (UC)
<TR><TD><TD CLASS=dn>Range 7B000000-7C000000 (1968MB-1984MB) Type:<TD CLASS=dn>Uncacheable (UC)
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Computer]</I>
<TR><TD><TD CLASS=di>Computer Brand Name:<TD CLASS=di>DELL XPS 13 9360
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Motherboard]</I>
<TR><TD><TD CLASS=di>Motherboard Model:<TD CLASS=di>DELL 0839Y6
<TR><TD><TD CLASS=di>Motherboard Chipset:<TD CLASS=di>Intel Kaby Lake-U Premium PCH
<TR><TD><TD>Motherboard Slots:<TD>1xPCI, 6xPCI Express x1, 1xPCI Express x2, 1xPCI Express x4, 1xPCI Express x16
<TR><TD><TD>PCI Express Version Supported:<TD>v3.0
<TR><TD><TD>USB Version Supported:<TD>v3.0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[BIOS]</I>
<TR><TD><TD>BIOS Manufacturer:<TD>Dell Inc.
<TR><TD><TD>BIOS Date:<TD>01/18/2017
<TR><TD><TD>BIOS Version:<TD>1.3.2
<TR><TD><TD>UEFI BIOS:<TD>Capable
</TABLE><BR><BR>
<TR><TD><TD>Device Name:<TD>I2C HID Device
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>IRQ:<TD>51
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PS/2 Compatible Mouse<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>PS/2 Compatible Mouse
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>IRQ:<TD>12
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>IRQ:<TD>12
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Standard PS/2 Keyboard<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Standard PS/2 Keyboard
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0060
<TR><TD><TD>I/O Port:<TD>0000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0060
<TR><TD><TD>I/O Port:<TD>0064
<TR><TD><TD>IRQ:<TD>1
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Legacy device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Legacy device
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FF000000 - FFFFFFFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FF000000 - FFFFFFFF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel(R) Serial IO GPIO Host Controller - INT344B<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Intel(R) Serial IO GPIO Host Controller - INT344B
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FDAF0000 - FDAFFFFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FDAF0000 - FDAFFFFF
<TR><TD><TD>Memory Location:<TD>FDAE0000 - FDAEFFFF
<TR><TD><TD>Memory Location:<TD>FDAC0000 - FDACFFFF
<TR><TD><TD>IRQ:<TD>14
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>1854 - 1857
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>1854 - 1857
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Programmable interrupt controller<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Programmable interrupt controller
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0020 - 0021
<TR><TD><TD>I/O Port:<TD>0030 - 0031
<TR><TD><TD>I/O Port:<TD>00A0 - 00A1
<TR><TD><TD>I/O Port:<TD>00B0 - 00B1
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0020 - 0021
<TR><TD><TD>I/O Port:<TD>0024 - 0025
<TR><TD><TD>I/O Port:<TD>0028 - 0029
<TR><TD><TD>I/O Port:<TD>002C - 002D
<TR><TD><TD>I/O Port:<TD>0030 - 0031
<TR><TD><TD>I/O Port:<TD>0034 - 0035
<TR><TD><TD>I/O Port:<TD>0038 - 0039
<TR><TD><TD>I/O Port:<TD>003C - 003D
<TR><TD><TD>I/O Port:<TD>00A0 - 00A1
<TR><TD><TD>I/O Port:<TD>00A4 - 00A5
<TR><TD><TD>I/O Port:<TD>00A8 - 00A9
<TR><TD><TD>I/O Port:<TD>00AC - 00AD
<TR><TD><TD>I/O Port:<TD>00B0 - 00B1
<TR><TD><TD>I/O Port:<TD>00B4 - 00B5
<TR><TD><TD>I/O Port:<TD>00B8 - 00B9
<TR><TD><TD>I/O Port:<TD>00BC - 00BD
<TR><TD><TD>I/O Port:<TD>04D0 - 04D1
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System timer<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>System timer
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0040 - 0043
<TR><TD><TD>DMA:<TD>0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0040 - 0043
<TR><TD><TD>I/O Port:<TD>0050 - 0053
<TR><TD><TD>IRQ:<TD>0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>High precision event timer<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>High precision event timer
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FED00000 - FED003FF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FED00000 - FED003FF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Express Root Complex<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>PCI Express Root Complex
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0000 - FFFFFFFF
<TR><TD><TD>Memory Location:<TD>000A0000 - 000BFFFF
<TR><TD><TD>Memory Location:<TD>000C4000 - 000C3FFF
<TR><TD><TD>Memory Location:<TD>000CC000 - 000CFFFF
<TR><TD><TD>Memory Location:<TD>000D4000 - 000D3FFF
<TR><TD><TD>Memory Location:<TD>000DC000 - 000DFFFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0000 - 0CF7
<TR><TD><TD>I/O Port:<TD>0D00 - FFFF
<TR><TD><TD>Memory Location:<TD>000A0000 - 000BFFFF
<TR><TD><TD>Memory Location:<TD>000C0000 - 000C3FFF
<TR><TD><TD>Memory Location:<TD>000C4000 - 000C7FFF
<TR><TD><TD>Memory Location:<TD>000C8000 - 000CBFFF
<TR><TD><TD>Memory Location:<TD>000CC000 - 000CFFFF
<TR><TD><TD>Memory Location:<TD>000D0000 - 000D3FFF
<TR><TD><TD>Memory Location:<TD>000D4000 - 000D7FFF
<TR><TD><TD>Memory Location:<TD>000D8000 - 000DBFFF
<TR><TD><TD>Memory Location:<TD>000DC000 - 000DFFFF
<TR><TD><TD>Memory Location:<TD>7F800000 - DFFFFFFF
<TR><TD><TD>Memory Location:<TD>FD000000 - FE7FFFFF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System CMOS/real time clock<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>System CMOS/real time clock
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0070 - 0077
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0070 - 0077
<TR><TD><TD>IRQ:<TD>8
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FED10000 - FED17FFF
<TR><TD><TD>Memory Location:<TD>FED20000 - FED3FFFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FED10000 - FED17FFF
<TR><TD><TD>Memory Location:<TD>FED18000 - FED18FFF
<TR><TD><TD>Memory Location:<TD>FED19000 - FED19FFF
<TR><TD><TD>Memory Location:<TD>E0000000 - EFFFFFFF
<TR><TD><TD>Memory Location:<TD>FED20000 - FED3FFFF
<TR><TD><TD>Memory Location:<TD>FED90000 - FED93FFF
<TR><TD><TD>Memory Location:<TD>FED45000 - FED8FFFF
<TR><TD><TD>Memory Location:<TD>FF000000 - FFFFFFFF
<TR><TD><TD>Memory Location:<TD>FEE00000 - FEEFFFFF
<TR><TD><TD>Memory Location:<TD>DFFE0000 - DFFFFFFF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>002E - 002F
<TR><TD><TD>I/O Port:<TD>0065
<TR><TD><TD>I/O Port:<TD>0000 - 006F
<TR><TD><TD>I/O Port:<TD>0092
<TR><TD><TD>I/O Port:<TD>FFFF
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD><TD>IRQ:<TD>1114369
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>002E - 002F
<TR><TD><TD>I/O Port:<TD>004E - 004F
<TR><TD><TD>I/O Port:<TD>0061
<TR><TD><TD>I/O Port:<TD>0063
<TR><TD><TD>I/O Port:<TD>0065
<TR><TD><TD>I/O Port:<TD>0067
<TR><TD><TD>I/O Port:<TD>0070
<TR><TD><TD>I/O Port:<TD>0080
<TR><TD><TD>I/O Port:<TD>0092
<TR><TD><TD>I/O Port:<TD>00B2 - 00B3
<TR><TD><TD>I/O Port:<TD>0680 - 069F
<TR><TD><TD>I/O Port:<TD>FFFF
<TR><TD><TD>I/O Port:<TD>FFFF
<TR><TD><TD>I/O Port:<TD>FFFF
<TR><TD><TD>I/O Port:<TD>1800 - 18FE
<TR><TD><TD>I/O Port:<TD>164E - 164F
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FE029000 - FE029FFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FE029000 - FE029FFF
<TR><TD><TD>Memory Location:<TD>FE028000 - FE028FFF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>FF00 - FFFE
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>FF00 - FFFE
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Motherboard resources<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Motherboard resources
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>Memory Location:<TD>FD000000 - FDABFFFF
<TR><TD><TD>Memory Location:<TD>FE036000 - FE03BFFF
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>Memory Location:<TD>FD000000 - FDABFFFF
<TR><TD><TD>Memory Location:<TD>FDAD0000 - FDADFFFF
<TR><TD><TD>Memory Location:<TD>FDB00000 - FDFFFFFF
<TR><TD><TD>Memory Location:<TD>FE000000 - FE01FFFF
<TR><TD><TD>Memory Location:<TD>FE036000 - FE03BFFF
<TR><TD><TD>Memory Location:<TD>FE03D000 - FE3FFFFF
<TR><TD><TD>Memory Location:<TD>FE410000 - FE7FFFFF
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Microsoft ACPI-Compliant Embedded Controller<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Name:<TD>Microsoft ACPI-Compliant Embedded Controller
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Assigned Resources]</I>
<TR><TD><TD>I/O Port:<TD>0930
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Alternative 1]</I>
<TR><TD><TD>I/O Port:<TD>0930
<TR><TD><TD>I/O Port:<TD>0934
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>BIOS<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>BIOS Vendor:<TD>Dell Inc.
<TR><TD><TD>BIOS Version:<TD>1.3.2
<TR><TD><TD>BIOS Release Date:<TD>01/18/2017
<TR><TD><TD>BIOS Start Segment:<TD>F000
<TR><TD><TD>BIOS Size:<TD>16384 KBytes
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>System BIOS Version:<TD>1.3
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>ISA Support:<TD>Not Present
<TR><TD><TD>MCA Support:<TD>Not Present
<TR><TD><TD>EISA Support:<TD>Not Present
<TR><TD><TD>PCI Support:<TD>Present
<TR><TD><TD>PC Card (PCMCIA) Support:<TD>Not Present
<TR><TD><TD>Plug-and-Play Support:<TD>Present
<TR><TD><TD>APM Support:<TD>Not Present
<TR><TD><TD>Flash BIOS:<TD>Present
<TR><TD><TD>BIOS Shadow:<TD>Present
<TR><TD><TD>VL-VESA Support:<TD>Not Present
<TR><TD><TD>ESCD Support:<TD>Not Present
<TR><TD><TD>Boot from CD:<TD>Present
<TR><TD><TD>Selectable Boot:<TD>Present
<TR><TD><TD>BIOS ROM Socketed:<TD>Not Present
<TR><TD><TD>Boot from PC Card:<TD>Not Present
<TR><TD><TD>EDD Support:<TD>Present
<TR><TD><TD>NEC PC-98 Support:<TD>Not Present
<TR><TD><TD>ACPI Support:<TD>Present
<TR><TD><TD>USB Legacy Support:<TD>Present
<TR><TD><TD>AGP Support:<TD>Not Present
<TR><TD><TD>I2O Boot Support:<TD>Not Present
<TR><TD><TD>LS-120 Boot Support:<TD>Not Present
<TR><TD><TD>ATAPI ZIP Drive Boot Support:<TD>Not Present
<TR><TD><TD>IEE1394 Boot Support:<TD>Not Present
<TR><TD><TD>Smart Battery Support:<TD>Present
<TR><TD><TD>BIOS Boot Specification Support:<TD>Present
<TR><TD><TD>Function key-initiated Network Service Boot Support:<TD>Present
<TR><TD><TD>Targeted Content Distribution Support:<TD>Present
<TR><TD><TD>UEFI Specification Support:<TD>Present
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>System Manufacturer:<TD>Dell Inc.
<TR><TD><TD>Product Name:<TD>XPS 13 9360
<TR><TD><TD>Product Version:<TD>Unknown
<TR><TD><TD>Product Serial Number:<TD>*Removed*
<TR><TD><TD>UUID:<TD>{*Removed*}
<TR><TD><TD>SKU Number:<TD>075B
<TR><TD><TD>Family:<TD>XPS
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Mainboard<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Mainboard Manufacturer:<TD>Dell Inc.
<TR><TD><TD>Mainboard Name:<TD>0839Y6
<TR><TD><TD>Mainboard Version:<TD>A00
<TR><TD><TD>Mainboard Serial Number:<TD>*Removed*
<TR><TD><TD>Asset Tag:<TD>Unknown
<TR><TD><TD>Location in chassis:<TD>Unknown
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Enclosure<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Manufacturer:<TD>Dell Inc.
<TR><TD><TD>Case Type:<TD>LapTop
<TR><TD><TD>Version:<TD>Unknown
<TR><TD><TD>Serial Number:<TD>*Removed*
<TR><TD><TD>Asset Tag Number:<TD>Unknown
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>On Board Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Description:<TD>&quot;Intel HD Graphics&quot;
<TR><TD><TD>Device Type:<TD>Video Adapter
<TR><TD><TD>Device Status:<TD>Enabled
<TR><TD>&nbsp;<TD><TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>OEM Strings<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD><TD>Dell System
<TR><TD><TD><TD>1[075B]
<TR><TD><TD><TD>3[1.0]
<TR><TD><TD><TD>12[www.dell.com]
<TR><TD><TD><TD>14[1]
<TR><TD><TD><TD>15[0]
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Configuration Options<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD><TD>Default string
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Event Log<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Built-in Pointing Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Type:<TD>Touch Pad
<TR><TD><TD>Interface Type:<TD>Bus mouse
<TR><TD><TD>Number of Buttons:<TD>2
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Power Controls<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Boot Information<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Boot Status:<TD>No error occured
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Management Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Description:<TD>LM78-1
<TR><TD><TD>Device Type:<TD>National Semiconductor LM78
<TR><TD><TD>Device Address:<TD>I/O: 0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Management Device Threshold Data<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Management Device Threshold Data<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Management Device Threshold Data<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>On Board Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Description:<TD> Onboard IGD
<TR><TD><TD>Device Type:<TD>Video Adapter
<TR><TD><TD>Device Status:<TD>Enabled
<TR><TD>&nbsp;<TD><TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>On Board Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Description:<TD> Onboard LAN
<TR><TD><TD>Device Type:<TD>Ethernet Adapter
<TR><TD><TD>Device Status:<TD>Enabled
<TR><TD>&nbsp;<TD><TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>On Board Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Device Description:<TD> Onboard 1394
<TR><TD><TD>Device Type:<TD>Unknown
<TR><TD><TD>Device Status:<TD>Enabled
<TR><TD>&nbsp;<TD><TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connectors<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>USB
<TR><TD><TD>Internal Reference:<TD>JUSB1
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>USB1
<TR><TD><TD>External Connector Type:<TD>Access Bus (USB)
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>USB
<TR><TD><TD>Internal Reference:<TD>JUSB2
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>USB2
<TR><TD><TD>External Connector Type:<TD>Access Bus (USB)
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>None<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>None
<TR><TD><TD>Internal Reference:<TD>JSD1
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Cardreader
<TR><TD><TD>External Connector Type:<TD>Unknown
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Audio Port<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Audio Port
<TR><TD><TD>Internal Reference:<TD>JHP1
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Audio Jack
<TR><TD><TD>External Connector Type:<TD>Mini-jack (headphones)
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>USB
<TR><TD><TD>Internal Reference:<TD>JTypeC
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>USB3
<TR><TD><TD>External Connector Type:<TD>Access Bus (USB)
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JeDP1 - eDP
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JNGFF1 - WLAN/BT/Wigig CONN
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JNGFF2 - HDD
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Keyboard Port<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Keyboard Port
<TR><TD><TD>Internal Reference:<TD>JKBTP1 - Keyboard
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JFAN1 - CPU FAN
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Audio Port<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Audio Port
<TR><TD><TD>Internal Reference:<TD>JSPK1 - Speaker
<TR><TD><TD>Internal Connector Type:<TD>Mini-jack (headphones)
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JXDP1 - CPU XDP Port
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JAPS1 - Automatic Power
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JLPDE1 - 80 PORT
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JDEG1 - Debug PORT
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Port Connector<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Port Type:<TD>Unknown
<TR><TD><TD>Internal Reference:<TD>JRTC1 - RTC
<TR><TD><TD>Internal Connector Type:<TD>None
<TR><TD><TD>External Reference:<TD>Unknown
<TR><TD><TD>External Connector Type:<TD>None
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>System Slots<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J6B2<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J6B2
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>16x / x16
<TR><TD><TD>Slot Length:<TD>Long
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J6B1<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J6B1
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J6D1<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J6D1
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J7B1<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J7B1
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J8B4<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J8B4
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J8D1<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J8D1
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J8D2<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J8D2
<TR><TD><TD>Slot Type:<TD>PCI Express
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>1x / x1
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>J8B3<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD>Slot Designation:<TD>J8B3
<TR><TD><TD>Slot Type:<TD>PCI
<TR><TD><TD>Slot Usage:<TD>In use
<TR><TD><TD>Slot Data Bus Width:<TD>32-bit
<TR><TD><TD>Slot Length:<TD>Short
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel ME<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[ME Host Status]</I>
<TR><TD><TD>ME Current Working State:<TD>Normal
<TR><TD><TD>Manufacturing Mode:<TD>Not Active
<TR><TD><TD>ME Current Operation Mode:<TD>Normal
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Intel Manageability Engine Features]</I>
<TR><TD><TD>Intel ME Version:<TD>11.6, Build 1142, Hot Fix 1
<TR><TD><TD>Intel ME Recovery Image Version:<TD>11.6, Build 1142, Hot Fix 1
<TR><TD><TD>Intel ME FITC Version:<TD>11.5, Build 1006, Hot Fix 1
<TR><TD><TD>Intel AMT Version:<TD>11.6.1, Build 1142
<TR><TD><TD>Intel AMT Applications Version:<TD>11.6.1
<TR><TD><TD>Flash Version:<TD>11.6.1
<TR><TD><TD>Netstack Version:<TD>11.6.1
<TR><TD><TD>Recovery Version:<TD>11.6.1, Build 1142
<TR><TD><TD>BIOS Version:<TD>1.0.7
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[ME Firmware Capabilities]</I>
<TR><TD><TD>Full Network Manageability:<TD>Not Capable
<TR><TD><TD>Standard Network Manageability:<TD>Not Capable
<TR><TD><TD>Manageability (AMT):<TD>Not Capable
<TR><TD><TD>Small Business Advantage:<TD>Not Capable
<TR><TD><TD>MEI3:<TD>Not Capable
<TR><TD><TD>Intel Anti-Theft:<TD>Not Capable
<TR><TD><TD>Capability Licensing Service:<TD>Capable
<TR><TD><TD>Virtualization Engine:<TD>Not Capable
<TR><TD><TD>Intel Sensor Hub (ISH):<TD>Not Capable
<TR><TD><TD>ICC Over Clocking:<TD>Not Capable
<TR><TD><TD>Protected Audio Video Path (PAVP):<TD>Capable
<TR><TD><TD>Network Frame Forwarder (NFF):<TD>Not Capable
<TR><TD><TD>Remote PC Assist (RPAT):<TD>Not Capable
<TR><TD><TD>IPV6:<TD>Not Capable
<TR><TD><TD>KVM Remote Control:<TD>Not Capable
<TR><TD><TD>Outbreak Containment Heuristic (OCH):<TD>Not Capable
<TR><TD><TD>Dynamic Application Loader (DAL):<TD>Capable
<TR><TD><TD>Cipher Transport Layer (TLS):<TD>Not Capable
<TR><TD><TD>Wireless LAN (WLAN):<TD>Not Capable
<TR><TD><TD>Platform Trust Technology (PTT):<TD>Capable
<TR><TD><TD>Near Field Communication (NFC):<TD>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[ME Firmware Feature State]</I>
<TR><TD><TD>Full Network Manageability:<TD>Disabled
<TR><TD><TD>Standard Network Manageability:<TD>Disabled
<TR><TD><TD>Manageability (AMT):<TD>Disabled
<TR><TD><TD>Small Business Advantage:<TD>Not Capable
<TR><TD><TD>MEI3:<TD>Not Capable
<TR><TD><TD>Intel Anti-Theft:<TD>Disabled
<TR><TD><TD>Capability Licensing Service:<TD>Enabled
<TR><TD><TD>Virtualization Engine:<TD>Disabled
<TR><TD><TD>Intel Sensor Hub (ISH):<TD>Disabled
<TR><TD><TD>ICC Over Clocking:<TD>Disabled
<TR><TD><TD>Protected Audio Video Path (PAVP):<TD>Enabled
<TR><TD><TD>Network Frame Forwarder (NFF):<TD>Not Capable
<TR><TD><TD>Remote PC Assist (RPAT):<TD>Disabled
<TR><TD><TD>IPV6:<TD>Disabled
<TR><TD><TD>KVM Remote Control:<TD>Disabled
<TR><TD><TD>Outbreak Containment Heuristic (OCH):<TD>Disabled
<TR><TD><TD>Dynamic Application Loader (DAL):<TD>Capable
<TR><TD><TD>Cipher Transport Layer (TLS):<TD>Disabled
<TR><TD><TD>Wireless LAN (WLAN):<TD>Disabled
<TR><TD><TD>Platform Trust Technology (PTT):<TD>Disabled
<TR><TD><TD>Near Field Communication (NFC):<TD>Disabled
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[ME Firmware Platform Type]</I>
<TR><TD><TD>Platform Target Usage Type:<TD>Mobile
<TR><TD><TD>Platform Target Market Type:<TD>Consumer
<TR><TD><TD>SKU:<TD>Regular SKU
<TR><TD><TD>ME Firmware Image Type:<TD>5.0MB Firmware
<TR><TD><TD>Platform Brand:<TD>None
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>Host ME Region Flash Protection Override (HMRFPO) Status:<TD>Locked
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Memory<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General information]</I>
<TR><TD><TD>Total Memory Size:<TD>16235 MBytes
<TR><TD><TD>Total Memory Size [MB]:<TD>16235
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Current Performance Settings]</I>
<TR><TD><TD>Maximum Supported Memory Clock:<TD>1066.7 MHz
<TR><TD><TD>Current Memory Clock:<TD>931.1 MHz
<TR><TD><TD>Current Timing (tCAS-tRCD-tRP-tRAS):<TD>14-17-17-40
<TR><TD><TD>Memory Runs At:<TD>Dual-Channel
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>Command Rate:<TD>1T
<TR><TD><TD>Read to Read Delay (tRD_RD) Same Rank:<TD>4T
<TR><TD><TD>Read to Read Delay (tRD_RD) Different Rank:<TD>4T
<TR><TD><TD>Read to Read Delay (tRD_RD) Different DIMM:<TD>8T
<TR><TD><TD>Write to Write Delay (tWR_WR) Same Rank:<TD>4T
<TR><TD><TD>Write to Write Delay (tWR_WR) Different Rank:<TD>4T
<TR><TD><TD>Write to Write Delay (tWR_WR) Different DIMM:<TD>7T
<TR><TD><TD>Read to Write Delay (tRD_WR) Same Rank:<TD>14T
<TR><TD><TD>Read to Write Delay (tRD_WR) Different Rank:<TD>14T
<TR><TD><TD>Read to Write Delay (tRD_WR) Different DIMM:<TD>15T
<TR><TD><TD>Write to Read Delay (tWR_RD) Same Rank (tWTR):<TD>25T
<TR><TD><TD>Write to Read Delay (tWR_RD) Different Rank:<TD>25T
<TR><TD><TD>Write to Read Delay (tWR_RD) Different DIMM:<TD>8T
<TR><TD><TD>RAS# to RAS# Delay (tRRD):<TD>10T
<TR><TD><TD>Refresh Cycle Time (tRFC):<TD>196T
<TR><TD><TD>Four Activate Window (tFAW):<TD>47T
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Bus<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Bus #0<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Kaby Lake-U - Host Bridge/DRAM Controller [H0]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Kaby Lake-U - Host Bridge/DRAM Controller [H0]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Kaby Lake-U - Host Bridge/DRAM Controller [H0]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Host-to-PCI Bridge
<TR><TD><TD>Revision ID:<TD>2 [H0]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:0:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5904&amp;SUBSYS_075B1028&amp;REV_02
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>N/A
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Intel(R) Xeon(R) E3 - 1200 v6/7th Gen Intel(R) Core(TM) Host Bridge/DRAM Registers - 5904
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5904&amp;SUBSYS_075B1028&amp;REV_02\3&amp;11583659&amp;0&amp;00
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Kaby Lake-U GT2 - Integrated Graphics Controller [H0]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Kaby Lake-U GT2 - Integrated Graphics Controller [H0]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Kaby Lake-U GT2 - Integrated Graphics Controller [H0]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>VGA Compatible Adapter
<TR><TD><TD>Revision ID:<TD>2 [H0]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:2:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5916&amp;SUBSYS_075B1028&amp;REV_02
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>1.1
<TR><TD><TD>Current Link Width:<TD>Not negotiated
<TR><TD><TD>Device/Port Type:<TD>Root Complex Integrated Endpoint
<TR><TD><TD>Slot Implemented:<TD>No
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>None
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>Disabled
<TR><TD><TD>L0s Exit Latency:<TD>&lt; 64 ns
<TR><TD><TD>L1 Exit Latency:<TD>&lt; 1 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>DB000000
<TR><TD><TD>Memory Base Address 2<TD>90000000
<TR><TD><TD>I/O Base Address 4<TD>F000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel Corporation
<TR><TD><TD>Driver Description:<TD>Intel(R) HD Graphics 620
<TR><TD><TD>Driver Provider:<TD>Intel Corporation
<TR><TD><TD>Driver Version:<TD>21.20.16.4526
<TR><TD><TD>Driver Date:<TD>22-Sep-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5916&amp;SUBSYS_075B1028&amp;REV_02\3&amp;11583659&amp;0&amp;10
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake - Dynamic Platform &amp; Thermal Framework Processor Participant<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake - Dynamic Platform &amp; Thermal Framework Processor Participant
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake - Dynamic Platform &amp; Thermal Framework Processor Participant
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Data Acquisition/Signal Processing Controller
<TR><TD><TD>Revision ID:<TD>2
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:4:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_1903&amp;SUBSYS_075B1028&amp;REV_02
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>IRQ16
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>FE020000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel
<TR><TD><TD>Driver Description:<TD>Intel(R) Dynamic Platform and Thermal Framework Processor Participant
<TR><TD><TD>Driver Provider:<TD>Intel
<TR><TD><TD>Driver Version:<TD>8.2.11000.2996
<TR><TD><TD>Driver Date:<TD>09-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_1903&amp;SUBSYS_075B1028&amp;REV_02\3&amp;11583659&amp;0&amp;20
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - USB 3.0 xHCI Controller  [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - USB 3.0 xHCI Controller  [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - USB 3.0 xHCI Controller  [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>USB xHCI Controller
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:20:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D2F&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>DC710000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>USB Version Supported:<TD>3.0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Generic USB xHCI Host Controller
<TR><TD><TD>Driver Description:<TD>USB xHCI Compliant Host Controller
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>14-Jul-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D2F&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;A0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB Root Hub<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port1] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port2] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port3] : Dell Wireless 1830 Bluetooth 4.1 LE<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.00
<TR><TD><TD>USB Device Speed:<TD>USB 1.1 Full-speed
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 Bluetooth 4.1 LE
<TR><TD><TD>Hardware ID:<TD>USB\VID_0A5C&amp;PID_6410
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Broadcom
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 Bluetooth 4.1 LE
<TR><TD><TD>Driver Provider:<TD>Broadcom Corporation
<TR><TD><TD>Driver Version:<TD>12.0.1.750
<TR><TD><TD>Driver Date:<TD>22-Sep-2015
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_0A5C&amp;PID_6410\441CA8E26EA0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port4] : USB Input Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.00
<TR><TD><TD>USB Device Speed:<TD>USB 1.1 Full-speed
<TR><TD><TD>Driver Description:<TD>USB Input Device
<TR><TD><TD>Hardware ID:<TD>USB\VID_04F3&amp;PID_20D0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>(Standard system devices)
<TR><TD><TD>Driver Description:<TD>USB Input Device
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>20-Jun-2006
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_04F3&amp;PID_20D0\5&amp;301CB6BA&amp;0&amp;4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port5] : USB Composite Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.01
<TR><TD><TD>USB Device Speed:<TD>USB 2.0 High-speed
<TR><TD><TD>Driver Description:<TD>USB Composite Device
<TR><TD><TD>Hardware ID:<TD>USB\VID_0BDA&amp;PID_568B
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>(Standard USB Host Controller)
<TR><TD><TD>Driver Description:<TD>USB Composite Device
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>20-Jun-2006
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_0BDA&amp;PID_568B\200901010001
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port6] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port7] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port8] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port9] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port10] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port11] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port12] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port13] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port14] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port15] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port16] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port17] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port18] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake/Kaby Lake-U/Y PCH - Thermal Subsystem [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y PCH - Thermal Subsystem [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y PCH - Thermal Subsystem [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Data Acquisition/Signal Processing Controller
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:20:2
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D31&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTC#
<TR><TD><TD>Memory Base Address 0<TD>DC734000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O Thermal subsystem - 9D31
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>31-Dec-1969
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D31&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;A2
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - LPSS: I2C Controller #0 [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - LPSS: I2C Controller #0 [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - LPSS: I2C Controller #0 [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Data Acquisition/Signal Processing Controller
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:21:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D60&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>IRQ16
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>FE03C000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel Corporation
<TR><TD><TD>Driver Description:<TD>Intel(R) Serial IO I2C Host Controller - 9D60
<TR><TD><TD>Driver Provider:<TD>Intel Corporation
<TR><TD><TD>Driver Version:<TD>30.100.1633.3
<TR><TD><TD>Driver Date:<TD>08-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D60&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;A8
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - LPSS: I2C Controller #1 [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - LPSS: I2C Controller #1 [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - LPSS: I2C Controller #1 [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Data Acquisition/Signal Processing Controller
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:21:1
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D61&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>IRQ17
<TR><TD><TD>Interrupt Pin:<TD>INTB#
<TR><TD><TD>Memory Base Address 0<TD>FE035000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel Corporation
<TR><TD><TD>Driver Description:<TD>Intel(R) Serial IO I2C Host Controller - 9D61
<TR><TD><TD>Driver Provider:<TD>Intel Corporation
<TR><TD><TD>Driver Version:<TD>30.100.1633.3
<TR><TD><TD>Driver Date:<TD>08-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D61&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;A9
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - CSME: HECI #1 [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - CSME: HECI #1 [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - CSME: HECI #1 [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Communication Device
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:22:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D3A&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>FE034000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel
<TR><TD><TD>Driver Description:<TD>Intel(R) Management Engine Interface 
<TR><TD><TD>Driver Provider:<TD>Intel
<TR><TD><TD>Driver Version:<TD>11.6.0.1026
<TR><TD><TD>Driver Date:<TD>31-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D3A&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;B0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - PCI Express Root Port #1 [A1/C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #1 [A1/C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #1 [A1/C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>PCI-to-PCI Bridge
<TR><TD><TD>Revision ID:<TD>F1 [A1/C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:28:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D10&amp;SUBSYS_00000000&amp;REV_F1
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>3.0
<TR><TD><TD>Maximum Link Width:<TD>2x
<TR><TD><TD>Current Link Width:<TD>Not negotiated
<TR><TD><TD>Maximum Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>2.5 GT/s
<TR><TD><TD>Device/Port Type:<TD>Root Port of PCI Express Root Complex
<TR><TD><TD>Slot Implemented:<TD>Yes
<TR><TD><TD>Hot-Plug:<TD>Capable
<TR><TD><TD>Hot-Plug Surprise:<TD>Capable
<TR><TD><TD>Slot Power Limit:<TD>25.000 W
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>None
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>Disabled
<TR><TD><TD>L0s Exit Latency:<TD>&gt;4 us
<TR><TD><TD>L1 Exit Latency:<TD>8 - 16 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O PCI Express Root Port #1 - 9D10
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D10&amp;SUBSYS_075B1028&amp;REV_F1\3&amp;11583659&amp;0&amp;E0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Express x2 Bus #1<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - PCI Express Root Port #5 [A1/C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #5 [A1/C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #5 [A1/C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>PCI-to-PCI Bridge
<TR><TD><TD>Revision ID:<TD>F1 [A1/C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:28:4
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D14&amp;SUBSYS_00000000&amp;REV_F1
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>3.0
<TR><TD><TD>Maximum Link Width:<TD>1x
<TR><TD><TD>Current Link Width:<TD>1x
<TR><TD><TD>Maximum Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>2.5 GT/s
<TR><TD><TD>Device/Port Type:<TD>Root Port of PCI Express Root Complex
<TR><TD><TD>Slot Implemented:<TD>Yes
<TR><TD><TD>Hot-Plug:<TD>Not Capable
<TR><TD><TD>Hot-Plug Surprise:<TD>Not Capable
<TR><TD><TD>Slot Power Limit:<TD>10.000 W
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>512 ns - 1 us
<TR><TD><TD>L1 Exit Latency:<TD>8 - 16 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O PCI Express Root Port #5 - 9D14
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D14&amp;SUBSYS_075B1028&amp;REV_F1\3&amp;11583659&amp;0&amp;E4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Express x1 Bus #58<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Broadcom BCM15700A2 802.11ac Wireless Network Adapter<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Broadcom BCM15700A2 802.11ac Wireless Network Adapter
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Broadcom BCM15700A2 802.11ac Wireless Network Adapter
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Network Adapter
<TR><TD><TD>Revision ID:<TD>1
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>58:0:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_14E4&amp;DEV_43BA&amp;SUBSYS_00241028&amp;REV_01
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>1.1
<TR><TD><TD>Maximum Link Width:<TD>1x
<TR><TD><TD>Current Link Width:<TD>1x
<TR><TD><TD>Maximum Link Speed:<TD>2.5 GT/s
<TR><TD><TD>Current Link Speed:<TD>2.5 GT/s
<TR><TD><TD>Device/Port Type:<TD>PCI Express Endpoint
<TR><TD><TD>Slot Implemented:<TD>No
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L0s and L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>1 - 2 us
<TR><TD><TD>L1 Exit Latency:<TD>16 - 32 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>DC4F8000
<TR><TD><TD>Memory Base Address 2<TD>DC000000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Broadcom
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 802.11ac
<TR><TD><TD>Driver Provider:<TD>Broadcom
<TR><TD><TD>Driver Version:<TD>1.566.0.0
<TR><TD><TD>Driver Date:<TD>03-Jan-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_14E4&amp;DEV_43BA&amp;SUBSYS_00241028&amp;REV_01\4&amp;28B30D5C&amp;0&amp;00E4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - PCI Express Root Port #6 [A1/C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #6 [A1/C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #6 [A1/C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>PCI-to-PCI Bridge
<TR><TD><TD>Revision ID:<TD>F1 [A1/C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:28:5
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D15&amp;SUBSYS_00000000&amp;REV_F1
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>3.0
<TR><TD><TD>Maximum Link Width:<TD>1x
<TR><TD><TD>Current Link Width:<TD>1x
<TR><TD><TD>Maximum Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>5.0 GT/s
<TR><TD><TD>Device/Port Type:<TD>Root Port of PCI Express Root Complex
<TR><TD><TD>Slot Implemented:<TD>Yes
<TR><TD><TD>Hot-Plug:<TD>Not Capable
<TR><TD><TD>Hot-Plug Surprise:<TD>Not Capable
<TR><TD><TD>Slot Power Limit:<TD>10.000 W
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>512 ns - 1 us
<TR><TD><TD>L1 Exit Latency:<TD>8 - 16 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTB#
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O PCI Express Root Port #6 - 9D15
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D15&amp;SUBSYS_075B1028&amp;REV_F1\3&amp;11583659&amp;0&amp;E5
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Express x1 Bus #59<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>RealTek Semiconductor PCI-E Card Reader<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>RealTek Semiconductor PCI-E Card Reader
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>RealTek Semiconductor PCI-E Card Reader
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown
<TR><TD><TD>Revision ID:<TD>1
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>59:0:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_10EC&amp;DEV_525A&amp;SUBSYS_075B1028&amp;REV_01
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>2.0
<TR><TD><TD>Maximum Link Width:<TD>1x
<TR><TD><TD>Current Link Width:<TD>1x
<TR><TD><TD>Maximum Link Speed:<TD>5.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>5.0 GT/s
<TR><TD><TD>Device/Port Type:<TD>PCI Express Endpoint
<TR><TD><TD>Slot Implemented:<TD>No
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L0s and L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>&gt;4 us
<TR><TD><TD>L1 Exit Latency:<TD>32 - 64 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 1<TD>DC6FF000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Realtek Semiconductor Corp.
<TR><TD><TD>Driver Description:<TD>Realtek PCIE CardReader
<TR><TD><TD>Driver Provider:<TD>Realtek Semiconductor Corp.
<TR><TD><TD>Driver Version:<TD>10.0.14393.21292
<TR><TD><TD>Driver Date:<TD>08-Nov-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_10EC&amp;DEV_525A&amp;SUBSYS_075B1028&amp;REV_01\4&amp;2878BC8&amp;0&amp;00E5
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake-U/Y PCH - PCI Express Root Port #9 [A1/C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #9 [A1/C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake-U/Y PCH - PCI Express Root Port #9 [A1/C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>PCI-to-PCI Bridge
<TR><TD><TD>Revision ID:<TD>F1 [A1/C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:29:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D18&amp;SUBSYS_00000000&amp;REV_F1
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>3.0
<TR><TD><TD>Maximum Link Width:<TD>4x
<TR><TD><TD>Current Link Width:<TD>4x
<TR><TD><TD>Maximum Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Device/Port Type:<TD>Root Port of PCI Express Root Complex
<TR><TD><TD>Slot Implemented:<TD>Yes
<TR><TD><TD>Hot-Plug:<TD>Not Capable
<TR><TD><TD>Hot-Plug Surprise:<TD>Not Capable
<TR><TD><TD>Slot Power Limit:<TD>25.000 W
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>512 ns - 1 us
<TR><TD><TD>L1 Exit Latency:<TD>8 - 16 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O PCI Express Root Port #9 - 9D18
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D18&amp;SUBSYS_075B1028&amp;REV_F1\3&amp;11583659&amp;0&amp;E8
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>PCI Express x4 Bus #60<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Toshiba AIS, Device ID: 0115<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Toshiba AIS, Device ID: 0115
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Toshiba AIS, Device ID: 0115
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>NVMe Controller
<TR><TD><TD>Revision ID:<TD>1
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>60:0:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_1179&amp;DEV_0115&amp;SUBSYS_00011179&amp;REV_01
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[PCI Express]</I>
<TR><TD><TD>Version:<TD>3.0
<TR><TD><TD>Maximum Link Width:<TD>4x
<TR><TD><TD>Current Link Width:<TD>4x
<TR><TD><TD>Maximum Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Current Link Speed:<TD>8.0 GT/s
<TR><TD><TD>Device/Port Type:<TD>PCI Express Endpoint
<TR><TD><TD>Slot Implemented:<TD>No
<TR><TD><TD>Emergency Power Reduction:<TD>Not Supported
<TR><TD><TD>Active State Power Management (ASPM) Support:<TD>L1
<TR><TD><TD>Active State Power Management (ASPM) Status:<TD>L1 Entry
<TR><TD><TD>L0s Exit Latency:<TD>&gt;4 us
<TR><TD><TD>L1 Exit Latency:<TD>2 - 4 us
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>DC500000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Standard NVM Express Controller
<TR><TD><TD>Driver Description:<TD>Standard NVM Express Controller
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>20-Jun-2006
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_1179&amp;DEV_0115&amp;SUBSYS_00011179&amp;REV_01\4&amp;31408D3D&amp;0&amp;00E8
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Kaby Lake-U Premium PCH - LPC/eSPI Controller [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Kaby Lake-U Premium PCH - LPC/eSPI Controller [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Kaby Lake-U Premium PCH - LPC/eSPI Controller [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>PCI-to-ISA Bridge
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:31:0
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D58&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>N/A
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 7th Generation Intel(R) Processor Family I/O LPC Controller (U Premium) - 9D58
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D58&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;F8
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake/Kaby Lake-U/Y/ PCH - Power Management Controller [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y/ PCH - Power Management Controller [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y/ PCH - Power Management Controller [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Unknown Memory
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:31:2
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D21&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>N/A
<TR><TD><TD>Memory Base Address 0<TD>DC72C000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O PMC - 9D21
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D21&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;FA
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Kaby Lake-U/Y PCH - High Definition Audio Controller<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Kaby Lake-U/Y PCH - High Definition Audio Controller
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Kaby Lake-U/Y PCH - High Definition Audio Controller
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>Mixed mode device
<TR><TD><TD>Revision ID:<TD>21
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:31:3
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>32
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D71&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>FE030000
<TR><TD><TD>Memory Base Address 4<TD>FE400000
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Enabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Not Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel(R) Corporation
<TR><TD><TD>Driver Description:<TD>Intel(R) Smart Sound Technology (Intel(R) SST) Audio Controller
<TR><TD><TD>Driver Provider:<TD>Intel(R) Corporation
<TR><TD><TD>Driver Version:<TD>9.21.0.1680
<TR><TD><TD>Driver Date:<TD>03-Nov-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D71&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;FB
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Skylake/Kaby Lake-U/Y PCH - SMBus Host Controller [C1]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Information]</I>
<TR><TD><TD CLASS=di>Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y PCH - SMBus Host Controller [C1]
<TR><TD><TD CLASS=di>Original Device Name:<TD CLASS=di>Intel Skylake/Kaby Lake-U/Y PCH - SMBus Host Controller [C1]
<TR><TD><TD CLASS=di>Device Class:<TD CLASS=di>SMBus (System Management Bus)
<TR><TD><TD>Revision ID:<TD>21 [C1]
<TR><TD><TD CLASS=dn>PCI Address (Bus:Device:Function) Number:<TD CLASS=dn>0:31:4
<TR><TD><TD CLASS=dn>PCI Latency Timer:<TD CLASS=dn>0
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D23&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[System Resources]</I>
<TR><TD><TD>Interrupt Line:<TD>N/A
<TR><TD><TD>Interrupt Pin:<TD>INTA#
<TR><TD><TD>Memory Base Address 0<TD>DC730000
<TR><TD><TD>I/O Base Address 4<TD>F040
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Features]</I>
<TR><TD><TD CLASS=dn>Bus Mastering:<TD CLASS=dn>Disabled
<TR><TD><TD CLASS=dn>Running At 66 MHz:<TD CLASS=dn>Not Capable
<TR><TD><TD CLASS=dn>Fast Back-to-Back Transactions:<TD CLASS=dn>Capable
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>INTEL
<TR><TD><TD>Driver Description:<TD>Mobile 6th/7th Generation Intel(R) Processor Family I/O SMBUS - 9D23
<TR><TD><TD>Driver Provider:<TD>INTEL
<TR><TD><TD>Driver Version:<TD>10.1.1.35
<TR><TD><TD>Driver Date:<TD>16-Aug-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D23&amp;SUBSYS_075B1028&amp;REV_21\3&amp;11583659&amp;0&amp;FC
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Video Adapter<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel HD Graphics 620<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Video chipset]</I>
<TR><TD><TD CLASS=di>Video Chipset:<TD CLASS=di>Intel HD Graphics 620
<TR><TD><TD CLASS=di>Video Chipset Codename:<TD CLASS=di>Kaby Lake-U GT2
<TR><TD><TD>Video Memory:<TD>1024 MBytes
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Video Card]</I>
<TR><TD><TD CLASS=di>Video Card:<TD CLASS=di>Intel Kaby Lake-U GT2 - Integrated Graphics Controller [H0] [DELL]
<TR><TD><TD>Video Bus:<TD>Integrated
<TR><TD><TD CLASS=dn>Video RAMDAC:<TD CLASS=dn>Internal
<TR><TD><TD CLASS=dn>Video BIOS Version:<TD CLASS=dn>Unknown
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Performance]</I>
<TR><TD><TD>Video Unit Clock:<TD>400.0 MHz
<TR><TD><TD>Memory Clock:<TD>931.0 MHz
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5916&amp;SUBSYS_075B1028&amp;REV_02
<TR><TD><TD CLASS=dn>PCI Location (Bus:Dev:Fnc):<TD CLASS=dn>0:02:0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Intel Corporation
<TR><TD><TD>Driver Description:<TD>Intel(R) HD Graphics 620
<TR><TD><TD>Driver Provider:<TD>Intel Corporation
<TR><TD><TD>Driver Version:<TD>21.20.16.4526
<TR><TD><TD>Driver Date:<TD>22-Sep-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_8086&amp;DEV_5916&amp;SUBSYS_075B1028&amp;REV_02\3&amp;11583659&amp;0&amp;10
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Monitor<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Sharp [Unknown Model: SHP144A]<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General information]</I>
<TR><TD><TD CLASS=di>Monitor Name:<TD CLASS=di>Sharp [Unknown Model: SHP144A]
<TR><TD><TD CLASS=di>Monitor Name (Manuf):<TD CLASS=di>LQ133Z1 [DELL P/N: RXN49]
<TR><TD><TD>Serial Number:<TD>Unknown
<TR><TD><TD>Date Of Manufacture:<TD>Week: 23, Year: 2015
<TR><TD><TD>Monitor Hardware ID:<TD>Monitor\SHP144A
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>Max. Vertical Size:<TD>17 cm
<TR><TD><TD>Max. Horizontal Size:<TD>29 cm
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Advanced parameters]</I>
<TR><TD><TD CLASS=dn>Input Signal:<TD CLASS=dn>Digital
<TR><TD><TD CLASS=dn>Color Bit Depth:<TD CLASS=dn>8 Bits per Primary Color
<TR><TD><TD CLASS=dn>Digital Video Interface Standard Supported:<TD CLASS=dn>DisplayPort
<TR><TD><TD CLASS=dn>Display Type:<TD CLASS=dn>RGB color
<TR><TD><TD CLASS=dn>Gamma Factor:<TD CLASS=dn>2.20
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[DPMS Modes]</I>
<TR><TD><TD CLASS=dn>Standby:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>Suspend:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>Active Off:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>Standard Colour Space:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Preferred Timing Mode:<TD CLASS=dn>Supported
<TR><TD><TD CLASS=dn>Default GTF Supported:<TD CLASS=dn>Not Supported
<TR><TD><TD CLASS=dn>DFP 1.x Compatible:<TD CLASS=dn>Yes
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Supported Video Modes]</I>
<TR><TD><TD CLASS=dn>3200 x 1800<TD CLASS=dn>294 x 165 mm, Pixel Clock 373.25 MHz
<TR><TD><TD CLASS=dn>3200 x 1800<TD CLASS=dn>294 x 165 mm, Pixel Clock 298.60 MHz
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Drives<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>(S)ATA/ATAPI Drives<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>THNSN5512GPUK NVMe TOSHIBA 512GB<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD CLASS=di>Drive Model:<TD CLASS=di>THNSN5512GPUK NVMe TOSHIBA 512GB
<TR><TD><TD>Drive Serial Number:<TD>*Removed*
<TR><TD><TD>Drive Firmware Revision:<TD>5KDA4101
<TR><TD><TD>NVMe Version Supported:<TD>v1.0/1.1
<TR><TD><TD>Drive Capacity:<TD>488,386 MBytes (512 GB)
<TR><TD><TD>Drive Capacity [MB]:<TD>488386
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Capabilities]</I>
<TR><TD><TD>Volatile Write Cache:<TD>Present
<TR><TD><TD>Compare Command:<TD>Not Supported
<TR><TD><TD>Write Uncorrectable Command:<TD>Supported
<TR><TD><TD>Dataset Management:<TD>Supported
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Self-Monitoring, Analysis and Reporting Technology (S.M.A.R.T.)]</I>
<TR><TD><TD>Available Space Below Threshold:<TD>OK
<TR><TD><TD>Temperature Exceeded Critical Threshold:<TD>OK
<TR><TD><TD>Device Reliablity Degraded:<TD>OK
<TR><TD><TD>Media In Read Only Mode:<TD>OK
<TR><TD><TD>Volatile Memory Backup Device Failed:<TD>OK
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>Drive Temperature:<TD>29 °C
<TR><TD><TD>Spare Capacity Available:<TD>100%
<TR><TD><TD>Device Health:<TD>100%
<TR><TD><TD>Power Cycles:<TD>99
<TR><TD><TD>Power On Hours:<TD>70 hours
<TR><TD><TD>Unsafe Shutdowns:<TD>68
<TR><TD><TD>Media Errors:<TD>0
<TR><TD><TD>Total Host Reads:<TD>346 GBytes
<TR><TD><TD>Total Host Writes:<TD>329 GBytes
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Audio<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Intel Kaby Lake-U/Y PCH - High Definition Audio Controller<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD><TD CLASS=di>Audio Adapter:<TD CLASS=di>Intel Kaby Lake-U/Y PCH - High Definition Audio Controller
<TR><TD><TD CLASS=dn>Audio Controller Hardware ID:<TD CLASS=dn>PCI\VEN_8086&amp;DEV_9D71&amp;SUBSYS_075B1028&amp;REV_21
<TR><TD>&nbsp;<TD><TD>
<TR><TD><TD>High Definition Audio Codec:<TD>RealTek
<TR><TD><TD CLASS=dn>Audio Codec Hardware ID:<TD CLASS=dn>HDAUDIO\FUNC_01&amp;VEN_10EC&amp;DEV_0256&amp;SUBSYS_00000000
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Network<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Broadcom BCM15700A2 802.11ac Wireless Network Adapter<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General information]</I>
<TR><TD><TD CLASS=di>Network Card:<TD CLASS=di>Broadcom BCM15700A2 802.11ac Wireless Network Adapter
<TR><TD><TD CLASS=di>Vendor Description:<TD CLASS=di>Microsoft
<TR><TD><TD>MAC Address:<TD>44-1C-XX-XX-XX-XX
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Capabilities]</I>
<TR><TD><TD>Maximum Link Speed:<TD>1751 Mbps
<TR><TD><TD CLASS=dn>Transmit Buffer Size:<TD CLASS=dn>9 Bytes
<TR><TD><TD CLASS=dn>Receive Buffer Size:<TD CLASS=dn>9 Bytes
<TR><TD><TD CLASS=dn>Hardware ID:<TD CLASS=dn>PCI\VEN_14E4&amp;DEV_43BA&amp;SUBSYS_00241028&amp;REV_01
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Broadcom
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 802.11ac
<TR><TD><TD>Driver Provider:<TD>Broadcom
<TR><TD><TD>Driver Version:<TD>1.566.0.0
<TR><TD><TD>Driver Date:<TD>03-Jan-2016
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>PCI\VEN_14E4&amp;DEV_43BA&amp;SUBSYS_00241028&amp;REV_01\4&amp;28B30D5C&amp;0&amp;00E4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Ports<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Serial Ports<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Parallel Ports<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>USB xHCI Compliant Host Controller<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Root Hub<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port1] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port2] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port3] : Dell Wireless 1830 Bluetooth 4.1 LE<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.00
<TR><TD><TD>USB Device Speed:<TD>USB 1.1 Full-speed
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 Bluetooth 4.1 LE
<TR><TD><TD>Hardware ID:<TD>USB\VID_0A5C&amp;PID_6410
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>Broadcom
<TR><TD><TD>Driver Description:<TD>Dell Wireless 1830 Bluetooth 4.1 LE
<TR><TD><TD>Driver Provider:<TD>Broadcom Corporation
<TR><TD><TD>Driver Version:<TD>12.0.1.750
<TR><TD><TD>Driver Date:<TD>22-Sep-2015
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_0A5C&amp;PID_6410\441CA8E26EA0
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port4] : USB Input Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.00
<TR><TD><TD>USB Device Speed:<TD>USB 1.1 Full-speed
<TR><TD><TD>Driver Description:<TD>USB Input Device
<TR><TD><TD>Hardware ID:<TD>USB\VID_04F3&amp;PID_20D0
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>(Standard system devices)
<TR><TD><TD>Driver Description:<TD>USB Input Device
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>20-Jun-2006
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_04F3&amp;PID_20D0\5&amp;301CB6BA&amp;0&amp;4
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port5] : USB Composite Device<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Device Information]</I>
<TR><TD><TD>Device Manufacturer:<TD>-
<TR><TD><TD>Product Name:<TD>-
<TR><TD><TD>Serial Number:<TD>-
<TR><TD><TD>USB Version Supported:<TD>2.01
<TR><TD><TD>USB Device Speed:<TD>USB 2.0 High-speed
<TR><TD><TD>Driver Description:<TD>USB Composite Device
<TR><TD><TD>Hardware ID:<TD>USB\VID_0BDA&amp;PID_568B
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Driver Information]</I>
<TR><TD><TD>Driver Manufacturer:<TD>(Standard USB Host Controller)
<TR><TD><TD>Driver Description:<TD>USB Composite Device
<TR><TD><TD>Driver Provider:<TD>Microsoft
<TR><TD><TD>Driver Version:<TD>10.0.14393.0
<TR><TD><TD>Driver Date:<TD>20-Jun-2006
<TR><TD><TD CLASS=dn>DeviceInstanceId<TD CLASS=dn>USB\VID_0BDA&amp;PID_568B\200901010001
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port6] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port7] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port8] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port9] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port10] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port11] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port12] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port13] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port14] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port15] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port16] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port17] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>[Port18] : No Device Connected<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Smart Battery<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
</TABLE><BR><BR>
<TABLE WIDTH="100%"><TD CLASS=dt>Battery #0<TR><TD></TABLE>
<HR><TABLE WIDTH="100%">
<TR><TD WIDTH="16"><TD WIDTH="40%">&nbsp;<TD>
<TR><TD CLASS=ds COLSPAN=3><I>[General Properties]</I>
<TR><TD><TD>Device Name:<TD>DELL TP1GT61
<TR><TD><TD>Manufacturer Name:<TD>SMP
<TR><TD><TD>Serial Number:<TD>3226
<TR><TD><TD>Unique ID:<TD>3226SMPDELL TP1GT61
<TR><TD><TD>Chemistry:<TD>
<TR><TD><TD>Designed Capacity:<TD>59994 mWh
<TR><TD><TD>Full Charged Capacity:<TD>59994 mWh
<TR><TD><TD>Wear Level:<TD>0.0 %
<TR><TD>&nbsp;<TD><TD>
<TR><TD CLASS=ds COLSPAN=3><I>[Current Power Status]</I>
<TR><TD><TD>Power Status:<TD>Discharging 
<TR><TD><TD>Current Capacity:<TD>59994 mWh (100.0 %)
<TR><TD><TD>Current Voltage:<TD>8.554 V
<TR><TD><TD>Discharge Rate:<TD>-13878 mW
</TABLE><BR><BR>
</BODY>
</HTML>
