Find the mod you want to add animations to. Draconis, equus, and FOTSA I've asked if it is okay to add emotes for their mods and the answer was 'yes' but it's polite to ask mod authors if not making emotes for your own mods. :)

Download the mod. Duplicate the folder. In your duplicate folder, open the shape in VSMC and create new animations for that creature. Then go to its entity file and add the new behaviors in server/client with all your icon and playonce/toggle/etc specifics as if it were your own mod.
Now open the patcher tool I made:
https://mods.vintagestory.at/patchcreatetool

Compare one folder to the other preferring addmerge and use index by index. Technically full array replace looks cleaner and is less intensive (not 700+ edits) but it will overwrite animations for everyone. (Which is fine if yours is the only emotes or the mod author doesn't add new ones.) But index by index SHOULD be compatible with other people editing the animations of the same creature. (So different emotes from different authors would show up on the same wheel and it doesn't conflict with the mod author updating new animations, if they ever did. Kind of rare that they do.)

Include the created patches in your content mod and that's it. :)