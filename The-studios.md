# The studios

Three sets, each made the way the real thing is lit and built, and each drawn with nothing but the game's own
shaders, and (since 0.2.0) a picture of your own and the open air. All are put up round the craft where it stands (in the editor, or in flight): the floor is laid
at the lowest point of the craft, and the set is centred under it.

![The stock Kerbal X in each studio, each picture taken in an editor scene loaded afresh](img/studio-three.jpg)

![A small plane in each studio, each picture taken in a hangar scene loaded afresh](img/studio-plane.jpg)

## White

A **cyclorama** (an "infinity cove"): a floor that curves up into a wall all round, with no corner and no
horizon anywhere, so that the craft seems to stand in white without end. Product and car photographers light
the cove brighter than the subject, so that it comes out as pure white, and let the subject sit in the soft
shadow that their large lights leave under it.

* The cove is drawn unlit, at one even white (or a light grey: the **White backdrop** setting), so there is
  no seam, no falloff and no horizon to show.
* The **shadow under the craft** is worked out from the craft itself: from every spot of the floor under and
  round it, lines are drawn up into the sky in many directions (more steeply up than low, as light falls
  on a floor from large soft lights), and the more of them meet a part of the craft, and the nearer, the
  darker that spot (what renderers call ambient occlusion). So it is darkest where the craft comes down to
  the floor, a plane's wheels leave small dark spots and its wings a faint shade, and a rocket's base a
  dark ring fading out.
* The craft is lit by a large key light from the front, above and to one side (it casts the craft's shadows
  on itself), a weaker fill from the other side, a light from overhead, and a little from behind on both
  sides; the light from all round is light and even, as in a white room.
* What the craft's shiny parts reflect is the white studio itself, not the assembly building.

## Green screen

One even **chroma green** behind and under the craft, for cutting it out later with a keyer. Chroma-key
practice is followed where it applies to a picture drawn by a computer:

* The screen is one colour everywhere: it is drawn unlit, so no light falls off across it, and there is no
  shadow on it (the craft's shadow would be keyed as a hole). It is matt: nothing is reflected in it.
* Nothing green falls on the craft ("spill", the bane of real green screens): the light from all round is a
  neutral grey, and what the craft's parts reflect is the set in grey, not green.
* The craft is lit by its own lights, apart from the screen's: a key, a fill, and two strong lights from
  behind that draw a bright edge round it and part it from the green, as a backlight does in a studio.
* The game's post-processing (TUFX, where installed) is held off while the green screen is up: it would
  darken the corners, add glow round bright things and grade the colour, and the green would no longer be
  one green.
* The colour is chroma green, #00B140, to begin with; **Screen colour** can make it anything (chroma blue is
  #0047BB).

A see-through background (see [Pictures](Pictures)) does the keyer's work for you: the craft is cut
out cleanly, glass and soft edges included.

## Showroom

A dark **car studio**, of the kind cars are photographed in for brochures and shown in at dealerships:

* A floor polished like lacquer, in which the craft is **reflected**. The reflection is the craft (and the
  room) drawn a second time, as seen from under the floor, before everything else; the floor is laid over
  it, letting more of it through at a glancing angle than looking straight down, as a real floor does
  (Fresnel's law, in Schlick's approximation). **Showroom floor gloss** sets how much. Since 0.2.0 the
  reflection is sharp where the craft stands on the floor and softer the higher up the craft (and the room)
  it shows, as a real polished floor's is: the gloss keeps more of it sharp.
* A large **softbox overhead** (the "light curtain" that car studios hang over a car), the strongest light,
  casting the craft's shadows on itself.
* Two tall **strip lights** on stands behind the craft, to its left and right: they are what draws the bright
  edge along it, and they show, and are reflected in the floor, as they are in such photographs.
* A ring of light in the floor round the craft, where the edge of a **turntable** would be. With
  **Turntable** on, the craft turns slowly, as on a real one (the room, the lights and the camera stay).
* Dark walls with a softly lit band, curving down into the floor.

## Your picture

(Since 0.2.0.) A picture of your own behind the craft: a photograph, a sky, a landscape, a shot from the game. Put PNG or JPG
files in `GameData/PhotoStudio/PluginData/Backdrops` (the folder is made for you the first time, or make it); **Next picture**
on the mod's page goes from one to the next, in the order of their names, and the one chosen is kept.

* The picture fills the frame, its middle kept: cut at the sides or at the top and bottom to fit the frame's shape, never
  stretched, and it stays put as the camera goes round the craft, as a backdrop would.
* The craft is lit as in the white studio (a large soft key, a fill, a light from above and two from behind), without the
  white room's own light round it.
* Its **soft shadow** lies on the floor under it as in the white studio, darkening the picture there: a picture with ground
  at the craft's foot takes it as its own. **Shadow under the craft** sets how dark, nought for none.
* The game's post-processing is held off, so the picture keeps its own colours.
* With no picture in the folder yet, the backdrop is a plain grey and the page says where to put them.

Tried in the game (2026-10-18, Mac): the AI Trainer in the hangar before a view of the shore east of the pad (taken in the
game from 2.5 km): the picture filling the frame, the plane lit by the studio's lights, its soft shadow on the picture's
grass under it.

## Outdoors

(Since 0.2.0.) The craft on a concrete apron under the open sky in sunshine, as aircraft and launch vehicles are photographed
on the flight line:

* **The sun**, a small strong light high to the side, warm white, casting the craft's own shadow on the ground: crisp, long or
  short with the sun's height, falling away from it. The apron is the one thing of the sets drawn with the game's own lit
  shader, so it takes the sun's light and the craft's shadow as the ground in the game does.
* **The sky**, a dome from a pale haze at the horizon to blue overhead; its light comes from above, blue, and the concrete's
  from below, grey.
* **The apron**, slabs four metres square to the horizon, a light warm grey with a broad mottle, a fine grain and the joint
  round each slab: they give the craft its scale.
* With **The light** at sunset, the sun is low and orange, the craft lit warm on one side and its shadow long across the
  slabs, the sky orange low down; the sky's own light is then the greater part of what lights the ground.
* The game's post-processing is kept, as in the game.

## The light's look

(Since 0.2.0.) **The light** on the mod's page, for the white studio, your picture and outdoors (the green screen keeps its
own even light for keying, the showroom its own):

