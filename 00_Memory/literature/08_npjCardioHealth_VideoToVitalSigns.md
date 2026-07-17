                                    npj | cardiovascular health                                                                                                                       Article



                                                                                                                                                  https://doi.org/10.1038/s44325-024-00034-6


                                    From video to vital signs: a new method for
                                    contactless multichannel
                                    seismocardiography
                                                                                                                                                                               Check for updates
                                                                           1                          2,3                        4                         5
                                    Mohammad Muntasir Rahman , Bahram Kakavand , William Van Wurm , William L. Holman ,
                                    Mohammad Reza Movahed6,7 & Amirtahà Taebi1


                                    Seismocardiography (SCG) is a technique that non-invasively measures the chest wall’s local
                                    vibrations caused by the heart’s mechanical activity. Traditionally, SCG signals have been recorded
                  1234567890():,;
1234567890():,;




                                    using accelerometers placed at a single location on the chest wall. This study presents an innovative,
                                    cost-effective SCG method that utilizes standard smartphone videos to capture data from multiple
                                    chest locations. The analysis of vibrations from multiple points can offer a more thorough
                                    understanding of the heart’s mechanical activity compared to signals obtained solely from a single
                                    chest location. Our approach employs computer vision and deep learning techniques to extract and
                                    improve the resolution of multichannel SCG maps obtained by video capture of chest movement. We
                                    attached a grid of patterned stickers to the chest surface and recorded videos of chest movements
                                    during different respiratory phases. Using a deep learning-based object detector and a template
                                    tracking method, we tracked the stickers across video frames and extracted the corresponding SCG
                                    signals from sticker displacements. We also developed a robust algorithm to estimate heart rate (HR)
                                    from these chest videos and identify the optimal chest location for HR estimation. The method was
                                    tested on 28 chest videos captured from 14 healthy participants. The results demonstrated that our
                                    method effectively extracted multichannel SCG maps and enhanced their resolution with a mean
                                    squared error of 0.1078 and 0.0418 for right-to-left and head-to-foot SCG signals, respectively. We
                                    observed intersubject chest vibration patterns corresponding to cardiac events including opening and
                                    closure of the heart valves. Moreover, our algorithm accurately estimated HR from 1968 SCG signals
                                    extracted from the videos compared to the gold-standard HR measured from each subject’s
                                    electrocardiogram (bias ± 1.96 SD = 0.04 ± 2.14 bpm; r = 0.99, p < 0.001). The ﬁndings from this study
                                    underscore the potential of our approach in developing a cardiac monitoring tool using a smartphone
                                    that would be widely accessible to the general public and might provide more timely detection of
                                    diseases.

                                    Cardiovascular diseases (CVDs) remain a signiﬁcant global health chal-           detection and accurate diagnosis of heart conditions are crucial components
                                    lenge, causing an estimated 17.9 million fatalities annually1. This alarming     of addressing this burden, as they can play an important role in enhancing
                                    ﬁgure represents roughly 32% of all deaths globally, highlighting the            patient outcomes and decreasing the CVDs’ strain on healthcare systems.
                                    pressing need for efﬁcient monitoring and diagnostic tools. The American         Currently, a variety of techniques, both invasive and non-invasive, are
                                    Heart Association has emphasized the signiﬁcant health and economic              employed for cardiac monitoring. Invasive methods are typically performed
                                    impact of CVDs, both in the United States and internationally2. Early            in clinical settings, whereas remote monitoring systems predominantly


                                    1
                                      Biomedical Engineering Program, Mississippi State University, Mississippi State, MS, USA. 2Department of Pediatrics, Division of Pediatric Cardiology, Nemours
                                    Children’s Hospital, Orlando, FL, USA. 3College of Medicine, University of Central Florida, Orlando, FL, USA. 4Physician Assistant Studies Program, Mississippi
                                    State University, Meridian, MS, USA. 5Department of Surgery, Division of Cardiothoracic Surgery, University of Alabama at Birmingham, Birmingham, AL, USA.
                                    6
                                      Sarver Heart Center, University of Arizona, Tucson, AZ, USA. 7College of Medicine, University of Arizona, Phoenix, AZ, USA.    e-mail: ataebi@abe.msstate.edu


                                    npj Cardiovascular Health | (2025)2:1                                                                                                                         1
https://doi.org/10.1038/s44325-024-00034-6                                                                                                             Article

utilize non-invasive approaches, which are operable beyond the boundaries         measurement compared to single-channel vision-based approaches. The
of healthcare facilities.                                                         ﬁndings of this study provide strong support for developing a smartphone-
      Over the past few years, seismocardiography (SCG) has appeared as a         based, portable, non-invasive, and cost-effective multichannel SCG mon-
promising cardiovascular monitoring method, providing complementary               itoring tool that could increase access to cardiac monitoring and potentially
information to well-established techniques such as electrocardiography            reduce time-to-diagnosis and healthcare costs associated with CVDs.
(ECG)3–6. SCG is a noninvasive method that captures and quantiﬁes subtle
vibrations of the chest wall caused by the mechanical activities of the heart,    Results
including the opening and closing of cardiac valves, along with the rapid         Study protocol
ejection and reﬁlling of the ventricles. The SCG signal offers crucial insights   A total of 17 subjects were recruited in this study, all of whom had no
into the timing of the aortic and mitral valves’ opening and closing, making      previous instances of CVDs. While data from the ﬁrst 14 subjects (4 females:
it a powerful tool for investigating cardiac function7–9. Moreover, SCG has       {S04, S05, S13, S14}, age: 23.50 ± 5.16 years, height: 170.80 ± 9.35 cm,
demonstrated potential in monitoring various cardiovascular problems,             weight: 70.07 ± 13.97 kg, BMI: 23.93 ± 4.07 kg/m2) was used to develop the
such as coronary heart disease, ischemia, aortic stenosis, myocardial             vision-based algorithm, data from the remaining subjects (1 female, age:
infarction, and hemorrhage10–16.                                                  35.33 ± 21.39 years, height: 169.33 ± 9.00 cm, weight: 83.22 ± 50.52 kg, BMI:
      Conventionally, SCG signals are measured from a single point on the         28.08 ± 14.14 kg/m2) was only used for training and testing the deep
chest using an accelerometer afﬁxed to that spot. However, multichannel           learning methods. One of the participants (S08) disclosed a history of epi-
SCG measurements from various chest locations offer more precise and              lepsy and exhibited diminished strength on the right side of the body in
additional clinical data17–20. Current methods for capturing SCG signals          contrast to the left side. The study protocol received approval from the
from multiple chest points are primarily restricted to accelerometer arrays,      institutional review board of Mississippi State University. All participants
and contactless techniques based on laser Doppler vibrometry and airborne         gave informed consent and ﬁlled out a brief health condition survey. Also,
ultrasound5,21,22. Accelerometer arrays have the disadvantage of requiring        consent was obtained for the publication of the chest photographs and
direct contact with the patient and are laborious for use in practice or remote   videos from one of the subjects.
monitoring. In addition, even ultra-lightweight accelerometers can cause                To minimize movement artifacts during data collection, all subjects
non-negligible loading effects22. On the other hand, the current contactless      rested supine on a bed and were instructed to avoid any unnecessary body
laser or ultrasound-based methods are either expensive, challenging for           movements. We attached a m × n grid of stickers patterned with QR codes to
inexperienced users, or require cumbersome equipment, hindering their             the chests of the subjects to create high-contrast and trackable regions of
application outside of clinical or research environments. What is lacking,        interest. Modesty coverings were made available to all subjects, irrespective
therefore, is a convenient way of high-resolution multichannel SCG                of sex, and two participants (S04 and S05) opted to use them during the data
acquisition. To address this gap, the objective of this study is to introduce a   acquisition. For these two subjects, stickers were not applied to the areas
novel approach using computer vision and deep learning to generate                covered by the modesty garments. The data acquisition system consisted of a
multichannel SCG maps from video footage of the human chest.                      smartphone (iPhone 13 Pro, Apple Inc, Cupertino, CA) capturing chest
      With the advancement of computer vision and sensors in recent years,        video at 60 frames per second (fps) and 3840 × 2160 pixel resolution. To
vision-based techniques have gained popularity in extracting object motions       minimize phone vibrations, a holder was employed to maintain the
from videos23,24. Recently, we developed a novel pipeline for measuring           smartphone in a stationary position with the back camera directed at the
0–30 Hz SCG signals from chest videos recorded by an ordinary                     subject’s chest (Fig. 1a), and a Bluetooth remote control initiated and
smartphone25. The pipeline’s accuracy was validated by comparing vision-          stopped recordings. Simultaneously, single-lead ECG data was acquired
based signals with the gold-standard signals from industry-grade accel-           using a data acquisition system (416, iWorx Systems, Inc., Dover, NH). A
erometers. Results demonstrated a high accuracy in extracting SCG signals         microphone connected to both the data acquisition system and smartphone
from chest videos, with all similarity indices exceeding 0.9425. The current      provided audio timestamps at the beginning and end of each recording.
study introduces several key advancements that extend the capabilities of         These timestamps were used during the data analysis to synchronize the
our earlier work, providing both higher resolution and greater clinical           video and ECG data. Data was recorded during two 15-s breath-hold
relevance. First, unlike the earlier approach, which relied on a single-channel   maneuvers: one at end-inhalation, the other at end-exhalation.
SCG signal, the current study utilizes a multichannel SCG approach. This is
a signiﬁcant leap forward in sensing chest vibrations, as it not only enhances    Vision-based multichannel SCG
the spatial resolution of the extracted signals but also enables precise          The objective of this study was to leverage computer vision techniques to
identiﬁcation of optimal chest locations for accurate physiological mea-          extract a multichannel SCG map from chest video recordings. To accom-
surements, such as heart rate (HR). This multichannel capability allows for       plish this, we initially used a deep learning object detector, speciﬁcally You
the construction of SCG maps that provide a more comprehensive view of            Only Look Once v7 (YOLOv7)26, to identify the initial location of the
cardiac activities, including rapid ejection phases and valve dynamics, which     stickers on the chest in the ﬁrst frame of the video. The object detection
were not as detailed in our previous work.                                        model was trained on a custom dataset of QR codes, which included two
      Our approach involves tracking the motion of a grid of patterned            classes: (1) QR codes and (2) the gap between two adjacent QR codes
stickers on the chest skin from chest videos recorded during different            enclosed by the QR code borders. The second class was included to improve
respiratory phases, i.e., breath-hold at the end of both inhalation and           the performance of the object detector after we observed instances in which
exhalation. For this purpose, we employ a deep learning-based object              the model mistakenly identiﬁed these regions as QR codes. After the training
detector to identify and localize the stickers in the ﬁrst frame of the videos,   phase, the model’s performance was evaluated on the ﬁrst frame of the
followed by template tracking to monitor each sticker’s movement across           videos recorded from the ﬁrst 14 subjects under both breath-holding con-
subsequent frames. This method enables us to extract SCG signals corre-           ditions as well as a third video captured from each subject (these third videos
sponding to the vibrations of each sticker. Furthermore, to enhance the           were not used in the rest of this study). These frames, unseen by the model
resolution of the extracted multichannel SCG maps and provide a more              during training, resulted in a total of 42 images with 2684 labels. The overall
detailed view of the chest vibrations, we propose a deep-learning model to        performance of the model is presented in Table 1 and Fig. 1b. Precision and
interpolate between the measured SCG signals. This interpolation sig-             recall values in Table 1 are calculated using the best conﬁdence score of
niﬁcantly improves the spatial resolution of the multichannel SCG maps,           85.4%. The high mean average precision score indicated the high precision
offering a more granular analysis of the chest’s mechanical activities.           of the model in detecting stickers, demonstrating the effectiveness of the
Additionally, we present an innovative algorithm to detect HR from the            training process. The confusion matrix in Fig. 1b is generated using a
multichannel SCG signals, offering a more robust and accurate                     minimum conﬁdence score of 25% and a minimum IoU threshold of 45%,


