# Ex.No:9-IMPLEMENTATION OF EROSION AND DILATION

## AIM :
To implement morphological image processing operations such as Erosion and Dilation using Python and OpenCV.

### Developed By : SUJITH A
### Register Number : 212224230278

## PROCEDURE :
* Open Jupyter Notebook and import the required libraries: OpenCV, NumPy, and Matplotlib.
* Create a blank image using NumPy.
* Add text to the image using the cv2.putText() function.
* Display the input image using Matplotlib.
* Create a 3×3 square kernel using NumPy.
* Apply Erosion using the cv2.erode() function to shrink the text.
* Display the eroded image.
* Apply Dilation using the cv2.dilate() function to expand the text.
* Display the dilated image and compare the results.

## PROGRAM :
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'SUJITH A', (150, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('on')
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)
# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('on')
# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)
# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('on')
```

## OUTPUT :
### Input image with text
<img width="426" height="434" alt="download" src="https://github.com/user-attachments/assets/e5c6888a-580a-478e-bab5-5d38b7a49cb3" />

### Eroded Image
<img width="426" height="434" alt="download" src="https://github.com/user-attachments/assets/7843ace0-e573-4e2d-ac58-5fbd6b646b1c" />

### Dilated Image
<img width="426" height="434" alt="download" src="https://github.com/user-attachments/assets/136a4f3b-9caf-4ffe-b878-48b51b506da3" />

## RESULT :
Thus, the morphological image processing operations Erosion and Dilation were successfully implemented using Python and OpenCV, and the output images were displayed.
