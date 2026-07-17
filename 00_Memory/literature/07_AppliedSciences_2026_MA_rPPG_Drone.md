Article

Feasibility of Drone-Mounted Camera for Real-Time MA-rPPG
in Smart Mirror Systems
Mohammad Afif Kasno 1,2, * , Yong-Sik Choi 1                       and Jin-Woo Jung 1, *

                                         1   Department of Computer Science and Artificial Intelligence, College of Advanced Convergence Engineering,
                                             Dongguk University, Seoul 04620, Republic of Korea
                                         2   Faculty of Electrical Technology and Engineering, Universiti Teknikal Malaysia Melaka,
                                             Melaka 76100, Malaysia
                                         *   Correspondence: mohammad.afif@utem.edu.my (M.A.K.); jwjung@dongguk.edu (J.-W.J.);
                                             Tel.: +82-2-2260-3812 (J.-W.J.)


                                         Featured Application
                                         A feasibility-stage experimental platform for evaluating real-time moving-average remote
                                         photoplethysmography (MA-rPPG) using a drone-mounted sensing assistant integrated
                                         with a smart mirror interface for flexible, contactless physiological monitoring. A previously
                                         validated smart mirror system is reused as a unified visualization and synchronization
                                         frontend, enabling controlled laboratory data acquisition and compared with MA-rPPG
                                         measurements obtained from a fixed desktop camera setup using the same model.

                                         Abstract
                                         Remote photoplethysmography (rPPG) enables contactless estimation of cardiovascular
                                         signals from video, but most existing studies assume a fixed, stationary camera. This
                                         study investigates the feasibility of performing real-time moving-average rPPG (MA-rPPG)
                                         using a drone-mounted camera, where platform motion, vibration, and viewing distance
                                         introduce additional challenges. Building on our previously validated real-time MA-
                                         rPPG smart mirror platform, we reuse the smart mirror interface as a unified frontend
                                         for visualization, synchronization, and logging while adapting the MA-rPPG pipeline to
                                         operate on live video streamed from an off-the-shelf DJI Tello micro-drone. Feasibility
                                         experiments were conducted with 10 participants under controlled indoor lighting and
                                         constrained flight conditions, where the drone maintained a stable hover in front of a
                                         standing subject and facial video was processed in real time to estimate heart rate from
                                         a forehead region of interest. To avoid cross-modality bias and clarify the effect of the
                                         aerial imaging platform, drone-derived MA-rPPG outputs were compared against a fixed
                                         desktop-camera MA-rPPG reference using the same trained model, enabling a controlled,
                                         like-for-like evaluation. The results indicate that continuous heart-rate estimation from a
Academic Editors: Rafael Morales,
                                         drone camera is feasible in our controlled hover-only setup, while agreement tended to
Lucia Billeci and Lidia Belmonte
Moreno
                                         vary with hover stability and effective facial resolution. This work is presented strictly as a
                                         feasibility-stage investigation and does not claim clinical validity. The findings provide an
Received: 24 December 2025
Revised: 2 February 2026
                                         experimental baseline and operating-envelope insight for future motion-robust rPPG on
Accepted: 5 February 2026                mobile and aerial health-sensing platforms.
Published: 27 February 2026
Copyright: © 2026 by the authors.        Keywords: drone-mounted camera; remote photoplethysmography (rPPG); moving-average
Licensee MDPI, Basel, Switzerland.       rPPG (MA-rPPG); contactless heart-rate monitoring; unmanned aerial vehicle (UAV); smart
This article is an open access article   mirror interface; feasibility study; real-time physiological sensing
distributed under the terms and
conditions of the Creative Commons
Attribution (CC BY) license.