npj Cardiovascular Health | (2025)2:1                                                                                                                          2
https://doi.org/10.1038/s44325-024-00034-6                                                                                                                                                                                                                                                                                 Article

       a                                    Data acquisition                          b        QR code detection in the 1st frame                                                                                                          c        Template tracking



                                                                                                YOLOv7

                                                                                                                                                                                                                                                                                    e
                                                                                                                                                                                                                                                                          Templat
                                                                                              Model performance

                                                                                             1                                                1                                      1                                                                                                            tion map
                                                                                                                                                                                                                                                             frame                      Correla
                                                                                                                                                                                                                                                     Image
                                                                                                                                                                                                                                                                                                        normalized




                                                                                          Precision




                                                                                                                                                                                 F1 score
                                                                                                                                          Recall
                                                                                                                                                                                                                                                                                                  cross-correlation (NCC)
                                                                                                             QR code                                                                                                                                Sub-pixel refinement
                                                                                                             2QR area                                                                                                                                                                             0                         1
                                                                                                             All classes
                                                                                             0                                                0                                      0                                                          0.65          0.70        0.45             0.64        0.75         0.41
                                                         14 subjects                                  0   Confidence              1                0      Confidence        1               0     Confidence                      1
                                                                                                                                                                                   1
                                                         recording during
                                                         breath-hold at the end of                                                        code 1.00                  0.26
                                                                                                                                                                                                                                                0.94          1.00        0.63             0.91        1.00         0.66
                                                                                                                                  QR




                                                                                                                                                                                Precision
                                                                                                                                                                                                  1
                                                         - inhalation (~15 sec)
                                                         - exhalation (~15 sec)                                                               a                 1.00 0.74                                                                       estimated position
                                                                                                                                      R   are                                                                                                                                                           (-0.29, -0.28)
                                                                                                                              2Q                                                                                                                 before sub-pixel                       estimated position after
                                                                                                                                    d                                                           0.8                                                 refinement                           sub-pixel refinement
                                                                                                                                oun
                                                                                                                            kgr                                                                   0.8                      1
                                                                                                                         bac FN                                                    0                                                            0.80          0.98        0.57             0.84        0.93         0.58
                                                                                                                                                      e     a     d                         0                                    1
                                                                                                                                                   cod R are roun                                     Recall
                                                                                                                                          QR         2Q       kg
                                                                                                                                                          bac FP


       d                                    Vision-based m x n SCG grid                                                                                             e    Dataset for SCG grid resolution enhancement                                                                Training dataset
                                                                                                                                                                                                                                                                                                             11
                                                                                                                                                                                                      Sliding windows
           Right-to-left chest vibrations




                                                                                                                                                                                                                                                                     Ground truth signal
                                                                                                                                                                                                          11 12 13 14 15 16                                                                                  21
                                                                                                                                                                                                          21 22 23 24 25 26
                                                                                                                                                                                                                                                                      11 12 13                               31
                                                                                                                                                                                                          31 32 33 34 35 36            dy
                                                                                                                                                                                                          41 42 43 44 45 46
                                                                                                                                                                                                          51 52 53 54 55 56
                                                                                                                                                                                                                                      dx                        Signal &                       Signal &
                                                                                                                                                                                                          61 62 63 64 65 66
                                                                                                                                                                                                                                                                                 Distance                         Distance
                                                                                                                                                                                                                                                                distance                       distance

                                                                                  SCG segments & their ensemble average
                                                                                                                                                                                                        Deploying Dataset                                             Training data                   Training data
           Head-to-foot chest vibrations




                                                                                                                                                                                                          *                      or
                                                                                                                                                                                                                                               **                                       Dataset
                                                                                                                                                                                                                                                                               82,514 samples in each of
                                                                                                                                                                                                                                                                         right-to-left and head-to-foot datasets

                                                                                                                                                                                     SCG extracted by template tracking                                                 (3x1) sliding window

                                                                                                                                                                                     SCG predicted by DL model from adjacent                            s               (1x3) sliding window
                                                                                                                                                        x 14 sbj
                                                                                                                                                                         *
                                                                                                                                                                                                                                                                        Reference point to measure distance
                                                                                                                                                           &             **          SCG predicted by DL model from horizonally
                                                                                                                                                                                     adjacent   s                                                                       SCG signal + distance from ref point


       f                                    Deep learning model for SCG grid resolution enhancement                                                                                                   g        Enhanced-resolution (2m-1) x (2n-1) SCG grid
                                                                                                                                                                                                              chest vibrations
                                                                                                                                                                                                                right-to-left
                                                                                                              Flatten




                                                                                                                                       FC Layer
                                                                                                                        Flatten




                                                                                                                                                       Output
                                                               Distance (dx,dy)




                                                                                                                                                                                                              chest vibrations
                                                                                                                                                                                                               head-to-foot




                                            Conv1D                                                                                                                  DL
                                            Batch-norm
                                            FC layer

Fig. 1 | Vision-based multichannel seismocardiography (SCG) acquired by an                                                                                                                      segments corresponding to cardiac cycles and their ensemble average (the darker
ordinary smartphone camera. a Chest videos of 14 subjects were recorded during                                                                                                                  segment). e To enhance the resolution of the multichannel SCG, two deep learning
breath-hold maneuvers at end-inhalation and end-exhalation while a grid of pat-                                                                                                                 models were developed: one to interpolate the signals between two adjacent hor-
terned stickers was attached to their chest. b An object detection model was devel-                                                                                                             izontal SCG signals (an example of the training sample for this model is shown in the
oped to determine the location of the patterned stickers in the ﬁrst video frame.                                                                                                               red box), and the second one to interpolate the signals between two adjacent vertical
Consent was obtained for publication of the subject’s chest photograph. c Target                                                                                                                SCG signals (a training sample is shown in the green box). f The architecture of the
tracking and sub-pixel reﬁnement were used to determine the displacement of the                                                                                                                 model for SCG grid resolution enhancement. g Examples of enhanced-resolution
sticker grid frame by frame. SCG signals in the right-to-left and head-to-foot                                                                                                                  (2m−1) × (2n−1) SCG grids. The signals in the green boxes were predicted from the
directions were then calculated from these displacement signals. d Examples of                                                                                                                  adjacent red boxes (either horizontal or vertical). The signals in the yellow boxes
m × n (=6 × 6) SCG grids. The right-to-left and head-to-foot SCG signals were                                                                                                                   were predicted from the two adjacent horizontal green boxes.
plotted in blue and green colors, respectively. The magniﬁed inset shows the SCG



which indicates that the model had a perfect score of 1.00 for correctly                                                                                                                        there were instances of false positives where the model misclassiﬁed certain
identifying both classes. Furthermore, the last row of the confusion matrix,                                                                                                                    background objects, such as the ECG electrodes and nipples, that did not
i.e., the background FN, shows that the model did not miss any objects in                                                                                                                       belong to either of the target classes. We added a ﬁlter to our algorithm to
either of the two classes to consider them as background objects. However,                                                                                                                      remove these false positives. During testing, the model took 11.2 ms for


npj Cardiovascular Health | (2025)2:1                                                                                                                                                                                                                                                                                            3
https://doi.org/10.1038/s44325-024-00034-6                                                                                                                                                                                   Article

Table 1 | Object detection model performance is evaluated                                                                   Table 2 | Performance of the resolution enhancement models
using precision, recall, and mean average precision (mAP)                                                                   on validation and test datasets

 Classes           Precision (%)            Recall (%)                          mAP@.5 (%)            mAP@.5:.95 (%)         Data               Subject no.                   Right-to-left                    Head-to-foot
 QR code           100                      100                                 99.6                  81.5                                                                    MSE            RMSE              MSE          RMSE
 2QR areaa         99.4                     99.9                                99.6                  80.5                   Val                –                             0.11           0.33              0.04         0.20
 All (mAP)         99.7                     99.9                                99.6                  81.0                   Test               S15                           0.14           0.38              0.07         0.27
Precision and recall are calculated based on the best conﬁdence score, which is 85.4%. The                                                      S16                           0.14           0.37              0.08         0.28
mAP@.5 is computed at an Intersection over Union (IoU) threshold of 0.5. The mAP@.5:.95 shows
the mAP calculated over a range of IoU thresholds from 0.5 to 0.95, with a step size of 0.05.                                                   S17                           0.07           0.27              0.08         0.29
a
 2QR area: area between two adjacent QR codes enclosed by the QR code borders.                                                                  S15+S16+S17                   0.13           0.36              0.08         0.28
                                                                                                                            Training and validation data were taken from the ﬁrst 14 subjects, with a random split of 90% for
                                                                                                                            training and 10% for validation. Test data was obtained from three new subjects (S15, S16, and S17)
                                                                                                                            whose data were not included in the training phase. Mean Squared Error (MSE) and Root Mean
             Original video                                         20x magnified displacement                              Squared Error (RMSE) were used as performance metrics for the model in two directions: Right-to-
                                                              40
                                                                                                                            Left and Head-to-Foot.
                                     Vertical location (mm)




                                                                                                        + top left corner
                                                                                                            of QR codes
                                                              100
                                                                                                        .   reference
                                                                                                            points
                                                                                                                                            Right-to-left                     Head-to-foot                            ECG
                                                              160                                                                                                Toward                           Toward
                 ECG                                                                                                              1
                                                                                                                                                                   left                            foot




                                                                                                                               R ow #
                                                              220
   0                          12                                    140          200            260
               Time (sec)                                                 Horizontal location (mm)

                                                                                                                                                                 Toward                           Toward
Fig. 2 | Sticker displacement visualization. The left panel shows a screenshot of the                                           11                                right                            head
                                                                                                                                        1                   11            1                  11            0                       1
original video and the electrocardiogram (ECG) signal recorded from one of the                                                               Column #                          Column #                          Cardiac cycle

male subjects (S03). The right panel shows the displacement of the stickers extracted
                                                                                                                            Fig. 3 | Time-varying right-to-left and head-to-foot chest vibrations of a male
using template tracking and subpixel reﬁnement. Fixed reference points are included
                                                                                                                            subject (S02) during one cardiac cycle. These maps were created using the
and the displacements are ampliﬁed 20 times for better visualization. In the PDF
                                                                                                                            ensemble average SCG signals in the enhanced-resolution (2m−1) × (2n−1) grids,
version of this article, please click anywhere on the ﬁgure or caption to play the video
                                                                                                                            where m = n = 6 for this subject. In the PDF version of this article, please click
in a separate window. Consent was obtained for publication of the subject’s chest
                                                                                                                            anywhere on the ﬁgure or caption to play the video in a separate window.
photograph.


inference, 1.5 ms for non-maximum suppression, and a total of 12.7 ms per                                                   ﬁrst 14 subjects were randomly split into training (90%) and validation
640 × 640 image at a batch size of 32.                                                                                      (10%) sets. Data from the remaining three subjects (S15, S16, and S17)
     Upon identifying the sticker locations in the ﬁrst frame of each video,                                                formed the test set to evaluate the model’s performance on unseen subjects.
we utilized a template tracking algorithm to track their movements across                                                   Table 2 presents the performance of the resolution enhancement models on
the subsequent video frames27. Our template tracking algorithm provided                                                     both validation and test datasets in terms of mean squared error (MSE) and
the sticker positions at the pixel level as integer values. However, precise                                                root mean squared error (RMSE). For the validation data, the models
vibration measurement needed location information at the sub-pixel level.                                                   achieved an MSE and RMSE of 0.11 and 0.33, respectively, in the right-to-
Therefore, a sub-pixel localization reﬁnement technique was applied to the                                                  left direction, and an MSE and RMSE of 0.04 and 0.20, respectively, in the
output of the template tracking algorithm (Fig. 1c)28. Figure 2 displays the                                                head-to-foot direction. The MSE and RMSE values were slightly higher for
extracted sticker motions for one of the male subjects. To further aid in the                                               the test data. When combining data from S15, S16, and S17, the MSE and
visualization of these subtle displacements, they were magniﬁed with an                                                     RMSE were 0.13 and 0.36 in the right-to-left direction, and 0.08 and 0.28 in
ampliﬁcation factor of 20. Subsequently, the SCG signals associated with                                                    the head-to-foot direction. Supplementary Fig. 15 illustrates sample pre-
every sticker location were calculated from the displacement signals. These                                                 dicted signals for the right-to-left and head-to-foot direction models (blue
SCG signals were then normalized and segmented into cardiac cycles using                                                    and green waveforms, respectively). These results showed that our proposed
ECG R peaks determined by the Pan–Tompkin algorithm29,30. Figure 1d                                                         interpolation models accurately interpolated SCG signals in both right-to-
shows the acquired 6 × 6 grid of SCG signals after pre-processing for subject                                               left and head-to-foot directions.
3 during breath-hold at the end of exhalation. The blue and green wave-                                                           Subsequently, these models were employed to predict chest vibrations
forms display the SCG signals in the right-to-left and head-to-foot direc-                                                  in the middle location of every pair of adjacent SCG signals, either hor-
tions, respectively. In these ﬁgures, the ensemble average SCG signals are                                                  izontally or vertically oriented. Figure 1g presents an example of interpolated
shown in darker blue and green colors. These results qualitatively demon-                                                   (2m−1) × (2n−1) grid of SCG signals in right-to-left and head-to-foot
strate that SCG signals differ depending on where they are measured on the                                                  directions, where m = n = 6. The magniﬁed inset displays a 3 × 3 portion of
chest surface. Multichannel SCG grids for other subjects showed similar                                                     these grids with signals in red, green, and yellow boxes. The signals enclosed
SCG variations (see Supplementary 1–14).                                                                                    in the red boxes are the original SCG signals, extracted from the chest videos
                                                                                                                            by the proposed template tracking and sub-pixel reﬁnement. The signals in
