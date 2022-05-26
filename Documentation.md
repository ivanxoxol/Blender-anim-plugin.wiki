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
```
with mp_holistic.Holistic(min_detection_confidence=0.5,
                          min_tracking_confidence=0.5) as holistic:
```
> starting to work with mediapipe
```
    while cap.isOpened():

        # Check the video stream
        ret, frame = cap.read()
        if not ret:
            print("Ignoring empty camera frame.")
            break
```
> open the video in the specified directory and if there is no video/closed, exit the algorithm
```
        mp_drawing.draw_landmarks(image, results.pose_landmarks,
                                  mp_holistic.POSE_CONNECTIONS,
                                  mp_drawing.DrawingSpec(color=(166, 83, 147),
                                                         thickness=2,
                                                         circle_radius=4),
                                  mp_drawing.DrawingSpec(color=(92, 28, 78),
                                                         thickness=2,
                                                         circle_radius=2))
```
> discovering the pose
```
        h, w, c = frame.shape
```
> here we get the coordinates that have not yet been processed by our cycle
```
        try:
            pose = results.pose_landmarks.landmark
        except AttributeError:
            continue
```
> in the absence of a pose, we just continue to wait for it
```
        pose_row = [fps]
        pose_row += list(np.array([[int(w / 10 - (landmark.x * w) / 10),
                                    int(h / 10 - (landmark.y * h) / 10),
                                    int(c / 10 - (landmark.z * c) / 10)]
                                   for landmark in pose]).flatten())
```
> we perform calculations of coordinates and scale them
```
        if i == 1:
            pose_row_before = pose_row.copy()
        else:
            for j in range(1, len(pose_row), 3):
                pose_row[j] = int(smooth_fact * pose_row[j] + (1 - smooth_fact) * pose_row_before[j])
            pose_row_before = pose_row.copy()
```
> here we use [exponential smoothing](https://en.wikipedia.org/wiki/Exponential_smoothing) of the time series to eliminate noise. The smoothing factor is 0.9

Save the file and give the work to the blender api📦 
***
**Blender's work**