Appl. Sci. 2026, 16, 2307                                                                                      https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                             2 of 17



                            1. Introduction
                                  Contactless physiological monitoring is increasingly positioned as an enabling ca-
                            pability for next-generation healthcare, telehealth, and human-centered intelligent en-
                            vironments, where continuous or opportunistic monitoring can be performed without
                            direct skin-contact sensors. Recent work emphasizes that AI-enhanced sensing systems
                            are becoming central to real-time monitoring, online analytics, and decision support in
                            personalized healthcare services and well-being management [1]. When such monitor-
                            ing occurs near people, practical deployment must also consider human acceptance and
                            comfort, particularly for mobile sensing platforms whose motion, distance, and trajectory
                            can influence perceived safety [2]. In parallel, smart mirror interfaces have emerged as
                            a practical “always-available” household or clinical-frontline display modality that can
                            host sensor-driven monitoring and interactive guidance, including contactless vital-sign
                            estimation and AI-assisted feedback [3].
                                  Within this broader landscape, remote photoplethysmography (rPPG) enables estima-
                            tion of cardiovascular signals from video by exploiting subtle pulse-related appearance
                            variations, providing a non-contact pathway for extracting heart rate and related parame-
                            ters. However, rPPG reliability remains highly sensitive to motion, illumination changes,
                            and region-of-interest (ROI) instability, which degrades signal-to-noise ratio and reduce
                            generalization beyond controlled settings. Recent algorithmic progress has therefore fo-
                            cused on improving robustness under motion, including approaches that explicitly model
                            motion effects during learning to better preserve physiological information under non-ideal
                            capture conditions [4]. To summarize the present feasibility study, this work treats rPPG
                            primarily as a camera-based physiological measurement modality whose strengths and
                            limitations are shaped by both imaging physics and system constraints [5], and this work
                            adopts the perspective that visual contactless physiological monitoring remains challeng-
                            ing in real-world and clinical workflows due to variability in subjects, environments, and
                            operational settings [6].

                            1.1. Contactless Physiological Sensing and rPPG
                                  A consistent conclusion across prior surveys is that contactless camera-based monitor-
                            ing offers clear promise for remote monitoring and ambient intelligence, but performance
                            is affected by practical constraints such as lighting variation, skin-tone diversity, ROI
                            tracking errors, and motion artifacts. Reviews of computer-vision-based vital sign moni-
                            toring highlight the broad opportunities and recurring failure modes across non-clinical
                            and clinical scenarios, underscoring the need for careful experimental design and realistic
                            feasibility framing [7]. Systematic analyses of camera-based vital-sign monitoring similarly
                            emphasize that robustness—rather than nominal accuracy under ideal conditions—often
                            determines whether systems translate to real settings [8]. More recent summaries of rPPG
                            advancements further reinforce that deep learning has improved performance in many
                            controlled benchmarks, while motion and illumination remain key barriers for deployment,
                            especially when capture geometry and camera stability cannot be guaranteed [9].

                            1.2. Motion Robustness and MA-rPPG
                                 To potentially reduce motion sensitivity, the field has progressed from classical signal-
                            processing pipelines toward end-to-end or hybrid deep architectures capable of disentan-
                            gling physiological signals from confounding variations. Recent models incorporate long-
                            range temporal modelling and structured channel interactions to better handle real-world
                            corruption in rPPG signals [10]. At the same time, practical deployments on embedded
                            or near-edge hardware demonstrate that real-time inference is achievable, but system-




                                                                                         https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                                3 of 17



                            level robustness still depends strongly on ROI stability, frame quality, and computational
                            constraints [11].
                                  Within this direction, moving-average rPPG (MA-rPPG) [4]—and more broadly,
                            motion-aware learning strategies—can be interpreted as a pragmatic attempt to stabi-
                            lize estimates under realistic perturbations. However, when the camera itself is mobile, the
                            motion problem compounds: even small platform jitter can introduce ROI scale changes,
                            compression noise, and periodic blur. These factors motivate feasibility-stage investiga-
                            tions that explicitly test whether continuous real-time estimation remains possible under
                            conservative operating envelopes rather than assuming a fixed-camera regime.

                            1.3. UAV-Based Sensing and Human Constraints
                                  Unmanned aerial vehicles (UAVs) provide a unique mobile sensing platform that can
                            reposition a camera dynamically and extend monitoring coverage beyond fixed installa-
                            tions. Early studies have explored cardiorespiratory monitoring from hovering UAVs and
                            identified stability and distance as critical factors that limit signal quality and measurement
                            reliability [12]. Subsequent work has examined heart-rate assessment from drone footage
                            in constrained scenarios and reinforced that feasibility is strongly conditioned on capture
                            geometry, resolution, and motion artifacts [13]. Related UAV videoplethysmography inves-
                            tigations similarly show that touchless monitoring from an aerial platform is possible in
                            principle, but fragile under non-ideal flight and imaging conditions [14].
                                  Beyond physiology, the broader medical robotics and human–machine interface litera-
                            ture argues that AI-integrated sensing and interaction must be designed with operational
                            constraints in mind—particularly when systems are intended to function in dynamic en-
                            vironments rather than controlled bench settings [15]. From an algorithmic perspective,
                            influential deep learning approaches such as DeepPhys introduced end-to-end video-based
                            physiological measurement with attention mechanisms targeting robustness under het-
                            erogeneous lighting and major motion, helping establish a foundation for learning-based
                            resilience [16]. In operational domains such as search-and-rescue, vision-based remote
                            vital-sign measurement has been proposed as a low-cost alternative to specialized sensors,
                            but the same works also emphasize that motion artifacts and illumination variability remain
                            dominant challenges on unmanned platforms [17].
                                  For this paper’s platform choice, low-cost micro-drones represent an attractive feasibil-
                            ity testbed but impose additional constraints. Studies using Tello-class drones for real-time
                            human motion tracking illustrate both the practicality of rapid prototyping and the real
                            limitations in video stability, range, and tracking performance that affect downstream
                            perception tasks [18]. At a higher level, surveys of UAV-based human detection and track-
                            ing further highlight the multi-factor difficulty of maintaining stable target capture under
                            viewpoint changes, motion blur, and scale variation—factors that are directly relevant to
                            face-centric physiological inference [19].

                            1.4. Gap and Feasibility Motivation
                                 Despite this progress, a key gap remains: most rPPG systems and evaluations implicitly
                            assume a stationary camera, whereas UAV deployment introduces platform-induced distor-
                            tions that can dominate the rPPG signal. In parallel UAV vision research, dedicated datasets
                            and benchmarking efforts show that aerial imaging produces unique degradation patterns
                            and tracking failures that differ substantially from ground-camera conditions, motivating
                            platform-specific robustness considerations [20]. Recent implementations of autonomous
                            UAVs for facial recognition and tracking in GPS-denied environments further underscore that
                            maintaining reliable face capture in flight requires substantial system engineering, stabilization,
                            and tracking logic—even before physiological inference is considered [21].



                                                                                            https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                             4 of 17



                                  From a healthcare AI viewpoint, there is also a broader trend toward integrating het-
                            erogeneous data streams (wearables, ambient sensors, imaging, and contextual signals) into
                            multimodal systems that support continuous monitoring and virtual coaching, but such
                            systems raise practical challenges in generalization, privacy, and operational validation [22].
                            Within human-facing interfaces, smart mirrors are increasingly explored as interactive, in-
                            tuitive “front-end consoles” for remote control and guidance, and mirror-based interaction
                            research suggests that mirror-centric interfaces can support natural user engagement and
                            feedback loops without imposing additional device burden [23].
                                  Finally, feasibility-stage rPPG work must clearly distinguish between technical feasibil-
                            ity and regulated medical validity. Studies that evaluate camera-based monitoring against
                            regulated devices demonstrate that camera-based measurement can approach practical
                            error ranges in controlled settings while still requiring careful framing about intended use,
                            limitations, and validation scope [24]. Therefore, for UAV-based rPPG, an appropriate
                            scientific contribution at this stage is not clinical claims, but a tightly scoped feasibil-
                            ity evaluation that clarifies the operational envelope and dominant failure modes under
                            controlled conditions.
                                  In this manuscript, we investigate the feasibility of real-time MA-rPPG using a drone-
                            mounted RGB camera in controlled indoor trials. Unlike adding additional fixed cameras,
                            a drone-mounted camera, DJI Tello (SZ DJI Technology Co., Ltd., Shenzhen, China) allows
                            flexible repositioning in principle, which we treat here as a system-design motivation rather
                            than a demonstrated advantage, making it suitable as a mobile sensing extension rather
                            than a stationary replacement. We reuse an existing smart mirror interface as a unified
                            frontend for experiment initiation, visualization, and synchronized logging [3], while the
                            scientific focus remains on whether a drone camera stream can support stable ROI capture
                            and continuous MA-rPPG inference under constrained hovering conditions. To avoid
                            cross-modality bias in reference selection, drone-derived MA-rPPG outputs are compared
                            against a fixed desktop-camera which is a standard HD webcam MISP-REM-DZL-V-0004
                            (Logitech International S.A., Lausanne, Switzerland) MA-rPPG reference using the same
                            trained model, enabling a controlled, like-for-like evaluation of aerial imaging effects.

                            1.5. Contributions
                                 The contributions of this feasibility study are as follows:
                            1.   Drone-based real-time MA-rPPG pipeline: A lab-scale real-time pipeline that performs
                                 MA-rPPG inference from a micro-drone video stream under constrained hovering
                                 conditions, implemented with a smart-mirror-based console for repeatable experiment
                                 control and live monitoring [3].
                            2.   Controlled, like-for-like evaluation strategy: A feasibility evaluation that compares
                                 drone-derived MA-rPPG outputs against a fixed desktop-camera MA-rPPG reference
                                 using the same trained model, isolating the impact of aerial capture geometry, stability,
                                 and effective facial resolution on the estimated heart-rate trend.
                            3.   Operational-envelope insights for UAV physiological sensing: Feasibility observa-
                                 tions linking estimation stability to UAV operational constraints and human-centered
                                 considerations (e.g., capture distance, micro-vibration, tracking stability, comfort),
                                 grounded in prior evidence that UAV proximity and motion parameters influence
                                 both perception performance and user experience [2,12–14,19–21].

                            2. Proposed System
                            2.1. Overview: System Architecture and Implementation Baseline
                                 This feasibility study evaluates whether real-time MA-rPPG heart-rate estimation
                            can be performed using a DJI Tello drone camera stream under controlled indoor hover



                                                                                         https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                              5 of 17



                            conditions, and whether the estimated BPM shows qualitatively comparable trend behavior
                            under the same model and controlled conditions with a fixed desktop-camera MA-rPPG
                            reference using the same trained model. This reference design enables a controlled, like-for-
                            like comparison that isolates the impact of the aerial imaging platform without introducing
                            cross-modality bias from contact-based or wearable sensors. To accelerate development
                            and ensure a stable experimental console, we reuse our previously validated real-time
                            smart mirror platform primarily as a frontend layer for visualization, trial control, syn-
                            chronization, and logging, rather than as a research contribution in this manuscript [3].
                            The baseline smart mirror system architecture (GPU-enabled edge computing, GUI-
                            driven start/stop workflow, and real-time physiological inference integration) follows our
                            prior implementation.
                                  In the present study, the smart mirror platform serves as an interface for sequential
                            runs acquiring video streams from the drone-mounted camera and a fixed desktop camera
                            positioned in front of the subject. Both video streams are processed using the same MA-
                            rPPG deep learning model, ensuring that observed differences in estimated heart-rate
                            trends arise from imaging geometry, motion characteristics, and platform stability rather
                            than algorithmic or modality differences.
                                  Compared with our earlier implementation on a desktop workstation running Ubuntu
                            20.04 LTS with an NVIDIA RTX 4060 Ti GPU (NVIDIA Corporation, Santa Clara, CA, USA),
                            the current system is deployed on an upgraded desktop workstation running Ubuntu
                            22.04 LTS with an NVIDIA RTX 5070 Ti GPU (NVIDIA Corporation, Santa Clara, CA, USA),
                            enabling improved computational headroom for concurrent video processing and real-time
                            inference. The overall system architecture and data flow are illustrated in Figure 1.




                            Figure 1. Hardware Setup of (a) Smart Mirror (b) HD Webcam (c) DJI Tello Drone.

                                 High-level architecture setup:
                            1.   Drone video stream (input A): DJI Tello RGB frames Wi-Fi streamed to the host PC.
                            2.   Desktop camera stream (input B): Fixed RGB camera capturing the participant’s face
                                 from a frontal viewpoint.




                                                                                          https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                             6 of 17



                            3.    MA-rPPG inference: Face ROI extraction and MA-rPPG-based BPM estimation per-
                                  formed in realtime for both video streams using the same trained deep learning model,
                                  following the system setup described in [3].
                            4.    Console + logging: Smart mirror GUI displays live status and records timestamped
                                  outputs from both sources.

                            2.2. Drone-Based MA-rPPG (DJI Tello Video → BPM)
                            2.2.1. Rationale and Operating Envelope (Feasibility-Stage)
                                 In this study, the DJI Tello operates indoors and maintained in stable hover in front
                            of a standing participant to reduce micro-vibration, viewpoint drift, and motion blur.
                            The drone’s camera stream is delivered to the host workstation through a Wi-Fi link and
                            exposed to downstream modules as a lightweight HTTP-based frame service. To provide
                            a stationary reference for feasibility comparison, a fixed desktop RGB camera is used to
                            capture facial video under the same indoor environment and lighting configuration. To
                            keep the scope of this feasibility-stage study focused, drone-based and desktop-camera-
                            based recordings are acquired in separate runs rather than simultaneously. Both recordings
                            are processed offline or online using the same MA-rPPG deep learning model and identical
                            preprocessing settings, ensuring that observed differences in estimated heart-rate trends
                            primarily reflect imaging geometry, platform motion characteristics, and capture stability
                            rather than algorithmic or modality differences. This design goal of this feasibility-stage
                            study is not to maximize accuracy under unconstrained flight or enforce strict temporal
                            synchronization, but to verify whether continuous, real-time MA-rPPG inference remains
                            operational and yields interpretable trend outputs when the camera source is an aerial
                            platform rather than a fixed webcam. The resulting operating envelope of the proposed
                            system is illustrated in Figure 2.




                            Figure 2. Operating Envelope of proposed smart mirror system. The displayed interface supports
                            bilingual operation (Korean/English), as described in [3].

                            2.2.2. Implementation Summary (Two-Stage Pipeline)
                               To minimize coupling between drone streaming and physiological inference, the drone
                            MA-rPPG implementation is deployed as two decoupled backend services:
                            (1)   a Drone Camera GUI Visualizer


                                                                                         https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                               7 of 17



                            (2)   a MA-rPPG Inference Services
                                 This separation allows the Tello stream to run “as fast as available,” while the inference
                            loop enforces a stable effective sampling rate and rolling window length W, improving
                            repeatability for feasibility trials. Figure 3 illustrates the two-stage real-time pipeline,
                            where video acquisition and decoding operate at the drone frame rate (≈30 fps), while
                            MA-rPPG inference is executed in a controlled loop using snapshot pulling and sliding-
                            window analysis. This design prevents queue accumulation and is intended to allow the
                            reported BPM values (1 Hz) reflect stable physiological estimates rather than raw frame-rate
                            limitations. The terminology used in the drone-based MA-rPPG system is summarized in
                            Table 1.




                            Figure 3. Two-stage pipeline schematic with frame rates. Dashed boxes indicate backend processing
                            modules, solid arrows denote data flow, and annotated values indicate effective frame or update
                            rates at each stage.

                            Table 1. Terminology Used in Drone-Based MA-rPPG System.

                                  Terminology                                    Description
                                       VD            Continuous Wi-Fi video stream acquired from the DJI Tello drone
                                      I (t)                    Decoded RGB video frame obtained at time t
                                      Î (t)            Most recent valid decoded frame stored in shared memory
                                      f video        Video acquisition and decoding rate from drone camera (≈30 fps)
                                      Φ(·)            Frame acquisition operator applied to the drone video stream
                                   Ψ JPEG (·)                 JPEG snapshot encoding operator for inference
                                   Ψ MJPEG (·)         MJPEG encoding operator for continuous GUI visualization
                                    EJ P E G                  Service endpoint returning ΨJPEG ( Î (t))(≈30 fps)
                                   EMJ P E G                 Service endpoint returning ΨMJPEG ( Î (t))(≈30 fps)
                                      f pull                 Snapshot pull rate by MA-rPPG inference service
                                       W                  Temporal window frames used for MA-rPPG inference
                                     f update                    BPM update and logging frequency (1 Hz)
                                      S(t)                          System execution state (ON or OFF)
                                      L(·)              Mutual-exclusion operator for safe shared-memory access

                            Service 1: Drone Frame Provider (DJI Tello → MJPEG + JPEG)
                                The Drone Frame Provider is responsible only for robust acquisition and lightweight
                            publishing of frames from the DJI Tello. It continuously decodes the Wi-Fi video stream,


                                                                                           https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                            8 of 17



                            maintains only the latest valid frame in memory, and exposes two HTTP endpoints: (i) an
                            MJPEG stream for real-time visualization in the smart mirror GUI, and (ii) a single-frame
                            JPEG snapshot endpoint for downstream inference (Algorithm 1). This “latest frame”
                            design prevents backlog growth and isolates video jitter from inference timing.

                             Algorithm 1. Drone Video Acquisition and Frame Publishing
                             Input:
                             VD —DJI Tello Wi-Fi video stream
                             Output:
                             EMJ P E G —Continuous MJPEG visualization stream
                             EJ P E G —Latest-frame JPEG snapshot
                             Begin Algorithm DroneFrameProvider
                             1 Establish a wireless connection with the DJI Tello drone and initialize VD .
                             2 Activate the onboard camera and start video streaming.
                               2.1 Set video acquisition/decoding rate f video ≈ 30 fps
                             3 Initialize the frame acquisition operator Φ(·).
                             4 Set Î (t) ← ∅ , and set the system state S(t) ← ON .
                             5 While Î (t) = ∅ do
                               5.1 Acquire a frame I (t) ← Φ(V D ) .
                               5.2 If I(t) is valid, set Î(t) ← I(t) .
                             6 While S(t) = ON do
                               6.1 Acquire a frame I (t) ← Φ(V D ) .
                               6.2 If I (t) is invalid, continue.
                               6.3 Apply mutual exclusion L( Î (t)).
                               6.4 Update the latest frame Î (t) ← I (t) .
                                  //overwrite previous frame
                               6.5 Release mutual exclusion L( Î (t)).
                             7 Provide concurrent service interfaces:
                               7.1 EMJ P E G ←Ψ MJPEG Î(t) .
                                                               

                               7.2 EJ P E G ←Ψ JPEG Î(t) .
                                                           

                             8 Upon receiving a stop signal, set S(t) ← OFF and release all resources.
                             End Algorithm DroneFrameProvider

                                 Practical interfaces note (implementation-level): the inference service pulls the most
                            recent snapshot from a specific fixed URL to avoid direct dependency on the drone SDK
                            inside the inference process.

                            Service 2: MA-rPPG Inference (JPEG Snapshots → BPM) and Reuse of Prior Real-Time Backend
                                  The MA-rPPG inference loop follows the same real-time design principles as our
                            validated smart mirror backend, including persistent processing with temporal buffers,
                            bandpass filtering (0.7–3.5 Hz), and peak-based BPM estimation, as detailed in the Sensors
                            real-time deployment and persistent GPU-threaded inference described in our previous
                            work [3]. In the present work, the primary adaptation lies in the input source and execution
                            schedule. Instead of acquiring frames from a local webcam thread, the inference service
                            periodically pulls the most recent JPEG snapshot from the Drone Camera GUI Visualizer at
                            a controlled snapshot pull rate fpull (approximately 30 Hz). Pulled frames are appended to
                            a sliding temporal buffer corresponding to a window length W which defines the effective
                            observation interval for MA-rPPG inference.
                                  Within each window, the MA-rPPG model processes high-rate frame sequences
                            to estimate the underlying blood volume pulse signal. BPM values are then derived



                                                                                        https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                              9 of 17



                            from the windowed signal and updated at a fixed reporting and logging frequency
                            fupdate = 1 Hz. This design ensures that the reported BPM reflects a temporally sta-
                            ble physiological estimate rather than instantaneous frame-level fluctuations. Importantly,
                            the 1 Hz update rate refers to the BPM output and logging frequency, not the underlying
                            video acquisition or snapshot pull rates.
                                 This two-stage “provider → inference” execution model preserves modularity and
                            timing isolation between video acquisition and physiological inference, consistent with
                            the architectural principles emphasized in our prior smart mirror system, while enabling
                            robust real-time MA-rPPG operation on a drone-based video source.

                            Service 3: Frontend Visualization, BPM Polling, and Logging
                                  Frontend interaction follows the same polling-based smart mirror pattern reported
                            in our previous work [3], where the GUI starts and stops the backend services, displays
                            the live video stream, and polls the latest results at a fixed interval (1 Hz). For this drone
                            feasibility study, the smart mirror panel was extended to (i) display drone rPPG BPM, and
                            (ii) provide a recording control to log synchronized time-series samples. Concretely, the
                            GUI polls the drone pipeline and service via REST endpoints, and the CSV logger records
                            one row per second for later alignment and analysis.

                            2.3. Experimental Flowchart (Trial Execution Procedure)
                                  Each experimental trial follows a standardized operational sequence, as summarized
                            in Figure 4, to ensure repeatability and consistent synchronization from drone-based MA-
                            rPPG estimation. At the beginning of each trial, the system is initialized by launching the
                            graphical user interface (GUI) console and activating the MA-rPPG processing service. This
                            initialization phase ensures that all software components are active and ready to receive
                            data streams before the experiment proceeds.


                                                   Start


                                    Initialize system: GUI console and
                                             Backend MA-rPPG


                                   Drone readiness: Power on DJI Tello;
                                   start stream & confirm stable frame


                                   No            Stable?
                                                   Yes

                                 Positioning: Stand participant facing the
                                         drone & stabilize hover


                                  Start realtime estimation of MA-rPPG
                                            BPM and recording


                                                 Enough?              No
                                                   Yes

                                  Save output as csv file with timestamps


                                                   Stop


                            Figure 4. Frontend Visualization, BPM Polling, and Logging.



                                                                                          https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                            10 of 17



                                 Next, drone readiness is assessed by powering on the DJI Tello, initiating the video
                            stream, and confirming stable frame reception at the host. If instability is detected in drone
                            data streams, the system remains in the readiness check stage until reliable connectivity
                            is achieved. Once the drone is confirmed to be stable, the participant is positioned facing
                            the drone, and the DJI Tello is placed at the target camera-to-face distance. The drone is
                            maintained in a stable hover to minimize viewpoint fluctuations and motion artifacts prior
                            to physio-logical signal estimation.
                                 Recording is then initiated by pressing the “Start” control in the GUI console, which
                            triggers synchronized logging of the drone video stream for MA-rPPG processing stream.
                            During this phase, the MA-rPPG algorithm runs continuously in an online manner, pro-
                            ducing real-time BPM estimates while the drone maintains hover. Live BPM values and
                            system status indicators are displayed on the GUI throughout the recording window.
                                 After a sufficient recording duration is reached, the trial is terminated via the GUI con-
                            sole. Data acquisition is stopped, and the drone video stream is safely shut down. Finally,
                            all outputs are stored as timestamped comma-separated value (CSV) files, including the
                            MA-rPPG-derived BPM series, enabling subsequent temporal alignment and quantitative
                            analysis in the Section 3. Video demonstrations of the proposed system are available as
                            Supplementary Materials.

                            3. Feasibility Results and Analysis
                            3.1. Real-Time Operational Feasibility
                                  All feasibility trials were executed using the standardized operational sequence con-
                            sisting of system initialization, Tello video stream readiness, stable indoor hover, and
                            synchronized recording via the smart mirror graphical user interface (GUI). During each
                            trial, the frontend polled the drone MA-rPPG heart-rate stream at 1 Hz, and the logger
                            stored one timestamped record per second. Across the collected dataset (10 participants),
                            the system maintained continuous runtime operation throughout each standardized 60 s
                            evaluation window, including:
                            (i) stable drone video frame reception,
                            (ii) continuous face ROI tracking and MA-rPPG inference, and
                            (iii) synchronized display and CSV logging at 1 Hz.
                                These trials showed end-to-end runtime operation for the 60 s window in our setup.
                            We did not observe logging interruptions during the recorded sessions.

                            3.2. Representative MA-rPPG Time-Series Comparison (PC vs. Drone)
                                 To illustrate the qualitative behavior of MA-rPPG signals obtained from fixed and
                            aerial imaging platforms, A representative example of 60 s heart-rate time-series data
                            derived from a desktop camera and a drone-mounted camera for a single participant.
                            The two recordings were acquired in separate runs under comparable resting conditions
                            and processed using the same MA-rPPG model and inference pipeline. See Figure 5.
                                 The plots demonstrate that both configurations produce suitable for feasibility-
                            stage evaluation heart-rate trajectories within a similar range, while differences in
                            signal smoothness and mean level are observable. In particular, the drone-based MA-
                            rPPG signal exhibits greater short-term variability and occasional offset relative to
                            the desktop-camera estimate, reflecting the influence of aerial imaging factors such as
                            hover stability, effective facial resolution, and video compression. This representative
                            example highlights that, although drone-mounted MA-rPPG does not replicate fixed-
                            camera behavior exactly, it can generate continuous and interpretable heart-rate trends
                            suitable for feasibility-stage evaluation.




                                                                                         https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                               11 of 17




                            Figure 5. Representative participant 4; 60 s MA-rPPG heart-rate time series from (a) drone-mounted
                            and (b) PC-based cameras (separate runs).

                            3.3. Window-Level Heart-Rate Agreement Across Participants
                                 Drone-mounted and desktop-camera MA-rPPG recordings were acquired in sepa-rate
                            runs rather than simultaneously. Accordingly, agreement analysis was performed at the
                            window level, using the mean heart rate computed over a standardized 60 s segment
                            for each participant, rather than point-wise temporal alignment. This approach isolates
                            platform-induced estimation differences under comparable resting conditions and is consis-
                            tent with the feasibility-stage scope of this study. To avoid subjective selection of analysis
                            segments while accounting for inter-trial variability, an automatic stability-based trimming
                            strategy was adopted. For each recording, a rolling standard deviation of the BPM signal
                            (10 s window) was computed. The analysis window was defined as the first continuous
                            60 s segment occurring after the BPM variability stabilized below a predefined threshold
                            (5 bpm) for at least 10 s. This rule was applied identically to both drone-mounted and




                                                                                            https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                               12 of 17



                            desktop-camera MA-rPPG recordings across all participants, supporting repeatability of
                            the analysis procedure while excluding initialization and end-of-trial artifacts.
                                  All recordings were standardized to a 60 s evaluation window following rule-based
                            trimming as described above. For each participant, agreement between drone-based and
                            desktop-camera MA-rPPG was quantified using descriptive statistics and the mean absolute
                            error (MAE), computed from the 60 s mean heart-rate values.
                                  Table 2 summarizes the window-level heart-rate agreement for all 10 participants.
                            Across the dataset, MAE values ranged from 3.15 bpm to 17.68 bpm, indicating substan-
                            tial inter-participant variability. Participants with smaller MAE values exhibited closer
                            agreement between drone-mounted and desktop-camera MA-rPPG estimates, while larger
                            errors were observed in cases where drone-based measurements deviated more strongly
                            from the fixed-camera reference. These results demonstrate that, at the window level,
                            drone-mounted MA-rPPG can produce heart rate estimates of comparable magnitude to a
                            fixed camera, while highlighting variability attributable to subject- and platform-specific
                            factors such as hover stability, effective facial resolution, and video compression effects.

                            Table 2. Window-level heart-rate agreement between drone-mounted and desktop-camera MA-rPPG
                            (60 s mean values).

                                                         PC MA-rPPG          Drone MA-rPPG
                                 Participant                                                               MAE (bpm)
                                                         Mean (bpm)            Mean (bpm)
                                Participant 1               75.08                   92.77                      17.68
                                Participant 2               66.32                   69.47                       3.15
                                Participant 3               83.12                   78.03                       5.08
                                Participant 4               72.18                   66.25                       5.93
                                Participant 5               70.85                   64.68                       6.17
                                Participant 6               80.72                   77.17                       3.55
                                Participant 7               82.53                   74.13                       8.40
                                Participant 8               72.52                   75.77                       3.25
                                Participant 9               67.98                   82.52                      14.53
                                Participant 10              65.17                   75.72                      10.55

                            3.4. Bland–Altman Analysis
                                  To further assess agreement between drone-mounted and desktop-camera MA-rPPG
                            at the window level, a Bland–Altman analysis was performed using the 60 s mean heart-rate
                            values for all participants (n = 10). For each participant, the difference between drone-based
                            and PC-based MA-rPPG estimates (Drone − PC) was plotted against the mean of the two
                            measurements. The analysis yielded a mean difference of +2.00 bpm, indicating a small
                            average offset between the two platforms. The standard deviation of the differences was
                            9.42 bpm, resulting in 95% limits of agreement ranging from −16.45 bpm to +20.46 bpm, as
                            illustrated in Figure 6.
                                  The Bland–Altman plot reveals substantial inter-participant variability, with both
                            overestimation and underestimation observed across the dataset. No clear proportional
                            bias with respect to the mean heart rate was evident within the evaluated range. These
                            findings indicate that, while the average difference between drone-mounted and desktop-
                            camera MA-rPPG is small, agreement varies considerably between individuals.
                                  This variability is consistent with the feasibility-stage scope of the study and reflects
                            the sensitivity of drone-based MA-rPPG to aerial imaging conditions such as hover stability,
                            effective facial resolution, and video compression. Nonetheless, the results demonstrate
                            that drone-mounted MA-rPPG can produce window-level heart rate estimates that are
                            comparable in magnitude to a fixed-camera reference, consistent with feasibility-stage
                            operation under hover-only conditions of the proposed approach.



                                                                                            https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                               13 of 17




                            Figure 6. Bland–Altman analysis of window-level heart rate estimates derived from drone-mounted
                            and desktop-camera MA-rPPG. Each point represents the 60 s mean heart rate for one participant
                            (n = 10). The solid line indicates the mean difference (Drone − PC), and the upper and lower lines
                            denote the 95% limits of agreement.

                            4. Discussion: Limitations and Practical Considerations
                                 This study is intentionally framed as a feasibility-stage investigation of drone-mounted
                            MA-rPPG rather than a validation of clinical accuracy. The objective is to determine whether
                            a micro-drone camera stream can sustain stable face ROI capture and continuous MA-rPPG
                            inference in real time, and how its estimates compare in a like-for-like manner against a
                            fixed desktop-camera MA-rPPG reference using the same trained model. Consistent with
                            the Bland–Altman results, the average difference can be small while agreement remains
                            highly participant-dependent, indicating that feasibility is demonstrated, but robustness is
                            not yet guaranteed across users and conditions.

                            4.1. Operating Envelope: Hover-Only Feasibility (No Dynamic Flight)
                                 A key limitation is that all drone trials were intentionally conducted under stable
                            indoor hovering, with conservative distance and minimal motion, to reduce confounding
                            motion artifacts and establish a baseline feasibility envelope. Therefore, the presented
                            results should not be interpreted as performance during dynamic flight, where platform
                            translation, yaw rotation, and rapid scale changes can dominate ROI instability and degrade
                            rPPG signal-to-noise ratio. A comprehensive characterization of operational limits will
                            require systematic evaluation across hovering and controlled motion conditions, including
                            translational movement, rotational dynamics, and vibration or airflow-induced perturba-
                            tions. Such investigations are essential for quantifying the robustness of drone-mounted
                            rPPG under realistic flight dynamics and prioritized as future work.

                            4.2. Platform-Induced Video Degradation: Motion, Compression, and Camera Auto-Processing
                                 Even during hover, drone-mounted acquisition is susceptible to micro-vibrations,
                            slight viewpoint drift, motion blur, and intermittent scale changes, which destabilize the
                            facial ROI and reduce the effective pulsatile signal amplitude. In addition, low-cost micro-
                            drones typically transmit video through an onboard pipeline that includes color-space



                                                                                            https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                                14 of 17



                            conversion, automatic exposure/white balance, and H.264 compression, all of which can
                            attenuate subtle chromatic variations used by rPPG. These factors provide a plausible
                            explanation for participant-dependent disagreement and occasional offsets relative to a
                            fixed camera, because rPPG assumptions are most valid under stable optics, stable ROI,
                            and minimally compressed imagery.

                            4.3. “1 Hz” Clarification: Reporting/Logging Rate vs. Underlying Video Sampling
                                 The use of a 1 Hz update rate in this study refers to the output reporting and visualiza-
                            tion frequency, rather than the camera acquisition rate or the internal temporal sampling
                            used by the MA-rPPG inference pipeline. The drone video stream operates at the native
                            frame rate (≈30 fps in this feasibility setup), while MA-rPPG inference is performed over
                            sliding temporal windows. A stabilized BPM estimate is then published once per second
                            for graphical display and CSV logging. This design choice prioritizes output stability and
                            reduces short-term jitter, which is appropriate for feasibility-stage evaluation focused on
                            continuous heart-rate trend monitoring, rather than beat-to-beat rhythm analysis.

                            4.4. Window-Level BPM vs. Beat-to-Beat Estimation
                                 The present pipeline reports window-level BPM derived from band-limited pulse
                            traces within each temporal buffer. This is appropriate for feasibility validation of con-
                            tinuous estimation, but it is not equivalent to beat-to-beat (inter-beat interval) analysis,
                            which would require (i) higher-fidelity pulse waveform recovery, (ii) stricter timing control
                            and synchronization, and (iii) robust peak detection under motion and compression. For
                            these reasons, beat-to-beat estimation is deferred to future work, where improved imaging
                            stability and signal-quality assessment can support reliable inter-beat interval extraction.
                            Such extensions may incorporate waveform-quality indices and confidence-based gating
                            mechanisms to ensure reliable peak detection prior to beat-level reporting.

                            4.5. Human Factors in Close-Proximity UAV Monitoring
                                  Practical deployment is constrained not only by signal quality but also by human
                            comfort and perceived safety during close-range UAV operations. Even in low-risk indoor
                            environments, the presence of a nearby aerial platform can elicit mild stress or anticipa-
                            tory responses that transiently influence heart rate, thereby confounding measurements
                            intended to reflect resting or baseline physiological states.
                                  Accordingly, this feasibility study was conducted under conservative hovering con-
                            ditions with minimal motion, with the objective of isolating imaging- and signal-related
                            factors while reducing behavioral and psychological confounds. Individual tolerance to
                            UAV proximity nevertheless varies, highlighting the importance of considering human
                            factors alongside signal robustness in the design of future systems.
                                  Importantly, the present findings are not intended to generalize high-stress operational
                            contexts, such as combat, emergency response, or disaster scenarios, where elevated cog-
                            nitive and emotional load, environmental hazards, and ethical constraints fundamentally
                            alter both physiological dynamics and system requirements. Investigation of such scenarios
                            lies beyond the scope of this controlled feasibility study where it is meant to be the extended
                            measurement possibility of smart mirror with the integration of assistant drone. Therefore,
                            such context would require dedicated experimental protocols, domain-specific safeguards,
                            and interdisciplinary validation.

                            4.6. Inter-Participant Variability and Limited Reliability Inference
                                Although the participant count has been expanded (feasibility scale), the dataset
                            remains insufficient for strong subgroup inference. The Bland–Altman analysis shows that
                            even when average bias is modest, the spread can be large, indicating that performance is


                                                                                             https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                              15 of 17



                            not uniformly reliable across individuals. Possible contributors include differences in facial
                            ROI texture, skin optical properties, subtle head motion, and effective facial resolution
                            captured by the drone camera. This reinforces that feasibility is established at the system
                            level, but robust generalization remains an open engineering and modelling problem.

                            4.7. Practical Application Framing: Mobile Sensing Extension, Not a Stationary Camera Replacement
                                  In indoor environments where fixed cameras are readily available, the practical role
                            of a drone-mounted camera should be understood not as a replacement for stationary
                            sensing infrastructure, but as a mobile sensing extension. By virtue of its mobility, an
                            aerial platform can adjust viewpoint, potentially reduce partial occlusions, and provide
                            opportunistic coverage in locations where fixed installations are impractical, constrained,
                            or temporarily unavailable, without requiring permanent modification of the environment.
                                  Within this context, the contribution of the present work lies in demonstrating the
                            technical feasibility of extending MA-rPPG-based heart-rate estimation to a mobile aerial
                            viewpoint under controlled conditions. More demanding application domains—such
                            as field triage, emergency response, or disaster environments—introduce fundamentally
                            different constraints related to flight dynamics, subject state, safety, and ethics. As such,
                            these scenarios are beyond the scope of the current feasibility study and are more appropri-
                            ately addressed in future investigations with dedicated experimental designs.

                            5. Conclusions and Future Work
                                 This paper investigated the feasibility of real-time heart-rate estimation using a drone-
                            mounted camera and a moving-average rPPG (MA-rPPG) pipeline under controlled indoor
                            conditions. By integrating a DJI Tello micro-drone with an existing real-time smart mirror
                            interface for trial control, live visualization, and synchronized logging, we demonstrated
                            that continuous MA-rPPG inference from an aerial video source is technically achievable
                            during stable hovering. To avoid cross-modality bias and isolate the effect of the aerial
                            imaging platform, drone-derived MA-rPPG estimates were compared against a fixed
                            desktop-camera MA-rPPG reference using the same trained model, enabling a like-for-like
                            evaluation of platform-induced degradation.
                                 Across participants, the feasibility results show that drone-mounted MA-rPPG can
                            produce physiologically plausible, continuous window-level BPM trends, but agreement
                            remains strongly participant-dependent, with substantial variability even when average
                            bias is small. These outcomes support the conclusion that drone-based rPPG is a viable
                            research direction for mobile physiological sensing, while also underscoring that robustness
                            to platform motion, compression artifacts, and ROI instability is the central barrier to
                            practical reliability. Importantly, this work makes no claim of clinical validity; it provides
                            an experimental baseline that clarifies the operating envelope and dominant failure modes
                            for a micro-drone camera under conservative indoor hovering.
                                 Future work will extend the present feasibility study along several complementary
                            directions. First, experimental conditions will be expanded beyond stable hover to include
                            controlled motion profiles, such as translational and rotational movements, as well as
                            systematic vibration and airflow perturbations, to quantify performance degradation under
                            progressively realistic drone dynamics. Second, intra-subject repeated-session measure-
                            ments conducted across multiple time points will be incorporated to assess reproducibility
                            and longer-term stability, which are not addressed in the current feasibility dataset.
                                 Third, the analysis will be extended from window-level BPM estimation toward higher-
                            resolution temporal characterization, including exploration of beat-to-beat information
                            where feasible. This will require improved waveform fidelity, signal-quality assessment,
                            and confidence-based gating mechanisms to ensure reliable peak detection prior to beat-



                                                                                           https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                                           16 of 17



                                 level reporting. Finally, overall system robustness will be further enhanced through both
                                 sensing and modelling improvements, including evaluation of aerial platforms with higher-
                                 fidelity imaging and control, tighter facial ROI stabilization and tracking, and the integra-
                                 tion of rPPG models designed to be more resilient to motion- and compression-induced
                                 artifacts in mobile video streams.
                                       Overall, this feasibility study establishes that drone-mounted MA-rPPG can run in
                                 real time and produce interpretable heart-rate trends under a conservative hover envelope,
                                 while clearly delineating the technical, human-factor, and validation challenges that must
                                 be resolved before such systems can progress beyond feasibility-stage experimentation.

                                 Supplementary Materials: Feasibility of DJI Tello Drone Camera for real-time MA-rPPG with Smart
                                 Mirror System. https://www.youtube.com/shorts/XuX1cEFz46M (accessed on 31 January 2026).
                                 Feasibility of HD Webcam Camera for real-time MA-rPPG with Smart Mirror System. https://www.
                                 youtube.com/shorts/-lAFdtdqsoI (accessed on 31 January 2026).

                                 Author Contributions: Conceptualization, M.A.K. and J.-W.J.; methodology, M.A.K.; software,
                                 M.A.K.; validation, M.A.K.; formal analysis, M.A.K.; investigation, M.A.K.; resources, M.A.K.; data
                                 curation, M.A.K.; writing—original draft preparation, M.A.K.; writing—review and editing, M.A.K.;
                                 visualization, M.A.K.; supervision, J.-W.J.; project administration, Y.-S.C.; funding acquisition, J.-W.J.
                                 All authors have read and agreed to the published version of the manuscript.

                                 Funding: This research was financially supported by the Ministry of Trade, Industry and Energy
                                 (MOTIE) and Korea Institute for Advancement of Technology (KIAT) through the International
                                 Cooperative R&D program. (Project No. P0030503), by the Ministry of Trade, Industry and Energy
                                 (MOTIE) and Korea Institute for Advancement of Technology (KIAT) through the International
                                 Cooperative R&D program. (Project No. P0026318), by the MSIT (Ministry of Science and ICT),
                                 Korea, under the ITRC (Information Technology Research Center) support program (IITP-2026-
                                 2020-0-01789) supervised by the IITP (Institute for Information & Communications Technology
                                 Planning & Evaluation), by the Artificial Intelligence Convergence Innovation Human Resources
                                 Development (IITP-2026-RS-2023-00254592) supervised by the IITP (Institute for Information &
                                 Communications Technology Planning & Evaluation), and by the Commercialization Promotion
                                 Agency for R&D Outcomes (COMPA) grant funded by the Korea government (Ministry of Science
                                 and ICT) (2710086167).

                                 Institutional Review Board Statement: This work was conducted as a minimal-risk, non-clinical
                                 feasibility study in a controlled laboratory setting. In accordance with institutional guidance at
                                 Dongguk University and applicable regulations in the Republic of Korea, formal IRB review was not
                                 required for this study design. All procedures followed the principles of the Declaration of Helsinki
                                 (1975, revised 2013).

                                 Informed Consent Statement: Written informed consent was obtained from all participants involved
                                 in the study.

                                 Data Availability Statement: The data presented in this study are available from the corresponding
                                 author upon reasonable request, subject to ethical and privacy considerations.

                                 Conflicts of Interest: The authors declare no conflicts of interest.

