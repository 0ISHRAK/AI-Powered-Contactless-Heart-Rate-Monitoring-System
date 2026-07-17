Health Care Science




    ORIGINAL ARTICLE



A Deep Neural Network Based on Two‐Stage Training for
Estimating Heart Rate Variability From Camera Videos
Lan Lan1         | Jin Yin2,3 | Haohan Zhang4 | Hua Jiang5 | Rui Qin6 | Xia Zhao7 | Yu Zhang8 | Yilong Wang9 | Jiajun Qiu2,3
1
 Information Management and Data Center, Beijing Tiantan Hospital, Capital Medical University, Beijing, China | 2West China Biomedical Big Data Center,
West China Hospital, Sichuan University, Chengdu, China | 3Med‐X Center for Informatics, Sichuan University, Chengdu, China | 4West China Hospital,
Sichuan University, Chengdu, China | 5Department of Rehabilitation Medicine, Key Laboratory of Rehabilitation Medicine in Sichuan Province, West China
Hospital, Sichuan University, Chengdu, China | 6Research and Development Department, Zhenshu Xiangcheng (Chengdu) Technology Co. Ltd., Chengdu,
China | 7Guanghua School of Management, Peking University, Beijing, China | 8School of Management, Zhengzhou College of Finance and Economics,
Zhengzhou, China | 9Department of Neurology, Beijing Tiantan Hospital, Capital Medical University, Beijing, China


Correspondence: Yilong Wang (yilong528@aliyun.com) | Jiajun Qiu (qiujiajun@wchscu.cn)

Received: 27 April 2025 | Revised: 9 June 2025 | Accepted: 11 June 2025

Funding: National Natural Science Foundation of China, Grant/Award Number: 72204169; Department of Science and Technology of Sichuan Province,
Grant/Award Number: 2021YFS0393

Keywords: camera | cardiovascular disease | deep learning | heart rate variability | pretraining


    ABSTRACT
    Background: Studies have shown that heart rate variability (HRV) is a predictor of the prognosis of cardiovascular diseases.
    Contact heartbeat monitoring equipment is widely used, especially in hospitals, and benefits from the rapidity and accuracy of
    the detection of physiological health indicators. However, long‐term contact with equipment has many adverse effects. The
    purpose of this study was to improve the accuracy of HRV detection via noncontact equipment, thus enabling HRV to be
    assessed in various scenarios.
    Methods: A novel deep learning approach was proposed for measuring heartbeats through camera videos. First, we performed
    facial segmentation and divided the face into 16 grid cells with different light balance scores. After the trend is filtered by the
    Hamming window, a transformer‐based neural network is used to further filter the signal. Finally, heart rate (HR) and HRV are
    estimated.
    Results: We used 1 million synthetic data points for pretraining and a public dataset in combination with a dataset that we
    constructed for task training. The final results were obtained on a test dataset that we constructed. The accuracy for HR with a
    low light balance score (0.867–0.983) was greater than that with a high score (0.667–0.750). Our method had higher accuracy in
    estimating HR than traditional filtering methods (0.167–0.417) and state‐of‐the‐art neural network filtering methods
    (0.783–0.917) did. The root mean square error of the HRV from the time domain was the lowest, and the correlation index score
    was the highest for the HRV from the frequency domain estimated by our method compared with those estimated by two neural
    networks.
    Conclusions: Light balance, large sample training, and two‐stage training can improve the accuracy of HRV estimation.



Abbreviations: ECG, electrocardiogram; FFT, fast Fourier transform; HF, high frequency; HR, heart rate; HRV, heart rate variability; LF, low frequency; MSE, mean
square error; RGB, red, green, and blue; RMSE, root mean square error; RMSSD, root mean square of successive differences; RNN, recurrent neural network; SD1,
standard deviation perpendicular to the line of identity; SD2, standard deviation along the line of identity; SDNN, standard deviation of the interval; SDSD, standard
deviation of the differences between successive intervals; SNR, signal‐to‐noise ratio; VIPL‐HR, vision and intelligence processing lab‐heart rate.
Lan Lan and Jin Yin contributed equally to this work.

This is an open access article under the terms of the Creative Commons Attribution‐NonCommercial‐NoDerivs License, which permits use and distribution in any
medium, provided the original work is properly cited, the use is non‐commercial and no modifications or adaptations are made.
© 2026 The Author(s). Health Care Science published by John Wiley & Sons, Ltd on behalf of Tsinghua University Press.


