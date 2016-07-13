The algorithm used for the simulation of the jiggle bones is based on the position based dynamics algorithm (view http://matthias-mueller-fischer.ch/publications/posBasedDyn.pdf)
so it have the same limitations and advantages.

The  elements that defines the behavior of a jiggle bone are the constraints, in the current addon there are three constraints: 

* length constraint: force the bone to its original length.
* shape constraint: force the the bone to its initial matrix relative to the parent.
* volume constraint: if you see the bone as a skewed cylinder with basis on the parent this constraint will force the skewed cylinder to its original volume.

The constraints just have a parameter, the constraint constant, as in position based dynamics this constants are dependent on the time step (the inverse of the frames per second), so if you change your scene's frame rate the simulation behavior will change also.
 
When treating with long chains of bones there will be many competing constraints so one will invalidate the other, this incurs in errors on the simulation, to reduce these errors just increase the number of iterations (20 iterations work fine to me most of the time)
 