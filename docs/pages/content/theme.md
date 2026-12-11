---
title: Theme
order: 4
---

# Theme

Define a **theme** for the coloration of GIF pop-ups in your application. Open the theme definer from the LabVIEW Tools menu:

> Tools → TSC → Theme Definer UI...

Choose a color scheme and view a live preview with the standard hourglass image. When you are done, save the theme as a `*.style` file for use during development.

![Theme Definer UI](/assets/pop-up-gif/images/Theme%20Definer.png)

Load the theme during application initialization by calling `Theme.lvclass:Load Theme.vi`.
