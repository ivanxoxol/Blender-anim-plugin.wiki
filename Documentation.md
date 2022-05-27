### Let's take a look at our code and discuss some backend processes!

***

`import cv2` 
> Use it to work with media files<br>

`import numpy as np` 
> Working with lists<br>

`import mediapipe as mp` 
> The root of our project along with bpy, which we will talk about later. Thanks to mediapipe, we can build landmarks and get their coordinates<br>

`import pathlib`<br>
`from pathlib import Path`<br>

> Used for directories<br>

`import csv` 
> Working with csv-files<br>

`import bpy` 
> A special Blender library, which is created for the interaction of the Blender core. The Blender API contains all the interface elements and allows you to manipulate objects at the software level.
***
### How coordinates are recorded

We use `class ANIM_OT_ChooseVideoFile(Operator, ImportHelper)`:
```
        num_coords = 33
        landmarks = ["fps"]
        for val in range(1, num_coords + 1):
            landmarks += [  'x{}'.format(val),
                            'y{}'.format(val),
                            'z{}'.format(val)   ]

        csv_path = Path.cwd().parents[0] / "Blender-anim-plugin" / "data" / "coords.csv"

        with open(csv_path, mode='w', newline='') as f:
            csv_writer = csv.writer(f, delimiter=',',
                                    quotechar='"',
                                    quoting=csv.QUOTE_MINIMAL)
            csv_writer.writerow(landmarks)
```
> Forming a header for our file
```
        with mp_holistic.Holistic(  min_detection_confidence=0.5,
                                    min_tracking_confidence=0.5   ) as holistic:
```
> Starting to work with mediapipe
```
            while cap.isOpened():

                # Check the video stream
                ret, frame = cap.read()
                if not ret:
                    print("Ignoring empty camera frame.")
                    break
```
> Open the video in the specified directory and if there is no video/closed, exit the algorithm
```
                mp_drawing.draw_landmarks(image, results.pose_landmarks,
                                            mp_holistic.POSE_CONNECTIONS,
                                            mp_drawing.DrawingSpec( color=(166, 83, 147),
                                                                    thickness=2,
                                                                    circle_radius=4 ),
                                            mp_drawing.DrawingSpec( color=(92, 28, 78),
                                                                    thickness=2,
                                                                    circle_radius=2 ))
```
> Discovering the pose
```
                h, w, c = frame.shape
```
> Here we get the coordinates that have not yet been processed by our cycle
```
                try:
                    pose = results.pose_landmarks.landmark
                except AttributeError:
                    continue
```
> In the absence of a pose, we just continue to wait for it
```
                pose_row = [fps]
                pose_row += list(np.array([[int(w / 10 - (landmark.x * w) / 10),
                                            int(h / 10 - (landmark.y * h) / 10),
                                            int(c / 10 - (landmark.z * c) / 10)]
                                                            for landmark in pose]).flatten())
```
> We perform calculations of coordinates and scale them
```
                if i == 1:
                    pose_row_before = pose_row.copy()
                else:
                    for j in range(1, len(pose_row), 3):
                        pose_row[j] = int(smooth_fact * pose_row[j] + (1 - smooth_fact) * pose_row_before[j])
                    pose_row_before = pose_row.copy()
```
> Here we use [exponential smoothing](https://en.wikipedia.org/wiki/Exponential_smoothing) of the time series to eliminate noise. The smoothing factor is 0.9

Save the file and give the work to the blender api📦 
***
### Blender's work
```
class ANIM_OT_SetAnimationCoordinates(Operator):

    bl_idname = "anim.set_anim_coords"
    bl_label = "Set Animation Keys"
    
    def execute(self, context):
        """Add Cubes and run Set Animation Coordinates Operator"""

        for j in range(33):
            obj_name = 'Cube.' + '0' * (3 - len(str(j))) + str(j)
            bpy.data.objects[obj_name].animation_data_clear()

        bpy.ops.object.all_coord()
```
> By pressing the button, the keyframes of our objects are reset and our main operator is launched
```
class ANIM_OT_Move_obj(Operator):
    bl_idname = 'object.all_coord'
    bl_label = 'Storing Coordinates'
```
> The Move_obj class performs the function of an object movement operator. Inherited from the Operator class in Blender. Methods: execute — the main method
```      
    def execute(self, context):
```
> The arguments "self" and "context" are accepted as input. The method takes coordinates from the file "coords.csv". Error handler: IndexError — if there are no more coordinates for the object, just continue
```
        with open(csv_path, newline='', encoding='utf-8') as csvfile:
            reader = csv.reader(csvfile)
            all_point = []
            for row in reader:
                if row[0] in 'fps':
                    continue
                fps_rate = int(row[0])
                row.pop(0)
                point = []
                for i in range(0, len(row), 3):
                    point.append([int(row[i]), int(row[i + 2]), int(row[i + 1])])
                all_point.append(point.copy())
```
> In the operator's method, we read the file and split it into convenient coordinate cells according to the sequence number of the frame. The all_points variable is a large list with several levels of attachment.

```
        for fr in range(len(all_point)):
            for j in range(33):
                obj_name = 'Cube.' + '0' * (3 - len(str(j))) + str(j)
                for i in range(3):
                    bpy.data.objects[obj_name].location[i] = all_point[fr][j][i]
                bpy.data.objects[obj_name].keyframe_insert(data_path="location", frame=fr)
```
> We animate our cubes and arrange key frames for their further correction and use!



_This is where the main part of the backend ended. You're great._