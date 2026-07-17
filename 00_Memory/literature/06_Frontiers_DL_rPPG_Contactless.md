                                                                                                                             TYPE Review
                                                                                                                             PUBLISHED 17 July 2024
                                                                                                                             DOI 10.3389/fbioe.2024.1420100




                                                    Deep learning and remote
OPEN ACCESS                                         photoplethysmography powered
EDITED BY
Yiping Chen,
Huazhong Agricultural University, China
                                                    advancements in contactless
REVIEWED BY
Long Wu,
                                                    physiological measurement
Hainan University, China
Leonardo Bocchi,
University of Florence, Italy
                                                    Wei Chen 1, Zhe Yi 1, Lincoln Jian Rong Lim 2,3,
Yongzhen Dong,                                      Rebecca Qian Ru Lim 4, Aijie Zhang 1, Zhen Qian 5,
Dalian Polytechnic University, China
Ying Gu,                                            Jiaxing Huang 6,7, Jia He 6,7 and Bo Liu 1,8*
Kunming University of Science and Technology,
                                                    1
China                                                Department of Hand Surgery, Beijing Jishuitan Hospital, Capital Medical University, Beijing, China,
                                                    2
                                                      Department of Medical Imaging, Western Health, Footscray Hospital, Footscray, VIC, Australia,
                                                    3
*CORRESPONDENCE                                       Department of Surgery, The University of Melbourne, Melbourne, VIC, Australia, 4Department of Hand &
Bo Liu,                                             Reconstructive Microsurgery, Singapore General Hospital, Singapore, Singapore, 5Institute of Intelligent
 drbobo7@sina.com                                   Diagnostics, Beijing United-Imaging Research Institute of Intelligent Imaging, Beijing, China, 6Institute of
                                                    Automation, Chinese Academy of Sciences, Beijing, China, 7School of Artiﬁcial Intelligence, University of
RECEIVED 19 April 2024
                                                    Chinese Academy of Sciences, Beijing, China, 8Beijing Research Institute of Traumatology and
ACCEPTED 27 June 2024
                                                    Orthopaedics, Beijing, China
PUBLISHED 17 July 2024

CITATION
Chen W, Yi Z, Lim LJR, Lim RQR, Zhang A,
Qian Z, Huang J, He J and Liu B (2024), Deep
learning and remote photoplethysmography            In recent decades, there has been ongoing development in the application of
powered advancements in contactless
                                                    computer vision (CV) in the medical ﬁeld. As conventional contact-based
physiological measurement.
Front. Bioeng. Biotechnol. 12:1420100.              physiological measurement techniques often restrict a patient’s mobility in the
doi: 10.3389/fbioe.2024.1420100                     clinical environment, the ability to achieve continuous, comfortable and
COPYRIGHT                                           convenient monitoring is thus a topic of interest to researchers. One type of
© 2024 Chen, Yi, Lim, Lim, Zhang, Qian, Huang,      CV application is remote imaging photoplethysmography (rPPG), which can
He and Liu. This is an open-access article
                                                    predict vital signs using a video or image. While contactless physiological
distributed under the terms of the Creative
Commons Attribution License (CC BY). The use,       measurement techniques have an excellent application prospect, the lack of
distribution or reproduction in other forums is     uniformity or standardization of contactless vital monitoring methods limits their
permitted, provided the original author(s) and
                                                    application in remote healthcare/telehealth settings. Several methods have been
the copyright owner(s) are credited and that the
original publication in this journal is cited, in   developed to improve this limitation and solve the heterogeneity of video signals
accordance with accepted academic practice.         caused by movement, lighting, and equipment. The fundamental algorithms
No use, distribution or reproduction is
                                                    include traditional algorithms with optimization and developing deep learning
permitted which does not comply with these
terms.                                              (DL) algorithms. This article aims to provide an in-depth review of current Artiﬁcial
                                                    Intelligence (AI) methods using CV and DL in contactless physiological
                                                    measurement and a comprehensive summary of the latest development of
                                                    contactless measurement techniques for skin perfusion, respiratory rate, blood
                                                    oxygen saturation, heart rate, heart rate variability, and blood pressure.

                                                    KEYWORDS

                                                    artiﬁcial intelligence, computer vision, rPPG, deep learning, physiological measurement



                                                    1 Introduction
                                                    1.1 Computer vision

                                                       Computer Vision (CV) is a branch of science that studies how to make machines “see.”
                                                    CV aims to generate a high-level understanding of the input images or videos, enabling
                                                    computers to have similar levels of human perception and task execution. CV trains
                                                    machines to perform these functions, but they rely on cameras, data, and algorithms to do



Frontiers in Bioengineering and Biotechnology                              01                                                                   frontiersin.org
Chen et al.                                                                                                                 10.3389/fbioe.2024.1420100




   FIGURE 1
   The schematic diagram of rPPG principle. The absorption and reﬂection of light by the skin varies according to the hemodynamic status under light
   sources, such as sunlight or lamps. Such changes will be recorded by imaging devices (including industrial cameras, webcams, cell phone lenses and
   other imaging devices) in the form of videos or pictures. Through the processing of computer and algorithm, rPPG waveforms that represent
   physiological information can be obtained from these videos.




their work in less time, unlike humans, who are dependent on the               rate, pulse, blood pressure, blood oxygen saturation, and skin
retina, optic nerve, and visual cortex (Aloimonos and Rosenfeld,               perfusion. While PPG sensors have several advantages over ECG
1991). CV is widely used in many industries, such as Medicine,                 sensors (easy to use, low cost, convenient, etc.), direct skin contact is
Energy, Public Utilities, Manufacturing, and Automotive industries.            needed to restrict a patient’s movement. It also has limited
A key factor driving the growth of these applications is the steady            application in patients with signiﬁcant skin conditions (burns/
ﬂow of visual information from smartphones, security systems,                  ulcers/wounds) and immature skin (infants).
cameras, and other visual inspection devices. The rapid progress                   As the application of CV in the ﬁeld of healthcare, remote
of CV over the past decade is primarily due to three factors: 1) the           imaging photoplethysmography is a new technique based on the
maturity of deep learning (DL), 2) strides in Graphic Processing               principle of PPG, which can sense the blood ﬂow signal of outer
Unit (GPU), and 3) the open sourcing of large, labeled datasets with           skin layers (Marcinkevics et al., 2016). Compared to traditional
which are used to train these algorithms (Esteva et al., 2021).                contact PPG (cPPG), rPPG uses imaging devices (including
                                                                               industrial cameras, webcams, cell phone lenses, and other
                                                                               imaging devices) rather than a single sensor (e.g.,
1.2 Remote imaging photoplethysmography                                        photodiodes). This allows simultaneous assessment of
                                                                               multiple skin areas remotely. The skin’s absorption and
    Photoplethysmography (PPG) is used to measure blood ﬂow                    reﬂection of light will change according to the patient’s
and evaluate the physiological status of patients. Its principle is            hemodynamic status. Minor ﬂuctuations of reﬂected light will
based on the optical intensity change of reﬂected or transmitted light         carry     speciﬁc      physiological    information,         such     as
from a light source that passes through a microvascular tissue bed             microcirculation perfusion, respiratory rate (RR), Oxygen
with pulsatile blood ﬂow (Tamura, 2019). The PPG waveform signal               saturation (SpO2), pulse rate (PR), heart rate (HR), and
contains two key components: 1) the alternating current (AC)                   blood pressure (BP), etc., which can be read by traditional
component, which ﬂuctuates with the change of blood volume                     cameras (Jeong and Finkelstein, 2016; Gupta et al., 2020;
between systole and diastole in the cardiac cycle, and 2) the                  Rasche et al., 2020; Lan et al., 2022; Boccignone et al., 2023).
direct current (DC) component, which corresponds to the optical                Figure 1 shows the schematic diagram of the rPPG principle.
signal transmitted or reﬂected from the tissue and is dependent on             Presently, a research hotspot in the CV ﬁeld is on achieving
the tissue structure and the average arterial and venous blood                 high-precision rPPG techniques in a low-cost and simpliﬁed
volumes (Tamura, 2019). Based on this principle, PPG can                       way. The development and optimization of algorithms is one
represent physiological signs related to blood ﬂow, such as heart              way to accomplish this goal. In search of the most robust



Frontiers in Bioengineering and Biotechnology                             02                                                              frontiersin.org
Chen et al.                                                                                                                                             10.3389/fbioe.2024.1420100




TABLE 1 Summary of non-DL rPPG signal extraction methods.

                      Non-DL rPPG                         Summary
                      method
 Color-space-         RGB                                 Based on the premise of high similarity between the green channel signal and the rPPG signal, the rPPG signal is
 based                                                    characterized by the ratio of the green channel to the other two channels or sum, which can retain all the information of
                                                          the RGB three channels (Haugg et al., 2023). However, only two distortions can be eliminated by linear combination of all
                                                          three color channels which is usually not sufﬁcient.

                      YCbCr                               Skin pixel clustering is performed on the Cb-Cr plane of the YCbCr color space, then the Cb and Cr components are
                                                          expanded n times to generate a single BVP signal. This method can effectively reduce the signal distortion caused by the
                                                          subtle change of skin color between the frames (Yu et al., 2021).

                      HSV                                 Skin baseline hue and saturation vary depending on the skin and lighting colors, while HSV color model can best indicate
                                                          skin color changes independent of ambient luminance (Chaves-gonzalez et al., 2010).

 BSS-based            ICA                                 As a multi-dimensional statistic analysis method, independent component analysis can recover independent signals from
                                                          a set of observations composed of linear or nonlinear mixtures of the underlying sources, such as BVP signals
                                                          representing physiological measurements (Poh et al., 2011; Zhang et al., 2017; Favilla et al., 2019; Qi et al., 2019; Shi et al.,
                                                          2023). However, the assumption that ICA depends on the independence of data components may lead to the inaccuracy
                                                          of its application to components with correlation.

                      PCA                                 The function of principal component analysis is to reduce dimensionality and extract major (i.e., of larger energy) and
                                                          orthonormal components from signals or data (Lee et al., 2021; Alsheikhy et al., 2023; Lie et al., 2023). However, it may
                                                          lose some important information, such as the respiratory signal hidden in the motion artifacts.

                      EMD                                 Empirical mode decomposition is a powerful analytical tool used to effectively describe non-linear and non-stationary
                                                          time series with rapidly varying frequencies (Lv et al., 2021; Shi et al., 2023). However, when there are intermittency
                                                          caused by abnormal events (such as discontinuous signals, impulse interference and noise) in the signal, the wrong time-
                                                          frequency distribution may be obtained, resulting in inaccurate results.

                      SSA                                 Self-adaptive SSA is a global analysis method based on phase space reconstruction which decomposes original signal into
                                                          multiple variable components and choose appropriate components automatically to reconstruct pulse wave according to
                                                          singular value (Wang et al., 2020). However, how to determine the threshold to distinguish signal components from noise
                                                          components according to singular values is a problem.

 Model-based          CHROM                               Chrominance-based signal processing method explicitly extract pulse signal against specular and motion artifacts. The
                                                          RGB channels were projected into a chrominance subspace where the motion component was greatly eliminated (Song
                                                          et al., 2020; Song et al., 2021; Zheng et al., 2022; Van et al., 2023).

                      POS                                 POS deﬁnes a plane orthogonal to the temporally normalized skin-tone direction through using 2SR (a data-driven
                                                          approach), so require less accurate knowledge of the BVP signature and are more tolerant to the amount of distortions,
                                                          and the order in which it eliminates distortions is the opposite of CHROM (Shoushan et al., 2021; Zhang et al., 2023).
                                                          CHROM is expected to be more vulnerable due to a (over time) consistent difference between the assumed and actual
                                                          directions of the specular distortion for each individual, while POS is expected to be more vulnerable to inhomogeneous
                                                          illumination spectra

Abbreviations: rPPG, imaging photoplethysmography; RGB, red-green-blue; ICA, independent component analysis; PCA, principal component analysis; EMD, empirical mode decomposition;
SSA, singular spectrum analysis; CHROM, chrominance; POS, plane-orthogonal-to-skin; HSV, hue-saturation-value; BSS, blind-source-separation.



algorithm for the extraction of the BVP signal from video                                      techniques have been used in cardiology, pathology, dermatology,
recordings, numerous methods have been proposed: color-                                        ophthalmology, and gastroenterology (Esteva et al., 2021). DL uses
space-based [including red-green-blue (RGB), YCbCr, and                                        simple representations to extract abstract and higher-level features
hue-saturation-value (HSV)], blind-source-separation-based                                     from data and uses artiﬁcial neurons as functional units to simulate
[BSS-based, including independent/principal component                                          human cognitive reasoning. The process of learning to perform tasks
analysis (ICA and PCA), ensemble averaging (EA), empirical                                     is called model training, and the ultimate goal of training is to
mode decomposition (EMD), and singular spectrum analysis                                       minimize the error between the predicted results of the model and
(SSA)], model-based [including chrominance-based (CHROM),                                      the ground truth. DL often involves three critical types of deep
blood-volume-pulse-vector based (PBV), and plane-orthogonal-                                   neural network (DNN): recurrent neural network (RNN), generative
to-skin (POS)], and data-based [including spatial-subspace-                                    adversarial network (GAN), and convolutional neural network
rotation (2SR)] (Chaves-gonzalez et al., 2010; Poh et al., 2010;                               (CNN). At present, CNN is the most widely used CV. The
Sikdar et al., 2016; Wang et al., 2016; Wang et al., 2017a; Yu et al.,                         structure of CNN is composed of three layers: 1) an input layer,
2021; Harford et al., 2022; Haugg et al., 2023). Table 1                                       2) a hidden layer, and 3) an output layer. The process of CNN image
summarizes these non-DL rPPG signal extraction methods.                                        classiﬁcation usually includes dataset labeling, model learning, and
                                                                                               performance evaluation (Helmy et al., 2023). This model can train a
                                                                                               deeper network structure, extract more abstract image features, and
1.3 Deep learning                                                                              reduce the number of neuron parameters to obtain better results
                                                                                               with higher efﬁciency. DL has been successfully applied in
    In recent years, the maturity and ongoing progress in the space                            contactless physiological and pathological measurements in
of DL have injected new vitality into the CV ﬁeld. DL-based CV                                 recent years. Much has been achieved in the CV ﬁeld,



Frontiers in Bioengineering and Biotechnology                                             03                                                                              frontiersin.org
Chen et al.                                                                                                                      10.3389/fbioe.2024.1420100




particularly in image registration, image retrieval, and image                        For different application scenarios, the imaging modalities and
reconstruction and enhancement. With the support of the ever-                     algorithms are different. Still, the fundamental purpose is to provide
increasing availability of datasets, DL will be pivotal in the rapid              more auxiliary information for clinical diagnosis and treatment
progress in medical image processing and analysis.                                based on the detection of skin microcirculation. However, there
                                                                                  are still some defects in the detection of skin microcirculation
                                                                                  perfusion, such as local vascular disorders that will cause direct
2 Peripheral blood perfusion                                                      disturbance to the peripheral blood pulsation and contaminate the
                                                                                  quantiﬁed measurements of microcirculation. In addition, the
    Changes in skin and ﬂap color, temperature, or overall                        microcirculation situation may differ among individuals, and the
appearance (spots, swelling, etc.) often reﬂect a disease process.                algorithm’s applicability may need to be further optimized, such as
However, these changes are conventionally identiﬁed during clinical               the need for a large number of healthy datasets for correction or even
examination, which can be subjective and difﬁcult to quantify.                    considering additional imaging modalities to provide trans-regional
Digital cameras can provide an objective tool for real-time                       calibration for microvascular measurements.
monitoring of skin changes, and this can be enhanced with rPPG
signal analysis. Studies have shown that the amplitude of AC
components in rPPG waveforms usually ﬂuctuates with changes                       2.2 Flap perfusion
in central blood pressure or skin perfusion caused by local
vasoconstriction (Tusman et al., 2019). The objective                                  rPPG technique also performs well in post operative tissue
measurement of skin and ﬂap blood perfusion can be achieved                       perfusion and wound evaluation (Zaunseder et al., 2018; Mamontov
through the joint analysis of AC and DC components.                               et al., 2020; Kamshilin et al., 2022b; Lai et al., 2022). A systematic review
                                                                                  published in 2022 evaluated the performance of near-infrared
                                                                                  spectroscopy (NIRS) and hyperspectral imaging (HSI) in testing for
2.1 Skin perfusion                                                                ﬂap failure following reconstructive surgery (Lindelauf et al., 2022).
                                                                                  While both techniques allow for non-invasive skin ﬂap blood supply
     rPPG signals are affected by the wavelength of light, measurement            monitoring, each modality has limitations. NIRS monitoring of tissue
site, motion artifacts, ambient light intensity, and ambient temperature          blood oxygen is achieved through a contact sensor (non-aseptic). While
(Tamura, 2019). Greenlight PPG signal can accurately reﬂect the change            continuous monitoring can be achieved, it is unsuitable for all ﬂap types
of skin blood ﬂow caused by ambient temperature changes, while                    and intraoperative monitoring. On the other hand, HSI is a contactless
infrared light PPG signal does not reﬂect the change of skin blood ﬂow            method that monitors ﬂap perfusion. This can be applied to the
under cold stimulation. Thus, skin blood perfusion information can be             intraoperative monitoring of all ﬂap types (e.g., fascio-cutaneous,
obtained using green light signals (Maeda et al., 2011). Furthermore,             muscle, intestinal). However, the main limitation is its insufﬁcient
RGB color space is easily affected by luminance. By converting RGB                real-time monitoring ability. This makes postoperative monitoring
pixel intensity values into the HSV color model, the interference of skin         tedious and labor-intensive. In recent times, Schraven et al. (2023)
color changes related to ambient brightness can be eliminated (Chaves-            achieved continuous analysis of local ﬂap perfusion based on the rPPG
gonzalez et al., 2010). Based on these, Harford et al. (2022) explored            technique. This study utilized high-resolution and fully digital surgical
whether rPPG signals and color measurements could detect skin                     microscopy for imaging. It put forward three parameters for evaluating
perfusion changes induced by drugs (phenylephrine and glyceryl                    perfusion quality robustly: perfusion index, correlation coefﬁcient of the
trinitrate). They conﬁrmed that skin perfusion changes induced by                 analyzed rPPG signal with a reference rPPG signal (a reference skin
central (rather than local) administration could be detected from the             region), and magnitude of the ﬂap. This identiﬁed ﬂaps with perfect
rPPG waveforms of the skin. Similarly, rPPG signal intensity positively           post operative reperfusion, speciﬁc incidents (e.g., vasospasm) during
correlates with laser speckle imaging (LSI), used as a reference index for        reperfusion, and complete failure. This allowed for early, immediate
evaluating skin perfusion. This will enable practical evaluation of               anastomotic revision to prevent ﬂap failure. This promising result solves
autonomic nervous system activity and skin perfusion (Rasche et al.,              the defect of NIRS contacting the ﬂap and overcomes the limitation that
2020). In addition, using the rPPG positioning technique with a lock-in           HSI can not be continuously monitored. However, this study only
ampliﬁcation algorithm and volumetric scan of the facial skin using a             explored the practical results of rPPG monitoring during surgical
handheld swept-source optical coherence tomography (SS-OCT), the                  procedures. Postoperative monitoring is also crucial and more
system can display the 3D structure of human skin microvasculature                complicated in clinical practice. Several parameters are used to
and obtain high-ﬁdelity video of hemodynamic signals (He and Wang,                distinguish arterial crisis and venous crisis, including ﬂap color, ﬂap
2022). The structural design of the exoscope combined with                        temperature, capillary reﬁll time, and swelling degree of the
capillaroscopy and rPPG technique can reliably visualize the skin                 ﬂap. However, these parameters are not absolute, and the experience
micro-vessels and study their local morphological characteristics.                of microsurgery practitioners is more important. Therefore, establishing
This can be used for the diagnosis and treatment of diseases related              a multi-parameter DL model to identify ﬂap crises and achieve early
to blood microcirculation disorders (Machikhin et al., 2021). At the              warning is a promising way to solve this clinical problem. Figure 2
cellular level, vascular endothelial cells regulate vascular tension by           shows an ideal pipeline for contactless monitoring of ﬂap blood supply.
releasing vasoactive substances such as nitric oxide and prostacyclin. As              A Taiwan study developed a smartphone application called
such, the changes of skin microcirculation perfusion caused by local              “How’s the Flap” based on Apple’s CoreML framework for early
heating detected by rPPG may also be extrapolated and used to evaluate            ﬂap crisis warning (Hsu et al., 2023). The datasets of this study
endothelial function (Kamshilin et al., 2022a).                                   contain internal training (230 cases of normal vs. 34 cases of



Frontiers in Bioengineering and Biotechnology                                04                                                                 frontiersin.org
Chen et al.                                                                                                                 10.3389/fbioe.2024.1420100




   FIGURE 2
   An ideal pipeline for contactless monitoring of ﬂap blood supply. Firstly, the DL-based method is applied to original videos or images to realize
   super-resolution. Then the DL-based method is used to accomplish the preprocessing steps such as ROI selection, segmentation and tracking.
   Additionally, RGB signal can be converted into a HSV model with more detailed information. And the raw rPPG signal is obtained through a series of
   algorithms. Finally, the DL-based method is used to process the raw rPPG signal to obtain accurate physiological information.




congestion) and external validation (240 cases of normal vs.                    change of respiratory-induced rPPG waveform is usually related
16 cases of congestion), including 840 photographs of ﬂaps with                 to the effect of respiration on cardiac activity, namely, respiratory-
varying backgrounds, illumination intensity, ﬂap sizes, and shapes.             induced variation (RIV). The effect of respiration on the intensity of
The accuracy of the model’s training and validation datasets                    BVP, amplitude of cardiac output, and HR will enable rPPG
reached 0.922 and 0.923, respectively. Finally, the Application                 waveforms to be used to measure RR (Buda et al., 1979).
was used to analyze 921 photographs to distinguish ﬂap
congestion, and the accuracy was 0.953. Although this study                     3.1.1 Conventional methods for contactless RR
trains a satisfactory model, it is only suitable for venous crises              estimation
that are easy to detect in clinical practice, and it may be more                     Two main kinds of approaches have been proposed in the
important to identify critical arterial crises. Therefore, the random           literature to achieve contactless RR estimation: 1) methods based
forest ML model was proposed to identify arterial and venous                    on the direct extraction of morphological features attributable to
insufﬁciency from images (Huang et al., 2023). The model was                    breathing (that is, RIV) (Scully et al., 2012; Nam et al., 2014; Lázaro
trained (80%) and validated (20%) using 805 ﬂap photographs of                  et al., 2015; Charlton et al., 2018) and 2) methods aimed at isolating
176 patients (555 cases of normal, 97 cases of arterial insufﬁciency,           the motion trend due to HR and RR (Wei et al., 2017; Schrumpf
153 cases of venous congestion), and Shapley Additive                           et al., 2019), implicitly related to RIV. For the ﬁrst method,
Explanations (SHAP) was used to explain the model. The                          incremental merge segmenting (IMS) is the most utilized
results showed that the temperature and RGB values of ﬂap                       method. It uses several solutions to fuse the morphological
color could predict the arterial and venous crises, respectively,               features of respiration (Karlen et al., 2015). The second method
and the model’s accuracy was 0.984. However, the photographs                    is the most promising, single-channel BSS-based method to separate
were segmented to enlarge datasets, which may lead to less                      RR from HR and noise. The EMD and SSA are commonly used
generalizability and high homogeneity of the algorithm. In                      methods (Huang et al., 1998; Boccignone et al., 2023). Research
addition, the proposed model’s robustness is worth discussing                   shows that the morphological estimation of RIV is more reliable
because the ﬂap photographs were taken in a standardized                        than those produced by a single-channel BSS-based method
environment (the same background and illumination intensity).                   (Boccignone et al., 2023). However, a BSS-based method based
                                                                                on the selected dual region of interest (ROI) developed by Wei
                                                                                et al. (2017) obtained facial BVP and the respiratory signals
