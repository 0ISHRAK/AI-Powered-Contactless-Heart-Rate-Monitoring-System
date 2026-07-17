 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                       1




               Remote Photoplethysmography (rPPG): A
                       State-of-the-Art Review
                   Pireh Pirzada        , Adriana Wilde          , Gayle H Doherty             and David Harris-Birtill




   Abstract—Peripheral oxygen saturation (SpO2 ) and heart rate                oxygen. When a person breathes in, oxygen enters the lungs
(HR) are critical physiological measures that clinicians need to               and then transfers across the alveolar membrane and into
observe to decide on an emergency intervention. These measures                 the bloodstream [6]. The function of the circulatory system
are typically determined using a contact-based pulse oximeter.
This approach may pose difficulties in many cases, such as with                is to transfer this oxygen to all of the organs and cells of
young children, patients with burnt or sensitive skin, cognitive               the body [7]. Once the oxygen has been off-loaded, the Hb
impairments, and those undergoing certain medical procedures                   becomes deoxygenated haemoglobin (also known as deoxy-
or severe illnesses. Remote Photoplethysmography (rPPG) allows                 Hb) [7], eventually returning to the heart which then sends it
for unobtrusive sensing of these vital signs in a variety of                   on to the lungs to acquire more oxygen, and so the process
settings for health monitoring systems. Several research studies
have been conducted to use rPPG for this purpose; however,                     continues [2]. An abnormal change in SpO2 can have a
there is still not a commercially available, clinically validated              serious effect on a person’s organs and is often associated with
system that overcomes the concerns highlighted in this paper.                  disease, typically of the lungs and/or of the heart [7]. These
We present a state-of-the-art review of rPPG-related research                  include pneumonia [8], [9], asthma [10], Chronic obstructive
conducted including related processes and techniques, such as                  pulmonary disease (COPD) [11], [12], drug overdose [13],
regions of interest (ROI) selection, extracting the raw signal,
pre-processing data, applying noise reduction algorithms, Fast                 hypoxia [13], respiratory [14] or heart diseases [15]. A SpO2
Fourier transforms (FFT), filtering and extracting these vital                 value below 94% is considered to be abnormal for most
signs. Further, we present a detailed, critical evaluation of                  people and indicates a significant respiratory illness, whilst
available rPPG systems. Limitations and future directions have                 some individuals with stable chronic lung disease may have
also been identified to aid rPPG researchers in further advancing              a reading of 88-94% [16]. Monitoring changes in SpO2 can
this field.
                                                                               help identify complications including respiratory failure [14].
  Index Terms—Remote Photoplethysmography (rPPG), Remote
Sensing, Heart Rate, Blood Oxygenation, Signal Processing,                     A. Measuring HR and SpO2
Computer Vision, Remote Health Monitoring, Digital Health.
                                                                                  Pulse oximetry is a widely used method for measuring HR
                                                                               and SpO2 [17], [18], [19]. It is based on the photoplethys-
                          I. I NTRODUCTION                                     mography (PPG) principles first introduced by Hertzman in

H      EART Rate (HR) and blood oxygen saturation (SpO2 )
       are physiological signs that are used as critical indicators
of human health [1]. Also called vital signs, these typically
                                                                               1937 [20]. PPG measures blood flow by calculating changes
                                                                               in the dispersion of light [21], [22]. This technique uses
                                                                               a Red and Infrared (IR) light-emitting diode (LED) and a
become the first clinical alerts to a significant change in a                  photodetector, with a person’s finger in between. This setup
person’s health. This is due to the existence of many complex                  allows two wavelengths of light to travel through the finger
relationships between these signs and the components of                        to a photodetector, which detects light not absorbed by the
underlying circulatory and neuro-hormonal systems [1].                         finger. The light absorption is governed by Beer’s law [23],
   The first of these signs, HR, is a measure of cardiac                       whereby light is absorbed proportionately to the concentration
activity, critically important in the assessment of emergent                   of the light-absorbing material, such as Hb and deoxy-Hb,
ill-health [2]. For example, a decrease in HR may be the                       which means that the higher their concentration, the more
result of an increase in intracranial pressure [3], whereas an                 light is absorbed. Lambert’s law also applies, whereby light
increase may reflect hypovolemic shock [4], both medical                       absorbed is proportionate to the distance of the light path. This
emergencies [3], [4]. Normal values for HR in resting state                    means that more light is absorbed when it travels through
lie between 60-100 BPM, with lower values being referred to                    a longer path. As light-absorbing materials, Hb and deoxy-
as ‘bradycardia’, and higher ones, ‘tachycardia’ [5], [2].                     Hb differ: Hb absorbs more IR light than deoxy-Hb while
   The second of these signs, SpO2 , is a broad measure of                     deoxy-Hb absorbs more red light, as shown in Fig. 1. Pulse
the levels of blood oxygenation, which can be defined as                       oximeter LEDs emit light at 660 nm (red) and 940 nm
the percentage of Haemoglobin (Hb) in the blood carrying                       (Infrared) wavelengths [24]. Fig. 1 shows that at 650 nm
                                                                               deoxy-Hb absorbs more light than Hb, while at 940 nm the
  Manuscript created September, 2023
  P. Pirzada is with the Department of Digital Technologies, University of     opposite is true. These physical properties are used by a pulse
Winchester, UK                                                                 oximeter to measure the varying absorbance at each of the
  P. Pirzada, G.H. Doherty and D. Harris-Birtill are with the University of    wavelengths [23].
St Andrews, UK
  A. Wilde is with the Centre for Health Technologies, School of Electronics      Understanding these vitals can give important information
and Computer Science, University of Southampton, UK                            about a person’s health and its result and performance impact
          NOTE: This preprint reports new research that has not been certified by peer review and should not be used to guide clinical practice.
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                             2



                                                                              facilities that allow Bluetooth connection and their applications
                                                                              to enable pairing to smartphones, record vitals and store the
                                                                              vital history of a person [46], [47], [48], [49].



                                                                              B. Limitations of contact-based pulse oximetry

                                                                                 Although effective, pulse oximetry poses several problems
                                                                              as a monitoring tool including being open to significant
                                                                              error [30], [16]. The pulse oximeter clip has to be phys-
                                                                              ically mounted on the finger of a person, which can be
                                                                              difficult to manage for adults or for patients with any form
Fig. 1. The optical extinction spectra of oxy-Hb and deoxy-Hb within the      of incapacity [50] for example burnt skin [51], cognitive
blood. Figure generated using data by Prahl [25].                             challenges [50], [51], during surgery [51], young children [31],
                                                                              sensitive skin [28] and in those with severe illness of any
                                                                              cause [28]. It can also be challenging to work with children
clinical decisions [26]. Another form of measuring HR is                      or adults with physical incapacity [50]. In addition to that,
via an electrocardiogram (ECG), used to characterise the                      it may be cumbersome to wear for long periods of time [52],
cardiac rhythm in detail. However, this requires being fixed on               restricting movement if wire-based pulse oximeter devices are
location, typically using gel patches or chest straps [27], which             used [36] and providing a constant physical reminder that their
might require shaving body hair. The extra adherent tape is                   health is being monitored [28], [48].It also carries an increased
applied to keep the electrode pad in place. This can irritate the             risk of cross-infection [53].
skin and cause allergic reactions [28], [29], especially in long-
                                                                                 Moreover, this presents a potential hazard with a high risk
term monitoring [29]. Whereas, SpO2 is currently assessed
                                                                              of choking among infants when using devices with wires [54].
either by a simple method such as a pulse oximeter finger
                                                                              Along with that, pulse oximeters have also been reported to
probe placed around the tip of the finger or by more invasive
                                                                              have an increase in errors when using nail varnish [7], [50],
procedures such as Arterial Blood Gas (ABG) measurement
                                                                              pigmentation of skin [7], [50], access movement[7], [50], in
where a needle is used to draw blood from an artery in the
                                                                              cases where abnormal Hb and Carboxyhaemoglobin (COHb)
wrist [30]. Using the ABG method of getting true SpO2 can
                                                                              is present and intravascular dyes; it also reduces accuracy
be painful and carries significant risks of infection [30], [16].
                                                                              for SpO2 that is below 83% [7]. Previous research shows
In the case of neonatal where regular sampling is required,
                                                                              that different skin pigmentation especially those with darker
it has a high risk of blood loss [31]. In addition to that, this
                                                                              skin such as black or brown (i.e. with higher values in the
process is also time-consuming [32].
                                                                              Fitzpatrick scale7 ) had an increased error rate [57], [58]. For
   A pulse oximeter device uses a clip that is mounted on a                   example, one study found a substantial bias in pulse oximeter
person’s fingertip1 or uses a strap form for example where                    devices used with people with darker skin pigmentation (IV-
it is wrapped on a baby’s foot2 . Monitoring HR and SpO2                      VI type from Fitzpatrick scale) had a higher error rate (5.1%
is also possible in other forms such as a wrist band3 [33],                   ±9.2%) in comparison to white skin pigmentation (I-III type
[34] or a smartwatch4 , a clip that can be attached to an                     from Fitzpatrick scale) (1.9% ±10.2%) for SpO2 [59], [60].
ear5 [35], or stick to the forehead6 [36]. Generally, a pulse                 Another study reported an increased error rate of 3.56 ±2.45%
oximeter clip which is mounted on a finger is the most                        among darker skin pigmentation participants compared to
common, accessible and cheaper form of measuring the vitals                   white skin pigmentation participants with an error rate of 0.37
(clinical or commercial) [31], [37], [18], [19]. It is a simple               ±3.20% SpO2 [61]. Also, in a research study with anaemic
and common device used in a medical setting, with relatively                  participants during hypoxemia, it was observed that the error
low intrusiveness [38], [37], [18], [19]. Recently, physicians                rate for the anaemic participants was 15% compared to 6.4%
worldwide have suggested using portable pulse oximeters                       among non-anaemic participants [59], [40]. Different stud-
for self-evaluating health vitals [39]. It plays a vital role in              ies have been conducted where participants applied different
indicating shortness of breath related to COVID-19 [39]. It                   colours of nail paint. Past studies reported conflicting results
is not only widely used in clinics and hospitals [40] such as                 that is, some studies discovered that nail paint reduces SpO2
ICU but also for sports [41], [42] and within homes [43], [44],               values [62], [63], whereas others found no effect of applying
[45] due to the wide availability of commercial pulse oximeter                nail paint [64], [65]. One study stated that black, blue, and
devices. Commercial pulse oximeter devices even come with                     green nail paint decreased SpO2 reading by 3 to 6%, whereas
  1 Finger pulse oximeter (Accessed 25/4/2023), https://bit.ly/3KqORCo
                                                                              blue nail paint decreased it from 97% to 87% [62].
  2 Baby’s foot pulse oximeter (Accessed 25/4/2023), https://bit.ly/3y4duCu
  3 Wrist pulse oximeter (Accessed 25/04/2023), https://bit.ly/3rXsDlp          7 The Fitzpatrick Scale ranges from I (epidermal melanin around 3% volume
  4 AppleWatch6     (Accessed     25/4/2023),    https://www.apple.com/uk/    as the lowest in scale) to VI (epidermal melanin 43% volume as the
apple-watch-se/                                                               highest in scale)[55]. Type I-III: Pale to Fair White skin pigmentation, Type
  5 Ear pulse oximeter (Accessed 25/4/2023), https://bit.ly/38z4ASH
                                                                              IV-V: Light and Dark Brown skin pigmentation, and Type VI: Black skin
  6 Forehead pulse oximeter (Accessed 25/04/2023), https://bit.ly/3vn0KFq     pigmentation[56].
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                       3



C. Remote Photoplethysmography (rPPG)                                     signs. Table V and Table IV show different studies conducted
   rPPG is the measurement of the flow of blood by optical                with various equipment and the vital sign under observation.
means, typically involving measurement of changes in the                     The most common steps followed in an rPPG system are
transmission or scattering of light created by blood flow in              detailed below:
a part of the body [54]. These changes are also reflected on                 1) Face identification and ROI detection
the face via subtle changes on the skin where the pulse flashes              2) Signal extraction
lighter and darker over time. This phenomenon is not visible                 3) Reducing noise from signal
to the naked eye; however, it can be detected by measuring                   4) Applying Fast Fourier Transform (FFT)
the reflectance of light over a period of time from skin pixel               5) Applying frequency filter
intensity extracted from Region of Interests (ROIs) using a                  6) Extracting vital sign
camera-based system [51].                                                    7) Reliability check
   rPPG system measures the HR by analysing the skin pixel
intensity of the heartbeats over time; the skin flashes darker            A. Face and ROI Detection
and lighter as more and less blood flows through the region.
It measures SpO2 by using the optical absorption differences                 The first step involves identifying the person’s face from
across the visible and near-infrared wavelength regions be-               the frame. The research stationed participants in front of the
tween Hb and deoxy-Hb [23], [66]. Various techniques from                 camera in a static position to acquire face image frames. The
different research systems have been evaluated, critiqued with            participants are required to be in a specific location with no or
their gaps, summarised and presented in this research paper.              minimal movement. In the case of minimal movement, ROIs
                                                                          were selected manually [95], [96], [97] whereas to cater to
                                                                          head movement or rotation of the head to some degree, various
                  II. R ESEARCH M OTIVATION                               algorithms were used, among which Viola and Jones [98],
   Current contact-based methods have limitations which can               [99] were common. One of the major reasons researchers
be prohibitive for people with certain incapacities, severe               used this library was due to its availability in the OpenCV.
illnesses, or burns as mentioned in section I-B which can                 Researchers used a neural network-based classifier to detect
be mitigated by developing and optimising rPPG systems.                   ROI [100], [101], [102], a statistical model to match a person’s
rPPG is an alternative method to measuring vital sign data                face to an image frame [103] and different algorithms to track
such as HR and SpO2 over contact-based methods such                       features points for head movement in image frames [104]. To
as pulse oximetry. rPPG helps overcome the limitations of                 cater to the movement problem and identify the correct ROI,
pulse oximetry which are stated in section I-B. It has the                one way would be to detect face and ROI for every single
potential to revolutionise vital sign measurement by providing            frame. However, the Viola-Jones bounding box is not very
a more convenient and non-invasive approach to capturing                  accurate and can report false positives and negatives [104]
physiological information from the human body without the                 along with additional computation power in the case of real-
need for physical contact. rPPG research field is expanding               time applications [104]. Kanade-Lucas Tomasi (KLT) was
rapidly, but it predominantly concentrates on monitoring HR,              used by different researchers to track feature points from
neglecting the crucial aspect of simultaneously tracking HR               a face to update ROI location [100], [105], [106], [107],
and SpO2 . An essential dimension of advancing these systems              [108]. Different parts of the body have been used as ROI to
involves comprehending their performance in various settings,             obtain vitals [56], [109], [110], [111], such as the entire face,
including laboratories, clinics, and homes. Unfortunately, there          forehead, and palm, as shown in Table V.
is currently no comprehensive review paper available that
elucidates the rPPG (remote photoplethysmography) process
                                                                          B. Signal Extraction
for both HR and SpO2 and offers an in-depth analysis of the
existing gaps within rPPG systems. This absence of informa-                  Once the ROI has been identified and extracted. The next
tion underscores the importance of identifying limitations and            step is to extract the raw signal from the ROI image data
outlining future directions for researchers interested in further         over a specific time period. The raw signal from a colour
advancing rPPG research.                                                  image includes channels RGB and these values obtained
                                                                          from each channel of the image frame are averaged over
                                                                          all pixels at a time period. For example, red channel pixels
                       III. R PPG P ROCESS
                                                                          averaged for ROI image data for a time period of 60 seconds
   Previous research studies have used a variety of different             (sR (t), sG (t), sB (t)) where s is the signal obtained over time
equipment and set-up to capture data from participants to ob-             t for RGB channels. This process is known as spatial pooling,
tain vital signs. Thermal camera [67], [68], [69], [70], Charge-          and it helps average the noise contained in each pixel [51],
Coupled Device (CCD) camera [71], [72], other affordable                  [28], [112], [113], [114].
web cameras or those built-in laptops [73], [74], [75], [76],
[77], [78], [79], [80], [81], MS Kinect V2 [82], [83], [66],
Kinect Azure [84], GoPro camera with a drone [85] and                     C. Reducing Noise
smartphone [86], [87], [88], [89], [90], [91], [92], [93], [94]             After the raw signal has been obtained, the signal (S)
cameras have been previously used to obtain a person’s vital              containing data from all channels [S = sr , sg , sb ] is passed
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                           4



