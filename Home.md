## 1.PDVocal: Towards Privacy-preserving Parkinson's Disease Early Detection using Passive Body Sounds in Daily Life

### Summary
Parkinson's Disease(PD) is the degenerative disorder of the central nervous system. There is no practical cure available and early detection and treatment is the only effective way to slow down its progression. However, early detection is difficult because it requires complicated sensors that are not accessible in daily life. Speech impairment presents from the early stages of the disease. Active speech sensing solutions cannot continuously assess the human condition. The problem with passive sensing is privacy as people will not allow monitoring of their phone conversation if privacy is not ensured. This paper presents a hypothesis that privacy-irrelevant non-speech body sounds contain PD biomarkers. This is because PD affects our vocal organs. This system leverages smartphones to extract non-speech sounds like breathing, sniffling, etc from the daily phone conversation. and transmit them to remote medical centers for monitoring. Basically, this is a privacy-preserving passive sensing system that studies the relationship between PD and non-speech body sounds.

Key Challenges: 1 Passive Sensing 2)Privacy-Preserving 3)Reliable Detection.

**Existing PD detection techniques:**
1. accelerometer-based wearable to extract balance abnormalities
2. Camera-based gait tracking
3. RF-based gait tracking
4. using the mic for analyzing voice

**SYSTEM**

1.PRIVACY-ISOLATION ZONE IN SMARTPHONE - To extract non-speech sounds from speech sounds, MobileNet is used. 

2.PD DETECTOR

2.1 _Data Representation to Augment Features_ - Since, non-speech body sounds are soft, low, and non-stationary, thus FFT cannot represent its time-domain features. So, divide the non-speech body sounds into several segments(200ms each and overlapping with 50%) and assuming the signal in each segment is stationary. Then, apply the Kaiser window function to maximize the magnitude resolution and the frequency resolution. Then, perform the operation of the FFT for each segment. Finally, all segments are formed into an image. (x-axis - time, y-axis - frequency and z-axis - amplitude of a particular frequency at a specific time).

2.2 _ParkinsonNet_
CNN requires a large dataset for training otherwise it will overfit. Therefore, residual architecture is used as it prevents overfitting because it does not contain extra fully connected layers and it contains batch normalization layers. Also, this has shortcut connections that help convergence. ParkinsonNet contains 1 input block,4 residual blocks, and 1 output block. Each residual block contains 2 convolutional layers, and the shortcut connection and pooling are adopted between the residual blocks. The shortcut connection helps connect high-level and low-level features, and pooling helps downsample the feature maps to reduce the spatial size of parameters.

3.PERFORMANCE OPTIMIZER

3.1 _Opportunistic Learning Knob_
Non-speech body sounds are usually soft and more easily corrupted by environmental factors than the voice. Opportunistic learning knob is designed to remove the outliers. It is observed that non-speech body sounds present lower power and a smaller variation in RMS but present a larger variation in PAR. The optimal thresholds of RMS and PAR are calculated using brute-force searching in the training. Then the data is filtered using these two thresholds.  These two thresholds update when the server progressively collects more data.

3.2 _Long-term Progression Tracking_
one prediction is generated for each non-speech body sound and majority voting is implemented.

**EVALUATION**

