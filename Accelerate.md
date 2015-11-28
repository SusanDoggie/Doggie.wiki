# Introduction

Accelerate framework is a collection of efficient functions which used for vector and matrix arithmetic, fourier transforms, convolution and digital signal processing. All of function are not using any external memory except dispatch functions, which would perform tasks with a global thread pool.

WARNING: Most of function access memory directly with unsafe pointer. Which should consider wrapping function.

# Basic Arithmetic
# Matrix
# Memory
# Conversion
# Fast Fourier Transform
# Convolution
# Number Theoretic Transform
# Digital Signal Processing
# Benchmark

Half length real to complex Radix 2 Cooley-Tukey (time in second):

Log(n) | vDSP(vDSP_fft_zropD) | Doggie(HalfRadix2CooleyTukey)
----- | ----- | -----
2 | 8e-07 | 5e-07
3 | 9e-07 | 9e-07
4 | 9e-07 | 5e-07
5 | 7e-07 | 9e-07
6 | 9e-07 | 1.3e-06
7 | 1e-06 | 2.2e-06
8 | 1.5e-06 | 4.3e-06
9 | 2.6e-06 | 8.9e-06
10 | 4.7e-06 | 1.84e-05
11 | 1.13e-05 | 3.89e-05
12 | 2.3e-05 | 8.41e-05
13 | 5.63e-05 | 0.000179
14 | 0.000121 | 0.0003829
15 | 0.0002964 | 0.0008038
16 | 0.0007503 | 0.0018305
17 | 0.0013825 | 0.0037203
18 | 0.0049216 | 0.0101282
19 | 0.0222736 | 0.0260269
20 | 0.0542149 | 0.0558044

Full length real to complex Radix 2 Cooley-Tukey (time in second):

Log(n) | Doggie(Radix2CooleyTukey)
----- | -----
2 | 5e-07
3 | 5e-07
4 | 7e-07
5 | 1.2e-06
6 | 1.8e-06
7 | 2.2e-06
8 | 4.7e-06
9 | 8.8e-06
10 | 1.86e-05
11 | 4.18e-05
12 | 8.54e-05
13 | 0.0001802
14 | 0.0003825
15 | 0.0007956
16 | 0.0016818
17 | 0.0041209
18 | 0.0110208
19 | 0.0278754
20 | 0.0596883