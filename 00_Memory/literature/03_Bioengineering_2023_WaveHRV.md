             bioengineering

Article
Robust Heart Rate Variability Measurement from Facial Videos
Ismoil Odinaev 1, *, Kwan Long Wong 1,2 , Jing Wei Chin 1 , Raghav Goyal 1,3 , Tsz Tai Chan 1
and Richard H. Y. So 1,2

                                         1   PanopticAI Ltd., Hong Kong, China; kylewong@panoptic.ai (K.L.W.); jwchin@connect.ust.hk (J.W.C.);
                                             rgoyalaa@connect.ust.hk (R.G.); ttchanac@connect.ust.hk (T.T.C.); rhyso@ust.hk (R.H.Y.S.)
                                         2   Department of Chemical and Biological Engineering, Hong Kong University of Science and Technology,
                                             Hong Kong, China
                                         3   Department of Computer Science and Engineering, Hong Kong University of Science and Technology,
                                             Hong Kong, China
                                         *   Correspondence: odinaev.ph.ismoil@gmail.com


                                         Abstract: Remote Photoplethysmography (rPPG) is a contactless method that enables the detection of
                                         various physiological signals from facial videos. rPPG utilizes a digital camera to detect subtle changes
                                         in skin color to measure vital signs such as heart rate variability (HRV), an important biomarker
                                         related to the autonomous nervous system. This paper presents a novel contactless HRV extraction
                                         algorithm, WaveHRV, based on the Wavelet Scattering Transform technique, followed by adaptive
                                         bandpass filtering and inter-beat-interval (IBI) analysis. Furthermore, a novel method is introduced to
                                         preprocess noisy contact-based PPG signals. WaveHRV is bench-marked against existing algorithms
                                         and public datasets. Our results show that WaveHRV is promising and achieves the lowest mean
                                         absolute error (MAE) of 10.5 ms and 6.15 ms for RMSSD and SDNN on the UBFCrPPG dataset.

                                         Keywords: heart rate variability; remote photoplethysmography; wavelet scattering transform;
                                         RMSSD; SDNN; Baevsky stress index



Citation: Odinaev, I.; Wong, K.L.;
Chin, J.W.; Goyal, R.; Chan, T.T.; So,   1. Introduction
R.H.Y. Robust Heart Rate Variability
                                              Heart rate variability is the variation in time between consecutive heartbeats. It is
Measurement from Facial Videos.
                                         closely related to the autonomous nervous system (ANS), actual heart sound, blood pres-
Bioengineering 2023, 10, 851.
                                         sure, and mental well-being [1]. Traditionally, HRV has been measured using a contact-based
https://doi.org/10.3390/
                                         electrocardiogram (ECG), which may cause some patients to feel uncomfortable because it re-
bioengineering10070851
                                         quires attaching electrodes to various parts of the body. Recently, non-contact measurement
Academic Editors: Mark van Gastel,       of HRV has gained momentum due to its user-friendly nature and suitability. Contactless
Osama Mazhar, Wim Verkruysse and         HRV can be obtained from an optical technique known as remote plethysmography (rPPG)
Andrea Cataldo                           by using an off-shelf digital camera.
Received: 31 May 2023
                                              In recent years, there has been a growing interest in heart rate variability (HRV) esti-
Revised: 30 June 2023
                                         mation using remote photoplethysmography (rPPG), and many researchers have focused
Accepted: 14 July 2023                   on developing robust and accurate algorithms for this purpose. Typically, a pipeline for
Published: 18 July 2023                  rPPG-based HRV estimation includes several stages, such as face detection and tracking,
                                         skin segmentation, region of interest (ROI) selection, and rPPG construction [2–5]. In
                                         addition, there are numerous post-processing steps that can be applied to clean, filter, or
                                         denoise the rPPG signal to improve the accuracy of HRV estimation.
Copyright: © 2023 by the authors.             One such study by Mitsuhashi et al. [6] obtained the rPPG signal from facial videos
Licensee MDPI, Basel, Switzerland.       using the spatial subspace rotation (2SR) method [7]. 2SR is an algorithmic method that
This article is an open access article   extracts a pulse signal by calculating the spatial subspace of skin pixels and measuring its
distributed under the terms and          temporal movement, and it does not require skin-tone priors. They subsequently applied
conditions of the Creative Commons
                                         detrending, heart-rate frequency bandpass filtering (0.75–3 Hz), interpolation, and valley
Attribution (CC BY) license (https://
                                         detection to source HRV and estimate stress. Martinez-Delgado et al. [8] employed color
creativecommons.org/licenses/by/
                                         amplification on the red channel and peak detection to calculate multiple time-domain and
4.0/).




Bioengineering 2023, 10, 851. https://doi.org/10.3390/bioengineering10070851                       https://www.mdpi.com/journal/bioengineering
Bioengineering 2023, 10, 851                                                                                             2 of 15




                               frequency-domain HRV metrics. Qiao et al. [9] utilized independent component analysis
                               (ICA) to obtain the rPPG signal and subsequently applied detrending, normalization, and
                               moving average filter to further clean and smooth the rPPG signal. Afterward, they acquired
                               heart rate and time-domain HRV metrics by detecting the peaks of the cleaned rPPG signal.
                               Li et al. [2] obtained the rPPG signal using a CHROM algorithm [10], a method that exploits
                               color differences in RGB channels to eliminate specular reflection and reduce noise due to
                               motion. Then, they proposed a post-processing denoising step called Slope Sum Function
                               (SSF), which enhances the quality of the signal and facilitates peak detection by increasing
                               the upward trend and decreasing the downward trend of the rPPG signal. Lastly, heat rate
                               and time-domain HRV metrics were evaluated based on the peak detection results.
                                     A wavelet-based approach was proposed by Huang et al. [3] and He et al. [4].
                               Huang et al. [3] sourced the rPPG signal by utilizing the CHROM method [10] and further
                               added a post-processing step based on a continuous wavelet transform, termed CWT-BP
                               and CWT-MAX. CWT-BP is defined as a bandpass filter (0.75–4 Hz), while CWT-MAX is
                               a denoising step based on the scale of the CWT coefficients. During the CWT-MAX step,
                               windows from the signal are chosen and coefficients that have the largest values within
                               a particular window are selected to reconstruct the signal by inverse CWT. He et al. [4]
                               further improved CWT-based denoising methods by introducing CWT-SNR, which se-
                               lects coefficients based on the signal-to-noise ratio of the reconstructed rPPG signal. Both
                               methods implemented peak-detection algorithms to acquire time-domain HRV metrics and
                               heart rate.
                                     In another research, Gudi et al. [5] sourced the rPPG signal by using the plane orthogonal
                               to skin (POS) [11], a method that projects the pulsatile part of the RGB signal to the plane
                               orthogonal to the skin thereby reducing specular and motion noise. Then they applied
                               further motion noise suppression and narrow fixed bandpass filtering to clean the rPPG
                               signal and subsequently extracted the HRV by detecting peaks and applying HRV formulae.
                               They calculated both time-domain and frequency-domain metrics and benchmarked and
                               tested their algorithm on numerous public datasets. Furthermore, they introduced a method
                               to remove noise artifacts from ground truth PPG signals. In another study, Pai et al. [12]
                               introduced a novel approach HRVCam. HRVCam applied signal-to-noise ratio (SNR) based
                               adaptive bandpass filtering to the rPPG signal and then used a discrete energy separation
                               algorithm (DESA) to calculate various frequency bands. These instantaneous frequencies are
                               transformed to the time domain to evaluate time-domain HRV metrics. Overall, traditional
                               methods have focused mostly on post-processing steps such as bandpass filtering, detrending,
                               and continuous wavelet transform to clean noisy rPPG signals.
                                     A deep learning approach was presented by Song et al. [13]. According to this ap-
                               proach, first, a candidate rPPG signal is calculated with traditional algorithmic methods
                               such as CHROM [10]. Then, a generative adversarial network (GAN) is employed to
                               filter out and denoise the signal by generating a cleaner version of that rPPG signal. An
                               additional study by Yu et al. [14] proposed an end-to-end deep learning model to obtain
                               an rPPG signal. Their model is based on different 3D-CNN and LSTM networks and
                               benchmarked against heart rate and frequency-domain HRV metrics.
                                     All listed HRV algorithms suffer from relatively poor results when compared with
                               ground truth contact-based values. This may be due to limitations in the non-contact
                               measurement techniques used by these algorithms, which can result in inaccuracies and
                               lower overall performance. Additionally, deep learning models require a large amount of
                               data to train on, which can be expensive. Since HRV is highly sensitive to noise, improved
                               algorithms should be devised to decrease the gap between contact and camera HRV.
                               Therefore, in this paper, we introduce the following:
                               1.   A novel HRV algorithm, WaveHRV, based on the Wavelet Scattering Transform tech-
                                    nique, followed by adaptive bandpass filtering and statistical analysis of inter-beat-
                                    intervals (IBIs);
                               2.   Validation of our algorithm on various public datasets, which achieved promising results;
                               3.   An innovative preprocessing step to filter out noisy ground truth data.
                                     technique, followed by adaptive bandpass filtering and statistical analysis of in-
                                     ter-beat-intervals (IBIs);
                               2.    Validation of our algorithm on various public datasets, which achieved promis-
                                     ing results;
                               3.    An innovative preprocessing step to filter out noisy ground truth data.
