# Image-Compressor
The Image Compressor is going to be used to apply the theoretical concepts learned in Linear Algebra. 


# Module 1: Images as Matrices

### Objective: 
- Understand how computers store pictures as grids of numbers.

### Key Topics:
- Grayscale images as 2D matrices (m × n pixels, values from 0 to 255).
- Color (RGB) images as 3D tensors (three stacked 2D matrices for Red, Green, and Blue).

### Hands-on Task: 
- Load a sample photo into Python, convert it to grayscale, print its matrix dimensions (shape), and inspect raw pixel values.



# Week 1: Grayscale Fundamentals & SVD Mechanics

## Days 1–2: Environment & Matrix Representation
- Focus: Set up your Python workspace (numpy, matplotlib, Pillow). Understand how pixel intensities map to 2D arrays (height × width) and data types (uint8 vs. float64).
- Deliverable: A script that reads a local image, converts it to grayscale, and outputs its exact dimensions and memory footprint in bytes.
- Self-Check: Confirm your pixel values sit strictly between 0 and 255 and that you know how to slice out a sub-region (crop) using standard matrix indexing.
