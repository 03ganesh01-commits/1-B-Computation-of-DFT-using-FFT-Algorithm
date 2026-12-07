<img width="1440" height="2560" alt="image" src="https://github.com/user-attachments/assets/2c374f98-11fb-4834-a9a2-cd9d3149e50e" /># EXPT 1b: Computation-of-DFT-using-FFT-ALGORITHM

## AIM
To perform and verify DFT using FFT-ALGORITHM by SCILAB.
## APPARATUS REQUIRED
PC installed with SCILAB
## PROGRAM 
### DFT FFT-ALGORITHM
 clc; clear; close;

// Input sequence xn = [1 2 3 4 4 3 2 1];

// Time index n1 = 0:1:length(xn)-1;

// Plot input sequence subplot(3,1,1); plot2d3(n1, xn); xlabel('Time n'); ylabel('Amplitude xn'); title('Input Sequence');

// DFT calculation j = sqrt(-1); N = length(xn); Xk = zeros(1, N);

for k = 0:N-1 for n = 0:N-1 Xk(k+1) = Xk(k+1) + xn(n+1) * exp((-j2%pikn)/N); end end

// Display DFT output disp('DFT Output:'); disp(Xk);

// Frequency index K1 = 0:1:length(Xk)-1;

// Magnitude spectrum magnitude = abs(Xk);

subplot(3,1,2); plot2d3(K1, magnitude); xlabel('Frequency (k)'); ylabel('Magnitude'); title('Magnitude Spectrum');

// Phase spectrum phase = atan(imag(Xk), real(Xk));

subplot(3,1,3); plot2d3(K1, phase); xlabel('Frequency (k)'); ylabel('Phase (Radians)'); title('Phase Spectrum');

### CALCULATIONS:
<img width="1440" height="2560" alt="image" src="https://github.com/user-attachments/assets/dac4a841-3ce3-4de0-b1fa-55544c4200b4" />







  
### SAMPLE OUTPUT:
<img width="2560" height="2097" alt="WhatsApp Image 2026-12-07 at 9 05 47 PM" src="https://github.com/user-attachments/assets/e005b7c7-ef09-47e7-bded-f7718b7fce23" />




## RESULT:
Thus,  DFT using FFT-ALGORITHM for two given sequences were performed and its result was verified.