Bioengineering 2023, 10, 851                                                                                                       3 of 15

                               2. Method
                                      The heart rate variability extraction pipeline from a video is presented in Figure
                               2. Method
                                1. Initially, the subject’s face is detected and tracked over time by Medipipe FaceMesh
                                [15].The
                                       This heart  rate variability
                                              is followed              extraction
                                                              by a process          pipeline
                                                                                of skin        from a video
                                                                                           segmentation     toisremove
                                                                                                                  presented    in Figure
                                                                                                                           non-skin       1.
                                                                                                                                       regions
                               Initially,  the  subject’s  face  is detected   and   tracked  over  time  by  Medipipe
                                that would improve signal quality. Then, the meanRGB signal is acquired by taking          FaceMesh    [15].
                               This is followed by a process of skin segmentation to remove non-skin regions that would
                                the average of each frame spatially and concatenating them temporally. This meanRGB
                               improve signal quality. Then, the meanRGB signal is acquired by taking the average of
                                signal is fed to the plane orthogonal to skin (POS) [11] algorithm to get the rPPG signal
                               each frame spatially and concatenating them temporally. This meanRGB signal is fed to the
                                candidate. POS is a robust method that projects the pulsatile part of the RGB signal
                               plane orthogonal to skin (POS) [11] algorithm to get the rPPG signal candidate. POS is a
                                to the method
                               robust    plane orthogonal
                                                   that projectstothe thepulsatile
                                                                            skin while
                                                                                    part ofemploying     division
                                                                                             the RGB signal         and
                                                                                                               to the      multiplication
                                                                                                                       plane   orthogonal of
                                diﬀerent
                               to  the skinchannels       to canceldivision
                                              while employing           out noise
                                                                                anddue    to motion and
                                                                                      multiplication        other specular
                                                                                                       of different   channelsartifacts
                                                                                                                                  to cancelthat
                                are  assumed      to  aﬀect   all  color   channels   equally.   The  rPPG    signal  is
                               out noise due to motion and other specular artifacts that are assumed to affect all color interpolated    to the
                                nearest    power     of 2  framerate      to make    it easier  to work   with    the scattering
                               channels equally. The rPPG signal is interpolated to the nearest power of 2 framerate to             transform
                                and make
                               make           thetosignal
                                       it easier            spaced
                                                    work with      the equally
                                                                       scatteringintransform
                                                                                    time. Subsequently,
                                                                                                and make the scattering   transform
                                                                                                                signal spaced          (Section
                                                                                                                                 equally in
                                2.1), windowing
                               time.   Subsequently,   method     (Section
                                                         scattering          2.2), and
                                                                        transform        IBI analysis
                                                                                    (Section           (Section 2.3)
                                                                                              2.1), windowing          are applied
                                                                                                                   method    (Sectionto2.2),
                                                                                                                                         obtain
                                HRV
                               and   IBIfrom   the interpolated
                                          analysis  (Section 2.3) arerPPG    signal.
                                                                          applied  to obtain HRV from the interpolated rPPG signal.




                               Figure1.1.Pipeline
                               Figure     Pipelinetotoextract
                                                        extract heart
                                                              heart    rate
                                                                    rate    variability
                                                                         variability    from
                                                                                     from     facial
                                                                                          facial     videos.
                                                                                                 videos.

                               2.1.
                                2.1.Scattering
                                     ScatteringTransform
                                                 Transform
                                     The
                                      The scatteringtransform
                                          scattering    transform(ST)
                                                                    (ST)[16] is is
                                                                           [16] a complex-valued
                                                                                   a complex-valued  convolutional  neural
                                                                                                        convolutional      network
                                                                                                                        neural  network
                               (CNN)     whose  filters are fixed  wavelets  that  has  modulus   as non-linearity and
                                (CNN) whose filters are fixed wavelets that has modulus as non-linearity and averaging averaging    as
                               pooling. It is invariant to translation, frequency shifting, and change in scale. The wavelet
                                as pooling. It is invariant to translation, frequency shifting, and change in scale. The
                               scattering transform can be constructed by taking a signal and passing it through a series
                                wavelet scattering transform can be constructed by taking a signal and passing it
                               of wavelet filters called filter banks and modulus non-linearity. Each wavelet within the
                                through a series of wavelet filters called filter banks and modulus non-linearity. Each
                               filter bank is derived from a single wavelet by changing frequency and time. The output of
                                wavelet
                               each   layerwithin
                                            is thenthe   filterthrough
                                                     passed      bank isanother
                                                                          derivedset from   a single
                                                                                       of filter bankswavelet  by changing
                                                                                                       and modulus            frequency
                                                                                                                      non-linearity,
                                and   time.  The   output   of
                               creating a hierarchical structure of representations. Each layer captures different levels banks
                                                                each  layer  is  then   passed   through   another  set of filter   of
                                and   modulus      non-linearity,    creating    a hierarchical   structure  of representations.
                               time and frequency information, with the first layer capturing the energy density of the              Each
                                layer   captures   diﬀerent    levels  of time   and   frequency
                               frequencies over time. Nth order coefficients are given by           information,   with  the  first  layer

                                                         SN (t, λ1 , . . . λN ) = |r(t) ∗ ψλ1 | . . . ∗ ψλN | ∗ φ                     (1)

                               where r(t) is a signal, ψλ is a wavelet of scale λ, φ is average pooling, | . . . | is complex-
                               valued modulus operation and ∗ is convolutional operation. In this paper, the Kymatio
                               Library [17] was used to implement scattering transform, and the Morlet wavelet was
                               chosen to convolve with the signal, which is given by:
                                                                                                2
                                                                      ψw (t) = Kπ −1/4 eiωt e−t /2                                    (2)
                                                                           SN(t, λ1, ...λN) = |r(t) ∗ ψλ1|... ∗ ψλN|∗ϕ                                    (1)

                                        where r(t) is a signal, ψλ is a wavelet of scale λ, ϕ is average pooling, |...| is complex-
                                        valued modulus operation and ∗ is convolutional operation. In this paper, the
                                        Kymatio Library [17] was used to implement scattering transform, and the Morlet