3 Respiratory rate and oxygen                                                   corresponding to respiratory motion artifacts, thus achieving
saturation                                                                      contactless synchronous measurement of RR and HR. Unlike
                                                                                other studies that rely on sophisticated video tracking and
3.1 Respiratory rate                                                            detection algorithms to attenuate motion artifacts, this algorithm
                                                                                takes advantage of motion artifacts and obtains hidden respiratory
    RR is a vital sign that aids in detecting and evaluating respiratory        signals. Extension and improvement of this method may have the
dysfunction. Conventional electrocardiography (ECG) sensors and                 potential to detect multiple physiological indicators at
respiration belts are reliable methods for monitoring RR. The                   the same time.



Frontiers in Bioengineering and Biotechnology                              05                                                             frontiersin.org
Chen et al.                                                                                                                 10.3389/fbioe.2024.1420100




     Unlike visible and near-infrared imaging systems, infrared                  3.2 Oxygen saturation
thermography (IRT) does not require additional lighting and can
work in a completely dark environment. For people who need to                         SpO2, the relative concentration of oxygenated hemoglobin
monitor asleep breathing (e.g., people with a substantial risk of sleep          relative to total hemoglobin, is one of the vital physiological
apnea) and critically ill patients who often wear oxygen masks, the              indicators commonly used to monitor a patient’s respiratory
rPPG signal provided by IRT may be a way of contactless                          function. The traditional ﬁnger-type photoelectric sensor is
monitoring of RR (Li et al., 2014a; Chan et al., 2019; Zhu et al.,               inconvenient for patients requiring long-term continuous
2019). The skin of infants is fragile and sensitive to light stimulation.        essential monitoring. With rPPG techniques, remote pulse
It is also challenging to use their small noses as an anatomical                 oximetry (RPO) can help with contactless vital monitoring. The
marker. In this instance, IRT based on a “black box” algorithm is a              principle that RPO can assist in SpO2 evaluation is based on the ratio
viable choice to evaluate RR (Pereira et al., 2019). However, the                of AC/DC ratios between two wavelengths of interest proposed by
robustness of these algorithms’ development based on ward and                    Beer-Lambert ‘s law. The limitation of this law is that it only
family scenarios may not perform well. In complex public settings,               considers the absorbance of chromophores in skin tissue and
the robust breath-tracking method based on the mobile thermal                    ignores the existence of light scatter (Kocsis et al., 2006). The
imaging system proposed by Cho et al. (2017) counteracts the                     robustness of RPO is also related to camera performance, light
confounding effects of ambient temperature changes and motion                    wavelength, motion artifacts, ambient light intensity, individual
artifacts. This would enable accurate RR assessment in highly                    differences, posture, and temperature (Wieringa et al., 2005;
dynamic thermal scenes.                                                          Humphreys et al., 2007; Kong et al., 2013; Shao et al., 2016;
                                                                                 Moço et al., 2019; Moço and Verkruysse, 2020). For visible light,
3.1.2 DL model for contactless RR estimation                                     different wavelengths penetrate the skin at different depths. The
    Hardware improvements only provide limited gains in non-                     rPPG signals obtained by using blue and green wavelengths as light
contact-based measurement accuracy. DL is a way to achieve                       sources come from the arterioles of the upper dermal layers, while
high-precision rPPG technique in a simple and low-cost approach                  the signals received by using red wavelengths come from subdermal
and is a current research hotspot in the CV ﬁeld. The DL algorithm               tissue (Verkruysse et al., 2017). This depth-gap may be more
with CNN may achieve the purpose of extracting accurate rPPG                     apparent when the skin properties or physiological conditions
signals from low-quality videos. BlazeFace and FaceMesh are face                 change (e.g., posture and temperature changes), so the robustness
detection models based on MobileNetV1/V2 architecture, which can                 of visible light-based RPO in detecting SpO2 may be reduced (Moço
accurately locate the ROI (Bayar et al., 2022; Maity et al., 2022; Jewel         et al., 2019; Moço and Verkruysse, 2020). However, these factors that
et al., 2023; Kolosov et al., 2023). Accurate remote contactless RR              affect the robustness of RPO are challenging to solve simultaneously,
estimation can be achieved with Eulerian Video Magniﬁcation                      whether the improvement of equipment or algorithm is more aimed
(EVM) and rPPG techniques (Kolosov et al., 2023). However, the                   at a particular factor.
throughput, power consumption, efﬁciency, and value (throughput/
cost) may differ when it runs on different commercial off-the-shelf              3.2.1 Multi-spectrum for enhancing RPO
hardware platforms. In addition, a multi-task temporal shift                     robustness
convolutional attention network (MTTS-CAN) also achieves                             Applying a multi-wavelength light source or multi-spectral
contactless vital measurements and predicts both rPPG and                        camera can effectively reduce the decline of RPO accuracy caused
respiratory signals (Liu et al., 2020). However, it will require                 by the changes in ambient light. Wieringa et al. (2005) veriﬁed the
complicated preprocessing. The Multi-task Siamese (MTS) model                    feasibility of applying a three-wavelength light source to RPO
proposed by Lee et al. (2022a) combines the advantages of the                    measurement for the ﬁrst time, but this method has not been
Siamese neural network (based on 3D CNN) and multi-task                          well applied due to low SNR. Although the joint use of a dual-
architecture. This reduced the number of parameters by 16 times                  wavelength light-emitting diode array and semiconductor camera
and accurately predicted heart and respiratory signals in a facial-              can estimate SpO2 measurements, its acquisition frame rate is low
based video. The MTS model outperformed the single-task model as                 and is not highly accurate (Humphreys et al., 2007). The CMOS
well as the conventional multitask learning model for RR estimation,             camera with trigger control function alternately records the lip rPPG
was computationally lightweight and may be helpful for applications              signals of two speciﬁc wavelengths. This has the best SNR under
in smartphones or portable devices. As mentioned, thermal imaging                orange and near-infrared wavelengths combined illumination.
has many advantages and is one of the essential means to achieve                 However, the accuracy of this method is still dependent on many
contactless RR detection. However, due to the lack of information,               surrounding environmental factors (Shao et al., 2016). While Kong
selecting and tracking ROI in neonatal thermal images is challenging.            et al. (2013) achieved accurate SpO2 measurement in ambient light
One way around this is using the YOLO5Face (based on CSPNet)                     using two cameras with narrowband ﬁlters to capture rPPG signals
detection model to recognize the ROI in an RGB image and register it             at two different wavelengths; the required equipment is complex and
to thermal imaging. This can effectively solve the problem of                    will not be readily applicable in the clinical setting.
extracting RR from neonatal thermal photos (Maurya et al., 2022).                    Dynamic spectrum (DS) has the advantage of suppressing
Whether based on the motion signal and rPPG signal in RGB video                  individual differences and measurement conditions. Li et al.
or the respiratory signal in thermal imaging video, the DL model can             (2014b) applied this theory to extract DS from the frequency
be trained through rich datasets to realize the dynamic estimation of            domain of rPPG signals to calculate SpO2. The multispectral
RR. The only thing we need to do is to continuously simplify the                 camera plays a signiﬁcant role in material composition detection
algorithms and achieve robust RR estimation in the future.                       based on spectral imaging and can achieve fast and contactless



Frontiers in Bioengineering and Biotechnology                               06                                                           frontiersin.org
Chen et al.                                                                                                              10.3389/fbioe.2024.1420100




material detection and recognition. Lan et al. (2022) used the multi-               Face video processing includes face detection and tracking, skin
spectral camera to obtain the multi-wavelength rPPG signal from                 segmentation, and ROI selection. These processes aim to detect the
facial video, extract the DS values of multiple wavelengths, and                face, improve the motion robustness, reduce the quantization error,
obtain SpO2 measurements. This method simultaneously solves the                 and prepare the feature signal for further BVP signal extraction
inﬂuence of ambient illumination and individual differences on                  (Huang and Dung, 2016; Gudi et al., 2020; He et al., 2021; Woyczyk
rPPG signals. It can potentially meet the needs of contactless SpO2             et al., 2021). However, some scholars have proposed a method of
detection in a convenient and fast way. To further improve the                  extracting HR from the whole video by ignoring the ROI selection
robustness of RPO when detecting SpO2 under visible light sources,              and tracking process. However, this method is only suitable for
some calibration methods based on skin color, posture, and                      instances with a stable video background environment over time (for
temperature changes have been proposed (Guazzi et al., 2015;                    example, sleep monitoring) (Wang W. et al., 2018). BVP signal
Moço et al., 2019; Moço and Verkruysse, 2020).                                  extraction includes several postprocessing methods, such as
                                                                                bandpass ﬁltering, detrending, and wavelet transform. This
3.2.2 Smartphone used for RPO                                                   improves the accuracy of HR estimation by cleaning, ﬁltering, or
    However, multispectral-based devices (light sources and                     denoise rPPG signal (Huang and Dung, 2016; He et al., 2021). HR
cameras) are often inconvenient, expensive, and complex. The                    computation methods are divided into time domain analysis (peak
development of RPO based on smartphones has thus attracted                      detection methods) and frequency domain analysis (Malik et al.,
more attention. Smartphones can record and analyze the varying                  1996; Sun et al., 2012). Some studies have tried to put forward
color signals of a ﬁngertip placed in contact with its optical sensor           unsupervised clustering-based methods to replace traditional peak
and can effectively evaluate HR, RR, and SpO2 (Scully et al., 2012;             detection, but they are still not as accurate as the improved BVP
Nam et al., 2014; Karlen et al., 2015; Lázaro et al., 2015). Previous           signal extraction method (Lee et al., 2019). A system review
studies have successfully used rPPG signals from smartphones to                 published in 2018 concluded that a facial skin area extraction,
estimate SpO2 (based on the traditional Beer-Lambert law) and                   ICA, and peak detection pipeline achieved state-of-the-art
introduced a multiple linear regression (MLR) algorithm to calibrate            accuracy (Wang C. et al., 2018). With the development of CV,
the RPO robustness decline caused by changes in physiological                   these methods are being optimized and, at times, used to
conditions (Sun et al., 2021). For special populations (e.g., children),        complement each other. As subtle facial color changes caused by
this method has also been proven to monitor RR and intrathoracic                cardiovascular activity are affected by noise such as ambient light,
pressure. It can also assist in diagnosing pneumonia and                        facial expressions, breathing, camera parameters, out-of-plane
stratiﬁcation of its severity (Lucy et al., 2021). Although the SpO2            movements, and unconscious head shaking, researchers in the
detection based on Smartphones generally reﬂects peripheral tissue              ﬁeld of CV are mainly interested in how to reduce the
SpO2 and can not simulate the arterial SpO2 provided by the contact             interference of external factors and how to extract BVP signals
pulse oximetry, the mobile device with the built-in color camera as a           quickly and accurately. Figure 3 shows the contactless HR
remote sensor and ﬂashlight as illumination is simple and readily               estimation pipeline based on videos (including three phases).
available. With rapid advancements in smartphone technology,
more opportunities for medical applications will arise. This will
help to improve access to medical technology in undeveloped areas,              4.1 Denoising for face video signal
as well as telehealth care and home health monitoring. Therefore,               processing
integrating accurate RR and RPO monitoring techniques into
smartphones will accelerate the development of telehealth.                      4.1.1 Motion artifacts ﬁltering
                                                                                    Motion artifacts are the most common interference factor in
                                                                                video recordings. A considerable number of methods have been
4 Heart rate/pulse rate                                                         developed to reduce or eliminate the error caused by motion
                                                                                artifacts, including Sub-band rPPG, continuous wavelet
    Cardiovascular pulse can be estimated and ﬁnally used in PR                 transform, bounded Kalman ﬁlter technique, and motion
and HR estimation by analyzing the temporal signals of micro-                   index (MI) indicator (Wang et al., 2017b; Lin et al., 2017;
motion or color variations across time. Studies have shown that                 Finžgar and Podržaj, 2018; Prakash and Tucker, 2018;
for consumer cameras (e.g., a webcam or mobile camera), facial                  Abdulrahaman, 2023). The extent of eliminating the noise
video is more reliable for evaluating HR than other body parts                  signals from the pulse signal in rPPG depends on the
(such as wrists and calves) (Wang C. et al., 2018; Van der kooij                dimensionality of the acquired video signal. The Sub-band
and Naber, 2019). In the past decade, numerous studies have been                rPPG method proposed by Wang et al. (2017b) not only
conducted on HR detection through rPPG signals provided by                      processes the given RGB signal in high dimension but also
facial video. There is currently a wide variety of model designs,               suppresses the distortion signals of each component, which
parameter settings, algorithms, and equipment. Several methods                  effectively improves the robustness of multi-wavelength rPPG.
have been developed for HR estimation using dimensionality                      Furthermore, the continuous wavelet transform-based Sub-
reduction (e.g., BSS-based method), optical modeling (e.g., green               Band rPPG method (SB-CWT) increases the degrees of
channel), motion-based methods, and machine learning (ML).                      freedom of distortion elimination by exerting wavelet
These methods are usually applied to face video processing, face                transform decomposition on RGB video signals (Finžgar and
BVP signal extraction, and HR computation phases to achieve                     Podržaj, 2018). This method has a good SNR and can estimate
HR detection (Wang C. et al., 2018).                                            PR from RGB video signals without signiﬁcant motion scenes. In



Frontiers in Bioengineering and Biotechnology                              07                                                          frontiersin.org
Chen et al.                                                                                                                    10.3389/fbioe.2024.1420100




   FIGURE 3
   Contactless HR estimation pipeline based on videos. The contactless HR estimation pipeline is composed of face video processing, face BVP signal
   extraction and HR computation. Face video processing includes video super-resolution, face detection and tracking, skin segmentation, and ROI
   selection. BVP signal extraction includes the ﬁlter denoising methods for motion artifacts ﬁltering and skin color normalization and the conventional
   algorithms for raw BVP signals construction. HR computation methods are divided into time domain analysis and frequency domain analysis. DL
   algorithms can be divided into end-to-end type and hybrid type. The former directly establish the mapping from video frames to the target HR values or
   BVP signals, while the latter use DL model in conjunction with traditional ML methods or different DL models to deal with different stages of HR
   estimation. The face image in the schematic diagram comes from Chicago Face Database (Ma et al., 2015).




addition, combined with a blur identiﬁcation and denoising                       noise to the acquisition of the rPPG signal. The anti-interference
algorithm for each frame and a bounded Kalman ﬁlter                              performance of the normalized least mean square (NLMS) adaptive
technique for motion estimation and feature tracking, motion                     ﬁlter can rectify the illuminance variation. Still, it needs the desired
artifacts such as blur and noise caused by head motion can be                    signal established by a smooth rectiﬁer in the background as the
minimized, but its application in complex and widely moving                      input, which is difﬁcult to realize (Li et al., 2014c). A Distance-PPG
scenes needs further research (Prakash and Tucker, 2018). Lin                    method based on ﬁlter banks can weigh the average skin color
et al. (2017) designed a motion index (MI) indicator to ﬁlter                    changes in different tracking regions of the face and has an excellent
motion artifacts and used complexion tracking to detect the                      anti-noise performance. Still, the algorithm implemented by this
moving state of the target. At the same time, the near-infrared                  method is complex and time-consuming, and the pulse wave
camera could achieve a better dark mode measurement of PR but                    extracted by this method can not see apparent dicrotic waves
ignore the diversity of complexion between individuals. The                      (Kumar et al., 2015). Based on these limitations, Wang et al.
wavelet transform involves a two-stage denoising method                          (2020) ﬁrst removed baseline offset and high-frequency random
proposed by Abdulrahman (2023), effectively removes motion                       noise. Then, they used a self-adaptive SSA algorithm to extract
artifacts, can signiﬁcantly enhance the reconstructed signal, and                details-preserving pulse waves from facial video in real situations.
can be applied to HR video monitoring of natural motion (not                         Color enhancement can magnify subtle skin color changes.
quick or large motions) scenes at different times of the day.                    Unlike the traditional video based on RGB color space, the video
Therefore, for different motion scenes, the demand for the                       based on YCbCr color space can obtain more subtle skin color
algorithm to ﬁlter motion artifacts may be different.                            changes, thus realizing the accurate extraction of BVP signals (Yu
Additionally, the potential effects of varying skin colors                       et al., 2021). Microsoft Kinect (a multi-mode camera) can provide
caused by complexion or light source must be considered.                         additional information for RGB data, namely, depth, infrared, and
                                                                                 skeleton frames, and processes the RGB images through the EVM
4.1.2 Skin color normalization or enhancement                                    color augmentation method to magnify the skin color changes
    In addition to motion artifacts, skin color is a crucial factor              caused by blood ﬂow, so it is developed as a contactless HR
affecting the robustness of the rPPG signal. The skin color is affected          estimation technique (Gambi et al., 2017). By integrating
by the change in light source and complexion, which brings much                  denoising techniques such as amplitude selective ﬁlter (MASF),



Frontiers in Bioengineering and Biotechnology                               08                                                                frontiersin.org
Chen et al.                                                                                                                   10.3389/fbioe.2024.1420100




wavelet decomposition, and robust PCA on RealSense (an RGB-NIR                  predict HR. Song et al. (2020) combined the advantages of ICA in
dual-modality camera), depth information can be obtained from                   independence and CHROM (a model-based method) in dealing
short videos and HR information can be obtained accurately (Lie                 with chromaticity, proposed a Semi-BSS-based rPPG method to
et al., 2023). Furthermore, Martinez-Delgado et al. (2022) combined             realize the best performance of HR estimation. Still, this method
a face detection algorithm based on OpenCV with the EVM                         requires super-high resolution (2.7 k) video. Combined with the
algorithm to achieve a more accurate HR estimation. In addition,                remote ballistocardiography (rBCG) technique, rPPG signals can
the EVM video ampliﬁcation technique is usually used in                         realize the combination of color and motion of BSS-based (EA, PCA,
combination with the DL model or PCA algorithm in HR                            and ICA), thus effectively reducing the impact of illumination
estimation (Kolosov et al., 2023; Lin et al., 2023).                            changes and motion artifacts on HR evaluation (Lee et al., 2021).
     These video signal enhancement methods for ﬁltering motion                 In 2021, Lv et al. (2021) proposed an improved ensemble EMD
artifacts and dealing with skin color changes are the prerequisites for         (EEMD) algorithm, namely, complete EEMD with adaptive noise
accurate rPPG signal extraction. However, rPPG signals often need               (CEEMDAN), and combined it with FastICA to realize remote HR
further processing to obtain the components of BVP signals for                  measurement. However, there is still residual white noise in
accurate HR measurement. This step usually involves many more                   CEEMDAN, which leads to decomposition errors. To ensure the
advanced algorithms, such as ICA and CHROM.                                     elimination of noise, the number of iterations of the algorithm will
                                                                                increase, which will lead to an increase in time cost. To solve the
                                                                                problem of decomposition errors and slow running speed caused by
4.2 Conventional algorithms for contactless                                     this residual noise, Shi et al. (2023) improved both EEMD and
PR/HR estimation                                                                FastICA algorithms. By adding zero-mean random white noise
                                                                                generated according to the input signal to the sampled data, the
4.2.1 Single ICA                                                                Huber derivative approximation function is used instead of the
    As a commonly used method for BVP signal extraction, ICA                    nonlinear function in the FastICA algorithm to improve further
begins with a random initialization of unmixing matrix with just a              accuracy, robustness, timeliness, and anti-interference performance.
single prerequisite of unmixing matrix dimension, depending on the              In addition, an under-complete ICA algorithm was proposed to
number of independent components, which is comparatively trivial                restrict motion and illumination variation artifacts (Gupta et al.,
than the wavelet transform method. ICA algorithm regards BVP                    2022). By using a non-linear cumulative density function (CDF)
extraction as a BSS problem, that is, extracting the desired signal             optimized by customized Levenberg-Marquardt algorithm (LMA)
with no or limited information from the mixed signal. Algorithms                to estimate the unmixing matrix, this method can retain all the
such as joint diagonalization approximation of matrices (JADE) and              information of RGB three channels and has an excellent
FastICA, which show motion tolerance to some extent, are based on               performance in constrained motion and illumination
the transformation or improvement of ICA (Poh et al., 2011; Shi                 variations scenarios.
et al., 2023). In addition, the multi-channel ICA algorithm is based
on second-order blind identiﬁcation (SOBI), which was proposed by               4.2.3 Other algorithms
Zhang et al. (2017) realizes the possibility of evaluating HR under                  Color subspace transformation methods such as CHROM and POS
low illumination. Similarly, integrating multiple simultaneously                use orthonormal vector transformations to construct raw signals for
acquired BVP signals extracted by the ICA algorithm can also                    BVP extraction (Wang et al., 2017a). Compared with the conventional
measure HR reliably (Favilla et al., 2019). The “Project_ICA”                   ICA algorithm, it does not lose the critical information in the red and
algorithm uses the skin reﬂection model to extract the BVP                      blue channels. Still, its main disadvantage is that improper weights
signal from the facial rPPG signal (Qi et al., 2019). This method               assigned to color channels may reduce the BVP information (Gupta
combines advanced techniques such as feature point detection                    et al., 2022). POS algorithm can not only extract high-precision PR from
tracking and skin pixel detection, overcomes the decrease in                    videos captured by high-speed cameras but also process BVP signals in
robustness caused by motion artifacts and weak light and dark                   multiple respiratory modes (spontaneous, metronome, and forced) and
skin, and performs better than several classical ICA, CHROM, 2SR,               video (smartphone and webcam) under different types of body
and POS algorithms. However, it still has signiﬁcant limitations in             movements, but it is challenging to achieve synchronization or
the application of black skin. Different algorithms have different              desynchronization between HR and RR cycles (Shoushan et al., 2021;
advantages; for example, the ICA algorithm can recover                          Zhang et al., 2023). A self-adaptive SSA algorithm can obtain cyclical
independent signals from mixed signals, the CHROM algorithm                     components, remove aperiodic irregular noise, and extract the pulse
explicitly extracts pulse signals against specular and motion artifacts,        wave that keeps the details from the facial video in real situations (Wang
and the EMD is a powerful analytical tool used to effectively describe          et al., 2020). The T-SNE-based signal separation (TSS) method can
non-linear and non-stationary time series with rapidly varying                  decompose the observed color traces into pulse-related vectors and noise
frequencies. The high complexity of algorithms usually requires a               vectors and then select the vector with the most signiﬁcant spectral peak
longer running time, and how to combine the advantages of                       as the BVP signal for HR measurement (Wang et al., 2022). This
different algorithms to achieve fast and accurate HR estimation is              proposed method is suitable for RGB and HSV color spaces and
a topic that scholars are committed to discussing.                              signiﬁcantly suppresses the noise caused by head movement. Still, it
                                                                                is not robust to complex light interference and violent sports interference