through a Blind Source Separation (BSS), for example, Inde-
pendent Component Analysis (ICA) or Principal Component
Analysis (PCA) algorithm. This is applied as the signal can
contain additional noise due to skin pigmentation, light source
or any movement. Applying BSS helps extract a clearer signal
from the raw signal input [51], [28], [112], [113], [115].

D. FFT and filter
   FFT is then applied to a raw signal to convert it into
a frequency domain and apply a filter to remove unwanted
frequencies. This is to increase SNR to enhance the quality
of the obtained signal [116], [117]. The most common filter
is a bandpass filter to remove low and high frequencies, for
example, 0.65Hz and 3.5 Hz [51], [28], [112], [113], [118],
[119], [120].

E. Extracting Vital
  Finally, vital sign data is to be extracted from the signal [51],
[28], [112], [113], [121], [122], [123], [124], [125], [126]. A           Fig. 2. Research articles identified for the literature review based on the
                                                                          criteria defined in Table I.
peak is identified from the signal to obtain HR vital data.
Where HR is calculated by multiplying the frequency value
                                                                                                       TABLE I
on that peak by sixty (60) to convert it into BPM, and for                I NCLUSION AND E XCLUSION C RITERIA FOR R PPG L ITERATURE R EVIEW
Respiratory Rate (RR), it is multiplied by the ratio of the
number of peaks over a time period. Researchers used different             #    Inclusion Criteria         Exclusion Criteria
                                                                           1    Measures           HR      Articles that did not fit the inclusion criteria
methods to obtain SpO2 from the pulse signal, which is                          and/or     SpO2    (or     such as those that focused on measuring blood
mentioned in section V-B.                                                       both) and discusses        pressure and health monitoring such as activ-
                                                                                methods/techniques of      ity monitoring.
F. Reliability Check                                                            measuring these vital      Articles focused on security, perception, man-
                                                                                sign data.                 agement, face detection and/or advantages of
   Only two research papers defined unique methods using                                                   remote health monitoring technologies.
SNR ratio, and previous estimates within a history window                                                  Articles focusing on economic, post-operative
                                                                                                           health monitoring involving carers.
to perform consistency and reliability check to ensure history-                                            Articles with incomplete or missing informa-
based reliability of the vital sign data [127], [66].                                                      tion regarding experiment setup, participant
                                                                                                           information and its evaluation.
                       IV. M ETHODOLOGY                                    2    Measures remotely us-      Contact-based monitoring such as wearable
                                                                                ing camera-based tech-     (any form of pulse oximetry), wireless sensors
   In order to identify relevant published work, we conducted                   nology with participants   or radars.
a literature review. PubMed, MedlinePlus, ACM, IEEE Xplore                      in a conscious state       Driver state or accident monitoring.
and Springer Articles were searched using the following key-                    within a lab, clinic or
                                                                                home setting.
words: (“remote”, “non-contact”) and (“heart rate monitoring”,
                                                                           3    Measures humans HR         Measures animals or rodents HR.
“blood oxygenation level”, “rPPG”). Literature was identified                   and/or SpO2 who were       People who cannot consent for themselves.
that fit the criteria detailed in Table I. The date range for the               able to consent for
review was January 1990 – October 2022 (Figure 2). This                         themselves.
                                                                           4    Studies were published     Articles that did not fit the inclusion criteria
was refined further by developing stringent exclusion criteria                  in English.                (Languages other than English).
(also in Table I). A second round was made based using the
same criteria, to include more recent research (October 2022                                          TABLE II
– September 2023). Through this round, 57 additional papers                P REVIOUS S YSTEMS EVALUATION MEASURES FOR SpO2 PERFORMANCE
were identified.                                                                    METRICS OF ROOT M EAN S QUARE E RROR (RMSE)


   V. L ITERATURE R EVIEW F INDINGS : P REVIOUS W ORK                      Year                      Author                      Participants      RMSE
                    WITH ITS L IMITATIONS                                  2021         Mathew et al [86](Model1 PD)                      14        3.07
                                                                           2021         Mathew et al [86](Model1 PU)                      14        2.16
   This section provides details of the previous research on               2022            Casalino et al [128](Still)                    10       1.879
an rPPG system, its performance, conditions, and limitations.              2022          Casalino et al [128](talking)                    10       1.188
It was found that most of the research focuses only on HR,                 2022       Casalino et al [128](slight rotation)               10       1.881
whereas very few focus on SpO2 and only a limited number                   2022       Casalino et al [128](some rotation)                 10       1.063
                                                                           2016          Van Gastel et al [129] (Still)                     4       1.33
of studies focus on both. The system performance metrics                   2016     Van Gastel et al [129] (some movement)                  4       1.64
(Root Mean Square Error (RMSE), r-correlation and Standard                 2022        Pirzada [66] (various movement)                    40        2.5
Deviation Error (σ)) of previous work are listed in Table III
for HR and Table II for SpO2 . Previous research conditions
and their participant information are in Table V and Table IV.
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                       5



                                TABLE III: Lab-based HR systems performance: Standard Deviation
                                Error (σ), Root Mean Square Error (RMSE), and r correlation

 Year     Author                                                          σ                          RMSE                                r
 2010     Poh et al. [73] (Sitting still)                                 2.29                       2.29                                0.98
 2010     Poh et al. [73](with slight movement)                           4.59                       4.36                                0.95
 2010     Poh et al. [73] reported by Hassan et al. [113]                 12.82                      21.08                               0.34
 2010     Poh et al. [73] reported by Waqar et al. [104]                  14.57                      17.70                               0.33
 2011     Poh et al. [74]                                                 0.83                       2.29                                1.00
 2011     Poh et al. [74] reported by Hassan et al. [113]                 12.66                      14.01                               0.44
 2011     Poh et al. [74] reported by Waqar et al. [104]                  18.12                      18.02                               0.14
 2013     Monkaresi et al. [130](ICA)                                     25.54                      35.31                               0.53
 2013     Monkaresi et al. [130](ICA+KNN)                                 4.33                       4.33                                0.97
 2013     Monkaresi et al. [130](ICA+KNN+Regression)                      13.70                      13.69                               0.58
 2013     Holton et al. [131]                                             7.08                       7.73                                0.84
 2013     De Haan et al. [72]                                             2.6                        1.1                                 0.97
 2013     De Haan al. [72] reported by Waqar et al. [104]                 21.65                      21.99                               -0.05
 2014     Hsu et al. [132]                                                -                          7.31                                0.77
 2014     Li et al. [133] VideoHR database                                0.72                       1.27                                0.99
 2014     Li et al. [133] MAHNOB-HCI database                             -3.30                      7.62                                0.81
 2014     Li et al. [133] reported by Hassan et al. [113]                 9.53                       12.47                               0.53
 2015     Yan et al. [134]                                                -                          1.2                                 0.94
 2015     Lee et al. [135] (low dynamic brightness)                       -                          1.8                                 -
 2015     Lee et al. [135] (high dynamic brightness)                      -                          4.7                                 -
 2015     Tran et al. [136]                                               -                          5.72                                -
 2015     Kumar et al. [137] (still)                                      -                          15.74                               -
 2015     Kumar et al. [137] (reading)                                    -                          55.34                               -
 2015     Kumar et al. [137] (watching video)                             -                          97.51                               -
 2015     Kumar et al. [137] (talking)                                    -                          67.08                               -
 2015     Lam et al. [138]                                                -                          8.9                                 -
 2015     Lam et al. [138] reported by Hassan et al. [113]                8.54                       10.34                               0.66
 2016     Haque et al. [139]                                              -                          3.85                                4.65
 2016     Haque et al. [139] reported by Hassan et al. [113]              3.43                       5.96                                0.86
 2017     Al-Naji et al. [85]                                             -                          0.65                                -
 2017     Bousefsaf et al. [140]                                          -                          4.81                                0.78
                                                                                                     (min=2.34 and max=7.38)
 2017     Qi et al. [141]                                                 3.65                       5.0                                 0.74
 2019     Qi et al. [142] (Still)                                         -                          7.21                                0.76
 2019     Qi et al. [142] (head movement)                                 -                          8.70                                0.69
 2019     Qi et al. [142] (active HR)                                     -                          17.88                               0.47
 2021     Wang et al. [143]                                               -                          8.03                                0.27
 2021     Huang et al. [144] (MAHNOB-HCI dataset)                         6.31                       6.42                                0.84
 2021     Huang et al. [144] (UBFC-rPPG dataset)                          6.45                       7.24                                0.73
 2022     Zheng et al. [145] (low illumination)                           5.64                       7.63                                0.85
 2022     Zheng et al. [145] (average illumination)                       4.55                       6.28                                8.75
 2022     Zheng et al. [145] (high illumination)                          3.54                       5.09                                0.86
 2022     Zheng et al. [145] (unbalanced illumination)                    4.96                       7.33                                0.84
 2022     Zheng et al. [145] (slight head movement)                       5.95                       7.03                                0.85
 2022     Pirzada et al. [66] (various movement)                          0.018                      7.8                                 0.85
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                       6



                                         TABLE IV: Previous Systems, FPS, ROI and Tracking detail

 Year       Author              FPS            ROI                         ROI Tracking               Resolution         Channels            vital
 2007       Garbey        et    30             Blood vessel on or          Tandem       Tracker       640×480            Thermal Sig-        HR
            al. [68]                           around Face                 (TT)     for    face                          nal Data
                                                                           and     Measurement
                                                                           Tracker (MT) for
                                                                           vessels
 2010       Poh et al. [73]     15             Entire face                 OpenCV                     640×480            R,G,B               HR
 2010       Poh et al. [74]     15             Entire face                 OpenCV[146]                640×480            R,G,B               HR        and
                                                                                                                                             RR
 2011       Lewandowska         20             Entire face and fore-       Manual                     640×480            R,G,B               HR
            et al. [97]                        head
 2012       Kwon        et      30             Entire face                 OpenCV                     640×480            R,G,B               HR
            al. [147]
 2012       Scalise     et      15             Forehead                    Manual                     320 × 240          R,G,B               HR
            al. [148]
 2012       Pursche     et      30             Forehead, mouth and         not reported               640x480            R,G,B               HR
            al. [149]                          area around eyes and
                                               nose
 2012       Wei          et     30             Entire face                 OpenCV                     640x480            R,G,B               HR
            al. [150]
 2013       Aarts        et     15/30          Entire face                 Manual                     300 × 300          R,G,B               HR
            al. [53]
 2013       Yu et al. [151]     25             Area between eyes           Location and size es-      720 x 576          R,G,B               HR
                                               and lips (cheeks            timated by distance
                                               combined)                   between eyes
 2013       Monkaresi et        30             Entire face or mid-         Robust face tracking       640 × 480          R,G,B               HR
            al. [130]                          dle region with 60%
                                               width and full height
                                               of the face
 2013       Holton    et        15             Entire face                 Not reported               640 × 480          R,G,B               HR
            al. [131]
 2013       De Haan et          Not            Entire face (where          Face         detector      1024 × 752         R,G,B               HR
            al. [72]            reported       facial hair pixels are      by     Voila     and
                                               removed)                    Jones [152]
 2014       Hsu           et    29.97          Entire face                 OMRON          OKAO        1920 × 1080        R,G,B               HR
            al. [132]                                                      face detection
 2014       Jiang         et    15             Entire face                 Not reported               400 x 400          R,G,B (G se-        HR
            al. [153]                                                                                                    lected)
 2015       Yan           et    15             Forehead                    Manual                     1280 × 720         R,G,B               HR
            al. [134]
 2015       Lee           et    Not            Region under eyes to        Not reported               1280 x 720         R,G,B (G se-        HR
            al. [135]           reported       nose                                                                      lected)
 2015       Tran          et    10             Entire face                 Voila             and      640 × 480          R,G,B (G se-        HR
            al. [136]                                                      Jones [152] and                               lected)
                                                                           KLT tracker [154]
 2015       Bal et al. [37]     30             Entire face                 Cascade classifier by      640 × 480          R,G,B               HR and
                                                                           Viola and Jones[152]                                              SpO2
 2016       Haque         et    61             Entire face                 Viola Jones                780 × 580          R,G,B               HR
            al. [139]
 2017       Al-Naji       et    60             Entire face                 Voila               and    1920 × 1080        R,G,B (G se- HR and
            al. [85]                                                       Jones [152]                                   lected)         RR
                                                                                                                             Continues on next page
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                       7



                                                  TABLE IV – Continued from previous page
 Year       Author              FPS            ROI                 ROI Tracking            Resolution                    Channels            vital
 2018       Al Naji       et    30             Chest               Kinect       skeleton 1920 × 1080                     R,G,B,IR,           HR and
            al. [82]                                               tracker                                               Depth               RR
 2019       Waqar         et    15             Face cheeks (40×40 Face feature tracker 640×480                           R,G,B               HR
            al. [104]                          pixel)              by      Saragih      et
                                                                   al.[155]
 2021       Huang         et    30             Area under eyes and Dlib and Kernel Cor- 640 x 480                        R,G,B (G se-        HR
            al. [144]                          above lips (cheeks relation Filter (KCF)                                  lected)
                                               combined)           tracking
 2021       Mathew        et    30             Palm and back of Not reported               Not reported                  R,G,B               SpO2
            al. [86]                           hand
 2021       Ryu           et    30             Forehead,    cheeks Linear Support Vec- 640 × 480                         R, G, B             HR
            al. [156]                          and nose            tor Machine (LSVM)
                                                                   and prediction model
                                                                   to obtain facial land-
                                                                   marks
 2022       Casalino et         30             Forehead and cheeks OpenCV             and 640 × 480                      R, G, B             SpO2
            al.     [128],                                         KLT [154]
            [157]
 2022       Zheng       et      40             Forehead                    Multi-Task                 1280 × 720         R, G, B (G          HR
            al. [145]                                                      Convolutional                                 selected)
                                                                           Neural     Network
                                                                           (MTCNN)       [158]
                                                                           and local model
                                                                           (CE-CLM)[159]
 2022       Pirzada       et    Variable       dynamic     selection       OpenCV                     1920 × 1080        R, G, B, IR,        HR and
            al. [66]                           based    on     SNR                                    (colour) and       Depth               SpO2
                                               (Forehead,       lips,                                 512 × 424
                                               cheeks,    right–left
                                               cheeks with the
                                               nose)


                               TABLE V: Previous Systems and Experiment Detail (n: number of
                               participants)

        Year Author                   Participants                   Equipment                       Experiment Conditions
        2007 Garbey et al. [68]       n=34                           Thermal Camera                  Controlled lighting and re-
                                                                                                     stricted participant movement
        2010 Poh et al. [73]          n=12                           Camera embedded in a            Resting with restricted (or no)
                                      Male:10, Female:2              Mac laptop                      movement and indirect natural
                                      Ethnicity:      Asians,                                        light
                                      Africans and Caucasians
                                      Age Group: 18 to 31
                                      years
        2011 Poh et al. [74]          n=12                           Camera embedded in              Resting with restricted (or no)
                                      Male:8, Female:4               laptop                          movement and indirect natural
                                      Ethnicity: Caucasians                                          light
        2011 Lewandowska et           n=10                           Logitech webcam                 Resting with no movement and
             al. [97]                 Male:10, Female:2                                              with indirect natural light
                                      Ethnicity: Caucasians
                                      AgeGroup: 20 to 64
                                      years
                                                                                                              Continues on next page
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                       8



                                              TABLE V – Continued from previous page
       Year Author                    Participants            Equipment                              Experiment Conditions
       2012 Kwon et al. [147]         n=10                    iPhone4 camera                         Resting state no movement and
                                      Male:8, Female:2                                               with indirect natural light
       2012 Scalise              et   n=7 infants             Digital camera                         Resting state indoors with indi-
            al. [148]                 Male:3, Female:4                                               rect natural light
       2012 Pursche              et   n=Not Reported          Webcam                                 Resting state with restricted (or
            al. [149]                                                                                no) movement and with indirect
                                                                                                     natural and florescent light
       2012 Wei et al. [150]          n=20                           Webcam                          Resting state with restricted
                                      Male:11, Female:9                                              movement and with indirect
                                      AgeGroup: 20 to 80                                             natural and spotlight
                                      years
       2013 Yu et al. [151]           n=1                            Digital camera                  Resting and active HR with
                                                                                                     some movement and fluores-
                                                                                                     cent and indirect natural light
       2013 Aarts et al. [53]         n=19 infants                   Digital camera                  Resting state indoors with indi-
                                      Age: 25 to 42 weeks                                            rect natural light
       2013 Monkaresi            et   n=10                           Logitech webcam                 Resting and active state with re-
            al. [130]                 Male:8, Female:2                                               stricted movement with fluores-
                                      Ethnicity:        Cau-                                         cent and indirect natural light
                                      casian(80%)        and
                                      Asian(20%)
       2013 Holton               et   n=18                           Logitech Pro Webcam             Resting state with restricted
            al. [131]                 Male:16, Female:2                                              movement with fluorescent and
                                      AgeGroup:22 to 62                                              indirect natural light
                                      years
                                      Ethnicity:   Caucasian,
                                      African and Asian
       2013 De     Haan     et        n=117                          CCD camera                      Resting state with studio lights
            al. [72]
       2014 Hsu et al. [132]          N=4                            SONY      XDR-XR500             Experiment Conditions
                                      Male:4                         video camera
                                      Ethnicity:Asian
                                      AgeGroup: 22 to 25
       2014 Jiang et al. [153]        n=15                           LG G2 phone                     Ambient light with restricted
                                      Male:12, Female:3                                              movement
                                      AgeGroup:25 to 35
                                      years
       2015 Bal et al. [37]           n=2 healthy (for HR)           Lenovo T430 laptop we-          Resting state with some move-
                                      n=7 PICU (for HR)              bcam                            ment and indirect natural or flu-
                                      n=6 (for SpO2 ) n=3                                            orescent light
                                      PICU (for SpO2 )
       2015 Yan et al. [134]          n=15                           CCD camera                      Resting and indirect natural
                                      Male:7 and Female:8                                            light
                                      AgeGroup: 20 to 35
                                      years
       2015 Lee et al. [135]          n=10                           Canon 6D camera with            Resting with restricted move-
                                      Male:8 and Female:2            focal lens length fixed to      ment where the light source is
                                                                     EF 50mm F1.4 USM                from a screen showing video
       2015 Tran et al. [136]         n=10                           Logitech C920 webcam            Resting with some movement
                                      Male:7, Female:3                                               and ambient light (low and
                                      AgeGroup: 20 to 35                                             bright)
                                                                                                             Continues on next page
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                       9



                                              TABLE V – Continued from previous page
       Year Author                    Participants            Equipment                              Experiment Conditions
       2016 Haque                et   n=27                    Digital camera                         Controlled natural light source
            al. [139]                 Male:12, Female:15                                             indoors and light from LCD
                                                                                                     screen
       2017 Al-Naji et al. [85]       n=15                           Drone UAV (3DR solo)            Natural light (outdoors) at a dif-
                                      Male:10, Female:5              with a GoPro camera             ferent time of the day. Rest-
                                      AgeGroup:2 to 40                                               ing state in three phases where
                                                                                                     participant was talking or with
                                                                                                     some head movement and with
                                                                                                     no movement.
       2018 Al Naji et al. [82]       n=10                           KinectV2                        Resting state (on bed) in a
                                      Male:5,         Female:5                                       bright and dark environment
                                      (healthy participants)
                                      AgeGroup:1 to 6 years
                                      children and a 36 year
                                      old
       2019 Waqar                et   n=16                           Logitech webcam                 Natural light and ambient light
            al. [104]                                                                                (bulb and projector light) with
                                                                                                     movement upto 45 degree
       2021 Huang                et   n=35                           Logitech camera                 Lab based but other experiment
            al. [144]                 Male:16, Female:19                                             conditions not reported
                                      AgeGroup:24 to 32
       2021 Mathew               et   n=14                           Smartphone camera               Restricted movement and light
            al. [86]                  Male:6, Female:8                                               source available in the setup
                                      AgeGroup:21 to 30                                              area
                                      years
       2021 Ryu et al. [156]          n=13                           Built camera of Lenovo          Restricted movement with
                                      Male:5, Female:8               laptop                          some head motion and ambient
                                      AgeGroup:23 to 28                                              light
                                      years
                                      Ethnicity: Asian
       2022 Zheng et al. [145]        n=40                           Sony HDR CX-45                  Resting state with some head
                                      AgeGroup: 20 to 40                                             movement allowed and con-
                                      years                                                          trolled (intensity of light ad-
                                                                                                     justed for participants) multiple
                                                                                                     LED sources
       2022 Casalino         et       n=10                           Digital camera                  Six types of head movements
            al. [128], [157]          Male: 8, Female: 2                                             with natural light
       2022 Pirzada et al. [66]       n=40                           Kinect V2                       Participant movement allowed
                                      Male: 15, Female: 25                                           in front of the camera. They
                                                                                                     were laughing, talking and a
                                                                                                     few moving to approx. 45 de-
                                                                                                     grees.
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                   10



