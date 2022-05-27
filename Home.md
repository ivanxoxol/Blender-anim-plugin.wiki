# Welcome to the Blender-anim-plugin wiki!
> This project was inspired by programming at ITMO University.

> [Documentation](https://github.com/ivanxoxol/Blender-anim-plugin/wiki/Documentation)

Have you ever wondered how a person's poses are read and transferred to programs? If you are a programmer (and you are a programmer, otherwise why are you sitting on a github), then perhaps you are really interested in this implementation.

## Key frames and rigging
Initially, we really wanted to make a full-fledged rig of the character: with the addition of bones and a model, but we realized that now it's too difficult for us. And in general, this is our first project! But we think we have done a great work.

### What is rigging? 
By clicking on the first link, we understood the basic definition of rigging. It is simply a dependence of the location of the elements relative to each other, and the management of the elements of the skeleton is easier than each individual control of a particle of the body. And now we have no qualms about abandoning bone algorithms and simplifying development!

## How does it work?
<p align="center">
<img src="https://github.com/ivanxoxol/Blender-anim-plugin/blob/main/for%20readme/presentation.gif" width="40%"></p>
Our task was to transfer the human skeleton from the video to the 3D animation program «Blender». The basics of the algorithm are mediapipe and opencv, thanks to which it is possible to recognize the coordinates of the skeleton points and record them in a separate csv file.
Why csv and not json? We just thought it would be more convenient.

The user starts the Blender, installs our addon, selects a video, and watches the cubes dance on his scene.
After generating the csv file, the Blender API starts working:
1. We have written a special blender class, during initialization of which the Blender API takes out our csv file and places the dots according to the current frame. Don't worry, the fps in the video will match the fps in the Blender Scene, we've taken care of that :)
2. There is a frame change handler in the Blender. It is an empty list to which you can add any functions. The function is passed without parentheses, because we need exactly the body of the function.

   The frame change handler allows us to run the function every time a frame is changed.
3. We add our operator class to the frame change handler list, after which the cubes start dancing. The cubes are moved until the lines in the csv file run out.
4. It is very important that the cubes dance until their last frame. This is done so that at the last frame, the frame change handler cleans up and does not move the cubes with its algorithms.
> upd: now everything works without a handler

   You may ask, does it make sense to play the animation only once? Look at the timeline! Now keyframes are installed on each cube and they can be adjusted and corrected as you like.
   * You can use our function not only once with one object. You can rename the cubes and put them in a separate collection, create new cubes in the main collection, and also run our algorithm. In this case, make sure that the names are «Cube.000», «Cube.001», ...,«Cube.032».