References
1.    Wang, C.; He, T.; Zhou, H.; Zhang, Z.; Lee, C. Artificial intelligence enhanced sensors—Enabling technologies to next-generation
      healthcare and biomedical platform. Bioelectron. Med. 2023, 9, 17. [CrossRef]
2.    Belmonte, L.M.; García, A.S.; Morales, R.; de la Vara, J.L.; López de la Rosa, F.; Fernández-Caballero, A. Feeling of Safety and
      Comfort towards a Socially Assistive Unmanned Aerial Vehicle That Monitors People in a Virtual Home. Sensors 2021, 21, 908.
      [CrossRef] [PubMed]
3.    Kasno, M.A.; Jung, J.-W. Feasibility of an AI-Enabled Smart Mirror Integrating MA-rPPG, Facial Affect, and Conversational
      Guidance in Realtime. Sensors 2025, 25, 5831. [CrossRef] [PubMed]




                                                                                                        https://doi.org/10.3390/app16052307
Appl. Sci. 2026, 16, 2307                                                                                                         17 of 17



4.    Paruchuri, A.; Liu, X.; Pan, Y.; Patel, S.; McDuff, D.; Sengupta, S. Motion matters: Neural motion transfer for better camera
      physiological measurement. In Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV), Waikoloa,
      HI, USA, 3–7 January 2024; IEEE: New York, NY, USA, 2024; pp. 5933–5942. [CrossRef]
