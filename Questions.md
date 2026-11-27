# General

If you need assistance, either from a player or developer standpoint, feel free to [join the Discord server](https://discord.gg/B9669WDmZk) and ping me, this could be for literally anything but remain patient as I may not always be available to provide help. I keep the server on all notifications (at least for the time being) so I *will* see your message.

If you believe something may be missing, improperly documented or for some other reason believe I should take a look at adding/amending a section of this wiki, just tell me, and if I deem your suggestion good then I will happily change it

# Version differences

The two currently major supported versions feature an updated and backported 1.5.x release build and 1.6.0-beta.x builds as betas, for which currently only Minecraft 26.x is supported. These beta versions are inherently unstable (initially) with virtually every class signature being very different from the release branch, and as such most mods that add compatibility for Ohmega require a release version, and crash when a beta version is present. You should only use the betas if you want to test upcoming features or use a mod which explicitly requires it

# Vanilla integration

Ohmega has an extremely strong focus on fitting into the vanilla game naturally, and so it is built to feel vanilla and not add any features that the base game would probably never adopt.

There is an exception to this rule in that a feature that explicitly will not feel completely vanilla=like may be added to aid in compatibility. One example of this is the accessory screen extension edit UI, where users can move the accessory extension and customise it much easier than riddling through config values and tediously changing them so UI elements added by Ohmega do not overlap or interfere with those of other mods

# Compatibility

There is also some compatibility provided with large mods that may benefit from it. This is not compatibility in the way that any items added by accessory item providing mods are turned into Ohmega recognised accessories, but integration in other ways.

Here is a table of what mods Ohmega provides built-in support for and what the support entails (subject to change):
| Supported mod name(s) | Integration features or changes                                                                                             |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Figura                | Adds some extra stuff to the `lua` scripting capabilities, including a few events, and other general API exposure utilities |
| JEI, REI, RRV         | Prevents the accessory extension from overlapping with the ingredient display panel                                         |
| Trinkets              | Fixes a compatibility issue when using the two mods in tandem                                                               | 

# When is ? version coming out

I have absolutely no idea. I am, by no means a reliable source of information :p