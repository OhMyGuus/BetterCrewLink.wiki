### Windows [![Windows](https://i.imgur.com/CX1j48h.png)](https://youtu.be/dQw4w9WgXcQ "Do not click here")

[Click here](https://github.com/OhMyGuus/BetterCrewLink/releases/latest) or click in the image below and go to the Downloads section and click on "Download from GitHub", "Download from Mirror", "Download from CurseForge", "Download from itch.io" or "Download from GameBanana" (you can download either one, they will download the same program), open the program, join or create a room on Among Us and that's it.

[![GitHub Latest Release][latest_release-shield]][latest_release-url]

[![Setup Video](https://img.youtube.com/vi/_8F4f5iQEIc/0.jpg)](https://www.youtube.com/watch?v=_8F4f5iQEIc "BetterCrewLink Setup Instructions")

Or you can just use the web version: <a href="https://web.bettercrewl.ink">`https://web.bettercrewl.ink`</a> (remember that you will need someone in the room to have the BetterCrewLink application installed on the PC, it must be on the PC with the "Mobile Host" option enabled (the web version only works with the official BetterCrewLink Voice Server: <a href="https://bettercrewl.ink">`https://bettercrewl.ink`</a> and the others that use the project [OhMyGuus/BetterCrewLink-server](https://github.com/OhMyGuus/BetterCrewLink-server)), if you put any voice server other than these two the web version will not work.

In my opinion I recommend you use the web version if your PC is a very bad PC, because from what I had in my experience with BetterCrewLink people who download BetterCrewLink and use it with a very weak PC (practically on a very weak laptop) no had a good experience, he suffered from robotic voices constantly, so in my opinion if you have a very weak PC, ask your friend who has a medium or good PC to download and use BetterCrewLink, activate the "Mobile Host" option that is in the settings and follow the [Web](#Web) guide.

### Linux [![Linux](https://i.imgur.com/xFFj5PT.png)](https://youtu.be/dQw4w9WgXcQ "Do not click here")

To install & run it on Linux run the following commands:

```
wget "https://mirror.bettercrewl.ink/pc/latest/BetterCrewlink-Linux.AppImage"
chmod +x BetterCrewlink-Linux.AppImage
echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope
./BetterCrewlink-Linux.AppImage
```

or (better option to avoid the global value for ptrace_scope)

```
wget "https://mirror.bettercrewl.ink/pc/latest/BetterCrewlink-Linux.AppImage"
chmod +x BetterCrewlink-Linux.AppImage
sudo apt-get install libcap2-bin 
sudo setcap cap_sys_ptrace=eip /usr/bin/wineserver
./BetterCrewlink-Linux.AppImage
```

The Linux version is thanks to the following contributors:

- [TheGreatMcPain](https://github.com/TheGreatMcPain) -> CrewLink fork, Keyboard watcher fork, memoryjs fork
- [zbanks](https://github.com/zbanks) -> Memoryjs fork
- [Donokami](https://github.com/Donokami) -> Testing and helping  

### Android/Chrome OS/Bluestacks

You will need a person using BetterCrewLink on the PC and with the "Mobile Host" option enabled (to activate and just go in the settings and go down until you find the Mobile Host option) and the person on the cell phone will need to have the application from the [Play Store](https://play.google.com/store/apps/details?id=io.bettercrewlink.app) and when you open the application, allow the permissions it will ask for, put the same name and code that is in Among Us, click on "Connect", enter the room and that's it (remember that the mobile app only supports `https://` servers that don't have `https://` won't work for the mobile version).

[![BetterCrewLink Play Store](https://lh3.googleusercontent.com/cjsqrWQKJQp9RFO7-hJ9AfpKzbUb_Y84vXfjlP0iRHBvladwAfXih984olktDhPnFqyZ0nu9A5jvFwOEQPXzv7hr3ce3QVsLN8kQ2Ao=s0)](https://play.google.com/store/apps/details?id=io.bettercrewlink.app "BetterCrewLink on Play Store")

[![Play Store Latest Version][playstore_latest_version-shield]][playstore_latest_version-url]

### iOS & macOS [![iOS & macOS](https://i.imgur.com/d4X3mKz.png)](https://youtu.be/dQw4w9WgXcQ "Do not click here")

For now there is no support for iOS/macOS, but you can bring support for iOS/macOS by donating, the project needs $100 to pay for Apple license to put the app on the App Store, so if you have money and feel like helping [donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=KS43BDTGN76JQ) or [donate via Ko-fi](https://ko-fi.com/ohmyguus). (The goal has been reached we are working now to get it all working and to get it to the appstore. Thanks for all the support!)

[![Support BetterCrewLink][paypal-shield]][paypal-url] [![Support BetterCrewLink][kofi-shield]][kofi-url]

However you can use the [web version](#web) temporarily.

### Web

For iOS/Chromebook/macOS or people with lower end PC's there is also a web version: <a href="https://web.bettercrewl.ink">`https://web.bettercrewl.ink`</a> 
To get it to work put the same name and code that is in Among Us, click on "Connect", enter the room and that's it (the web version only works with the official BetterCrewLink server: <a href="https://bettercrewl.ink">`https://bettercrewl.ink`</a> and the others that use the project [OhMyGuus/BetterCrewLink-server](https://github.com/OhMyGuus/BetterCrewLink-server)) and have `https://` setup.

[latest_release-shield]: https://img.shields.io/github/v/release/OhMyGuus/BetterCrewLink?logo=GitHub&color=success&label=Latest%20Release
[latest_release-url]: https://github.com/OhMyGuus/BetterCrewLink/releases/latest/
[playstore_latest_version-shield]: https://img.shields.io/endpoint?color=success&logo=google-play&logoColor=success&url=https%3A%2F%2Fplayshields.herokuapp.com%2Fplay%3Fi%3Dio.bettercrewlink.app%26l%3DLatest%2520Version%26m%3Dv%24version
[playstore_latest_version-url]: https://play.google.com/store/apps/details?id=io.bettercrewlink.app
[paypal-shield]: https://img.shields.io/badge/Support-BetterCrewLink-purple?logo=PayPal
[paypal-url]: https://www.paypal.com/donate?hosted_button_id=KS43BDTGN76JQ
[kofi-shield]: https://img.shields.io/badge/Support-BetterCrewLink-purple?logo=Ko-fi&logoColor=white
[kofi-url]: https://ko-fi.com/ohmyguus