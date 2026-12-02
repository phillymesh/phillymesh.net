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
#cspell:ignore LongTurbo LongFast MeshMapper MCOimg gobird gobirds Keymind AlpacaWhacka GCARC Montco ARES Wisper Callowhill PhilTel Naveen Arcadia Frankford CascadiaMesh wardrive cyberdecks Gurt MeshSeq mxdash PAARC Pottstown Mcoming
---

We're trying a new thing! For those who want to be part of the community but can't keep up with a Discord server, this is for you.

Every quarter (ish) one of us will attempt to do a round-up of everything that's happened in the last few months. This will include industry updates, but also projects and upcoming events that are local to Philadelphia. We'll post this on our site and also send it out as an email so you can get a ping in your inbox when there's a new installment.

{{< newsletter-button />}}

# New Firmware Update Moves Meshtastic to LongTurbo (Finally)

Meshtastic's long-awaited v2.8 came out this quarter. There are new features that you can read about in [this great write-up from the Meshtastic team about v2.8.](https://meshtastic.org/blog/lets-talk-about-2-8/)

Most notably, v2.8 makes new US nodes default to the LongTurbo preset, which is incompatible with the old US default, LongFast. This means that by default, new folks who flash their nodes will not be able to communicate with nodes and networks that are on the old default. More information about why is below.

# Local News: MeshCore on 500 kHz

PhillyMesh started supporting MeshCore! Why? Well, a few things converged in the summer of 2026 to make this happen.

