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

The entity remembers how it's treated. Pester it, stretch it or tear it and it gets rattled: its notes go sour, its tone turns gritty, harsh and shaky, it flushes red, bristles, and shrinks from your hand. Pet it by moving the mouse gently over its body, or by rubbing it with a finger, and it calms down and starts to trust you. Once it does, its sound turns warmer, and it glows, leans toward you and purrs. The fonder it gets, the more it sings: small glowing droplets bud off and circle it, each one a harmony to the notes it's playing. Some are held in a soft chorus. Others are plucked, and each echo comes back as another note of the harmony. While it sings, pearly colors ripple through its skin, spreading from each droplet.

Torment it for about a minute and it can turn **hostile**: its skin flashes warning colors like an octopus, it comes at your hand, and the music falls apart (**note:** pulsing colors and sudden sounds). It won't settle alone, but patient petting or a rest will bring it back.

Under the name you can read how it feels right now and how much it trusts you. Being rattled fades in a minute or two. Trust lasts between visits, stored only in your browser. With **Temper** at Serene, nothing bothers it.

### Dreams

At rest it curls into an orb and dreams. If you've been kind to it lately, it gets soft colors, quiet lullabies and the occasional pearly shimmer; if you've been rough, dark, smouldering colors and muttering. Pet it before it rests to make up. It falls silent after ten minutes, or you can turn the murmuring off under **Shape**.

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
| Drifting lights | Plankton, rolled about by the lowest voice |
| Pearls under your hand | It likes being petted. If the spot goes pale, it doesn't. |
| Grain | Distortion |

**Shape** opens scenes, moods, voice types, the filter, effects and a sleep timer.

## Run it

It's one file with no build step. Open `index.html` in a browser that supports WebGL and Web Audio.
