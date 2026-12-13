+++
date = '2026-11-10T02:30:02-05:00'
draft = true
title = 'Dashboard'
+++

McMaster Formula Electric uses an STM32F469I-Discovery board as a dashboard, displaying the driver start menu as well as useful signals during races.

## Hashed Boxes
The second major project that I worked on was to fix the dashboard. For some reason, it was displaying characters in the right positions, with the right sizes, but as hashed boxes:

{{<img center="true" src="/images/57AFE183-649F-42D0-A603-CB48F3973A95.jpeg" width=500px caption="Hashed Boxes">}}

## TL;DR/The Fix
I decided that the fastest way to fix the issue would be to go through changes made to the known good version in 8.3 and revert them, and then reintroduce changes until it broke. Fast-forwarding, the issue was that `LV_ATTRIBUTE_LARGE_CONST` had been annotated with the gcc attribute `section(".framebuffer")`, which was doing bad things to the fonts. The rest of this post is a postmortem trying to figure out why that was an issue.

## Hypothesis Testing
This issue seemed very strange to me, since some information about the chracters (sizing, spacing) was kept, but the characters themselves were corrupted. 

First, I set the user button to change the text on screen. The text changed in size and spacing, but did not render correctly. After this confirmation, I looked into how LVGL renders fonts. 

{{<img center="true" src="/images/image-1.png" width=500px >}}

LV_USE_FONT_PLACEHOLDER is not it, since it just writes boxes with a 1px outline. The hatching likely comes from montserrat, which is how it 

Im doing well, thank you! I'm heading up software/firmware for formula electric, which has been a great time. I'll give him your linkedin profile.

