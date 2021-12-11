Currently I use a stock Anycubic Vyper with a Mosaic Manufacturing Palette 2s connected to it.

I setup a DIY Octoprint server to control the the Vyper and Palette2s.

I used a [Beelink T4 Pro](https://www.amazon.com/Beelink-Windows-Celeron-Computer-Supports/dp/B09373HTN7/ref=sr_1_3?keywords=beelink%20t4%20pro&qid=1638812712&s=electronics&sr=1-3) mini PC. Some might think it's expensive, but when you consider the cost of the PI + Case + Power Supply + Cable, you're looking anywhere from $100-150 here in the states. An extra $30-40 bucks and have a really nice little machine for this purpose. 

As an added bonus, this doesn't have the undervoltage issues I couldn't get around with multiple tries of power supplies, cables and 2 different pi3s I had  laying around prior to switching to the beelink. 

Overall, it was a fairly straightforward process to get Octoprint up and running on Debian. The biggest challenge was piecing together information from other forums and posts scattered about the net. Hopefully this writeup will help others looking to deploy octoprint on a proper PC instead of a Raspberry Pi.

1. Install debian onto the PC using any of the USB methods out there. 
I typically download a copy of a debian non-free image, then use BalenaEtcher to create a bootable USB from the image. 
Stick the USB in, power on, and use the appropriate function key to enter the boot menu. Select the USB you entered to boot from. Proceed with the debian install. I typically make sure to enable the ssh server at install so I can run the machine headless after this process and control it from my laptop over ssh. 


2. 

More References:
- [Reference 1][ref-1]

[ref-1]: https://community.octoprint.org/t/octoprint-on-debian-10-5-up-and-running-fine/23826