SCG map resolution enhancement                                                                                              the green boxes are the predicted outputs, generated by the trained inter-
The extracted SCG grids can provide a general overview of the cardiac                                                       polation models using the adjacent horizontal and vertical pairs of the
activity. However, a higher-resolution grid can offer more detailed insights,                                               original SCG signals (in red boxes) as input. However, this interpolation
particularly to analyze SCG spatial variations and propagation across the                                                   pipeline alone was not enough to predict the SCG signals at the center of the
chest. Thus, we developed a deep learning convolutional neural network                                                      four red-boxed original SCGs (i.e., yellow dots in Fig. 1e and yellow boxes in
(CNN) to spatially interpolate the chest vibrations, enhancing the resolution                                               Fig. 1g). To ﬁll these gaps, the same interpolation models were used to
of the SCG grids from m × n to (2m−1) × (2n−1). The architecture of the                                                     generate SCG signals from the horizontal pairs of the green-boxed signals.
CNN model is shown in Fig. 1f.                                                                                                    Leveraging the enhanced-resolution SCG grids, time-varying chest
     We separately trained two versions of this model for interpolating the                                                 vibrations of the subjects were constructed using the ensemble average of
SCG signals in the right-to-left and head-to-foot directions. Data from the                                                 the SCG signals at every chest location. Figure 3 shows the right-to-left and


npj Cardiovascular Health | (2025)2:1                                                                                                                                                                                                  4
https://doi.org/10.1038/s44325-024-00034-6                                                                                                                                                                       Article

       a     normalized right-to-left vibrations
                                                                          created from the                                      every pixelrepresents                                 heart orientation
                                                                (2m-1) x (2n-1) SCG grids                                       SCG variations over time                               inside the chest
                 more intense            more intense              at different time points
                 toward right             toward left                    in a cardiac cycle
                                no lateral
                                vibrations

                 strt     P                       Q                     R                          S             ST1         ST2            T                      Tend                                          end
           S01
           S02
           S03
           S04
           S05
           S06
           S07
           S08
           S09
           S10
           S11
           S12
           S13
           S14

                                                                                                                                                                                         R
       b    normalized head-to-foot vibrations
                                                                                                                                                                                                     T
           more intense                      more intense                                                                                                                         P          ST1
                                                                                intense                     intense                  intense                                                       ST2
           toward head                        toward foot                     toward foot                 toward head              toward foot                             strt                           Tend   end
                          no longitudinal                                                                                                                                              Q
                                                                                                                                                                                           S
                            vibrations
                 strt     P                       Q                     R                          S             ST1         ST2            T                      Tend                                          end
           S01
           S02
           S03
           S04
           S05
           S06
           S07
           S08
           S09
           S10
           S11
           S12
           S13
           S14

                                               Atrial systole                 Isovolumic contraction       Rapid ejection           Reduced ejection         IVR                      Rapid inflow

                                                                   Mitral valve                   Aortic valve         Max ventricular             Aortic valve Mitral valve
                                                                    closure                        opening               pressure                    closure     opening

Fig. 4 | Enhanced resolution SCG maps at the end of exhalation. a Normalized                                     resolution (2m−1) × (2n−1) SCG grids and aligned with respect to the ECG
right-to-left chest vibrations, and b Normalized head-to-foot chest vibrations for all                           reference points of each subject for better visualization of the results. It is noteworthy
14 subjects during breath-hold at the end of exhalation. Each pixel of the maps shows                            that the time step between the maps and the timing of maps corresponding to the
the temporal variations of the corresponding ensemble average SCG signal during a                                same ECG reference point for different subjects are not uniform and depend on the
cardiac cycle. Time-varying vibration maps were created using the enhanced-                                      cardiac cycle duration of each subject.




head-to-foot chest vibrations of Subject 2 for a cardiac cycle during                                            as the opening and closing of the cardiac valves, blood ejection, and
breath-hold at the end of exhalation. For the right-to-left vibration maps,                                      ventricular ﬁlling. This observation not only raises questions about the
dark blue indicates more intense vibrations toward the right direction,                                          underlying physiological sources of these vibrations for further investi-
while dark red signiﬁes more intense vibrations toward the left direction.                                       gation but also underscores the potential of our approach in providing
Similarly, for the head-to-foot vibration maps, dark blue represents more                                        novel insights into the mechanics of the heart. Similar patterns were
intense vibrations toward the head direction, and dark red corresponds to                                        observed in the vibration maps extracted from the data recorded during
more intense vibrations toward the foot. Figure 4 shows selected frames of                                       breath-hold after inhalation (see Supplementary Fig. 16).
these maps for all 14 subjects at speciﬁc time points of a cardiac cycle with                                         Although our study trained the model from scratch to tailor it speci-
respect to the ECG ﬁducial points during breath-hold after exhalation.                                           ﬁcally to SCG signals, we recognize the potential beneﬁts of ﬁne-tuning. In
Visual inspection of these data reveals that predominantly blue and pre-                                         future work, we plan to explore ﬁne-tuning strategies to further enhance
dominantly red maps appear to occur around the same point in the car-                                            model performance. Additionally, conducting systematic ablation studies
diac cycle with respect to the ECG reference across all subjects. This                                           will allow a better understanding of the impact of different components
pattern suggests potential correlations with signiﬁcant cardiac events such                                      within our model architecture.


npj Cardiovascular Health | (2025)2:1                                                                                                                                                                                  5
https://doi.org/10.1038/s44325-024-00034-6                                                                                                                                                                                                                                                                                                                    Article

      a                                                                                                                                                        Pre-processing
                                              1,968 raw                                                                                                                                                                                                    K-means clustering
                                            vision-based                                                             Signal normalization                                                        Band-pass filter                                            ({HRrl, HRhf}, 2)




                                                                                                                                                                                                                                                                                  Adaptive peak distance
                                                                                                                                                                   Moving average
                                                 SCG                                                                    & detrending                                    filter                    (0.75-1.5 Hz)

                                                                                                                                                                                                                                                            Select big-cluster
                                                                                                                                                                                Peak detection
                                            SCG-based heart              Peak-peak interval                                                                        Peak distance                 Peak prominence
                                                                            time series
                                                                                                                      Remove outliers
                                                                                                                                                                    tresholding         +          tresholding                                              Remove outliers
                                             rate estimation
                                                  (HRv)
                                                                                                                                                                                                                                                             Find adaptive                                                                       ε (%)
                                                                                                                                                                                                                                                             peak distance
      b                                    Vision-based heart rate accuracy, ε                                                                                                                                                                                                                                                             60       80        100
      HR estimated from right-to-left SCG during breath-hold at the end of exhalation                                                                                                   HR estimated from right-to-left SCG during breath-hold at the end of inhalation
                                 S01                 S02           S03                        S04                S05              S06                         S07                            S01                      S02                                  S03           S04                                       S05                    S06            S07




                                 S08                 S09           S10                        S11                S12              S13                         S14                            S08                      S09                                  S10           S11                                       S12                    S13            S14




      HR estimated from head-to-foot SCG during breath-hold at the end of exhalation                                                                                                    HR estimated from head-to-foot SCG during breath-hold at the end of inhalation
                                 S01                 S02           S03                        S04                S05              S06                         S07                            S01                      S02                                  S03           S04                                       S05                    S06            S07




                                 S08                 S09           S10                        S11                S12              S13                         S14                            S08                      S09                                  S10           S11                                       S12                    S13            S14




      c                                    Bland-Altman and correlation analysis                                                                        End-of-inhalation               End-of-exhalation
                                                            Right-to-left vibrations                                                                                                    Head-to-foot vibrations                                                                                                                      All data combined
                                                                                              90     r = 0.96, p < 0.001                                                                                                     90
                                 15                                                                                                                           15                                                                                r = 0.97, p < 0.001                                                          6
                                                                                                                                                                                                                                                                                                                                                     3.76
      HRg - HRv (bpm)




                                                                                                                                            HRg - HRv (bpm)




                                                                +1.96 SD




                                                                                                                                                                                                                                                                                                           HRg - HRv (bpm)
                                                                    5.58                                                                                                                           4.67
                                                                                                                                                                                                                 HRg (bpm)
                                                                                  HRg (bpm)




                                                                    Bias
                                  0                                                                                                                            0                                                                                                                                                             0
                                                                    0.15                                                                                                                          -0.14                                                                                                                                              -0.02
                                                                -1.96 SD                                                                                                                          -4.96
                                                                    -5.27                                                                                                                                                                                                                                                                            -3.80
                         -15                                                                                                                              -15                                                                                                                                                                -6
                                                                                              40                                                                                                                             40
                                  45            60         75            90                     40                                90                              45          60        75                 90                  40                                         90                                                  45        60      75      90
                                                                                                                                                                                                                                                                                                                                    (HRg + HRv)/2 (bpm)
                                                                                              90     r = 0.98, p < 0.001                                                                                                     90                 r = 0.99, p < 0.001                                                          90
                                  6                                                                                                                            6
                                                                     4.21
      HRg - HRv (bpm)




                                                                                                                                            HRg - HRv (bpm)




                                                                                                                                                                                                   3.34
                                                                                                                 e
                                                                                                               lin
                                                                                  HRg (bpm)




                                                                                                                                                                                                                 HRg (bpm)




                                                                                                                                                                                                                                                                                                           HRg (bpm)
                                                                                                            ee




                                                                                                                                                                                                  -0.15
                                                                                                          gr




                                  0                                                                                                                            0
                                                                                                       de




                                                                     0.11
                                                                                                     45




                                                                                                                                                                                                  -3.63
                                                                    -3.99                                        fitted line                                                                                                                                                                                                            r = 0.98, p < 0.001
                                 -6                                                                                                                           -6
                                                                                              40                                                                                                                             40                                                                                              40
                                  45           60        75              90                     40                                90                              45          60        75                 90                  40                                         90                                                   40                        90
                                            (HRg + HRv)/2 (bpm)                                             HRv (bpm)                                                      (HRg + HRv)/2 (bpm)                                                            HRv (bpm)                                                                     HRv (bpm)


      d                                    Combined accuracy, εm and N95%                                                               e                              Heart rate accuracy index, Γ
                                                End-of-exhalation                 End-of-inhalation
                                                                                                                                  100                                                                           100                                                                                                          90
                                                                                                                                                                                                                                                    6
                                          1 50 43 64 71 71 64                 71 86 86 86 86 86                                                               1
      Right-to-left vibrations




                                                                                                                                                                                                                                  HRg - HRv (bpm)




                                                                                                                                                                                                                                                                               2.54
                                                                                                                         εm (%)




                                                                                                                                                                                                   Γ (%)




                                            64 57 57 64 64 71                 86 79 100 93 93 93
                                                                                                                                                                                                                                                                                                           HRg (bpm)
                                  Row #




                                                                                                                                                 Row #




                                            83 93 79 71 71 75                 92 93 79 86 86 100
                                                                                                                                                                                                                                                    0
                                                                                                                                                                                                                                                                             -0.17
                                            83 86 86 93 86 100                100 93 93 79 93 92
                                                                                                                                  90                                                                            90
                                            92 93 86 93 93 92                 92 93 93 93 93 83                                                                                                                                                                              -2.88
                                                                                                                                                                                                                                                                                                                                        r = 0.99, p < 0.001
                                          6 79 86 79 86 93 100                93 86 93 86 86 93                                                               6                                                                                     -6
                                                                                                                                                                                                                                                                                                                             40
                                                                                                                                                                                                                100                                                                                                          90
                                                                                                                                                                                                                                                    6
      Head-to-foot vibrations




                                          1 93 86 86 93 86 79                 71 86 71 86 86 93                                                               1
                                                                                                                                                                                                   ϡhf,ex (%)




                                                                                                                                                                                                                                  HRg - HRv (bpm)




                                           100 100 100 100 100 100          100 86 93 93 93 86
                                                                                                                                                                                                                                                                                                           HRg (bpm)




                                                                                                                                                                                                                                                                               2.17
                                  Row #




                                                                                                                                                 Row #




                                           100 100 93 93 100 100            100 86 79 93 93 92
                                                                                                                                                                                                                                                    0
                                            92 100 86 93 100 100              92 86 79 79 93 100                                                                                                                                                                               0.04
                                                                                                                                                                                                                90                                                           -2.10
                                           100 100 93 79 79 92                75 71 71 79 79 92
                                          6 93 93 79 79 79 86                 71 79 71 79 79 71                                                               6                                                                                     -6                                                                                  r = 0.99, p < 0.001
                                                                                                                                                                                                                                                                                                                             40
                                            1                       6         1                                      6                                                 1                     6                                                       45                          90                                            40                        90
                                                     Column #                                 Column #                                                                       Column #                                                                     (HRg + HRv)/2 (bpm)                                                           HRv (bpm)