5.    McDuff, D. Camera measurement of physiological vital signs. ACM Comput. Surv. 2023, 55, 176. [CrossRef]
6.    Huang, B.; Hu, S.; Liu, Z.; Lin, C.-L.; Su, J.; Zhao, C.; Wang, L.; Wang, W. Challenges and prospects of visual contactless
      physiological monitoring in clinical study. npj Digit. Med. 2023, 6, 231. [CrossRef]
7.    Khanam, F.-T.-Z.; Al-Naji, A.; Chahl, J. Remote Monitoring of Vital Signs in Diverse Non-Clinical and Clinical Scenarios Using
      Computer Vision Systems: A Review. Appl. Sci. 2019, 9, 4474. [CrossRef]
8.    Selvaraju, V.; Spicher, N.; Wang, J.; Ganapathy, N.; Warnecke, J.M.; Leonhardt, S.; Swaminathan, R.; Deserno, T.M. Continuous
      Monitoring of Vital Signs Using Cameras: A Systematic Review. Sensors 2022, 22, 4097. [CrossRef]
9.    Saikevičius, L.; Raudonis, V.; Kozlovskaja-Gumbrienė, A.; Šakalytė, G. Advancements in Remote Photoplethysmography.
      Electronics 2025, 14, 1015. [CrossRef]
