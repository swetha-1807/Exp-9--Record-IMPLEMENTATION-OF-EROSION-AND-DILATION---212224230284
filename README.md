# Exp-9--Record-IMPLEMENTATION-OF-EROSION-AND-DILATION---212224230284

## NAME: SWETHA K
## REG NO: 212224230284

### Aim
To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

### The program performs the following operations:

Image Erosion
Image Dilation

### Software Used

Anaconda – Python 3.7

Jupyter Notebook / VS Code

OpenCV (cv2)

NumPy

Matplotlib

### Algorithm
Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2:
Create a blank image using NumPy.

Step 3:
Insert text onto the image using OpenCV's text drawing function.

Step 4:
Display the original image.

Step 5:
Create a structuring element (kernel) of suitable size.

Step 6: Image Erosion
Apply the erosion operation using the created kernel.
Remove pixels from the boundaries of foreground objects.
Display the eroded image.

Step 7: Image Dilation
Apply the dilation operation using the same kernel.
Add pixels to the boundaries of foreground objects.
Display the dilated image.

Step 8:
Compare the original, eroded, and dilated images.

### Program

Developed By

Name: SWETHA K

Register No: 212224230284

```

import cv2
import numpy as np
import matplotlib.pyplot as plt
image = np.zeros((500, 500, 3), dtype=np.uint8)
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'SWETHA K', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  
plt.title("Input Image with Text")
plt.axis('off')
kernel = np.ones((3, 3), np.uint8)
eroded_image = cv2.erode(image, kernel, iterations=1)
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  
plt.title("Eroded Image")
plt.axis('off')
dilated_image = cv2.dilate(image, kernel, iterations=1)
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  
plt.title("Dilated Image")
plt.axis('off')

```

### Output

### Original Image


<img width="650" height="457" alt="image" src="https://github.com/user-attachments/assets/d4858046-a61b-4df4-9539-f8f041373f67" />


### Erosion

<img width="772" height="473" alt="image" src="https://github.com/user-attachments/assets/2e9c5325-5dbf-4957-aea6-6fa92b0213e0" />


### Dilation

<img width="716" height="475" alt="image" src="https://github.com/user-attachments/assets/f4eb2bf0-ea20-4d74-9c77-1d8d183111f9" />


### Result
Thus, the morphological operations Erosion and Dilation are successfully implemented using OpenCV.


