## What is a crystal?

Crystals are three-dimensional repeating arrays of a given compositional unit, forming a “lattice” of that compositional unit. Depending on the way the crystal forms, units may be translated (slid side to side or up and down) and sometimes rotated (like a corkscrew, *not* like a symmetry operation) relative to each other. Different crystal forms are called “space groups”, which we’ll get into later. 
In protein crystallography, there are three compositional units of interest (and by “composition”, I mean, how many proteins, water molecules, ions, and ligands are present):
-	Asymmetric unit: The smallest portion of a protein structure which, when subjected to symmetry operations, can be used to devise the unit cell. Imagine that this is one knob’s worth of a lego block. 
-	Unit cell: This is the smallest unit of your crystal that can be repeated without symmetry operations to form the crystal. Imagine that this is the lego of the crystal. 
-	Biological unit: The “biologically relevant” protein organization. So if you have a protein that exists natively as a dimer and your crystal has the native dimer in it, that dimer and all the water molecules/ions/ligands that associate with it define the biological unit. This may be the same as the unit cell, but may also be different.

Let’s do a quick exercise to figure out how many proteins are in a crystal. Imagine that you have a crystal with the dimensions 500 nm x 200 nm x 10 nm, and your unit cell’s dimensions are 30.607 Å x 90.6 Å x 79.73 Å – assume rectangular prisms. There are 4 protein molecules per unit cell. How many particles are in your crystal? Compare that to a cryo-EM structure, which might have between 5x105 and 5x106 particles – what is the order of magnitude difference? 