A. Remote HR Measurement                                                  such as detrending and smoothing the signal data. The system
                                                                          was updated to select a component with the highest peak
   rPPG was introduced and demonstrated by using a thermal                after applying FFT and filter, which was further smoothed by
camera to record and analyse face data [67], [68]. This was               moving average filter [74]. However, the study was conducted
to extract information about cardiac pulse, blood flow, and               within a lab setting (in a controlled environment) with only
breathing rate. The researchers tracked the face movement                 a limited number of participants (n=12). In addition to that,
and used a blood vessel (blood vessel registration) as ROI to             restricted movement within a controlled environment does not
extract a thermal signal. After extracting the thermal signal             replicate realistic environments. The face tracker used in the
and removing noise, a Fourier Transform was applied to                    study detected multiple or no faces which the system handled
obtain a pulse signal. The performance of the system was                  by using the previous face captured; however, this method can
reported to be 88% [67]. However, the research does not                   fail in a real-life setting as it may not capture the real vital
state RMSE, r-correlation or Mean Absolute Error (MAE)                    reading over time (using the previous face for a certain time)
values. In addition to that, the research data was gathered in            resulting in inaccurate HR readings.
a controlled illumination environment where the participants’                 Different researchers used various ROIs from face images
movement was restricted (still state). The system might not               obtained from participants to measure HR remotely. Face
perform well in a real-life scenario as illumination may vary             ROIs included full face, forehead, lips, eyes or nose and
and participants are not restricted from movement. Along with             cheeks, which varied in pixel size. These ROIs may contain
that, this thermal equipment is expensive [104], [69] which can           regions which cannot provide information related to HR for
be difficult to deploy on smaller budgets [104], [69].                    example eyes, teeth, beards etc., which can impact the overall
   Another study was also conducted utilising a thermal cam-              performance of results. In the case, where only the mouth area
era that used the forehead as ROI to measure and analyse                  is focused to obtain HR, it can impact the error rate when a
signal data to generate HR. During data acquisition, if the par-          person is talking or laughing as teeth do not provide a pulse
ticipant changed the head position in any direction, the system           signal to obtain HR. To cater to this problem, researchers [100]
failed to capture data from the defined ROI [69]. Researchers             introduced neural networks for skin classification [163] to
used the Auto-Regressive Moving Average (ARMA) model                      determine skin colour from the face image. This ROI (skin
to obtain HR from the signal [160]. The biggest drawback                  pixel) was labelled and tracked using a mean-shift tracker,
is that even if the signal provides a reasonable result, the              which iteratively shifts points of data to the average of points
participant’s movement in real-life can fail the system since             of data nearby [108]. The HR was obtained after applying
it only tracks the forehead. In the case of a headscarf or                FFT and utilised a data adjustment scheme which resulted in
longer hair, it is also highly likely to produce a reading that           obtaining HR in a short time. This work was further extended
is not accurate. Along with that, a person’s Body Temperature             using multiple video data, which reduced the error rate [164].
(BT) and environmental temperature could impact the signal                However, these data do not cater to the different light sources
extracted from a thermal video. Again, the expensive thermal              and movement of participants and the system has not been
equipment would also make it infeasible to deploy on a limited            validated in a real-life scenario.
budget [104], [69], [161].                                                    Researchers most commonly used PCA [148], [97], [165],
   Remote HR measurement has also been accomplished using                 [166], ICA [167], [100], [168], [169], [170], [153], [171],
a CCD camera. Researchers used thirty (30) mean seconds of                [172], FastICA [53], [173], [151], [133], [138], [105],
image data captured from the camera and analysed the change               [174], [100], [168], [170], [153], [175], [176], Robus-
in brightness on participants’ face regions from the cheeks.              tICA [149], Joint Approximation Diagonalization of Eigen-
After analysing the signal data obtained from participants,               matrices (JADE) [147] and also Laplacian Eigenmap (LE)
HR peak was identified [71]. Another research used a CCD                  algorithms [150] for extracting source signals from RGB
camera to remote measure HR. It focused on participants’                  channels to obtain HR. One of the research used LE to extract
movement and noise from light using chrominance rPPG to                   signal sources from the face data obtained from participants.
remove specular reflection variation. They used a combination             LE is also a dimensionality reduction technique but is non-
of red and green channels to extract signals from defined                 linear to find the internal structure of the data. The research
ROI [72]. Once again, both these studies were conducted in                revealed better results in comparison to other dimensionality
a controlled setting which used specific lighting. Deploying              reduction techniques. However, this has not been tested on a
this system in a real-life scenario could impact the results              larger dataset obtained from realistic environments. In addition
(inaccurate readings) due to various types of illumination                to that, the subject movement was still restricted in this
present in realistic environments. CCD camera used in this                research study.
research is also expensive and bulky [104], [71].                             A research study used Eulerian video magnification to
   One of the early investigations to obtain HR used a laptop             measure changes in the face region of the participants. The
camera to acquire face colour images consisting of RGB                    data was obtained in the form of a video that was spatially
channels. ICA, FFT and a frequency filter were applied to                 decomposed into various frequency bands to which temporal
the channel data (RGB) to obtain the pulse signal. The second             filtering was applied and finally amplified by a factor. This
component (green channel) was found to typically produce the              was implemented on data where participants were in a still
strongest pulse signal in this research study [73], [162]. This           state [177]. Recent studies followed a similar approach to es-
research was further refined by adding signal preprocessing               timate HR and RR from video data as well [178], [179]. Since
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                   11



in real life, a person would be in motion, it is not possible to          face data. The spatial-temporal quality dissemination of the
extract HR signal using this method. In addition to that, this            face ROI was then calculated depending on SNR. Adaptive
method may not work well when there is high noise present                 ROIs were obtained by computing mean shift clustering and
in the signal. Research conducted also used machine learning              adaptive thresholding SNR maps, which then increased the
techniques to measure remote HR [180], [181], [182], [183],               accuracy of estimating HR [202], [203]. However, the system
[184], [185], [186]. Where the researcher [130] expanded on               validation is limited to only controlled lab-based environments
the work done by Poh et al. [73]. However, the accuracy drops             and needs to be stress tested for realistic environments. An-
for participants in motion and under different light sources.             other study conducted using Kinect V2 used skeleton tracking
To counter this, the researchers [130] created a study set up             to obtain HR and RR by monitoring the chest region movement
to include more movement among participants. Compared to                  with and without a blanket over a participant (infant). This was
Poh et al. [73], instead of choosing a single pulse component             to monitor cardiopulmonary irregularities such as bradycardia
to identify a peak, Monkaresi et al. [130] used a machine                 to process unclear ROI under well-lit and dark light conditions
learning approach to select the pulse component among all                 with different sleeping positions. In case of abnormalities
channels (RGB components).                                                were detected, an alarm would be triggered to notify the
    This approach also included applying power spectrum anal-             carer [82]. However, the system may fail if a participant is
ysis, k-Nearest Neighbour (KNN) and linear regression to each             sleeping on their stomach. Another constraint is the reliability
component extracted after applying ICA to obtain features                 of movement features to obtain the vital, which can create
and classify them. KNN outperformed linear regression for                 inaccurate observations for different types of motions such
selecting pulse signal components to obtain HR. However,                  as walking, talking or micro facial gestures. These voluntary
generalising the model among the participants can bear dif-               movements can impact the reliability of the vital data obtained.
ferent results or not perform well when new participants are              A robot with a video camera incorporated has also been used
introduced to the system on which it has not been trained yet             to obtain HR. The aim was to design a robot for older adults to
and may therefore fail in a real-life scenario. Furthermore, the          do some exercise and measure their vital [193]. However, the
study was conducted in a controlled environment with specific             accuracy drops with movement and is not inexpensive which
light conditions.                                                         can be difficult to deploy on budget, especially for those within
    To cater to challenges associated with different illumina-            the middle to lower-income households around the world.
tion and participant movement, Li et al. [133] suggested a                   Studies conducted restrict participants from any internal
technique based on Normalised Least Mean Square (NLMS)                    or external movement. External movement includes a person
adaptive filtering and face tracking using the Viola-Jones                moving their head or even walking around in the room,
face detector [152] to overcome these challenges. NLMS                    whereas internal movement is the motion of facial attributes
is an extension of the Least Mean Square (LMS) adaptive                   such as talking where the mouth region is moving (moving
filter, which is used to simulate the selected filter. NLMS               lips) etc. In a real-life situation, these movements would be
was used on raw signals to improve the data impacted by                   expected, which can increase noise when calculating vital
different light variations. To identify and locate face landmarks         signs. Research focusing on the head motion of participants
Discriminative Response Map Fitting (DRMF) the method was                 from a video has been addressed by researchers [96], [204],
used in the initial image frame. KLT [154], [187] algorithm               [205], [105], [206], [207], [208], [209], [210], [211], [212],
was then used to continue tracking the ROI. Researchers                   [213], [214], [215], [216], [217], [218], [219], [220], [221],
used the MAHNOB-HCI [188], [189], [190], [191] dataset                    [222], [223]. Where one of the researchers suggested tracking
for research studies to test their techniques. The results from           velocities of feature points on the face using Viola-Jones
their research exceeded the accuracy of previous studies.                 face detector and then tracking ROI by using KLT [96].
However, the database contains data obtained in a controlled              While another research focused only on a single ROI, specif-
environment with only slight movement in a lab setting. ROI               ically the forehead [224], [225], [226], this was as micro
tracking also fails when participants move at an extensive                expressions below the eye line are prone to more motion as
angle and participants’ facial expressions created noise which            compared to forehead [225]. Researchers have also addressed
then shows high variations in the obtained signal. Different              this movement-based HR monitoring by using Face Quality
researchers have used datasets collected from lab setups to test          Assessment (FQA), where low-quality image frames can be
and validate their methods; However, these have not been vali-            discarded, so the noise is not contributing to the final obtained
dated in realistic environments [192]. Various datasets include           values. FQA considers four parameters, including resolution,
PURE [193], MAHNOB-HCI [194], [195], COHFACE [196],                       luminance, sharpness, and face trajectory, to determine if the
MMSE-HR [197], BH-rPPG [198], MPSC-rPPG Dataset[199]                      face image requires to be removed. To track face feature
and UBFC-RPPG [200] and ARPOS dataset [66], [201].                        points Good Feature Tracking (GFT) method was used on the
    Another study [140] suggested a method to select the most             image data obtained. Landmarks from the face were obtained
