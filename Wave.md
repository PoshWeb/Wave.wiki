# Wave

Wave is a wonderful module that lets you make music in PowerShell.

Wave lets us encode, decode, generate, and manipulate raw wave data (`.wav` files).

Wave is designed to be functional and educational.

* Functional
  * Rich Customizable DAW in PowerShell
  * Compose, Mix, and Master with a Command Line
  * Make waves at any frequency
  * Cross-platform interactive audio REPL.
* Educational
  * Living Reference Implementation for `.wav` file format
  * Stuffed full of simple audio algorithms
  * As well-documented as we can manage

If anything does not work, make sense, or is not clearly explained, please reach out and file an issue.

If this cannot do something you want to do with audio, please reach out and [file an issue](https://github.com/PoshWeb/Wave/issues).

## Wave Basics

You might have heard that sound is just waves.  That's true!

.wav files are also just waves.

They contain a minimal 44-byte header, and then the rest is all waves.

If you want to get into the nitty gritty, see the
[Wave File Format](https://github.com/PoshWeb/Wave/wiki/Wave-File-Format) breakdown.

`.wav` data is just a series of these amplitudes, or the amount that moves up or down.

Each reading is called a sample.

We collect samples at a given rate per second.  This is called the `SampleRate`.

CD quality audio has 44100 samples per second, or 44100 variations in amplitude

This module lets us read and write wave files.

## Making Waves

We can make waves in PowerShell, using nothing but notes.

~~~PowerShell
wave note cafe play
~~~

We can also use any alias to `wave`.  `wave` is aliased to 🌊,
so this will also work:

~~~PowerShell
🌊 note bada play
~~~

Wave has an open-ended syntax similar to [Turtle](https://psturtle.com).

It is built on a rich dynamic object model.

We can call any method on a Wave object.  

`note` is a method.  So is `sound`.

`note` sets the melody we will play.  

`sound` plays the melody with a number of instruments.

~~~PowerShell
wave note cafe sound '<sine> <triangle> <square> <sawtooth>' play
~~~

We can play more than one instrument at a time by joining them with commas:

~~~PowerShell
wave note cafe sound '<supersaw>,<sine>' play
~~~

Because Wave is PowerShell, we can do interesting things with our parameters.

Did you know you can multiply strings and arrays?

This will repeat the same set of notes.

~~~PowerShell
wave note ('abcd' * 2) play
~~~

We can also put an octave next to a letter

~~~PowerShell
wave note ('a2b2c2d2' * 2) play
~~~

We can play a range of notes

~~~PowerShell
wave note ('a2..a3' * 2) play
~~~

We can use variables for frequencies

~~~PowerShell
wave note $d4 $e4 $c4 $c3 $g3 play
~~~

We can play instruments directly

~~~PowerShell
wave tone 440 play
~~~

There are a number of instruments built into wave

~~~PowerShell
wave tone 440 triangle 440 square 440 saw 440 play  
~~~

That's not all of them.

Let's try a few more

~~~PowerShell
wave @(
    # Sine tone
    'tone', 440
    # Tritone 
    'triangle', 440
    # Tritone top, sine wave bottom
    'triangleCircle', 440
    # Sine wave top, tritone bottom
    'circleTriangle', 440
    # square wave
    'square', 440
    # square wave top, sine wave bottom
    'squareCircle', 440
    # sine wave top, square wave bottom
    'circleSquare', 440
    # sawtooth wave
    'saw', 440
    # supersaw wave (stacked saws)
    'supersaw', 440
) play  
~~~

That's still not all of the instruments.

Future versions of this module will decode DLS files,
and give us all a whole orchestra!

There are also a fair number of sound effects

## Sweeping Waves

We can "sweep" between two frequencies.

We sweep a distance from a note, in semitones

A distance of 12 is "go up an octave"

These may sound like Space Invaders

~~~PowerShell
wave sweep $a4 12 play
~~~

~~~PowerShell
wave sweep $a4 -12 play
~~~

~~~PowerShell
wave sweep $a4 -24 play
~~~

~~~PowerShell
wave sweep $a4 24 play
~~~

Sweeps really help highlight the vertical dimension of sound.

They sound like something moving up or down.

This makes them a wonderful simple sound effect for all sorts of scenarios.

## Speed and Backmasking

We can mess with time, speeding samples up or down.

~~~PowerShell
wave note cafe speed 2 play
~~~

This will make the sample twice as fast,
effectively doubling all of the frequencies.

Roughly speaking,
every additional 0.5x speed will take you up a semitone

~~~PowerShell
# We can turn a4 into a#4 by stretching time
wave note $a4 speed 1.05 play
~~~

We can also flip the audio around by providing a negative speed

~~~PowerShell
wave note cafe speed -2 play
~~~

We can also use `reverse` or `backmask` to play backwards

~~~PowerShell
wave note cafe reverse
~~~

## Why Make Wave

We believe everyone can benefit from understanding waves and sound.

We believe waves help are how we communicate,
and everyone should be able to communicate with sound and music.

We know that not everyone can play a physical instrument.

We know that not everyone can afford one.

We know that music brings joy, and understanding brings benefits.

We want everyone to be able to make waves, and understand how waves are made.

That's why we make `Wave`.

If Wave brings you joy, please consider sponsoring or contributing.