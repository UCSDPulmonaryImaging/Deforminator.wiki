# Welcome to the Deforminator wiki!

This wiki is/will be organized as follows: 
* About
* Using Deforminator_PIL
* Known bugs (READ THIS unless you like redoing work)
* Future plans

## About Deforminator_PIL

Deforminator_PIL is a matlab graphical user interface for deformable linear registration of MRI images, and was developed for use in lung MRI. The original algorithm and interface was developed by Tatsuya Arai, and has undergone a few revisions since its first incarnation. 

## Using Deforminator_PIL
### Keyboard Shortcuts
* numbers 1-0: loads saved patterns 1-10
* q, w, e, r, t: loads saved patterns 11-15
* s: save to file. Allow save to complete before pressing s again (or bad stuff may happen)
* z: load last pattern used
* x: load the initial pattern. Note that the initial pattern will be the default pattern if this is the first time registering the set of images. If you are continuing a previous registration save, the "initial" pattern is the pattern last saved to the file for this image
* k: save the current pattern to the next unused pattern spot
* backspace: replace the pattern number currently selected with a different pattern. For example, if you load up pattern 7, and then modify it and would like to save the new pattern 7, drag the anchor points to the desired location and hit backspace. Your modified pattern is now saved as pattern 7. Note that this does not effect images to which the original pattern 7 had been applied (that pattern is just not a hotkeyed favorite anymore)


<To Be Completed>