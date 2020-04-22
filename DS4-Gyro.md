If you want to use the DS4 gyro (for PS Now or PS Remote) with Pro/Joycons, then you've come to the right place.

Let's hope you're a developer too...

1. Build this repo, but first, you need to build [ViGEm.NET](https://github.com/Davidobot/ViGEm.NET) because I use a special version for gyro. Compile it and install the compiled package through NuGET as a local source.
1. Compile [ViGEmBus](https://github.com/Davidobot/ViGEmBus) (this version has an easier to work with .inf) but make sure to symlink/copy [ViGEmClient](https://github.com/Davidobot/ViGEmClient) into a folder called `client` as they share some headers.
1. Before trying to install the driver, set your Windows to test mode with `bcdedit /set testsigning on` (since we're not properly signing the driver)
1. Properly [sign the driver](https://docs.microsoft.com/en-us/windows-hardware/drivers/develop/signing-a-driver-during-development-and-testing) and install it `.\devcon.exe install "C:\Users\<user>\source\repos\ViGEmBus\bin\x64\ViGEmBus\ViGEmBus.inf" Root\ViGEmBus` (example)
1. Run BetterJoy and enjoy your gyro :)