10.   Zhang, H.; Liao, F.; Yuan, G.; Jin, H.; Xie, B.; Cao, X.; Fu, M.; Zheng, J. MaKAN-Mixer: Channel interaction-based Mamba method
      for rPPG extraction. IEEE J. Biomed. Health Inform. 2025, in press. [CrossRef]
11.   Kolosov, D.; Kelefouras, V.; Kourtessis, P.; Mporas, I. Contactless Camera-Based Heart Rate and Respiratory Rate Monitoring
      Using AI on Hardware. Sensors 2023, 23, 4550. [CrossRef]
12.   Al-Naji, A.; Perera, A.G.; Chahl, J. Remote monitoring of cardiorespiratory signals from a hovering unmanned aerial vehicle.
      BioMed. Eng. OnLine 2017, 16, 101. [CrossRef] [PubMed]
13.   Mösch, L.; Barz, I.; Müller, A.; Pereira, C.B.; Moormann, D.; Czaplik, M.; Follmann, A. For Heart Rate Assessments from Drone
      Footage in Disaster Scenarios. Bioengineering 2023, 10, 336. [CrossRef] [PubMed]
14.   Pajak,
           ˛ A.; Przybyło, J.; Augustyniak, P. Touchless Heart Rate Monitoring from an Unmanned Aerial Vehicle Using Videoplethys-
      mography. Sensors 2023, 23, 7297. [CrossRef] [PubMed]
