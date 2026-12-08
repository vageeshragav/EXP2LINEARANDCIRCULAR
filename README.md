# EXPERIMENT 2: PERFORM LINEAR AND CIRCULAR CONVOLUTION

## AIM

To perform Linear Convolution and Circular Convolution of two given discrete-time sequences using SCILAB.

## APPARATUS REQUIRED

- Personal Computer (PC)
- SCILAB software

## THEORY

### 1. Linear Convolution

Linear convolution is used to determine the output of a Linear Time-Invariant (LTI) system when the input signal and impulse response are given.

The mathematical expression is:

\[
y(n)=x(n)*h(n)
\]

\[
y(n)=\sum_{k=-\infty}^{\infty}x(k)h(n-k)
\]

The length of the linear convolution output is:

\[
L=N+M-1
\]

Where:
- N = Length of the first sequence
- M = Length of the second sequence
- L = Length of the output sequence

### 2. Circular Convolution

Circular convolution is used in Digital Signal Processing to calculate the convolution of two finite-length sequences using periodic extension.

The mathematical expression is:

\[
y(n)=\sum_{k=0}^{N-1}x(k)h((n-k))_N
\]

Circular convolution can be computed using the Discrete Fourier Transform (DFT).

\[
y(n)=IDFT[X(k)\times H(k)]
\]

## PROGRAM

```scilab
clc;
clear;
close;

// Input sequences
x = [1 2 3 4];
h = [1 2 1 2];

// Linear Convolution
y_linear = convol(x,h);

// Circular Convolution
N = max(length(x),length(h));

// Zero padding
x1 = [x zeros(1,N-length(x))];
h1 = [h zeros(1,N-length(h))];

// Circular convolution using FFT
X = fft(x1);
H = fft(h1);

y_circular = real(ifft(X.*H));

// Display results
disp("First Input Sequence:");
disp(x);

disp("Second Input Sequence:");
disp(h);

disp("Linear Convolution:");
disp(y_linear);

disp("Circular Convolution:");
disp(y_circular);

// Plot results
scf(1);

subplot(2,1,1);
plot2d3(0:length(y_linear)-1,y_linear);
xlabel("Sample Index");
ylabel("Amplitude");
title("Linear Convolution");
xgrid();

subplot(2,1,2);
plot2d3(0:N-1,y_circular);
xlabel("Sample Index");
ylabel("Amplitude");
title("Circular Convolution");
xgrid();
```

## INPUT

**First Sequence:**

\[
x(n)=[1,2,3,4]
\]

**Second Sequence:**

\[
h(n)=[1,2,1,2]
\]

## OUTPUT

### Linear Convolution

\[
y(n)=[1,4,8,14,13,10,8]
\]

### Circular Convolution

\[
y(n)=[14,14,16,20]
\]

### Graphical Output

The following graphs are obtained:

1. Linear Convolution output.
 <img width="1535" height="793" alt="image" src="https://github.com/user-attachments/assets/ecb8b9c3-cf57-4c96-bbff-55085c218227" />


## RESULT

Thus, Linear Convolution and Circular Convolution of the given discrete-time sequences were successfully performed using SCILAB. The output sequences and their graphical representations were obtained and verified.

