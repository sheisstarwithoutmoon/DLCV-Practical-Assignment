Deep Learning for Computer Vision

Programming Assignment 1

Name: Vanya Awasthi
Roll Number: S20230010251
Year: 2027

-------------------------

Question 1: Hybrid Images

Input Images:
- uttower_left.JPG
- uttower_right.JPG

Parameters used for the final hybrid image:
- Kernel size: 11 x 11
- Sigma for left image: 3
- Sigma for right image: 3
- Low-frequency weight: 0.4
- High-frequency weight: 0.6

The low-frequency component is obtained from uttower_left.JPG.
The high-frequency component is obtained from uttower_right.JPG.

Observation:
A larger kernel was used with sigma = 3 because a 3 x 3 kernel
does not provide sufficient spatial support for the Gaussian.
Using an 11 x 11 kernel produces stronger smoothing and gives
a more noticeable hybrid effect.

The final hybrid images are saved as hybrid_0.4to0.6.png and hybrid_1to1.png.

-------------------------

Question 2: Edge Detection

Input Images:
- uttower_left.JPG
- uttower_right.JPG

Sigma used for Gaussian smoothing: 1

The edge detection pipeline consists of:
1. Converting the image to grayscale.
2. Applying Gaussian smoothing.
3. Computing x and y gradients using Sobel filters.
4. Computing gradient magnitude and orientation.
5. Applying Non-Maximum Suppression.

Observation:
Gaussian smoothing is applied before computing the gradients to
reduce noise and suppress spurious edges. The Sobel filters detect
intensity changes in the horizontal and vertical directions.
The gradient magnitude represents edge strength, while the gradient
orientation is used during Non-Maximum Suppression to thin the edges.

-------------------------

Question 3: Harris Corner Detection

Input Images:

- img1.png
- img2.png
- img3.jpeg

Although Harris cornerness is calculated as C = Det(H)-(k x (Tr(H))^2)
But as mentioned in assignment, we will be using C = Det(H) - k x (Tr(H))

Harris cornerness measure:

C = Det(H) - k x (Tr(H))

Initial value of k:

- k = 1/25 = 0.04

Other parameters:

- Kernel size: 3 x 3
- Sigma: 1
- Threshold ratio: 0.01
- Non-Maximum Suppression window size: 3 x 3

Detected corners using k = 0.04:

- Image 1: 18 corners
- Image 2: 67 corners
- Image 3: 39 corners

Effect of k:

Values of k from 0.02 to 0.04 were tested. The number of detected
corners remained unchanged for the tested values. Therefore,
k = 0.04 was used for the remaining experiments.

Eigenvalue-based cornerness:

C = λ1λ2 - k(λ1 + λ2)

Since:

- λ1λ2 = Det(H)
- λ1 + λ2 = Tr(H)

the two cornerness formulations are mathematically equivalent.

Small floating-point differences can occur because the eigenvalue
formulation explicitly computes the eigenvalues.

For the experiments, Images 1 and 3 produced the same detected
corner locations. For Image 2, the detected corner count differed
slightly between the two implementations (67 and 65), due to small
numerical differences near the threshold during thresholding and
Non-Maximum Suppression.

Time Efficiency:

The execution time of both implementations was measured multiple
times and the average execution time was considered to reduce
variation caused by the execution environment.

The determinant/trace formulation directly computes the determinant
and trace, while the eigenvalue formulation additionally computes
the two eigenvalues. Therefore, the determinant/trace formulation
requires fewer computational operations than explicitly computing
the eigenvalues.

For the current repeated measurements:

- Image 1: Determinant/Trace = 3.302802 s, Eigenvalue = 3.442003 s
- Image 2: Determinant/Trace = 4.313368 s, Eigenvalue = 4.989872 s
- Image 3: Determinant/Trace = 2.350391 s, Eigenvalue = 2.352303 s

The determinant/trace formulation was faster for all three images in
the current measurements. The difference was more noticeable for
Image 2, while the execution times for Image 3 were almost identical.
Small variations in execution time can occur due to the execution
environment and system load.

Overall, the determinant/trace formulation was computationally more
efficient in the measured experiments, while both formulations
produced nearly identical corner detection results.

-------------------------

SUBMISSION CONTENTS

- S20230010251Q_1.ipynb
- S20230010251Q_2.ipynb
- S20230010251Q_3.ipynb
- uttower_left.JPG
- uttower_right.JPG
- hybrid_1to1.png
- hybrid_0.4to0.6.png
- img1.png
- img2.png
- img3.jpeg
- README.md

All the outputs are present in the python notebooks.