Vision-based heart-rate estimation                                                                                                                                                 the instantaneous HRv calculated from the head-to-foot SCG signal
We developed an adaptive ECG-independent algorithm for HR estimation                                                                                                               extracted from one of the stickers for a sample subject (S03). The accuracy of
from the vision-based SCG signals, HRv (Fig. 5a). A total of 1968 different                                                                                                        the algorithm, ϵ, was determined by comparing the average of the SCG-
SCG signals were extracted from the chest videos of all 14 subjects.                                                                                                               based HR calculated from every chest location with the average gold-
Instantaneous HRv was calculated from all these signals in the right-to-left                                                                                                       standard HR, HRg, obtained from ECG data as ϵi;j ð%Þ ¼
and head-to-foot SCG grids for every subject. Supplementary Video 1 shows                                                                                                          ð1  jHRi;j
                                                                                                                                                                                             v  HRg j=HRg Þ × 100, where ϵ is the accuracy of the HRv
                                                                                                                                                                                                                                i,j




npj Cardiovascular Health | (2025)2:1                                                                                                                                                                                                                                                                                                                               6
https://doi.org/10.1038/s44325-024-00034-6                                                                                                                                          Article

Fig. 5 | Heart rate (HR) estimation from the chest videos recorded by a smart-                          were calculated for every subject based on the HR accuracy derived from all chest
phone camera. a An overview of the adaptive ECG-independent HR estimation                               locations. The plots in the right panel (green data) were constructed utilizing the
algorithm to extract HR from the right-to-left and head-to-foot SCG signals.                            comprehensive dataset gathered from all participants' right-to-left and head-to-foot
b Accuracy ϵ of the SCG-based HR compared to the gold-standard HR measured                              vibrations, collectively. d Combined accuracy, ϵm and N95%. The N95% values are
using ECG RR intervals. HR was not estimated from the white regions on the left and                     displayed in white font for each chest location, while the corresponding ϵm values are
right side of the chest of Subjects 4 and 5 since these subjects chose to wear modesty                  presented in a shade of blue. e HR accuracy indices, Γ and γhf,ex. The regions enclosed
coverings to cover these chest areas during the data acquisition. c Bland–Altman and                    with dashed lines show the chest locations for accurate estimation of HR using the
Pearson correlation analysis. In the right-to-left and head-to-foot boxes, the plots on                 proposed ECG-independent HR estimation algorithm and vision-based SCG sig-
the top row are constructed using the HRs estimated from all chest locations, i.e., all                 nals. The Bland–Altman and correlation analysis on the right side illustrates the
nodes (QR codes) in the SCG grids, of all subjects. The plots on the bottom row were                    accuracy of the HR estimations in these regions.
created using, an average accuracy for every subject. These average accuracy values


Table 3 | Gold-standard heart rate (HRg) and average vision-based heart rate (HRv) of the subjects during breath-hold after
exhalation and inhalation

 Subject No.                   Breath-hold at the end of exhalation                                                       Breath-hold at the end of inhalation
                               HRg (bpm)                    HRv,rl (bpm)                   HRv,hf (bpm)                   HRg (bpm)                     HRv,rl (bpm)       HRv,hf (bpm)
 S01                           51.86                        52.28 ± 1.20                   54.38 ± 0.72                   57.00                         55.29 ± 2.35       56.60 ± 0.43
 S02                           86.23                        84.97 ± 0.58                   83.33 ± 1.79                   71.85                         70.89 ± 0.13       71.27 ± 0.15
 S03                           62.94                        64.57 ± 1.17                   64.14 ± 1.03                   62.12                         63.44 ± 1.23       64.87 ± 1.90
 S04                           62.08                        65.08 ± 2.86                   62.53 ± 0.42                   53.51                         56.89 ± 0.86       56.53 ± 1.07
 S05                           75.16                        75.53 ± 0.18                   75.81 ± 0.19                   68.08                         67.79 ± 0.13       69.37 ± 1.48
 S06                           78.59                        72.50 ± 3.80                   74.45 ± 4.54                   75.59                         73.48 ± 1.85       70.98 ± 3.45
 S07                           66.88                        67.47 ± 2.21                   66.68 ± 1.27                   60.09                         61.98 ± 1.39       60.85 ± 2.06
 S08                           73.70                        74.21 ± 0.17                   73.54 ± 0.95                   71.73                         71.53 ± 0.38       71.54 ± 0.54
 S09                           70.14                        70.78 ± 1.05                   70.92 ± 0.34                   68.16                         68.07 ± 0.62       70.18 ± 1.06
 S10                           60.20                        62.91 ± 2.55                   62.30 ± 0.96                   57.24                         57.70 ± 0.45       58.70 ± 1.58
 S11                           52.59                        54.51 ± 1.91                   52.19 ± 0.41                   48.40                         48.46 ± 2.52       49.43 ± 0.70
 S12                           77.13                        73.92 ± 3.52                   76.62 ± 1.93                   67.40                         67.62 ± 0.73       68.33 ± 1.66
 S13                           81.90                        79.10 ± 2.70                   80.94 ± 2.14                   68.14                         67.80 ± 0.27       69.12 ± 1.13
 S14                           75.52                        72.23 ± 2.56                   74.29 ± 3.22                   69.74                         69.16 ± 1.88       70.24 ± 1.16
HRv,rl and HRv,hf (mean ± standard deviation) are calculated from the m × n SCG grids in the right-to-left and head-to-foot directions, respectively.




calculated from the SCG signal at the ith row and jth column of the m × n                               −0.02 ± 3.78 bpm). Our results suggested that the HR estimated from the
SCG grid (where i ∈ {1, …, m} and j ∈ {1, …, n}). Figure 5b shows the ϵi,j                              head-to-foot vibrations had a slightly higher agreement with the gold-
estimated from the signals in the right-to-left and head-to-foot SCG grids.                             standard HR compared to the estimations from the right-to-left SCG grids.
The more green represents the higher accuracy ϵ, the more red represents                                In addition, while right-to-left vibrations underestimated the HR (bias > 0),
the lower accuracy, and the white color represents an accuracy of 80%. These                            the head-to-foot vibrations overestimated it (bias < 0).
color maps demonstrate that our adaptive algorithm accurately determined                                       After assessing the accuracy of estimated HRs at different chest loca-
HR from most of the locations in the SCG grids. In most cases, ϵ was larger                             tions, this data was analyzed to identify the best inter-subject locations for
than 90% which is shown with different shades of green. The lowest accu-                                accurate measurement of vision-based HR. First, we calculated the mean HR
                                                                                                                                   i;j
racy was obtained from two adjacent locations in the head-to-foot SCG grid                              estimation accuracy
                                                                                                                     i;j     P i;jϵm for each location (i,j) across the data from all 14
of Subject 6 recorded during breath-hold at the end of exhalation (ϵ5,3 = 78%,                          subjects: ϵm ¼ s ϵ =N s , where the index of summation s and Ns are the
ϵ5,4 = 79.5%). Agreement between HRv and HRg was determined using                                       subjects and number of subjects, respectively. These results are presented in
Bland–Altman and Pearson correlation analysis. Figure 5c shows these                                    Fig. 5d maps. A dark blue refers to a higher ϵm, while a white color shows an
results for HRs extracted from right-to-left and head-to-foot SCG grids. The                            ϵm of 90%. Next, for each location, we calculated the percentage of the
top rows in the gray and green boxes illustrate the agreement of the HR                                 subjects whose HR estimation accuracy was larger than 95% (N95%). This
estimations obtained from all the locations in the SCG grids (i.e., all stickers)                       was done separately for the SCG-based HRs derived from the vibration
with the corresponding HRg. The bottom   Prow P shows the agreement between                             signals in right-to-left and head-to-foot directions and during breath-hold at
the average HRv for every subject (¼ m      i¼1
                                                  n
                                                  j¼1 HRv =ðm × nÞ) and the
                                                         i;j
                                                                                                        the end of exhalation and inhalation, i.e., four different data sets. These N95%
HRg. These average HRv values and their corresponding HRg are also listed                               values are reported as white numbers on Fig. 5d maps. Subsequently, an
in Table 3. The bias or mean difference between the HRv and HRg ranged                                  accuracy index γ was calculated for each location in every data set as
                                                                                                                 i;j     i;j
from −0.15 to 0.15 bpm. HRs estimated from the head-to-foot chest                                       γi;j ¼ ϵm × N 95% =100. To determine which data set leads to a more accurate
vibrations had the narrowest 95% conﬁdence interval of ( − 3.63, 3.34) bpm.                             HR estimation,
                                                                                                              P Pn wei;jcalculated an average accuracy index for every data set as
