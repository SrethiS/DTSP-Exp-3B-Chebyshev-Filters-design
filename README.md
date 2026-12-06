# EXP 3B: IIR-CHEBYSHEV-FITER-DESIGN

## AIM: 

 To design an IIR Chebyshev filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): 

clc;

clear;

close;


Fs = 1000;  

Fc = 100;    

N = 5;        

Rp = 0.2;      


Wc = Fc/Fs;


Hz = iir(N, "lp", "cheb1", [Wc, 0], [Rp, 0]);

[H, f] = frmag(Hz, 512);


plot(f, 20*log10(abs(H)));

xlabel("Normalized Frequency");

ylabel("Magnitude (dB)");

title("IIR Chebyshev Type-I Low Pass Filter");

xgrid();

## PROGRAM (HPF): 

clc;

clear;

close;


Fs = 1000;  

Fc = 200;   

N = 5;   

Rp = 0.2;       

Wc = Fc/Fs;


Hz = iir(N, "hp", "cheb1", [Wc, 0], [Rp, 0]);


[H, f] = frmag(Hz, 512);


plot(f, 20*log10(abs(H)));

xlabel("Normalized Frequency");

ylabel("Magnitude (dB)");

title("IIR Chebyshev Type-I High Pass Filter");

xgrid();

## PROGRAM (BPF):

clc;

clear;

close;

Fs = 1000;       // Sampling frequency

Fc1 = 200;       // Lower cut-off frequency

Fc2 = 400;       // Upper cut-off frequency

N = 5;           // Filter order

Rp = 0.2;        // Passband ripple in dB


Wc1 = Fc1/Fs;

Wc2 = Fc2/Fs;


Hz = iir(N, "bp", "cheb1", [Wc1, Wc2], [Rp, 0]);

[H, f] = frmag(Hz, 512);

plot(f, 20*log10(abs(H)));

xlabel("Normalized Frequency");

ylabel("Magnitude (dB)");

title("IIR Chebyshev Type-I Band Pass Filter");

xgrid();

## PROGRAM (BSF): 

clc;

clear;

close;

Fs = 1000;       // Sampling frequency

Fc1 = 200;       // Lower stopband frequency

Fc2 = 400;       // Upper stopband frequency

N = 5;           // Filter order

Rp = 0.2;        // Passband ripple in dB

Wc1 = Fc1/Fs;

Wc2 = Fc2/Fs;

Hz = iir(N, "sb", "cheb1", [Wc1, Wc2], [Rp, 0]);



[H, f] = frmag(Hz, 512);


// Plot frequency response

plot(f, 20*log10(abs(H)));

xlabel("Normalized Frequency");

ylabel("Magnitude (dB)");

title("IIR Chebyshev Type-I Band Stop Filter");

xgrid();

## OUTPUT (LPF) : 

<img width="1908" height="1013" alt="image" src="https://github.com/user-attachments/assets/e279a880-c6cb-4fd5-be99-dbd2122be571" />


## OUTPUT (HPF) :

<img width="1908" height="1007" alt="image" src="https://github.com/user-attachments/assets/dd49a1bc-3790-49dc-a006-7aebea0675f7" />


## OUTPUT (BPF) :

<img width="1905" height="1011" alt="image" src="https://github.com/user-attachments/assets/916b021c-9134-402b-bcf5-6a7b3a90a10c" />


## OUTPUT (BSF) : 

<img width="1908" height="1011" alt="image" src="https://github.com/user-attachments/assets/03b6af1d-dc51-488c-ace8-27f4fa7ae131" />

**RESULT**:
Thus, The IIR Chebyshev Filters has been designed using SCILAB .


## RESULT: 