- We conducted our [Summer of Testing different presets](https://phillymesh.net/2026/08/12/freq-testing-report/)
- We were still very disappointed in the results
- We found out that [the only Meshtastic preset that is FCC-compliant is LongTurbo](https://phillymesh.net/2026/09/02/fcc-regulations/), and we knew from the first bullet point that LongTurbo doesn't work well in Philly
- We tested MeshCore and discovered that the minor improvements that the project has made go a long way to make a 500 kHz bandwidth mesh network viable

It should be noted that when Meshtastic v3.0 comes out, we expect them to incorporate some of the improvements from MeshCore, and that will make Meshtastic LongTurbo more viable in our area. As much as possible, the PhillyMesh infrastructure nodes have dual radios that support both Meshtastic LongTurbo and MeshCore on 500 kHz, but for individuals that have to choose one or the other, MeshCore is currently the favorite.

If this is your first time hearing about all this, please revisit [the PhillyMesh homepage](https://phillymesh.net/) where you will find our recommended (FCC-compliant) settings for both Meshtastic and MeshCore. For the most part, all Meshtastic hardware can be flashed with MeshCore and it's no more difficult to change than updating your firmware. You can always switch between the two projects and many of us frequently do!

# Recent Fascination: MeshMapper

For some folks, moving to MeshCore means being able to play with many new projects that are MeshCore-only, including [MeshMapper](https://meshmapper.net/)!

{{< figure src="/images/uploads/2026-12-01-quarterly-mesh-update/meshmapper.png" alt="MeshMapper" >}}

Have you ever been struck by the desire to plot actual mesh network coverage on a map around you? Well, MeshMapper makes that possible! The MeshMapper project built an app that allows you to take any companion radio, send pings to repeaters around you, and plot the results on a map. This means you can get a decent idea of whether there is MeshCore coverage in your local area. There are leaderboards that encourage people to wardrive (or war-walk, or war-bike) often enough that the map is continually updated.

Check out the mapped coverage of our Mid-Atlantic super-region [on the MeshMapper website](https://midatl.meshmapper.net/?preset=all&m=std&l=rep.rcov.nz&cm=eff&lat=39.95641&lon=-75.15869&zoom=11.86). Contributing is as simple as downloading the MeshMapper app, connecting your companion node, and clicking "go" to send pings. Try it out on your commute tomorrow!

Check out more discussion of this project in the [#MeshMapper](https://discord.com/channels/1350649001313173526/1549138305936007308) channel on the PhillyMesh Discord.

# Recent Fascination: MCOimg Images

Have you been seeing a lot of cool images on MeshCore lately? The [MCOimg image format](https://meshmonitor.org/features/mco-images.html) is an image format that uses very little data, allowing it to be sent over low-bandwidth messaging platforms like MeshCore and Meshtastic.

Folks in Philly have been getting super into sending images of different birds in the `#gobird` channel (not to be confused with the `#gobirds` channel, which is for griping about the Eagles). If your MeshCore client doesn't support MCOimg images, feel free to check out our [#mcoimg Discord channel](https://discord.com/channels/1350649001313173526/1574199404955566100) which mirrors MCOimg images seen on our local mesh.

{{< figure src="/images/uploads/2026-12-01-quarterly-mesh-update/mcoimg.png" alt="Mcoming" >}}

# Cool Project Spotlight: MeshSeq

Gurt was inspired by MCOimg images to create the audio equivalent. A small, compact data format that holds music! [Here is what the X-Files theme sounds like when it's sent over the mesh](https://meshseq.mxdash.net/#sq1.RE8TMS4TA0hhgIgEAEkBq6z48EXzDbkBvSouEQWAmbjABQLj5PgDAPIKkQGTAjEHMS4RBkhhgIgFAqus-AMA8gq5AbsxLg4HSGGAiAUCq6z4AwDxCklOCAcHS4Nzg5uFAwIdPQ).

Use their website [meshseq.mxdash.net](https://meshseq.mxdash.net/) to encode or decode musical messages. Check out the ones other people have been sending in the `#meshseq` channel.

{{< figure src="/images/uploads/2026-12-01-quarterly-mesh-update/meshseq.png" alt="MeshSeq" >}}

I can't wait for a developer to integrate a play button straight into their Meshcore app. How cool would it be to listen to the Corescope live packet map with these songs playing whenever they're sent? Oh yeah, did you know if you watch the [Corescope live map](https://corescope500.phlm.sh/#/live) with the volume up each packet observed makes a sound? There's music all over MeshCore if you know where to look!

# Recap: JawnCon 0x3

The fourth year of [JawnCon](https://jawncon.org/) was a resounding success! PhillyMesh once again tabled in the Chill Out Space and talked to so, so many people. We met lots of you folks in real life and thoroughly enjoyed nerding out about mesh radios. PhillyMesh-celeb Mike Dank also ran his [PhilTel](https://philtel.org/) exhibit and gave a telecommunications talk with Naveen Albert. If you haven't made the trip up to Arcadia University for JawnCon yet, I highly recommend it! Mark your calendar for October 2027.

# Recap: Second Annual PhillyMesh Holiday Party

Frankford Hall was a great host to this group of nerds once again! We ate and drank well, and as usual we turned the function into an impromptu show and tell for cool technology (Framework laptops, Steam Frame VR headsets, and cyberdecks galore)!

And, of course, we had to take the obligatory "family picture" of all the radios we brought with us.

{{< figure src="/images/uploads/2026-12-01-quarterly-mesh-update/holiday-meetup.jpg" alt="Holiday Radio Christmas Card" >}}

# Recap: Kyle and Alpaca Outreach Talks

Kyle Y and AlpacaWhacka gave a few talks this fall to GCARC (Gloucester County Amateur Radio Club), PAARC (Pottstown Area Amateur Radio Club), and Montco ARES/RACES.

They talked about moving from Meshtastic to MeshCore and PhillyMesh's summer of testing. They also helped several folks flash nodes to MeshCore and discussed new installations across the Greater Philadelphia area.

Reach out to Kyle Y and AlpacaWhacka if you have an amateur radio club that might be interested in hosting an event like this!

{{< figure src="/images/uploads/2026-12-01-quarterly-mesh-update/gcarc.jpg" alt="Radio event" >}}

# Alternate MeshCore Firmware Spotlight: Keymind

There are a lot of MeshCore firmware forks out there. Some of these forks are by folks who want to make their own proprietary mesh network using MeshCore's underlying technology and sell it to you (it is the of this newsletter writer that these folks are at best a little shady, and at worst taking advantage of open-source work to make an inferior project. We support making the mesh as free and accessible to everyone as possible, and generally do not support any project that attempts to make money besides just covering costs to make the project possible). 

However, some of these forks take the best of MeshCore, improve small parts of it, and keep it compatible with the rest of the MeshCore project. One that has been popping up more and more is called Keymind.

Keymind has several added features, better battery life, saves power by allowing you to fully turn off GPS (which makes it a great option for solar nodes), and it automatically retries sending packets if it doesn't hear an ack. [Check out CascadiaMesh's flasher here.](https://cascadiamesh.org/mediamesh-flasher/)

# Installation Spotlight: Bok Building

Travel back with me all the way to 2022: there's no mesh network in Philadelphia, only disparate nodes that can't connect. I bring a large, homemade, solar-powered node that bears more resemblance to a bomb than to a handheld communication device with me, concealed in a tote bag, to Bok Bar. Suddenly, I can relay Meshtastic messages all the way from Southeast Philly to Callowhill. I see what the future of the mesh can be! It seems impossible at the time, but I tell myself: one day I will get a permanent node on the top of the Bok Building.

Flash forward four years, and while the mesh landscape in Philly is much more robust, a node at Bok would still be a great way to improve coverage across South and Southwest Philly. I met Mark from [Philly Wisper](https://phillywisper.net/), Philly's local, privacy-focused Internet Service Provider, who offered us a spot in their tower on top of Bok. The Bok node was installed in September and has been a stellar addition to our network ever since.

{{< figure src="/images/uploads/2026-12-01-quarterly-mesh-update/bok-install.jpg" alt="Bok Install" >}}

Do you have a great potential location for a new node? Let us know! We'd love to scout it out with you (and we may even provide some of our very limited hardware if it's a prime enough location).

# Sign-Off

This is the first (and hopefully not last) installment of our quarterly-ish PhillyMesh newsletter. Got ideas, feedback, or want to connected? Reach out to us at hello@phillymesh.net or on Discord.

\- Boda

{{< newsletter-button />}}