The correlation coefﬁcient between HRv and HRg was 0.96–0.99 (p < 0.001)                                γ¼ m     i¼1     j¼1 γ =ðm × nÞ. The average index γ was larger for head-to-
for different conditions. The Bland–Altman and correlation plots in the                                 foot grids compared to the right-to-left grids: γhf ;ex ¼ 90:66%, γhf ;in ¼
right panel of Fig. 5c were generated using all data, i.e., right-to-left and                           82:09% vs. γrl;ex ¼ 75:81%, γrl;in ¼ 87:37%, where γrl,ex and γhf,ex denote
head-to-foot vibrations during breath-holds both after inhalation and                                   the accuracy indices for the HRs derived from the right-to-left and head-to-
exhalation. This collective analysis of the data also suggests that our ECG-                            foot SCG grids during breath-hold at the end of exhalation, and γrl,in and
independent HR estimation algorithm had high accuracy (bias ± 1.96 SD =                                 γhf,in are similar accuracy indices calculated from the data recorded during


npj Cardiovascular Health | (2025)2:1                                                                                                                                                        7
https://doi.org/10.1038/s44325-024-00034-6                                                                                                               Article

breath-hold at the end of inhalation. Finally, to determine the best inter-        the manubrium of the subjects. Figure 6e shows the normalized MSD
subject chest location for HR estimation, an accuracy index Γi,j was calcu-        (NMSD) between the SCG signals and the reference signal. Overall, the
lated for every chest location (i,j) by combining the indices calculated for the   NMSD increased with the distance from the measurement location to the
                                          i;j     i;j
two head-to-foot data sets as i;j ¼ ðγhf ;ex þ γhf ;in Þ=2. Figure 5e shows the    manubrium. Speciﬁcally, the NMSD showed a greater magnitude, i.e.,
accuracy indices for the chest region of interest in this study. This map aids     higher signal variations, in the lower rows of the right-to-left grids. Con-
in identifying the optimal location on the chest surface for HR measurement        versely, in the head-to-foot grids, larger NMSD values were observed in the
using our proposed vision-based method. The areas highlighted in blue              lateral columns. These ﬁndings also demonstrate the inter-subject varia-
indicate regions of the highest accuracy. These results suggest that vision-       bility of the SCG variations.
based HR estimated from the chest regions enclosed by the midclavicular
lines, sternal angle, and the ﬁfth rib had the highest accuracy index (Γ > 90%     Discussion
and γhf,ex > 98%). These regions are shown by black dashed line in the Γ and       In this work, we established the feasibility of a novel multichannel SCG
γhf,ex maps of Fig. 5e. In this region, the estimated HRv from head-to-foot        acquisition pipeline by extracting SCG signals from chest videos recorded by
vibrations during breath-hold at the end of inhalation and exhalation col-         ordinary smartphones. This work builds on our earlier work in which we
lectively had a bias of −0.17 bpm (1.96 SD: 2.71 bpm) and correlation              validated our method by comparing the vision-based SCG signals with the
coefﬁcient of 0.99. Also, the estimated HR from the head-to-foot vibration at      gold-standard signals recorded by industry-grade accelerometers attached
the end of exhalation had a bias ±1.96 SD of 0.04 ± 2.14 bpm.                      to the chest skin25. The results of this work showed that right-to-left and
                                                                                   head-to-foot SCG signals vary in a reproducible, cyclical nature during the
SCG spatial variations                                                             cardiac cycle. Given the continuous, complex movement of the heart, SCG
The established inter- and intra-subject variability of SCG signals have been      signals are inﬂuenced by various mechanical factors4,5. For instance, the
extensively documented in previous studies4,5,31. Our innovative multi-            movements of the heart are not only the events of the cardiac cycle such as
channel SCG acquisition method presents a practical and cost-efﬁcient              the opening and closure of the cardiac valves, but also rotational movements
means to explore spatial variations in SCG. Illustrated in Fig. 6a, b are          caused by the shortening and twisting of the spirally arranged muscle ﬁbers
examples of SCG grids extracted from chest videos. The presented results           of the ventricles. Other thoracic vibrations may be caused by cardiovascular
showcase only the ensemble averages of the SCG segments. These ﬁndings             activities outside the heart, such as the ﬁlling and contraction of the aorta
portray the dynamic nature of SCG signals as measurement locations                 during systole and diastole. But what events in the cardiac cycle or blood
progress downward from the upper region of the chest. Focusing on the              ﬂow within the chest most contribute to these chest surface vibrations? To
right-to-left vibrations, taking the sixth column (c6) as an example, the SCG      interpret the SCG signals, we investigated their correlation with ECG signals
peak located at the end of the darker segment of the signal shifted leftward       and thus events of the cardiac cycle. Another key to interpreting the SCG
when moving from the ﬁrst row to the sixth row. Also, the SCG peak in the          events in this study is the relative magnitudes of the vibrations as detected by
middle of the cyan segment in the initial row gradually shifted towards the        SCG in the lateral (i.e., right-to-left) and longitudinal (i.e., head-to-foot)
end of the cyan segment by the sixth row. These two changes led to a wider         directions.
valley between these two peaks in the cyan segment. Similar intra-subject                The events of the cardiac cycle and their correlation with ECG
variability was observed in the signals when the measurement location on           waveforms were ﬁrst described by Wiggers in the early twentieth
the chest moved laterally. Other examples of intra-subject SCG variations          century32. For this study, ECG tracings were simultaneously recorded with
are depicted in Fig. 6c, including variability in the timing, magnitude, and       the chest videos. Thus, SCG signals obtained from the chest videos can be
number of signal features in a particular period of the cardiac cycle. For         interpreted, in part, by their correlation with known events in the cardiac
example, in the green magniﬁed inset, the signal in the ﬁrst column                cycle as determined from corresponding ECG deﬂections. SCG, like
exhibited two local maxima, whereas the signal in the sixth column had only        echocardiogram, ECG, or other cardiac investigation techniques, may
a single maximum.                                                                  provide both intrapersonal information over time (such as information
      To evaluate the intra-subject variability across all subjects, we com-       about the progression of heart failure in an individual patient)13,33 and
pared signals extracted from the second to the sixth rows (r2–r6) of the SCG       interpersonal information that can be generalized across patients. For
grids with the signal from the ﬁrst row (r1) of the corresponding column.          participants in this study, there were similar SCG patterns detected at the
The mean squared difference (MSD) of these signals is depicted in the top          same time in the cardiac cycle across subjects. For example, a moderate
panel of Fig. 6d (row-wise comparison). The construction of this plot              lateral chest vibration was observed toward the end of the ECG PQ
involved aggregating data from all subjects. For both the right-to-left and        interval in most of the subjects (blue maps between P and Q in Fig. 4a and
head-to-foot SCG grids, the MSD between r2 and r1 was the smallest. As one         Supplementary Fig. 16a). These lateral vibrations are more intense during
moved vertically from r2 to r6, the MSD progressively increased, with r6           the breath-hold at the end of inhalation. To interpret these events, a brief
compared to r1 exhibiting the highest MSD. These results highlighted a             review of the ECG timing and intervals is helpful. The cardiac cycle begins
greater signal variability in the right-to-left vibrations compared to the head-   with the ﬁring of the sinus node that results in the ﬁrst ECG deﬂection
to-foot vibrations. Speciﬁcally, for the right-to-left grids, the median MSD       known as the P wave. The P wave represents the right and left atrial
escalated from 0.03 (r2 vs r1) to 0.35 (r6 vs r1), while for the head-to-foot      contraction and ejection of the blood into the respective ventricles. The
grids, it only shifted from 0.02 to 0.11. Moreover, in the right-to-left grids,    subsequent isoelectric PQ time interval provides enough time for the
the interquartile range expanded from 0.02 (r2 vs r1) to 0.22 (r6 vs r1),          ventricles to ﬁll with blood. Both actions, atrial contraction and blood
whereas in the head-to-foot grids, the increase was more modest, rising from       ﬂow, cause vibrations on the chest wall. The direction of the blood ﬂow is
0.02 to 0.09.                                                                      at a shallow angle from top right to bottom left. This can be observed as the
      Furthermore, a column-wise analysis was performed to evaluate signal         blue maps between P and Q in the lateral vibrations.
variations as the measurement location moved farther from the heart,                     As another example, the head-to-foot SCG maps of the majority of the
speciﬁcally toward the right side of the chest. This comparison involved           subjects in Fig. 4b had a large magnitude toward the foot direction (i.e., red
calculating the MSD between the signals and their respective counterparts in       color) during the ECG QRS complex. The QRS deﬂection depicts the
the sixth column (c6). As illustrated in the lower panel of Fig. 6d, the results   electrical wavefront propagation that captures and depolarizes both ven-
indicated a greater signal variability in the right-to-left SCG grids compared     tricles. During this period, ventricles contract and generate pressure to close
to the head-to-foot vibrations.                                                    the mitral and tricuspid valves and open the aortic and pulmonary valves.
      In addition to these row-wise and column-wise comparisons, each              This period is known as the isovolumic contraction (the ECG RS segment).
SCG grid’s signals were also compared with a reference SCG signal extracted        Vibratory events during this segment involve muscle contraction and valve
from the sticker(s) situated at the top-middle, approximately positioned on        opening and closure.


npj Cardiovascular Health | (2025)2:1                                                                                                                            8
https://doi.org/10.1038/s44325-024-00034-6                                                                                                                                                                                                                                                                                    Article

       a         Right-to-left chest vibration variations (Subject 3)                                                                                                             b               Head-to-foot chest vibration variations (Subject 3)
                  c1           c2         c3           c4         c5        c6                                                                                                                    c1                   c2                       c3                   c4                       c5                       c6
            11            12         13           14         15        16                                                                                                               11                     12                     13                   14                       15                       16
       r1                                                                                                    c1 c2 c3 c4 c5 c6                                                    r1
                                                                                                             11 12 13 14 15 16
       r2 21                                                                                            r1                                                                        r2 21
            31                                                                                               21 22 23 24 25 26                                                          31
       r3                                                                                               r2                                                                        r3
                                                                                                             31 32 33 34 35 36




                                                                                                                                  ~15 cm
            41                                                                                          r3                                                                              41
       r4                                                                                                    41 42 43 44 45 46                                                    r4
            51                                                                                          r4                                                                              51
       r5                                                                                                    51 52 53 54 55 56                                                    r5
            61                                                                                          r5                                                                              61
       r6                                                                                                    61 62 63 64 65 66                                                    r6
                                                                                                        r6

                                                                                                                  ~15 cm


       c         Intra-subject variation details (Subject 3)                                                                                  d                              Intra-subject variations (all subjects)
                                Right-to-left                                                                                                                                                          Right-to-left                                                                Head-to-foot
                                                      Row 1 2 3 4 5 6             Head-to-foot   Col 1 2 3 4 5 6                                                            1.5
                                                                                                                                                                                                                                 Row-wise comparison




                                                                                                                                                  Mean squared difference
                                c3                                                r2
                                                                                                                                                                                                                                                                outliers
                                                                                                                                                                              1                                                                                 max
                                                                                                                                                                                                                                                                3rd quartile
                                                                                                                                                                                                                                                                median
                                                                                                                                                                            0.5                                                                                 1st quartile
                                                                                                                                                                                                                                                                min
                                                                                                                       1 peak
                                c4                                                r3
                 Timing of                                                                                                                                                   0
                 features                                                                                                                                                               r1           r1           r1             r1             r1                   r1             r1             r1             r1           r   1
                                                                                                                                                                                   vs             vs           vs           vs             vs                   vs             vs             vs             vs             vs
                                                                                                                                                                              r2             r3           r4           r5             r6                   r2             r3             r4             r5             r6
                                                                                                                                  2 peaks                                   1.5
                                                                                                                                                                                                                             Column-wise comparison




                                                                                                                                                  Mean squared difference
                 Amplitude
                  variation
                                c5                                                r4                                                                                          1
                                                                                                                        Number of
                                                                                                                       local peaks
                                                                                                                                                                            0.5



                                                                                                                                                                             0
                                                                                                                                                                                        c6           c6 s c6 s c6 s c6                                               c6             c6             c6             c6             c6
                                                                                                                                                                                   vs             vs      v    v    v                                           vs             vs             vs             vs             vs
                                                                                                    normalized mean                                                           c5             c4        c3   c2   c1                                        c5             c4             c3             c2             c1
       e         Inter- and intra-subject variations                    Reference                  squared difference
                                                                          signal
                                                                                                  0                     1
      Right-to-left SCG during breath-hold at the end of exhalation                                                      Right-to-left SCG during breath-hold at the end of inhalation
          S01          S02         S03          S04         S05                          S06          S07                    S01          S02         S03          S04         S05                                                                                              S06                               S07




            S08                S09              S10          S11            S12          S13          S14                   S08             S09                                        S10                          S11                              S12                        S13                               S14




      Head-to-foot SCG during breath-hold at the end of exhalation                                                      Head-to-foot SCG during breath-hold at the end of inhalation
         S01         S02          S03          S04         S05                           S06          S07                  S01         S02         S03          S04          S05                                                                                                S06                               S07




            S08                S09              S10          S11            S12          S13          S14                   S08             S09                                        S10                          S11                              S12                        S13                               S14




Fig. 6 | SCG spatial variation on the chest. a, b Ensemble averages of the right-to-                                 row (r1) of the SCG grid generated using the data from all subjects, collectively;
left and head-to-foot SCG signals extracted from Subject 3's video recorded during                                   (bottom panel) Mean squared difference between the signals in the ﬁrst, second,
breath-hold at the end of exhalation. c Examples of intra-subject variations include                                 third, fourth, and ﬁfth columns (c1–c5) and the corresponding signals in the sixth
variations in the amplitude, timing, and number of the signal features, e.g., signal                                 column (c6) of the SCG grid. e Normalized mean squared difference between the
peaks. d (top panel) Mean squared difference between the signals in the second,                                      signals in the SCG grid and a referenced signal extracted from the sticker(s) on the
third, fourth, ﬁfth, and sixth (r2–r6) rows and the corresponding signals in the ﬁrst                                manubrium, i.e., the top-middle sticker(s).


     The most consistent and dramatic example of similar intersubject                                                wave and until the peak of the T wave. Events in this part of the cardiac cycle
ﬁndings was noted in the ECG cycle near the beginning of the ST segment,                                             include reduced ejection into the aorta and pulmonary artery. It is note-
reaching a maximum intensity near the segment of the ECG known as the                                                worthy that the direction of blood ﬂow undergoes a shift as it enters the
“J-point” (ST1 in Fig. 4). Near the ECG J-point, for all subjects, the mag-                                          descending aorta from the aortic arch, following its entry into the ascending
nitude of the SCG signal was greatest in the longitudinal orientation, moving                                        aorta. This directional change contributes to the observable alteration in the
towards the head (blue maps in Fig. 4b). This point in the cardiac cycle                                             head-to-foot chest vibrations between the S and T waves, as depicted in
temporally relates to events including aortic valve opening and rapid ejec-                                          Fig. 4b, where the color transition from blue to red maps indicates this
tion of blood from the left ventricle into the ascending aorta and from the                                          substantial variation.
right ventricle into the pulmonary artery. The direction of the blood ﬂow is                                               In addition to intersubject consistency, SCG can provide subject-
from the bottom left to top right at a steep angle. Also, ventricular pressure                                       speciﬁc information, as demonstrated by Fig. 3 for a sample subject. In
reaches their near-maximum values at the end of the ST segment. Another                                              addition to the large amplitude vibration mentioned above that occurred for
intersubject SCG consistency was noted during the rising inﬂection of the T                                          all subjects and can also be demonstrated in the video, the video provides


npj Cardiovascular Health | (2025)2:1                                                                                                                                                                                                                                                                                                  9
https://doi.org/10.1038/s44325-024-00034-6                                                                                                                Article

additional information that likely corresponds to other key events in the          Importantly, multichannel SCG maps would be analyzed by the patient’s
cardiac cycle. Furthermore, SCG signals can provide insights into various          smartphone so that unprocessed chest videos (large data ﬁles) would not
cardiac events based on the orientation of the heart with respect to the SCG       require transmission from the patient’s smartphone to a central processing
measurement locations and directions, i.e., right-to-left or head-to-foot. The     facility.
heart lies diagonally in the thoracic cavity with the base pointing superiorly           Our method demonstrated a robust correlation coefﬁcient exceeding
and posteriorly towards the right shoulder and the apex pointing down-             0.98 with HR, positioning it as an attractive widely-accessible alternative for
ward, to the left, and slightly anteriorly. In the coronal view, the anatomical    HR monitoring. This promising correlation suggests potential applications
axis of the heart lies roughly 35 ± 10° relative to the horizontal axis of the     in diagnosing tachycardia-related issues, particularly in patients experien-
body34,35. Thus, vibrations generated by mechanical activities of the heart        cing palpitations. However, this high correlation was observed in healthy
that are aligned with the axis of the heart, such as the closure of the atrio-     subjects exhibiting sinus rhythm. In cases of patients with atrial ﬁbrillation
ventricular valves, would be expected to generate simultaneous longitudinal        and varying myocardial contraction strength, it is conceivable that the HR
and lateral SCG amplitudes. In contrast, mechanical activities that are more       correlation might be weaker. On the other hand, patients with supraven-
vertically oriented, such as the closure of the aortic valve or ﬂow into the       tricular reentry tachycardia will have a consistent regular myocardial con-
aorta, would be expected to generate minimal lateral vibrations but rather         traction that should lead to stable chest motion. This stability can be
primarily vertical vibrations. For example, at 14–15 s in Fig. 3, the large        accurately detected and utilized to calculate HR reliably in such cases. The
amplitude signal mentioned above that occurs at roughly the ECG R peak is          implications of our method may therefore vary depending on the cardiac
likely sensed with movements toward the head and with concomitant                  conditions under consideration.
rightward deﬂection in the lateral chest locations, as might be expected for             With a multichannel SCG system, it may be possible to evaluate left and
vibrations proceeding along the anatomical coronal axis of the heart. This         right ventricular function. Deriving the heart rate and ventricular stroke
SCG pattern is likely caused by the closure of the atrioventricular valves,        volumes would be particularly helpful for non-invasively estimating cardiac
which is consistent with the information derived from both temporal                output. Serial measurements of cardiac output that are made as medications
relationship within the cardiac cycle as determined by ECG and the rela-           are changed represent an important advance over current practice. More-
tively large amplitude chest vibrations in the lateral and longitudinal            over, SCG recordings could diminish the frequency of outpatient encoun-
directions. At 26–28 s, blood ejection into the ascending aorta and blood          ters that physicians currently require to monitor the effects of changes to a
ﬂow into the descending aorta generate a large amplitude signal in the head-       patient’s therapeutic regimen.
to-foot SCG maps. Here, a large amplitude SCG component is measured                      While our current vision-based multichannel SCG method provides
toward the feet, while there are relatively low amplitude signals in the lateral   valuable insights into the patterns of the right-to-left and head-to-foot chest
directions, suggestive of anatomical structures more vertically oriented.          vibrations, it is unable to measure the dorsoventral component of the SCG
These SCG patterns were also observed for other subjects and are shown             signals, which is widely used and referred to in the literature5. This limitation
with the mostly red maps in Fig. 4b around ST2-T location. These SCG               arises from the fact that RGB video cameras can only capture 2D dis-
ﬂuctuations and those around the ECG J-point are the largest amplitude             placement information of the stickers in the chest plane. In the future, we
signals noted across subjects, which correspond to the opening of the aortic       plan to explore potential solutions to measure dorsoventral SCG using our
valve and rapid ejection phase. Another signiﬁcant SCG ﬁnding in Fig. 3            method. In addition, the proposed vision-based method may be used to
occurs at 10–12 s, with both relatively large magnitude leftward and inferior      calculate gyrocardiograms (GCGs), i.e., the angular velocity of the thorax
vibrations noted towards the beginning of the ECG QR segment. Thus, the            associated with cardiovascular activities, using the axial displacements in the
SCG likely captured the atrial contraction concluding with the mitral valve        right-to-left and head-to-foot directions. Future studies may evaluate the
closure, which would be expected to proceed diagonally downward in a               effectiveness of this method by comparing the vision-based GCG signals
right-to-left pattern, and this is indeed demonstrated by the detected             with those obtained by gold-standard sensors. Moreover, Fig. 4b demon-
vibrations. These ﬁndings suggest that a multichannel SCG approach can             strated the intersubject similarity of SCG patterns in speciﬁc time periods of
provide information about cardiovascular events based on the orientation of        a cardiac cycle of an ECG waveform. Future studies may employ gold-
different parts of the cardiovascular system.                                      standard imaging modalities, such as echocardiography, to pinpoint what
      The fact that aortic valve dynamics could be tracked based on the chest      exact cardiac events occur in these periods. This will also pave the way for the
vibration maps in this study can open the door for developing a non-               extraction of other important cardiac parameters and time intervals such as
invasive method for diagnosing valvular heart conditions. For example, in          the stroke volume, pre-ejection period, left ventricular ejection time, and
patients with aortic regurgitation, aortic valve closure is delayed while in       electrotechnical systole.
patients with aortic stenosis, the valve opening is delayed due to the nar-              Finally, in this study, our method was tested on 17 healthy individuals,
rowing or stenosis. Hence, further analysis of relationships between SCG           with data from 14 subjects used to develop the vision-based algorithm and
and ECG may focus on the correlation between these vibration maps and              data from the remaining subjects employed for training and testing deep
valvular diseases. In addition, such analysis may allow serial monitoring of       learning methods. While this provides a solid foundation for evaluating the
cardiac parameters such as QT intervals on the ECG, solely based on the            feasibility of our approach, the study was limited to individuals without
proposed video-based method. Such information is potentially useful for            previous CVDs, which restricts the immediate generalizability to broader
monitoring the QT-prolonging effects of drugs that are prescribed in clinic.       populations, especially those with varying cardiac conditions. Furthermore,
QT prolongation can be progressive over days and result in vulnerability to        since our method employs a template tracking approach to determine
fatal arrhythmias. In addition, correlations between SCG, ECG, and echo-           displacement, its accuracy may be affected by the distance between the
cardiographic data can potentially lead to SCG-based methods to monitor            camera and the chest. Greater distances can reduce the resolution and detail
valve closure and valve insufﬁciency. Gallop rhythms due to third and              of the stickers, leading to less precise tracking. The camera should ideally be
fourth heart sounds are clues to worsening heart failure. Similarly, the           positioned perpendicular to the chest surface, as an angled view can intro-
appearance of SGR signals due to mitral or tricuspid valve regurgitation,          duce interference between signals in different directions. Additionally,
whether by comparison to other patients or on serial SCGs from an indi-            variations in lighting and smartphone models can inﬂuence the general-
vidual patient, could be used together with other data (e.g., daily weights or     izability of our results. Future studies will be essential to validate the
pulmonary artery pressure measurements from an implanted CardioMEMS                approach on more diverse populations in terms of age, body composition,
HF SystemTM) to optimize out-patient management. The non-invasive and              and underlying cardiovascular conditions, as well as to investigate the
low-cost features of the proposed SCG system are attractive for future             impact of environmental factors on generalizability.
developments, whether the system is used as a standalone method or in                    In summary, we presented a cost-effective method for multichannel
conjunction with other monitoring systems in the outpatient environment.           SCG acquisition. Utilizing computer vision and deep learning, we developed


npj Cardiovascular Health | (2025)2:1                                                                                                                            10
https://doi.org/10.1038/s44325-024-00034-6                                                                                                                  Article

a novel solution for extracting SCG grids from the chest videos recorded by       image. In this study, the templates were deﬁned by the bounding boxes of
ordinary smartphone cameras and found potential correlations between              the stickers in the ﬁrst frame determined by the object detector.
these grids and important cardiac events such as cardiac valve dynamics and             Assume that a total of K stickers were attached to the subject’s chest and
blood ﬂow ejection into the aorta. Furthermore, we developed and tested a         were deﬁned as qr k ¼ ððxtk ; ytk Þ; ðwk ; hk ÞÞ, where ðxtk ; ytk Þ was the top-left
deep-learning model to increase the resolution of the multichannel SCG            corner and (wk, hk) was the width and height of the kth sticker (k ∈ {1, …,
grids, providing a more detailed view of the cardiovascular-induced chest         K}). These K stickers were eventually mapped into a m × n grid based on
vibrations. Our pipeline also included an innovative ECG-independent              their respective position on the chest. Now assume that all K stickers were
algorithm for heart rate detection from these vision-based SCG signals. The       correctly detected in the ﬁrst frame, i.e., at t = 0, by the object detector. Let
ﬁndings of this study highlighted the potential of our approach in creating       T = (T1, …, TK) be the set of K templates as deﬁned by the bounding boxes of
an affordable and accessible cardiac monitor leveraging the wide availability     the stickers, with the size of Tk being wk × hk. For each template, the template
of smartphones.                                                                   tracking algorithm then involved sliding a window, sized according to the
                                                                                  template, over the entire video frame. It then calculated the similarity
Methods                                                                           between the template and each region of the frame, identifying the region
Multichannel SCG from chest videos                                                with the highest similarity index.
Target area detection: In this study, we afﬁxed a grid of stickers patterned            Searching for K stickers in a high-resolution image is computationally
with QR codes to the chest surface of the subjects. The use of stickers was       expensive, particularly when every template is slid over the entire image.
beneﬁcial because it provided the intensity variation needed for the target       Given that the videos were captured under controlled conditions with
tracking model to reliably track subtle chest motions36. These patterns           minimal chest movements, we assumed the stickers had only subtle dis-
provided distinct features to track throughout the video frames, facilitating     placements, mainly due to the cardiovascular-induced chest vibrations.
the extraction of sticker displacements and SCG signals. The ﬁrst step in our     Therefore, to reduce the computational cost, we deﬁned a region, slightly
pipeline for capturing multichannel SCG involved the detection and loca-          larger than the template in the ﬁrst frame, as the search region to locate the
lization of these stickers in the initial frame of the recorded videos. To        template in subsequent frames. Let I(x, t) be the video frame at time t, where
accomplish this, we utilized YOLOv726, a single-stage real-time deep              x = (x, y) contained the pixel coordinates. Let assume Ik(x, t) was the search
learning-based object detection algorithm to process the ﬁrst frame of the        region of size Wk × Hk for the corresponding template Tk at time t. For each
video and output the detected stickers along with their bounding boxes.           template Tk, we slid a window with the size of Tk over Ik(x, t) and measured
YOLOv7 incorporates various techniques, such as extended efﬁcient layer           the similarity between Tk and the overlapped region on the Ik(x, t). The
aggregation network, model scaling, and trainable bag-of-freebies, to             similarity was determined using the normalized cross-correlation coefﬁ-
enhance its performance compared to its predecessors. YOLOv7 was                  cient, ρ. By identifying the sliding window position with the highest simi-
trained on QR codes using a custom-built labeled dataset comprising 10,713        larity score, we found the best match for every template Tk in every video
images. This dataset was a combination of an online dataset37 and a dataset       frame, indicating the object’s location in that video frame. This process
of annotated QR codes from chest videos of three additional subjects (S15,        enabled tracking the motion of every sticker throughout the video sequence.
S16, and S17). Similar to the main 14 subjects, we also attached a grid of              SCG calculation: The template matching algorithm provides the
stickers to the chest of these subjects and videotaped their chest vibrations.    object’s position with pixel-level precision. However, the exact position of
This additional data ensured that the model learns from a diverse range of        the stickers in each frame may involve fractional pixel values. Therefore, a
QR code images, including both publicly available data and speciﬁc samples        sub-pixel registration technique was used to further enhance the accuracy of
captured during our data acquisition process. Since the stickers were placed      our sticker tracking. For this purpose, a quadratic polynomial surface was
close to each other on the chest in our experiments, there were instances         ﬁtted to the intensity values within a 3 × 3 pixel region centered around the
when the object detection model detected the boundary regions of two              pixel with the maximum ρ (Fig. 1c). It is worth noting that while using a
adjacent stickers as a QR code. To avoid these misdetections, we deﬁned an        larger region for curve ﬁtting may yield more accurate estimations, it
additional class by annotating the boundary regions of the two adjacent QR        increases the computational cost. The quadratic surface equation resulting
codes. Consequently, the model was trained on two classes: the QR codes           from the ﬁtting of these nine points can be expressed as f(x,
and the boundary regions of two adjacent QR codes. For the training pro-          y) = a0 + a1x + a2y + a3x2 + a4xy + a5y2, where a0, …, a5 represent the six
cess, the model was initialized from a pre-trained model that was previously      unknown constant coefﬁcients of the quadratic surface. To estimate these
trained on the COCO dataset. The training was conducted for 100 epochs,           constants, a pseudo-inverse computation was performed after substituting
completed in 7.14 h, using a batch size of 32 and an image size of 640 × 640      the nine points into the quadratic surface equation as


                   2                                         3    2                                                                        3
                       f ð1; 1Þ     f ð0; 1Þ     f ð1; 1Þ          ρðxmax  1; ymax þ 1Þ ρðxmax ; ymax þ 1Þ         ρðxmax þ 1; ymax þ 1Þ
                   6                                        7     6                                                                        7
                   4 f ð1; 0Þ        f ð0; 0Þ     f ð1; 0Þ 5 ¼   4 ρðxmax  1; ymax Þ      ρðxmax ; ymax Þ            ρðxmax þ 1; ymax Þ 5                        ð1Þ
                     f ð1; 1Þ     f ð0; 1Þ    f ð1; 1Þ          ρðxmax  1; ymax  1Þ ρðxmax ; ymax  1Þ         ρðxmax þ 1; ymax  1Þ


pixels. The Adam optimizer was used with an initial learning rate,                where (xmax, ymax) are the coordinates of the maximum ρ. Once the coef-
momentum, and weight decay of 0.01, 0.937, and 0.0005, respectively.              ﬁcients a0, …, a5 were obtained, the extreme point of the quadratic ﬁtting
      Template matching: Once the initial locations of the stickers in the ﬁrst   surface was determined using ∂f(x, y)/∂x = 0, and ∂f(x, y)/∂y = 0 as
frame of the video were identiﬁed by the object detector, template matching       xsub ¼ ð2a1 a5  a2 a4 Þ=ða24  4a3 a5 Þ,      and     ysub ¼ ð2a2 a3  a1 a4 Þ=
was employed to track the motion of each sticker across subsequent video          ða24  4a3 a5 Þ, where (xsub, ysub) represents the optimal sub-pixel position of
frames. The algorithm begins by deﬁning a template that captures the              the maximum ρ.
essential characteristics and appearance of the object. It then compares the            Upon applying the template matching algorithm and reﬁning the sub-
reference template with different regions of an image or frames in a video        pixel localization for each frame, we obtained the sub-pixel coordinates of
sequence. The goal is to ﬁnd the regions that most closely match the tem-         the upper-left corner of each sticker frame by frame. The relative dis-
plate, indicating the object’s presence and location. This is achieved by         placement of each detected sticker between the current frame I(x, t) and the
sliding the template over the image and determining the location with the         ﬁrst frame I(x, t0) in right-to-left and head-to-foot directions were calculated
                                                                                                     t                      t
highest similarity between the template and the overlapped region of the          as dxtk ¼ xtk  xk0 , and dytk ¼ ytk  yk0 , where dxtk and dytk represent the


npj Cardiovascular Health | (2025)2:1                                                                                                                               11
https://doi.org/10.1038/s44325-024-00034-6                                                                                                                   Article

displacements in the right-to-left and head-to-foot directions, respectively,           from the remaining three subjects (S15, S16, and S17). Each sample in the
                         t   t
for the kth sticker. ðxk0 ; yk0 Þ is the coordinates of the kth sticker in frame I(x,   datasets was constructed by considering SCG signals extracted from three
t0), while ðxk ; yk Þ represents the coordinates of the same sticker in frame I(x,
             t    t
                                                                                        adjacent stickers and their corresponding distance from a reference point
t). To calculate the acceleration (i.e., SCG signal) from the displacement              (Fig. 1e). To generate these datasets, two sliding windows of size 1 × 3 and
signal, we used the central difference method, which provides a balance                 3 × 1 were employed and successively slid horizontally and vertically across
between accuracy and noise sensitivity. In this method, the derivative is               the m × n sticker grid, allowing for the collection of every three adjacent SCG
calculated by considering the slope between neighboring data points on both             signals and their lateral and longitudinal distance from the reference point.
sides. The velocity and acceleration signals were calculated as v(t) = [d(t+1)          Within each window, the SCG signals from the ﬁrst and third stickers, and
−d(t−1)]/2. Δt, and SCG(t) = [v(t+1)−v(t−1)]/2. Δt, where d and v                       the distance information of all three stickers formed a sample input for the
represent the displacement and velocity, and Δt is the time step between data           training. The SCG signal from the middle sticker was designated as the
points.                                                                                 ground truth for the predicted signal at the midpoint between the ﬁrst and
      Cardiac cycle segmentation: Each subject’s ECG was recorded simul-                third stickers. To augment the dataset, we created three additional sets of
taneously with the chest videos. While the vision-based SCG signals were                SCG segments using the same length of 5000 sample points as described in
captured at 60 fps, the ECG signals were recorded at a sampling frequency of            the “Cardiac cycle segmentation” subsection, but starting from 2/4, 3/4, and
5000 Hz. Therefore, to align the SCG signals with the ECG signals, the                  the total of the average heart rate before each R wave, respectively. By
signals were resampled to 5000 Hz using linear interpolation. This process              repeating this generation process, we created a total of 82,514 samples in
also helped make a smoother SCG signal by reconstructing the missing                    each dataset based on the signals recorded from the ﬁrst 14 subjects during
features without losing information in either time or frequency. We then                the two breath-holding conditions. For the test set, which was taken from
applied a band-pass ﬁlter (1–30 Hz) to the SCG signals. To segment the SCG              the remaining three subjects, we used the same sliding window method but
signal into cardiac cycles, we followed a method similar to our previous                did not apply any data augmentation, resulting in a total of 1971 samples in
work25. Speciﬁcally, we deﬁned a window size based on the average heart rate            each dataset.
calculated from the ECG signal. The window started 1/4 of the average heart                   Network training and deploying: To interpolate the SCG signals, we
rate before each R wave. After segmenting the SCG signals, we further                   trained two separate models, one for each direction (right-to-left and head-
resampled each segment to a ﬁxed number of sample points (5000 points in                to-foot), with a maximum of 300 epochs. To mitigate overﬁtting, we
this study). This consistent segment length across all subjects ensured                 implemented early stopping to terminate training if the model’s perfor-
uniform input sizes for our CNN model.                                                  mance no longer improves on the validation set for a predeﬁned number of
                                                                                        epochs. To learn effectively, the model used the Adam optimizer with a
SCG grid resolution enhancement using CNN                                               starting learning rate of 0.001. This rate automatically decreased if the
After extracting SCG from each of the K stickers, we mapped these signals               validation performance stagnated for several epochs. This approach facili-
onto a m × n grid, corresponding to their speciﬁc positions on the chest.               tated convergence to a superior solution while avoiding convergence to local
Subsequently, we implemented a deep learning model composed of a 1D                     minima. A batch size of 128 was utilized, and the input size for the CNN was
CNN and a multilayer perceptron (MLP) network to enhance SCG grid                       set to 5000 × 2 (corresponding to the 2 SCG segments extracted from the
resolution to (2m−1) × (2n−1). The CNN model processed two SCG sig-                     ﬁrst and third stickers in each sample), while the MLP network had an input
nals derived from the m × n grid as input, whereas the MLP network utilized             size of 6 × 1 (corresponding to the lateral and longitudinal distances of the
the position information of stickers relative to a reference point (left nipple)        three stickers in each sample from the reference point).
as its input. Each of these models generated a feature vector. The two feature                The trained models were initially deployed to predict the SCG signal in
sets were then combined to predict the SCG at the midpoint between the two              the middle point (green circles in Fig. 1e) between each pair of horizontally
known signals. The architecture and data ﬂow of the model is illustrated in             or vertically adjacent stickers (red circles in Fig. 1e). However, during the
Fig. 1e–g.                                                                              ﬁrst phase of deployment, these models were unable to predict the signals
      Network architecture: The CNN model had ﬁve convolutional blocks.                 corresponding to the yellow circles in Fig. 1e. To predict the SCG signals at
The ﬁrst four blocks contained two Conv1D layers, each followed by batch                these locations, we utilized the same models, using the predicted signals
normalization and ReLU activation layers. The Conv1D layer applied 1D                   from the horizontal direction as input to predict the signals at the yellow
convolution operations to the input data, extracting relevant features and              circle.
capturing spatial patterns. The batch normalization layer normalized the
output of the Conv1D layer, aiding in stabilizing and accelerating the                  Heart rate calculation from chest videos
training process by reducing internal covariate shift38. The ReLU activation            Our HR estimation algorithm comprised two sequential steps, illustrated in
layer introduced non-linearity to the network. The kernel size, stride, and             Fig. 5.a. In the initial step, an approximate HR was estimated, while the
padding parameters for the ﬁrst convolutional blocks were set to 5, 1, and 2,           subsequent step reﬁned this estimation for greater accuracy. In the ﬁrst step,
respectively. For the rest of the convolutional blocks, these parameters were           each SCG signal in the right-to-left and head-to-foot m × n grids was ﬁrst
set to 3, 1, and 1. The last convolutional block contained one Conv1D layer             normalized and detrended. To smooth the signals and eliminate short-term
only followed by a ReLU activation layer and ﬂattening. Additionally, an                ﬂuctuations or noise, a moving average ﬁlter with a window size of 0.6 × fs
MLP network incorporated the lateral and longitudinal distance informa-                 was applied, where fs represents the sampling frequency. Subsequently, a
tion of each sticker from a reference point. It consisted of two fully con-             5th-order Butterworth bandpass ﬁlter (0.75–1.5 Hz) was used to obtain a
nected units, each comprising a linear transformation followed by a ReLU                waveform with the same periodicity as the HR from each SCG signal. The
activation layer. The outputs of the CNN and MLP networks were con-                     peaks of this waveform were then detected, considering a minimum peak
catenated and processed by a sequence of two fully connected layers. The                distance and minimum peak prominence of 60 × fs/HRθ and 0.2 × SDSCG,
ﬁrst one applied a linear transformation to the concatenated input, followed            respectively, where HRθ and SDSCG represent a maximum HR threshold and
by a ReLU activation layer, while the second layer was responsible for                  the standard deviation of the SCG signal. In this study, HRθ was set to
regressing and interpolating the output signal.                                         120 bpm. The instantaneous HR from each SCG signal was then calculated
      Dataset: After pre-processing and segmenting the data into cardiac                from the inter-peak intervals. Finally, the average HR was calculated from
cycles from all subjects, we created two datasets of SCG signals: one con-              the instantaneous HRs of all SCG signals.
sisting of the right-to-left SCG signals and the other using the head-to-foot                Note that the value of the minimum peak distance, i.e., 60 × fs/HRθ, was
signals. The dataset was divided into training, validation, and testing sets.           constant regardless of the SCG signal and subject’s cardiac cycle duration.
The training and validation data were created from the ﬁrst 14 subjects and             As a result, instances occurred where the algorithm either missed peaks or
randomly split into 90% and 10%, respectively. The test data were taken                 incorrectly identiﬁed additional peaks, leading to less accurate HR


npj Cardiovascular Health | (2025)2:1                                                                                                                               12
https://doi.org/10.1038/s44325-024-00034-6                                                                                                          Article

estimations. However, despite this limitation, our algorithm provided            10. Dehkordi, P. et al. Detecting coronary artery disease using rest
accurate HR estimations for the majority of signals in both right-to-left and        seismocardiography and gyrocardiography. Front. Physiol. 12,
head-to-foot SCG grids for each subject. Using this to the advantage of our          758727 (2021).
algorithm, in the second step of our algorithm, we utilized all the average      11. Salerno, D. M. & Zanetti, J. Seismocardiography for monitoring
HRs estimated in the ﬁrst step for each subject to improve the accuracy of the       changes in left ventricular function during ischemia. Chest 100,
peak detection. Speciﬁcally, the algorithm assessed the standard deviation of        991–993 (1991).
the average HRs derived from all SCG signals of each subject. In cases where     12. Hurnanen, T. et al. Automated detection of atrial ﬁbrillation based on
the standard deviation surpassed a predeﬁned threshold, indicating varia-            time–frequency analysis of seismocardiograms. IEEE J. Biomed.
bility in average HRs, the algorithm dynamically calculated a personalized           Health Inform. 21, 1233–1241 (2016).
minimum peak distance for that subject. This adaptive approach aimed to          13. Shandhi, M. M. H. et al. Estimation of changes in intracardiac
reﬁne peak detection, ultimately improving the precision of the                      hemodynamics using wearable seismocardiography and machine
estimated HR.                                                                        learning in patients with heart failure: a feasibility study. IEEE Trans.
      To determine the personalized minimum peak distance, the collection            Biomed. Eng. 69, 2443–2455 (2022).
of average HRs estimated from all the SCG signals in the right-to-left and       14. Koivisto, T. et al. Mechanocardiography in the detection of acute st
head-to-foot direction were clustered into two clusters using k-means                elevation myocardial infarction: the mechano-stemi study. Sensors
clustering. Assuming the majority of HRs estimated in the ﬁrst step were             22, 4384 (2022).
accurate, the larger cluster inherently provided a more reliable representa-     15. Zia, J., Kimball, J., Rolfes, C., Hahn, J.-O. & Inan, O. T. Enabling the
tion of the HR. To enhance the cluster’s integrity, we eliminated outliers by        assessment of trauma-induced hemorrhage via smart wearable
excluding average HRs outside the 95% conﬁdence interval of values within            systems. Sci. Adv. 6, eabb1708 (2020).
the larger cluster. We then calculated the mean of the remaining average         16. Khosrow-Khavar, F. Automatic and non-invasive delineation of the
HRs in the augmented cluster and added an offset value of 20 bpm to it. This         seismocardiogram signal for the estimation of cardiac time intervals
number (HRp) was used to calculate the personalized minimum peak dis-                with applications in diastolic timed vibration and early stage
tance as 60 × fs/HRp. Consequently, we recalculated all instantaneous HRs            hemorrhage detection (Simon Fraser University, 2016).
using this reﬁned minimum peak distance. Finally, outliers outside of the        17. Munck, K., Sørensen, K., Struijk, J. J. & Schmidt, S. E. Multichannel
95% conﬁdence interval were removed from the instantaneous HR to cal-                seismocardiography: an imaging modality for investigating heart
culate the average HR for every SCG signal in the right-to-left and head-to-         vibrations. Physiol. Meas. 41, 115001 (2020).
foot SCG grids.                                                                  18. Lin, W.-Y. et al. Identiﬁcation of location speciﬁc feature points in a
                                                                                     cardiac cycle using a novel seismocardiogram spectrum system. IEEE
Data availability                                                                    J. Biomed. Health Inform. 22, 442–449 (2016).
The data generated and analyzed during the current study are not publicly        19. Ashouri, H., Hersek, S. & Inan, O. T. Universal pre-ejection period
available due to the IRB requirements, but a part of the processed data may          estimation using seismocardiography: quantifying the effects of
be available from the corresponding author on a reasonable request.                  sensor placement and regression algorithms. IEEE Sens. J. 18,
                                                                                     1665–1674 (2017).
Received: 16 February 2024; Accepted: 25 October 2024;                           20. Mann, A. J., Gamage, P. T., Kakavand, B. & Taebi, A. Exploring the
                                                                                     impact of sensor location on seismocardiography-derived cardiac
                                                                                     time intervals. J. Eng. Sci. Med. Diagn. Therapy 7, 011007 (2023).
References                                                                       21. Azad, M. K. et al. Spatial distribution of seismocardiographic signals.
1.   Organization, W. H. Cardiovascular diseases (CVDs). https://www.                Biomed. Signal Process. Innov. App. 129–159, https://doi.org/10.
     who.int/news-room/fact-sheets/detail/cardiovascular-diseases-                   1007/978-3-030-67494-6_5 (2021).
     (cvds) (2021). Accessed: 11 October 2023.                                   22. Shirkovskiy, P. et al. Airborne ultrasound surface motion camera:
2.   Tsao, C. W. et al. Heart disease and stroke statistics-"2022 update: a          application to seismocardiography. Appl. Phys. Lett. 112, https://doi.
     report from the American heart association. Circulation 145,                    org/10.1063/1.5028348 (2018).
     e153–e639 (2022).                                                           23. Wu, H.-Y. et al. Eulerian video magniﬁcation for revealing subtle
3.   Zanetti, J. M. & Salerno, D. M. Seismocardiography: a technique for             changes in the world. ACM Trans. Graph. 31, 1–8 (2012).
     recording precordial acceleration. In Computer-Based Medical                24. Wadhwa, N., Rubinstein, M., Durand, F. & Freeman, W. T. Phase-
     Systems-Proceedings of the Fourth Annual IEEE Symposium, 4–5,                   based video motion processing. ACM Trans. Graph. 32, 1–10 (2013).
     https://doi.org/10.1109/CBMS.1991.128936 (IEEE Computer                     25. Rahman, M. M., Cook, J. & Taebi, A. Non-contact heart vibration
     Society, 1991).                                                                 measurement using computer vision-based seismocardiography.
