added a few command line options, to support the creation of valid scripts for use with eigencommander etc (rather than bscript).

Usage: 
    createsetup.sh [-hd] [-S script name] [-F ouput file] [-D description] [DEVICE] [CONFIG]
    -h help
    -d debug
    -S create script, called name
    -F output script or debug to file
    -D description to be used for script file
    device = pico|tau|alpha
    configuration file to use

example:
    ./bin/createsetup.sh -S "pico osc pad" -D "a script to add the osc pad to the pico factory setup" -F ~/Library/Eigenlabs/Scripts/picooscpad.bc  pico conf/pico/oscpaddemo.conf 

idea is to make it easier to create scripts we want to hand out to others, who dont use creator.
enjoy