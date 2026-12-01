---
title: 2026 Q4 PhillyMesh Update
author: Emily Boda
type: post
date: 2026-12-01T00:00:01+00:00
url: /2026/12/01/phillymesh-update/
categories:
  - Philly Mesh
tags:
  - meshtastic
  - meshcore
#cspell:ignore 
---

# 2026 Q3 PhillyMesh Update

We're trying out a new thing! For those who want to be part of the community but can't keep up with a Discord server, this project is for you.

Every quarter (ish) one of us will attempt to do a round-up of everything that's happened in the last few months. This will include industry updates, but also projects and upcoming events that are local to Philadelphia. We'll post this on our site, but also send it out as an email so you can keep caught up.

Would you like to subscribe to emails? 

< figure out how to collect emails >

## Industry Updates

New hardware?

### Meshcore firmware update

Meshcore has come out with v1.18.0 this quarter. Nothing too notable, but there are bug fixes, new devices supported, and a handful of new features. Check out all the details [here](https://blog.meshcore.io/2026/10/15/release-1-18-0). 

### Meshtastic new firmware update moves to LongTurbo (officially)

Meshtastic's long-awaited v2.8 came out this quarter. New features include signed packets, an increased node database for large meshes, new radio features, and new hardware features. For more info on all the new features, read [this great write-up from the Meshtastic team about v2.8.](https://meshtastic.org/blog/lets-talk-about-2-8/)

Most notably, v2.8 makes new US nodes now default to the LongTurbo preset, which is incompatible with the old US default, LongFast. This means that new folks who flash their nodes will not be able to communicate with nodes and networks that are on the old default. More information about why and what this means is below.

### New Hardware

## Local Updates

PhillyMesh started supporting Meshcore! Why? Well, a few things converged in the summer of 2026 to make this happen.

Some of the folks in our community who study the airwaves with science started noticing, and then were able to prove in quantifiable ways that the Meshtastic LongFast network was starting to underperform. This was due to a multitude of factors, some of which were nodes with less-than-ideal telemetry configurations, nodes that weren't updated to new firmwares, and some inherent limitations of the Meshtastic project that meant that networks as large as ours just don't fare as well. 

We also heard rumors that Meshtastic would be changing the default preset from LongFast to LongTurbo (we didn't know why at the time), some of the Operations Divison folks thought this would be the ideal time to test out different Meshtastic presets to see what peforms the best in our fair city of Philadelphia. That way, if people were moving anyway, we could recommend what actually works well here, and not just what the project recommends as the default. Many other areas of the country (the Bay Area, NYC, Las Vegas, etc) have had their own preset recommendations that were different that default, so it didn't seem that outlandish that we might recommend something similar. [Read more about the results of our summer of tesing here.](https://phillymesh.net/2026/08/12/freq-testing-report/)

After all this testing, the results were still lackluster and disappointing. These results, combined with the revelation that LongTurbo is the only FCC-compliant Meshtastic frequency in the US (and thus, our only option to officially recommend) pushed our science-y folks to start testing out Meshcore at FCC-compliant settings. 

There are some inherent advantages to the Meshcore project that allowed it to perform better at a sub-optimal frequency bandwidth. These technology advantages are outlined in our [FCC Regulations and MeshCore 500 Announcement](https://phillymesh.net/2026/09/02/fcc-regulations/). It should be noticed that we are hearing rumors that the Meshtastic project will be attempting to incorporate some of those technology advantages into their own project in the (future) Meshtastic v3.0 firmware. A byproduct of that will be that v3.0 will likely be incompatible with old firmware versions. We expect there will still be several more versions of Meshtastic v2.X that come out before this major breaking release.

If this is your first time hearing about all this, please revisit [the PhillyMesh homepage](https://phillymesh.net/) where you will find out recommended (FCC-compliant) settings for both Meshtastic and Meshcore. For the most part, all Meshtastic hardware can also be flashed with Meshcore and it's not more difficult to change than updating your firmware. You can always switch between the two projects and many of us frequently do!

### Recent Fascination: Meshmapper

For some folks, moving to Meshcore meant being able to play with many new projects that are Meshcore-only, including [Meshmapper](https://meshmapper.net/)!

Have you ever been struck by the desire to plot actual mesh network coverage on a map around you? Well, Meshmapper makes that possible! The Meshmapper project built an app that allows you to take any companion radio and send pings to repeaters around you and plot them on a map. This means you can get a decent-ish idea of whether there is Meshcore coverage in your local area. There are leaderboards that encourage people to wardrive (or walk-walk, or walk-bike) often enough that the map can be continually updated. 

Boda worked with the Meshmapper admins to create a super-region for the entire MidAtlantic area. Check out the mapped coverage [on the MeshMapper website](https://midatl.meshmapper.net/?preset=all&m=std&l=rep.rcov.nz&cm=eff&lat=39.95641&lon=-75.15869&zoom=11.86). Contributing is a simple as downloading the MeshMapper app, connecting your companion node, and clicking "go" to send pings.

Check out more discussion of this project in the [#Meshmapper](https://discord.com/channels/1350649001313173526/1549138305936007308) channel on the PhillyMesh Discord.

### New Project: MCOimg Images

Have you been seeing a lot of cool images on Meshcore lately? The [MCO image format](https://meshmonitor.org/features/mco-images.html) is an image format that uses very little data, allowing it to be sent over low-bandwidth messaging platforms like Meshcore and Meshtastic.

Folks in Philly have been getting super into sending images of different birds in the `#gobird` channel (not to be confused with the `#gobirds` channel). If your Meshcore client doesn't support MCO images, feel free to check out our [#mcoimg Discord channel](https://discord.com/channels/1350649001313173526/1574199404955566100) which mirrors MCO images seen on our local mesh.

{{< figure src="/images/uploads/2026-12-01-quarterly-mesh-update/mcoimg.png" alt="Mcoming" >}}

### Recap: JawnCon 0x03

The fourth year of [JawnCon](https://jawncon.org/) was a resounding success! PhillyMesh once again tabled in the Chill Out Space and talked to so, so many people. We finally met some of you folks in real life and thoroughly enjoyed nerding out about mesh radios. < insert org here > also ran free ham radio testing and many folks got their first or upgraded licenses! PhillyMesh-celeb Mike Dank also ran his [PhilTel](https://philtel.org/) exhibit and gave a telecommunications talk with Naveen Albert. If you haven't made the trip up to Arcadia University for JawnCon yet, I highly recommend it! Mark your calendar for October 2027.

### Recap: Holiday party

### Recap: Kyle and Alpaca Outreach Talks

### Alternate Meshcore Firmware Spotlight

Unlike Meshtastic, Meshcore is very commonly forked. Some of these forks are by folks who want to make their own proprietary mesh network using Meshcore's underlying technology and sell it to you (it is the opinion of the PhillyMesh Ops Div that these folks are at best a little shady, and at worst taking advantage of open source work to make an inferior project. We suppot making the mesh as free and accessible to everyone as possible, and generally do not support any project that attempts to make money besides just covering costs to make the project possible). 

However, some of these forks take the best of Meshcore, improve small parts of it, and keep it compatible with the rest of the Meshcore project. One that has been popping up more and more is called Keymind.

Keymind has several added features, better battery life, saves power by allowing you to fully turn off GPS (which makes it a great option for solar nodes), and it automatically retries sending packets if it doesn't hear an ack. [Check out CascadiaMesh's flasher here.](https://cascadiamesh.org/mediamesh-flasher/)
