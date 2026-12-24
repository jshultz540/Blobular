# Blobular

A generative drone synth with a body. The sound and the picture come from the same living system, so what you see is what you hear. It plays by itself, or you can reach in and disturb it.

![Blobular](screenshot.png)

**Play it:** https://jshultz540.github.io/Blobular/

Press **Wake** to start. Headphones or decent speakers help, because the lowest voice sits around 55 Hz.

## Play it by hand

| Do this | What happens |
|---|---|
| Pull a lobe up or down | Bends its pitch. Let go and it settles on the nearest note that fits. |
| Pull a lobe outward | Makes it throb faster |
| Pull the body up | Opens the filter and brightens |
| Pull the body sideways | Roughens it. Yank hard and it tears in two. |
| Tap | Strikes a note and sends a ripple through it |

**Mutate** gives the entity new music: key, notes and mood. **Morph** gives it a new body: voice types, filter and effects. **Undo morph** brings the last body back.

Keys: `Space` wake or rest, `M` mutate, `B` morph, `U` undo a morph, `S` split or rejoin, `L` labels, `F` full screen, `1` to `4` strike a voice.

## You and the entity

The entity remembers how it's treated. Pester it, stretch it or tear it and it gets rattled: its notes go sour, it bristles, and it shrinks from your hand. Pet it by moving the mouse gently over its body, or by rubbing it with a finger, and it calms down and starts to trust you. Once it does, it leans toward you and purrs.

Being rattled fades in a minute or two. Trust lasts between visits, stored only in your browser. With **Temper** at Serene, nothing bothers it.

## Read the blob

| You see | You hear |
|---|---|
| Lobes | One per voice. Low notes are large, slow and near the bottom. |
| Pulse | Two slightly mistuned tones beating against each other |
| Spikes | Clashing notes. If it stays angry too long, it splits. |
| Two bodies | Two keys, one on each side |
| Skin | The voice type: Round, Choir, Glass, Bowed, Flute, Growl, Hum or Tide |
| Smooth and dark | The filter closing. Fine detail goes first, then the larger bumps. |
| Hollow shell | The filter removing the lows |
| Glowing ripples | Resonance: broad when the cutoff is low, fine when it's high |
| Ghosts | Delay repeats, showing where the body was that long ago |
| Shimmer | Chorus |
| Fog in the room | Reverb |
| Grain | Distortion |

**Shape** opens scenes, moods, voice types, the filter, effects and a sleep timer.

## Run it

It's one file with no build step. Open `index.html` in a browser that supports WebGL and Web Audio.
