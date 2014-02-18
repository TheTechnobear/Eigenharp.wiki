# Features
Pico Mix is a setup I create for the Eigenharp Pico.
It has the following features over the factory setup
* Play mode, so you don't have to keep reselecting instruments
* Script loaded, which allows new functions to be put on easily accessible keys
* Half/Half split mode
* Fingerer
* Arranger
probably other stuff Ive forgotten :o)

Enjoy
Mark


# Installation 
* download zip from here on github… this IS the latest/best, don't use the ones I previously uploaded to dropbox.
* Expand the zip file, 
* place setup files  into your setups folder.
* place scripts into you scripts folder

# Overview
Pico mix has a number of modes, these are referred to by the color of the mode key that is used to select.
The basic principle is one key (top left) takes you into and out of menu mode.
so unlike factory setup, you don't have to hold it down its a toggle, so you can always get back to playing with one press… you don't have to select the instrument again (my pet hate of factory).
the other key on top, is the mode, which tells you which menu you are in, so you don't move from this when toggling. to change mode, just press the mode key to cycle through.

# Modes
* Playing/Menu, as stated above toggled on one key
* Green - is considered 'the performance mode', allows you to select parts (described later), and to select normal, split of fingerer mode, and also what the lowest 2 keys (main keyboard) do e.g. up/down octave or next/prev part.
* Orange - script selection this allows you to load scripts with one key press
* Red - the original pico menus, with the menu key now on the bottom
* Blank - Arranger

# Songs and Parts
I originally envisaged pico mix as a performance setup, where I wanted everything available so I didn't have to load setups (which is slow).
My problem was that I thought for performance going thru the menus was too slow… I wanted to be able change instruments, change keys, change to fingerer mode… all with one key press  but there are not enough keys to do this…
So after some discussions ( I think with Antonio and Ferdinand), the idea came up of a piece has 'parts', i.e. sections, where one changes key or instrument (or both).
so the idea is simple, we could have a script that did all of this… but a script would be too slow…
what we need is a talker that is loaded with these actions… 
So what we could then have is a script that is executed for each song/piece that preloads these talker parts and can then be selected.
and that is what the parts mode feature is…
A script menu (orange mode) , which allows you with one key press to execute a script which will setup the pico for a particular piece and also load the 'part' talker with actions that are required during the piece.
Then you can step thru these parts with the lower two keys on the main keyboard… (back as well in case you repeat passage)… you can also select particular parts in performance (green) mode.
The key thing, is you and so what you like in this 'part' talker/action, so it can be as simple as changing octave, or as complex as you can imagine…

Look at the scripts folder supplied for examples on how to do things, and also the names of the scripts required.

Limitations: 8 parts



# Menu keys
(all keys are number top to bottom, column/row… column 3 are the round buttons)

## Playing Mode
* 3/1 - changes mode ... green/orange/red/blank
* 3/2 - toggles menu/playing
* 3/3 , 3/4 instrument selection

## all menu modes
* 3/4 toggle metronome

## green mode = play mode,
* 1/1-9 = trigger parts
* 2/1 no split
* 2/2 split
* 2/3 fingerer (au2,cello,clarinet,midi)
 
* 2/4 bow mode, 1/9,2/9 bow velocity, bow position
* 2/5 - 1/9 2/9 up/down part
* 2/6 - - 1/9 2/9 up/down octave no split
* 2/7 - 1/9 2/9 up/down octave split 1
* 2/8 - 1/9 2/9 up/down octave split 2 

This mode primarily allows you trigger one of the parts from the setup you've selected. The setup is selected in the orange (session) mode.

## amber/orange mode = session mode, 
* 1/1-8 Choose setup script 
* 1/9 script browse (jumps the EigenBrowser to script selection)
* 2/1 select user scripts
* 2/2 select pico mix scripts

Session mode is used to select a setup. Choose whether you want to select a user script or a pico mix script, then select which of those scripts you want. User scripts are initially empty, ready for you to fill in yourself.

If you want to trigger one of the parts then you'll need to be in green (play) mode.

## red mode = legacy instrument mode … 
menu on 3/3

## blank mode = arranger
* 3/3 - menu select

* 1/1 - course 1 - control mode...
* 1/1 - arranger on/off
* 2/1 - event mode on/off
* 1/2 - start/end loop mode
* 2/2 - clear all (double tap)
* 1/7 - reset position
* 1/8, 2/8 left right
* 1/9, 2/9 down, up

* 1/2 - course 2 - event
* 1/3 - course 3 - event
* 1/4 - course 4 - event 
* 1/5 - course 5 - event
* 1/6 - course 6 - event
* 1/7 - course 7 - event
* 1/8 - course 8 - event

* 1/9,2/9 - down up in all courses﻿