suitable ROI pixels. The researchers segmented the face region            using the Supervised Descent Method (SDM) combined with
into various sub-regions on the basis of lightness dispersal. The         GFT to obtain face feature points and track movement and
most suitable sub-regions were then chosen and grouped by as-             hence provided improved signal quality to obtain HR [139].
sessing their SNR [140]. Another study focused on improving               However, these motions were restricted and conducted in a
signal quality by reducing noise obtained from participants’              controlled manner within a lab setting. The research systems
face data by applying the block-based spatial-temporal on the             were deployed by the researchers on specific hardware (lab-
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                   12



based systems with enough RAM and Graphics Processing                     blue wavelength bands. However these researches [37], [157],
Unit (GPU)) to apply these techniques with controlled guided              [128], only used a 0.5m range, which is short for a realistic
participation which does not necessarily reflect a real-life en-          scenario [37], [157], [128].
vironment. People from lower to middle-income backgrounds                    The ARPOS research presented an innovative approach
also cannot take advantage of the system requiring expensive              to measuring SpO2 , by utilising extinction spectra of oxy-
hardware [227], [228]. In addition to that tracking, a specific           haemoglobin and deoxy-haemoglobin. They used a ratiometric
ROI such as only the forehead from the face can fail where a              measurement technique, dividing the recorded pixel intensity
participant’s full face is not in front of the camera. In addition        between two distinct spectral ranges, red (600–700 nm) and
to that various research methods focusing on measuring HR                 infrared (800–900 nm) to obtain this vital data. The error rate
need to be validated within realistic environments to check               from this research was impressively found to be consistent
how different factors such as illumination, facial hair (such             over all participants for different skin pigmentation in resting
as beard), makeup and FPS impact signal data used to obtain               and active states of ±2%. However, this needs to be clinically
vital sign data [229], [230], [231], [232]. To increase SNR               validated to stress test the system before this relying on this
it has been suggested to use a monochromatic camera with                  technique.
a green range filter. This study also used weighted average                  Another research used hand palms to measure SpO2 by
on the various face ROI. A deformable face fitting algorithm              applying spatial averaging, obtaining R, G, and B time series
and KLT tracking [154], [233] algorithm tracked and extracted             and applying Convolutional Neural Network (CNN) structure.
face features [137]. However, the RMSE obtained from this                 However, using palms under a camera is not very practical
research is very high as mentioned in Table III which shows               as people in real-life would be required to keep their hands
that it is not a feasible method to apply in a real-life system.          still under a camera. In addition to that, hands are also a less
A recent study proposed a method that uses Eulerian Video                 exposed part of the body compared to that of the face, which
Magnification (EVM), Quality Assessment (QA) of signal, and               would make it difficult to deploy it in a real-life scenario [86],
Adaptive Chirp Model Decomposition (ACMD) to obtain HR.                   [238].
They validated the system in different illuminations and with                Different equipment has been used for the purpose of
some head motion [145]. Different researchers also looked                 rPPG, which includes a CCD camera, smartphone, laptop’s
into ambient, natural and varying illumination [234], [235],              webcam, drone with camera and Kinect as mentioned above.
[236]; However, once again, the setup was within a controlled             Each device has its own characteristics such as resolution,
setting where participants were at a distance of 0.6m from the            dimensions, processing power, data type collected and cost
camera. The participant diversity information was not revealed            etc. Low and high-resolution digital cameras, and smartphone
in the research paper. In addition to that, only the forehead is          cameras capture RGB channels have been used in most studies
selected as ROI which would fail if the participant is not facing         to obtain vital values; whereas thermal camera allows for
the camera. Only one study was found that was conducted in                capturing thermal data of a participant. However, expensive
participants’ home environments, involving different camera-              equipment such as thermal [104], [69] or CCD equipment [71]
to-subject distances, and shared its open dataset. However, it            (as defined in the previous section V-A) would not make it
reported a higher error rate, particularly among individuals              feasible to deploy on a limited budget. Smartphones need to be
with darker skin pigmentation (Fitzpatrick scale IV and above)            continuously held in hand, which can be tiring and impractical
and those in an active state [66].                                        for a longer period of time or due to any incapacity.

                                                                                VI. L IMITATIONS OF E XISTING R PPG S YSTEMS
B. Remote SpO2 Measurement
                                                                             There are several limitations in the existing rPPG research
   Only a few studies published presented methods to obtain
                                                                          systems that researchers can focus on improving which are
SpO2 . A new method to cancel aliased frequency components
                                                                          listed below:
induced by fluorescent light flickering has previously been
proposed based on autoregressive (AR) modelling and pole
cancellation, which improved the effectiveness of the method              A. Equipment limitations
under fluorescent illumination [237]. The research was con-                  Thermal and CCD cameras used in these research studies
ducted on patients undergoing kidney dialysis (in a resting               can be very expensive [104], [69], [227], [228], [161], [239] to
state with minimal movement) [237]. However, movement                     use especially for middle to lower income countries. Another
and illumination change increased noise, in turn impacting                problem with using a thermal camera is that it can generate
system accuracy. The research also does not provide RMSE,                 temperature from the body and also the environment, which
r-correlation or σ for SpO2 . While using a webcam, another               can impact the data acquired from a participant, such as
research measured SpO2 and HR by using an algorithm                       thermal noise [104]. Furthermore, ambient sensing of oxygen
for noise removal based on Dual-Tree Complex Wavelet                      saturation through multispectral imaging has been explored
Transform (DTCWT) to fix motion artefacts and artificial                  but such systems require specialist scientific equipment which
illumination [37].                                                        can be expensive to measure SpO2 [240], [241], [242], [243],
   Researchers also used R, G, and B channels to obtain SpO2              [244].
by assessing the pulse signal at two wavelengths of 660nm                    The equipment employed in these studies has primarily been
and 940nm [157]. This was obtained by comparing red and                   limited to laboratory settings, utilising specialised hardware
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                   13



with ample RAM and GPU resources. However, this lab-based                 conceals the forehead, or when the individual is positioned
approach may not readily translate to real-world environ-                 at an oblique angle to the camera. Therefore, it is crucial
ments, potentially causing system failures. In clinical or home           to subject a system to comprehensive testing across diverse
settings, individuals may be positioned at varying distances              settings to validate its performance and evaluate its error rate.
from the equipment, making it essential for the system to                    Tracking people can also be occluded by objects, other
deliver accurate readings under diverse circumstances. This               people or both from the camera’s view to send data to the
becomes especially critical in triage settings where versatile            system which is common for front-viewing cameras utilised by
performance is essential.                                                 the systems [245]. Due to occlusion, a user’s skeleton cannot
   Most of the research studies except the ARPOS research                 be identified [245]; however, existing research has identified
conducted among participants’ homes used specific hardware                several methods to help solve this issue which includes API
to acquire data where FPS from a camera was 15, 30 or 60                  tracking of multiple people’s positions in an environment
as shown in Table IV. This means the signal obtained from                 where occlusion occurs [246], [247], [245], location-aware
each channel (RGB) always had a constant FPS of 15, 30 or                 wearable haptics [248], sound localisation [249], using API, a
60. The system (code) and equipment (computer and camera)                 toolkit to track and multiple cameras within an environment to
were set up by the researcher in all studies and had enough               track multiple peoples and joints using depth data [245] and
processing power, RAM, graphics card and storage space to                 using shadow and skeletal fusion data to track people within
collect this data. However, people in a real-life scenario may            an environment [250]. Occlusion needs to be further studied
not have access to expensive scientific equipment where the               related to the rPPG systems.
RAM, graphics card and GPU may impact the FPS and in
turn, impact the number of samples in a signal obtained for
each channel and if the system does not cater to this, it may             D. Participant Diversity and Experiment Conditions
impact error rate of the system. ARPOS research found that                   Most of the research mentioned in Table V and Table II
FPS impacts signal quality that is used to obtain vital data              have a limited number of participants with a narrow range
obtained data from realistic scenarios [66].                              of skin pigmentations. Specifically, when examining studies
                                                                          related to SpO2 , only one of them featured a substantial
B. Controlled Environments                                                participant group of 40 [66], while the remaining studies
                                                                          included fewer than 15 participants, as indicated in Table II.
   rPPG studies have predominantly been conducted within
                                                                          For HR measurement, a similar trend emerges with most
controlled environments where only one study evaluated their
                                                                          studies having a limited number of participants. Only three
system in participants’ homes. While it is important to initially
                                                                          studies stood out with a larger number of participants [145],
test and validate these systems in controlled environments,
                                                                          [66], [72]. Among these, two studies involved 40 participants
it is equally crucial to evaluate their performance in real-
                                                                          each [145], [66]. However, only one of these studies collected
world scenarios, particularly within clinical settings. Clinical
                                                                          vital sign data within realistic home environments, encom-
environments encompass a wide range of heart rate and
                                                                          passing both HR and SpO2 measurements [66]. The third
respiratory conditions, involving diverse participants. This
                                                                          study [72], which included a substantial number of participants
real-world validation against clinical standards is vital for
                                                                          of 117, only focused on measuring HR and was conducted in a
ensuring the effectiveness and reliability of such systems.
                                                                          controlled environment resembling a studio setup with limited
Researchers need to ensure they share evaluation measures
                                                                          movement and utilising expensive equipment [72]. Whereas
when discussing the results of their research systems to ensure
                                                                          the rest of the research studies in the Table V had a much
further progression in the rPPG field.
                                                                          lower number of participants with restricted experimented
   Currently, there is no rPPG system that is currently com-
                                                                          conditions. Furthermore, an important aspect is that, most
mercially available that can monitor these vital signs remotely
                                                                          of the studies neglected to measure oxygenation levels at a
unobtrusively and has been clinically validated. It is crucial
                                                                          distance, as shown in Table IV.
for such systems to be validated in real-life environments
                                                                             All the research considered only one participant at a time
including labs, homes and clinics to stress these systems.
                                                                          except a few studies which included 2, 3 or even 6 participants
Furthermore, the effectiveness of these systems for monitoring
                                                                          measuring at a time [51], [66]. Measuring multiple participants
health in clinical settings has yet to be fully validated. It is
                                                                          simultaneously is still a feature required, especially when
crucial that rPPG systems demonstrate the ability to promptly
                                                                          multiple people are within an environment. All the research
identify patients at the highest risk of health deterioration,
                                                                          studies mentioned above had participants closer to the camera
highlighting the significant advantages of utilising such remote
                                                                          (up to a distance of 0.5 from the camera) and only two studies
technology in healthcare.
                                                                          considered measuring HR up to 4m [82], [66]. Most of the
                                                                          studies also do not disclose participant characteristics. A wider
C. ROI Selection and Occlusion                                            range of demographics such as various skin pigmentation and
   Moreover, relying solely on a single Region of Interest                ethnicity need to be included in the research studies so it’s not
(ROI), like the forehead or cheeks, can prove ineffective in              only validated and made available for one specific group of
measuring vital signs. This limitation becomes evident when               people but can benefit everyone.
the chosen ROI is obscured from the camera’s view, for                       In a real-time situation, participants’ environments may
instance, when a person wears a headscarf or has long hair that           vary such as triage environments in clinics, care homes or
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                   14



people’s homes and different factors such as face rotation,               Table III, demonstrated a higher error rate in such cases.
facial expression, varied distance from the camera, illumi-               In contrast, a recent study, ARPOS [66], showcased a lower
nation, beards, skin pigmentation etc. can be present which               error rate and introduced effective techniques across white and
can impact the system’s obtained data. Parameters related to              darker skin pigmentations. However, the study’s dataset did not
makeup and beard were only limited to two studies, however                include any black participants.
with only a small number of participants [136], [66] and                     Another critical observation from this review is the limited
one study also does not analyse or segment results based on               consideration given to participants who wear makeup, such
these parameters [136]. These experiments are important to be             as lipsticks or concealers, or those with facial hair, ranging
conducted within different age groups, skin pigmentation and              from light to heavy beards. These factors can significantly
different environmental parameters.                                       influence the accuracy of data readings in rPPG systems.
                                                                          Only two studies were found which stated participants wearing
E. Dataset                                                                makeup[66], [251]. Both research studies found makeup in
                                                                          Colour and IR impacted the accuracy of the rPPG systems
   Most of the studies did not share open data and code from
                                                                          and suggested further rigours testing. However, the ARPOS
their research. Only a limited number of public databases
                                                                          study only had one participant wearing lipstick [66] whereas
are available; however, they also are conducted within a lab
                                                                          the other research study only had participants wearing founda-
environment with restricted parameters such as light, move-
                                                                          tion [251]. Consequently, it becomes important to rigorously
ment and not realistic distance from the camera. There is
                                                                          validate these systems, accounting for these various biases, and
a lack of publicly available data sets collected from a real-
                                                                          further evaluating their performance across different genders
life environment, so the system evaluation measures can be
                                                                          and age groups.
tested on those to evaluate their system [51], [66]. Only one
dataset was found collected from the home environments of
participants but this does not include participants with black                                     VIII. S UMMARY
skin pigmentation [201]. Studies conducted restrict partici-                 This paper presents an in-depth literature review on rPPG-
pants from micro facial gestures or physical movement during              related research that can measure HR and/or SpO2 of peo-
vital data acquisition. In addition to that, if the error rate is         ple at a distance. Various processes, techniques, participant
not evaluated for realistic environments with natural movement            characteristics, equipment and experiment conditions used in
or for example during undergoing treatment, it can result in              the research studies were discussed. The performance and
failure to accurately measure vitals due to the presence of               evaluation measures of previous research and its limitations
noise. Therefore, it is essential to measure vital sign data              were presented in this paper as well. Various equipment that
in real-life environments [51], [66]. Face tracking will also             was utilised included a thermal, CCD, web camera, Kinect V2,
impact ROI selection when movement takes place, depending                 and camera installed in robots, drones and smartphone cameras
upon the lighting, and exposure length of the camera, it                  have been detailed in this paper. The common process for
could potentially create blurry frames, and it is important to            extracting these vital signs usually involves ROI selection, ex-
analyse data with noise to ensure the system will be able                 tracting raw signals, preprocessing data, applying algorithms,
to perform as required in a real-life environment [51]. It                FFT, filtering and identifying vitals. The review found that
would be more beneficial if video streams of Colour, IR                   most research studies focused on measuring HR, a few on
and Depth Videos would be made available open source so                   SpO2 and only a very limited number of research focused on
researchers can analyse the realistic data including various              measuring both vital sign data in a remote manner.
movements, illumination, environments, skin pigmentation and                 Most of the research studies for measuring HR had low
other factors with their respective timestamps to analyse their           participants and only a couple had a higher number of partici-
algorithms.                                                               pants (as shown in Table V and discussed in section VI-D); but
                                                                          were conducted in a very controlled setup or lab environments
                 VII. B IAS IN R PPG S YSTEMS                             which cannot be replicated in real-life scenarios. In addition
   Discussing rPPG systems presents several challenges, par-              to research data being gathered mostly in a controlled environ-
ticularly because they rely on camera-based technology fo-                ment or a lab setting; it also restricted participants from micro
cused on capturing facial data. These challenges become                   facial gestures or physical movement of their arms or face
especially noticeable due to the diversity of participants’ skin          rotations as in a real-life situation people cannot be expected
pigmentation. rPPG systems must be accurate, as they fall                 to be very still for multiple minutes when their vitals are being
under medical technology upon which people may depend                     measured as natural movement is normal (such as talking,
once they become commercially available. Therefore, rigorous              rotation and movement due to facial expressions) which can
validation and extensive testing across a diverse range of                increase noise in the data.
participants are imperative. Many publicly available databases               There is only one real-life scenario database publicly
primarily emphasise individuals with lighter skin pigmen-                 available collected to validate rPPG systems [66]. Previous
tation, typically categorised under the Fitzpatrick scale I-              research needs to consider various factors when designing an
III. Neglecting diversity can pose a significant disadvantage             rPPG system including varying camera-to-subject distances,
when deploying rPPG systems; making it beneficial only for                fluctuating frames per second (FPS), computational resource
a specific group of people. One study [137], as shown in                  requirements, diverse environments, illumination conditions
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                               15



and participant diversity. Furthermore, it is crucial to validate               [12] J. Buekers, J. Theunis, P. De Boever, A. W. Vaes, M. Koopman,
and test for performance under conditions involving natural                          E. V. Janssen, E. F. Wouters, M. A. Spruit, J.-M. Aerts et al.,
                                                                                     “Wearable finger pulse oximetry for continuous oxygen saturation
movements during vital sign measurements that may lead                               measurements during daily home routines of patients with chronic
to inaccurate results. This issue becomes particularly critical                      obstructive pulmonary disease (copd) over one week: observational
when considering real-world deployments such as clinics and                          study,” JMIR mHealth and uHealth, vol. 7, no. 6, p. e12866, 2019.
                                                                                [13] E. A. Kiyatkin, “Respiratory depression and brain hypoxia induced
hospitals.                                                                           by opioid drugs: Morphine, oxycodone, heroin, and fentanyl,”
   In conclusion, the field of rPPG has made significant                             Neuropharmacology, vol. 151, pp. 219–226, 2019. [Online]. Available:
progress in recent years. This review has highlighted various                        https://www.sciencedirect.com/science/article/pii/S0028390818306245
                                                                                [14] B. B. Eman Shebl, “Respiratory failure,” NCBI, 2021.
aspects of these methods for measuring HR and SpO2 . Several                    [15] B. Govindaswami, P. Jegatheesan, and D. Song, “Oxygen Saturation
important findings and research challenges were been identi-                         Screening for Critical Congenital Heart Disease,” NeoReviews,
fied. rPPG has enormous potential for various applications in                        vol. 13, no. 12, pp. e724–e731, 12 2012. [Online]. Available:
                                                                                     https://doi.org/10.1542/neo.13-12-e724