4.2.2 Hybrid ICA                                                                scenes. However, without relying on complex mathematical models or
    As one of the most commonly used and practical conventional                 ML algorithms, combining RGB channels alone may also be a way to
algorithms, the ICA algorithm is often used with other algorithms to            obtain robust BVP signals. Research shows that the sum of the green-to-



Frontiers in Bioengineering and Biotechnology                              09                                                               frontiersin.org
Chen et al.                                                                                                                                                10.3389/fbioe.2024.1420100




TABLE 2 Several conventional iPPG signal extraction algorithms for HR measurement.

 ROI                    Feature             Proposed                     Correlation                             Basic                   HR computation                Measurement
 selection              type                algorithms                   coefﬁcient                              architecture            methods
                                                                         (compared to pulse
                                                                         oximeter)
 Center 60% width       RGB                 JADE (Poh et al., 2011)      1.00, 0.92 (HR, HRV)                    ICA                     A custom algorithm to         HR, HRV
 of the face                                                                                                                             obtain IBI

 Area containing        RGB                 SOBI (Zhang et al.,          >0.90                                   ICA                     Time-domain kurtosis          HR
 eyes                                       2017)

 Forehead, cheek        Single channel      FastICA (Favilla et al.,     ≥0.999, ≥0.998 (HR, HRV)                ICA                     A multi-scale algorithm       HR, HRV
                        560 ± 20 nm         2019)                                                                                        for peak estimation

 Face skin area         RGB                 Project_ICA (Qi et al.,      0.76, 0.74, 0.69, 0.47 (stationary,     ICA                     FFT for peak estimation       HR
                                            2019)                        interaction with computer,
                                                                         swinging heads, exercise
                                                                         recovery)

 Cheek                  RGB                 CHROM, KDICA (Song           0.981 vs. 0.968, 0.918 (CHROM           CHROM, ICA              FFT for peak estimation       HR
                                            et al., 2020)                alone, KDICA alone)

 Face skin area         RGB                 CDF optimizing LMA,          0.92, 0.94, 0.92 (constrained,          LMA, ICA                FFT for peak estimation       HR
                                            undercomplete ICA            motion, illumination variations
                                            (Gupta et al., 2022)         scenarios)

 Forehead, cheek,       RGB                 ZCA (Iozzia et al., 2016)    0.961 vs. 0.927, 0.911 (CHROM,          PCA                     FFT, AR time series           PRV
 nose                                                                    ChromICA)                                                       modeling

 Forehead, cheek        Green channel       Modiﬁed EEMD,                0.85 vs. 0.39, 0.35, 0.75, 0.55, 0.78   EMD, ICA                FFT for peak estimation       HR
                                            modiﬁed FastICA (Shi         (EEMD, ICA, FastICA, EEMD +
                                            et al., 2023)                FastICA, CEEMDAN +
                                                                         FastICA)

 Forehead, cheeks,      RGB                 — (Zhang et al., 2023)       0.945                                   POS                     FT for peak estimation        PR
 whole face

 Around mouse           Green channel       TSS (Wang et al., 2022)      0.95 vs. 0.76, 0.74, 0.84, 0.88, 0.93   T-SNE                   Temporal ﬁltering             HR
 and nose                                                                (ICA, CHROM, POS, SSA,                                          and FT
                                                                         rPPGNet)

 Forehead, cheek        RGB                 GRGB (Haugg et al.,          CRGB > GR > GB                          G-R ratio, G-B ratio    FFT for peak estimation       HR
                                            2023)

 Face exclude           RGB                 — (Van et al., 2023)         0.994, 0.971 (POS, CHROM) vs.           CHROM, POS              IBI                           PRV
 forehead                                                                0.583, 0.916 (PCA, ICA)

 Face skin area         RGB                 PVM with GEVD (LI            <0.90                                   PCA, PVM                FFT for peak estimation       PRV
                                            et al., 2020)

 Face skin area         Green channel       self-adaptive SSA            0.91                                    SSA                     Peak estimation               HR
                                            (Wang et al., 2020)

Abbreviations: ICA, independent component analysis; CHROM, chrominance; JADE, joint diagonalization approximation of matrices; SOBI, second-order blind identiﬁcation; KDICA, kernel
density ICA; CDF, cumulative density function; LMA, Levenberg-Marquardt algorithm; ZCA, zero-phase component analysis; PCA, principal component analysis; EMD, empirical mode
decomposition; EEMD, ensemble EMD; POS, plane-orthogonal-to-skin; T-SNE, T-distributed stochastic neighbor embedding; TSS, T-SNE-based signal separation; GRGB, the sum of green-to-
red channel and green-to-blue channel ratios; PVM, periodic variance maximization; GEVD, generalized eigenvalue decomposition; SSA, singular spectrum analysis; FT, fourier transform; FFT,
fast Fourier transform; AR, autoregressive; IBI, interbeat intervals.



red channel and green-to-blue channel ratios (GRGB) not only has lower                             4.3 DL for contactless PR/HR estimation
computational complexity but also has the same effect as the POS
algorithm, especially suitable for videos with a lot of movements and                                   Before the advent of DL, several ML methods were used to
indoor lighting (e.g., gym and rotation) (Haugg et al., 2023). Table 2                             remotely estimate HR, including linear regression, k-nearest
summarizes these conventional rPPG signal extraction algorithms for                                neighbor (kNN) classiﬁer, support-vector regression, adaptive
HR estimation. Although there are many mature methods of using CV                                  hidden Markov models, and a general-to-speciﬁc transfer
techniques based on traditional algorithms to extract rPPG signals used                            learning strategy named SynRhythm (Hsu et al., 2014; Monkaresi
to estimate HR, the decline in the robustness of HR evaluation caused by                           et al., 2014; Fan et al., 2015; Niu et al., 2018). As with many CV and
subject motion and ambient lighting variations can still be optimized.                             signal processing applications, DL methods have shown promise in
Due to the success of DL in many CV and medical image processing                                   mapping complex physiological processes for contactless HR
applications, DL methods have been considered for rPPG to deal with its                            measurement. The number of research papers utilizing DL
challenges.                                                                                        methods for remote HR measurement has increased yearly and is



Frontiers in Bioengineering and Biotechnology                                                 10                                                                             frontiersin.org
Chen et al.                                                                                                                10.3389/fbioe.2024.1420100




expected to grow continuously. The rPPG approaches for HR                       CNN was designed to get rid of expensive ground truth physiological
estimation based on DL can be generally divided into two types:                 training data (Gideon and Stent, 2021).
1) the end-to-end type and 2) the hybrid type. The former provides
spatial-temporal (ST) visualization of physiological signals via the            4.3.1.3 Multi-scale network
attention mechanism and directly establishes the mapping from                        We deﬁne a multi-scale network as a phase of HR estimation
video frames to the target HR values or BVP signals. At the same                that uses more than one DL architecture; that is, the three-phase
time, the latter uses the DL model in conjunction with traditional              linear structure of the HR estimation pipeline is extended by multi-
ML methods or DL models to deal with different stages of HR                     scale DL architecture. The Siamese-rPPG network proposed by Tsou
estimation (Figure 3).                                                          et al. (2020) contains two 3D CNN architectures, which can not only
                                                                                extract the rPPG signal from the two face ROIs (without
4.3.1 End-to-end DL model                                                       preprocessing) simultaneously but also effectively retain the ST
    A method is classiﬁed as end-to-end if it takes in a series of video        characteristics of the rPPG signal. Furthermore, multi-task
frames as input and directly outputs the rPPG signal or HR without              Siamese (MTS) combines the advantages of Siamese neural
any intermediate steps (Figure 3). End-to-end DL methods are                    network and multi-task architecture to accurately predict cardiac
indisputably great tools due to their straightforward model                     signals while signiﬁcantly reducing parameters (Lee et al., 2022a). Li
optimization process.                                                           et al. (2022) proposed a short-time end-to-end HR estimation
                                                                                framework based on facial features and temporal relationships of
4.3.1.1 Single-stage CNN model                                                  video frames. In the proposed method, a deep 3D multi-scale
     The Single-stage CNN model utilizes only one CNN architecture              network with cross-layer residual structure is designed to
to extract HR or rPPG signals directly from facial video, even if there         construct an autoencoder and extract robust rPPG features by
is no need for the preprocessing stage of face detection and tracking           transferring the lost information in scale transformation. Then,
(Bousefsaf et al., 2019). The robustness of HR measurement under                an ST fusion mechanism is proposed to help the network focus
different skin types, facial expressions, and movements can be                  on features related to rPPG signals. Yin et al. (2022) proposed an
improved by integrating different attention mechanisms in CNN                   end-to-end multi-task learning model named PulseNet, combining
structure, such as motion, appearance, and ST attention model (Hu               the advantages of signal-based methods and DL methods, which can
et al., 2022; Mcduff et al., 2022; Ouzar et al., 2023). An end-to-end ST        achieve accurate HR estimation in scenes that include changes in
network, X-iPPGNet, based on modiﬁed Xception integrated with a                 lighting and head movement. PulseNet uses (2 + 1)D convolution to
depthwise separable convolution, can realize instantaneous PR                   decouple ST information and a skin-based attention mechanism to
estimation directly from facial video recordings (Ouzar et al.,                 suppress background noise.
2023). Unlike most existing systems, X-iPPGNet has advantages                        The central difference convolution (CDC) operator has potential
with high and sharply ﬂuctuating PR, ensuring robust PR prediction              advantages for rPPG feature extraction due to its ability to enrich
under various conditions (including head motions, facial                        temporal context. The 3D CDC network can achieve accurate HR
expressions, and skin tone). This is because it learns the rPPG                 measurement by combining the attention mechanism of ST, motion,
concept from scratch without incorporating prior knowledge or                   and appearance, for example, the proposed CDCA-rPPGNet and
going through the extraction of BVP signals.                                    AutoHR (Yu et al., 2020; Zhao et al., 2021; Liu et al., 2022). AutoHR
                                                                                proposed by Yu et al. (2020) is composed of neural architecture
4.3.1.2 Multi-stage CNN model                                                   search (NAS) and the 3D temporal difference convolution (TDC).
    The Multi-stage CNN model utilizes two or more linear CNN                   By combining a hybrid loss function considering constraints from
architectures to achieve more than one phase of HR estimation. A                both time and frequency domains and ST data augmentation
two-stage CNN named HR-CNN composed of the Extractor and                        strategies, AutoHR realizes accurate HR measurement. More
HR estimator is trained end-to-end through alternating                          complicatedly and accurately, a 3D ST convolutional network
optimization and is robust to illumination changes and subject                  with multi-hierarchical fusion, including low-level face feature
motion (Spetlik et al., 2018). Unlike the commonly used                         generation (LFFG), 3D ST stack convolution (STSC), multi-
COHFACE and MAHNOB databases, the datasets used for                             hierarchical feature fusion (MHFF), and signal predictor (SP),
training in this study are a new open-source ECG-Fitness                        can reconstruct the rPPG signal representing HR from facial
database whose videos are not compressed. Similarly, another                    RGB video (Li et al., 2023).
two-stage 3D CNN method comprised of ST video enhancement
network (STVEN) and rPPGNet (composed of an ST convolutional                    4.3.1.4 Transformer
network, a skin-based attention module, and a partition constraint                  Transformer, a recently developed DL model, differs from the
module) generalizes well on novel data with only compressed videos              convolution structure of CNN based on local connection and weight
available, which implies the promising potential for real-world                 sharing. It is based on self-attention mechanisms (Vaswani et al.,
applications (Yu et al., 2019a). In addition, the end-to-end model              2017). Although the structure of the Transformer model is complex
proposed by Perepelkina et al. (2020) uses CNN architectures in the             and requires many parameters, it can handle data noise and
three stages of the HR estimation pipeline. After using RetinaNet               deformation better than the CNN structure. Yu et al. (2022) ﬁrst
(based on MobileNet) to process facial ROI, HeartTrack (based on a              proposed an end-to-end video transformer architecture,
3D ST attention CNN) obtained the time series. Finally, 1D CNN                  PhysFormer, for remote physiological measurement. On the one
was used to calculate HR. Furthermore, an utterly self-supervised               hand, the cascaded temporal difference Transformer blocks in
training method based on pre-trained ResNet18 and 3D PhysNet                    PhysFormer beneﬁt the rPPG feature enhancement via global ST



Frontiers in Bioengineering and Biotechnology                              11                                                           frontiersin.org
Frontiers in Bioengineering and Biotechnology




                                                                                                                                                                                                                                                             Chen et al.
                                                TABLE 3 Application of end-to-end DL methods in contactless HR estimation.

                                                              Publication      DL name/            Attention       ST        Data                          Learning          Batch     Loss       Datasets         Measurement    Advantages
                                                              year             components          mechanism       feature   preprocessing                 rate              size      function
                                                 Single-      2019             3D CNN              No              No        Synthetic rPPG video          10–3              25        CCE        UBFC-rPPG        PR             Training procedure
                                                 stage CNN                                                                   generator approach                                                                                   employs only synthetic
                                                                                                                             including ﬁve steps                                                                                  data without any special
                                                                                                                                                                                                                                  image preprocessing

                                                              2020             3D CNN              No              Yes       Downsampleing and             —                 1         MAE        MAHNOB-          HRV            Suitable for affective
                                                                                                                             adding random uniform                                                HCI,                            sensing
                                                                                                                             noises for data                                                      Fraunhofer
                                                                                                                             augmentation                                                         Driver Emotion
                                                                                                                                                                                                  Study Dataset

                                                              2022             CAN                 Motion and      No        Changing subsurface           —                 36        MSE        AFRL, MMSE-      HR             Improve robustness to
                                                                                                   appearance                color and subsurface                                                 HR, UBFC-                       skin type and motion
                                                                                                                             scattering for                                                       rPPG
                                                                                                                             synthesizing videos with
                                                                                                                             pulse signals

                                                              2022             2D and 3D CNN       ST              Yes       MTCNN to detect and           10–2 on PURE,     128       NegPCC     PURE,            HR             Reduce highly
                                                                                                                             crop coarse face areas and    5 × 10−4 on                            COHFACE                         redundant spatial
                                                                                                                             remove background             COHFACE                                                                information
                                                                                                                                                                                                                                  and motion noise

                                                              2023             X-iPPGNet           No              Yes       Performing face               10–6              128       MSE        BP4D+,           PR             No need to extract IPPG
12




                                                                                                                             segmentation for                                                     MAHNOB-                         signal, no prior
                                                                                                                             eliminating the                                                      HCI, MMSE-                      knowledge; fast
                                                                                                                             background and non-skin                                              HR, UBFC-                       convergence speed, and
                                                                                                                             areas                                                                rPPG                            low computational cost

                                                 Multi-       2018             HR-CNN              No              No        —                             10–4 on           128       MAE        COHFACE,         HR             Propose a robust
                                                 stage CNN                                                                                                 extractor, 10–1                        MAHNOB,                         uncompressed video
                                                                                                                                                           on HR                                  PURE, ECG-                      database
                                                                                                                                                           estimator                              ﬁtness

                                                              2019             STVEN, rPPGNet      Skin            Yes       Viola-Jones face detector     10–4              128, 64   NegPCC     OBF,             HR, HRV        Especially suitable for
                                                                                                                             to detect and crop coarse                                            MAHNOB-                         highly compressed
                                                                                                                             face areas and remove                                                HCI                             videos
                                                                                                                             background

                                                              2020             HeartTrack          ST              Yes       Increasing videos’ fps        3 × 10−5          32        MSE        UBFC-rPPG,       HR             Creat real-life MoLi-
                                                                                                                             with intermediate frame                                              MoLi-ppg-1,                     ppg-1 and MoLi-ppg-
                                                                                                                             synthesis                                                            MoLi-ppg-2                      2 datasets




                                                                                                                                                                                                                                                             10.3389/fbioe.2024.1420100
                                                              2021             ResNet18, PhysNet   No              Yes       Estimating a bounding         10–5              4         MCC        PURE,            HR             Fully self-supervised
                                                                                                                             box around the face and                                              COHFACE,                        training, no reliance on
                                                                                                                             adding an 50% scale                                                  MR-NIRP-Car,                    ground truth data
                                                                                                                             buffer to the box for                                                UBFC-rPPG
frontiersin.org




                                                                                                                             ensuring relative stability
                                                                                                                             of the video

                                                                                                                                                                                                                             (Continued on following page)
                                                TABLE 3 (Continued) Application of end-to-end DL methods in contactless HR estimation.
Frontiers in Bioengineering and Biotechnology




                                                                                                                                                                                                                                                        Chen et al.
                                                               Publication     DL name/           Attention        ST          Data                           Learning   Batch     Loss         Datasets     Measurement    Advantages
                                                               year            components         mechanism        feature     preprocessing                  rate       size      function
                                                 Multi-scale   2019            PhysNet            No               Yes         Viola-Jones face detector      10–4       2         NegPCC       OBF,         HR, HRV        First work to use deep
                                                 Network                                                                       to crop the face area at the                                     MAHNOB-                     ST networks for
                                                                                                                               ﬁrst frame and ﬁx the                                            HCI                         reconstructing precise
                                                                                                                               region through the                                                                           rPPG signals
                                                                                                                               following frames

                                                               2020            Siamese-rPPG       No               Yes         No                             10–4       2         NegPCC       UBFC-rPPG,   HR             Simultaneously learn
                                                                               Network                                                                                                          PURE,                       different features from
                                                                                                                                                                                                COHFACE                     two facial regions

                                                               2020            AutoHR             No               Yes         No                             —          2         NegPCC       VIPL-HR,     HR             Find out three key
                                                                                                                                                                                   and SNR      MAHNOB-                     factors (i.e., network
                                                                                                                                                                                                HCI,                        architecture, loss
                                                                                                                                                                                                MMSE-HR                     function and data
                                                                                                                                                                                                                            augmentation strategy)
                                                                                                                                                                                                                            inﬂuencing the
                                                                                                                                                                                                                            robustness and
                                                                                                                                                                                                                            generalization ability of
                                                                                                                                                                                                                            end-to-end rPPG
                                                                                                                                                                                                                            networks heavily

                                                               2021            3DCDC-T            Motion and       Yes         No                             5 × 10−2   12        Huber loss   UBFC-rPPG,   HR, RR         Avoid pre-processing
                                                                                                  appearance                                                                                    PURE,                       steps; enhance
13




                                                                                                                                                                                                COHFACE                     spatiotemporal
                                                                                                                                                                                                                            representation with rich
                                                                                                                                                                                                                            temporal context

                                                               2022            MTS                Channel and      Yes         Dlib to extract cheek and      10–4       1         PCC          COHFACE      HR, RR         Simultaneously predict
                                                                                                  spatial                      forehead for ﬁxing the                                                                       HR and RR; a small
                                                                                                                               input size                                                                                   number of parameters

                                                               2022            3D residual CNN    ST               Yes         A face detector to locate      10–4       8         Branching    OBF,         HR             Construct a new dataset
                                                                                                                               the rough face position                             loss         COHFACE,                    PHY-100; require fewer
                                                                                                                               and a skin segmentation                                          UBFC-rPPG,                  video frames
                                                                                                                               algorithm to preserve the                                        PHY-100
                                                                                                                               skin region for better
                                                                                                                               removal of background
                                                                                                                               interference

                                                               2022            PulseNet           Skin             Yes         Dlib to detect faces and       10–4       64, 128   MAE          UBFC-rPPG,   HR             Combine skin
                                                                                                                               downsample and a                                                 PURE,                       segmentation and




                                                                                                                                                                                                                                                        10.3389/fbioe.2024.1420100
                                                                                                                               segmentation algorithm                                           COHFACE,                    attention mechanisms
                                                                                                                               to generate a binary face                                        MAHNOB-                     to suppress background
                                                                                                                               mask as the ground truth                                         HCI                         noise; mutual
                                                                                                                               of skin segmentation                                                                         constraints between
                                                                                                                                                                                                                            iPPG signals and
                                                                                                                                                                                                                            average HR values
frontiersin.org




                                                               2022            CDCA-rPPGNet       ST               Yes         OpenFace to get facial         2 × 10−4   8         NegPCC       UBFC-rPPG,   HR             Better capture the subtle
                                                                                                                               landmarks                                                        PURE                        color changes

                                                                                                                                                                                                                       (Continued on following page)
Frontiers in Bioengineering and Biotechnology




                                                                                                                                                                                                                                                                                                                       Chen et al.
                                                TABLE 3 (Continued) Application of end-to-end DL methods in contactless HR estimation.

                                                                  Publication             DL name/                Attention              ST              Data                          Learning            Batch          Loss              Datasets             Measurement              Advantages
                                                                  year                    components              mechanism              feature         preprocessing                 rate                size           function
                                                                  2022                    ESA-rPPGNet             Spatial and            Yes             MTCNN for face                10–3                8              NegPCC            UBFC-rPPG,           HRV                      Effectively capture
                                                                                                                  channel                                detection                                                                          PURE                                          interchannel
                                                                                                                                                                                                                                                                                          dependencies and pixel-
                                                                                                                                                                                                                                                                                          level dependencies;
                                                                                                                                                                                                                                                                                          greatly reduce the time
                                                                                                                                                                                                                                                                                          complexity of the
                                                                                                                                                                                                                                                                                          network

                                                                  2023                    LFFG, STSC,             Skin and motion        Yes             Cascading the ensemble        10–4                32             NegPCC            UBFC-rPPG,           HR                       Strengthen the ST
                                                                                          MHFF, SP                                                       of regression trees (ERT)                                                          COHFACE,                                      correlation of multi-
                                                                                                                                                         algorithm to                                                                       FaceBio-v1                                    channel features;
                                                                                                                                                         approximately crop the                                                                                                           construct a new dataset
                                                                                                                                                         redundant background of                                                                                                          FaceBio-v1
                                                                                                                                                         the videos

                                                                  2023                    3D CNN, BiLSTM          Region                 Yes             Video re-sampling to          10–5                4              Series of         UBFC-rPPG,           HR, HRV, RR              A novel frequency-
