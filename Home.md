The HOG (Histogram of Oriented Gradients) descriptor, that is used here is a powerful technique used in computer vision to extract features from images and is often used to train object detectors. Many state-of-the-art CNN based algorithms are used currently for object detection like Faster RCNN and YOLO, but those algorithms are resource intensive and can be difficult to deploy in a constrained environment like real-time object detection in autonomous vehicles. 

One key difference between HOG + SVM and YOLO is that HOG + SVM uses a hand-crafted feature descriptor (HOG) and a linear classifier (SVM) to detect objects, whereas YOLO uses CNN to learn to detect objects directly from the raw pixel data. This means that YOLO can learn more complex object shapes and appearances than HOG + SVM, but it also requires more data and computational resources to train. Additionally, YOLO is generally faster than HOG + SVM at detecting objects in images and videos, but it may be less accurate in some cases.

My algorithm obtained the results as shown below:

![HOG](https://user-images.githubusercontent.com/101677626/210284595-3aeeb958-06fb-46f7-952c-0dee6e899dba.jpg)