4.   Inan, O. T. et al. Ballistocardiography and seismocardiography: a               Sci. Rep. 13, 11787 (2023).
     review of recent advances. IEEE J. Biomed. Health Inform. 19,               26. Wang, C.-Y., Bochkovskiy, A. & Liao, H.-Y. M. Yolov7: Trainable bag-
     1414–1427 (2014).                                                               of-freebies sets new state-of-the-art for real-time object detectors. In
5.   Taebi, A., Solar, B. E., Bomar, A. J., Sandler, R. H. & Mansy, H. A.            Proc. IEEE/CVF Conference on Computer Vision and Pattern
     Recent advances in seismocardiography. Vibration 2, 64–86 (2019).               Recognition, 7464–7475, https://doi.org/10.1109/CVPR52729.2023.
6.   Cook, J., Umar, M., Khalili, F. & Taebi, A. Body acoustics for the non-         00721 (2023).
     invasive diagnosis of medical conditions. Bioengineering 9, 149 (2022).     27. Brunelli, R. Template Matching Techniques in Computer Vision:
7.   Sørensen, K., Schmidt, S. E., Jensen, A. S., Søgaard, P. & Struijk, J. J.       Theory and Practice (Wiley Publishing, 2009).
     Deﬁnition of ﬁducial points in the normal seismocardiogram. Sci. Rep.       28. Xiong, B., Zhang, Q. & Baltazart, V. Analysis of quadratic surface ﬁtting
     8, 1–11 (2018).                                                                 for subpixel motion extraction from video images. In Proc. 2020 28th