14




                                                                                                                                                         generate positive and                                            frequency-        PURE, DEAP,                                   inspired self-supervised
                                                                                                                                                         negative samples                                                 inspired          MMVS, BP4D+                                   framework without the
                                                                                                                                                                                                                          losses                                                          need of ground truth

                                                 Transformer      2022                    PhysFormer              ST                     Yes             MTCNN face detector to        10–4                4              Curriculum        VIPL-HR,             HR, HRV, RR              Recognize ﬁne-grained
                                                                                                                                                         crop the enlarged face                                           learning          MAHNOB-                                       temporal skin color
                                                                                                                                                         area at the ﬁrst frame and                                       guided            HCI, MMSE-                                    differences; alleviate the
                                                                                                                                                         ﬁx the region through the                                        dynamic loss      HR, OBF                                       overﬁtting issue;
                                                                                                                                                         following frames                                                                                                                 complement the weak
                                                                                                                                                                                                                                                                                          temporal supervision
                                                                                                                                                                                                                                                                                          signals

                                                                  2023                    PhysFormer++            ST, cross- and         Yes             MTCNN face detector to        10–4                4              Curriculum        VIPL-HR,             HR, HRV, RR              Better exploit the
                                                                                                                  self-attention                         crop the enlarged face                                           learning          MAHNOB-                                       temporal contextual and
                                                                                                                                                         area at the ﬁrst frame and                                       guided            HCI, MMSE-                                    periodic rPPG clues
                                                                                                                                                         ﬁx the region through the                                        dynamic loss      HR, OBF
                                                                                                                                                         following frames




                                                                                                                                                                                                                                                                                                                       10.3389/fbioe.2024.1420100
                                                Abbreviations: DL, deep learning; HR, heart rate; HRV, heart rate variability; RR, respiratory rate; ST, spatio-temporal; CAN, convolutional attention network; CNN, convolutional neural network; STVEN, spatio-temporal video enhancement network; MTS, multitask
                                                Siamese; LFFG, low-level face feature generation; STSC, spatio-temporal stack convolution; MHFF, multi-hierarchical feature fusion; SP, signal predictor; CCE, categorical cross-entropy; MAE, mean absolute error; MSE, mean squared error; NegPearson, negative
                                                Pearson correlation coefﬁcient; PCC, pearson correlation coefﬁcient; MCC, maximum cross-correlation; SNR, signal-to-noise ratio.
frontiersin.org
Chen et al.                                                                                                                    10.3389/fbioe.2024.1420100




attention based on the ﬁne-grained temporal skin color differences.                 2019). Similarly, the proposed cross-veriﬁed feature disentangling
On the other hand, to alleviate the interference-induced overﬁtting                 strategy (CVD, based on CNN) enables disentangling the
issue and complement the weak temporal supervision signals,                         physiological features with non-physiological representations existing
elaborate supervision in the frequency domain is designed, which                    in a multi-scale ST map, which realizes robust multi-task physiological
helps PhysFormer learn more intrinsic rPPG-aware features. To                       measurements (Niu et al., 2020a). In addition, a DL model based on
better exploit the temporal contextual and periodic rPPG clues, the                 ResNet-18 architecture is used to judge the quality of the ST feature
PhysFormer was extended to the two-pathway SlowFast-based                           image extracted by the conventional CHROM algorithm and to
PhysFormer++ with temporal difference periodic and cross-                           determine whether it is used in the fast Fourier transform (FFT) of
attention Transformers (Yu et al., 2023). However, the                              subsequent HR estimation (Zheng et al., 2022). Similarly, for the ST
application of the Transformer to the physiological measurement                     images or time-frequency representation extracted by traditional
of rPPG is still in its infancy, and future research should focus on                algorithms, the CNN model can achieve robust HR estimation in
designing a more efﬁcient architecture while exploring a more                       continuous motion scenes (Hsu et al., 2017; Jaiswal and Meenpal,
accurate and efﬁcient ST self-attention mechanism, particularly                     2022; Chen and Li, 2023). Chen and Li (2023) applied CNN model
for long-sequence rPPG monitoring. Table 3 summarizes the                           based on ResNet101 architecture to HR reality monitoring in aerobics
application of end-to-end DL methods in contactless HR estimation.                  training with high accuracy. Jaiswal and Meenpal (2022) proposed a
    Although the end-to-end DL model shows great potential in HR                    video-based noise-less cardiopulmonary measurement, which converts
estimation, it often results in a mysterious black box model that is                the 3D videos into 2D ST Images by wavelet decomposition,
difﬁcult to understand. Therefore, optimizing the algorithm based                   suppressing the noise while preserving temporal information of the
on various factors that affect the robustness of rPPG is necessary. In              rPPG signal. ST images are provided as input to CNN, which enables
addition, multiple DL models applied at different stages of HR                      mapping the corresponding HR values under heterogeneous lighting
measurement may increase the interpretability of the process.                       conditions and continuous motion. Similarly, short-time Fourier
                                                                                    transform (STFT) can transform the 1D color signal and frequency
4.3.2 Hybrid DL model                                                               signal extracted from RGB videos to 2D time-frequency representation,
     HR estimation is classiﬁed into three phases: face video                       subsequently used to train a VGG15 DL network to estimate the pulse
processing, face BVP signal extraction, and HR computation.                         (Hsu et al., 2017).
Using DL model(s) in one phase or different DL models in                                 Temporal and spatial features are the key to accurately
various phases is deﬁned as hybrid DL, while the other phases                       extracting rPPG signals from facial video. In addition to
still use the non-DL algorithms (Figure 3).                                         processing the ST signals obtained by traditional methods, CNN
                                                                                    itself can also integrate the ST modular to improve the anti-noise
4.3.2.1 DL for face video processing                                                ability, which is often realized by added attention mechanism or
     BlazeFace is a face detection model based on MobileNetV1/                      convolution modular, for example, the proposed DeeprPPG and
V2 architecture developed by Google, while FaceMesh integrates a                    ETA-rPPGNet networks (Niu et al., 2019; Liu and Yuen, 2020; Hu
face landmark model based on BlazeFace. These two models can                        et al., 2021). Niu et al. (2019) input the ST map extracted from the
eliminate any facial redundant areas that have no impact on HR or                   video into the ResNet-18 CNN architecture integrated with channel
RR estimation to accurately locate an ROI (Bayar et al., 2022; Maity                attention and ST attention mechanism, thus outputting robust HR
et al., 2022; Pagano et al., 2022; Jewel et al., 2023; Kolosov et al., 2023;        estimation. DeeprPPG, as a lightweight rPPG estimation network
Odinaev et al., 2023). The proposed cascade residual CNN-FPNR                       without preprocessing, is based on ST ConvNets (full 3D
technique used for preprocessing and SNR enhancement facilitates                    convolution/spatial 2D convolution + temporal 1D convolution),
segmentation in low-light ambient videos and provides high frame                    allows ﬂexible ROI selection with different locations and sizes, and
quality for HR estimation (Gupta et al., 2023). The AND-rPPG method                 obtains the robust rPPG signal from multiple input skin regions (Liu
based on a 2D temporal convolution network (TCN) architecture                       and Yuen, 2020). The ETA-rPPGNet proposed by Hu et al. (2021) is
enables denoise temporal signals and action units from facial videos                comprised of a time-domain segment subnet and backbone net. The
(Lokendra and Puneet, 2022). Then, the denoised temporal signals from               feature maps of the video generated by the time-domain segment
all the facial regions are consolidated to compute the rPPG signal and              subnet can effectively reduce redundant information. At the same
estimate the HR. As a component of a two-stage DL model, rPPGRNet                   time, the integrated time-domain attention mechanism in the
based on recurrent back projection network (RBPN) can form super-                   backbone net can signiﬁcantly improve the model’s anti-noise
resolution images and then be used for HR estimation of subsequent                  (insufﬁcient light conditions and head movement) ability. ETA-
THRNet (based on 3D ResNet-10) (Yue et al., 2021). The proposed                     rPPGNet shows superior performance in compressed datasets
DeepMag based on CNN architecture enables automated magniﬁcation                    (compared with DeepPhys). Still, its short-term estimation
of subtle color and motion signals from a speciﬁc source, even in the               performance is not as good as that of EVM-CNN because it
presence of large motions of various velocities (Chen and Mcduff,                   needs to deal with redundant information. Furthermore, a novel
2020). The magniﬁed videos produced by DeepMag have fewer artifacts                 global-local interaction and supervision network (GLISNet) utilizes
and blurring than the traditional EVM method.                                       the local path to learn the representations in the original scale and
                                                                                    the global path to learn the representations in the other scale, thus
4.3.2.2 CNN for face BVP signal extraction/feature decoder                          capturing multi-scale information (Zhao et al., 2023). GLISNet can
    A depth-wise separable convolution based on 3D MobileNet                        extract and fuse pulse signals from multi-scale ROIs without heavy
