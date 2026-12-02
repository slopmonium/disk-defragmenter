# Disk Defragmenter

A browser simulation of a late-90s disk defragmenter. It generates a randomly fragmented drive, checks it for errors, then reads, moves and packs every cluster until the files are contiguous and the free space sits together at the end.

**Live page:** https://slopmonium.github.io/disk-defragmenter/

## Features

- Cluster map with the classic legend: program files, other data, free space, unmovable data, bad clusters, and green/red highlights for reads and writes
- Three drives to pick from: a hard disk (C), a more fragmented data drive (D) and a slow 3½" floppy (A)
- Stop, Pause, Legend, Settings and Hide Details controls, plus a draggable, minimizable and maximizable window
- Settings to rearrange program files first, skip the error check, change the speed (Slow to Turbo) and turn off the read/write flashes
- Optional drive sounds made with the Web Audio API (off until you turn them on)
- A Start menu with a Shut Down screen

## Running it

It's a single self-contained `index.html` with no build step or dependencies. Open it in a browser, or serve the folder with any static server.

## License

MIT, see [LICENSE](LICENSE).
