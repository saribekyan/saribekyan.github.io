# Notes for coding agents

Plain HTML site served by GitHub Pages, with no build step. See README.md for the layout and local preview.

## Rules for the sing-along scores (`music/*/index.html`)

- **What plays must match what is written.** Every note the page plays, in the voice and in the piano, must appear in the score with the same pitch, start time and length. If a note sounds later than the beat, the score shows it later, for example after a rest in a second voice. Chords that sound together are written together. Don't add rolls, swing or other timing that the notation doesn't show. Whenever you change the playback data or the ABC that draws the score, change the other to match.
- Changing a setting (key, voice, tempo, volume, piano display, metronome) must not stop the music.
- Both songs should behave the same way. When you add or change a feature in one, do the same in the other.
- **Printing is A4 only, and no page may hold just the last line of music.** The print layout (`layoutPrint` in each song) measures where the page breaks will fall and tries other line widths and gaps until the last page has at least two lines. When you change a song's score or print layout, print it in a few keys and both voices and check the last page. `numberPages` then groups the lines into A4-high pages and numbers them at the bottom ("1 / 4"); a one-page print gets no number.
- After changing a shared file (`theme.css`, `audio/sampler.js`), bump its `?v=` number everywhere it is linked so browsers fetch the new copy.
