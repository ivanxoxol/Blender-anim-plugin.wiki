### Let's take a look at our code and discuss some backend processes!

***

`import cv2` 
> use it to work with media files<br>

`import numpy as np` 
> working with lists<br>

`import mediapipe as mp` 
> the root of our project along with bpy, which we will talk about later. Thanks to mediapipe, we can build landmarks and get their coordinates<br>

`import pathlib`<br>
`from pathlib import Path`<br>

> used for directories<br>

`import csv` 
> working with csv-files<br><br>

`import bpy` 
> A special Blender library, which is created for the interaction of the Blender core. The Blender API contains all the interface elements and allows you to manipulate objects at the software level.
***
**How coordinates are recorded**
```
num_coords = 33
landmarks = ["fps"]
for val in range(1, num_coords + 1):
    landmarks += ['x{}'.format(val),
                  'y{}'.format(val),
                  'z{}'.format(val)]
with open('coords.csv', mode='w', newline='') as f:
    csv_writer = csv.writer(f, delimiter=',',
                            quotechar='"',
                            quoting=csv.QUOTE_MINIMAL)
    csv_writer.writerow(landmarks)
```
> forming a header for our file
