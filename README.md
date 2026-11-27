## Record-IMPLEMENTATION-OF-OPENING-AND-CLOSING

## Aim:

To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

## The program performs the following operations:

* Morphological Opening
* Morphological Closing
* Software Used
* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

## Algorithm:

## Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

## Step 2:

Create or load an input image containing foreground objects.

## Step 3:

Display the original image.

## Step 4:

Create a structuring element (kernel) of suitable size.

## Step 5: Opening Operation:

* Apply the Opening operation using the structuring element.
* Opening consists of Erosion followed by Dilation.
* Remove small foreground noises while preserving the shape of larger objects.
* Display the opened image.

## Step 6: Closing Operation:

* Apply the Closing operation using the structuring element.
* Closing consists of Dilation followed by Erosion.
* Fill small holes and gaps within foreground objects.
* Display the closed image.

## Step 7:

Compare the original, opened, and closed images.


## Program:

## Developed by: LOGESHWARAN R

## Register Number: 212225040205

### Original Image:

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = np.zeros((500, 500, 3), dtype=np.uint8)
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Logeshwaran', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
```

```
kernel = np.ones((3, 3), np.uint8)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB)) 
plt.title("Input Image with Text")
plt.axis('off')
```

### Opening Operation:

```
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB)) 
plt.title("Opening Operation")
plt.axis('off')
```

### Closing Operation:

```
closing = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
plt.imshow(cv2.cvtColor(closing, cv2.COLOR_BGR2RGB))
plt.title("Closing")
plt.axis("off")
```

## OUTPUT:

## Original Image:

* The input image is displayed.
* The image serves as the source for morphological processing.

## Input Text With Image:

<img width="583" height="562" alt="Screenshot 2026-11-27 140832" src="https://github.com/user-attachments/assets/ad0c2d9f-7dee-4800-b2d2-fe48e25f465d" />


## Opening Operation:

* Original image is displayed.
* Opened image is displayed.
* Small foreground noise is removed.
* Thin protrusions and isolated pixels are eliminated.
* Object boundaries become smoother.

## Output:

<img width="605" height="566" alt="image" src="https://github.com/user-attachments/assets/f3659e34-7ca7-4608-a7bf-a7ea2ee83ba0" />


## Closing Operation:

* Original image is displayed.
* Closed image is displayed.
* Small holes and gaps inside objects are filled.
* Broken regions are connected.
* Object boundaries become more continuous.

## Output:

<img width="596" height="567" alt="image" src="https://github.com/user-attachments/assets/a122cd92-8fbf-4502-9f57-965d78c86fcc" />


## Applications:

## Opening:

* Noise removal in binary images.
* Separation of connected objects.
* Preprocessing for object detection.

## Closing:

* Filling small holes in objects.
* Connecting nearby components.
* Enhancing segmented regions.

## Advantages:

## Opening:

* Removes unwanted foreground noise.
* Preserves major object structures.
* Improves segmentation quality.

## Closing:

* Restores object continuity.
* Eliminates small background gaps.
* Improves object representation.

## Result:

Thus, the morphological operations Opening and Closing are successfully implemented using OpenCV.