* **soft**, as before: a large soft key from the front and above on one side, a fill, a light from overhead and two from
  behind, as products are photographed;
* **hard**: one small strong light high to the side, its shadows hard-edged, and little fill, as bright sun;
* **low-key**: the key from the side and a little behind, no fill, two strong lights from behind drawing the outline, the
  rest dark;
* **sunset**: a low warm key from the side and in front, the blue of the sky from above, a little warm light from behind.
  Outdoors, the sun itself goes low and orange.

## What was looked at first, and what was taken from where

* **Kronal Vessel Viewer** (a KSP mod): pictures of the craft in the editor, from its own camera, on a plain
  background of a chosen colour, up to 4096 pixels. Taken from it: work on the craft being built, in the
  editor; a plain background; pictures larger than the screen. (It draws the craft flat, as a blueprint,
  and has an exploded view; this mod does neither.)
* **BOSS** and **Automated Screenshots** (KSP mods): screenshots several times the screen's size. Taken: the
  picture's size as a multiple of the screen's.
* **Camera Tools** (a KSP mod): camera moves in flight. Nothing taken: the studio's camera is for the editor.
  No KSP mod was found that puts a craft into a studio or takes the building away.
* **Gran Turismo's Scapes**: a car set into a photographed place whose light was measured, so that the car is
  lit by the place and its reflections answer to the place's lights, and does not look pasted on. Taken: the
  craft is lit by the set's lights, and its reflections are of the set itself.
* **Forza's photo mode and Forzavista**: a camera that goes freely round a still car; one car at a time in a
  showroom-like space. Taken: the orbiting camera, and the showroom.
* **Car and product photography**: the cyclorama lit brighter than the product, the soft shadow under it; for
  cars, a large overhead softbox, strip lights for the lines along the body and from behind, a dark room so
  that only the lights are reflected, a polished floor, a turntable. Taken: all of it, as above.
* **Chroma-key practice**: an evenly lit, matt screen (half a stop from edge to edge at most, in practice),
  no shadow on it, the subject lit apart from the screen and well away from it, backlight to part the
  subject's edges from the green, no green light on the subject. Taken: all of it (and the even screen is
  exactly even here, since it takes no light at all).
