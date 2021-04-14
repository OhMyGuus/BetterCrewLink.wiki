## I'm using/not using a mod, some bugs start to happen, like, when I enter a room it's in MENU, the room code appears but no one appears, in the overlay everyone turns red with very strange characters in your names

Usually this happens a lot with people who use mod because the mods edit some of the RAM memory and BetterCrewLink can't detect it properly, but to a solution for that, just open Among Us and wait to load, after loading open the BetterCrewLink and wait for it to load, after loading join in or create a lobby on Online and see if it's working.

## How to resolve this error:
```
ERROR
Couldn't connect to Among Us.
Please re-open CrewLink as Administrator.
Need help? Get support
```

Right click on the BetterCrewLink icon and then wait a while and a screen will appear with two options "Yes" and "No" you click Yes and that's it, now BetterCrewLink will work normally (whenever you open BetterCrewLink, you will have to do this step, otherwise it will be giving the error again)

or

to facilitate this, right-click on BetterCrewLink, click on "Properties", click on "Compatibility", then on "Run this program as administrator" or something like that, check the option and then just click on "Apply" and "Ok" and ready, whenever you open BetterCrewLink it will ask for administrator permission (much easier than every time having to press the right button and then "Run as Administrator") then just click "Yes" every time you open BetterCrewLink, but if the problem continues, try to follow these steps: 

```
A) If you get the administrator message without the game running -> The game hasn't closed correctly go to your desktop do ALT+F4 and click shutdown and restart your PC that way.

B) You get the administrator message after you launched the game -> You started Steam by accident as admin close Steam fully using task manager and start it again and make sure you don't start it as admin.
```

Watch this video for a better understanding, (but instead of doing it on CrewLink, you’ll do it on BetterCrewLink): https://youtu.be/CoUtc5WyALE

## How to resolve this error:
```
ERROR
Couldn't connect to your microphone:
NotReadableError: Could not start audio source
Need help? Get support
```

<details>
<summary> Screenshot of example </summary>