Bioengineering 2023, 10, 851            wavelet was chosen to convolve with the signal, which is given by:                     4 of 15

                                                                                                                2
                                                                                       ψw(t) = Kπ−1/4eiωte−t /2                                           (2)

                                        whereKKisisa anormalization
                                       where            normalization  constant,
                                                                          constant,ωω is frequency,
                                                                                         is frequency,andandt is ttime.  Morlet
                                                                                                                    is time.     wavelet
                                                                                                                              Morlet      has been
                                                                                                                                     wavelet   has
                                       previously    employed
                                        been previously          in PPGinresearch
                                                            employed                 [18] because
                                                                             PPG research            its Gaussian
                                                                                               [18] because             envelope
                                                                                                               its Gaussian       ensuresensures
                                                                                                                               envelope     that the
                                       Morlet
                                        that thewavelet
                                                 Morletiswavelet
                                                             localized   in both time
                                                                     is localized         and frequency
                                                                                     in both                 domains, making
                                                                                                 time and frequency         domains,it suitable
                                                                                                                                        making forit
                                       analyzing   signals
                                        suitable for         with non-stationary
                                                       analyzing                     and time-varying
                                                                   signals with non-stationary         andproperties.
                                                                                                             time-varying properties.
                                            Lastly,
                                             Lastly,an an example
                                                           example ofof coefficients
                                                                         coeﬃcients of first-order       ST of
                                                                                            first-order ST    of aa PPG
                                                                                                                     PPG signal
                                                                                                                           signal with
                                                                                                                                   with aa pooling
                                                                                                                                            pooling
                                       size
                                        sizeof
                                             of16
                                                16 ss and
                                                      and filter bank of 20 is given
                                                                                  given in in Figure
                                                                                               Figure 2.
                                                                                                       2. Frequencies
                                                                                                           Frequenciesin    inthe
                                                                                                                               they-axis
                                                                                                                                   y-axisincrease
                                                                                                                                           increase
                                       exponentially,
                                        exponentially,while
                                                          while time
                                                                 time in
                                                                       in the
                                                                           the x-axis
                                                                               x-axis is given as discreet
                                                                                                     discreet numbers
                                                                                                                 numbers thatthatare
                                                                                                                                  aremultiples
                                                                                                                                      multiplesofof
                                       16
                                        16ssdue
                                             duetotochosen
                                                      chosenpooling
                                                               poolingsize.
                                                                         size.




                                        Figure2.2.Example
                                       Figure     Exampleof
                                                          ofthe
                                                             thecoefficients
                                                                 coeﬃcientsofofthe
                                                                                thefirst-order
                                                                                    first-orderscattering
                                                                                                scatteringtransform.
                                                                                                           transform.

                                    2.2.
                                      2.2.Windowing
                                          Windowing
                                          The
                                           Theinterpolated
                                                 interpolated rPPG  rPPG signal
                                                                             signal is   first cleaned
                                                                                     is first  cleaned withwithButterworth
                                                                                                                    Butterworthbandpass
                                                                                                                                      bandpassfiltering
                                                                                                                                                     filtering
                                    of  order   7  with    band    size   0.7–5  Hz   to  acquire
                                      of order 7 with band size 0.7–5 Hz to acquire rPPGclean        rPPG         . Then,    the  first-order     scattering
                                                                                                            clean. Then, the first-order scattering
                                    transform
                                      transformisisapplied
                                                       applied to to the
                                                                      the obtained
                                                                           obtained signal     as explained
                                                                                       signal as   explained in   in Section
                                                                                                                      Section 2.1
                                                                                                                                2.1with
                                                                                                                                     withaapooling
                                                                                                                                              poolingsize   size
                                    ofof16
                                         16ssand
                                               andfilter
                                                      filterbank
                                                             bank of  of 20.
                                                                          20. The
                                                                               The selection
                                                                                    selection of of the
                                                                                                     the pooling
                                                                                                          pooling size size and
                                                                                                                             and number
                                                                                                                                   number of   of wavelets
                                                                                                                                                    wavelets
                                    within
                                      withinthethefilter
                                                     filterbank
                                                             bank is is
                                                                      task  dependent.
                                                                         task  dependent.   In the   context
                                                                                                In the   contextof our    study,
                                                                                                                     of our       simulations
                                                                                                                               study,   simulations revealedre-
                                    that  higher    frequency      resolution    generated     more    favorable      outcomes
                                      vealed that higher frequency resolution generated more favorable outcomes than time          than   time    resolution.
                                    Consequently,         a pooling size
                                      resolution. Consequently,                of 16 ssize
                                                                          a pooling      was of deemed
                                                                                                 16 s was optimal
                                                                                                            deemed as        it represented
                                                                                                                          optimal                  a balance
                                                                                                                                     as it represented        a
                                    between     time    and   frequency      resolution.    Furthermore,       an   augmented
                                      balance between time and frequency resolution. Furthermore, an augmented number               number     of   wavelets of
                                    inwavelets
                                        the filterinbank
                                                      the correlates
                                                           filter bankwith      an increased
                                                                           correlates    with an frequency
                                                                                                    increased  resolution.
                                                                                                                   frequencyHowever,
                                                                                                                                 resolution. thisHowever,
                                                                                                                                                   may pose
                                    two
                                      thischallenges:
                                           may pose two   firstly,  higher computational
                                                              challenges:                        costs, and secondly,
                                                                              firstly, higher computational                  increasing
                                                                                                                     costs, and   secondly, theincreasing
                                                                                                                                                 number of
                                    wavelets
                                      the numberin theof filter  bankinusually
                                                          wavelets                 enhances
                                                                           the filter           resolution
                                                                                       bank usually            in the resolution
                                                                                                         enhances       higher frequency        ranges fre-
                                                                                                                                      in the higher         that
                                    are  beyond     the   heart  rate   region.
                                      quency ranges that are beyond the heart rate region.
 Bioengineering 2023, 10, x FOR PEER REVIEW                                                                                                           5 of 17
                                          Afterward,
                                           Afterward, aawindowing
                                                                windowingstep,    step,shown
                                                                                          showninin   Figure
                                                                                                         Figure  3, 3,
                                                                                                                     is applied
                                                                                                                         is applied on onrPPG rPPG      in the
                                                                                                                                                 cleanclean  in
                                    following     manner:
                                      the following manner:




                                       Figure3.3.Example
                                       Figure     Exampleofof
                                                           thethe energy
                                                               energy     calculation
                                                                      calculation       for a particular
                                                                                  for a particular windowwindow     of the first-order
                                                                                                          of the first-order             scatter-
                                                                                                                             scattering transform.
                                       ing transform.

                                             1. For each window of size w calculate the energy around the first harmonic by
                                        the given equation:
                               Figure 3. Example of the energy calculation for a particular window of the first-order scatter-