enables an estimate of HR from the feature images formed by                         computational load and preserve the rich temporal features of rPPG
spatial decomposition and temporal ﬁltering of EVM (Qiu et al.,                     video to achieve accurate HR estimation.



Frontiers in Bioengineering and Biotechnology                                  15                                                            frontiersin.org
Chen et al.                                                                                                            10.3389/fbioe.2024.1420100




4.3.2.3 RNN (+CNN) for face BVP signal extraction/                          models and architectures. In the longer term, the continuous
feature decoder                                                             update and iteration of smartphones and the popularity of robots
    Long short-term memory (LSTM), a typical RNN architecture,              in public places will provide a stronger foundation for HR
enables ﬁlter rPPG signal obtained by conventional methods (POS,            contactless monitoring (Siddiqui et al., 2016; Poh and Poh, 2017;
PCA, CHROM, CWT, etc.), can more accurately identify the                    Lee et al., 2022b).
changes of HR and further evaluate the mental state or physical
function of the population (Slapnicar et al., 2019). A two-layer
LSTM was designed for regression from raw signals after                     5 Heart/pulse rate variability
normalization to estimate pulse wave signals and generate a large
scale of synthetic HR signals which is used to pre-train the LSTM               Heart rate variability (HRV) refers to the change of interval
network to prevent over-ﬁtting (Bian et al., 2019). This algorithm          time between continuous heartbeats, while pulse rate variability
can effectively alleviate the problem of insufﬁcient HR public              (PRV) refers to the change of pulse interval time in relation to the
database and achieve better performance than the baseline                   BVP signal, indicating the change of instantaneous PR/HR. Both
method (GREEN, ICA, CHROM, and POS). Maity et al. (2022)                    HRV and PRV reﬂect the ability of the autonomic nervous system
proposed a bi-directional LSTM (Bi-LSTM) network to ﬁlter the               to maintain the balance of the internal environment. The
motion distortions in the rPPG signals, which shows better-ﬁltering         difference between the two methods is that HRV is usually
capability over the discriminative signature-based ﬁltering during          calculated by ECG, while PRV is obtained by PPG signal. The
HR estimation.                                                              analysis of HRV and PRV is a useful tool for a comprehensive
    Combined with CNN architecture, LSTM may realize more                   description of autonomic dynamics and can provide useful
advanced performance. The proposed HR evaluation method                     information about changes in vagus nerve activity (which can
named Meta-rPPG was comprised of ResNet (2D CNN) for                        be used to monitor stress and mood changes) (Rajendra acharya
feature extraction and an LSTM network for rPPG estimation,                 et al., 2006).
whose performance of HR estimation was better than that of
EVM in different datasets (Lee et al., 2020; Pagano et al., 2022).
As the most common CNN architectures, U-Net or ResNet                       5.1 Relevance between HRV and PRV
combined with LSTM outperform the widely used prior-
knowledge rPPG methodology in PR estimation, for example, a                      The HRV standard deﬁnes the HRV evaluation of long-term
combination of POS and CWT (Niu et al., 2020b; Lampier et al.,              (LT; 24 h) and short-term (ST; 5 min) through time-domain,
2022). Furthermore, the combination of AlexNet, ResNet50V2, and             frequency-domain, and non-linear metrics (Malik et al., 1996). In
LSTM can extract HR information from the rPPG signal obtained by            recent years, to achieve the lowest possible power consumption and
the PCA algorithm (Alsheikhy et al., 2023).                                 computing load, the HRV evaluation index of ultra-short term
                                                                            (UST; less than 5 min) has been proposed. By combining UST
4.3.2.4 GAN for face BVP signal extraction/feature decoder                  with wearable technology or smartphone applications, one can
    GAN-based pulse feature disentanglement network (PFDNet)                assess a person’s wellbeing (mood, stress, health) while being
can extract the common robust features of rPPG and PPG pulse                user-friendly (speed and comfort) (Nussinovitch et al., 2011;
signals, and further recognize atrial ﬁbrillation from facial videos        Munoz et al., 2015; Castaldo et al., 2019; Finžgar and Podržaj,
with typical facial motions (Liu et al., 2023). The cbPPGGAN                2020). Studies have shown that PRV can be used as an effective and
framework based on CycleGAN was used to enhance raw pulse                   accurate index for estimating HRV in healthy subjects at rest as this
signals extracted using traditional approaches while estimating more        helps simplify the recording of the signals used in HRV assessment.
accurate HR under illumination variation (Yang et al., 2023).               However, under physical or mental stress, motion artifacts would
Furthermore, the proposed Dual-GAN model uses two GAN                       lead to a decrease in the level of consistency between HRV and PRV,
models to learn the mapping from the ST map to BVP and                      amongst which UST-HRV and ST-HRV may be more affected
simulate noise distribution, respectively (Lu et al., 2021). The            (Schäfer and Vagedes, 2013; Iozzia et al., 2016). It has been
Dual-GAN structure allowed for indirect supervision for noise               shown that it is possible to use rPPG signals to generate HRV
distribution and achieved better feature disentanglement for the            information in subjects with autonomic nerve excitation. Moreover,
BVP signal. This resulted in better prediction performance for HR,          the rPPG signal extracted by POS and CHROM methods is the most
HRV, and RR. Table 4 summarizes the application of hybrid DL                accurate in predicting autonomic dynamics (Van et al., 2023). In
methods in contactless HR estimation.                                       addition, the multiple simultaneously acquired BVP signals
    The interest in contactless or remote HR measurement has                extracted by the ICA algorithm seem to be able to evaluate HRV
steadily grown in healthcare and sports applications. Contactless           reliably (Favilla et al., 2019). A PhysioCam system developed by
methods involve the utilization of a video camera and image                 Davila et al. (2017) extends the application scenario of PRV
processing algorithms. Due to rapid development in ML, DL                   characterization of HRV based on the rPPG signal. Its
methods have shown signiﬁcant promise in improving the                      performance is similar to that of standard signals (ECG and
performance of conventional algorithms for contactless HR                   PPG) in three physiological conditions (rest, single deep breath,
estimation. As large labeled open-source datasets are used to               and continuous fast and shallow breathing). However, the balance of
train these algorithms, high-quality and diverse datasets are               achieving user-friendly and accurate PRV assessment (consequently
crucial for proper benchmarking and analysis of different                   HRV) in patients with multiple comorbidities is still a difﬁcult one to
methods and the future development of more complex DL                       strike at this point.



Frontiers in Bioengineering and Biotechnology                          16                                                            frontiersin.org
Frontiers in Bioengineering and Biotechnology




                                                                                                                                                                                                                                                                        Chen et al.
                                                TABLE 4 Application of hybrid DL methods in contactless HR estimation.

                                                              Publication    DL           Backbone         Attention        ST          Data                            Learning     Batch   Loss        Datasets        Measurement         Advantages
                                                              year           name         network          mechanism        feature     preprocessing                   rate         size    function

                                                 DL for       2020           DeepMag      2D CNN           —                —           —                               —            —       —           Dataset from    HR, RR              Enable automated
                                                 video                                                                                                                                                   Estepp et al.                       magniﬁcation of subtle
                                                 processing                                                                                                                                                                                  color and motion
                                                                                                                                                                                                                                             signals

                                                              2021           rPPGRNet     RBPN             —                —           —                               10–4         8       MAE         MMVS, DEAP      HR                  Recover the rPPG
                                                                                                                                                                                                                                             information during
                                                                                                                                                                                                                                             video super-resolution
                                                                                                                                                                                                                                             processing

                                                              2022           AND-rPPG     2D TCN           —                —           —                               10–3         —       SNR         UBFC-rPPG,      HR                  Mitigate the facial
                                                                                                                                                                                                         COHFACE                             expression-based noise
                                                                                                                                                                                                                                             from the temporal
                                                                                                                                                                                                                                             signa

                                                              2023           BlazeFace,   MobileNetV1/V2   —                —           Format the incoming             —            —       —           —               HR, RR              Eliminate any
                                                                             FaceMesh                                                   frame to be compatible                                                                               redundant areas of the
                                                                                                                                        with the target CNN                                                                                  face that do not
                                                                                                                                        requirements                                                                                         contribute to HR or RR
                                                                                                                                                                                                                                             estimation

                                                              2023           ICNet        Cascade CNN      —                —           EVM using the adaptive          10–2         —       —           UBFC-rPPG       HR, RR              Achieve strong
                                                                                                                                        ﬁlter to raise the frame rate                                                                        segmentation in low-
                                                                                                                                        and SNR                                                                                              light ambient videos
17




                                                 CNN for      2017           —            15-layered VGG   No               Time-       The second order                10–2         64      —           PURE,           HR                  Pioneering CNN
                                                 BVP signal                                                                 frequency   derivatives, the detrend                                         MAHNOB-                             framework for real-
                                                 extraction                                                                             ﬁltering, and the                                                HCI                                 time pulse estimation;
                                                                                                                                        chrominance ﬁltering to                                                                              developed a pulse
                                                                                                                                        enhance the averaged ROI                                                                             database called the
                                                                                                                                        signal                                                                                               Pulse from Face (PFF)

                                                              2019           EVM-CNN      3D MobileNet     No               Yes         A regression local-binary-      —            —       Euclidean   MMSE-HR         HR                  HR is directly
                                                                                                                                        features-based approach                              distance                                        estimated from a
                                                                                                                                        for face detection and                                                                               feature image obtained
                                                                                                                                        tracking                                                                                             by using spatial
                                                                                                                                                                                                                                             decomposition and
                                                                                                                                                                                                                                             temporal ﬁltering

                                                              2019           —            ResNet-18        Channel and ST   Yes         Downsampling for data           1.5 × 10−3   100     MAE         VIPL-HR,        HR                  Places focus on the
                                                                                                                                        augmentation                                                     MMSE-HR                             salient features
                                                                                                                                                                                                                                             included in rPPG-
                                                                                                                                                                                                                                             signals




                                                                                                                                                                                                                                                                        10.3389/fbioe.2024.1420100
                                                              2020           CVD          3D CNN           No               Yes         SeetaFace to detect the         5 × 10−4     —       MAE, PCC    VIPL-HR, OBF,   HR, HRV, RR         Disentangle the
                                                                                                                                        facial landmarks                                                 MMSE-HR                             physiological features
                                                                                                                                                                                                                                             with non-physiological
                                                                                                                                                                                                                                             representations; realize
frontiersin.org




                                                                                                                                                                                                                                             robust multi-task
                                                                                                                                                                                                                                             physiological
                                                                                                                                                                                                                                             measurements

                                                                                                                                                                                                                                       (Continued on following page)
                                                TABLE 4 (Continued) Application of hybrid DL methods in contactless HR estimation.
Frontiers in Bioengineering and Biotechnology




                                                                                                                                                                                                                                                                        Chen et al.
                                                              Publication    DL           Backbone            Attention      ST        Data                          Learning   Batch   Loss            Datasets         Measurement          Advantages
                                                              year           name         network             mechanism      feature   preprocessing                 rate       size    function

                                                              2020           DeeprPPG     Full 3D CNN or      No             Yes       ROI video clips pre-          2 × 10−4   64      NegPCC          PURE,            HR                   Suitable for unseen
                                                                                          spatial 2D CNN +                             obtained                                                         COHFACE,                              skin regions and
                                                                                          temporal 1D CNN                                                                                               MAHNOB-                               unseen scenarios
                                                                                                                                                                                                        HCI

                                                              2021           THRNet       3D ResNet-10        Temporalwise   Yes       rPPGRNet for super-           10–4       32      MSE             MMVS, DEAP       HR                   Solve the key rPPG
                                                                                                                                       resolution processing and                                                                              information loss
                                                                                                                                       rPPG information                                                                                       problem
                                                                                                                                       recovery

                                                              2021           ETA-         3D cascade CNN      Time-domain    Yes       Locating the ROI area and     5 × 10−3   —       NegPCC, MSE     PURE,            HR                   Reduce the noise
                                                                             rPPGNet                                                   segmenting skin to                                               COHFACE,                              interference from
                                                                                                                                       overcome the noise                                               UBFC-rPPG,                            illumination variation
                                                                                                                                                                                                        MMSE-HR                               and head movement

                                                              2022           —            ResNet-18           No             Yes       Dlib to locate cheek area     10–4       —       Cross-entropy   Self-made mask   RR                   Judge whether the
                                                                                                                                       on generated mask                                                dataset,                              input signal is correct
                                                                                                                                       datasets                                                         COHFACE                               and further ﬁlter the
                                                                                                                                                                                                                                              measured outliers

                                                              2022           —            ResNet-18           No             Yes       Dlib to detect face and       5 × 10−4   —       MSE, MAE        MAHNOB-          HR                   Preserve the feature
                                                                                                                                       KLT algorithm to                                                 HCI, VIPL-HR,                         vector of each frame in
                                                                                                                                       track ROI                                                        UBFC-rPPG,                            the video
                                                                                                                                                                                                        MMSE-HR
18




                                                              2023           —            ResNet101           No             No        Denoise and enhance for       —          —       MSE             Aerobics         HR, movement         Use the jump
                                                                                                                                       the captured actions                                             training                              connection operation,
                                                                                                                                       by CNN                                                                                                 and embed a
                                                                                                                                                                                                                                              lightweight module

                                                              2023           WaveHRV      Complex-            No             No        Came up with criteria         —          —       MAE             Stroop, UBFC-    HRV                  Preprocess noisy
                                                                                          valued CNN                                   based on biological                                              rPPG, VIPL-                           contact-based PPG
                                                                                                                                       restrictions and data                                            HR,                                   signals
                                                                                                                                       analysis to ﬁlter out noisy                                      MAHNOB-
                                                                                                                                       ground truth data                                                HCI

                                                              2023           GLISNet      2D convolution      Hierarchical   Yes       —                             2 × 10−4   —       NegPCC, MSE     PURE, UBFC-      HR                   Extract and fuse pulse
                                                                                          block and global-                                                                                             rPPG                                  signals from multi-
                                                                                          local interaction                                                                                                                                   scale ROIs with
                                                                                          block                                                                                                                                               lightweight
                                                                                                                                                                                                                                              computational load

                                                 RNN          2019           LSTM-POS,    LSTM, CNN           No             No        Viola-Jones algorithm for     10–3       —       MSE             DEAP             HR                   Aim to monitor people
                                                 (+CNN) for                  CNN-POS                                                   face detection and HSV                                                                                 with profound




                                                                                                                                                                                                                                                                        10.3389/fbioe.2024.1420100
                                                 BVP signal                                                                            masking approach for skin                                                                              intellectual and
                                                 extraction                                                                            segmentation                                                                                           multiple disabilities

                                                              2019           two-layer    LSTM                No             No        Dlib to detect facial         —          —       MSE             MMSE-HR          HR                   Overcome the problem
                                                                             LSTM                                                      landmarks                                                                                              of insufﬁcient HR
frontiersin.org




                                                                                                                                                                                                                                              public database

                                                                                                                                                                                                                                        (Continued on following page)
                                                TABLE 4 (Continued) Application of hybrid DL methods in contactless HR estimation.
Frontiers in Bioengineering and Biotechnology




                                                                                                                                                                                                                                                                        Chen et al.
                                                              Publication    DL           Backbone          Attention        ST          Data                        Learning   Batch   Loss              Datasets      Measurement          Advantages
                                                              year           name         network           mechanism        feature     preprocessing               rate       size    function

                                                              2020           Meta-rPPG    2D ResNet, LSTM   No               Yes         Dlib to detect face and     10–3       —       Ordinal           MAHNOB-       HR                   Propose a transductive
                                                                                                                                         OpenCV to track                                regression loss   HCI, UBFC-                         meta-learner to cope
                                                                                                                                                                                                          rPPG                               with the unforeseeable
                                                                                                                                                                                                                                             distributional changes
                                                                                                                                                                                                                                             during deployment

                                                              2020           RhythmNet    ResNet-18, RNN    No               Yes         SeetaFace to detect face    10–3       —       Smooth MAE        MAHNOB-       HR                   Consider the
                                                                                                                                         and localize landmarks,                                          HCI, MMSE-                         relationship of adjacent
                                                                                                                                         skin segmentation to                                             HR, VIPL-HR                        HR measurements
                                                                                                                                         remove the non-face area                                                                            from a video sequence;
                                                                                                                                                                                                                                             build a large-scale
                                                                                                                                                                                                                                             multi-modal HR
                                                                                                                                                                                                                                             database named
                                                                                                                                                                                                                                             VIPL-HR1

                                                              2022           RobustPPG    Bi-LSTM           No               No          Weighting mask to remove    —          —       MSE               PURE, RICE-   HR                   Filter the motion
                                                                                                                                         facial hair or specular                                          Motion                             distortions in the rPPG
                                                                                                                                         regions on non-                                                                                     signals
                                                                                                                                         Lambertian surfaces

                                                              2022           RGB-to-      U-Net, LSTM       No               No          Downsampling and            —          —       —                 DEAP          PR                   Need fewer data to
                                                                             PPG DNN                                                     interpolating for data                                                                              extract reliable and
                                                                                                                                         augmentation                                                                                        faster PR

                                                              2023           —            AlexNet,          No               No          Taking images of captured   10–2       —       MSE, MAE          —             HR                   Applied anywhere and
19




                                                                                          ResNet50V2,                                    video streams                                                                                       anytime without
                                                                                          LSTM                                                                                                                                               needing equipment or
                                                                                                                                                                                                                                             special hardware

                                                 GAN for      2021           Dual-GAN     GAN, CNN          Channel          Yes         —                           10–4       32      NegPCC,           UBFC-rPPG,    HR, HRV, RR          A jointly model both
                                                 BVP signal                                                                                                                             Cross-entropy     VIPL-HR,                           BVP predictor and
                                                 extraction                                                                                                                                               PURE                               noise distribution;
                                                                                                                                                                                                                                             obtain more robustness
                                                                                                                                                                                                                                             BVP representation
                                                                                                                                                                                                                                             against unseen noises

                                                              2021           PulseGAN     Speech            No               Time-       Data augmentation to        10–3       —       Adversarial,      PURE, VIPL-   HR, IBI, HRV         The error losses
                                                                                          enhancement                        frequency   balance the reference HR                       Spectrum, and     HR, BSIPL-                         deﬁned in time and
                                                                                          GAN                                            distributions of training                      Waveform          RPPG, UBFC-                        spectrum domains are
                                                                                                                                         and testing databases                          loss              RPPG,                              both employed with
                                                                                                                                                                                                          MAHNOB-                            the adversarial loss to
                                                                                                                                                                                                          HCI                                enforce the model

                                                              2023           PFDNet       GAN, CNN,         Self-attention   Yes         Viola-Jones algorithm for   10–3       16      MSE, Cross-       COHFACE,      HR, HRV              Discover the common




                                                                                                                                                                                                                                                                        10.3389/fbioe.2024.1420100
                                                                                          LSTM                                           face detection, DRMF for                       entropy           PURE,                              features of VPPG and
                                                                                                                                         location, KLT algorithm                                          VIPL-HR                            PPG pulse signals for
                                                                                                                                         for tracking                                                                                        atrial ﬁbrillation
                                                                                                                                                                                                                                             detection

                                                                                                                                                                                                                                       (Continued on following page)
frontiersin.org
Chen et al.                                                                                                                                                                                                                                                                                                                                                                                                                                                        10.3389/fbioe.2024.1420100




                                                                                                                                                                                                                                                                                                                                                                                                                        5.2 Conventional methods for contactless




                                                                                                                   consistency loss with a


                                                                                                                   generator in learning a
                                                                                                                   constraint to guide the




                                                                                                                                             Abbreviations: DL, deep learning; HR, heart rate; HRV, heart rate variability; RR, respiratory rate; ST, spatio-temporal; CNN, convolutional neural network; RNN, recurrent neural network; GAN, generative adversarial network; LSTM, long short-term memory; EVM,
                                                                                                                                             energy variance maximization; KLT, kanade lucas tomasi; DRMF, discriminative response map ﬁtting; RICE, remote sensing image cloud removing; MAE, mean absolute error; MSE, mean squared error; NegPearson, negative Pearson correlation coefﬁcient; PCC,
                                                                                                                                                                                                                                                                                                                                                                                                                        HRV/PRV estimation
                                                                                                   Advantages




                                                                                                                   robust mapping
                                                                                                                   time-frequency
                                                                                                                   Employ cycle




                                                                                                                   between two
                                                                                                                                                                                                                                                                                                                                                                                                                             Unlike the evaluation of HR or PR, the measurement of HRV or




                                                                                                                   waveforms
                                                                                                                                                                                                                                                                                                                                                                                                                        PRV requires accurate peak detection of BVP signals and
                                                                                                                                                                                                                                                                                                                                                                                                                        continuous extraction of PR and BVP signals. This usually has a
                                                                                                                                                                                                                                                                                                                                                                                                                        higher noise level and lower temporal resolution than cPPG thus
                                                                                                   Measurement




                                                                                                                                                                                                                                                                                                                                                                                                                        rendering contactless remote measurement of PRV to be more
                                                                                                                                                                                                                                                                                                                                                                                                                        complex. To achieve accurate measurement of PRV, some CV
                                                                                                                   HR, HRV




                                                                                                                                                                                                                                                                                                                                                                                                                        researchers have tried to improve the performance of the camera.
                                                                                                                                                                                                                                                                                                                                                                                                                        This often makes the process more complex, expensive, and not
                                                                                                                                                                                                                                                                                                                                                                                                                        applicable in daily life (Sun et al., 2012; Mcduff et al., 2014; Mcduff
                                                                                                                                                                                                                                                                                                                                                                                                                        et al., 2018). It seems to be a potential method to improve the
                                                                                                                   UBFC-rPPG,
                                                                                                   Datasets



                                                                                                                   BH-rPPG




                                                                                                                                                                                                                                                                                                                                                                                                                        algorithms, such as improving BVP peak recognition, improving
                                                                                                                                                                                                                                                                                                                                                                                                                        time-domain resolution, magnifying the subtle changes of
                                                                                                                                                                                                                                                                                                                                                                                                                        respiration and skin color, and combining face detection and
                                                                                                                                                                                                                                                                                                                                                                                                                        tracking (Sun et al., 2012; Melchor Rodríguez and Ramos-Castro,
                                                                                                   function

                                                                                                                   consistency




                                                                                                                                                                                                                                                                                                                                                                                                                        2018; Li et al., 2020; Pai et al., 2021; Yu et al., 2021).
                                                                                                   Loss


                                                                                                                   Cycle




                                                                                                                                                                                                                                                                                                                                                                                                                             Using the periodic variance maximization (PVM) method to
                                                                                                                   loss




                                                                                                                                                                                                                                                                                                                                                                                                                        extract the BVP signal on rPPG, and using the event-related two-
                                                                                                                                                                                                                                                                                                                                                                                                                        window algorithm to improve BVP peak recognition, contactless
                                                                                                   Batch
                                                                                                   size




                                                                                                                                                                                                                                                                                                                                                                                                                        and accurate PRV detection based on rPPG can be realized (Li et al.,
                                                                                                                   80




                                                                                                                                                                                                                                                                                                                                                                                                                        2020). Interpolating can compensate for the negative effects of a low
                                                                                                                                                                                                                                                                                                                                                                                                                        initial sample rate and improve time-domain resolution and PRV
                                                                                                   Learning




                                                                                                                                                                                                                                                                                                                                                                                                                        measurements, thus providing further strong support for the low-
                                                                                                   rate




                                                                                                                                                                                                                                                                                                                                                                                                                        cost webcam-based rPPG technique (Sun et al., 2012). A method
                                                                                                                   10–4




                                                                                                                                                                                                                                                                                                                                                                                                                        based on YCbCr chromatic aberration developed by Yu et al. (2021)
                                                                                                                                                                                                                                                                                                                                                                                                                        magniﬁes the subtle changes of skin color to make it easier to
                                                                                                   preprocessing




                                                                                                                                                                                                                                                                                                                                                                                                                        identify, and realizes the continuous extraction of BVP signals,
                                                                                                                                                                                                                                                                                                                                                                                                                        which breaks away from the limitation that conventional rPPG
                                                                                                                                                                                                                                                                                                                                                                                                                        techniques only measure a single PR instead of the whole signal.
                                                                                                                                                                                                                                                                                                                                                                                                                        Furthermore, Melchor Rodríguez and Ramos-Castro (2018) utilized
                                                                                                   Data




                                                                                                                                                                                                                                                                                                                                                                                                                        the Viola-Jones face detection algorithm and Kanade-Lucas-Tomasi
                                                                                                                   —




                                                                                                                                                                                                                                                                                                                                                                                                                        (KLT) tracking algorithm to process the video obtained by webcam,
                                                                                                   feature

                                                                                                                   frequency




                                                                                                                                                                                                                                                                                                                                                                                                                        and achieve robust rPPG PRV analysis under small-range motion
              TABLE 4 (Continued) Application of hybrid DL methods in contactless HR estimation.




                                                                                                                   Time-




                                                                                                                                                                                                                                                                                                                                                                                                                        conditions. Still, this method does not take into account more
                                                                                                   ST




                                                                                                                                                                                                                                                                                                                                                                                                                        extensive and complex motion types. Pai et al. (2021) have
                                                                                                   mechanism




                                                                                                                                                                                                                                                                                                                                                                                                                        developed an HRVCam algorithm based on a frequency
                                                                                                   Attention




                                                                                                                                                                                                                                                                                                                                                                                                                        demodulation framework (a combination of a new automated
                                                                                                                                                                                                                                                                                                                                                                                                                        adaptive bandpass ﬁlter and the discrete energy separation
                                                                                                                   No




                                                                                                                                                                                                                                                                                                                                                                                                                        algorithm (DESA)) for subjects with large changes in respiration
                                                                                                                                                                                                                                                                                                                                                                                                                        and skin color, which was used to estimate the instantaneous
                                                                                                                                                                                                                                                                                                                                                                                                                        frequency of the rPPG signal, thus improving the accuracy of
                                                                                                   Backbone
                                                                                                   network




                                                                                                                                                                                                                                                                                                                                                                                                                        estimated time-domain HRV metrics. These improved algorithms
                                                                                                                   CycleGAN




                                                                                                                                                                                                                                                                                                                                                                                                                        have achieved good results on the datasets based on traditional low-
                                                                                                                                             pearson correlation coefﬁcient; SNR, signal-to-noise ratio.




                                                                                                                                                                                                                                                                                                                                                                                                                        cost cameras and may be suitable for the promotion of rPPG
                                                                                                                                                                                                                                                                                                                                                                                                                        monitoring physiological signs. Table 2 summarizes these
                                                                                                                   cbPPGGAN




                                                                                                                                                                                                                                                                                                                                                                                                                        conventional rPPG signal extraction algorithms in contactless
                                                                                                   name




                                                                                                                                                                                                                                                                                                                                                                                                                        HRV/PRV estimation.
                                                                                                   DL
                                                                                                   Publication




                                                                                                                                                                                                                                                                                                                                                                                                                        5.3 DL model for contactless PRV estimation
                                                                                                   year

                                                                                                                   2023




                                                                                                                                                                                                                                                                                                                                                                                                                        5.3.1 End-to-end DL model
                                                                                                                                                                                                                                                                                                                                                                                                                            The measurement of HRV/PRV is based on the accurate
                                                                                                                                                                                                                                                                                                                                                                                                                        detection of HR/PR, and the DL model involved can be roughly
                                                                                                                                                                                                                                                                                                                                                                                                                        divided into end-to-end and hybrid DL. PhysNet, an end-to-end ST
                                                                                                                                                                                                                                                                                                                                                                                                                        network constructed by 3D CNN or 2D CNN + RNN, can accurately



Frontiers in Bioengineering and Biotechnology                                                                                                                                                                                                                                                                                                                                                                      20                                                            frontiersin.org
Chen et al.                                                                                                                          10.3389/fbioe.2024.1420100




   FIGURE 4
   Supervised and self-supervised learning in rPPG signal prediction. A video clip is sampled from the source video ﬁrst, then passed through the
   saliency sampler to generate the warped anchor. The anchor is passed through a PPG Estimator to get rPPG signal. If supervised training is employed, we
   employ a maximum cross-correlation (MCC) loss between the ground truth (cPPG) and predicted rPPG signal. If contrastive training is used, a random
   frequency ratio is sampled from a prior distribution. The warped clip is passed through the frequency resample to produce the negative sample,
   showing a subject with an artiﬁcially higher heart rate. This sample is passed through to produce the negative example PPG. The negative sample is again
   resampled with the inverse of random frequency ratio to produce a positive example PPG. Finally, the contrastive loss, multi-view triplet loss, is applied to
   the PPG samples, using a PSE MSE distance metric. The face images in the schematic diagram come from the Chicago Face Database (Ma et al., 2015).




evaluate the measurement metrics characterizing HRV however is                       rPPG signal prediction. Table 3 summarizes the application of
highly complex and time-consuming (Yu et al., 2019b). In addition,                   end-to-end DL methods in contactless HRV estimation.
a 3D CNN architecture without skin segmentation or other
preprocessing was developed to realize HRV measurement                               5.3.2 Hybrid DL model
(Luguev et al., 2020). More recently, an efﬁcient ST attention                           Wavelet scattering transform, a complex-valued CNN model, can
network (ESA-rPPGNet) was developed, which is composed of                            denoise an extracted rPPG signal (Odinaev et al., 2023). Combined with
ESA (based on MobileNet v3), 3D shufﬂe attention, and gated                          adaptive bandpass ﬁltering and inter-beat-interval (IBI) analysis, the
recurrent unit (GRU) (Kuang et al., 2022). ESA-rPPGNet can                           contactless detection of HRV can be achieved. This transformation has
recover high-quality rPPG signals to accurately locate the peak of                   been veriﬁed on different public datasets with satisfactory results. The
each heartbeat, thus improving the accuracy of HRV analysis and                      proposed PulseGAN framework employs a combination of waveform,
reducing the time complexity of the network. However, these                          spectrum, and adversarial losses to enable extraction of high-quality
methods are trained in a supervised manner, where PPG signals                        rPPG pulse waveforms from rough input signals obtained by
are recorded synchronously with facial videos for supervision. A                     conventional methods (e.g., CHROM) to infer reliable cardiac
novel frequency-inspired self-supervised framework for facial video-                 features (e.g., HRV) (Song et al., 2021). In addition, the cbPPGGAN
based remote physiological measurement was proposed, which                           predicts a more realistic pulse waveform and a more accurate HRV
learns to optimize rPPG estimation from multiple augmented                           estimation (Yang et al., 2023).
videos of different signal frequencies and across temporally                             Cardiovascular disease is one of the most common diseases, and
neighboring videos of similar signal frequencies, while there is no                  HRV may be a valuable indicator for predicting sudden cardiac death
demand for PPG signal originating from ground truth (Yue et al.,                     and arrhythmias. With increasing societal pressures, the youth will
2023). It has three main stages: data augmentation (involving a 3D                   increasingly experience mental health and emotional stressors. As a
Convolution layer, 3D Res-blocks, and Bi-LSTM), signal extraction                    physiological index reﬂecting stress and emotional changes, HRV
(based on 3D ResNet-10), and network optimization. Its                               monitoring helps evaluate the mental health of adolescents and
performance was better than most advanced self-supervised                            prompts early intervention from psychiatrists. Real-time monitoring
methods and equivalent to the most advanced supervised                               of HRV in various scenarios helps detect the occurrence of
methods in HR, HRV, and RR estimation. Figure 4 shows the                            cardiovascular diseases and mental diseases, thus providing an early
difference between supervised and self-supervised learning in                        detection mechanism for a variety of global health problems.



Frontiers in Bioengineering and Biotechnology                                   21                                                                  frontiersin.org
Frontiers in Bioengineering and Biotechnology




                                                                                                                                                                                                                                                                                                                  Chen et al.
                                                TABLE 5 Application of DL model in contactless BP estimation.

                                                 Publication              DNN           Backbone network                 Data preprocessing                           Learning           Batch          Loss               Datasets              BP                          Purpose
                                                 year                     type                                                                                        rate               size           function                                 computation
                                                                                                                                                                                                                                                 methods
                                                 2021                     CNN           U-Net                            Dlib to locate forehead                      10–4               16             MSE                Self-constructed      PWA                         Convert iPPG signals measured
                                                                                                                                                                                                                                                                             using a camera into cPPG signals
                                                                                                                                                                                                                                                                             measured by contact sensors

                                                 2022                     CNN           ResNet, CBAM                     ICA to separate components then              10–2               256            MSE                Self-constructed      PWA                         Estimate continuous BP based on
                                                                                                                         remove shading                                                                                                                                      spatial information of a pulse-
                                                                                                                                                                                                                                                                             wave as a function of time

                                                 2022                     CNN           ResNet                           RetinaFace and Dlib for location             5 × 10−2           —              MSE                Morph-II, Self-       PTT                         Evaluate algorithms with large
                                                                                                                                                                                                                           constructed                                       enough datasets to be effective

                                                 2023                     CNN           —                                Face and neck respectively are               —                  —              RMSE, MAPE         Self-constructed      PTT                         Solve the common problems of
                                                                                                                         extracted, tracked, and magniﬁed, then                                                                                                              rPPG including weak extracted
                                                                                                                         PCA for BSS                                                                                                                                         signals, body movements, and
                                                                                                                                                                                                                                                                             generalization with limited data
                                                                                                                                                                                                                                                                             resources

                                                 2023                     CNN           ResNet50, ResNet18,              Dlib to track and annotate ﬁve regions       —                  —              MAE                Self-constructed      PWA                         Screen the best performed
                                                                                        GoogleNet, VGG16                 based on TCM face diagnosis (heart,                                                                                                                 prediction model; investigated
22




                                                                                                                         liver, spleen, lung, and kidney)                                                                                                                    the impact of face reﬂex regions
                                                                                                                                                                                                                                                                             selection on BP prediction model

                                                 2023                     CNN           1D CNN, MLP, FCL                 Data elimination, downsampling,              10–4               64             —                  VitalDB               PWA                         Realize subject-independent and
                                                                                                                         segmentation, normalization, and                                                                                                                    highly varying BP estimation
                                                                                                                         balancing

                                                 2023                     CNN,          Xception, DenseNet121,           3D Total Solution 3DDFA framework            10–4               —              MSE                V4V, Self-            PWA                         Present an innovative,
                                                                          RNN           VGG16, Resnet50V2,               to segment the faces and extract the                                                              constructed                                       inexpensive, and time-efﬁcient
                                                                                        InceptionV3, EfﬁcientNet,        forehead, right cheek, and left cheek                                                                                                               method to estimate blood
                                                                                        FCL, LSTM                        regions                                                                                                                                             pressure using only a smartphone
                                                                                                                                                                                                                                                                             camera

                                                 2023                     CNN,          Multitask cascade CNN,           MTCNN to locate ﬁve facial landmarks,        2 × 10−3           —              —                  rPPG, Dynamic,        PWA                         Prevent overﬁtting and
                                                                          GAN           InfoGAN                          skin detector to ﬁlter out non-skin                                                               TVGH, Self-                                       compensate for the lack of data
                                                                                                                         parts, upsample and interpolate to                                                                constructed
                                                                                                                         enhance the physiological information

                                                                                                                                                                      10–3




                                                                                                                                                                                                                                                                                                                  10.3389/fbioe.2024.1420100
                                                 2023                     CNN,          1D CNN, BiGRU                    Wavelet transforme to remove the                                32             CCE                Self-constructed      PWA                         Consider the physiological
                                                                          RNN                                            baseline drift, Butterworth bandpass                                                                                                                relationship between diastole and
                                                                                                                         ﬁlter to remove the high-frequency                                                                                                                  systole
                                                                                                                         noise

                                                Abbreviations: DL, deep learning; BP, blood pressure; DNN, deep neural network; CNN, convolutional neural network; RNN, recurrent neural network; GAN, generative adversarial network; LSTM, long short-term memory; PWA, pulse wave analysis; PTT, pulse
frontiersin.org




                                                transit time; CBAM, convolutional block attention module; MLP, multilayer perceptron; FCL, fully connected layer; BiGRU, bidirectional gated recurrent unit; CCE, categorical cross-entropy; MAE, mean absolute error; MSE, mean squared error; RMSE, root mean
                                                squared error; MAPE, mean absolute percentage error; TVGH, Taipei Veterans General Hospital.
Chen et al.                                                                                                                10.3389/fbioe.2024.1420100




6 Blood pressure                                                                layers and rapid training convergence. It can achieve its best
                                                                                performance of BP estimation from facial videos. The DL
    In the ﬁeld of remote healthcare, non-invasive continuous BP                algorithm based on the U-Net structure developed by Bousefsaf
measurement has become a growing topic. Classic non-invasive BP                 et al. (2021) can convert the rPPG signal acquired by wavelet
measurement techniques can obtain spontaneous systolic blood                    transform into the cPPG signal, and successfully estimate BP
pressure (SBP) and diastolic blood pressure (DBP) at a point in                 from the cPPG signal. However, the videos involved in this study
time while invasive BP measurement techniques provide continuous                were captured by a fast camera, whose signals do not completely
BP monitoring. These techniques are however not suitable for long-              reﬂect those constituted from frames delivered by conventional
term monitoring due to discomfort and are generally used in intensive           cameras or webcams. Lin et al. (2023) proposed a method based
care units. With the development of telemedicine, the demand for non-           on video magniﬁcation and DL which reduces the inﬂuence of
invasive continuous BP monitoring will continue to increase.                    interferences from human skin characteristics, breathing, and the
                                                                                external environment by extracting dual-path time series from facial
                                                                                video. This resulted in a highly precise estimation of vital signs. In
6.1 rPPG for contactless BP estimation                                          this model, although the learning-based video motion magniﬁcation
                                                                                (VMM) algorithm can achieve the best accuracy, EVAM can better
    The research shows that the pulse transit time (PTT) determined             balance the running time and accuracy, while the small two-stage
by BP can be expressed not only by the time lag between the R wave              CNN algorithm can predict BP by extracting features from stable
of ECG and a subsequent pulse wave but also by the time lag between             time series rather than the whole image, thus maintaining the
two PPG’s measured at different body locations. The principle of                effectiveness of training under limited samples.
measuring BP by rPPG technology is based on its recognition of PTT
(Geddes et al., 1981; Nitzan et al., 2002; Mukkamala et al., 2015;              6.2.2 Hybrid CNN model
Sugita et al., 2015; Jeong and Finkelstein, 2016; Secerbegovic et al.,               Using different CNN models in one phase or different phases is
2016; Zhou et al., 2019; Fan et al., 2020). In addition to PTT-based            deﬁned as a hybrid CNN model. Iuchi et al. (2022) proposed a CNN
methods, cufﬂess BP measurements are implemented by pulse                       architecture based on ResNet and CBAM, which established the
arrival time (PAT, which requires an ECG sensor and a PPG                       relationship model between spatial information of facial pulse waves
sensor), pulse wave velocity (PWV, which requires two PPG                       and BP, while the pattern of pulse contour-wise contribution pattern
sensors), and pulse wave analysis (PWA, which requires a PPG                    reﬂects the relationship between percussion wave and dicrotic wave. It
sensor) (Mccombie et al., 2006; Kim et al., 2015; Liu et al., 2017; El-         was able to achieve its purpose of extracting continuous BP from RGB
Hajj and Kyriacou, 2020). On devices, it seems feasible for near-               video. Wu et al. (2022) proposed three customized CNNs (Feature-
infrared cameras and smartphones to obtain rPPG signals that can                Based Networks, Signal-Based Networks, and Feature-Signal-
characterize PTT. The accuracy is however affected by noise and                 Combined Networks) based on residual blocks from ResNet, which
motion artifacts (Krejcar et al., 2009; Chandrasekaran et al., 2013;            use physiological indicators (including HR, HRV, BMI, and PTT) and
Visvanathan et al., 2013). The development and optimization of                  multi-channel rPPG signals as model inputs. These calibration-free
algorithms is an effective means to achieve accurate contactless BP             characteristics greatly improve the convenience, expand the application
measurement. The development of AI represented by DL has                        scope, and are widely veriﬁed in a large number of datasets of real
brought revolutionary changes to contactless BP measurement.                    patients who require BP monitoring. However, a single training dataset,
                                                                                long BP measurement time, and video resolution are vital factors that
                                                                                limit the generalization ability of the model. Joung et al. (2023)
6.2 DL model for contactless BP estimation                                      developed the PPG2BP-Net [(comprises a comparative paired 1D
                                                                                CNNs, one multi-layer perceptron (MLP), and one fully connected
     Research shows that artiﬁcial neural networks (ANN) can extract            layer (FCL)] based on the large sample database with highly varying
BP signals from face and ﬁnger videos (Lamonaca et al., 2013; Gonzalez          intrasubject BP which enabled the measurement of varying BP
et al., 2018; Luo et al., 2019). BP estimation algorithm based on DNN is        accurately in new daily users as the proposed subject-independent
one of the main research directions of continuous non-invasive BP               approach is regenerative for a new subject.
monitoring by feeding features or waveforms to a neural network.
Compared with the conventional ML-based measurement methods, DL                 6.2.3 Hybrid DL model
models have a stronger ability to learn high-dimensional features and a             Using CNN and DNN models at the same time to realize BP
better ﬁt for complex nonlinear relationships.                                  estimation is deﬁned as a hybrid DL model. Hybrid DL models,
                                                                                including CNN, LSTM, and FCL, developed by Hamoud et al.
6.2.1 Single CNN model                                                          (2023), can predict BP from images of ROI cropped from each
    Using only one CNN model in one phase to realize BP                         frame of the video with just a smartphone. While this hybrid model
estimation is deﬁned as a single CNN model. The abilities of                    establishes a link between BP and RR, there is a lack of datasets
various DL algorithms (RhythmNet, GoogleNet, CNN with                           including populations with skin color changes and hypertension for
network regularization and attention module, ResNet50,                          veriﬁcation. Cheng et al. (2023) proposed a multi-stage DL model
ResNet18, VGG16 with BN layer, Small-rPGGNET, lightweight                       based on rPPG signal, which combines CNN and bidirectional GRU
VGG16) to deal with RGB green channel 1D signal are                             (a variant network of LSTM) neural networks to automatically
compared (Xing et al., 2023). Among them, the simpliﬁed                         extract different morphological features of SBP and DBP
lightweight VGG16 network has the advantages of fewer network                   waveforms. The proposed bidirectional GRU can establish the



Frontiers in Bioengineering and Biotechnology                              23                                                            frontiersin.org
Chen et al.                                                                                                                  10.3389/fbioe.2024.1420100




feature association between future information and past                         of medical and health data involves many departments, including
information, which solves the time series data features that are                medical institutions, AI suppliers, medical information management
forgotten, thus reducing workload and improving the accuracy of BP              departments, etc. They are responsible for data collection, mining,
measurement. Wu et al. (2023) proposed a multi-model structure,                 storage, application and transmission. Therefore, the relevant
including face rPPG signal extraction (using multi-task cascade                 departments are supposed to establish a security management
CNN), time difference feature extraction, the DL model                          system, series standard operating procedures, and a credible network
architecture, model selection with subject information                          security environment, strengthen supervision, reasonably utilize
(considering the inﬂuence of BMI and age on BP), and synthetic                  medical and health data in accordance with regulations, strictly
data generation with InfoGAN (generates speciﬁed data by learning               standardize data use rights and data access control to protect data
mutual information between latent noise and observations) to                    privacy and data security. Besides the concern about data privacy,
eliminate overﬁtting by the DL model and compensate for the                     another factor that inﬂuences remote contactless physiological
lack of data. It was able to achieve good BP estimation on                      monitoring must be considered, that is, the poor generalization of
multiple rPPG datasets. Table 5 summarizes the application of                   current task-speciﬁc algorithms, which causes weak accessibility for
the DL model in contactless BP estimation.                                      underserved populations. Generalist medical AI (GMAI), as a new
     Hypertension is the leading cause of death worldwide and a key             concept proposed in recent years, can perform a variety of tasks using
risk factor for many serious diseases, including cardiovascular diseases        minimal or no task-speciﬁc labeled data (Moor et al., 2023). However,
such as stroke and heart failure. BP is a major vital sign and must be          the development of GMAI usually founds on massive datasets, which
monitored regularly for early detection, prevention, and treatment of           brings about privacy issues. Therefore, when applying GMAI to the ﬁeld
cardiovascular disease. Conventional BP measurement techniques                  of CV, we must consider the ethical issues and security risks involved, so
(invasive or cuff-based) are impractical, intermittent, and                     that it can develop in a direction beneﬁcial to accessible remote
uncomfortable for patients. The method based on rPPG can realize                physiological monitoring for human health.
the contactless monitoring of BP with improved patient comfort and                   This paper aims to provide an in-depth and comprehensive
mobility. CV-based methods can fully combine the advantages of                  literature review of the existing and proposed Artiﬁcial Intelligence
computer algorithms and can extract key information characterizing              methods with a focus on computer vision and deep learning in
BP from simple images or videos. With the development of DL, an                 contactless physiological monitoring. Contactless physiological
exciting new ﬁeld for contactless and continuous BP monitoring based            monitoring techniques based on images or video represented by
on rPPG has been opened up. This will have a signiﬁcant and                     rPPG have been applied in the evaluation of microcirculation
transformative impact on monitoring the vital signs of patients,                perfusion, respiratory rate, oxygen saturation, heart rate, heart
particularly those with high cardiovascular risk factors or diseases.           rate variability, and blood pressure while overcoming the
It is encouraging to see a great amount of interest from both                   limitations of conventional contact physiological measurements.
researchers and industry alike. While there are still challenges                The development of deep learning has injected new vitality into
ahead, the continuous and relentless momentum of research                       this ﬁeld. Alongside continuous optimization of traditional
provides hope for future PPG-based non-invasive, cuff-less, and                 algorithms, the gradual maturity of deep learning algorithms, and
continuous BP monitoring devices in the near future.                            the miniaturization of imaging equipment, there is hope that these
                                                                                advancements will contribute greatly to comfortable, portable, and
                                                                                cost-effective remote healthcare services in the near future.
7 Limitations, prospects, and
conclusion
                                                                                Author contributions
     There is already a tremendous amount of real-world applications
for CV, and the technology is still young. Besides Healthcare,                       WC: Conceptualization, Investigation, Writing–original draft. ZY:
Autonomous vehicles, Google Translate app, Facial recognition,                  Investigation, Writing–review and editing. LL: Writing–review and
Real-time sports tracking, Agriculture, and Manufacturing are                   editing. RL: Resources, Writing–review and editing. AZ:
inseparable from the popularization of CV. As humans and                        Investigation, Writing–review and editing. ZQ: Writing–review and
machines continue to partner, the human workforce will be freed                 editing. JHA: Writing–review and editing. JHE: Writing–review and
up to focus on higher-value tasks because the machines will automate            editing. BL: Conceptualization, Funding acquisition, Project
processes that rely on image recognition. However, the popularity of AI         administration, Resources, Supervision, Writing–review and editing.
will bring some problems. Data privacy issues are particularly common
and prominent in the ﬁeld of CV. With the open-source of a large
number of datasets such as COHFACE, MAHNOB, and PURE,                           Funding
extensive videos and photographs containing face or identity
information are disclosed. In the context of big data, in addition to               The author(s) declare that ﬁnancial support was received for the
adopting technical measures including anonymization, differential               research, authorship, and/or publication of this article. This work
privacy, local differential privacy, and homomorphic encryption,                was supported by Beijing Hospitals Authority Clinical medicine
strengthening data management is a another vital means to balance               Development of special funding support (code: YGLX202314),
medical data sharing and privacy security. However, the application of          National Natural Science Foundation of China (code: 82272581),
these data privacy protection technologies needs to consider their              Yunnan Provincial Science and Technology Talents and Platform
efﬁciency and impact on data availability. The security management              Project (code: 202105AF150050), Beijing Hospitals Authority’s



Frontiers in Bioengineering and Biotechnology                              24                                                              frontiersin.org
Chen et al.                                                                                                                                                           10.3389/fbioe.2024.1420100




Ascent Plan (code: DFL20240402), and Beijing Municipal Health                                            Publisher’s note
Commission (BJRITO-RDP-2024).
                                                                                                             All claims expressed in this article are solely those of
                                                                                                         the authors and do not necessarily represent those of
Conﬂict of interest                                                                                      their afﬁliated organizations, or those of the publisher,
                                                                                                         the editors and the reviewers. Any product that may be
    The authors declare that the research was conducted in the                                           evaluated in this article, or claim that may be made
absence of any commercial or ﬁnancial relationships that could be                                        by its manufacturer, is not guaranteed or endorsed by
construed as a potential conﬂict of interest.                                                            the publisher.



References
   Abdulrahaman, L. Q. (2023). Two-stage motion artifact reduction algorithm for rPPG                      el-Hajj, C., and Kyriacou, P. A. (2020). A review of machine learning techniques
signals obtained from facial video recordings. Arabian J. Sci. Eng. 49, 2925–2933. doi:10.               in photoplethysmography for the non-invasive cuff-less measurement of blood
1007/s13369-023-07845-2                                                                                  pressure. Biomed. Signal Process. Control 58, 101870. doi:10.1016/j.bspc.2020.
                                                                                                         101870
  Aloimonos, Y., and Rosenfeld, A. (1991). Computer vision. Science 253 (5025),
1249–1254. doi:10.1126/science.1891713                                                                     Esteva, A., Chou, K., Yeung, S., Naik, N., Madani, A., Mottaghi, A., et al. (2021). Deep
                                                                                                         learning-enabled medical computer vision. npj Digit. Med. 4 (1), 5. doi:10.1038/s41746-
  Alsheikhy, A., Said, Y. F., Shawly, T., and Lahza, H. (2023). A model to predict heartbeat rate
                                                                                                         020-00376-2
using deep learning algorithms. Healthcare 11 (3), 330. doi:10.3390/healthcare11030330
                                                                                                           Fan, X., Wang, J., and Bayes, H. (2015). Proceedings of the 20th international
  Bayar, N., Guzel, K., and Kumlu, D. (2022). “A novel BlazeFace based pre-processing
                                                                                                         conference on intelligent user interfaces, 405–416. doi:10.1145/2678025.2701364
for MobileFaceNet in face veriﬁcation,” in proceedings of the 2022 45th International
Conference on Telecommunications and Signal Processing, TSP 2022, USA, 13-15 July                          Fan, X., Ye, Q., Yang, X., and Choudhury, S. D. (2020). Robust blood pressure
2022.                                                                                                    estimation using an RGB camera. J. Ambient Intell. Humaniz. Comput. 11 (11),
                                                                                                         4329–4336. doi:10.1007/s12652-018-1026-6
  Bian, M., Peng, B., Wang, W., and Dong, J. (2019). An accurate LSTM based video
heart rate estimation method. Pattern Recognit. Comput. Vis., 409–417. doi:10.1007/                        Favilla, R., Zuccala, V. C., and Coppini, G. (2019). Heart rate and heart rate variability
978-3-030-31726-3_35                                                                                     from single-channel video and ICA integration of multiple signals. IEEE J. Biomed.
                                                                                                         Health Inf. 23 (6), 2398–2408. doi:10.1109/jbhi.2018.2880097
  Boccignone, G., D’Amelio, A., Ghezzi, O., Grossi, G., and Lanzarotti, R. (2023). An
evaluation of non-contact photoplethysmography-based methods for remote                                    Finžgar, M., and Podržaj, P. (2018). A wavelet-based decomposition method for a robust
respiratory rate estimation. Sensors 23 (7), 3387. doi:10.3390/s23073387                                 extraction of pulse rate from video recordings. PeerJ 6, e5859. doi:10.7717/peerj.5859
  Bousefsaf, F., Djeldjli, D., Ouzar, Y., Maaoui, C., and Pruski, A. (2021). iPPG                          Finžgar, M., and Podržaj, P. (2020). Feasibility of assessing ultra-short-term pulse rate
2 cPPG: reconstructing contact from imaging photoplethysmographic signals                                variability from video recordings. PeerJ 8, e8342. doi:10.7717/peerj.8342
using U-Net architectures. Comput. Biol. Med. 138, 104860. doi:10.1016/j.
                                                                                                           Gambi, E., Agostinelli, A., Belli, A., Burattini, L., Cippitelli, E., Fioretti, S., et al. (2017).
compbiomed.2021.104860
                                                                                                         Heart rate detection using microsoft kinect: validation and comparison to wearable
  Bousefsaf, F., Pruski, A., and Maaoui, C. (2019). 3D convolutional neural networks for                 devices. Sensors 17 (8), 1776. doi:10.3390/s17081776
remote pulse rate measurement and mapping from facial video. Appl. Sci. 9 (20), 4364.
                                                                                                           Geddes, L. A., Voelz, M. H., Babbs, C. F., Bourland, J. D., and Tacker, W. A. (1981).
doi:10.3390/app9204364
                                                                                                         Pulse transit time as an indicator of arterial blood pressure. Psychophysiology 18 (1),
  Buda, A. J., Pinsky, M. R., Ingels, N. B., Daughters, G. T., II, Stinson, E. B., and                   71–74. doi:10.1111/j.1469-8986.1981.tb01545.x
Alderman, E. L. (1979). Effect of intrathoracic pressure on left ventricular performance.
                                                                                                           Gideon, J., and Stent, S. (2021). “The way to my heart is through contrastive learning: remote
N. Engl. J. Med. 301 (9), 453–459. doi:10.1056/nejm197908303010901
                                                                                                         photoplethysmography from unlabelled video,” in proceedings of the Proceedings of the IEEE
  Castaldo, R., Montesinos, L., Melillo, P., James, C., and Pecchia, L. (2019). Ultra-short              International Conference on Computer Vision, USA, 20-23 June 1995.
term HRV features as surrogates of short term HRV: a case study on mental stress
                                                                                                           Gonzalez, VIEJO C., Fuentes, S., Torrico, D., and Dunshea, F. R. (2018). Non-contact
detection in real life. BMC Med. Inf. Decis. Mak. 19 (1), 12. doi:10.1186/s12911-019-
                                                                                                         heart rate and blood pressure estimations from video analysis and machine learning
0742-y
                                                                                                         modelling applied to food sensory responses: a case study for chocolate. Sensors 18 (6),
  Chandrasekaran, V., Dantu, R., Jonnada, S., Thiyagaraja, S., and Subbu, K. P. (2013).                  1802. doi:10.3390/s18061802
Cufﬂess differential blood pressure estimation using smart phones. IEEE Trans. Biomed.
                                                                                                           Guazzi, A. R., Villarroel, M., Jorge, J., Daly, J., Frise, M. C., Robbins, P. A., et al. (2015).
Eng. 60 (4), 1080–1089. doi:10.1109/tbme.2012.2211078
                                                                                                         Non-contact measurement of oxygen saturation with an RGB camera. Biomed. Opt.
   Chan, P., Wong, G., Dinh Nguyen, T., McNeil, J., and Hopper, I. (2019). Estimation of                 Express 6 (9), 3320–3338. doi:10.1364/boe.6.003320
respiratory rate using infrared video in an inpatient population: an observational study.
                                                                                                           Gudi, A., Bittner, M., and van Gemert, J. (2020). Real-time webcam heart-rate and
J. Clin. Monit. Comput. 34 (6), 1275–1284. doi:10.1007/s10877-019-00437-2
                                                                                                         variability estimation with clean ground truth for evaluation. Appl. Sci. 10 (23), 8630.
  Charlton, P. H., Birrenkott, D. A., Bonnici, T., Pimentel, M. A. F., Johnson, A. E. W.,                doi:10.3390/app10238630
Alastruey, J., et al. (2018). Breathing rate estimation from the electrocardiogram and
                                                                                                           Gupta, A., Ravelo-Garcia, A. G., and Dias, F. M. (2022). A motion and illumination
photoplethysmogram: a review. IEEE Rev. Biomed. Eng. 11, 2–20. doi:10.1109/rbme.
                                                                                                         resistant non-contact method using undercomplete independent component analysis
2017.2763681
                                                                                                         and levenberg-marquardt algorithm. IEEE J. Biomed. Health Inf. 26 (10), 4837–4848.
  Chaves-Gonzalez, J. M., Vega-Rodriguez, M. A., Gomez-Pulido, J. A., and Sánchez-                       doi:10.1109/jbhi.2022.3144677
Pérez, J. M. (2010). Detecting skin in face recognition systems: a colour spaces study.
                                                                                                           Gupta, K., Sinhal, R., and Badhiye, S. S. (2023). Remote photoplethysmography-based
Digit. Signal Process. 20 (3), 806–823. doi:10.1016/j.dsp.2009.10.008
                                                                                                         human vital sign prediction using cyclical algorithm. J. Biophot. 17, e202300286. doi:10.
   Cheng, H., Xiong, J., Chen, Z., et al. (2023). Deep learning-based non-contact IPPG                   1002/jbio.202300286
signal blood pressure measurement research. Sensors 23 (12), 5528. doi:10.3390/
                                                                                                           Gupta, P., Bhowmick, B., and Pal, A. (2020). MOMBAT: heart rate monitoring from
s23125528
                                                                                                         face video using pulse modeling and Bayesian tracking. Comput. Biol. Med. 121, 103813.
  Chen, W., and Li, M. (2023). Standardized motion detection and real time heart rate                    doi:10.1016/j.compbiomed.2020.103813
monitoring of aerobics training based on convolution neural network. Prev. Med. 174,
                                                                                                           Hamoud, B., Kashevnik, A., Othman, W., and Shilov, N. (2023). Neural network
107642. doi:10.1016/j.ypmed.2023.107642
                                                                                                         model combination for video-based blood pressure estimation: new approach and
  Chen, W., and Mcduff, D. (2020). DeepMag: source-speciﬁc change magniﬁcation                           evaluation. Sensors 23 (4), 1753. doi:10.3390/s23041753
using gradient ascent. ACM Trans. Graph. 40 (1), 1–14. doi:10.1145/3408865
                                                                                                           Harford, M., Villarroel, M., Jorge, J., Redfern, O., Finnegan, E., Davidson, S., et al.
  Cho, Y., Julier, S. J., Marquardt, N., and Bianchi-Berthouze, N. (2017). Robust                        (2022). Contactless skin perfusion monitoring with video cameras: tracking
tracking of respiratory rate in high-dynamic range scenes using mobile thermal                           pharmacological vasoconstriction and vasodilation using photoplethysmographic
imaging. Biomed. Opt. Express 8 (10), 4480. doi:10.1364/boe.8.004480                                     changes. Physiol. Meas. 43 (11), 115001. doi:10.1088/1361-6579/ac9c82
  Davila, M. I., Lewis, G. F., and Porges, S. W. (2017). The PhysioCam: a Novel non-                       Haugg, F., Elgendi, M., and Menon, C. (2023). GRGB rPPG: an efﬁcient low-
Contact sensor to measure heart rate variability in clinical and ﬁeld applications. Front.               complexity remote photoplethysmography-based algorithm for heart rate estimation.
Public Health 5, 300. doi:10.3389/fpubh.2017.00300                                                       Bioengineering 10 (2), 243. doi:10.3390/bioengineering10020243




Frontiers in Bioengineering and Biotechnology                                                       25                                                                                    frontiersin.org
Chen et al.                                                                                                                                                10.3389/fbioe.2024.1420100




  He, L., Alam, K. S., Ma, J., Burkholder, E., Chung Chu, W. C., Iqbal, A., et al. (2021).         potential for cufﬂess blood pressure monitoring. IEEE Trans. Biomed. Eng. 62 (11),
“Remote photoplethysmography heart rate variability detection using signal to noise                2657–2664. doi:10.1109/tbme.2015.2440291
ratio bandpass ﬁltering,” in 2021 IEEE International Conference on Digital Health
                                                                                                     Kocsis, L., Herman, P., and Eke, A. (2006). The modiﬁed Beer-Lambert law revisited.
(ICDH), China, 5-10 Sept. 2021, 133–141. doi:10.1109/icdh52753.2021.00025
                                                                                                   Phys. Med. Biol. 51 (5), N91–N98. doi:10.1088/0031-9155/51/5/n02
  Helmy, M., Truong, T. T., Jul, E., and Ferreira, P. (2023). Deep learning and computer
                                                                                                     Kolosov, D., Kelefouras, V., Kourtessis, P., and Mporas, I. (2023). Contactless camera-
vision techniques for microcirculation analysis: a review. Patterns 4 (1), 100641. doi:10.
                                                                                                   based heart rate and respiratory rate monitoring using AI on hardware. Sensors 23 (9),
1016/j.patter.2022.100641
                                                                                                   4550. doi:10.3390/s23094550
 He, Q., and Wang, R. K. (2022). Imaging-photoplethysmography-guided optical
                                                                                                     Kong, L., Zhao, Y., Dong, L., Jian, Y., Jin, X., et al. (2013). Non-contact detection of
microangiography. Opt. Lett. 47 (9), 2302. doi:10.1364/ol.452326
                                                                                                   oxygen saturation based on visible light imaging device using ambient light. Opt. Express
  Hsu, G. S., Ambikapathi, A., and Chen, M. S. (2017). “Deep learning with time-                   21 (15), 17464. doi:10.1364/oe.21.017464
frequency representation for pulse estimation from facial videos,” in proceedings of the
                                                                                                     Krejcar, O., Slanina, Z., Stambachr, J., et al. (2009). “Noninvasive continuous blood
IEEE International Joint Conference on Biometrics, IJCB, USA, 15 – 18 September,
                                                                                                   pressure measurement and GPS position monitoring of patients,” in proceedings of the
2024.
                                                                                                   IEEE Vehicular Technology Conference, China, 8-10 June 1994.
  Hsu, S.-Y., Chen, L.-W., Huang, R.-W., Tsai, T. Y., Hung, S. Y., Cheong, D. C. F., et al.
                                                                                                     Kuang, H., Lv, F., Ma, X., and Liu, X. (2022). Efﬁcient spatiotemporal attention
(2023). Quantization of extraoral free ﬂap monitoring for venous congestion with deep
                                                                                                   network for remote heart rate variability analysis. Sensors 22 (3), 1010. doi:10.3390/
learning integrated iOS applications on smartphones: a diagnostic study. Int. J. Surg.
                                                                                                   s22031010
Lond. Engl. 109 (6), 1584–1593. doi:10.1097/js9.0000000000000391
                                                                                                     Kumar, M., Veeraraghavan, A., and Sabharwal, A. (2015). DistancePPG: robust non-
  Hsu, Y., Lin, Y. L., and Hsu, W. (2014). “Learning-based heart rate detection from
                                                                                                   contact vital signs monitoring using a camera. Biomed. Opt. Express 6 (5), 1565–1588.
remote photoplethysmography features,” in proceedings of the ICASSP, IEEE
                                                                                                   doi:10.1364/boe.6.001565
International Conference on Acoustics, Speech and Signal Processing - Proceedings,
USA, 14-19 April 2014.                                                                                Lai, M., van der Stel, S. D., Groen, H. C., van Gastel, M., Kuhlmann, K. F. D., Ruers, T.
                                                                                                   J. M., et al. (2022). Imaging PPG for in vivo human tissue perfusion assessment during
  Huang, N. E., Shen, Z., Long, S. R., Wu, M. C., Shih, H. H., Zheng, Q., et al. The
                                                                                                   surgery. J. Imaging 8 (4), 94. doi:10.3390/jimaging8040094
empirical mode decomposition and the Hilbert spectrum for nonlinear and non-
stationary time series analysis. Proc. R. Soc. a-Mathematical Phys. Eng. Sci., 1998, 454:            Lamonaca, F., Barbe, K., Kurylyak, Y., et al. (2013). Application of the artiﬁcial neural
903–995. doi:10.1098/rspa.1998.0193                                                                network for blood pressure evaluation with smartphones; proceedings of the proceedings
                                                                                                   of the 2013 IEEE 7th international conference on intelligent data acquisition and
  Huang, R.-W., Tsai, T.-Y., Hsieh, Y.-H., Hsu, C. C., Chen, S. H., Lee, C. H., et al.
                                                                                                   advanced computing systems. IDAACS 2013, F.
(2023). Reliability of postoperative free ﬂap monitoring with a novel prediction model
based on supervised machine learning. Plastic Reconstr. Surg. 152 (5), 943e–52e. doi:10.             Lampier, L. C., ValadãO, C. T., Silva, L. A., Delisle-Rodríguez, D., Caldeira, E. M. d.
1097/prs.0000000000010307                                                                          O., and Bastos-Filho, T. F. (2022). A deep learning approach to estimate pulse rate by
                                                                                                   remote photoplethysmography. Physiol. Meas. 43 (7), 075012. doi:10.1088/1361-6579/
  Huang, R.-Y., and Dung, L.-R. (2016). Measurement of heart rate variability
                                                                                                   ac7b0b
using off-the-shelf smart phones. Biomed. Eng. Online 15, 11. doi:10.1186/
s12938-016-0127-8                                                                                    Lan, T., Li, G., and Lin, L. (2022). A non-contact oxygen saturation detection method
                                                                                                   based on dynamic spectrum. Infrared Phys. Technol. 127, 104421. doi:10.1016/j.
   Hu, M., Qian, F., Guo, D., Wang, X., He, L., and Ren, F. (2021). ETA-rPPGNet:
                                                                                                   infrared.2022.104421
effective time-domain attention network for remote heart rate measurement. IEEE
Trans. Instrum. Meas. 70, 1–12. doi:10.1109/tim.2021.3058983                                         LáZARO, J., Nam, Y., Gil, E., Laguna, P., and Chon, K. H. (2015). Respiratory rate
                                                                                                   derived from smartphone-camera-acquired pulse photoplethysmographic signals.
  Hu, M., Qian, F., Wang, X., He, L., Guo, D., and Ren, F. (2022). Robust heart rate
                                                                                                   Physiol. Meas. 36 (11), 2317–2333. doi:10.1088/0967-3334/36/11/2317
estimation with spatial–temporal attention network from facial videos. IEEE Trans.
Cognitive Dev. Syst. 14 (2), 639–647. doi:10.1109/tcds.2021.3062370                                  Lee, C. H. O. L. E. E., Cho, A., Lee, S., and Whang, M. (2019). Vision-based
                                                                                                   measurement of heart rate from ballistocardiographic head movements using
  Humphreys, K., Ward, T., and Markham, C. (2007). Noncontact simultaneous dual
                                                                                                   unsupervised clustering. Sensors 19 (15), 3263. doi:10.3390/s19153263
wavelength photoplethysmography: a further step toward noncontact pulse oximetry.
Rev. Sci. Instrum. 78 (4), 044304. doi:10.1063/1.2724789                                             Lee, E., Chen, E., and Lee, C. Y. (2020). Meta-rPPG: remote heart rate estimation using a
                                                                                                   transductive meta-learner; proceedings of the lecture notes in computer science including
  Iozzia, L., Cerina, L., and Mainardi, L. (2016). Relationships between heart-rate
                                                                                                   subseries lecture notes in artiﬁcial intelligence and lecture notes. Bioinformatics. doi:10.
variability and pulse-rate variability obtained from video-PPG signal using ZCA.
                                                                                                   1007/978-3-030-58583-9_24
Physiol. Meas. 37 (11), 1934–1944. doi:10.1088/0967-3334/37/11/1934
                                                                                                     Lee, H., Cho, A., and Whang, M. (2021). Fusion method to estimate heart rate
  Iuchi, K., Miyazaki, R., Cardoso, G. C., Ogawa-Ochiai, K., and Tsumura, N. (2022).
                                                                                                   from facial videos based on RPPG and RBCG. Sensors 21 (20), 6764. doi:10.3390/
Blood pressure estimation by spatial pulse-wave dynamics in a facial video. Biomed. Opt.
                                                                                                   s21206764
Express 13 (11), 6035. doi:10.1364/boe.473166
                                                                                                     Lee, H., Ko, H., Chung, H., Nam, Y., Hong, S., and Lee, J. (2022b). Real-time realizable
  Jaiswal, K. B., and Meenpal, T. (2022). Heart rate estimation network from facial
                                                                                                   mobile imaging photoplethysmography. Sci. Rep. 12 (1), 7141. doi:10.1038/s41598-022-
videos using spatiotemporal feature image. Comput. Biol. Med. 151, 106307. doi:10.
                                                                                                   11265-x
1016/j.compbiomed.2022.106307
                                                                                                     Lee, H., Lee, J., Kwon, Y., Park, S., Sohn, R., et al. (2022a). Multitask siamese network
  Jeong, I. C., and Finkelstein, J. (2016). Introducing contactless blood pressure
                                                                                                   for remote photoplethysmography and respiration estimation. Sensors 22 (14), 5101.
assessment using a high speed video camera. J. Med. Syst. 40 (4), 77. doi:10.1007/
                                                                                                   doi:10.3390/s22145101
s10916-016-0439-z
                                                                                                     Li, M. H., Yadollahi, A., and Taati, B. (2014a). A non-contact vision-based system for
  Jewel, J. I., Hossain, M. M., and Haque, M. D. (2023). Design and implementation of a
                                                                                                   respiratory rate estimation. Annu. Int. Conf. IEEE Eng. Med. Biol. Soc. 2014, 2119–2122.
drowsiness detection system up to extended head angle using FaceMesh machine
                                                                                                   doi:10.1109/EMBC.2014.6944035
learning solution; proceedings of the lecture notes of the institute for computer sciences.
Social-Informatics Telecommun. Eng. LNICST, F. doi:10.1007/978-3-031-34622-4_7                       Li, B., Jiang, W., Peng, J., and Li, X. (2022). Deep learning-based remote-
                                                                                                   photoplethysmography measurement from short-time facial video. Physiol. Meas. 43
  Joung, J., Jung, C.-W., Lee, H.-C., Chae, M. J., Kim, H. S., Park, J., et al. (2023).
                                                                                                   (11), 115003. doi:10.1088/1361-6579/ac98f1
Continuous cufﬂess blood pressure monitoring using photoplethysmography-based
PPG2BP-net for high intrasubject blood pressure variations. Sci. Rep. 13 (1), 8605.                  Li, B., Zhang, P., Peng, J., and Fu, H. (2023). Non-contact PPG signal and heart rate
doi:10.1038/s41598-023-35492-y                                                                     estimation with multi-hierarchical convolutional network. Pattern Recognit. 139,
                                                                                                   109421. doi:10.1016/j.patcog.2023.109421
  Kamshilin, A. A., Zaytsev, V. V., Belaventseva, A. V., Podolyan, N. P., Volynsky, M.
A., Sakovskaia, A. V., et al. (2022a). Novel method to assess endothelial function via               Lie, W.-N., le, D.-Q., Lai, C.-Y., and Fang, Y. S. (2023). Heart rate estimation from
monitoring of perfusion response to local heating by imaging photoplethysmography.                 facial image sequences of a dual-modality RGB-NIR camera. Sensors 23 (13), 6079.
Sensors 22 (15), 5727. doi:10.3390/s22155727                                                       doi:10.3390/s23136079
  Kamshilin, A. A., Zaytsev, V. V., Lodygin, A. V., and Kashchenko, V. A. (2022b).                   Lin, Y.-C., Chou, N.-K., Lin, G.-Y., and Li, M. H. (2017). A real-time contactless pulse
Imaging photoplethysmography as an easy-to-use tool for monitoring changes in tissue               rate and motion status monitoring system based on complexion tracking. Sensors 17 (7),
blood perfusion during abdominal surgery. Sci. Rep. 12 (1), 1143. doi:10.1038/s41598-              1490. doi:10.3390/s17071490
022-05080-7
                                                                                                     Lin, B., Tao, J., Xu, J., He, L., Liu, N., and Zhang, X. (2023). Estimation of vital signs
  Karlen, W., Garde, A., Myers, D., Scheffer, C., Ansermino, J. M., and Dumont, G. A.              from facial videos via video magniﬁcation and deep learning. iScience 26 (10), 107845.
(2015). Estimation of respiratory rate from photoplethysmographic imaging videos                   doi:10.1016/j.isci.2023.107845
compared to pulse oximetry. IEEE J. Biomed. Health Inf. 19 (4), 1331–1338. doi:10.1109/
                                                                                                     Lindelauf, A. A. M. A., Saelmans, A. G., van Kuijk, S. M. J., van der Hulst, R. R. W. J.,
jbhi.2015.2429746
                                                                                                   and Schols, R. M. (2022). Near-infrared spectroscopy (NIRS) versus hyperspectral
  Kim, C. S., Carek, A. M., Mukkamala, R., Inan, O. T., and Hahn, J. O. (2015).                    imaging (HSI) to detect ﬂap failure in reconstructive surgery: a systematic review. Life 12
Ballistocardiogram as proximal timing reference for pulse transit time measurement:                (1), 65. doi:10.3390/life12010065




Frontiers in Bioengineering and Biotechnology                                                 26                                                                             frontiersin.org
Chen et al.                                                                                                                                                 10.3389/fbioe.2024.1420100




  Li, P., Benezeth, Y., Macwan, R., Nakamura, K., Gomez, R., Li, C., et al. (2020). Video-          measurements and multi-channel blind identiﬁcation of local arterial dynamics,” in
based pulse rate variability measurement using periodic variance maximization and                   proceedings of the Annual International Conference of the IEEE Engineering in
adaptive two-window peak detection. Sensors 20 (10), 2752. doi:10.3390/s20102752                    Medicine and Biology - Proceedings, USA, 3-6 Nov. 1994, 3521–3524. doi:10.1109/
                                                                                                    IEMBS.2006.260590
  Liu, S.-Q., and Yuen, P. C. (2020). “A general remote photoplethysmography
estimator with spatiotemporal convolutional network,” in 2020 15th IEEE                               Mcduff, D. J., Blackford, E. B., and Estepp, J. R. (2018). Fusing partial camera signals
International Conference on Automatic Face and Gesture Recognition (FG 2020),                       for noncontact pulse rate variability measurement. IEEE Trans. Biomed. Eng. 65 (8),
USA, 16-20 Nov. 2020, 481–488. doi:10.1109/fg47880.2020.00109                                       1725–1739. doi:10.1109/tbme.2017.2771518
  Liu, M., Po, L.-M., and Fu, H. (2017). Cufﬂess blood pressure estimation based on                   Mcduff, D., Gontarek, S., and Picard, R. W. (2014). Improvements in remote
photoplethysmography signal and its second derivative. Int. J. Comput. Theory Eng. 9                cardiopulmonary measurement using a ﬁve band digital camera. IEEE Trans.
(3), 202–206. doi:10.7763/ijcte.2017.v9.1138                                                        Biomed. Eng. 61 (10), 2593–2601. doi:10.1109/tbme.2014.2323695
  Liu, X., Fromm, J., Patel, S., et al. (2020). Multi-task temporal shift attention networks          Mcduff, D., Hernandez, J., Liu, X., Wood, E., and Baltrusaitis, T. (2022). Using high-
for on-device contactless vitals measurement. Proc. Adv. Neural Inf. Process. Syst.                 ﬁdelity avatars to advance camera-based cardiac pulse measurement. IEEE Trans.
                                                                                                    Biomed. Eng. 69 (8), 2646–2656. doi:10.1109/tbme.2022.3152070
  Liu, X., Wei, W., Kuang, H., and Ma, X. (2022). Heart rate measurement based on 3D
central difference convolution with attention mechanism. Sensors 22 (2), 688. doi:10.                 Melchor RodríGUEZ, A., and Ramos-Castro, J. (2018). Video pulse rate variability
3390/s22020688                                                                                      analysis in stationary and motion conditions. Biomed. Eng. OnLine 17 (1), 11. doi:10.
                                                                                                    1186/s12938-018-0437-0
   Liu, X., Yang, X., Song, R., Wang, D., and Li, L. (2023). PFDNet: a pulse feature
disentanglement network for atrial ﬁbrillation screening from facial videos. IEEE                     MoçO, A., Stuijk, S., and de Haan, G. (2019). Posture effects on the calibratability of
J. Biomed. Health Inf. 27 (2), 1060–1071. doi:10.1109/jbhi.2022.3220656                             remote pulse oximetry in visible light. Physiol. Meas. 40 (3), 035005. doi:10.1088/1361-
                                                                                                    6579/ab051a
  Li, W., Lin, L., and Li, G. (2014b). Wavelength selection method based on test analysis
of variance: application to oximetry. Anal. Methods 6 (4), 1082–1089. doi:10.1039/                    MoçO, A., and Verkruysse, W. (2020). Pulse oximetry based on
c3ay41601a                                                                                          photoplethysmography imaging with red and green light. J. Clin. Monit. Comput. 35
                                                                                                    (1), 123–133. doi:10.1007/s10877-019-00449-y
  Li, X., Chen, J., Zhao, G., et al. (2014c). “Remote heart rate measurement from face
videos under realistic situations,” in proceedings of the Proceedings of the IEEE                     Monkaresi, H., Calvo, R. A., and Hong, Y. (2014). A machine learning approach to
Computer Society Conference on Computer Vision and Pattern Recognition, USA,                        improve contactless heart rate monitoring using a webcam. IEEE J. Biomed. Health Inf.
17-19 June 1997.                                                                                    18 (4), 1153–1160. doi:10.1109/jbhi.2013.2291900
  Lokendra, B., and Puneet, G. (2022). AND-rPPG: a novel denoising-rPPG network                        Moor, M., Banerjee, O., Abad, Z. S. H., Krumholz, H. M., Leskovec, J., Topol, E. J.,
for improving remote heart rate estimation. Comput. Biol. Med., 141. doi:10.1016/j.                 et al. (2023). Foundation models for generalist medical artiﬁcial intelligence. Nature 616
compbiomed.2021.105146                                                                              (7956), 259–265. doi:10.1038/s41586-023-05881-4
  Lucy, F. K., Suha, K. T., Dipty, S. T., Wadud, M. S. I., and Kadir, M. A. (2021). Video             Mukkamala, R., Hahn, J. O., Inan, O. T., Mestha, L. K., Kim, C. S., Toreyin, H.,
based non-contact monitoring of respiratory rate and chest indrawing in children with               et al. (2015). Toward ubiquitous blood pressure monitoring via pulse transit time:
pneumonia. Physiol. Meas. 42 (10), 105017. doi:10.1088/1361-6579/ac34eb                             theory and practice. IEEE Trans. Biomed. Eng. 62 (8), 1879–1901. doi:10.1109/
                                                                                                    tbme.2015.2441951
  Luguev, T., Seus, D., and Garbas, J. U. (2020). “Deep learning based affective sensing
with remote photoplethysmography,” in proceedings of the 2020 54th Annual                             Munoz, M. L., van Roon, A., Riese, H., Thio, C., Oostenbroek, E., Westrik, I., et al.
Conference on Information Sciences and Systems, China, 18-20 March 2020.                            (2015). Validity of (Ultra-)Short recordings for heart rate variability measurements.
                                                                                                    PloS One 10 (9), e0138921. doi:10.1371/journal.pone.0138921
  Lu, H., Han, H., and Zhou, S. K. (2021). DuAl-GaN: joint BVP and noise modeling for
remote physiological measurement. Proc. Proc. IEEE Comput. Soc. Conf. Comput. Vis.                    Nam, Y., Lee, J., and Chon, K. H. (2014). Respiratory rate estimation from the built-in
Pattern Recognit. doi:10.1109/CVPR46437.2021.01222                                                  cameras of smartphones and tablets. Ann. Biomed. Eng. 42 (4), 885–898. doi:10.1007/
                                                                                                    s10439-013-0944-x
  Luo, H., Yang, D., Barszczyk, A., Vempala, N., Wei, J., Wu, S. J., et al. (2019).
Smartphone-based blood pressure measurement using transdermal optical imaging                         Nitzan, M., Khanokh, B., and Slovik, Y. (2002). The difference in pulse transit time to
technology. Circ. Cardiovasc Imaging 12 (8), e008857. doi:10.1161/circimaging.119.                  the toe and ﬁnger measured by photoplethysmography. Physiol. Meas. 23 (1), 85–93.
008857                                                                                              doi:10.1088/0967-3334/23/1/308
  Lv, W., Zhao, Y., Zhang, W., Liu, W., Hu, A., and Miao, J. (2021). Remote                           Niu, X., Han, H., Shan, S., et al. (2018). SynRhythm: learning a deep heart rate
measurement of short-term heart rate with narrow beam millimeter wave radar.                        estimator from general to speciﬁc. Proc. Proc. - Int. Conf. Pattern Recognit. F. doi:10.
IEEE Access 9, 165049–165058. doi:10.1109/access.2021.3134280                                       1109/ICPR.2018.8546321
   Ma, D. S., Correll, J., and Wittenbrink, B. (2015). The Chicago face database: a free              Niu, X., Shan, S., Han, H., and Chen, X. (2020b). RhythmNet: end-to-end heart rate
stimulus set of faces and norming data. Behav. Res. Methods 47 (4), 1122–1135. doi:10.              estimation from face via spatial-temporal representation. IEEE Trans. Image Process. 29,
3758/s13428-014-0532-5                                                                              2409–2423. doi:10.1109/tip.2019.2947204
  Machikhin, A. S., Volkov, M. V., Khokhlov, D. D., Lovchikova, E. D., Potemkin, A. V.,               Niu, X., Yu, Z., Han, H., Li, X., Shan, S., and Zhao, G. (2020a). Video-based remote
Danilycheva, I. V., et al. (2021). Exoscope-based videocapillaroscopy system for in vivo            physiological measurement via cross-veriﬁed feature disentangling. Proc. Lect. Notes
skin microcirculation imaging of various body areas. Biomed. Opt. Express 12 (8), 4627.             Comput. Sci. Incl. Subser. Lect. Notes Artif. Intell. Lect. Notes Bioinforma. F, 295–310.
doi:10.1364/boe.420786                                                                              doi:10.1007/978-3-030-58536-5_18
  Maeda, Y., Sekine, M., and Tamura, T. (2011). The advantages of wearable green reﬂected             Niu, X., Zhao, X., Han, H., et al. (2019). “Robust remote heart rate estimation from
photoplethysmography. J. Med. Syst. 35 (5), 829–834. doi:10.1007/s10916-010-9506-z                  face utilizing spatial-temporal attention,” in proceedings of the Proceedings - 14th IEEE
                                                                                                    International Conference on Automatic Face and Gesture Recognition, FG 2019, China,
  Maity, A. K., Wang, J., Sabharwal, A., and Nayar, S. K. (2022). RobustPPG: camera-
                                                                                                    14-18 May 2019.
based robust heart rate estimation using motion cancellation. Biomed. Opt. Express 13
(10), 5447. doi:10.1364/boe.465143                                                                    Nussinovitch, U., Elishkevitz, K. P., Katz, K., Nussinovitch, M., Segev, S., Volovitz, B.,
                                                                                                    et al. (2011). Reliability of ultra-short ECG indices for heart rate variability. Ann.
  Malik, M., Bigger, J. T., Camm, A. J., Kleiger, R. E., Malliani, A., Moss, A. J., et al.
                                                                                                    Noninvasive Electrocardiol. 16 (2), 117–122. doi:10.1111/j.1542-474x.2011.00417.x
(1996). Heart rate variability: standards of measurement, physiological interpretation,
and clinical use. Eur. Heart J. 17 (3), 354–381. doi:10.1093/oxfordjournals.eurheartj.                Odinaev, I., Wong, K. L., Chin, J. W., Goyal, R., Chan, T. T., and So, R. H. Y. (2023).
a014868                                                                                             Robust heart rate variability measurement from facial videos. Bioengineering 10 (7), 851.
                                                                                                    doi:10.3390/bioengineering10070851
  Mamontov, O. V., Shcherbinin, A. V., Romashko, R. V., and Kamshilin, A. A. (2020).
Intraoperative imaging of cortical blood ﬂow by camera-based photoplethysmography                     Ouzar, Y., Djeldjli, D., Bousefsaf, F., and Maaoui, C. (2023). X-iPPGNet: a novel one
at green light. Appl. Sci. 10 (18), 6192. doi:10.3390/app10186192                                   stage deep learning architecture based on depthwise separable convolutions for video-
                                                                                                    based pulse rate estimation. Comput. Biol. Med. 154, 106592. doi:10.1016/j.
  Marcinkevics, Z., Rubins, U., Zaharans, J., Miscuks, A., Urtane, E., and Ozolina-Moll,
                                                                                                    compbiomed.2023.106592
L. (2016). Imaging photoplethysmography for clinical assessment of cutaneous
microcirculation at two different depths. J. Biomed. Opt. 21 (3), 035005. doi:10.                      Pagano, T. P., Dos Santos, L. L., Santos, V. R., Sá, P. H. M., Bonﬁm, Y. d. S., Paranhos,
1117/1.jbo.21.3.035005                                                                              J. V. D., et al. (2022). Remote heart rate prediction in virtual reality head-mounted
                                                                                                    displays using machine learning techniques. Sensors 22 (23), 9486. doi:10.3390/
  Martinez-Delgado, G. H., Correa-Balan, A. J., May-Chan, J. A., Parra-Elizondo, C. E.,
                                                                                                    s22239486
Guzman-Rangel, L. A., and Martinez-Torteya, A. (2022). Measuring heart rate
variability using facial video. Sensors 22 (13), 4690. doi:10.3390/s22134690                          Pai, A., Veeraraghavan, A., and Sabharwal, A. (2021). HRVCam: robust camera-based
                                                                                                    measurement of heart rate variability. J. Biomed. Opt. 26 (02), 022707. doi:10.1117/1.jbo.
  Maurya, L., Zwiggelaar, R., Chawla, D., and Mahapatra, P. (2022). Non-contact
                                                                                                    26.2.022707
respiratory rate monitoring using thermal and visible imaging: a pilot study on
neonates. J. Clin. Monit. Comput. 37 (3), 815–828. doi:10.1007/s10877-022-00945-8                     Pereira, C. B., Yu, X., Goos, T., Reiss, I., Orlikowsky, T., Heimann, K., et al. (2019).
                                                                                                    Noncontact monitoring of respiratory rate in newborn infants using thermal imaging.
  Mccombie, D. B., Reisner, A. T., and Asada, H. H. (2006). “Adaptive blood pressure
                                                                                                    IEEE Trans. Biomed. Eng. 66 (4), 1105–1114. doi:10.1109/tbme.2018.2866878
estimation from wearable PPG sensors using peripheral artery pulse wave velocity




Frontiers in Bioengineering and Biotechnology                                                  27                                                                             frontiersin.org
Chen et al.                                                                                                                                                   10.3389/fbioe.2024.1420100




  Perepelkina, O., Artemyev, M., Churikova, M., et al. (2020). “HeartTrack:                            Sugita, N., Obara, K., Yoshizawa, M., Abe, M., Tanaka, A., and Homma, N. (2015).
convolutional neural network for remote video-based heart rate monitoring,” in                       Techniques for estimating blood pressure variation using video images. Annu. Int. Conf.
proceedings of the IEEE Computer Society Conference on Computer Vision and                           IEEE Eng. Med. Biol. Soc. 2015, 4218–4221. doi:10.1109/EMBC.2015.7319325
Pattern Recognition Workshops, F, USA, Oct 2010.
                                                                                                       Sun, Y., Hu, S., Azorin-Peris, V., Kalawsky, R., and Greenwald, S. (2012). Noncontact
  Poh, M.-Z., Mcduff, D. J., and Picard, R. W. (2010). Non-contact, automated cardiac                imaging photoplethysmography to effectively access pulse rate variability. J. Biomed.
pulse measurements using video imaging and blind source separation. Opt. Express 18                  Opt. 18 (6), 061205. doi:10.1117/1.jbo.18.6.061205
(10), 10762–10774. doi:10.1364/oe.18.010762
                                                                                                       Sun, Z., He, Q., Li, Y., Wang, W., and Wang, R. K. (2021). Robust non-contact
  Poh, M.-Z., Mcduff, D. J., and Picard, R. W. (2011). Advancements in noncontact,                   peripheral oxygenation saturation measurement using smartphone-enabled
multiparameter physiological measurements using a webcam. IEEE Trans. Biomed. Eng.                   imaging photoplethysmography. Biomed. Opt. Express 12 (3), 1746. doi:10.
58 (1), 7–11. doi:10.1109/tbme.2010.2086456                                                          1364/boe.419268
  Poh, M.-Z., and Poh, Y. C. (2017). Validation of a standalone smartphone application                Tamura, T. (2019). Current progress of photoplethysmography and SPO2 for health
for measuring heart rate using imaging photoplethysmography. Telemedicine e-Health                   monitoring. Biomed. Eng. Lett. 9 (1), 21–36. doi:10.1007/s13534-019-00097-w
23 (8), 678–683. doi:10.1089/tmj.2016.0230
                                                                                                       Tsou, Y.-Y., Lee, Y.-A., Hsu, C.-T., and Chang, S. H. (2020). “Siamese-rPPG network:
  Prakash, S. K. A., and Tucker, C. S. (2018). Bounded Kalman ﬁlter method for                       remote photoplethysmography signal estimation from face videos,” in Proceedings of
motion-robust, non-contact heart rate estimation. Biomed. Opt. Express 9 (2), 873.                   the 35th Annual ACM Symposium on Applied Computing, China, 30 March 2020,
doi:10.1364/boe.9.000873                                                                             2066–2073. doi:10.1145/3341105.3373905
  Qi, L., Yu, H., Xu, L., Mpanda, R. S., and Greenwald, S. E. (2019). Robust heart-rate                Tusman, G., Acosta, C. M., Pulletz, S., Böhm, S. H., Scandurra, A., Arca, J. M., et al.
estimation from facial videos using Project_ICA. Physiol. Meas. 40 (8), 085007. doi:10.              (2019). Photoplethysmographic characterization of vascular tone mediated changes in
1088/1361-6579/ab2c9f                                                                                arterial pressure: an observational study. J. Clin. Monit. Comput. 33 (5), 815–824. doi:10.
                                                                                                     1007/s10877-018-0235-z
  Qiu, Y., Liu, Y., Arteaga-Falconi, J., Dong, H., and El Saddik, A. (2019). EVM-CNN:
real-time contactless heart rate estimation from facial video. IEEE Trans. Multimedia 21               van, E. S. V. A. A., Lopata, R. G. P., Scilingo, E. P., and Nardelli, M. (2023). Contactless
(7), 1778–1787. doi:10.1109/tmm.2018.2883866                                                         cardiovascular assessment by imaging photoplethysmography: a comparison with
                                                                                                     wearable monitoring. Sensors 23 (3), 1505. doi:10.3390/s23031505
  Rajendra Acharya, U., Paul Joseph, K., Kannathal, N., Lim, C. M., and Suri, J. S.
(2006). Heart rate variability: a review. Med. Biol. Eng. Comput. 44 (12), 1031–1051.                  van der Kooij, K. M., and Naber, M. (2019). An open-source remote heart rate
doi:10.1007/s11517-006-0119-0                                                                        imaging method with practical apparatus and algorithms. Behav. Res. Methods 51 (5),
                                                                                                     2106–2119. doi:10.3758/s13428-019-01256-8
  Rasche, S., Huhle, R., Junghans, E., de Abreu, M. G., Ling, Y., Trumpp, A., et al. (2020).
Association of remote imaging photoplethysmography and cutaneous perfusion in                         Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). Attention is all you need. Proc. Adv.
volunteers. Sci. Rep. 10 (1), 16464. doi:10.1038/s41598-020-73531-0                                  Neural Inf. Process. Syst.
  SchäFER, A., and Vagedes, J. (2013). How accurate is pulse rate variability as an                    Verkruysse, W., Bartula, M., Bresch, E., Rocque, M., Meftah, M., and Kirenko, I.
estimate of heart rate variability? A review on studies comparing                                    (2017). Calibration of contactless pulse oximetry. Anesth. Analg. 124 (1), 136–145.
photoplethysmographic technology with an electrocardiogram. Int. J. Cardiol. 166                     doi:10.1213/ane.0000000000001381
(1), 15–29. doi:10.1016/j.ijcard.2012.03.119
                                                                                                       Visvanathan, A., Sinha, A., and Pal, A. (2013). “Estimation of blood pressure levels
  Schraven, S. P., Kossack, B., StrüDER, D., Jung, M., Skopnik, L., Gross, J., et al. (2023).        from reﬂective photoplethysmograph using smart phones,” in proceedings of the 13th
Continuous intraoperative perfusion monitoring of free microvascular anastomosed                     IEEE International Conference on BioInformatics and BioEngineering, China, 10-
fasciocutaneous ﬂaps using remote photoplethysmography. Sci. Rep. 13 (1), 1532.                      13 Nov. 2013 (IEEE BIBE).
doi:10.1038/s41598-023-28277-w
                                                                                                       Wang, C., Pun, T., and Chanel, G. (2018a). A comparative survey of methods for
  Schrumpf, F., Monch, C., Bausch, G., and Fuchs, M. (2019). Exploiting weak head                    remote heart rate detection from frontal face videos. Front. Bioeng. Biotechnol. 6, 33.
movements for camera-based respiration detection. Annu. Int. Conf. IEEE Eng. Med.                    doi:10.3389/fbioe.2018.00033
Biol. Soc. 2019, 6059–6062. doi:10.1109/EMBC.2019.8856387
                                                                                                       Wang, D., Yang, X., Liu, X., Jing, J., and Fang, S. (2020). Detail-preserving pulse wave
  Scully, C. G., Lee, J., Meyer, J., Gorbach, A. M., Granquist-Fraser, D.,                           extraction from facial videos using consumer-level camera. Biomed. Opt. Express 11 (4),
Mendelson, Y., et al. (2012). Physiological parameter monitoring from optical                        1876. doi:10.1364/boe.380646
recordings with a mobile phone. IEEE Trans. Biomed. Eng. 59 (2), 303–306.
                                                                                                       Wang, H., Yang, X., Liu, X., and Wang, D. (2022). Heart rate estimation from facial
doi:10.1109/tbme.2011.2163157
                                                                                                     videos with motion interference using T-SNE-based signal separation. Biomed. Opt.
  Secerbegovic, A., Bergsland, J., Halvorsen, P. S., et al. (2016). Blood pressure                   Express 13 (9), 4494. doi:10.1364/boe.457774
estimation using video plethysmography. Proc. Proc. - Int. Symposium Biomed.
                                                                                                       Wang, W., Den Brinker, A. C., and de Haan, G. (2018b). Full video pulse extraction.
Imaging. doi:10.1109/ISBI.2016.7493307
                                                                                                     Biomed. Opt. Express 9 (8), 3898. doi:10.1364/boe.9.003898
  Shao, D., Liu, C., Tsow, F., Yang, Y., Du, Z., Iriya, R., et al. (2016). Noncontact
                                                                                                       Wang, W., Den Brinker, A. C., Stuijk, S., and de Haan, G. (2017a). Algorithmic
monitoring of blood oxygen saturation using camera and dual-wavelength imaging
                                                                                                     principles of remote PPG. IEEE Trans. Biomed. Eng. 64 (7), 1479–1491. doi:10.1109/
system. IEEE Trans. Biomed. Eng. 63 (6), 1091–1098. doi:10.1109/tbme.2015.2481896
                                                                                                     tbme.2016.2609282
  Shi, Y., Qiu, J., Peng, L., Han, P., Luo, K., and Liu, D. (2023). A novel non-contact heart
                                                                                                       Wang, W., Den Brinker, A. C., Stuijk, S., and de Haan, G. (2017b). Robust heart rate
rate measurement method based on EEMD combined with FastICA. Physiol. Meas. 44
                                                                                                     from ﬁtness videos. Physiol. Meas. 38 (6), 1023–1044. doi:10.1088/1361-6579/aa6d02
(5), 055002. doi:10.1088/1361-6579/accefd
                                                                                                       Wang, W., Stuijk, S., and de Haan, G. (2016). A novel algorithm for remote
  Shoushan, M. M., Reyes, B. A., Rodriguez, A. M., and Chong, J. W. (2021). Non-
                                                                                                     photoplethysmography: spatial subspace rotation. IEEE Trans. Biomed. Eng. 63 (9),
contact HR monitoring via smartphone and webcam during different respiratory
                                                                                                     1974–1984. doi:10.1109/tbme.2015.2508602
maneuvers and body movements. IEEE J. Biomed. Health Inf. 25 (2), 602–612.
doi:10.1109/jbhi.2020.2998399                                                                          Wei, B., He, X., Zhang, C., and Wu, X. (2017). Non-contact, synchronous dynamic
                                                                                                     measurement of respiratory rate and heart rate based on dual sensitive regions. Biomed.
  Siddiqui, S. A., Zhang, Y., Feng, Z., and Kos, A. (2016). A pulse rate estimation
                                                                                                     Eng. Online 16 (1), 17. doi:10.1186/s12938-016-0300-0
algorithm using PPG and smartphone camera. J. Med. Syst. 40 (5), 126. doi:10.1007/
s10916-016-0485-6                                                                                      Wieringa, F. P., Mastik, F., and van der Steen, A. F. W. (2005). Contactless
                                                                                                     multiple wavelength photoplethysmographic imaging: a ﬁrst step toward
  Sikdar, A., Behera, S. K., and Dogra, D. P. (2016). Computer-vision-Guided human
                                                                                                     "SpO2 camera" technology. Ann. Biomed. Eng. 33 (8), 1034–1041. doi:10.1007/
pulse rate estimation: a review. IEEE Rev. Biomed. Eng. 9, 91–105. doi:10.1109/rbme.
                                                                                                     s10439-005-5763-2
2016.2551778
                                                                                                      Woyczyk, A., Fleischhauer, V., and Zaunseder, S. (2021). Adaptive Gaussian mixture
  Slapnicar, G., Dovgan, E., Cuk, P., et al. (2019). “Contact-free monitoring of
                                                                                                     model driven level set segmentation for remote pulse rate detection. IEEE J. Biomed.
physiological parameters in people with profound intellectual and multiple
                                                                                                     Health Inf. 25 (5), 1361–1372. doi:10.1109/jbhi.2021.3054779
disabilities,” in Proceedings of the proceedings - 2019 international conference on
computer vision workshop (USA: ICCVW).                                                                 Wu, B.-F., Chiu, L.-W., Wu, Y.-C., Lin, L. L. C., Chung, M. L., et al. (2023). Motion
                                                                                                     robust remote photoplethysmography measurement during exercise for contactless
  Song, R., Chen, H., Cheng, J., Li, C., Liu, Y., and Chen, X. (2021). PulseGAN: learning
                                                                                                     physical activity intensity detection. IEEE J. Biomed. Health Inf. 72, 1–14. doi:10.1109/
to generate realistic pulse waveforms in remote photoplethysmography. IEEE J. Biomed.
                                                                                                     tim.2023.3256470
Health Inf. 25 (5), 1373–1384. doi:10.1109/jbhi.2021.3051176
                                                                                                       Wu, B.-F., Wu, B.-J., Tsai, B.-R., and Hsu, C. P. (2022). A facial-image-based blood
  Song, R., Zhang, S., Cheng, J., et al. (2020). New insights on super-high resolution for
                                                                                                     pressure measurement system without calibration. IEEE Trans. Instrum. Meas. 71, 1–13.
video-based heart rate estimation with a semi-blind source separation method. Comput.
                                                                                                     doi:10.1109/tim.2022.3165827
Biol. Med., 116. doi:10.1016/j.compbiomed.2019.103535
                                                                                                       Xing, W., Shi, Y., Wu, C., et al. (2023). Predicting blood pressure from face videos
  Spetlik, R., Franc, V., Cech, J., et al. (2018). Visual heart rate estimation with
                                                                                                     using face diagnosis theory and deep neural networks technique. Comput. Biol. Med.,
convolutional neural network; Proceedings of the British machine vision conference
                                                                                                     164. doi:10.1016/j.compbiomed.2023.107112
2018, China, BMVC.




Frontiers in Bioengineering and Biotechnology                                                   28                                                                               frontiersin.org
Chen et al.                                                                                                                                                  10.3389/fbioe.2024.1420100




  Yang, Z., Wang, H., Liu, B., et al. (2023). cbPPGGAN: a generic enhancement                         Yu, Z., Shen, Y., Shi, J., Zhao, H., Cui, Y., Zhang, J., et al. (2023). PhysFormer++: facial
framework for unpaired pulse waveforms in camera-based photoplethysmography.                        video-based physiological measurement with SlowFast temporal difference transformer.
IEEE J. Biomed. Health Inf., 1–11. doi:10.1109/jbhi.2023.3314282                                    Int. J. Comput. Vis. 131 (6), 1307–1330. doi:10.1007/s11263-023-01758-1
  Yin, R.-N., Jia, R.-S., Cui, Z., et al. (2022). PulseNet: a multitask learning network for          Zaunseder, S., Trumpp, A., Wedekind, D., and Malberg, H. (2018). Cardiovascular
remote heart rate estimation. Knowledge-Based Syst., 239. doi:10.1016/j.knosys.2021.                assessment by imaging photoplethysmography - a review. Biomed. Tech. Berl. 63 (5),
108048                                                                                              617–634. doi:10.1515/bmt-2017-0119
  Yu, S.-G., Kim, S.-E., Kim, N. H., Suh, K. H., and Lee, E. C. (2021). Pulse rate                    Zhang, C., Wu, X., Zhang, L., He, X., and Lv, Z. (2017). Simultaneous detection of
variability analysis using remote photoplethysmography signals. Sensors 21 (18), 6241.              blink and heart rate using multi-channel ICA from smart phone videos. Biomed. Signal
doi:10.3390/s21186241                                                                               Process. Control 33, 189–200. doi:10.1016/j.bspc.2016.11.022
  Yue, Z., Ding, S., Yang, S., Yang, H., Li, Z., Zhang, Y., et al. (2021). Deep super-                Zhang, Q., Lin, X., Zhang, Y., Liu, Q., and Cai, F. (2023). Non-contact high precision
resolution network for rPPG information recovery and noncontact heart rate                          pulse-rate monitoring system for moving subjects in different motion states. Med. Biol.
estimation. IEEE Trans. Instrum. Meas. 70, 1–11. doi:10.1109/tim.2021.3109398                       Eng. Comput. 61 (10), 2769–2783. doi:10.1007/s11517-023-02884-1
  Yue, Z., Shi, M., and Ding, S. (2023). Facial video-based remote physiological                      Zhao, C., Zhou, M., Zhao, Z., et al. (2023). Learning spatio-temporal pulse
measurement via self-supervised learning. IEEE Trans. Pattern Analysis Mach. Intell.                representation with global-local interaction and supervision for remote prediction of
45 (11), 13844–13859. doi:10.1109/tpami.2023.3298650                                                heart rate. IEEE J. Biomed. Health Inf., 1–12. doi:10.1109/jbhi.2023.3252091
  Yu, Z., Li, X., Niu, X., Shi, J., and Zhao, G. (2020). AutoHR: a strong end-to-end                   Zhao, Y., Zou, B., Yang, F., Lu, L., Belkacem, A. N., and Chen, C. (2021). Video-
baseline for remote heart rate measurement with neural searching. IEEE Signal Process.              based physiological measurement using 3D central difference convolution
Lett. 27, 1245–1249. doi:10.1109/lsp.2020.3007086                                                   attention network. EEE Int. Jt. Conf. Biometrics (IJCB): 1–6. doi:10.1109/
                                                                                                    ijcb52358.2021.9484405
  Yu, Z., Li, X., and Zhao, G. (2019b). “Remote photoplethysmograph signal
measurement from facial videos using spatio-temporal networks,” in proceedings of                     Zheng, K., Ci, K., Li, H., Shao, L., Sun, G., Liu, J., et al. (2022). Heart rate prediction
the 30th British Machine Vision Conference 2019, China, 10 May 2024 (BMVC).                         from facial video with masks using eye location and corrected by convolutional neural
                                                                                                    networks. Biomed. Signal Process. Control 75, 103609. doi:10.1016/j.bspc.2022.103609
  Yu, Z., Peng, W., Li, X., et al. (2019a). “Remote heart rate measurement from highly
compressed facial videos: an end-to-end deep learning solution with video                             Zhou, Y., Ni, H., Zhang, Q., and Wu, Q. (2019). The noninvasive blood pressure
enhancement,” in proceedings of the Proceedings of the IEEE International                           measurement based on facial images processing. IEEE Sensors J. 19 (22), 10624–10634.
Conference on Computer Vision, USA, 20-23 June 1995.                                                doi:10.1109/jsen.2019.2931775
  Yu, Z., Shen, Y., Shi, J., et al. (2022). “PhysFormer: facial video-based physiological              Zhu, K., Li, M., Akbarian, S., Hafezi, M., Yadollahi, A., and Taati, B. (2019). Vision-
measurement with temporal difference transformer,” in proceedings of the Proceedings                based heart and respiratory rate monitoring during sleep – a validation study for the
of the IEEE Computer Society Conference on Computer Vision and Pattern                              population at risk of sleep apnea. IEEE J. Transl. Eng. Health Med. 7, 1–8. doi:10.1109/
Recognition, USA, 17-19 June 1997.                                                                  jtehm.2019.2946147




Frontiers in Bioengineering and Biotechnology                                                  29                                                                               frontiersin.org
