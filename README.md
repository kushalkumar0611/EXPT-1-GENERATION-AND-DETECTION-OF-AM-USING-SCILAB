# EXPT-1-GENERATION-AND-DETECTION-OF-AM-USING-SCILAB
Generation and detection of Amplitude Modulation (AM) using SCILAB. This experiment demonstrates the generation of AM signals by varying the carrier amplitude according to the message signal and the recovery of the original message signal using envelope detection. Includes simulation and waveform analysis.
# AIM: 
To generate and detect the amplitude modulation and demodulation using 
SCILAB and to calculate modulation index of AM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Modulation can be defined as the process by which the characteristics of carrier 
wave are varied in accordance with the modulating wave (signal). Modulation is 
performed in a transmitter by a circuit called a modulator. 
Need for modulation is as follows: 
 Avoid mixing of signals 
 Reduction in antenna height 
 long distance communication 
 Multiplexing 
 Improve the quality of reception 
 Ease of radiation. 
Amplitude Modulation is the process of changing the amplitude of a relatively high 
frequency carrier signal in proportion with the instantaneous value of the modulating 
signal. The output waveform contains all the frequencies that make up the AM signal and 
is used to transport the information through the system. Therefore the shape of the 
modulated wave is called the AM envelope. With no modulating signal the output 
waveform is simply the carrier signal. Coefficient of modulation is a term used to 
describe the amount of amplitude change present in an AM waveform. There are three 
degrees of modulation available based on value of modulation index. 
1) Under modulation : m<1, Em < Ec 
2) Critical modulation: m-1, Em = Ec 
3) Over modulation: m>1, Em > Ec 
Note: Keep all the switch faults in off position 
# Algorithm  
1. Define Parameters 
First, define the parameters for your signals: 
 Carrier frequency (fc) 
 Modulating signal frequency (fm) 
 Sampling frequency (Fs) 
 Duration of the signal (T) 
2.Create a time vector based on the sampling frequency and duration. 
3. Create Modulating Signal 
Define the modulating signal (message signal). 
4. Create Carrier Signal 
Define the carrier signal. 
5. Perform Amplitude Modulation 
Multiply the carrier signal by the modulating signal plus 1 (to ensure the modulation 
depth). 
6. Plot the Signals 
Visualize the modulating, carrier, and modulated signals. 
7. Demodulate the AM Signal 
To demodulate, you can use envelope detection. One way is to rectify the signal and then 
apply a low-pass filter.  
8. Plot the Demodulated Signal 
Visualize the demodulated signal. 
9. Compare Signals 
Compare the original modulating signal with the demodulated signal. 
PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file
# CODE
<img width="915" height="1280" alt="image" src="https://github.com/user-attachments/assets/b021493b-2e03-4d11-85c0-e607ad266b22" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/17e59bbc-0206-4048-8fa6-83c380431f47" />

# TABULATION
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/0af04605-44ee-402e-8856-c17fbe4459ef" />

# CALCULATION
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/628c4699-876f-4561-9451-be23d5d8ca9b" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/5c024f16-1d98-480f-9521-11ddbbc23b65" />

# MODEL GRAPH 
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/54437d9c-e758-4d5f-8362-1b34278bbfde" />

# RESULT
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/0f46fa6b-15da-4dd5-8efb-edb6e8d61fef" />



