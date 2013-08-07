CreateLayout - version 0.1
(from G+ post)

after discussion about layouts, i decided it would be nice to have something to automatically create musical mappings for us as to do so manually is tedious!
so, ive created the layout creator, which ive added to 'creator' , as its useful for that as well... but remember you can use it on existing setups.
it can be used to create all but one setup in
http://fstrixner.de/files/EigenD/Eigenharp_Layouts_Comparison.pdf
and can be used to create many more :o) 
the ones in the above pdf, are included in the examples.txt included
as its part of creator, you  can find it in:
https://github.com/TheTechnobear/Eigenharp/tree/master/creator (bin/createlayout.sh)
supports:
- vertical, horizontal, block layouts
- ascending and descending  layouts
- custom increments e.g. increment in 3rd
- splits
- linear and non linear input mappings 
- any device -  all layouts, all devices!
basic command line: (see examples!!)
CreateLayout keygroup kgstartrow kgendrow kgrow kgcol blockrow blockcol courseoffset increment linear"
keygroup - keygroup to actions
kgstartrow - first row of input kg (used in splits, otherwise 1)
kgendrow - last row of input kg
kgrow - number of rows in output
kgcol - number of columns in output
blockrow - number of rows in block , IF 0 = horizontal layout
blockcol - number of cols in block, IF 0 = vertical layout
courseoffset = offset 
increment = note increment, negative = descending notes
linear - input kg is linear, all keys on one course i.e. 1, 1 - 1,120 
notes:
blockrow & blockcol - select between vertical, horizontal and block mode, depending on which values are 0 ( if neither then its block mode)
this uses a different strategy than previously, as it works purely on using course offsets and musical mappings. 
i.e. vertical mode - courses are columns, horizontal - courses are rows, block - blocks are a course.
to do:
- I will be optionally adding physically mappings, this is required for creator to generate keymaps.
- need to tidy up the script that calls the java app, its very basic at present 