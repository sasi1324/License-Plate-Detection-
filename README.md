# License-Plate-Detection

## Aim:
To detect and count coins in an image using Python and OpenCV by applying image processing techniques such as grayscale conversion, Gaussian Blur, Canny Edge Detection and contour detection.

## Algorithm:

**Step 1:**

Import the required libraries: OpenCV, NumPy and Matplotlib.

**Step 2:**

Load the input coin image using cv2.imread().

**Step 3:**

Convert the original image into a grayscale image.

**Step 4:**

Apply Gaussian Blur to remove noise and smooth the image.

**Step 5:**

Apply Canny Edge Detection to identify the coin boundaries.

**Step 6:**

Find the contours using cv2.findContours().

**Step 7:**

Calculate the area of each contour and remove small unwanted contours.

**Step 8:**

Detect coins using the minimum enclosing circle.

**Step 9:**

Draw green circles around the detected coins and display their numbers.

**Step 10:**

Count the total number of detected coins.

**Step 11:**

Display the original image, grayscale image, blurred image, edge image and final detected image using Matplotlib.

---

## Program:

### Developed By
### Name : Sasinthara S

### Register Number : 212223110045

```
import cv2
import matplotlib.pyplot as plt
import urllib.request
xml_path = r"C:\Users\admin\OneDrive\Documents\7th sem\DIMP ex\workshop\haarcascade_russian_plate_number.xml"
url = "https://raw.githubusercontent.com/opencv/opencv/4.x/data/haarcascades/haarcascade_russian_plate_number.xml"
urllib.request.urlretrieve(url, xml_path)
img = cv2.imread(r"car1.png")
plate_cascade = cv2.CascadeClassifier(xml_path)
print("Image loaded:", img is not None)
print("Cascade loaded:", not plate_cascade.empty())
if img is not None and not plate_cascade.empty():
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    plates = plate_cascade.detectMultiScale(
        gray, scaleFactor=1.1, minNeighbors=4
    ) 
    result = img.copy()
    for (x, y, w, h) in plates:
        roi = result[y:y+h, x:x+w]
        result[y:y+h, x:x+w] = cv2.GaussianBlur(roi, (51, 51), 0)
    print("Total number plates detected:", len(plates))
    plt.figure(figsize=(10, 6))
    plt.imshow(cv2.cvtColor(result, cv2.COLOR_BGR2RGB))
    plt.title("Number Plate Detection and Blurring")
    plt.axis("off")
    plt.show()
```


---

## Output:

Image loaded: True

Cascade loaded: True

Total number plates detected: 2

<img width="795" height="488" alt="download" src="https://github.com/user-attachments/assets/b0b31eb8-9fba-4e43-afb2-e82d123f6f25" />

## Result:

Thus, license plate detection was successfully implemented using OpenCV and the Haar Cascade Classifier.

---