![BetterCrewLink - NotReadableError](https://i.imgur.com/1PfjnxY.png)

</details>

Right click on BetterCrewLink, then click on Properties, Compatibility, check the option "Run this program in compatibility mode" and then select Windows 8, press "Apply" below and then "Ok" or see a tutorial more explained how to do this on how to solve this by <a href="https://www.c-sharpcorner.com/UploadFile/7e39ca/run-programs-in-windows-8-compatibility-mode/"> clicking here</a>, if this tutorial does not work, try to disable your antivirus (mainly <a href="https://support.zoom.us/hc/en-us/articles/115004144906-Allow-Camera-and-Microphone-Access-in-Kaspersky">Kaspersky</a> as it blocks the microphone permission for some applications, so BetterCrewLink cannot detect your microphone)

<details>
<summary> How to fix this? </summary>

![BetterCrewLink - Fix](https://media.discordapp.net/attachments/831957258064625713/831957945503318036/unknown.png?width=367&height=257)
![BetterCrewLink - Fix](https://media.discordapp.net/attachments/831957258064625713/831958042325155870/unknown.png?width=249&height=369)

</details>

## I can't I hear anyone or some people
Check if everyone is using the <a href="https://bettercrewl.ink">`https://bettercrewl.ink`</a> Voice Server, try pressing Ctrl + R or click on the button next to the settings, make sure that the selected Audio Input is the same as the one you use in the BetterCrewLink settings in the "Audio" category, but if none of these things work, try to activate NAT Fix in the settings that is in the "Advanced" category or open your NAT in your config router (remember that automatically when you activate the NAT Fix option, if you do not live in Europe you will have a 3 second delay, this applies both to the PC application and to the mobile application) like this:

<details>
<summary> Screenshot of example </summary>

![BetterCrewLink](https://i.imgur.com/7s1fBHz.png)

</details>

## I can't everyone hear me or can't hear one person or more
Check if everyone is using the <a href="https://bettercrewl.ink">`https://bettercrewl.ink`</a> Voice Server, try pressing Ctrl + R or click on the button next to the settings, try to enable NAT Fix (remember that automatically when you activate the NAT Fix option, if you do not live in Europe you will have a 3 second delay, this applies both to the PC application and to the mobile application), make sure that the selected Microphone is the same as the one you use in the BetterCrewLink settings in the "Audio" category, but if none of these things work, verify if "Microphone Sensibility" if it is activated and is at minimum or almost at minimum, if so, increase the "Microphone sensitivity" or uncheck it and it will probably work again:

<details>
<summary> Screenshot of example - NAT Fix </summary>

![BetterCrewLink](https://i.imgur.com/7s1fBHz.png)

</details>

<details>
<summary> Screenshot of example - Microphone Sensivility </summary>

![BetterCrewLink - Microphone Sensitivity](https://i.imgur.com/n3keeUx.png)

</details>

## Robotic voices still going on BetterCrewLink 
Most of the time BetterCrewLink solves the problem of robotic voices that happen with the normal CrewLink, if not, disable some settings in the BETA/DEBUG category (mainly the VAD option, it consumes a lot of CPU in BetterCrewLink), if that also doesn't work, close some programs on your PC that consume a lot of CPU, but if that doesn't work either, go to a PC parts store and buy a better CPU or use a version web (requires a PC player using the BetterCrewLink app) for more information on this [click here](#installation) and look at the category "PC":

</details>

<details>
<summary> Screenshot of example</summary>

![BetterCrewLink - BETA/DEBUG](https://i.imgur.com/mWnEews.png)

</details>

## When I open BetterCrewLink, it doesn't open anything, just the icon and everything is invisible or black
Probably when CrewLink opened you denied the firewall's permission and as a result of this bug, just follow this tutorial [clicking here](https://pureinfotech.com/allow-apps-firewall-windows-10/) and make sure it looks like this:
![BetterCrewLink - Firewall](https://cdn.discordapp.com/attachments/791518772770897980/824765495730765874/unknown.png)

## There is a delay in the BetterCrewLink voices

Usually this is a very common problem with people who have a not so good internet or a not so good PC, so check if your internet connection is good by [clicking here](https://www.speedtest.net/) and checking if your PC has mainly a good CPU, in case the problem still continue check if everyone is using "Voice Server" of <a href="https://bettercrewl.ink">`https://bettercrewl.ink`</a> and if someone in the room has NAT Fix enabled, if enabled, ask him to disable it because NAT Fix adds a little delay to the voice, but also a warning, who there are NAT problems you cannot disable this because otherwise you will have problems not listening to certain people or speaking so you will have to continue with this delay

## My overlay is super buggy and a screen appears above the screen of Among Us
The overlays in Windows 7 are kind of buggy and they won't work, but to solve this just disable the "Enable Overlay" option in the BetterCrewLink settings and that should fix it (yes, if you like the overlay that is very difficult for someone really like that level, the BetterCrewLink developers already know about this bug and are trying to fix it so don't report this bug on Discord or GitHub):

<details>
<summary> Screenshot of example</summary>

![BetterCrewLink - Overlay](https://i.imgur.com/aW2EPbs.png)

</details>

## My problem is not here, what do I do?

Talk to us on our [Discord](https://discord.gg/qDqTzvj4SH), or [GitHub](https://github.com/OhMyGuus/BetterCrewLink/issues) or message me on Discord ([ThaGuus#2140](https://discordapp.com/users/508426414387757057)) and speak your problem over there and we will help you as soon as possible.

<div>
  <a target="_blank" href="https://discord.gg/qDqTzvj4SH" title="Join our Discord!">
    <img height="75px" draggable="false" src="https://discordapp.com/api/guilds/791516611143270410/widget.png?style=banner2" alt="Join our Discord!">
  </a>
</div>

## I want to add a common issue that is happening to several people

If you want me to add a common issue that is happening to some people, talk to me at DM me on Discord (Matador#2690) or ping me on [BetterCrewLink Discord server](https://discord.gg/qDqTzvj4SH) and I’ll see, if it’s really good and it’s happening with a lot of people I’ll add it here.

<div>
  <a target="_blank" href="https://discord.gg/qDqTzvj4SH" title="Join our Discord!">
    <img height="75px" draggable="false" src="https://discordapp.com/api/guilds/791516611143270410/widget.png?style=banner2" alt="Join our Discord!">
  </a>
</div>

## Do you have a BetterCrewLink Discord so I can ask for help with something?
Sure! and he and the [Official Discord of BetterCrewLink](https://discord.gg/qDqTzvj4SH), if you want to enter click on the image below:

<div>
  <a target="_blank" href="https://discord.gg/qDqTzvj4SH" title="Join our Discord!">
    <img height="75px" draggable="false" src="https://discordapp.com/api/guilds/791516611143270410/widget.png?style=banner2" alt="Join our Discord!">
  </a>
</div>