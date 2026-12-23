# This is my paddle now

When I was young, I had a gold, triangle-shaped Morse code paddle with a plexiglass top. It connected to a black keyer box with a couple of memories. That was the setup I cut my teeth on sending Morse code in amateur radio.

That paddle means something to me. And I cannot find it.

I've looked everywhere I can think of in my dad's house. I remember setting it aside because I wanted to keep it. It might still be in a box somewhere, but I've been through every box I can imagine looking through, and it hasn't turned up.

Meanwhile, I wanted to do Morse code, and I needed a paddle.

I was willing to buy one. But the next hamfest was a month away, and I wanted something I could use now. So I made one.

## Built from what I had

This is my own design, with influence from other projects. It's 3D printed, and I've gone through many, many iterations to get to this version.

![Homemade Morse code paddle on a desk, with white printed paddles, exposed hardware, and a round blue display above them.](photos/IMG_5424.jpeg)

I was going for something with a bit of a steampunk feel. I wanted the construction to stay open: the hardware, the electronics, the wiring. The inside is kind of a mess, but it's exposed on purpose. I didn't want to put a box around everything and hide how it was built.

I also used parts I already had lying around. That helped give it its character.

## Magnets instead of springs

Two opposing rare earth magnets hold the paddles apart and provide the resistance when I press them. They're relatively weak by rare earth magnet standards, but that little magnetic field gives the paddles their tension.

I think my old paddle used magnets too. I'm not certain, but I knew I didn't want a spring in this one.

I'm quite happy with how it feels. That's a big part of the whole project: this is something I use with my fingertips, and the feel matters.

## Electronics I already had

The unit on top is an RP2040-based touchscreen display that I happened to have lying around. It gives the keyer memories and lets me run the paddle in two different modes.

On one side is a Pico audio HAT. I send it I2S audio data to play the tones, and I can plug in a set of headphones to listen.

*The Pico audio HAT and its audio jacks are visible on the side in the first photo.*

On the other side is an opto-isolator board left over from another project I never finished. I already had it, so it found a home here. Again, reusing parts.

![Side view of the keyer showing the exposed opto-isolator board with green screw terminals and red jumpers.](photos/IMG_5425.jpeg)

*The opto-isolator board, reused from an unfinished project.*

![Close-up through the open keyer frame showing jumper wires and exposed pin headers beneath the display.](photos/IMG_5426.jpeg)

*The view inside. I left the construction open, wiring and all.*

Between the printed parts, the magnets, and the electronics, the result is a bit of a Frankenstein. But it does what I want it to do, and it feels good to use.

I started building it because I needed something until I could buy a paddle. Now I'm not going to buy another one.

This is my paddle now. I like it. I made it. And it's mine.

---

[View my CAD design in Onshape](https://cad.onshape.com/documents/dbafdf5dbdeca378c76e591e/w/30cefa5707fc34d16e0cb643/e/80e7e4a7aea5fb45b1eddc52?renderMode=0&uiState=6b2b45c517c18a5c22241661).

[The firmware is on GitHub](https://github.com/aughey/rp-morse).
