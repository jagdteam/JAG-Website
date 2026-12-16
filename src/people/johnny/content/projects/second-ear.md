---
name: "SecondEar"
status: "live demo"
order: 3
oneLiner: "A PyTorch model that pinpoints where sounds come from, and a live 3D café that simulates one-sided hearing loss, inspired by my own one-sided deafness."
team: "solo"
tags: ["PyTorch", "Three.js", "Python", "STARSS23"]
description: "SecondEar asks how much a sound-locating model loses when it only hears with one ear, the way I do. I built a PyTorch model that draws a heat map of where sounds come from. With one ear its error rose from 24.9° to about 45° (300 simulated scenes), and on 46 real recordings only two ears beat chance at telling left from right. The live demo is a minute-and-a-half walk in a 3D pixel café built in Three.js: walk in off the street, sit with a friend who talks to you, and partway through the hearing switches from two ears to my one ear, so the left side goes silent and the captions lose the words the café noise covers. In that café clip (computer-made sound), two ears find 54% of sounds and the right ear alone finds 26%."
repo: "https://github.com/JohnFok119/second-ear"
demo: "https://second-ear-web.vercel.app"
media: [{ src: "/projects/second-ear/walk-tour.mp4", poster: "/projects/second-ear/walk-tour-poster.webp", alt: "A highlight of the walk: a low-poly street at sunset, walking into the café to a friend at a table, sitting with him while hearing with two ears, a 'Now my ear' card, the same seat where a neighbour's speech bubble turns to blanks, and a receipt that reads two ears 54%, one ear 26%.", kind: "video" }, { src: "/projects/second-ear/walk-seat.webp", alt: "Sitting across the table from a friend in a pixel-style café, hearing with two ears: his speech bubble shows 'how was' in full, both ear meters are lit, and the caption reads 'Right now, what you're hearing is a person with two ears.'", kind: "image" }, { src: "/projects/second-ear/walk-myear.webp", alt: "The same seat after the switch to My ear: the left ear meter is crossed out and labelled deaf, a neighbour's speech bubble on the left shows only wavy blanks, and the caption reads 'I hear a voice, but I can't judge direction or make out any of the words.'", kind: "image" }, { src: "/projects/second-ear/walk-end.webp", alt: "The end card, a café receipt over the street: two ears 54%, one ear 26%, same café, same model, and a button to walk in again.", kind: "image" }]
thumb: "/projects/second-ear/thumb.webp"
---
