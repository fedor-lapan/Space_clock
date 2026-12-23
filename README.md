
# Space Clock 🕐 🌈

Space clock  is a device for colourful time displaying device that shows time and weather at the same time.
It has been developed over a year and is a modification of a binary clock.<br>
This project doesn't require any coding skills just a proper code editor.

## Highlights ⭐
* Time displaying method
* Offline State during 24 hour period
* Updating weather information from local API
* Customisable UI and Settings
* User friendly interface


## Overview ℹ️
The general code setup is split into 2 main sections, **Time** and **Weather**.<br> Those 2 work separately from each other in split classes and interact only in the main loop.<br>
They both use similar API's and use the same requests library.

Time Class ⏲️
- The time class requires one internet connection every 12 hours since the start.
- It updates the build in RTC module build in the esp32 C3
- The Time is being displayed in randomised pixels, so the count of pixels in each area equals the time
- You can detect different groups by their different colours and positioning
- The random pixels are refreshed every 30 seconds


Weather Class ☁️
- The weather preview includes the weather for 2 following days
- It contains 3 sections
- 🔵 Rain
- 🟡 Sun
- 🔴 Temperature
- Each value is displayed in a scale from the lowest_value to highest_value
- It is then showed in a percentage from 0 to 255
- also in temperature the colour can be changed depending on negative temperature and positive


# Usage Instructions ⬇️
- 1. Download the code and choose the device type you want the space clock to run on
  2. Go to the link listed bellow and customise your URL for your time zone
  3. Open config.json and replace the default URL with your own created before.
  4. Enter your WiFi ssid and password.
  5. Upload the main file and your config.json and renae it to main.py
  6. Enjoy your space clock


# Author 🖋️
This project was inspired by [Maigic Muesly](https://woof.tech/@dr-muesli.bsky.social@bsky.brid.gy) at Easter egg 2025
I spend about a year developing the code for this and trying new Features out.<br>
I hope you will enjoy the project on your own.

Post Scrip tum
> I wrote the code when I was 13, and didn't know much about coding.
> I tried making a cool project which turned out well.
> I didn't know a lot about git branching and other git commands. Now I know how i can properly work with git
> By the way this README was made after I learned how to write a good readme
> Shout out to  [this guy](https://github.com/banesullivan/README/blob/main/README.md) for his amazing work
>
> I'd like to return to the code and rewrite it properly later, but for  now I concentrate on other things
  
