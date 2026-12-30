<p align="center"><img src="../assets/onyx-library.svg" alt="Onyx Library: fifteen motion components in plain JavaScript" width="100%"></p>

# Onyx Library

Fifteen motion components in plain JavaScript with zero dependencies. Among them: a torus made of digits, a dotted globe, a radar sweep and a receipt that prints itself. The cover on the profile comes from the same family.

### How it works

Each component is one file. You give it a box on the page and some settings, and it gives you back two controls: update and destroy. Almost all of them work alone; the onyx stone also needs its image files. The ideas started from references we liked, the code and the drawing are our own.

### The hard part

Making motion behave. Components stop when they are off screen or in a hidden tab, lower their sharpness if the device can't keep up, and show a single finished frame to people who ask their system for less motion.

The library's guide also starts with "what should the person understand", not "which one is prettiest", and allows one strong effect per page, two at most. See house rules for how that is going.

### Status

In use: Onyx Radar runs on copies of these components. We have speed targets for laptops and phones, but haven't measured them on real graphics cards yet.

[Back to the lab](../README.md)
