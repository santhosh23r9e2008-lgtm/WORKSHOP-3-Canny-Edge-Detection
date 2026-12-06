# WORKSHOP-3-Canny-Edge-Detection

## Aim
To write a Python program using OpenCV to read an image and perform Gaussian Blur and Canny Edge Detection to identify edges in the image.

---

## 🛠️ Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (`cv2`)
- Matplotlib (`matplotlib.pyplot`)

---

## ⚙️ Algorithm

### Step 1:
Import the required libraries, OpenCV and Matplotlib.

### Step 2:
Read the input image in grayscale using `cv2.imread()` with `cv2.IMREAD_GRAYSCALE`.

### Step 3:
Apply Gaussian Blur to the image using `cv2.GaussianBlur()` with a kernel size of (5, 5) to reduce noise.

### Step 4:
Apply Canny Edge Detection using `cv2.Canny()` with lower and upper threshold values of 50 and 150.

### Step 5:
Create a figure using Matplotlib with two subplots.

### Step 6:
Display the original grayscale image and the detected edges using `plt.imshow()`.

### Step 7:
Add titles to both images, hide the axis using `plt.axis('off')`, and display the final output using `plt.show()`.

---

## 💻 Program

### Developed
### Name: SANTHOSH G

### Register No:212225100044

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread('image1.jpeg', cv2.IMREAD_GRAYSCALE)

blurred = cv2.GaussianBlur(img, (5, 5), 0)

edges = cv2.Canny(blurred, 50, 150)

plt.figure(figsize=(10, 5))

plt.subplot(121), plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')

plt.subplot(122), plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')

plt.show()
```

---

## Output

### i) Original Grayscale Image
The input image (`dk_pic.jpg`) is loaded and displayed in grayscale.

### ii) Gaussian Blur
The Gaussian Blur filter is applied to reduce noise and smooth the image before edge detection.

### iii) Canny Edge Detection
The Canny Edge Detection algorithm identifies the edges and boundaries present in the image.

### iv) Final Visualization
The original grayscale image and detected edges are displayed side by side using Matplotlib.



<img width="548" height="266" alt="image" src="https://github.com/user-attachments/assets/8100261f-e4ee-4c45-a741-03988525765c" />



---

## Result

Thus, the input image is successfully processed using OpenCV. Gaussian Blur is applied to reduce noise, and Canny Edge Detection is performed to identify the edges in the image. The original image and detected edges are successfully displayed using Matplotlib.