both clinical and non-clinical settings. However, addressing                    [16] E. Suprayitno, M. Marlianto, and M. Mauliana, “Measurement device
the identified research challenges is crucial for advancing this                     for detecting oxygen saturation in blood, heart rate, and temperature
field and ensuring the accuracy and reliability of these systems                     of human body,” in Journal of Physics: Conference Series, vol. 1402,
                                                                                     no. 3. IOP Publishing, 2019, p. 033110.
in real-world scenarios. This review serves as a valuable                       [17] F. Chiappini and L. Fuso, “Usefulness of pulse oximetry in respiratory
resource for researchers seeking to explore and contribute to                        diseases,” Recenti Progressi in Medicina, vol. 88, no. 12, pp. 574–578,
this evolving field.                                                                 1997.
                                                                                [18] A. Kamal, J. Harness, G. Irving, and A. Mearns, “Skin photo-
                                                                                     plethysmography—a review,” Computer methods and programs in
                                                                                     biomedicine, vol. 28, no. 4, pp. 257–269, 1989.
                     IX. ACKNOWLEDGMENTS                                        [19] J. Allen, “Photoplethysmography and its application in clinical phys-
                                                                                     iological measurement,” Physiological measurement, vol. 28, no. 3,
                                                                                     p. R1, 2007.
In order to meet institutional and research funder open access                  [20] A. B. Hertzman, “Observations on the finger volume pulse recorded
requirements, any accepted manuscript arising shall be open                          photoelectrically,” Am. J. Physiol., vol. 119, pp. 334–335, 1937.
access under a Creative Commons Attribution (CC BY) reuse                       [21] J. Allen, “Photoplethysmography and its application in clinical phys-
                                                                                     iological measurement,” Physiological measurement, vol. 28, no. 3,