15.   Wang, Y.; Jiang, Z.; Kwon, S.H.; Ibrahim, M.; Dang, A.; Dong, L. Flexible sensor-based human–machine interfaces with AI
      integration for medical robotics. Adv. Robot. Res. 2025, 202500027. [CrossRef]
16.   Chen, W.; McDuff, D. DeepPhys: Video-based physiological measurement using convolutional attention networks. In Proceedings
      of the European Conference on Computer Vision (ECCV), Munich, Germany, 8–14 September 2018; Springer: Berlin/Heidelberg,
      Germany, 2018; pp. 349–365.
17.   Huang, R.; Su, W.; Zhang, S.; Qin, W. Remote measurement of vital signs for unmanned search and rescue vehicles. In Proceedings
      of the 5th International Conference on Control and Robotics Engineering (ICCRE), Osaka, Japan, 24–26 April 2020; IEEE: New York, NY,
      USA, 2020; pp. 164–168. [CrossRef]
18.   Boonsongsrikul, A.; Eamsaard, J. Real-Time Human Motion Tracking by Tello EDU Drone. Sensors 2023, 23, 897. [CrossRef]
19.   Abbas, Y.; Al Mudawi, N.; Alabdullah, B.; Sadiq, T.; Algarni, A.; Rahman, H.; Jalal, A. Unmanned aerial vehicles for human
      detection and recognition using neural-network models. Front. Neurorobot. 2024, 18, 1443678. [CrossRef]