8.   Ha, U., Assana, S. & Adib, F. Contactless seismocardiography via                European Signal Processing Conference (EUSIPCO), 695–699,
     deep learning radars. In Proc. 26th Annual International Conference             https://doi.org/10.23919/Eusipco47968.2020.9287872 (IEEE, 2021).
     on Mobile Computing and Networking, 1–14, https://doi.org/10.1145/          29. Pan, J. & Tompkins, W. J. A real-time qrs detection algorithm. IEEE
     3372224.3419982 (Association for Computing Machinery, 2020).                    Trans. Biomed. Eng. 230–236, https://doi.org/10.1109/TBME.1985.
9.   Taebi, A. & Mansy, H. A. Time-frequency distribution of                         325532 (1985).
     seismocardiographic signals: a comparative study. Bioengineering 4,         30. Sedghamiz, H. Matlab implementation of pan tompkins ecg qrs
     32 (2017).                                                                      detector. https://doi.org/10.13140/RG.2.2.14202.59841 (2014).


npj Cardiovascular Health | (2025)2:1                                                                                                                      13
https://doi.org/10.1038/s44325-024-00034-6                                                                                                              Article

31. Mann, A., Rahman, M. M., Vanga, V., Gamage, P. T. & Taebi, A.                 formal analysis and visualization, M.M.R., and A.T.; writing—original draft
    Variation of seismocardiogram-derived cardiac time intervals and              preparation, M.M.R. and A.T.; writing—review and editing, M.M.R., W.W.,
    heart rate variability metrics across the sternum. J. Med. Devices 18,        B.K., W.H., M.R.M., and A.T.; supervision, A.T.; project administration, A.T.
    https://doi.org/10.1115/1.4066368 (2024).