Health Care Science, 2026; 5:74–84                                                                                                                                 74
https://doi.org/10.1002/hcs2.70047
                                                                                                                                                27711757, 2026, 1, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/hcs2.70047 by Bangladesh Hinari NPL, Wiley Online Library on [17/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
1 | Introduction                                                         high‐fidelity pulse waveforms, which reduces the AVNN error
                                                                         by 20.85%, whereas RADIANT [21] effectively suppresses noise
Heart rate variability (HRV) refers to the changes in the
                                                                         interference in fatigue detection using a transformer‐based
heartbeat cycle. It is generally obtained by analyzing the R‐wave
                                                                         signal embedding strategy. However, models developed on the
interval in an electrocardiogram (ECG). HRV reflects the degree
                                                                         basis of limited training data [22] have a significant lack
of sinus arrhythmia in the heart and the balance of interactions
                                                                         of generalizability when addressing diverse skin tones and
between neurohumoral factors and the sinoatrial node. Previ-
                                                                         motion states.
ous studies have shown that HRV is a predictor of the prognosis
of cardiovascular diseases, e.g., sudden cardiac death, coronary         To improve the accuracy of HR and HRV estimation, this study
heart disease, hypertension and chronic heart failure, as well as        summarizes and optimizes previous work to design a standard
chronic obstructive pulmonary disease, diabetes and other dis-           testing process for HR and HRV from camera videos. Our
eases [1], and can reflect various information, such as sleep and        contributions include the following: (1) In terms of signal
mental stress status [2–4]. Contact heartbeat monitoring                 acquisition, we propose the use of the blue spectrum to evaluate
equipment, such as ECG and fingertip pulse oximeters, is                 the balance score of light irradiation on the face. The evaluation
widely used, especially in hospitals, which benefits from the            of this equilibrium has a significant effect on the stability of the
rapidity and accuracy of the detection of physiological health           experimental results. (2) Compared with traditional analytical
indicators. However, long‐term contact with equipment has                methods, neural network filtering requires considerable train-
                                                                         ing, and the quality and quantity of the data used in the training
many adverse effects, e.g., the risk of infection and skin aller-
                                                                         process are crucial and directly affect the accuracy and gener-
gies. Additionally, ECG devices have many limitations, such as
                                                                         alization ability. We designed a method for infinitely generating
signal processing and accuracy issues [5].
                                                                         high‐quality pretraining data by using the superposition of
Capillary blood flow is directly related to heartbeats, and              signals, thereby fundamentally solving this problem. (3) The
hemoglobin in capillaries absorbs light in a certain frequency           training process is innovative and adopts a two‐stage training
band [6]. With a photosensitive sensor, the characteristics of           method. Especially in the first stage, comparing the frequency
blood flow can be determined by signal extraction. Therefore, a          information of the same signal with the time domain infor-
camera can be used as a measurement carrier of a noncontact              mation improves the ability of the filtering network
device with information regarding the human face as the                  (transformer model [23]) to understand the essence of the
measurement object. The heartbeat signal may be extracted by             signal, thereby improving the filtering accuracy.
recording color images of the human face. However, compared
with contact methods, noncontact methods are more suscepti-
ble to external environmental interference in the collection of          2 | Methods
physiological information, which can introduce more noise [7]
and result in the loss of more important information, so their           2.1 | Overall Framework
accuracy is much lower. Therefore, improving accuracy is a               Our algorithm achieves HR and HRV estimation through three
long‐term research direction and an important demand.                    major steps: signal acquisition, signal filtering, and index cal-
Related research (Supporting Information S1: Appendix S1) has            culation. The acquisition step uses a deep neural network to
focused on data enhancement and signal filtering [8–17]. The             detect the face and locate the key areas of the face to extract
quality of signal filtering directly affects the accuracy of the final   facial blood spectrum information while balancing light uni-
result. There are essentially three research directions for fil-         formity. Next, the green channel is extracted by separating the
tering methods: traditional analytical filtering algorithms such         RGB channels, a simple convolution filter (Hamming window)
as fast Fourier transform (FFT), wavelet decomposition, and              is used to remove the trend, and then a deep neural network is
empirical mode decomposition; neural network filtering; and              used for stronger filtering. Compared with the filters used in
mixtures of two methods for filtering. Neural network filtering          other similar studies [24, 25], deep neural network filtering can
is the most important research direction, as it is equivalent to         better preserve the original waveform [26]. From the original
the analytical filtering method, which has more advantages in            waveform, the HR and HRV can be calculated (Figure 1).
terms of design flexibility and accuracy improvement. The latest
research has focused on three key areas. First, in the field of
end‐to‐end deep learning, research, such as that represented by          2.2 | Signal Acquisition
Uni‐rPPGNet [18], has adopted the lightweight visual trans-              Human body data were collected at 30 frames per second
former architecture to predict HRV directly. This approach               through camera videos. Facial skin regions were detected
avoids the need for manual feature engineering but still faces           through the BiseNetV2 network [27]. We followed the default
limitations such as a high requirement for labeled data and              parameters of the BiseNetV2 network to perform facial seg-
insufficient adaptability to dynamic environments. Second,               mentation on the original videos. Then, we extracted the skin
there have been breakthroughs in multimodal fusion tech-                 area on the basis of the maximum and minimum horizontal
niques. For example, CardiacMamba [19] innovatively inte-                abscissa and maximum and minimum vertical ordinates and
grates radio frequency and red, green, and blue (RGB) video              used perspective transformation to transform each image into a
signals using a time difference mamba module, which signifi-             512 × 512 image, which was divided into 16 regions with a 4 × 4
cantly mitigates skin color bias and motion interference issues.         grid. We separated the RGB channels of the image and pre-
However, this increases the complexity of the required system            served the green and blue channels. Because hemoglobin easily
hardware. In addition, PulseGAN [20] enhances signal quality             absorbs light at green frequencies but not at blue frequencies,
by using a generative adversarial network to synthesize                  we used green channel data to calculate the HR and blue

Health Care Science, 2026                                                                                                                 75
                                                                                                                                                  27711757, 2026, 1, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/hcs2.70047 by Bangladesh Hinari NPL, Wiley Online Library on [17/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
FIGURE 1    | Overall framework.


channel data to determine whether the light evenly illuminated        value of the Hamming window as the convolution kernel and
the skin area. The pixels were averaged in the skin area of the       performed convolution operations with the original signal to
green channel in each grid. The shape of the sequence signal          obtain the filtered signal (Equation 2 and Figure 2).
was 16 × 20 × 30 because collection was performed at a rate of
30 frames per second for 20 s for 16 sequence signals. The
                                                                          Z new = X source   X conv = {Z t n+1, Z t n+1, Z t n+2,   , Z t}, (2)
standard deviation of the pixels was calculated in the skin area
of the blue channel in each grid cell. Each grid cell formed
20 × 30 standard deviations. The average of the standard devi-        where Z represents the signal, X source is the original signal,
ations for each grid cell was the light balance score for that grid   X conv is the convolved signal, t denotes the current position and
cell. The lower the standard deviation, the more uniform the          n denotes the n th position.
light was. Finally, the signals from the 8 areas with the lowest      Step 2: We sliced the signal at 30 frames per second and defined
scores were selected for subsequent analyses.                         each segment as 1 token. The video with these 8 signals for 20 s
                                                                      had a total of 8 × 20 tokens.
                                                                      Step 3: We stacked tokens with position encoding and used
2.3 | Signal Filtering
                                                                      traditional relative position encoding calculation methods.
2.3.1 | Filtering Steps                                               Step 4: The data shape was 8 × 20 × 30 (8 grid cells, 20 s of
Step 1: The 8 time series signals were preprocessed. First, a         collection, and 30 frames per second), which was fed into the
Hamming window (Equation 1) [28] was used to remove trend             filtering network to obtain the filtered waveform.
signals that are usually caused by unstable factors during signal     Step 5: We calculated the power spectrum from the
collection, such as the inability of the person from which data       filtered waveform, which was subsequently used to calculate
are being collected to remain completely stationary. In addition,     the HR.
after removing these signals, the range of input data values was
                                                                      Step 6: The peak value of the filtered waveform was extracted,
more concentrated, which was beneficial for the subsequent
                                                                      and the R–R interval was calculated, which was used for
processing of neural network filters.
                                                                      subsequent HRV calculations.

                                      i n zy
                           0.46 cos jjj2   zz, 0
                                      k N{
             (n ) = 0.54                           n   N,       (1)
                                                                      2.3.2 | Filter Network Structure
                                                                      The filter network (Figure 3a) adopted an encoding and decoding
where (n ) is the window function, n represents the window            structure, where the encoder encoded the input signal into a
length, N represents the signal length, and cos() is the cosine       feature signal and the decoder decoded the feature signal into a
function. We conducted experiments with n values of 7, 9, 11,         filtered signal. The encoder and decoder adopted transformer
and 13 and ultimately found that 11 was the most effective.           structures that consisted of 8 and 4 layers of transformers,
Finally, the Hamming window was obtained as [0.08, 0.17, 0.40,        respectively. In each transformer substructure, we set four
0.68, 0.91, 1.00, 0.91, 0.68, 0.40, 0.17, 0.08]. Then, we used the    attention heads, used LayerNormal for normalization, and used

76                                                                                                                   Health Care Science, 2026
                                                                                                                                                         27711757, 2026, 1, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/hcs2.70047 by Bangladesh Hinari NPL, Wiley Online Library on [17/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
FIGURE 2 | Convolution filtering process of the facial spectral signal. (a) Filter window shape. (b) Original facial spectral signal. (c) Yellow
represents the signal after convolution filtering. (d) Difference between the original signal and the signal after convolution filtering, including HR
information.



                                                                                                                   m
Eule as the activation function (Figure 3b). We slightly modified                                         H=           hi ,                       (3)
                                                                                                                   i
the multilayer perceptron layer by using two fully connected
layers without nonlinear operations. The parameter structures
were 30 × 256 and 256 × 30. The main purpose was to amplify the              where H represents a complex signal, h represents a single‐
parameter quantity without introducing more nonlinearity.                    frequency signal, m represents the number of single‐frequency
                                                                             signals, and i represents the serial number.
Time‐domain and frequency‐domain signals can be fully
aligned. The alignment method uses FFT transformation to                     However, signals from the real world are complex. Real‐world
truncate half of the frequency diagram and half of the phase                 signals have periodic and nonperiodic components, in contrast
diagram due to symmetry and then concatenate them to ensure                  to other signals, unless they are extracted. The processing of a
complete consistency with the original signal length. Therefore,             nonperiodic signal usually involves two methods: processing it
the structural design of the frequency‐domain encoder is com-                as a segment of a signal with an infinite period and processing it
pletely consistent with that of the time‐domain encoder.                     as a type of noise. We treat it as noise. Therefore, the formula
                                                                             becomes
2.3.3 | Training and Testing of Filtering
                                                                                                               m
The entire filter network training process was divided into two                                        X=      i (h i ±       ),                  (4)
stages: pretraining and task training (Figure 4).

                                                                             where X represents a complex signal, h represents a single‐
2.3.3.1 | Stage 1: Pretraining
                                                                             frequency signal, represents noise, m represents the number
                                                                             of single‐frequency signals, and i represents the serial number.
a. Data Generation
                                                                             The design of the noise is crucial, as it directly determines
For the pretraining dataset, fake data generated by signal                   whether the model has sufficient generalization ability. We
superposition were adopted. In theory, any periodic signal can               used six types of noise: simple noise, abnormal noise, amplitude
be formed by the superposition of signals of different frequen-              noise, position noise, high‐order noise, and irrational noise
cies. By generating signals of different frequencies and then                (Supporting Information S1: Appendix S2). These noise signals
overlaying them, a complex signal (Equation 3) can be formed.                were simply superimposed without setting weights.

Health Care Science, 2026                                                                                                                          77
                                                                                                                                                   27711757, 2026, 1, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/hcs2.70047 by Bangladesh Hinari NPL, Wiley Online Library on [17/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
FIGURE 3    | Filter network structure. (a) Filter network. (b) Transformer layer. MLP, multilayer perceptron.


b. Loss Function                                                         Restoration loss. We wanted the network to smoothly
                                                                         restore mixed signals from 0.8 to 2 Hz without noise.
Feature similarity loss. All signals have both frequency‐domain
                                                                         Therefore, we calculated the mean square error (MSE)
and time‐domain representations. We encoded the same signal
                                                                         (Equation 6).
in both the time domain and the frequency domain, and the
encoded feature vectors should have had the maximum positive
correlation. We used the following loss function (Equation 5) to                               Lr = MSE ( ( f (X )), S ),                   (6)
complete self‐monitoring training for the signal.
                                                                         where represents the decoding network and S represents the
             Lr =    cossim ( ( f (X )), (FFT (X ))),            (5)     target waveform.
                                                                         We selected the AdamW optimizer. We set beta to (0.95, 0.90)
where Lr denotes the regularization loss, cossim denotes the             and the weight_decay to 0.001. The learning rate was set to
cosine similarity, converts a time‐domain feature into a fea-            0.0001, and the batch size was set to 2000.
ture vector, f (X ) represents the feature signal extracted by the
neural network, X represents the original signal, maps the               Stage: Task Training
frequency domain signal onto a feature vector, and FFT (X )              We used transfer learning training as corrective training, which
represents the FFT of the original signal. We used a technique           required the selection of a mild optimizer and a lower learning
in which the frequency‐domain transformation is applied only             rate. Therefore, we chose the stochastic gradient descent opti-
to signals between 0.8 and 2 Hz, as the HR is within that fre-           mizer with a learning rate of 0.01. We did not set other
quency range, which can force the network to focus only on the           parameters to avoid damaging the knowledge learned by the
signal in that frequency band.                                           network during the pretraining stage.


78                                                                                                                     Health Care Science, 2026
                                                                                                                                                   27711757, 2026, 1, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/hcs2.70047 by Bangladesh Hinari NPL, Wiley Online Library on [17/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
FIGURE 4      | Filter network training. (a) Pretraining. (b) Task training.

Our method was compared with two state‐of‐the‐art models                       standard deviation along the line of identity (SD2), standard
(EfficientPhys [15] and MTTS‐CAN [14]).                                        deviation of the differences between successive intervals
                                                                               (SDSD), SD1/SD2, low frequency (LF), high frequency (HF),
                                                                               and LF/HF. While collecting the volunteer videos, we also
                                                                               collected the HRV and psychological stress index using an HRV
2.4 | Index Calculation
                                                                               analyzer (model: HW6C), where the HRV value was used as the
2.4.1 | HR                                                                     ground truth. RMSSD and SDNN (two commonly used HRV
                                                                               indices) were used to compare the filtering effects of our filter
We first autocorrelated the signal and then used the FFT. The
                                                                               network and two state‐of‐the‐art models. The comparison effect
power spectrum of the HR could be obtained from an auto-
                                                                               was measured using the root mean square error (RMSE), of
correlation of the frequency signal. The frequency that corre-
                                                                               which smaller values indicate better results. We also
sponded to the maximum power was the current HR (Supporting
                                                                               performed Pearson correlation analysis between six time‐
Information S1: Figure S1). Because the correct signals were
                                                                               domain indices and the psychological stress index to verify the
more concentrated, by reducing the variance for selection,
                                                                               effectiveness of the HRV estimated by our method.
accurate signals could ultimately be obtained (Supporting
Information S1: Figure S2). Each volunteer was tested three                    Owing to the different filtering algorithms used by various HRV
times. The time interval for each test was 2 h, and the duration of            analyzer manufacturers, there were significant differences in
each test was 15 s. While facing the camera to record facial                   the absolute values of the HRV frequency domain indices,
information, the volunteers wore a fingertip pulse oximeter with               which made the RMSE unsuitable to use for evaluation. Our
medical qualifications. After the fingertip pulse oximeter read-               evaluation method randomly arranges the data and then com-
ings were relatively stable, 15 s of data and facial videos were               pares them before and after. If data are larger than the previous
recorded. We recorded and compared the HR displayed by the                     data, they are recorded as “1”; otherwise, they are recorded as
fingertip pulse oximeter three times. The first indicator judgment             “0”. Then, the Hamming distance (the number of characters
method indicated that the estimate was correct if the positive and             with the same position) between the test data and the target
negative errors were within range 1. The second error range was                data is calculated. The larger the Hamming distance is, the
range 2. The third error range was range 4. Hence, the                         more consistent the trend changes. Multiple disordered eva-
estimated HR was classified as correct or incorrect. Then, we                  luations were conducted, and finally, the mean was calculated
calculated the estimated accuracy of each method.                              as the trend to evaluate the index scores. The higher the score
                                                                               is, the more accurate the HRV estimate.
                                                                               All analysis procedures were performed with PyTorch 1.10,
2.4.2 | HRV
                                                                               Meta, Menlo Park, USA.
With the R‐R interval of the waveform, we calculated the HRV‐
related indices, including time‐domain and frequency‐domain
indices. Referring to the definition [29], we calculated the root
                                                                               2.5 | Data
mean square of successive differences (RMSSD), standard
deviation of the interval (SDNN), Poincaré plot standard devi-                 In the pretraining phase, we generated one million units of
ation perpendicular to the line of identity (SD1), Poincaré plot               synthetic data using the signal superposition technique to train

Health Care Science, 2026                                                                                                                    79
                                                                                                                                                 27711757, 2026, 1, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/hcs2.70047 by Bangladesh Hinari NPL, Wiley Online Library on [17/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
the neural network filter. These data simulate the combination        TABLE 1     |   HR estimation from different light balance scores.
of various frequency signals and noise. We conducted transfer
                                                                       Light balance score           Range 1       Range 2        Range 4
learning training on both a public dataset and our dataset. Pulse
label extraction dataset is a subset of the Vision and Intelligence    Low                             0.867         0.950          0.983
Processing Lab ‐ Heart Rate (VIPL‐HR) public dataset [30],             High                            0.667         0.717          0.750
which consists of 200 filtered raw videos and pairs of optical
volume waveform data. Our dataset included 28 volunteers
(aged 18–68; male‐to‐female ratio of 58:42), and 100 videos of
their faces and synchronized photovoltaic volume data
(obtained via medical‐grade fingertip pulse oximetry) were            TABLE 2     |   HR test results for several methods.
collected. Training task optimization data: Forty videos were
                                                                       Methods                   Range 1         Range 2          Range 4
combined with the pulse label extraction dataset for training to
optimize the performance on the task and improve the accu-             Without using neural networks for filtering
racy. Test data: The remaining 60 videos (36 male and 24                Gudi et al. [12]           0.167           0.200            0.217
female) were used for the final test and as the basis for evalu-        Wavelet                    0.300           0.367            0.417
ating the results.
                                                                       Using neural networks for filtering
Synergistic training mechanism among different datasets:                Our method                 0.867           0.950            0.983
training modern neural networks requires large‐scale datasets,
                                                                        EfficientPhys              0.833           0.917            0.917
yet the challenge of insufficient task data is often encountered
in practical applications. This study draws on the phased pro-          MTTS‐CAN                   0.783           0.800            0.833
gressive training method of large language models by adopting
datasets with different characteristics in each training phase.
Specifically, our training framework consists of three phases
[31, 32]. In the pretraining phase, large‐scale training is con-      Table S2 shows that HR estimation with Hamming window
ducted on synthetic data to develop the neural network's basic        filtering was more accurate than that without Hamming
understanding of time series signals. This phase emphasizes           window filtering.
data size rather than quality and aims to build a basic cognitive
model. The second phase is the fine‐tuning phase, in which
selected, high‐quality, real‐world datasets are used to adapt the     3.1.3 | Pretraining
network to the real‐world data distribution of the target task.
                                                                      To evaluate the effect of incorporating frequency signals, we
This phase focuses on data quality rather than quantity to
                                                                      used pretraining data directly for the final training without
transition from general to specialized knowledge. The third
                                                                      conducting task training or incorporating noise data. Support-
phase is the optimization phase, in which independently col-
                                                                      ing Information S1: Table S3 shows that incorporating fre-
lected, scenario‐specific data are used to fine‐tune the model.
                                                                      quency signals into unsupervised training significantly
This effectively eliminates possible population and environ-
                                                                      improved the accuracy of HR estimation. To evaluate the effect
mental biases (due to differences in collection conditions) from
                                                                      of incorporating noise, we used the pretraining data directly for
the data from the previous phase and ensures the model's
                                                                      the final training without conducting task training or incorpo-
applicability in real‐world scenarios.
                                                                      rating frequency signals for unsupervised learning. Supporting
                                                                      Information S1: Table S4 shows that each type of noise had a
                                                                      positive effect on the accuracy of HR estimation. Finally, the
3 | Results                                                           accuracy of HR estimation with pretraining was greater than
3.1 | Ablation Experiments                                            that without pretraining (Supporting Information S1: Table S5).

3.1.1 | Light Balancing
                                                                      3.1.4 | Neural Networks
The filtered signal‐to‐noise ratios (SNRs) of the network with
and without light balancing were compared. Supporting Infor-          We compared transformer and recurrent neural network (RNN)
mation S1: Table S1 shows that the SNR was greater when light         structures in terms of the loss of data. Supporting Information
balancing was used, which indicated better performance. When          S1: Figure S3 shows that the RNN did not easily converge when
face segmentation was performed, 16 grids were scored in terms        applied to the data in this study.
of light balance. The 8 grids with the lowest light balance scores
and the 8 grids with the highest light balance scores were
selected for subsequent analysis. Table 1 shows that the accu-        3.2 | HR Test
racy of HR with a low light balance score was greater than that
with a high light balance score.                                      All methods were tested on our dataset. Table 2 shows that the
                                                                      accuracy of HR estimation with neural network filtering was
                                                                      much higher than that without neural network filtering. The
3.1.2 | Hamming Window
                                                                      accuracy of the HR calculated through our filtering network
We randomly used four sets of HR data that were measured              was also higher than those of EfficientPhys and MTTS‐CAN.
with fingertip pulse oximeters to evaluate the performance of         The larger the error range set is, the higher the accuracy of the
Hamming window filtering. Supporting Information S1:                  estimated HR.

80                                                                                                                   Health Care Science, 2026
                                                                                                                                      27711757, 2026, 1, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/hcs2.70047 by Bangladesh Hinari NPL, Wiley Online Library on [17/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
3.3 | HRV Test                                                    4 | Discussion
3.3.1 | Time Domain                                               In this study, we improved the accuracy of HR and HRV
                                                                  measurements using three refined rPPG techniques. The first
According to the time‐domain analysis of the HRV, the RMSE
                                                                  technique uses light balance scores to select images for subse-
of the HRV estimated by our method was much smaller than
                                                                  quent analysis. The second technique pretrains the model on a
the RMSEs of the HRVs estimated by the EfficientPhys and
                                                                  large amount of synthesized data. The third technique is a two‐
MTTS‐CAN algorithms (Table 3), which indicated that our
                                                                  stage training mode that is based on the fusion of frequency‐
method performed the best in the HRV time‐domain analysis.
                                                                  domain information and time‐domain information. These
                                                                  techniques have important applications in medicine and health.
3.3.2 | Frequency Domain                                          A previous study [33] used partial facial images for HR esti-
The frequency‐domain analysis of the HRV shows that the           mation. The signals collected with this approach may not nec-
correlation index score estimated by our method is much higher    essarily reflect the true HR of the human body, thus generating
than those estimated by the EfficientPhys and MTTS‐CAN al-        in lower or higher results. We exploited the fact that the skin
gorithms (Table 4), which indicates that our method performs      does not easily absorb blue light and used blue light to balance
best in HRV frequency‐domain analysis.                            the lighting, which alleviated the light balance problem to a
                                                                  certain extent and improved the SNR. We segmented the entire
                                                                  face and divided it into 16 grid cells. A light balance score was
3.3.3 | Correlations With Physical Stress                         calculated for each grid cell. The lower the light balance score
                                                                  is, the more uniform the light. Table 2 shows that the HR es-
We conducted a correlation analysis between six time‐domain
                                                                  timation accuracies of the 8 grid cells with low light balance
indices and the physical stress index. Figure 5 shows that
                                                                  scores were higher than those of the 8 grid cells with high light
SDNN, RMSSD, SD1, SD2, and SDSD obviously follow 2nd‐
                                                                  balance scores, which verifies that more uniform light can
order function laws. The significant correlations between these
                                                                  improve the accuracy of HR estimation.
indices and physical stress are very obvious. If our data were
invalid, they would appear cluttered in the scatterplots.         This study employed multiple signal processing techniques.
                                                                  A Hamming window was used to remove frequency signals that
                                                                  were not related to HR, which had a positive effect on the
TABLE 3     |   HRV from the time‐domain test.                    accuracy of HR estimation. In the pretraining stage, the addi-
                                                                  tion of frequency signals and noise improved the performance
 Method                                                 RMSE
                                                                  of our model. Moreover, previous studies [34] used limited
 RMSSD                                                            sample sizes because of factors such as video collection costs.
   Our method                                            8.2      This study used a synthesized dataset to generate 1 million
   EfficientPhys                                        14.2      samples for pretraining our model. Overall, pretraining can
                                                                  significantly improve the accuracy of HR estimation. A previous
   MTTS‐CAN                                             19.3
                                                                  study [25] used public datasets such as the VIPL‐HR dataset,
 SDNN                                                             which has low data quality. In this study, we screened the VIPL‐
   Our method                                           17.5      HR dataset and selected 200 high‐quality videos for the second
   EfficientPhys                                        21.9      stage of training.
   MTTS‐CAN                                             26.5      There are generally two types of temporal analysis models for
                                                                  deep neural networks: recurrent feedback structures, such as
                                                                  RNN, GRU, and LSTM, and transformer structures. The RNN
                                                                  structure continuously compresses historical information and
TABLE 4     | HRV from the frequency‐domain test.                 combines it with current information prediction outcomes,
                                                                  which makes this structure a sensitive structure for current
 Method                               Correlation index score
                                                                  local information. Owing to the compression of historical
 LF                                                               information leading to partial loss of historical information, it
   Our method                                    0.81             performs poorly in handling long‐sequence problems. The
   EfficientPhys                                 0.51             transformer structure does not compress any historical infor-
                                                                  mation but dynamically associates historical information
   MTTS‐CAN                                      0.42
                                                                  through attention mechanisms, thus making it a globally sen-
 HF                                                               sitive structure. The transformer has advantages in handling
   Our method                                    0.76             long sequence problems. In this study, collecting signal data
   EfficientPhys                                 0.46             continuously for 20 s and processing 30 frames per second were
   MTTS‐CAN                                      0.48             necessary, which meant that the resulting sequence had 600
                                                                  data points. This sequence was quite long, so a transformer
 LF/HF
                                                                  structure was more appropriate. Additionally, frequency signals
   Our method                                    0.78             were also used to process the sequence. Time‐domain infor-
   EfficientPhys                                 0.47             mation is suitable as sequence information, but frequency‐
   MTTS‐CAN                                      0.43             domain information does not have a time dimension, so it can
                                                                  be treated only as multistate information. Therefore, the use of


Health Care Science, 2026                                                                                                       81
                                                                                                                                                   27711757, 2026, 1, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/hcs2.70047 by Bangladesh Hinari NPL, Wiley Online Library on [17/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
FIGURE 5 | Relationships between HRV indices and the physiological stress index. The ordinate of each scatter plot is an HRV index that we
calculated, and the abscissa is the psychological stress index calculated by an HRV analyzer.

a transformer structure for frequency information is better.             computing deployment options could promote the practical
Our results show that RNNs did not easily converge when                  application of this technology in settings such as home care and
applied to the data in this study. Tables 2–4 show that our              telemedicine. These improvements will ultimately facilitate the
method performed better than traditional signal processing               translation of rPPG technology from laboratory research to
methods and other methods in estimating HR and HRV,                      evidence‐based medical practice, thereby providing more reliable
which indicates that the light balancing, large‐sample                   technical support for universal health monitoring.
training, and the two‐stage training mode can improve the
accuracy of HR and HRV.
However, this study has several limitations that require                 5 | Conclusion
attention. Although synthetic data pretraining improved the
                                                                         Our proposed method can be used for long‐term, noncontact
model performance, the differences between simulated and
                                                                         assessment of cardiovascular function in clinical monitoring,
real physiological signals have not been quantitatively
                                                                         which is particularly useful in scenarios such as neonatal
assessed. This may affect the model's ability to generalize to
                                                                         intensive care and sleep apnea syndrome screening. In public
real healthcare scenarios. With respect to experimental con-
                                                                         health, this technology could enable large‐scale population
ditions, the issue of measurement errors during strenuous
                                                                         screening for cardiovascular health using a standard camera.
exercise has not been addressed, thus creating a gap between
                                                                         This would provide an inexpensive solution for the early
the needs of clinical exercise load trials and the study's
                                                                         detection of chronic diseases. Additionally, the blue‐light bal-
findings. Additionally, we have validated the measurement
                                                                         ancing technique used in this study solves the problem of
accuracy only in static environments. The lack of analysis of
                                                                         ambient light interference with conventional rPPGs, thereby
variability in populations of different ages and skin colors
                                                                         enabling reliable home health monitoring.
may affect health equity. Reliance on publicly available da-
tasets such as VIPL‐HR reduces costs, but the lack of sample
diversity may mask potential bias.
                                                                         Author Contributions
Future studies can improve upon this approach in multiple ways.
Technological optimizations could include developing more real-          Lan Lan: writing − original draft (equal). Jin Yin: writing − original
istic signal synthesis methods on the basis of generative adversarial    draft (equal). Haohan Zhang: data curation (supporting). Hua Jiang:
                                                                         investigation (supporting). Rui Qin: visualization (supporting).
networks, establishing a deep learning compensation model for
                                                                         Xia Zhao: investigation (supporting). Yu Zhang: data curation
motion artifacts, and fusing multimodal physiological signals (e.g.,     (supporting). Yilong Wang: conceptualization (supporting). Jiajun
respiratory waveforms) to improve the system's robustness. To            Qiu: conceptualization (supporting).
expand clinical applications, cross‐center clinical validation studies
are recommended, with special attention given to the applicability
of these findings to specific populations (e.g., burn victims and        Acknowledgments
dark‐skinned individuals). Additionally, the exploration of edge         The authors have nothing to report.


82                                                                                                                     Health Care Science, 2026
                                                                                                                                                       27711757, 2026, 1, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/hcs2.70047 by Bangladesh Hinari NPL, Wiley Online Library on [17/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
Ethics Statement                                                           12. A. Gudi, M. Bittner, and J. van Gemert, “Real‐Time Webcam Heart‐
This study was approved by the Hospital (Approval Number: KY2022‐          Rate and Variability Estimation With Clean Ground Truth for Evalua-
                                                                           tion,” Applied Sciences 10, no. 23 (2020): 8630.
189‐02). This study does not report personal information.
                                                                           13. Z. Yu, W. Peng, X. Li, X. Hong, and G. Zhao, “Remote Heart Rate
                                                                           Measurement From Highly Compressed Facial Videos: An End‐to‐End
Consent
                                                                           Deep Learning Solution With Video Enhancement.” 2019 IEEE/CVF
Each participant provided informed consent.                                International Conference on Computer Vision (ICCV) (Seoul, Korea
                                                                           (South): IEEE, 2019), 151–160.
Conflicts of Interest                                                      14. X. Liu, J. Fromm, S. Patel, and D. McDuff, Multi‐Task Temporal
                                                                           Shift Attention Networks for On‐Device Contactless Vitals Measure-
Rui Qin, Director of the Research and Development Department at
                                                                           ment. Preprint. 2020.
Zhenshu Xiangcheng (Chengdu) Technology Co. Ltd., supported the
figure preparation for this work and declares no conflicts of interest.    15. X. Liu, B. Hill, Z. Jiang, S. Patel, and D. McDuff, “EfficientPhys:
                                                                           Enabling Simple, Fast and Accurate Camera‐Based Cardiac Measure-
                                                                           ment.” 2023 IEEE/CVF Winter Conference on Applications of Computer
Data Availability Statement
                                                                           Vision (WACV) (Waikoloa, HI, USA: IEEE, 2023), 4997–5006.
The datasets used and/or analyzed during the current study are avail-
                                                                           16. Z. Yu, Y. Shen, J. Shi, et al., “PhysFormer++: Facial Video‐Based
able from the corresponding author upon reasonable request.
                                                                           Physiological Measurement With SlowFast Temporal Difference
                                                                           Transformer,” International Journal of Computer Vision 131, no. 6
References                                                                 (2023): 1307–1330.

1. A. Q. Javaid, A. D. Wiens, N. F. Fesmire, M. A. Weitnauer, and          17. A. Paruchuri, X. Liu, Y. Pan, S. Patel, D. McDuff, and S. Sengupta
O. T. Inan, “Quantifying and Reducing Posture‐Dependent Distortion in      Motion Matters: Neural Motion Transfer for Better Camera Physiolog-
Ballistocardiogram Measurements,” IEEE Journal of Biomedical and           ical Sensing. Preprint. 2023.
Health Informatics 19, no. 5 (2015): 1549–1556.                            18. X. Liu, J. Zuo, X. Ma, and H. Kuang, “Uni‐rPPGNet: Efficient and
2. J. Malik, Y. L. Lo, and H. Wu, “Sleep‐Wake Classification via           Lightweight Remote Heart Rate Variability Measurement.” 2024 IEEE
Quantifying Heart Rate Variability by Convolutional Neural Network,”       7th Information Technology, Networking, Electronic and Automation
Physiological Measurement 39, no. 8 (2018): 085004.                        Control Conference (ITNEC) (IEEE, 2024), 19–23.

3. H. G. Kim, E. J. Cheon, D. S. Bai, Y. H. Lee, and B. H. Koo, “Stress    19. Z. Wu, Y. Xie, B. Zhao, et al. CardiacMamba: A Multimodal RGB‐RF
and Heart Rate Variability: A Meta‐Analysis and Review of the Liter-       Fusion Framework With State Space Models for Remote Physiological
ature,” Psychiatry Investigation 15, no. 3 (2018): 235–245.                Measurement. 2025.

4. L. Lan, G. Hu, R. Li, et al., “Machine Learning for Selecting Impor-    20. R. Song, H. Chen, J. Cheng, C. Li, Y. Liu, and X. Chen, “PulseGAN:
tant Clinical Markers of Imaging Subgroups of Cerebral Small Vessel        Learning to Generate Realistic Pulse Waveforms in Remote Photo-
Disease Based on a Common Data Model,” Tsinghua Science and                plethysmography,” IEEE Journal of Biomedical and Health Informatics
Technology 29, no. 5 (2024): 1495–1508.                                    25, no. 5 (2021): 1373–1384.

5. A. M. Khairuddin, K. N. F. Ku Azir, and P. E. Kan, “Limitations and     21. A. K. Gupta, R. Kumar, L. Birla, and P. Gupta, RADIANT: Better
Future of Electrocardiography Devices: A Review and the Perspective        rPPG Estimation Using Signal Embeddings and Transformer (IEEE,
From the Internet of Things.” 2017 International Conference on             2023), 4965–4975.
Research and Innovation in Information Systems (ICRIIS) (Langkawi,         22. P. Pirzada, A. Wilde, and D. Harris‐Birtill, “Remote Photo-
Malaysia: IEEE, 2017), 1–7.                                                plethysmography for Heart Rate and Blood Oxygenation Measurement:
6. R. Boushel, H. Langberg, J. Olesen, J. Gonzales‐Alonzo, J. Bülow, and   A Review,” IEEE Sensors Journal 24, no. 15 (2024): 23436–23453.
M. Kjær, “Monitoring Tissue Oxygen Availability With Near Infrared         23. A. Vaswani, N. Shazeer, N. Parmar, et al., Attention Is All You Need.
Spectroscopy (NIRS) in Health and Disease,” Scandinavian Journal of        In: NIPS'17.ed. Red Hook, NY, USA 2017:6000–6010.
Medicine & Science in Sports 11, no. 4 (2001): 213–222.
                                                                           24. I. Kakouche, A. Maali, M. N. El Korso, A. Mesloub, and M. S. Azzaz,
7. K. Tripathi, “The Novel Hierarchical Clustering Approach Using Self‐    “Non‐Contact Measurement of Respiration and Heart Rates Based on
Organizing Map With Optimum Dimension Selection,” Health Care              Subspace Methods and Iterative Notch Filter Using Uwb Impulse
Science 3, no. 2 (2024): 88–100.                                           Radar,” Journal of Physics D: Applied Physics 55, no. 3 (2021): 035401.
8. X. Chen, J. Cheng, R. Song, Y. Liu, R. Ward, and Z. J. Wang, “Video‐    25. A. Chatterjee and U. K. Roy, “Algorithm to Calculate Heart Rate &
Based Heart Rate Measurement: Recent Advances and Future Pros-             Comparison of Butterworth IIR and Savitzky‐Golay FIR Filter,” Journal
pects,” IEEE Transactions on Instrumentation and Measurement 68,           of Computer Science & Systems Biology 11 (2018): 171–177.
no. 10 (2019): 3600–3615.
                                                                           26. J. W. Kim, S. M. Park, and S. W. Choi, “Real‐Time Photo-
9. I. Odinaev, K. Prae‐Arporn, K. L. Wong, et al., Camera‐Based Heart      plethysmographic Heart Rate Measurement Using Deep Neural
Rate Variability and Stress Measurement From Facial Videos. In: 2022       Network Filters,” ETRI Journal 43, no. 5 (2021): 881–890.
IEEE/ACM Conference on Connected Health: Applications, Systems and
Engineering Technologies (CHASE).ed. Arlington, VA, USA 2022.              27. C. Yu, C. Gao, J. Wang, G. Yu, C. Shen, and N. Sang, “BiSeNet V2:
                                                                           Bilateral Network With Guided Aggregation for Real‐Time Semantic
10. G. H. Martinez‐Delgado, A. J. Correa‐Balan, J. A. May‐Chan,            Segmentation,” International Journal of Computer Vision 129, no. 11
C. E. Parra‐Elizondo, L. A. Guzman‐Rangel, and A. Martinez‐Torteya,        (2021): 3051–3068.
“Measuring Heart Rate Variability Using Facial Video,” Sensors 22,
no. 13 (2022): 4690.                                                       28. NumPy Developers. numpy.hamming.ed. 2022.

11. A. H. Ayesha, D. Qiao, and F. Zulkernine, “Heart Rate Monitoring       29. A. M. Catai, C. M. Pastre, M. F. Godoy, E. Silva, A. C. M. Takahashi,
Using PPG With Smartphone Camera.” 2021 IEEE International Con-            and L. C. M. Vanderlei, “Heart Rate Variability: Are You Using It
ference on Bioinformatics and Biomedicine (BIBM).ed. Houston, TX,          Properly? Standardisation Checklist of Procedures,” Brazilian Journal of
USA (IEEE, 2021), 2985–2991.                                               Physical Therapy 24, no. 2 (2020): 91–102.




Health Care Science, 2026                                                                                                                        83
                                                                                                       27711757, 2026, 1, Downloaded from https://onlinelibrary.wiley.com/doi/10.1002/hcs2.70047 by Bangladesh Hinari NPL, Wiley Online Library on [17/03/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
30. X. Niu, H. Han, S. Shan, and X. Chen, VIPL‐HR: A Multi‐Modal
Database for Pulse Estimation From Less‐Constrained Face Video, eds. H.
Li, C. V. Jawahar, G. Mori, and K. Schindler (Switzerland: Springer
International Publishing AG, 2019), 562–576).
31. C. Shi, Y. Zhu, and S. Yang Plain‐Det: A Plain Multi‐Dataset Object
Detector.ed. Berlin, Heidelberg 2024: 210–26.
32. K. Sun and M. Dredze Amuro and Char: Analyzing the Relationship
Between Pre‐Training and Fine‐Tuning of Large Language Models.
ArXiv. 2024; abs/2408.06663.
33. W. Chen and D. McDuff DeepPhys: Video‐Based Physiological
Measurement Using Convolutional Attention Networks: 15th European
Conference, Munich, Germany, September 8–14, 2018, Proceedings,
Part II.ed. 2018: 356–73.
34. X. Niu, S. Shan, H. Han, and X. Chen, “RhythmNet: End‐to‐End
Heart Rate Estimation From Face via Spatial‐Temporal Representa-
tion,” IEEE Transactions on Image Processing 29 (2020): 2409–2423.


Supporting Information
Additional supporting information can be found online in the
Supporting Information section.
Figure S1: Spectrum diagram. a. Autocorrelation signal. b. Power
spectrum signal. In the power spectrum signal, the signal with the
highest peak is the HR signal. Figure S2: Screening process for variance
minimization. Figure S3: Comparison of loss in the training trans-
former structure (red line) and RNN structure (blue line). Table S1:
Difference in the signal‐to‐noise ratio with and without light balancing
for ten random groups of data. Table S2: Performance of the Hamming
window on four random groups of data. Table S3: HR estimation with
the incorporation of frequency signals. Table S4: HR estimation with
the incorporation of noise. Table S5: HR estimation with and without
pretraining.




84                                                                         Health Care Science, 2026
