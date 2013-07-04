This page is a quick guide on how to start looking at existing setups, and also developing your own modules.

# Prerequisites - what i assume you know!
a) you have read the GETTING STARTED guide, through to the bottom!!
http://github.com/TheTechnobear/Eigenharp/wiki/CREATOR-GETTING-STARTED
b) you have read the FAQ
http://github.com/TheTechnobear/Eigenharp/wiki/CREATOR-FAQ
c) you have knowledge of belcanto
http://www.eigenlabs.com/wiki/2.0/The_EigenD_Reference/
http://www.eigenlabs.com/wiki/2.0/Introduction_to_EigenD/

# Lets get started
First step is to understand the basics...  
We will work thru the basic demo, to understand what is going on, I will take the pico as an example
but its the same for all devices

## Config files - conf/*
These files are used to tell Creator how to create a setup, basically what modules to use.  
Each line says which module to use, and the parameters to use... more on this later

## Modules - modules/*.bc
These are the building block.
IF you know belcanto then you can EASILY create a new module, they really are just belcanto scripts.
There are only 2 differences  
- They use variables rather than specific names e.g `%VAR1%` 
e.g.
normal belcanto script
`metronome hey start`
modules script
`%VAR1% hey start`
... we will see why in the example later...
- no header, e.g. Script name ... this is because this is only used when loaded via interpreter, we execute the code directly via bscript (another eigend utility)