32. Wiggers, C. J. The electrocardiogram; its relation to cardiodynamic           Competing interests
    events. Arch. Internal Med. 20, 93–102 (1917).                                A.T. has a ﬁnancial interest in the vision-based seismocardiography tech-
33. Inan, O. T. et al. Novel wearable seismocardiography and machine              nology that will be used in and could potentially beneﬁt from this project. This
    learning algorithms can assess clinical status of heart failure patients.     relationship has been disclosed to the appropriate entities at Mississippi
    Circ. Heart Fail. 11, e004313 (2018).                                         State University and a Conﬂict of Interest Management Plan has been
34. Odille, F., Liu, S., van Dam, P. & Felblinger, J. Statistical variations of   implemented in accordance with the university’s policies and procedures
    heart orientation in healthy adults. In Proc. 2017 Computing in               regarding Financial Conﬂict of Interest in Sponsored Activities.
    Cardiology (CinC), 1–4, https://doi.org/10.22489/CinC.2017.225-058
    (IEEE, 2017).                                                                 Additional information
35. Sathananthan, G. et al. Cardiac orientation: is there a correlation           Supplementary information The online version contains
    between the anatomical and the electrical axis of the heart. Br J             supplementary material available at
    Cardiol. https://doi.org/10.5837/bjc.2015.016 (2015).                         https://doi.org/10.1038/s44325-024-00034-6.
36. Wang, Z., Kieu, H., Nguyen, H. & Le, M. Digital image correlation in
    experimental mechanics and image registration in computer vision:             Correspondence and requests for materials should be addressed to
    Similarities, differences and complements. Opt. Lasers Eng. 65,               Amirtahà. Taebi.
    18–27 (2015).
37. YOLO-QR-labeled. https://www.kaggle.com/datasets/hamidl/                      Reprints and permissions information is available at
    yoloqrlabeled. Accessed 9 January 2023.                                       http://www.nature.com/reprints
38. Ioffe, S. & Szegedy, C. Batch normalization: Accelerating deep
    network training by reducing internal covariate shift. In Proc. 32nd          Publisher’s note Springer Nature remains neutral with regard to
    International Conference on International Conference on Machine               jurisdictional claims in published maps and institutional afﬁliations.
    Learning - Volume 37, ICML’15, 448–456 (Association for Computing
    Machinery, 2015).                                                             Open Access This article is licensed under a Creative Commons
                                                                                  Attribution 4.0 International License, which permits use, sharing,
Acknowledgements                                                                  adaptation, distribution and reproduction in any medium or format, as long
This work was supported by the National Science Foundation under Grant            as you give appropriate credit to the original author(s) and the source,
No. 2340020, Mississippi Institutions of Higher Learning under the SMART          provide a link to the Creative Commons licence, and indicate if changes
Business Act program (Grant No. 2024-04), and Mississippi State                   were made. The images or other third party material in this article are
University's Ofﬁce of Research and Economic Development through the               included in the article’s Creative Commons licence, unless indicated
Quick Grants Program. The funders played no role in the study design, data        otherwise in a credit line to the material. If material is not included in the
collection, analysis and interpretation of data, or the writing of this           article’s Creative Commons licence and your intended use is not permitted
manuscript.                                                                       by statutory regulation or exceeds the permitted use, you will need to
                                                                                  obtain permission directly from the copyright holder. To view a copy of this
Author contributions                                                              licence, visit http://creativecommons.org/licenses/by/4.0/.
Conceptualization, A.T.; methodology, M.M.R., and A.T.; data curation and
software, M.M.R.; validation, resources, and investigation: M.M.R. and A.T.;      © The Author(s) 2025




npj Cardiovascular Health | (2025)2:1                                                                                                                          14