20.   Alansari, M.; Abdul Hay, O.; Alansari, S.; Javed, S.; Shoufan, A.; Zweiri, Y.; Werghi, N. Drone-person tracking in uniform
      appearance crowd: A new dataset. Sci. Data 2024, 11, 15. [CrossRef]
21.   Ollachica, D.A.H.; Asante, B.K.A.; Imamura, H. Autonomous UAV implementation for facial recognition and tracking in
      GPS-denied environments. IEEE Access 2024, 12, 119464–119487. [CrossRef]
22.   Acosta, J.N.; Falcone, G.J.; Rajpurkar, P.; Topol, E.J. Multimodal biomedical AI. Nat. Med. 2022, 28, 1773–1784. [CrossRef]
23.   Zhang, Y.; Liu, M.; Nie, J.; Ding, Q.; Duan, Y.; Zhang, Y.; Xiong, Z. ReflectU: A mirror-based intelligent interactive system for
      intuitive remote control. IEEE Trans. Ind. Inform. 2021, 18, 5504–5514. [CrossRef]
24.   Talukdar, D.; De Deus, L.F.; Sehgal, N. Evaluation of a camera-based monitoring solution against regulated medical devices to
      measure heart rate, respiratory rate, oxygen saturation, and blood pressure. Cureus 2022, 14, e31649. [CrossRef]


Disclaimer/Publisher’s Note: The statements, opinions and data contained in all publications are solely those of the individual
author(s) and contributor(s) and not of MDPI and/or the editor(s). MDPI and/or the editor(s) disclaim responsibility for any injury to
people or property resulting from any ideas, methods, instructions or products referred to in the content.




                                                                                                     https://doi.org/10.3390/app16052307