Bioengineering 2023, 10, 851   ing transform.                                                                          5 of 15

                                      1. For each window of size w calculate the energy around the first harmonic by
                                the given equation:
                                     1. For each window of size w calculate the energy around the first harmonic by the
                               given equation:                                   𝑤−𝑥            𝑥
                                                                           𝐸 = w − 𝐸x + 𝐸x                                                    (3)
                                                                             E= 𝑤              𝑤 Ei
                                                                                          Ei−1 +                                             (3)
                                                                                     w              w
                                wherewwisiswindow
                               where          windowsize,
                                                        size, EEi i isisthe
                                                                         theenergy
                                                                               energyatattime,
                                                                                           time,i,i,and
                                                                                                     andxxisisthe
                                                                                                               thedifference
                                                                                                                   diﬀerencebetween
                                                                                                                               betweenrightright
                                endof
                               end   ofthethewindow
                                              windowand andtime
                                                              time    i. i.
                                     2.2. Construct
                                          ConstructK-Means
                                                     K-Means(K(K= =3)3)clustering
                                                                                clustering   with
                                                                                          with      frequency
                                                                                               frequency     andand  energy,
                                                                                                                  energy, E, asE,anasinput
                                                                                                                                       an input
                                                                                                                                            and
                                and k-mean++
                               k-mean++           as a centroid
                                             as a centroid             initialization
                                                            initialization               to obtain
                                                                                  to obtain  a narrow a narrow
                                                                                                         band, asband,  as shown
                                                                                                                    shown   in Figure in Figure
                                                                                                                                         4. The
                                4. The of
                               centers    centers  of theare
                                            the clusters  clusters
                                                             shownare          shown
                                                                            in red      inFigure
                                                                                   in the   red in4.the  Figure
                                                                                                       Then,  the 4. Then,
                                                                                                                  band  sizethe   band
                                                                                                                             is [left    size is
                                                                                                                                       centroid,
                               right  centroid]. right centroid].
                                [left centroid,




                               Figure4.4.Narrow
                               Figure     Narrowband
                                                 bandcalculation
                                                       calculation with
                                                                 with   K-Means
                                                                      K-Means   Clustering
                                                                              Clustering (K =(K3).= 3).

                                     3.
                                     3. Apply
                                        Apply Butterworth
                                                Butterworthbandpass
                                                               bandpassfiltering    onon
                                                                            filtering   thethe
                                                                                            windowing
                                                                                                 windowingsignal   withwith
                                                                                                               signal     previously
                                                                                                                                previ-
                               obtained   bands. bands.
                                ously obtained
                                     4.
                                     4. Subtract
                                        Subtract the
                                                  the mean
                                                       meanofofthe
                                                                 thewindowing
                                                                      windowingsignalsignalfrom
                                                                                             from thethe
                                                                                                       windowing
                                                                                                         windowing   signal  itself
                                                                                                                         signal     to
                                                                                                                                 itself
                               retain  only the pulsatile part and  remove    the diffuse  part.
                                to retain only the pulsatile part and remove the diﬀuse part.
                                     5.
                                     5.Slide
                                        Slidewindow
                                              windowoveroverwhole
                                                              whole signal with
                                                                      signal      window
                                                                               with window       = w=and
                                                                                            sizesize      stepstep
                                                                                                       w and         = s, which
                                                                                                                size size          can
                                                                                                                           = s, which
                               be  optimized  for different datasets.  For instance,  in  Figure  3, w = 14.5 s and   s
                                can be optimized for diﬀerent datasets. For instance, in Figure 3, w = 14.5 s and s = 2 = 2 s.
                                s. 6. Reconstruct the cleaned rPPG signal from the windowing segments by adding
                               the segments.
                                     6. Reconstruct the cleaned rPPG signal from the windowing segments by adding
                                     Due to sliding windows, peaks on the edges will be smaller than the rest of the signal.
                                the segments.
                               This may result in peak detection issues that can be solved by multiplying both edges of
                               the signal with coefficients (c), as shown in the pseudo-code (Algorithm 1) below:

                                Algorithm 1: peak amplification of the two ends of the signal
                                w ← windowsize
                                s ← stepsize
                                j←0
                                R ← signal
                                whilej≤w/s do
                                                 w
                                     c←2
                                           s ( j + 1)
                                     R[s × j : s × ( j + 1)] ← R[s × j : s × ( j + 1)] × c
                                     j←j+1
                                end while

                               2.3. IBI Analysis
                                   Peaks of the reconstructed signal are detected with the automatic multiscale-based
                               peak detection (AMPD) [19] algorithm and inter-beat-intervals (IBIs) are calculated. Then,
Bioengineering 2023, 10, 851                                                                                         6 of 15




                               refined IBIs are calculated by removing physically impossible regions or misplaced peaks
                               and retaining only those IBIs that satisfy the criteria below:
                               1.    ∀IBI ∈ [400 ms, 1300 ms] **
                               2.    ∀IBI ∈ mean(IBI) ± 0.4mean(IBI)
                               3.   Non-overlapping window is slid over IBIs with window size 10. IBIs in each window
                                    should satisfy ∀IBIwindow ∈ mean(IBIwindow ) ± 0.2mean(IBIwindow ).
                                    ** The boundaries for the IBIs should be chosen based on the task. In this research, we
                               estimate the HRV of adults in a seated position.

                               3. Metrics
                               3.1. HRV Metrics
                                    SDNN (standard deviation of NN intervals) is a time-domain HRV metric related to
                               the sympathetic nervous system (SNS) and parasympathetic nervous system (PNS) and
                               associated with physical wellness such as blood pressure regulation, heart, vascular tone,
                               and gas exchange [1]. Multiple studies show that [1,20] the range for short-term SDNN
                               (<5 min) is 32–93 ms and it is given by
                                                                 v
                                                                                N
                                                                 u
                                                                          1
                                                                              ∑    ( IBIi − IBImean )2
                                                                 u
                                                          SDNN = t                                                      (4)
                                                                        N − 1 i =1

                               where IBI is the inter-beat interval, and IBImean is the mean of the inter-beat interval.
                                    RMSSD (root mean square of successive differences) is a time-domain HRV metric
                               related to PNS [1] and strongly related to human productivity and energy levels. Short-term
                               RMSSD (<5 min) lies within 19–75 ms [1,20]. It is given by
                                                                 v
                                                                          1 N −1
                                                                 u

                                                                        N − 1 i∑
                                                                                  ( IBIi+1 − IBIi )2
                                                                 u
                                                         RMSSD = t                                                      (5)
                                                                               =1

                                   Baevsky SI (Baevsky stress index) is a stress metric that represents the mental or
                               physical stress one is experiencing. It is very sensitive to SNS and has a range of 50 to
                               1000–1500 depending on stress level and stress-related illnesses [21]. It is derived using
                               time-domain HRV metrics as follows:
                                                                                 AMo ( IBI )
                                                         BaevskySI =                                                    (6)
                                                                       2 ∗ Mo ( IBI ) ∗ MxDMn( IBI )

                               where AMo(IBI) is mode amplitude of IBIs, Mo(IBI) is the mode of the IBIs, and MxDMn(IBI)
                               is the difference between the maximum and minimum IBI.
                                     Finally, LF/HF (low frequency/high frequency) is a frequency-domain HRV metric that
                               represents the balance between the PNS and the SNS [1]. It is calculated by transforming
                               the spectral analysis of IBIs to the frequency domain with the Fast Fourier Transform (FFT).
                               The LF [0.04–0.15 Hz] represents the SNS and the HF [0.15–0.4 Hz] represents the PNS. This
                               is considered a metric that provides insight into the equilibrium of the autonomic nervous
                               system and the resilience of the body to changes, stress, and anxiety [1]. LF/HF values
                               range between 1.1 and 11.6 [1,20].

                               3.2. Evaluation Metrics
                                   In this study, we employed several metrics to assess the performance of our proposed
                               model. The metrics used in the study include the follofing:
                                   MAE (mean absolute error) is a commonly used metric that measures the average
                               absolute difference between predicted and actual values. MAE is defined as

                                                                              1
                                                                              n∑
                                                                  MAE =          |y − ŷ|                               (7)
Bioengineering 2023, 10, 851                                                                                             7 of 15




                               where n is the number of data points, y is the actual value, and ŷ is the predicted value.
                                    SD (standard deviation) is a measure of the amount of variation or dispersion in a set
                               of values. SD is defined as
                                                                            1
                                                                SD = sqrt( ∑(y − ŷ)2 )                                   (8)
                                                                            n
                               where n is the number of data points, y is the actual value, and ŷ is the predicted value.
                                    r (Pearson correlation coefficient) is a measure of the linear correlation between
                               two variables. PCC is defined as
                                                                             Cov(y, ŷ)
                                                                      r=                                                    (9)
                                                                            SD (y)SD (ŷ)

                               where y is the actual value, ŷ is the predicted value, and Cov( . . . ) is the covariance.
                                     The paired t-test is a statistical test that compares the means of two related samples. In
                               this study, the paired t-test was used to evaluate the significance of the differences between
                               our model’s predicted values and ground truth values. The paired t-test is defined as
                                                                               ( d − 0)
                                                                        t=                                                (10)
                                                                                 SDd
                                                                             (          )
                                                                               sqrt(n)
                               where d is the mean of the differences between the predicted and actual values, 0 is the
                               null hypothesis value, SDd is the standard deviation of the differences, and n is the number
                               of data points.

                               4. Dataset
                                    To validate the algorithm, we used our private dataset (Stroop) and three publicly
                               available datasets. The summary of these datasets is shown in Table 1.

                               Table 1. Summary of datasets used in this paper.

                                      Dataset           # Videos      Fps         Resolution    Compressed     Ground Truth
                                     Stroop                42          60          640 × 480       no           PPG (60 Hz)
                                 UBFC rPPG [22]            42          30          640 × 480       no           PPG (30 Hz)
                                  VIPL-HR [23]            1968       25/30        1920 × 1080      yes          PPG (60 Hz)
                                MAHNOB-HCI [24]           1095         60          780 × 580       yes         ECG (256 Hz)


                               4.1. Stroop Dataset
                                    Fourteen adults of ages ranging from 18 to 33 and with varying skin tones took part in
                               our experiment. Informed consent was obtained from all subjects. Each subject was seated
                               one meter in front of a Logitech Brio camera that recorded video at 60 fps in ambient room
                               lighting. A CONTEC CMS-60C pulse oximeter set at a frequency of 60 Hz was used to
                               record the ground truth PPG signal. The Stroop test [25] was used to induce cognitive stress
                               and allow for HRV measurement under different experimental stages. In the Stroop test,
                               participants are presented with a series of trials, where each trial consists of a color name,
                               such as “red,” “blue,” and “green” printed in a certain ink color that may or may not match
                               the word itself. The task requires the participant to identify the ink color while ignoring
                               the word itself within a short span of time. The test consisted of three parts: the Rest Stage
                               (1 min), the Stroop test with sound stimulus (3 min), and the Stroop test without sound
                               stimulus (3 min). Subjects were allowed to relax for 2 min between each part. During the
                               Stroop test with sound stimulus, participants heard a pleasant or irritating audio sound
                               depending on whether they gave the correct answer.

                               4.2. Publicly Available Datasets
                                   UBFC rPPG [22] consists of 42 subjects and 42 videos. Each video is approximately a
                               minute long, 30 fps, and uncompressed. Videos are recorded in uniform, ambient lighting,
                               and subjects play math tests to induce stress and increase heart rate.
Bioengineering 2023, 10, 851                                                                                                       8 of 15




                                       VIPL-HR [23] consists of 107 subjects and 2378 videos. Video lengths range from
                                  10 s to 1 min. Videos are compressed and recorded by three different devices. Subjects
                                  are recorded under seven different scenarios: stable scenario, talking scenario, large head
                                  movements, dark lighting, bright lighting, long distance scenario, and after exercise. In
                                  this paper, we only used videos that are longer than 16 s because it is difficult to obtain
                                  meaningful HRV results based on measurements that are less than 15 s. The number of
                                  selected videos is 1968.
                                       MAHNOB-HCI [24] consists of 27 subjects and 3465 videos. To induce different
                                  emotions and feelings of stress, subjects watch different videos while sitting in front of the
                                  camera. Videos are compressed and range from 5 s to 3.5 min. In this dataset as well, only
                                  videos that are longer than 16 s are selected. The number of selected videos is 1095.

                                  4.3. Dataset Preprocessing
                                           HRV is a sensitive biomarker and even a slight disturbance during the data collection
                                     process can alter the outcome dramatically. This paper [26] shows the impact of false peaks
                                     on HRV measurement and points out that if a small percentage of peaks are dislocated,
                                     HRV results will be significantly different. Therefore, noisy ground truth data must be
                                     preprocessed before being used as a benchmark to compare with camera HRV. There are
                                     several reasons why ground truth data is noisy: disconnection of the ground truth device,
                                     poor connection of electrodes with the body, body motion during data collection, slight
                                     motion of the fingers inside a pulse oximeter, etc. Examples of a noisy and clean PPG signal
                                     are shown in Figure 5. To filter out these noisy ground truth data, we came up with criteria
                                     based on biological restrictions and data analysis. First, since we are calculating HRV
Bioengineering 2023, 10, x FOR PEER REVIEW                                                                                        9 from
                                                                                                                                     of 17
                                     the face, any obstacle between the face and the camera leads to discontinuity in the signal.
                                     Therefore, this type of data is discarded. Second, if the measured heart rate is beyond
                                     physiological and biological limits at any point, then the subject is disconnected from the
                                    collecting
                                     ground truthdevice.  This kind ofdevice.
                                                     data-collecting      groundThis
                                                                                   truth data
                                                                                       kind  ofcannot
                                                                                                groundbetruth
                                                                                                           useddata
                                                                                                                 as acannot
                                                                                                                      reference.  Third,
                                                                                                                              be used   as
                                    van   Gent  et al. [26] demonstrate     that false peaks  change   HRV   results  significantly
                                     a reference. Third, van Gent et al. [26] demonstrate that false peaks change HRV results        and
                                    that  removing
                                     significantly  andthem
                                                         thatisremoving
                                                                an optimal    solution.
                                                                           them          They suggest
                                                                                 is an optimal          removing
                                                                                                solution.           IBIs that
                                                                                                           They suggest        are oﬀIBIs
                                                                                                                          removing     by
                                    30%   from   the  meanIBI   of  the chosen   segment.   Finally, this paper  [1] reports  results
                                     that are off by 30% from the meanIBI of the chosen segment. Finally, this paper [1] reports        of
                                    more   than   20 studies   concluding    that short-term   SDNN    and  RMSSD     (<5
                                     results of more than 20 studies concluding that short-term SDNN and RMSSD (<5 min)   mins)  should
                                    be  less than
                                     should        92than
                                             be less    ms 92
                                                            andms75and
                                                                     ms75respectively.  Contact-based
                                                                           ms respectively.  Contact-basedPPGPPGand
                                                                                                                  andECG
                                                                                                                       ECGHRV
                                                                                                                            HRVresults
                                                                                                                                   results
                                    that
                                     that are
                                          are beyond
                                              beyond thethe physiologically
                                                             physiologicallypossible
                                                                                possibleregion
                                                                                          region  should
                                                                                                should  bebe  removed.
                                                                                                           removed.       These
                                                                                                                       These     criteria
                                                                                                                             criteria  can
                                    can   be summarized
                                     be summarized           as follows:
                                                        as follows:
                                  1.
                                  1.   Remove
                                        Remove data
                                               data with
                                                     with aa covered
                                                             covered facefaceatatany
                                                                                  anyinstant
                                                                                      instantinintimetime
                                  2.
                                  2.   Remove
                                        Removedata
                                               datathat
                                                     thathave
                                                         have HRHR ∉ / [45, 200]
                                                                     ∈
                                  3.
                                  3.   Remove
                                        Remove IBI /∉mean(IBI
                                               IBI ∈  mean(IBI   segment))±
                                                               segment     ± 0.3mean(IBI
                                                                             0.3mean(IBI           ),where
                                                                                           segment),
                                                                                         segment       wheresegment
                                                                                                              segment   is 20–30
                                                                                                                    is 20–30 IBIsIBIs
                                  4.
                                  4.   Remove data  that have  SDNN
                                        Remove data that have SDNN         > 100 ms  or RMSSD        >
                                                                                                     > 100 ms




                                             (a) noisy PPG example                           (b) clean PPG example
                                  Figure
                                  Figure 5.
                                         5. Example of noisy
                                            Example of noisyand
                                                             andclean
                                                                 cleanPPG
                                                                       PPGsignals.
                                                                            signals.

                                  5. Results
                                  5.1. Benchmarking WaveHRV
                                       We reported the results of WaveHRV on publicly available datasets in Table 2
                                  for SDNN and Table 3 for RMSSD. All other algorithms except FaceRPPG reported their
                                  results on the UBFC rPPG dataset only. It can be seen from Tables 2 and 3 that WaveHRV
                                  outperformed all other methods by a significant margin except FaceRPPG RMSSD in
Bioengineering 2023, 10, 851                                                                                                          9 of 15




                               5. Results
                               5.1. Benchmarking WaveHRV
                                    We reported the results of WaveHRV on publicly available datasets in Table 2 for
                               SDNN and Table 3 for RMSSD. All other algorithms except FaceRPPG reported their
                               results on the UBFC rPPG dataset only. It can be seen from Tables 2 and 3 that WaveHRV
                               outperformed all other methods by a significant margin except FaceRPPG RMSSD in UBFC
                               rPPG dataset. However, it should be noted that all FaceRPPG results are benchmarked
                               against the cleaned and filtered version of datasets. Furthermore, we observed that VIPL-
                               HR and MAHNOB-HCI have large MAEs and even larger standard deviations.

                               Table 2. Performance of SDNN measurement for the UBFC rPPG, VPIL-HR, and MAHNOB-HCI
                               datasets. Superior performance is highlighted in green.

                                         Dataset                   UBFC rPPG                     VIPL-HR                MAHNOB-HCI
                                                                MAE ± SD (ms)                MAE ± SD (ms)              MAE ± SD (ms)
                                       WaveHRV                      10.5 ± 7.9                    29 ± 45                  69 ± 234
                                    FaceRPPG * [5]                  19 ± 14.5                     49 ± 45                  107 ± 51
                                         SSF [2]                         25                           -                       -
                                    PulseGAN [13]                       24.3                          -                       -
                               * The results of this method are given against a cleaned version of the data.

                               Table 3. Performance of RMSSD measurement for the UBFC rPPG, VPIL-HR, and MAHNOB-HCI
                               datasets. Superior performance is highlighted in green.

                                         Dataset                   UBFC rPPG                     VIPL-HR                MAHNOB-HCI
                                                                MAE ± SD (ms)                MAE ± SD (ms)              MAE ± SD (ms)
                                       WaveHRV                        16 ± 14                     41 ± 70                  93 ± 317
                                    FaceRPPG * [5]                  16 ± 22.5                    73 ± 57.8                 108 ± 51
                                         SSF [2]                         47                           -                       -
                               * The results of this method are given against a cleaned version of the data.

                               5.2. WaveHRV on the Preprocessed Datasets
                                    After filtering out noisy ground truth data according to the criteria mentioned in
                               Section 4.3, we secure the results presented in Table 4. When comparing the results of
                               Table 4 against Tables 2 and 3, we see that the proposed ground truth preprocessing method
                               performed well. MAE of SDNN of UBFC rPPG decreased from 10.5 ms to 6.15 ms, whereas
                               RMSSD decreased from 16 ms to 10.46 ms. The effect of the proposed criteria is very
                               noticeable on MAHNOB-HCI and VIPL-HR. By looking at the tables, we can see that the
                               SDNN MAE of VIPL-HR decreased from 29 ms to 13.3 ms, and RMSSD MAE of VIPL-HR
                               decreased from 41 ms to 15.1 ms. As for MAHNOB-HCI, SDNN MAE decreased from
                               69 ms to 17.5 ms, while RMSSD MAE decreased from 93 ms to 21.5 ms. When we look at the
                               SD of VIPL-HR and MAHNOB-HCI, we see that the SD of VIPL-HR decreased from 45 ms
                               to 11.1 ms for SDNN and from 70 ms to 13.1 ms for RMSSD. The SD of MAHNOB-HCI
                               decreased from 234 ms to 12.5 ms for SDNN and from 317 ms to 14.5 ms for RMSSD.

                               Table 4. SDNN and RMSSD performance of WaveHRV on Preprocessed Datasets.

                                      Dataset                Stroop              UBFC rPPG                VIPL-HR        MAHNOB-HCI
                                                           MAE ± SD               MAE ± SD                MAE ± SD          MAE ± SD
                                   SDNN (ms)               7.0 ± 4.80             6.15 ± 5.69             13.3 ± 11.1       17.5 ± 12.5
                                   RMSSD (ms)             11.35 ± 9.13           10.46 ± 9.32             15.1 ± 13.1       21.5 ± 14.5
Bioengineering 2023, 10, 851                                                                                                         10 of 15




                                         Bland-Altman plots of SDNN and RMSSD of three preprocessed datasets namely
                                    UBFC rPPG, VIPL-HR, and Stroop are shown in Figure 6b, Figure 7b, Figure 8, and Figure 9,
                                    respectively. It can be noticed from Figure 6b that for the UBFC rPPG dataset, the mean
                                    difference between ground truth and WaveHRV SDNN is 2.62 ms, and the paired t-test
                                    p-value = 0.05. Similarly, hypothesis testing for RMSSD gives p-value = 0.24. This implies
                                    that for a 95% confidence interval (CI), the average WaveHRV SDNN and RMSSD are
                                    similar or equal to the average ground truth SDNN and RMSSD. Correlation plots of SDNN
                                    and RMSSD for preprocessed UBFC rPPG are demonstrated in Figures 6a and 7a. It can be
 Bioengineering 2023, 10, x FOR PEER REVIEW                                                                             11 of 17
                                    noted that the Pearson correlation coefficients between WaveHRV and ground truth       are
                                    0.83 and 0.59 for SDNN and RMSSD, respectively.




                                                                                     (a)




                                                                                     (b)

                                Figure6.6.SDNN
                               Figure        SDNN  correlation (a) (a)
                                                     correlation   andand
                                                                        Bland-Altman
                                                                            Bland-Altman(b) plots for WaveHRV
                                                                                             (b) plots          compared
                                                                                                        for WaveHRV         with thewith
                                                                                                                        compared      ground
                                                                                                                                           the
                                ground
                               truth   PPGtruth  PPG
                                             device  ondevice  on the preprocessed
                                                        the preprocessed    UBFC rPPG  UBFC    rPPGAdataset.
                                                                                           dataset.           A 95% confidence
                                                                                                       95% confidence    interval isinterval
                                                                                                                                      markedis
                                marked
                               (in  ms) in(in
                                            thems)  in the Blant-Altman
                                               Blant-Altman    plot. Pearsonplot. Pearsoncoefficient
                                                                               correlation   correlation
                                                                                                       (r) coeﬃcient  (r) and
                                                                                                           and coefficient     coeﬃcient of
                                                                                                                           of determination
                               (R
                                determination     (R2) are given
                                  2 ) are given in correlation plot.in correlation plot.
Bioengineering  2023,10,
 Bioengineering2023,  10,851
                          x FOR PEER REVIEW                                                                                           11 of 15
                                                                                                                                      12     17




                                                                                       (a)




                                                                                       (b)

                                   Figure7.7.RMSSD
                                  Figure       RMSSD    correlation
                                                     correlation  (a) (a)
                                                                      andand  Bland-Altman
                                                                          Bland-Altman        (b) plots
                                                                                         (b) plots       for WaveHRV
                                                                                                   for WaveHRV   comparedcompared
                                                                                                                             with thewith   the
                                                                                                                                       ground
                                   ground
                                  truth  PPGtruth  PPGondevice
                                               device            on the preprocessed
                                                           the preprocessed   UBFC rPPGUBFC    rPPG A
                                                                                           dataset.   dataset. A 95% confidence
                                                                                                        95% confidence    interval isinterval
                                                                                                                                       markedis
                                   marked
                                  (in  ms) in(in
                                              thems) in the Blant-Altman
                                                  Blant-Altman                plot.
                                                                  plot. Pearson     Pearsoncoefficient
                                                                                correlation  correlation(r)coeﬃcient   (r) and
                                                                                                            and coefficient     coeﬃcient of
                                                                                                                            of determination
                                   determination
                                     2              (R 2) are given in correlation plot.
                                  (R ) are given in correlation plot.

                                        Stoopdataset
                                       Stoop   dataset   results
                                                      results     (Figure
                                                              (Figure       8) indicate
                                                                      8) indicate        that mean
                                                                                  that SDNN   SDNN     mean diﬀerence
                                                                                                    difference             between
                                                                                                               between WaveHRV
                                   WaveHRV
                                  and  ground and
                                               truthground
                                                     is −0.29 truth  is −0.29
                                                               ms, whereas   thems,  whereas
                                                                                 RMSSD    meanthe   RMSSD
                                                                                                difference    mean
                                                                                                           is 4.03 ms.diﬀerence
                                                                                                                       Hypothesisis
                                   4.03 ms.
                                  testing   Hypothesis
                                          between   contacttesting between
                                                             and camera    HRV contact
                                                                                 givesand   camera
                                                                                        p-values     HRV
                                                                                                 of 0.83   gives
                                                                                                         and  0.09p-values
                                                                                                                   for SDNN of and
                                                                                                                               0.83
                                   and  0.09 for  SDNN      and  RMSSD     respectively.   It means   that at  a 95%
                                  RMSSD respectively. It means that at a 95% CI, average WaveHRV SDNN and RMSSD are    CI, average
                                   WaveHRV
                                  not different SDNN     and RMSSD
                                                from ground    truth SDNN are and
                                                                               notRMSSD.
                                                                                    diﬀerent from ground truth SDNN and
                                   RMSSD.
Bioengineering 2023, 10,
      Bioengineering     x FOR
                      2023,     PEER REVIEW
                            10, 851                                                                                                  13 of 1712 of 15




                                                                                      (a)




                                                                                     (b)
                                  FigureFigure
                                          8. Bland-Altman  plots for
                                                8. Bland-Altman       WaveHRV
                                                                   plots          compared
                                                                         for WaveHRV       with the
                                                                                       compared     ground
                                                                                                 with       truth PPG
                                                                                                      the ground  truthdevice  on theon the
                                                                                                                        PPG device
                                  preprocessed   Stroop dataset: (a) SDNN    and (b) RMSSD. The 95%  confidence intervals are marked
                                        preprocessed Stroop dataset: (a) SDNN and (b) RMSSD. The 95% confidence intervals are marked
                                  (in ms).
                                        (in ms).

                                        Furthermore,      looking
                                               Furthermore,         into into
                                                                looking   Bland-Altman
                                                                               Bland-Altman plotsplots
                                                                                                   of the  VIPL-HR
                                                                                                       of the VIPL-HR  dataset
                                                                                                                         dataseti ninFigure
                                                                                                                                       Figure 9, it
                                  9, it can
                                         canbebeobserved
                                                  observedthatthatSDNN
                                                                   SDNNmean meanerror
                                                                                  errorisis1.44
                                                                                            1.44msms(p-value
                                                                                                      (p-value==0.02)
                                                                                                                  0.02)and
                                                                                                                        andRMSSD
                                                                                                                             RMSSD−1.58  −1.58 ms
                                  ms (p-value
                                         (p-value = 0.06). Paired t-test reveals that at 95% CI mean WaveHRV SDNN is dif-
                                                  = 0.06).  Paired  t-test reveals  that  at  95%   CI mean   WaveHRV      SDNN       is  different
                                  ferentfrom
                                           from   the
                                                the    mean
                                                    mean       ground
                                                           ground       truth
                                                                    truth      SDNN,
                                                                           SDNN,   whilewhile   the mean
                                                                                           the mean         WaveHRV
                                                                                                      WaveHRV     RMSSD  RMSSD
                                                                                                                           is equalis to
                                                                                                                                       equal
                                                                                                                                          the mean
                                  to theground
                                          mean ground       truth RMSSD.
                                                   truth RMSSD.               Finally, MAHNOB-HCI
                                                                   Finally, MAHNOB-HCI         has SDNN −   has  SDNN
                                                                                                              2.72 ms mean−2.72  msand
                                                                                                                              error   mean RMSSD
                                  error − and
                                            8.5 RMSSD
                                                ms mean−8.5     mscorresponding
                                                            error    mean error corresponding
                                                                                     to p-values =to0.02   and 10=−0.02
                                                                                                        p-values     4 respectively.
                                                                                                                         and 10−4 respec-Statistical
                                  tively.Analysis
                                            Statistical
                                                     at aAnalysis  at a 95%Interval
                                                          95% Confidence      Confidence
                                                                                      impliesInterval  impliesWaveHRV
                                                                                                that average    that average
                                                                                                                           SDNNWaveHRV
                                                                                                                                     and RMSSD
                                  SDNN   areand   RMSSD
                                              different     areaverage
                                                         from   diﬀerentground
                                                                           from average
                                                                                  truth SDNN ground
                                                                                                  and truth
                                                                                                       RMSSD.SDNN and RMSSD.
     Bioengineering
Bioengineering       10, x 10,
               2023,2023,  FOR 851
                                 PEER REVIEW                                                                                     14 of 1713 of 15




                                                                                         (a)




                                                                                         (b)
                                   Figure  9. Bland-Altman
                                        Figure              plots plots
                                                9. Bland-Altman   for WaveHRV   compared
                                                                        for WaveHRV       with the
                                                                                      compared     ground
                                                                                                with       truth PPG
                                                                                                     the ground  truthdevice  on the on the
                                                                                                                       PPG device
                                   preprocessed   VIPL-HR dataset: (a) SDNN  and (b) RMSSD. The 95% confidence intervals are marked
                                        preprocessed VIPL-HR dataset: (a) SDNN and (b) RMSSD. The 95% confidence intervals are marked
                                   (in ms).
                                        (in ms).

                                   5.3. Stress Measurement
                                        5.3. Stress Measurement
                                         The The
                                               performance
                                                    performanceof WaveHRV
                                                                    of WaveHRV  on physiological    stress-related
                                                                                      on physiological               metrics
                                                                                                          stress-related     is given
                                                                                                                          metrics       in
                                                                                                                                     is given  in
                                   TableTable
                                          5. To5.get
                                                   Tobetter  frequency
                                                      get better         resolution
                                                                  frequency           in frequency-
                                                                                resolution            domain metrics,
                                                                                            in frequency-domain         videosvideos
                                                                                                                      metrics,   that arethat are
                                   longer  thanthan
                                        longer    30 s 30
                                                       ares considered   in this
                                                            are considered        part.
                                                                             in this    LF/HF
                                                                                     part. LF/HFis aismetric of homeostasis
                                                                                                       a metric               and
                                                                                                                 of homeostasis     resili-
                                                                                                                                  and  resilience
                                   enceofof the
                                             the autonomous
                                                  autonomousnervous
                                                                  nervoussystem
                                                                             system(ANS)
                                                                                       (ANS)totostress
                                                                                                   stressand
                                                                                                          andanxiety.
                                                                                                                anxiety.LF/HF
                                                                                                                         LF/HF values
                                                                                                                                   values range
                                   range   between
                                        between       1–11.5
                                                   1–11.5   andand  Table
                                                                 Table      5 illustrates
                                                                       5 illustrates  thatthat
                                                                                           LF/HFLF/HFMAEsMAEs    lie between
                                                                                                            lie between        0.26–0.67.
                                                                                                                         0.26–0.67.   Therefore,
                                   Therefore,   WaveHRV        could  be  used    to obtain  LF/HF     and  has  the
                                       WaveHRV could be used to obtain LF/HF and has the potential to offer insights  potential  to oﬀer into the
                                   insights   intoand
                                        balance     the equilibrium
                                                        balance andofequilibrium
                                                                         ANS.          of ANS.

                                        Table 5. Baevsky SI and LF/HF performance of WaveHRV on Preprocessed Datasets.

                                                Dataset                Stroop                UBFC rPPG      VIPL-HR *        MAHNOB-HCI *
                                                                    MAE ± SD                 MAE ± SD       MAE ± SD            MAE ± SD
                                               BaevskySI              38 ± 45                  42 ± 35       98 ± 122             55 ± 65
                                                LF/HF                0.67 ± 0.76             0.26 ± 0.32    0.43 ± 0.63          0.33 ± 0.39
                                        * Videos that are longer than 30 s are considered.
Bioengineering 2023, 10, 851                                                                                                      14 of 15




                                    The Baevsky stress index (BaevskySI), also known as the strain index, characterizes
                               a person’s sympathetic nervous system activity (SNS) and is a good indicator of physical
                               and mental load. Table 5 reveals that the MAE of BaevskySI from the contact-based device
                               and WaveHRV is within 40–60 for UBFC rPPG, Stroop, and MAHNOB-HCI datasets, while
                               VIPL-HR has BaevskySI MAE ≈ 100. As mentioned above in Section 3.1, BaevskySI has
                               values between 50–1500, and looking at the results of WaveHRV, it can be inferred that our
                               algorithm can be utilized to categorize and identify different stress levels.

                               6. Discussion
                                    It has been revealed that both the MAE and SD of VIPL-HR and MAHNOB-HCI
                               datasets have significantly dropped after the implementation of the data preprocessing step
                               mentioned in Section 4. The primary reason for this phenomenon is caused by disconnected
                               or poorly connected electrodes and pulse oximeters, slight motion of fingers inside pulse
                               oximeters, and motion during data collection.
                                    Furthermore, from Table 4, we note that WaveHRV has lower MAEs on UBFC rPPG
                               and Stroop datasets than on challenging datasets like VIPL-HR and MAHNOB-HCI. UBFC
                               rPPG and Stroop are not compressed and have uniform ambient light, whereas VIPL-HR
                               and MAHNOB-HCI are compressed and recorded under non-uniform or dim lighting.
                               Moreover, in some scenarios of the VIPL-HR, subjects perform large head movements, talk,
                               or are sited further away from the camera.
                                    Similar conclusions can be attained from statistical analyses and Bland-Altman plots:
                               when the subjects are not under frequent motion and in a well-lit environment like UBFC
                               rPPG and Stroop datasets, the average WaveHRV SDNN and RMSSD are similar to ground
                               truth SDNN and RMSSD. However, for more challenging, real-life scenarios where there is
                               significant motion and poor lighting conditions like VIPL-HR and MAHNOB-HCI, mean
                               WaveHRV results are different from mean ground truth results.

                               7. Conclusions
                                     In this paper, we have presented WaveHRV, a novel algorithm for HRV extraction
                               from a portable camera. We benchmarked our algorithm against other methods and
                               demonstrated that WaveHRV outperforms other methods on publicly available datasets.
                               Furthermore, we presented a straightforward yet powerful technique to clean ground
                               truth data and highlighted its performance. We also demonstrated the potential for an
                               off-shelf camera to measure stress and mental well-being via the Baevsky stress index.
                               A further direction for this research would include the improvement of HRV algorithms
                               under challenging scenarios such as large head movements and dim lighting to reduce the
                               discrepancy between camera HRV and contact HRV. In addition, work could examine the
                               relationship between HRV and different stress, energy, and productivity metrics.

                               Author Contributions: Conceptualization, I.O.; methodology, I.O., K.L.W. and J.W.C.; software, I.O.;
                               validation, I.O. and R.G.; formal analysis, I.O., K.L.W. and J.W.C.; investigation, I.O.; resources, K.L.W.
                               and J.W.C.; data curation, I.O.; writing—original draft preparation, I.O. and R.G.; writing—review
                               and editing, I.O., K.L.W., J.W.C., R.G. and R.H.Y.S.; visualization, I.O. and R.G.; supervision, K.L.W.,
                               J.W.C. and T.T.C. All authors have read and agreed to the published version of the manuscript.
                               Funding: This research is partially funded by TSSSU/HKUST/21/10, IsP/320/21 under the Innovation
                               and Technology Commission, and PF18-19412 under the Research Grants Council of Hong Kong.
                               Institutional Review Board Statement: Not applicable.
                               Informed Consent Statement: Informed consent was obtained from all subjects involved in the study.
                               Data Availability Statement: Data sharing not applicable.
                               Conflicts of Interest: The authors declare no conflict of interest.
Bioengineering 2023, 10, 851                                                                                                             15 of 15




References
1.    Shaffer, F.; Ginsberg, J.P. An overview of heart rate variability metrics and norms. Front. Public Health 2017, 5, 258. [PubMed]
2.    Li, P.; Benezeth, Y.; Nakamura, K.; Gomez, R.; Li, C.; Yang, F. An improvement for video-based heart rate variability measure-
      ment. In Proceedings of the 2019 IEEE 4th International Conference on Signal and Image Processing (ICSIP), Wuxi, China,
      19–21 July 2019; IEEE: Piscataway, NJ, USA, 2019; pp. 435–439.
3.    Huang, R.Y.; Dung, L.R. Measurement of heart rate variability using off-the-shelf smart phones. Biomed. Eng. Online 2016, 15, 11.
      [CrossRef] [PubMed]
4.    He, L.; Alam, K.S.; Ma, J.; Burkholder, E.; Chu, W.C.C.; Iqbal, A.; Ahamed, S.I. Remote Photoplethysmography Heart Rate
      Variability Detection Using Signal to Noise Ratio Bandpass Filtering. In Proceedings of the 2021 IEEE International Conference on
      Digital Health (ICDH), Chicago, IL, USA, 5–10 September 2021; IEEE: Piscataway, NJ, USA, 2021; pp. 133–141.
5.    Gudi, A.; Bittner, M.; van Gemert, J. Real-time webcam heart-rate and variability estimation with clean ground truth for evaluation.
      Appl. Sci. 2020, 10, 8630. [CrossRef]
6.    Mitsuhashi, R.; Iuchi, K.; Goto, T.; Matsubara, A.; Hirayama, T.; Hashizume, H.; Tsumura, N. Video-based stress level measurement
      using imaging photoplethysmography. In Proceedings of the 2019 IEEE International Conference on Multimedia & Expo
      Workshops (ICMEW), Shanghai, China, 8–12 July 2019; IEEE: Piscataway, NJ, USA, 2019; pp. 90–95.
7.    Wang, W.; Stuijk, S.; De Haan, G. A novel algorithm for remote photoplethysmography: Spatial subspace rotation. IEEE Trans.
      Biomed. Eng. 2015, 63, 1974–1984. [CrossRef] [PubMed]
8.    Martinez-Delgado, G.H.; Correa-Balan, A.J.; May-Chan, J.A.; Parra-Elizondo, C.E.; Guzman-Rangel, L.A.; Martinez-Torteya, A.
      Measuring Heart Rate Variability Using Facial Video. Sensors 2022, 22, 4690. [CrossRef] [PubMed]
9.    Qiao, D.; Zulkernine, F.; Masroor, R.; Rasool, R.; Jaffar, N. Measuring heart rate and heart rate variability with smartphone camera.
      In Proceedings of the 2021 22nd IEEE International Conference on Mobile Data Management (MDM), Online, 15–18 June 2021;
      IEEE: Piscataway, NJ, USA, 2021; pp. 248–249.
10.   De Haan, G.; Jeanne, V. Robust pulse rate from chrominance-based rPPG. IEEE Trans. Biomed. Eng. 2013, 60, 2878–2886. [CrossRef]
11.   Wang, W.; Den Brinker, A.C.; Stuijk, S.; De Haan, G. Algorithmic principles of remote PPG. IEEE Trans. Biomed. Eng. 2016, 64, 1479–1491.
      [CrossRef]
12.   Pai, A.; Veeraraghavan, A.; Sabharwal, A. HRVCam: Robust camera-based measurement of heart rate variability. J. Biomed. Opt.
      2021, 26, 022707. [CrossRef]
13.   Song, R.; Chen, H.; Cheng, J.; Li, C.; Liu, Y.; Chen, X. PulseGAN: Learning to generate realistic pulse waveforms in remote
      photoplethysmography. IEEE J. Biomed. Health Inform. 2021, 25, 1373–1384. [CrossRef]
14.   Yu, Z.; Li, X.; Zhao, G. Remote photoplethysmograph signal measurement from facial videos using spatio-temporal networks.
      arXiv 2019, arXiv:1905.02419.
15.   Lugaresi, C.; Tang, J.; Nash, H.; McClanahan, C.; Uboweja, E.; Hays, M.; Zhang, F.; Chang, C.; Yong, M.; Lee, J.; et al. Mediapipe:
      A framework for building perception pipelines. arXiv 2019, arXiv:1906.08172.
16.   Bruna, J.; Mallat, S. Invariant scattering convolution networks. IEEE Trans. Pattern Anal. Mach. Intell. 2013, 35, 1872–1886.
      [CrossRef] [PubMed]
17.   Andreux, M.; Angles, T.; Exarchakis, G.; Leonarduzzi, R.; Rochette, G.; Thiry, L.; Zarka, J.; Mallat, S.; Andén, J.; Belilovsky, E.; et al.
      Kymatio: Scattering Transforms in Python. J. Mach. Learn. Res. 2020, 21, 2256–2261.
18.   Addison, P.S.; Watson, J.N. A novel time–frequency-based 3D Lissajous figure method and its application to the determination of
      oxygen saturation from the photoplethysmogram. Meas. Sci. Technol. 2004, 15, L15. [CrossRef]
19.   Scholkmann, F.; Boss, J.; Wolf, M. An efficient algorithm for automatic peak detection in noisy periodic and quasi-periodic signals.
      Algorithms 2012, 5, 588–603. [CrossRef]
20.   Voss, A.; Schroeder, R.; Heitmann, A.; Peters, A.; Perz, S. Short-term heart rate variability—Influence of gender and age in healthy
      subjects. PLoS ONE 2015, 10, e0118308.
21.   Baevsky, R.M.; Chernikova, A.G. Heart rate variability analysis: Physiological foundations and main methods. Cardiometry 2017,
      10, 79863845. [CrossRef]
22.   Bobbia, S.; Macwan, R.; Benezeth, Y.; Mansouri, A.; Dubois, J. Unsupervised skin tissue segmentation for remote photoplethys
      mography. Pattern Recognit. Lett. 2019, 124, 82–90.
23.   Niu, X.; Han, H.; Shan, S.; Chen, X. VIPL-HR: A multi-modal database for pulse estimation from less-constrained face video. In
      Proceedings of the Asian Conference on Computer Vision, Perth, Australia, 2–6 December 2018; Springer: Berlin/Heidelberg,
      Germany, 2018; pp. 562–576.
24.   Soleymani, M.; Lichtenauer, J.; Pun, T.; Pantic, M. A multimodal database for affect recognition and implicit tagging. IEEE Trans.
      Affect. Comput. 2011, 3, 42–55.
25.   Stroop, J.R. Studies of interference in serial verbal reactions. J. Exp. Psychol. 1935, 18, 643. [CrossRef]
26.   Van Gent, P.; Farah, H.; van Nes, N.; van Arem, B. Analysing noisy driver physiology real-time using off-the-shelf sensors: Heart
      rate analysis software from the taking the fast lane project. J. Open Res. Softw. 2019, 7, 1–9.

Disclaimer/Publisher’s Note: The statements, opinions and data contained in all publications are solely those of the individual
author(s) and contributor(s) and not of MDPI and/or the editor(s). MDPI and/or the editor(s) disclaim responsibility for any injury to
people or property resulting from any ideas, methods, instructions or products referred to in the content.