licence with zero embargo.                                                           p. R1, 2007.
                                                                                [22] H. Lee, H. Ko, and J. Lee, “Reflectance pulse oximetry: Practical issues
                                                                                     and limitations,” Ict Express, vol. 2, no. 4, pp. 195–198, 2016.
                             R EFERENCES                                        [23] J. G. Webster, Design of pulse oximeters. CRC Press, 1997.
                                                                                [24] A. Jubran, “Pulse oximetry,” Critical care, vol. 3, pp. 1–7, 1999.
  [1] C. Brüser, C. H. Antink, T. Wartzek, M. Walter, and S. Leonhardt,        [25] S. Prahl, “Tabulated molar extinction coefficient for hemoglobin.”
      “Ambient and unobtrusive cardiorespiratory monitoring techniques,”             [Online]. Available: https://omlc.org/spectra/hemoglobin/summary.html
      IEEE Reviews in Biomedical Engineering, vol. 8, pp. 30–43, 2015.          [26] P. Ross, F. Hammes, M. Dignum, A. Magic-Knezev, B. Hambsch, and
                                                                                     L. Rietveld, “A comparative study of three different assimilable organic
  [2] T. Chakrabarti, S. Saha, S. Roy, and I. Chel, “Phonocardiogram
                                                                                     carbon (aoc) methods: results of a round-robin test,” Water Science and
      signal analysis - practices, trends and challenges: A critical review,”
                                                                                     Technology: Water Supply, vol. 13, no. 4, pp. 1024–1033, 2013.
      in 2015 International Conference and Workshop on Computing and
                                                                                [27] D. Castaneda, A. Esparza, M. Ghamari, C. Soltanpur, and H. Naz-
      Communication (IEMCON), 2015, pp. 1–4.
                                                                                     eran, “A review on wearable photoplethysmography sensors and their
  [3] A. A. Venessa L. Pinto, Prasanna Tadi, “Increased intracranial pres-
                                                                                     potential future applications in health care,” International journal of
      sure,” NCBI, 2021.
                                                                                     biosensors & bioelectronics, vol. 4, no. 4, p. 195, 2018.
  [4] R. A. Sharven Taghavi, “Hypovolemic shock,” NCBI, 2022.                   [28] P. V. Rouast, M. T. Adam, R. Chiong, D. Cornforth, and E. Lux,
  [5] D. H. Spodick, P. Raju, R. L. Bishop, and R. D. Rifkin, “Operational           “Remote heart rate measurement using low-cost rgb face video: a
      definition of normal sinus heart rate,” The American Journal of                technical literature review,” Frontiers of Computer Science, vol. 12,
      Cardiology, vol. 69, no. 14, pp. 1245–1246, 1992. [Online]. Available:         no. 5, pp. 858–872, 2018.
      https://www.sciencedirect.com/science/article/pii/000291499290947W        [29] E. Nemati, M. J. Deen, and T. Mondal, “A wireless wearable ecg sensor
  [6] A. S. Popel, “Theory of oxygen transport to tissue,” Critical reviews          for long-term applications,” IEEE Communications Magazine, vol. 50,
      in biomedical engineering, vol. 17, no. 3, p. 257, 1989.                       no. 1, pp. 36–43, 2012.
  [7] B. B. Hafen and S. Sharma, Oxygen Saturation. StatPearls                  [30] N. K. Rauniyar, S. Pujari, and P. Shrestha, “Study of oxygen saturation
      Publishing, Treasure Island (FL), 2022. [Online]. Available: http:             by pulse oximetry and arterial blood gas in icu patients: A descriptive
      //europepmc.org/books/NBK525974                                                cross-sectional study,” JNMA: Journal of the Nepal Medical Associa-
  [8] S. R. Majumdar, D. T. Eurich, J.-M. Gamble, A. Senthilselvan, and              tion, vol. 58, no. 230, p. 789, 2020.
      T. J. Marrie, “Oxygen Saturations Less than 92% Are Associated            [31] Y. Mendelson, “Pulse oximetry: theory and applications for noninvasive
      with Major Adverse Events in Outpatients with Pneumonia:                       monitoring,” Clinical chemistry, vol. 38, no. 9, pp. 1601–1607, 1992.
      A Population-Based Cohort Study,” Clinical Infectious Diseases,           [32] N. Joglekar, J. Chandran, R. Veljanovski, A. Stojcevski, A. Zayegh, and
      vol. 52, no. 3, pp. 325–331, 02 2011. [Online]. Available:                     M. Dorairaj, “A review of blood gas sensors and a proposed portable
      https://doi.org/10.1093/cid/ciq076                                             solution,” in 2007 International Symposium on Integrated Circuits,
  [9] P. Modi, R. B. Mark Munyaneza, E. Goldberg, G. Choy, R. Shailam,               2007, pp. 244–247.
      P. Sagar, S. J. Westra, S. Nyakubyara, M. Gakwerere, V. Wolfman,          [33] G. Pang and C. Ma, “A neo-reflective wrist pulse oximeter,” IEEE
      A. Vinograd, M. Moore, and A. C. Levine, “Oxygen saturation                    access, vol. 2, pp. 1562–1567, 2014.
      can predict pediatric pneumonia in a resource-limited setting,” The       [34] Q. Cai, J. Sun, L. Xia, and X. Zhao, “Implementation of a wireless
      Journal of Emergency Medicine, vol. 45, no. 5, pp. 752–760, 2013.              pulse oximeter based on wrist band sensor,” in 2010 3rd International
      [Online]. Available: https://www.sciencedirect.com/science/article/pii/        Conference on Biomedical Engineering and Informatics, vol. 5. IEEE,
      S0736467913005969                                                              2010, pp. 1897–1900.
 [10] A. Plüddemann, M. Thompson, C. Heneghan, and C. Price, “Pulse            [35] N. Mackenzie, “Comparison of a pulse oximeter with an ear oximeter
      oximetry in primary care: primary care diagnostic technology update,”          and an in-vitro oximeter,” Journal of Clinical Monitoring, vol. 1, no. 3,
      British Journal of General Practice, vol. 61, no. 586, pp. 358–359,            pp. 156–160, 1985.
      2011.                                                                     [36] A. Azhari, S. Yoshimoto, T. Nezu, H. Iida, H. Ota, Y. Noda, T. Araki,
 [11] V. Kim, J. O. Benditt, R. A. Wise, and A. Sharafkhaneh, “Oxygen                T. Uemura, T. Sekitani, and K. Morii, “A patch-type wireless fore-
      therapy in chronic obstructive pulmonary disease,” Proceedings of the          head pulse oximeter for spo¡inf¿2¡/inf¿ measurement,” in 2017 IEEE
      American Thoracic Society, vol. 5, no. 4, pp. 513–518, 2008.                   Biomedical Circuits and Systems Conference (BioCAS), 2017, pp. 1–4.
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                                16



 [37] U. Bal, “Non-contact estimation of heart rate and oxygen saturation         [58] M. S. Arefin, A. P. Dumont, and C. A. Patil, “Monte carlo based
      using ambient light,” Biomedical optics express, vol. 6, no. 1, pp. 86–          simulations of racial bias in pulse oximetry,” in Design and Quality
      97, 2015.                                                                        for Biomedical Technologies XV, vol. 11951. SPIE, 2022, pp. 8–12.
 [38] K. D. Torp, P. Modi, and L. V. Simon, “Pulse oximetry,” in StatPearls       [59] L. J. Mengelkoch, D. Martin, and J. Lawler, “A review of the principles
      [Internet]. StatPearls Publishing, 2021.                                         of pulse oximetry and accuracy of pulse oximeter estimates during
 [39] K. C. Badgujar, A. B. Badgujar, D. V. Dhangar, and V. C. Badgujar,               exercise,” Physical therapy, vol. 74, no. 1, pp. 40–49, 1994.
      “Importance and use of pulse oximeter in covid-19 pandemic: general         [60] C. Cahan, M. J. Decker, P. L. Hoekje, and K. P. Strohl, “Agreement
      factors affecting the sensitivity of pulse oximeter,” Indian Chemical            between noninvasive oximetric values for oxygen saturation,” Chest,
      Engineer, vol. 62, no. 4, pp. 374–384, 2020.                                     vol. 97, no. 4, pp. 814–819, 1990.
 [40] A. Jubran, “Pulse oximetry,” pp. 29–32, 2006. [Online]. Available:          [61] P. E. Bickler, J. R. Feiner, and J. W. Severinghaus, “Effects of skin
      https://doi.org/10.1007/3-540-37363-2 8                                          pigmentation on pulse oximeter accuracy at low saturation,” The
 [41] L. Martins, O. Gaidos, and I. dos Santos, “Pulse oximeter for cyclists in        Journal of the American Society of Anesthesiologists, vol. 102, no. 4,
      smartphone,” in 10th International Symposium on Medical Information              pp. 715–719, 2005.
      Processing and Analysis, vol. 9287. International Society for Optics        [62] M. M. Chan, M. M. Chan, and E. D. Chan, “What is the effect of
      and Photonics, 2015, p. 92870X.                                                  fingernail polish on pulse oximetry?” Chest, vol. 123, no. 6, pp. 2163–
 [42] M. W. Wukitsch, M. T. Petterson, D. R. Tobler, and J. A. Pologe,                 2164, 2003.
      “Pulse oximetry: analysis of theory, technology, and practice,” Journal     [63] A. Raipure, V. Ankalwar, N. G. Tirpude, and K. Gaikawad, “Effect of
      of clinical monitoring, vol. 4, no. 4, pp. 290–301, 1988.                        nail paint on pulse oximetry values & clinical importance,” 2019.
 [43] J. Lopera, J. Diaz, M. Prieto, and F. Nuno, “Pulse oximeter for             [64] T. M. Brand, M. E. Brand, and G. D. Jay, “Enamel nail polish does not
      homecare,” in Proceedings of the Second Joint 24th Annual Conference             interfere with pulse oximetry among normoxic volunteers,” Journal of
      and the Annual Fall Meeting of the Biomedical Engineering Society]               clinical monitoring and computing, vol. 17, no. 2, pp. 93–96, 2002.
      [Engineering in Medicine and Biology, vol. 2, 2002, pp. 1738–1739           [65] O. Jakpor, “Do artificial nails and nail polish interfere with the
      vol.2.                                                                           accurate measurement of oxygen saturation by pulse oximetry?” Young
 [44] A. M. Luks and E. R. Swenson, “Pulse oximetry for monitoring patients            Scientists Journal, vol. 4, no. 9, p. 33, 2011.
      with covid-19 at home. potential pitfalls and practical guidance,”          [66] P. Pirzada, D. Morrison, G. Doherty, D. Dhasmana, and D. Harris-
      Annals of the American Thoracic Society, vol. 17, no. 9, pp. 1040–               Birtill, “Automated remote pulse oximetry system (arpos),” Sensors,
      1046, 2020.                                                                      vol. 22, no. 13, 2022. [Online]. Available: https://www.mdpi.com/
 [45] Z. Yuan, Z. Fang, X. Chen, Z. Xu, D. Chen, Z. Zhao, and S. Xia, “A               1424-8220/22/13/4974
      novel reflection pulse oximeter for home health care applications,” in      [67] I. Pavlidis, “Continuous physiological monitoring,” in Proceedings of
      2014 Fifth International Conference on Intelligent Systems Design and            the 25th annual international conference of the IEEE engineering in
      Engineering Applications, 2014, pp. 64–68.                                       medicine and biology society (IEEE Cat. No. 03CH37439), vol. 2.
                                                                                       IEEE, 2003, pp. 1084–1087.
 [46] A. H. Işik and I. Güler, “Pulse oximeter based mobile biotelemetry
                                                                                  [68] M. Garbey, N. Sun, A. Merla, and I. Pavlidis, “Contact-free measure-
      application,” Stud Health Technol Inform, vol. 181, pp. 197–201, 2012.
                                                                                       ment of cardiac pulse based on the analysis of thermal imagery,” IEEE
 [47] M. Pflugradt, I. Fritzsch, S. Mann, T. Tigges, and R. Orglmeister,
                                                                                       transactions on Biomedical Engineering, vol. 54, no. 8, pp. 1418–1426,
      “A novel pulseoximeter for bluetooth synchronized measurements in
                                                                                       2007.
      a body sensor network,” in 2014 6th European Embedded Design in
                                                                                  [69] R. G. Gatto, Estimation of instantaneous heart rate using video infrared
      Education and Research Conference (EDERC). IEEE, 2014, pp. 21–
                                                                                       thermography and arma models. University of Illinois at Chicago,
      25.
                                                                                       2009.
 [48] M. J. Moron, E. Casilari, R. Luque, and J. A. Gázquez, “A wire-
                                                                                  [70] D.-Y. Chen, H.-S. Zou, and A.-T. Hsieh, “Thermal image based remote
      less monitoring system for pulse-oximetry sensors,” in 2005 Systems
                                                                                       heart rate measurement on dynamic subjects using deep learning,”
      Communications (ICW’05, ICHSN’05, ICMCS’05, SENET’05). IEEE,
                                                                                       in 2020 IEEE International Conference on Consumer Electronics -
      2005, pp. 79–84.
                                                                                       Taiwan (ICCE-Taiwan). IEEE, Sep. 2020.
 [49] Y. Dai and J. Luo, “Design of noninvasive pulse oximeter based              [71] C. Takano and Y. Ohta, “Heart rate measurement based on a time-lapse
      on bluetooth 4.0 ble,” in 2014 Seventh International Symposium on                image,” Medical engineering & physics, vol. 29, no. 8, pp. 853–857,
      Computational Intelligence and Design, vol. 1. IEEE, 2014, pp. 100–              2007.
      103.                                                                        [72] G. De Haan and V. Jeanne, “Robust pulse rate from chrominancebased
 [50] G. Mardirossian and R. E. Schneider, “Limitations of pulse oximetry.”            rppg,” IEEE Transactions on Biomedical Engineering, vol. 60, no. 10,
      Anesthesia progress, vol. 39, no. 6, p. 194, 1992.                               pp. 2878–2886, 2013.
 [51] F.-T.-Z. Khanam, A. Al-Naji, J. Chahl et al., “Remote monitoring of         [73] M.-Z. Poh, D. J. McDuff, and R. W. Picard, “Non-contact, automated
      vital signs in diverse non-clinical and clinical scenarios using computer        cardiac pulse measurements using video imaging and blind source
      vision systems: A review,” Applied Sciences, vol. 9, no. 20, p. 4474,            separation.” Optics express, vol. 18, no. 10, pp. 10 762–10 774, 2010.
      2019.                                                                       [74] ——, “Advancements in noncontact, multiparameter physiological
 [52] K. M. van der Kooij and M. Naber, “An open-source remote heart rate              measurements using a webcam,” IEEE transactions on biomedical
      imaging method with practical apparatus and algorithms,” Behavior                engineering, vol. 58, no. 1, pp. 7–11, 2010.
      research methods, vol. 51, no. 5, pp. 2106–2119, 2019.                      [75] M. Oviyaa, P. Renvitha, and R. Swathika, “Real time tracking of
 [53] L. A. Aarts, V. Jeanne, J. P. Cleary, C. Lieber, J. S. Nelson,                   heart rate from facial video using webcam,” in 2020 Second Inter-
      S. Bambang Oetomo, and W. Verkruysse, “Non-contact heart                         national Conference on Inventive Research in Computing Applications
      rate monitoring utilizing camera photoplethysmography in the                     (ICIRCA). IEEE, Jul. 2020.
      neonatal intensive care unit — a pilot study,” Early Human                  [76] M. Kopeliovich, M. Petrushan, and D. Shaposhnikov, “Approximation-
      Development, vol. 89, no. 12, pp. 943–948, 2013. [Online]. Available:            based transformation of color signal for heart rate estimation with a
      https://www.sciencedirect.com/science/article/pii/S0378378213002375              webcam,” Pattern Recognition and Image Analysis, vol. 28, pp. 646–
 [54] S. Phansalkar, J. Edworthy, E. Hellier, D. L. Seger, A. Schedlbauer,             651, 2018.
      A. J. Avery, and D. W. Bates, “A review of human factors principles for     [77] Y. Muratov, M. Nikiforov, O. Melnik, and A. Loskutov, “Heart rate
      the design and implementation of medication safety alerts in clinical            measurements with a web camera based on the facial image moving
      information systems,” Journal of the American Medical Informatics                in the frame,” in 2021 10th Mediterranean Conference on Embedded
      Association, vol. 17, no. 5, pp. 493–501, 2010.                                  Computing (MECO). IEEE, Jun. 2021.
 [55] J. D’Orazio, S. Jarrett, A. Amaro-Ortiz, and T. Scott, “Uv radiation and    [78] H. Lee, H. Ko, H. Chung, Y. Nam, S. Hong, and J. Lee, “Real-time
      the skin,” International journal of molecular sciences, vol. 14, no. 6,          realizable mobile imaging photoplethysmography,” Sci. Rep., vol. 12,
      pp. 12 222–12 248, 2013.                                                         no. 1, p. 7141, May 2022.
 [56] D.-Y. Kim, K. Lee, and C.-B. Sohn, “Assessment of ROI selection for         [79] D. Wang, X. Yang, X. Liu, J. Jing, and S. Fang, “Detail-preserving
      facial video-based rPPG,” Sensors (Basel), vol. 21, no. 23, p. 7923,             pulse wave extraction from facial videos using consumer-level camera,”
      Nov. 2021.                                                                       Biomed. Opt. Express, vol. 11, no. 4, pp. 1876–1891, Apr. 2020.
 [57] K. E. Philip, R. Tidswell, and C. McFadyen, “Racial bias in pulse           [80] M. Das, T. Choudhary, M. K. Bhuyan, and L. N. Sharma, “Non-
      oximetry: more statistical detail may help tackle the problem,” bmj,             contact heart rate measurement from facial video data using a 2D-VMD
      vol. 372, 2021.                                                                  scheme,” IEEE Sens. J., vol. 22, no. 11, pp. 11 153–11 161, Jun. 2022.
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                                 17



 [81] R. Qian, T. Jin, H. Li, and Y. Dai, “WT-based data-length-variation        [104] M. Waqar, “Contactfree heart rate measurement from human face
      technique for fast heart rate detection,” in 2018 Progress in Electro-           videos and its biometric recognition application,” Ph.D. dissertation,
      magnetics Research Symposium (PIERS-Toyama). IEEE, Aug. 2018.                    Aberystwyth University, 2019.
 [82] A. Al-Naji and J. Chahl, “Detection of cardiopulmonary activity            [105] L. Feng, L.-M. Po, X. Xu, Y. Li, and R. Ma, “Motion-resistant remote
      and related abnormal events using microsoft kinect sensor,” Sensors,             imaging photoplethysmography based on the optical properties of skin,”
      vol. 18, no. 3, p. 920, 2018.                                                    IEEE Transactions on Circuits and Systems for Video Technology,
 [83] L. Zhou, M. Yin, X. Xu, X. Yuan, and X. Liu, “Non-contact detection              vol. 25, no. 5, pp. 879–891, 2014.
      of human heart rate with kinect,” Cluster Computing, vol. 22, pp. 8199–    [106] L. Feng, L.-M. Po, X. Xu, and Y. Li, “Motion artifacts suppression
      8206, 2019.                                                                      for remote imaging photoplethysmography,” in 2014 19th International
 [84] A. Shokouhmand, S. Eckstrom, B. Gholami, and N. Tavassolian,                     Conference on Digital Signal Processing. IEEE, 2014, pp. 18–23.
      “Camera-augmented non-contact vital sign monitoring in real time,”         [107] B. Lucas and T. Kanade, “An iterative image registration technique
      IEEE Sens. J., vol. 22, no. 12, pp. 11 965–11 978, Jun. 2022.                    with an application to stereo vision (ijcai),” vol. 81, 04 1981.
 [85] A. Al-Naji, A. G. Perera, and J. Chahl, “Remote monitoring of              [108] D. Comaniciu, V. Ramesh, and P. Meer, “Kernel-based object tracking,”
      cardiorespiratory signals from a hovering unmanned aerial vehicle,”              IEEE Transactions on pattern analysis and machine intelligence,
      Biomedical engineering online, vol. 16, no. 1, pp. 1–20, 2017.                   vol. 25, no. 5, pp. 564–577, 2003.
 [86] J. Mathew, X. Tian, M. Wu, and C.-W. Wong, “Remote blood oxy-              [109] S. Kwon, J. Kim, D. Lee, and K. Park, “ROI analysis for remote
      gen estimation from videos using neural networks,” arXiv preprint                photoplethysmography on facial video,” Annu. Int. Conf. IEEE Eng.
      arXiv:2107.05087, 2021.                                                          Med. Biol. Soc., vol. 2015, pp. 4938–4941, Aug. 2015.
 [87] N. Molinaro, E. Schena, S. Silvestri, and C. Massaroni, “Multi-            [110] A. R. Arppana, N. K. Reshmma, G. Raghu, N. Mathew, H. R. Nair, and
      ROI spectral approach for the continuous remote cardio-respiratory               R. P. Aneesh, “Real time heart beat monitoring using computer vision,”
      monitoring from mobile device built-in cameras,” Sensors (Basel),                in 2021 Seventh International conference on Bio Signals, Images, and
      vol. 22, no. 7, p. 2539, Mar. 2022.                                              Instrumentation (ICBSII). IEEE, Mar. 2021.
 [88] N. Q. Al-Naggar, H. M. Al-Hammadi, A. M. Al-Fusail, and Z. A. Al-          [111] C. Wang, Y. Jiang, Z. Cai, and L. Lin, “Non-contact measurement of
      Shaebi, “Design of a remote real-time monitoring system for multiple             heart rate based on facial video,” in 2019 Photonics & Electromagnetics
      physiological parameters based on smartphone,” J. Healthc. Eng., vol.            Research Symposium - Fall (PIERS - Fall). IEEE, Dec. 2019.
      2019, p. 5674673, Nov. 2019.                                               [112] A. Ni, A. Azarang, and N. Kehtarnavaz, “A review of deep learning-
 [89] T. Burton, G. Saiko, M. Cao, and A. Douplik, “Remote photoplethys-               based contactless heart rate measurement methods,” Sensors, vol. 21,
      mography with consumer smartphone reveals temporal differences                   p. 3719, 05 2021.
      between glabrous and nonglabrous skin: Pilot in vivo study,” J.            [113] M. A. Hassan, A. S. Malik, D. Fofi, N. Saad, B. Karasfi, Y. S. Ali, and
      Biophotonics, vol. 16, no. 1, p. e202200187, Jan. 2023.                          F. Meriaudeau, “Heart rate estimation using facial video: A review,”
 [90] S. Sanyal and K. K. Nundy, “Algorithms for monitoring heart rate and             Biomedical Signal Processing and Control, vol. 38, pp. 346–360, 2017.
      respiratory rate from the video of a user’s face,” IEEE J. Transl. Eng.    [114] W. Wang, A. C. den Brinker, and G. de Haan, “Full video pulse
      Health Med., vol. 6, p. 2700111, Apr. 2018.                                      extraction,” Biomed. Opt. Express, vol. 9, no. 8, pp. 3898–3914, Aug.
 [91] T. Coppetti, A. Brauchlin, S. Müggler, A. Attinger-Toller, C. Templin,          2018.
      F. Schönrath, J. Hellermann, T. F. Lüscher, P. Biaggi, and C. A. Wyss,   [115] J. Cheng, P. Wang, R. Song, Y. Liu, C. Li, Y. Liu, and X. Chen,
      “Accuracy of smartphone apps for heart rate measurement,” Eur. J.                “Remote heart rate measurement from near-infrared videos based on
      Prev. Cardiol., vol. 24, no. 12, pp. 1287–1293, Aug. 2017.                       joint blind source separation with delay-coordinate transformation,”
 [92] Y. Nam, Y. Kong, B. Reyes, N. Reljin, and K. H. Chon, “Monitoring of             IEEE Trans. Instrum. Meas., vol. 70, pp. 1–13, 2021.
      heart and breathing rates using dual cameras on a smartphone,” PLoS        [116] H. Ernst, H. Malberg, and M. Schmidt, “More reliable remote heart
      One, vol. 11, no. 3, p. e0151013, Mar. 2016.                                     rate measurement by signal quality indexes,” in 2020 Computing in
 [93] S.-Y. Lin and M.-R. Tsai, “Non-contact heart rate monitoring with                Cardiology Conference (CinC). Computing in Cardiology, Dec. 2020.
      mobile phone camera,” in 2019 IEEE International Conference on             [117] H. Gao, X. Wu, J. Geng, and Y. Lv, “Remote heart rate estimation
      Consumer Electronics - Taiwan (ICCE-TW). IEEE, May 2019.                         by signal quality attention network,” in 2022 IEEE/CVF Conference
 [94] M. Ben Ayed, S. A. Alshaya, and A. Alshammari, “Enhanced heart rate              on Computer Vision and Pattern Recognition Workshops (CVPRW).
      estimation based on face features,” in 2021 18th International Multi-            IEEE, Jun. 2022.
      Conference on Systems, Signals & Devices (SSD). IEEE, Mar. 2021.           [118] H. Liu, Y. Wang, and L. Wang, “A review of non-contact, low-
 [95] W. Verkruysse, L. O. Svaasand, and J. S. Nelson, “Remote plethysmo-              cost physiological information measurement based on photoplethys-
      graphic imaging using ambient light.” Optics express, vol. 16, no. 26,           mographic imaging,” in 2012 Annual International Conference of the
      pp. 21 434–21 445, 2008.                                                         IEEE Engineering in Medicine and Biology Society. IEEE, Aug. 2012.
 [96] G. Balakrishnan, F. Durand, and J. Guttag, “Detecting pulse from head      [119] G. Cennini, J. Arguel, K. Akşit, and A. van Leest, “Heart rate
      motions in video,” in Proceedings of the IEEE conference on computer             monitoring via remote photoplethysmography with motion artifacts
      vision and pattern recognition, 2013, pp. 3430–3437.                             reduction,” Opt. Express, vol. 18, no. 5, pp. 4867–4875, Mar. 2010.
 [97] M. Lewandowska, J. Ruminski, T. Kocejko, and J. Nowak, “Measuring          [120] W. Wang, A. C. den Brinker, S. Stuijk, and G. de Haan, “Amplitude-
      pulse rate with a webcam — a non-contact method for evaluating                   selective filtering for remote-PPG,” Biomed. Opt. Express, vol. 8, no. 3,
      cardiac activity,” in 2011 Federated Conference on Computer Science              pp. 1965–1980, Mar. 2017.
      and Information Systems (FedCSIS), 2011, pp. 405–410.                      [121] C. Pham, K. Poorzargar, M. Nagappa, A. Saripella, M. Parotto,
 [98] M. Jones, “Rapid object detection using a boosted cascade of simple,”            M. Englesakis, K. Lee, and F. Chung, “Effectiveness of consumer-
      in Proceedings IEEE Computer Society Conference on Computer Vision               grade contactless vital signs monitors: a systematic review and meta-
      and Pattern Recognition. Kauai, USA: IEEE, 2001.                                 analysis,” J. Clin. Monit. Comput., vol. 36, no. 1, pp. 41–54, Feb. 2022.
 [99] N. A. Akbar, A. Muneer, S. M. Taib, and S. Mohamed Fati, “Measuring        [122] O. Havakuk, B. Sadeh, I. Merdler, Z. Zalevsky, J. Garcia-Monreal,
      accuracy towards facial video heart-rate estimation using haar-cascade           S. Polani, and Y. Arbel, “Validation of a novel contact-free heart and
      and CNN method,” in 2022 International Conference on Decision Aid                respiratory rate monitor,” vol. 45, no. 5, pp. 344–350, Jul. 2021.
      Sciences and Applications (DASA). IEEE, Mar. 2022.                         [123] V. Saran, R. Kumar, G. Kumar, K. Chokalingam, M. Rawooth, and
[100] K.-Z. Lee, P.-C. Hung, and L.-W. Tsai, “Contact-free heart rate                  G. Parchani, “Validation of dozee, a ballistocardiography-based de-
      measurement using a camera,” in 2012 Ninth Conference on Computer                vice, for contactless and continuous heart rate and respiratory rate
      and Robot Vision. IEEE, 2012, pp. 147–152.                                       measurement,” in 2022 44th Annual International Conference of the
[101] Y. Fujita, M. Hiromoto, and T. Sato, “Fast and robust heart rate                 IEEE Engineering in Medicine & Biology Society (EMBC). IEEE,
      estimation from videos through dynamic region selection,” in 2018 40th           Jul. 2022.
      Annual International Conference of the IEEE Engineering in Medicine        [124] H. Lee, A. Cho, and M. Whang, “Fusion method to estimate heart
      and Biology Society (EMBC). IEEE, Jul. 2018.                                     rate from facial videos based on RPPG and RBCG,” Sensors (Basel),
[102] K. Zheng, K. Ci, H. Li, L. Shao, G. Sun, J. Liu, and J. Cui, “Heart              vol. 21, no. 20, p. 6764, Oct. 2021.
      rate prediction from facial video with masks using eye location and        [125] P. Li, Y. Benezeth, R. Macwan, K. Nakamura, R. Gomez, C. Li, and
      corrected by convolutional neural networks,” Biomed. Signal Process.             F. Yang, “Video-based pulse rate variability measurement using peri-
      Control, vol. 75, no. 103609, p. 103609, May 2022.                               odic variance maximization and adaptive Two-Window peak detection,”
[103] T. F. Cootes, G. J. Edwards, and C. J. Taylor, “Active appearance                Sensors (Basel), vol. 20, no. 10, p. 2752, May 2020.
      models,” in European conference on computer vision. Springer, 1998,        [126] K. S. Alam, L. He, J. Ma, D. Das, M. Yap, B. Kerjner, S. Rezwan,
      pp. 484–498.                                                                     A. Iqbal, and S. I. Ahamed, “Remote heart rate and heart rate variability
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                                    18



      detection and monitoring from face video with minimum resources,”          [148] L. Scalise, N. Bernacchia, I. Ercoli, and P. Marchionni, “Heart rate
      in 2020 IEEE 44th Annual Computers, Software, and Applications                   measurement in neonatal patients using a webcamera,” in 2012 IEEE
      Conference (COMPSAC). IEEE, Jul. 2020.                                           International Symposium on Medical Measurements and Applications
[127] H. Demirezen and C. Eroglu Erdem, “Heart rate estimation from facial             Proceedings. IEEE, 2012, pp. 1–4.
      videos using nonlinear mode decomposition and improved consistency         [149] T. Pursche, J. Krajewski, and R. Moeller, “Video-based heart rate mea-
      check,” Signal, Image and Video Processing, vol. 15, no. 7, pp. 1415–            surement from human faces,” in 2012 IEEE international conference
      1423, 2021.                                                                      on consumer electronics (ICCE). IEEE, 2012, pp. 544–545.
[128] G. Casalino, G. Castellano, and G. Zaza, “Evaluating the robustness of     [150] L. Wei, Y. Tian, Y. Wang, T. Ebrahimi, and T. Huang, “Automatic
      a contact-less mhealth solution for personal and remote monitoring               webcam-based human heart rate measurements using laplacian eigen-
      of blood oxygen saturation,” Journal of Ambient Intelligence and                 map,” in Asian Conference on Computer Vision. Springer, 2012, pp.
      Humanized Computing, pp. 1–10, 2022.                                             281–292.
[129] M. Van Gastel, S. Stuijk, and G. De Haan, “New principle for               [151] Y.-P. Yu, B.-H. Kwan, C.-L. Lim, S.-L. Wong, and P. Raveendran,
      measuring arterial blood oxygenation, enabling motion-robust remote              “Video-based heart rate measurement using short-time fourier trans-
      monitoring,” Scientific reports, vol. 6, no. 1, pp. 1–16, 2016.                  form,” in 2013 International Symposium on Intelligent Signal Process-
[130] H. Monkaresi, R. A. Calvo, and H. Yan, “A machine learning approach              ing and Communication Systems. IEEE, 2013, pp. 704–707.
      to improve contactless heart rate monitoring using a webcam,” IEEE         [152] P. Viola and M. J. Jones, “Robust real-time face detection,” Interna-
      journal of biomedical and health informatics, vol. 18, no. 4, pp. 1153–          tional journal of computer vision, vol. 57, no. 2, pp. 137–154, 2004.
      1160, 2013.                                                                [153] W. J. Jiang, S. C. Gao, P. Wittek, and L. Zhao, “Real-time quantifying
[131] B. D. Holton, K. Mannapperuma, P. J. Lesniewski, and J. C. Thomas,               heart beat rate from facial video recording on a smart phone using
      “Signal recovery in imaging photoplethysmography,” Physiological                 kalman filters,” in 2014 IEEE 16th International Conference on e-
      measurement, vol. 34, no. 11, p. 1499, 2013.                                     Health Networking, Applications and Services (Healthcom). IEEE,
[132] Y. Hsu, Y.-L. Lin, and W. Hsu, “Learning-based heart rate detection              2014, pp. 393–396.
      from remote photoplethysmography features,” in 2014 IEEE Inter-            [154] S. Baker and I. Matthews, “Lucas-kanade 20 years on: A unifying
      national Conference on Acoustics, Speech and Signal Processing                   framework,” International journal of computer vision, vol. 56, no. 3,
      (ICASSP). IEEE, 2014, pp. 4433–4437.                                             pp. 221–255, 2004.
[133] X. Li, J. Chen, G. Zhao, and M. Pietikainen, “Remote heart rate mea-       [155] J. M. Saragih, S. Lucey, and J. F. Cohn, “Face alignment through
      surement from face videos under realistic situations,” in Proceedings            subspace constrained mean-shifts,” in 2009 IEEE 12th International
      of the IEEE conference on computer vision and pattern recognition,               Conference on Computer Vision. Ieee, 2009, pp. 1034–1041.
      2014, pp. 4264–4271.                                                       [156] J. Ryu, S. Hong, S. Liang, S. Pak, Q. Chen, and S. Yan, “A new
[134] Y. Yan, X. Ma, L. Yao, and J. Ouyang, “Noncontact measurement of                 framework for robust heart rate measurement based on the head motion
      heart rate using facial video illuminated under natural light and signal         state estimation,” IEEE Journal of Biomedical and Health Informatics,
      weighted analysis,” Bio-medical materials and engineering, vol. 26,              vol. 25, no. 9, pp. 3428–3437, 2021.
      no. s1, pp. S903–S909, 2015.                                               [157] G. Casalino, G. Castellano, and G. Zaza, “A mhealth solution for
[135] D. Lee, J. Kim, S. Kwon, and K. Park, “Heart rate estimation from                contact-less self-monitoring of blood oxygen saturation,” in 2020 IEEE
      facial photoplethysmography during dynamic illuminance changes,” in              Symposium on Computers and Communications (ISCC), 2020, pp. 1–7.
      2015 37th Annual International Conference of the IEEE Engineering in       [158] K. Zhang, Z. Zhang, Z. Li, and Y. Qiao, “Joint face detection and
      Medicine and Biology Society (EMBC). IEEE, 2015, pp. 2758–2761.                  alignment using multitask cascaded convolutional networks,” IEEE
                                                                                       signal processing letters, vol. 23, no. 10, pp. 1499–1503, 2016.
[136] D. N. Tran, H. Lee, and C. Kim, “A robust real time system for
                                                                                 [159] A. Zadeh, Y. Chong Lim, T. Baltrusaitis, and L.-P. Morency, “Con-
      remote heart rate measurement via camera,” in 2015 IEEE International
                                                                                       volutional experts constrained local model for 3d facial landmark
      Conference on Multimedia and Expo (ICME). IEEE, 2015, pp. 1–6.
                                                                                       detection,” in Proceedings of the IEEE International Conference on
[137] M. Kumar, A. Veeraraghavan, and A. Sabharwal, “Distanceppg: Robust
                                                                                       Computer Vision Workshops, 2017, pp. 2519–2528.
      non-contact vital signs monitoring using a camera,” Biomedical optics
                                                                                 [160] G. E. Box, G. M. Jenkins, G. C. Reinsel, and G. M. Ljung, Time series
      express, vol. 6, no. 5, pp. 1565–1588, 2015.
                                                                                       analysis: forecasting and control. John Wiley & Sons, 2015.
[138] A. Lam and Y. Kuno, “Robust heart rate measurement from video              [161] A. K. Abbas, K. Heimann, K. Jergus, T. Orlikowsky, and S. Leonhardt,
      using select random patches,” in Proceedings of the IEEE International           “Neonatal non-contact respiratory monitoring based on real-time in-
      Conference on Computer Vision, 2015, pp. 3640–3648.                              frared thermography,” Biomedical engineering online, vol. 10, no. 1,
[139] M. A. Haque, R. Irani, K. Nasrollahi, and T. B. Moeslund, “Heartbeat             pp. 1–17, 2011.
      rate measurement from facial video,” IEEE Intelligent Systems, vol. 31,    [162] S. Guler, O. Ozturk, A. Golparvar, H. Dogan, and M. K. Yapici,
      no. 3, pp. 40–48, 2016.                                                          “Effects of illuminance intensity on the green channel of remote
[140] F. Bousefsaf, C. Maaoui, and A. Pruski, “Automatic selection of                  photoplethysmography (rPPG) signals,” Phys. Eng. Sci. Med., vol. 45,
      webcam photoplethysmographic pixels based on lightness criteria,”                no. 4, pp. 1317–1323, Dec. 2022.
      Journal of Medical and Biological Engineering, vol. 37, no. 3, pp.         [163] K. K. Bhoyar and O. Kakde, “Skin color detection model using neural
      374–385, 2017.                                                                   networks and its performance evaluation,” in Journal of computer
[141] H. Qi, Z. Guo, X. Chen, Z. Shen, and Z. J. Wang, “Video-based human              science. Citeseer, 2010.
      heart rate measurement using joint blind source separation,” Biomedical    [164] P.-C. Hung, K.-Z. Lee, and L.-W. Tsai, “Contact-free heart rate mea-
      Signal Processing and Control, vol. 31, pp. 309–320, 2017.                       surement using multiple video data,” in AIP Conference Proceedings,
[142] L. Qi, H. Yu, L. Xu, R. S. Mpanda, and S. E. Greenwald, “Robust heart-           vol. 1559, no. 1. American Institute of Physics, 2013, pp. 57–66.
      rate estimation from facial videos using project ica,” Physiological       [165] W. Wang and A. C. den Brinker, “Modified RGB cameras for infrared
      Measurement, vol. 40, no. 8, p. 085007, 2019.                                    remote-PPG,” IEEE Trans. Biomed. Eng., vol. 67, no. 10, pp. 2893–
[143] H. Wang, Y. Zhou, and A. El Saddik, “Vitasi: A real-time contactless             2904, Oct. 2020.
      vital signs estimation system,” Computers & Electrical Engineering,        [166] A. Panigrahi and H. Sharma, “Non-contact HR extraction from different
      vol. 95, p. 107392, 2021.                                                        color spaces using RGB camera,” in 2022 National Conference on
[144] B. Huang, C.-L. Lin, W. Chen, C.-F. Juang, and X. Wu, “A novel one-              Communications (NCC). IEEE, May 2022.
      stage framework for visual pulse rate estimation using deep neural         [167] D. McDuff, S. Gontarek, and R. Picard, “Remote measurement of cog-
      networks,” Biomedical Signal Processing and Control, vol. 66, p.                 nitive stress via heart rate variability,” in 2014 36th annual international
      102387, 2021.                                                                    conference of the IEEE engineering in medicine and biology society.
[145] X. Zheng, C. Zhang, H. Chen, Y. Zhang, and X. Yang, “Remote                      IEEE, 2014, pp. 2957–2960.
      measurement of heart rate from facial video in different scenarios,”       [168] C. Lueangwattana, T. Kondo, and H. Haneishi, “A comparative study
      Measurement, vol. 188, p. 110243, 2022.                                          of video signals for non-contact heart rate measurement,” in 2015
[146] A. K. Noulas and B. J. Kröse, “Em detection of common origin of                 12th International Conference on Electrical Engineering/Electronics,
      multi-modal cues,” in Proceedings of the 8th international conference            Computer, Telecommunications and Information Technology (ECTI-
      on Multimodal interfaces, 2006, pp. 201–208.                                     CON), 2015, pp. 1–5.
[147] S. Kwon, H. Kim, and K. S. Park, “Validation of heart rate extraction      [169] K. Mannapperuma, B. D. Holton, P. J. Lesniewski, and J. C. Thomas,
      using video imaging on a built-in camera system of a smartphone,”                “Performance limits of ica-based heart rate identification techniques in
      in 2012 annual international conference of the IEEE engineering in               imaging photoplethysmography,” Physiological measurement, vol. 36,
      medicine and biology society. IEEE, 2012, pp. 2174–2177.                         no. 1, p. 67, 2014.
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                                    19



[170] E. Christinaki, G. Giannakakis, F. Chiarugi, M. Pediaditis, G. Iatraki,        [191] R. Song, S. Zhang, C. Li, Y. Zhang, J. Cheng, and X. Chen, “Heart
      D. Manousos, K. Marias, and M. Tsiknakis, “Comparison of blind                       rate estimation from facial videos using a spatiotemporal representation
      source separation algorithms for optical heart rate monitoring,” in 2014             with convolutional neural networks,” IEEE Trans. Instrum. Meas.,
      4th International Conference on Wireless Mobile Communication and                    vol. 69, no. 10, pp. 7411–7421, Oct. 2020.
      Healthcare-Transforming Healthcare Through Innovations in Mobile               [192] M. A. Hassan, A. S. Malik, D. Fofi, B. Karasfi, and F. Meriaudeau,
      and Wireless Technologies (MOBIHEALTH). IEEE, 2014, pp. 339–                         “Towards health monitoring using remote heart rate measurement using
      342.                                                                                 digital camera: A feasibility study,” Measurement (Lond.), vol. 149, no.
[171] L. Qi, H. Yu, L. Xu, R. S. Mpanda, and S. E. Greenwald, “Robust                      106804, p. 106804, Jan. 2020.
      heart-rate estimation from facial videos using Project ICA,” Physiol.          [193] R. Stricker, S. Müller, and H.-M. Gross, “Non-contact video-based
      Meas., vol. 40, no. 8, p. 085007, Sep. 2019.                                         pulse rate measurement on a mobile service robot,” in The 23rd IEEE
[172] R. Macwan, Y. Benezeth, and A. Mansouri, “Remote photoplethys-                       International Symposium on Robot and Human Interactive Communi-
      mography with constrained ICA using periodicity and chrominance                      cation. IEEE, 2014, pp. 1056–1062.
      constraints,” Biomed. Eng. Online, vol. 17, no. 1, p. 22, Feb. 2018.           [194] S. Petridis, B. Martinez, and M. Pantic, “The mahnob laughter
[173] L. K. Mestha, S. Kyal, B. Xu, L. E. Lewis, and V. Kumar, “Towards                    database,” Image and Vision Computing, vol. 31, no. 2, pp. 186–202,
      continuous monitoring of pulse rate in neonatal intensive care unit with             2013, affect Analysis In Continuous Input. [Online]. Available:
      a webcam,” in 2014 36th Annual International Conference of the IEEE                  https://www.sciencedirect.com/science/article/pii/S0262885612001461
      Engineering in Medicine and Biology Society. IEEE, 2014, pp. 3817–             [195] J. Lichtenauer, J. Shen, M. Valstar, and M. Pantic, “Cost-effective
      3820.                                                                                solution to synchronised audio-visual data capture using multiple
[174] A. V. Moco, S. Stuijk, and G. De Haan, “Ballistocardiographic artifacts              sensors,” Image and Vision Computing, vol. 29, no. 10, pp. 666–680,
      in ppg imaging,” IEEE Transactions on Biomedical Engineering,                        2011.
      vol. 63, no. 9, pp. 1804–1811, 2015.
                                                                                     [196] G. Heusch, A. Anjos, and S. Marcel, “A reproducible study on remote
[175] J. R. Estepp, E. B. Blackford, and C. M. Meier, “Recovering pulse rate
                                                                                           heart rate measurement,” arXiv preprint arXiv:1709.00962, 2017.
      during motion artifact with a multi-imager array for non-contact imag-
      ing photoplethysmography,” in 2014 IEEE International Conference on            [197] Z. Zhang, J. M. Girard, Y. Wu, X. Zhang, P. Liu, U. Ciftci, S. Canavan,
      Systems, Man, and Cybernetics (SMC). IEEE, 2014, pp. 1462–1469.                      M. Reale, A. Horowitz, H. Yang et al., “Multimodal spontaneous
[176] S. M. Karmuse, A. L. Kakhandki, and M. Anandhalli, “A robust                         emotion corpus for human behavior analysis,” in Proceedings of the
      rppg approach for continuous heart rate measurement based on face,”                  IEEE conference on computer vision and pattern recognition, 2016,
      Journal of The Institution of Engineers (India): Series B, pp. 1–12,                 pp. 3438–3446.
      2022.                                                                          [198] Z. Yang, H. Wang, and F. Lu, “Assessment of deep learning-based heart
[177] H.-Y. Wu, M. Rubinstein, E. Shih, J. Guttag, F. Durand, and W. Free-                 rate estimation using remote photoplethysmography under different il-
      man, “Eulerian video magnification for revealing subtle changes in the               luminations,” IEEE Transactions on Human-Machine Systems, vol. 52,
      world,” ACM transactions on graphics (TOG), vol. 31, no. 4, pp. 1–8,                 no. 6, pp. 1236–1246, 2022.
      2012.                                                                          [199] Z. Hasan, S. R. Ramamurthy, and N. Roy, “Mpsc-rppg dataset,” 2021.
[178] B. Wallace, L. Y. Kassab, A. Law, R. Goubran, and F. Knoefel,                        [Online]. Available: https://dx.doi.org/10.21227/ddgz-tx88
      “Contactless remote assessment of heart rate and respiration rate using        [200] S. Bobbia, R. Macwan, Y. Benezeth, A. Mansouri, and
      video magnification,” IEEE Instrumentation & Measurement Magazine,                   J. Dubois, “Unsupervised skin tissue segmentation for remote
      vol. 25, no. 1, pp. 20–27, 2022.                                                     photoplethysmography,” Pattern Recognition Letters, vol. 124, pp.
[179] J. Zhang, K. Zhang, X. Yang, and C. Wen, “Heart rate measurement                     82–90, 2019, award Winning Papers from the 23rd International
      based on video acceleration magnification,” in 2020 Chinese Control                  Conference on Pattern Recognition (ICPR). [Online]. Available:
      And Decision Conference (CCDC). IEEE, Aug. 2020.                                     https://www.sciencedirect.com/science/article/pii/S0167865517303860
[180] C.-H. Cheng, K.-L. Wong, J.-W. Chin, T.-T. Chan, and R. H. Y. So,              [201] P. Pirzada, “Automated Remote Pulse Oximetry System (ARPOS),”
      “Deep learning methods for remote heart rate measurement: A review                   May 2022. [Online]. Available: https://doi.org/10.5281/zenodo.
      and future research agenda,” Sensors (Basel), vol. 21, no. 18, p. 6296,              6522389
      Sep. 2021.                                                                     [202] L.-M. Po, L. Feng, Y. Li, X. Xu, T. C.-H. Cheung, and K.-W.
[181] B. Li, W. Jiang, J. Peng, and X. Li, “Deep learning-based remote-                    Cheung, “Block-based adaptive roi for remote photoplethysmography,”
      photoplethysmography measurement from short-time facial video,”                      Multimedia Tools and Applications, vol. 77, no. 6, pp. 6503–6529,
      Physiol. Meas., vol. 43, no. 11, Nov. 2022.                                          2018.
[182] Y. Sun, Y.-Y. Yang, B.-J. Wu, P.-W. Huang, S.-E. Cheng, B.-F. Wu,              [203] A. Woyczyk, V. Fleischhauer, and S. Zaunseder, “Adaptive gaussian
      and C.-C. Chen, “Contactless facial video recording with deep learning               mixture model driven level set segmentation for remote pulse rate
      models for the detection of atrial fibrillation,” Sci. Rep., vol. 12, no. 1,         detection,” IEEE J. Biomed. Health Inform., vol. 25, no. 5, pp. 1361–
      p. 281, Jan. 2022.                                                                   1372, May 2021.
[183] Q. E, “Pulse signal analysis based on deep learning network,” Biomed           [204] R. Irani, K. Nasrollahi, and T. B. Moeslund, “Improved pulse detection
      Res. Int., vol. 2022, p. 6256126, Sep. 2022.                                         from head motions using dct,” in 2014 international conference on
[184] B. Lokendra and G. Puneet, “AND-rPPG: A novel denoising-rPPG                         computer vision theory and applications (VISAPP), vol. 3. IEEE,
      network for improving remote heart rate estimation,” Comput. Biol.                   2014, pp. 118–124.
      Med., vol. 141, no. 105146, p. 105146, Feb. 2022.                              [205] J.-P. Lomaliza and H. Park, “Detecting pulse from head motions
[185] L. C. Lampier, C. T. Valadão, L. A. Silva, D. Delisle-Rodrı́guez, E. M.             using smartphone camera,” in International Conference on Advanced
      d. O. Caldeira, and T. F. Bastos-Filho, “A deep learning approach to                 Engineering Theory and Applications. Springer, 2016, pp. 243–251.
      estimate pulse rate by remote photoplethysmography,” Physiol. Meas.,
                                                                                     [206] G. Balakrishnan, “Analyzing pulse from head motions in video,” Ph.D.
      vol. 43, no. 7, p. 075012, Jul. 2022.
                                                                                           dissertation, Massachusetts Institute of Technology, 2014.
[186] A. Al-Naji, K. Gibson, and J. Chahl, “Remote sensing of physiological
      signs using a machine vision system,” J. Med. Eng. Technol., vol. 41,          [207] H. Lee, A. Cho, S. Lee, and M. Whang, “Vision-based measurement
      no. 5, pp. 396–405, Jul. 2017.                                                       of heart rate from ballistocardiographic head movements using unsu-
[187] H. Wang, D. Gao, G. Chen, Y. Jing, and M. Wang, “KLT algorithm                       pervised clustering,” Sensors, vol. 19, no. 15, p. 3263, 2019.
      for non-contact heart rate detection based on image photoplethysmog-           [208] A. Al-Naji and J. Chahl, “Contactless cardiac activity detection based
      raphy,” in 2022 5th International Conference on Artificial Intelligence              on head motion magnification,” International journal of image and
      and Big Data (ICAIBD). IEEE, May 2022.                                               graphics, vol. 17, no. 01, p. 1750001, 2017.
[188] M. Soleymani, J. Lichtenauer, T. Pun, and M. Pantic, “A multimodal             [209] X. Liu, X. Yang, Z. Meng, Y. Wang, J. Zhang, and A. Wong, “Manet:
      database for affect recognition and implicit tagging,” IEEE transactions             a motion-driven attention network for detecting the pulse from a
      on affective computing, vol. 3, no. 1, pp. 42–55, 2011.                              facial video with drastic motions,” in Proceedings of the IEEE/CVF
[189] M. Finžgar and P. Podržaj, “A wavelet-based decomposition method                   International Conference on Computer Vision, 2021, pp. 2385–2390.
      for a robust extraction of pulse rate from video recordings,” PeerJ,           [210] M. van Gastel, S. Stuijk, and G. de Haan, “Motion robust remote-PPG
      vol. 6, no. e5859, p. e5859, Nov. 2018.                                              in infrared,” IEEE Trans. Biomed. Eng., vol. 62, no. 5, pp. 1425–1433,
[190] X. Niu, H. Han, S. Shan, and X. Chen, “Continuous heart rate                         May 2015.
      measurement from face: A robust rPPG approach with distribution                [211] W. Wang, S. Stuijk, and G. de Haan, “Exploiting spatial redundancy
      learning,” in 2017 IEEE International Joint Conference on Biometrics                 of image sensor for motion robust rPPG,” IEEE Trans. Biomed. Eng.,
      (IJCB). IEEE, Oct. 2017.                                                             vol. 62, no. 2, pp. 415–425, Feb. 2015.
 medRxiv preprint doi: https://doi.org/10.1101/2023.10.12.23296882; this version posted October 12, 2023. The copyright holder for this preprint
   (which was not certified by peer review) is the author/funder, who has granted medRxiv a license to display the preprint in perpetuity.
                                           It is made available under a CC-BY 4.0 International license .
IEEE REVIEWS IN BIOMEDICAL ENGINEERING, VOL. XX, NO. X, 2023                                                                                                20



[212] Y. Yang, C. Liu, H. Yu, D. Shao, F. Tsow, and N. Tao, “Motion robust      [232] X. Yang, Z. Zhang, Y. Huang, Y. Zheng, and Y. Shen, “Using a graph-
      remote photoplethysmography in CIELab color space,” J. Biomed. Opt.,            based image segmentation algorithm for remote vital sign estimation
      vol. 21, no. 11, p. 117001, Nov. 2016.                                          and monitoring,” Sci. Rep., vol. 12, no. 1, p. 15197, Sep. 2022.
[213] B.-F. Wu, B.-J. Wu, S.-E. Cheng, Y. Sun, and M.-L. Chung,                 [233] L. H. Nair and P. R. Aparna, “Non-contact heart-rate measurement us-
      “Motion-robust atrial fibrillation detection based on remote-                   ing KLT-algorithm,” in 2018 Second International Conference on Elec-
      photoplethysmography,” IEEE J. Biomed. Health Inform., vol. PP,                 tronics, Communication and Aerospace Technology (ICECA). IEEE,
      May 2022.                                                                       Mar. 2018.
[214] H. Wang, X. Yang, X. Liu, and D. Wang, “Heart rate estimation             [234] R.-N. Yin, R.-S. Jia, Z. Cui, J.-T. Yu, Y.-B. Du, L. Gao, and H.-M. Sun,
      from facial videos with motion interference using T-SNE-based signal            “Heart rate estimation based on face video under unstable illumination,”
      separation,” Biomed. Opt. Express, vol. 13, no. 9, pp. 4494–4509, Sep.          Applied Intelligence, pp. 1–17, 2021.
      2022.                                                                     [235] Yu-Chen Lin and Yuan-Hsiang Lin, “A study of color illumination
[215] Y. Liu, B. Qin, R. Li, X. Li, A. Huang, H. Liu, Y. Lv, and M. Liu,              effect on the SNR of rPPG signals,” Annu. Int. Conf. IEEE Eng. Med.
      “Motion-robust multimodal heart rate estimation using BCG fused                 Biol. Soc., vol. 2017, pp. 4301–4304, Jul. 2017.
      remote-PPG with deep facial ROI tracker and pose constrained kalman       [236] W. Verkruysse, L. O. Svaasand, and J. S. Nelson, “Remote plethysmo-
      filter,” IEEE Trans. Instrum. Meas., vol. 70, pp. 1–15, 2021.                   graphic imaging using ambient light,” Opt. Express, vol. 16, no. 26,
[216] D. Cho, J. Kim, K. J. Lee, and S. Kim, “Reduction of motion artifacts           pp. 21 434–21 445, Dec. 2008.
      from remote photoplethysmography using adaptive noise cancellation        [237] L. Tarassenko, M. Villarroel, A. Guazzi, J. Jorge, D. Clifton, and
      and modified HSI model,” IEEE Access, vol. 9, pp. 122 655–122 667,              C. Pugh, “Non-contact video-based vital sign monitoring using ambient
      2021.                                                                           light and auto-regressive models,” Physiological measurement, vol. 35,
                                                                                      no. 5, p. 807, 2014.
[217] M. A. Hassan, A. S. Malik, N. Saad, D. Fofi, and F. Meriaudeau, “Effect
                                                                                [238] Y. Kurzweil-Segev, M. Brodsky, A. Polsman, E. Safrai, Y. Feldman,
      of motion artifact on digital camera based heart rate measurement,”
                                                                                      S. Einav, and P. Ben Ishai, “Remote monitoring of phasic heart rate
      Annu. Int. Conf. IEEE Eng. Med. Biol. Soc., vol. 2017, pp. 2851–2854,
                                                                                      changes from the palm,” IEEE Trans. Terahertz Sci. Technol., vol. 4,
      Jul. 2017.
                                                                                      no. 5, pp. 618–623, Sep. 2014.
[218] S. K. A. Prakash and C. S. Tucker, “Bounded kalman filter method          [239] V. Selvaraju, N. Spicher, J. Wang, N. Ganapathy, J. M. Warnecke,
      for motion-robust, non-contact heart rate estimation,” Biomed. Opt.             S. Leonhardt, R. Swaminathan, and T. M. Deserno, “Continuous
      Express, vol. 9, no. 2, pp. 873–897, Feb. 2018.                                 monitoring of vital signs using cameras: A systematic review,” Sensors
[219] Y. Sun, S. Hu, V. Azorin-Peris, S. Greenwald, J. Chambers, and Y. Zhu,          (Basel), vol. 22, no. 11, p. 4097, May 2022.
      “Motion-compensated noncontact imaging photoplethysmography to            [240] M. Attas, M. Hewko, J. Payette, T. Posthumus, M. Sowa, and
      monitor cardiorespiratory status during exercise,” J. Biomed. Opt.,             H. Mantsch, “Visualization of cutaneous hemoglobin oxygenation
      vol. 16, no. 7, p. 077010, Jul. 2011.                                           and skin hydration using near-infrared spectroscopic imaging,” Skin
[220] H. Rahman, M. U. Ahmed, and S. Begum, “Non-contact physiologi-                  Research and Technology, vol. 7, no. 4, pp. 238–245, 2001.
      cal parameters extraction using facial video considering illumination,    [241] K. J. Zuzak, M. D. Schaeberle, E. N. Lewis, and I. W. Levin, “Visible
      motion, movement and vibration,” IEEE Trans. Biomed. Eng., vol. 67,             reflectance hyperspectral imaging: characterization of a noninvasive,
      no. 1, pp. 88–98, Jan. 2020.                                                    in vivo system for determining tissue perfusion,” Analytical chemistry,
[221] N. S. Suriani, N. A. Jumain, A. A. Ali, and N. H. Mohd, “Facial                 vol. 74, no. 9, pp. 2021–2028, 2002.
      video based heart rate estimation for physical exercise,” in 2021 IEEE    [242] K. J. Zuzak, R. P. Francis, E. F. Wehner, M. Litorja, J. A. Cadeddu, and
      Symposium on Industrial Electronics & Applications (ISIEA). IEEE,               E. H. Livingston, “Active dlp hyperspectral illumination: a noninvasive,
      Jul. 2021.                                                                      in vivo, system characterization visualizing tissue oxygenation at near
[222] Y. Napolean, A. Marwade, N. Tomen, P. Alkemade, T. Eijsvogels, and              video rates,” Analytical chemistry, vol. 83, no. 19, pp. 7424–7430,
      J. C. van Gemert, “Heart rate estimation in intense exercise videos,”           2011.
      in 2022 IEEE International Conference on Image Processing (ICIP).         [243] F. Wieringa, F. Mastik, R. H. Boks, A. Visscher, A. Bogers, and
      IEEE, Oct. 2022.                                                                A. Van der Steen, In vitro demonstration of an SpO2-camera. IEEE,
[223] M. Hu, F. Qian, X. Wang, L. He, D. Guo, and F. Ren, “Robust heart rate          2007.
      estimation with spatial–temporal attention network from facial videos,”   [244] F. P. Wieringa, F. Mastik, and A. F. van der Steen, “Contactless multiple
      IEEE Trans. Cogn. Dev. Syst., vol. 14, no. 2, pp. 639–647, Jun. 2022.           wavelength photoplethysmographic imaging: a first step toward “spo2
[224] R. P. Dresher and Y. Mendelson, “Reflectance forehead pulse oximetry:           camera” technology,” Annals of biomedical engineering, vol. 33, no. 8,
      Effects of contact pressure during walking,” in 2006 International              pp. 1034–1041, 2005.
      Conference of the IEEE Engineering in Medicine and Biology Society.       [245] C.-J. Wu, A. Quigley, and D. Harris-Birtill, “Out of sight: A toolkit
      IEEE, Aug. 2006.                                                                for tracking occluded human joint positions,” Personal and Ubiquitous
[225] L. Shan and M. Yu, “Video-based heart rate measurement using head               Computing, vol. 21, no. 1, pp. 125–135, 2017.
      motion tracking and ica,” in 2013 6th International Congress on Image     [246] D. Avola, L. Cinque, S. Levialdi, and G. Placidi, “Human body
      and Signal Processing (CISP), vol. 1. IEEE, 2013, pp. 160–164.                  language analysis: a preliminary study based on kinect skeleton track-
                                                                                      ing,” in International Conference on Image Analysis and Processing.
[226] M. A. Adelabu, A. L. Imoize, and K. E. Adesoji, “Enhancement of
                                                                                      Springer, 2013, pp. 465–473.
      a camera-based continuous heart rate measurement algorithm,” SN
                                                                                [247] T. Ballendat, N. Marquardt, and S. Greenberg, “Proxemic interaction:
      Computer Science, vol. 3, no. 4, p. 284, 2022.
                                                                                      designing for a proximity and orientation-aware environment,” in ACM
[227] E. Kviesis-Kipge and U. Rubı̄ns, “Remote photoplethysmography                   International Conference on Interactive Tabletops and Surfaces, 2010,
      device with adaptive illumination for skin microcirculation                     pp. 121–130.
      assessment,” in Biophotonics—Riga 2020, J. Spigulis, Ed., vol.            [248] V. Frati and D. Prattichizzo, “Using kinect for hand tracking and ren-
      11585, International Society for Optics and Photonics. SPIE, 2020,              dering in wearable haptics,” in 2011 IEEE World Haptics Conference.
      p. 1158505. [Online]. Available: https://doi.org/10.1117/12.2581933             IEEE, 2011, pp. 317–321.
[228] W. Wang, A. C. den Brinker, S. Stuijk, and G. de Haan, “Robust heart      [249] L. A. Seewald, L. Gonzaga Jr, M. R. Veronez, V. P. Minotto, and
      rate from fitness videos,” Physiological measurement, vol. 38, no. 6,           C. R. Jung, “Combining srp-phat and two kinects for 3d sound source
      p. 1023, 2017.                                                                  localization,” Expert systems with applications, vol. 41, no. 16, pp.
[229] P. Gupta, B. Bhowmick, and A. Pal, “MOMBAT: Heart rate monitoring               7106–7113, 2014.
      from face video using pulse modeling and bayesian tracking,” Comput.      [250] W. Gai, M. Qi, M. Ma, L. Wang, C. Yang, J. Liu, Y. Bian, G. de Melo,
      Biol. Med., vol. 121, no. 103813, p. 103813, Jun. 2020.                         S. Liu, and X. Meng, “Employing shadows for multi-person tracking
[230] S. H. Fouladi, I. Balasingham, T. A. Ramstad, and K. Kansanen,                  based on a single rgb-d camera,” Sensors, vol. 20, no. 4, p. 1056, 2020.
      “Accurate heart rate estimation from camera recording via MUSIC           [251] W. Wang and C. Shan, “Impact of makeup on remote-PPG monitoring,”
      algorithm,” in 2015 37th Annual International Conference of the IEEE            Biomed. Phys. Eng. Express, vol. 6, no. 3, p. 035004, Mar. 2020.
      Engineering in Medicine and Biology Society (EMBC). IEEE, Aug.
      2015.
[231] W. Wang, L. Vosters, and A. C. den Brinker, “Modified camera
      setups for day-and-night pulse-rate monitoring,” in 2021 43rd Annual
      International Conference of the IEEE Engineering in Medicine &
      Biology Society (EMBC). IEEE, Nov. 2021.
