---
layout: post
title: Patch Notes 2.12
---

# Patch notes for 2.12 - Post-migration spring cleaning

Basic changelog since the `PIXI.js` v4 to v8 _(and `tween.js` to `GSAP`)_ migration earlier this month:

## Visual

+ Pickaxe swing: render-locked the swing rotation (_`tweens` used to be render-locked before `GSAP`_)
+ Rock % overlay: restored (was invisible) — re-attached to the UI render layer
+ Rock % overlay: re-attaches correctly after a location switch
+ Gradient canvas: clear the cached gradient canvas before repaint (fixes invisible UI after inactivity) 
+ Text stroke: preserve stroke width/join on location switch (volume icon, tab indicators)
+ God-rays: fixed the overtuned god-ray filters in popup-backgrounds
+ Shop buy-button: keep the cost text crisp after a purchase + restore the RGB flash
+ DPS-delta pop: fix the malformed `+/-` green pop next to the coin counter on a downgrade/loss
+ Missions: tightened the DIA brief reward copy + shadow (no spilling over pls)
+ Planet switch: fix the 10 s travel stall when `adsbygoogle` is blocked

## Other

+ Prestige softlock: reset the cutscene run-state flags on mission entry (also clears the lingering `showingLoading` flag)
+ Desktop: tightened the wrapper at narrow widths (breakpoints)
+ Controller: bind `game` via import to fix `undefined.timers` on early unload
+ Removed automatic redirect to landing page from the game (`/play`) page
+ Minor adjustments and pipeline improvements


**_[Please come complain on Discord!](https://dogeminer2.com/discord){:target="_blank"}_**

//**rkn**
