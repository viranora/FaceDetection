<img width="512" height="512" alt="image" src="https://github.com/user-attachments/assets/3e431bbc-c344-47f5-aed9-45354e488223" />

# 📄 Face Detection with OpenCV

This project is a computer vision application that automatically detects human faces in images using **Python** and the **OpenCV** library. The project is designed to run in the **Google Colab** environment and utilizes the Haar Cascade classifier.

## 🚀 Features

* **Image Processing:** Processes images fetched via URLs.
* **Grayscale Conversion:** Converts images to grayscale for performance optimization.
* **Face Detection:** Identifies face coordinates using the `haarcascade_frontalface_default.xml` model.
* **Visualization:** Draws clear bounding boxes around detected faces and displays the result.

## 🛠️ Technologies Used

* **Python 3.x**
* **OpenCV (cv2):** For computer vision algorithms.
* **NumPy:** For numerical computations and array operations.
* **Google Colab Patches:** To correctly display images (`cv2_imshow`) within the Colab environment.
* **Urllib:** To download image and model files from the web.

## 📂 Installation and Usage

This project is optimized to run on Google Colab. If you wish to run it on a local machine, you will need to replace `cv2_imshow` with the standard `cv2.imshow` function.

### Google Colab Steps:

1.  Open the project in Google Colab.
2.  Ensure necessary libraries are installed (OpenCV is usually pre-installed in Colab).
3.  Run the cells in order:
    * Import libraries.
    * Download the required `.xml` model and test image.
    * Process the image and view the result.

### by sema
