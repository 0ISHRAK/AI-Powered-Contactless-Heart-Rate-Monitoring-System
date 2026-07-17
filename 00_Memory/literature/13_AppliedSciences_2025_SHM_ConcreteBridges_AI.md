Review

Structural Health Monitoring of Concrete Bridges Through
Artificial Intelligence: A Narrative Review
Vijay Prakash 1, * , Carl James Debono 1, * , Muhammad Ali Musarat 1,2 , Ruben Paul Borg 2 , Dylan Seychell 3 ,
Wei Ding 4 and Jiangpeng Shu 4

                                           1   Department of Communications and Computer Engineering, Faculty of ICT, University of Malta,
                                               MSD 2080 Msida, Malta; ali.musarat@um.edu.mt
                                           2   Faculty for the Built Environment, University of Malta, MSD 2080 Msida, Malta; ruben.p.borg@um.edu.mt
                                           3   Department of Artificial Intelligence, Faculty of ICT, University of Malta, MSD 2080 Msida, Malta;
                                               dylan.seychell@um.edu.mt
                                           4   College of Civil Engineering and Architecture, Zhejiang University, Hangzhou 310058, China;
                                               weiding1029@zju.edu.cn (W.D.); jpeshu@zju.edu.cn (J.S.)
                                           *   Correspondence: vijay.prakash@um.edu.mt (V.P.); carl.debono@um.edu.mt (C.J.D.)


                                           Abstract: Concrete has been one of the most essential building materials for decades, valued
                                           for its durability, cost efficiency, and wide availability of required components. Over time,
                                           the number of concrete bridges has been drastically increasing, highlighting the need for
                                           timely structural health monitoring (SHM) to ensure their safety and long-term durability.
                                           Therefore, a narrative review was conducted to examine the use of Artificial Intelligence
                                           (AI)-integrated techniques in the SHM of concrete bridges for more effective monitoring.
                                           Moreover, this review also examined significant damage observed in various types of
                                           concrete bridges, with particular emphasis on concrete cracking, detection methods, and
                                           identification accuracy. Evidence points to the fact that the conventional SHM of concrete
                                           bridges relies on manual inspections that are time-consuming, error-prone, and require
                                           frequent checks, while AI-driven SHM methods have emerged as promising alternatives,
                                           especially through Machine Learning- and Deep Learning-based solutions. In addition,
                                           it was noticeable that integrating multimodal AI approaches improved the accuracy and
                                           reliability of concrete bridge assessments. Furthermore, this review is essential as it also ad-
Academic Editors: Wongi S. Na and
Seungseop Jin
                                           dresses critical gaps in SHM approaches and suggests developing more accurate detection
                                           techniques, providing enhanced spatial resolution for monitoring concrete bridges.
Received: 11 February 2025
Revised: 16 April 2025
Accepted: 22 April 2025
                                           Keywords: concrete bridge inspection; structural health monitoring; machine learning;
Published: 27 April 2025                   crack detection; automation; digitalisation
Citation: Prakash, V.; Debono, C.J.;
Musarat, M.A.; Borg, R.P.; Seychell, D.;
Ding, W.; Shu, J. Structural Health
Monitoring of Concrete Bridges             1. Introduction
Through Artificial Intelligence: A
                                                Bridges are essential infrastructure that facilitate connectivity for the advancement
Narrative Review. Appl. Sci. 2025, 15,
                                           of society and the economic condition of any region [1]. They can be constructed over
4855. https://doi.org/10.3390/
app15094855
                                           rivers, two adjoining ocean/sea masses, roads, railway tracks, or valleys. Bridges facilitate
                                           the perpetual and easy flow of raw materials, consumer durables, and manufactured
Copyright: © 2025 by the authors.
                                           items from factories and suppliers to houses, customers, distributors, and many more.
Licensee MDPI, Basel, Switzerland.
This article is an open access article
                                           Several types of infrastructure malfunctions can have a catastrophic impact on the structure
distributed under the terms and            of a bridge, such as accidental overload [2], lack of maintenance [3], scour [4], faulty
conditions of the Creative Commons         design [4], corrosion [5], and mistakes encountered due to construction and supervision [6].
Attribution (CC BY) license                In addition, forces like tension, torsion, shear, and resonance can also compromise structural
(https://creativecommons.org/
                                           integrity [7]. Moreover, catastrophic atmospheric events can substantially impact the health
licenses/by/4.0/).




Appl. Sci. 2025, 15, 4855                                                                                       https://doi.org/10.3390/app15094855
Appl. Sci. 2025, 15, 4855                                                                                           2 of 35



                            of bridges and increase their fragility [8]. Bridges are standard in coastal areas, connecting
                            two adjacent or distant land masses. These bridges are exposed to highly aggressive
                            environments, which leads to durability problems, affecting their service and necessitating
                            intensive inspection regimes. In general, bridges are constantly used, exposing them to
                            damage that can reduce their serviceability and lifetime, leading to an increased risk of
                            collapse and causing economic and physical damage [9].
                                  Bridge structures have different structural typologies that are often dictated by the
                            environmental setting and geography, span, expected load, visual impact, and design
                            requirements. Due to their different operational environments and loading conditions,
                            bridges and other civil structures like buildings and dams have different structural health
                            monitoring (SHM) methods. Vehicles, trains, and people burden bridges make vibration-
                            based monitoring essential for structural changes. Bridge integrity is often assessed using
                            modal analysis, which includes natural frequencies and damping ratios [10]. Dams are
                            examined for seepage, foundation subsidence, and internal erosion threats, while buildings
                            are primarily static and require SHM systems focusing on wind-induced vibrations and
                            seismic resilience [11]. Bridges use accelerometers, strain gauges, and weigh-in-motion
                            sensors at piers and mid-spans, while buildings use tiltmeters and seismic sensors, and
                            dams use piezometers and water pressure sensors [12]. Failure modes and maintenance
                            practices distinguish bridge SHM from other structures. Bridges need regular inspections,
                            Artificial Intelligence (AI), drones, and real-time monitoring for predictive maintenance due
                            to fatigue cracks, corrosion, and scour [13]. Structures can collapse during seismic events,
                            while dams can overtop or collapse owing to seepage, requiring geotechnical monitoring.
                            SHM in predictive maintenance plans has improved infrastructure resilience, especially in
                            bridges where ageing and dynamic stress are essential [14]. These differences highlight the
                            need for SHM methods tailored to each structure’s characteristics and risk factors.
                                  Concrete is the most exploited construction material globally and lends itself effec-
                            tively to most bridge applications and complex structures. Concrete bridges are durable
                            and versatile, not only when they take their final shape but also during the process of
                            construction, and these qualities are not commonly found together, making concrete the
                            substance of choice in the construction of modern bridges. Other qualities of concrete
                            that make it highly desirable are its strength, aesthetic quality, economic impact, simple
                            construction, and quick deployment technique. All these qualities make concrete the best
                            material for constructing any bridge, irrespective of its size, use, or type. Enhanced con-
                            struction flexibility can be achieved by the varied forms of cement-based materials available
                            on the market, and the associated technologies in reinforced and prestressed concrete make
                            it an adaptable solution suitable for the highly challenging types of bridges and other
                            ancillary structures, such as bridge support structures, abutments, and piers [15,16].
                                  Several methods have been developed to assess the structural health and conditions
                            of in-service civil infrastructure, which include visual inspections based on expert and
                            skilled personnel who gather and analyse data [17,18]. However, these methods can be
                            highly time-consuming, dangerous, and expensive [19]. Monitoring using technological
                            solutions is required to enhance safety and reduce maintenance and inspection costs.
                            Yet, the spatial resolution of the captured data can be compromised or might depend
                            on the sensors. The method of utilising fixed sensors is widely used and prevalent, but
                            access to these sensors after installation can be highly challenging [18,20]. In cases where
                            only periodic monitoring is needed, contact sensors can incur significant costs as ample
                            time will be invested, while sensor systems require maintenance. Conventional image
                            processing tools depend on boundary detection methods, viz., template matching and Sobel
                            edge/morphological detector for feature extraction from images and are highly susceptible
                            to environment-related elements like shade, light, distortion, and occlusion.
Appl. Sci. 2025, 15, 4855                                                                                                  3 of 35



                                        SHM techniques are customised to accommodate the specific attributes and possible
                                  failure mechanisms of different structural materials, such as concrete, steel, and composites.
                                  SHM in concrete constructions emphasises identifying defects, including cracks, delamina-
                                  tions, and voids. Methods such as infrared thermography and ground penetrating radar are
                                  frequently utilised for this objective. Recent improvements have offered methods that inte-
                                  grate optimised Grey-Level Co-occurrence Matrix (GLCM) studies with other techniques
                                  to improve the detection of structural faults in concrete [21]. Steel constructions, however,
                                  are vulnerable to issues such as corrosion and fatigue-related fractures. Non-Destructive
                                  Testing (NDT) procedures, including ultrasonic testing and acoustic emission monitoring,
                                  are extensively employed to monitor these concerns. SHM must consider the complications
                                  resulting from the interaction of diverse materials in composite constructions [22].
                                        SHM is a broad umbrella that includes processes and presents reliable data on any
                                  structure’s current condition. The appropriate bridge monitoring and deterioration diagno-
                                  sis require essential tools related to bridges: their functional state and structural integrity.
                                  A series of measurement sensors can be applied under SHM to detect the deterioration of
                                  structures and bridges over a given time, and particular studies of bridge monitoring have
                                  been vast and varied [23]. When talking in terms of sensors, the hardware and software
                                  elements of SHM should be considered. The sensors and related instruments constitute
                                  the hardware, and damage detection and modelling techniques for damage identification
                                  are included in the software elements of SHM [24]. Table 1 gives a list of the variety of
                                  techniques that are incorporated in SHM.

                                  Table 1. Structural health monitoring techniques.

   S. No.         Technical Aspects of SHM                             Function Performed                           References
      1.            Impregnation of sensors               Monitor the condition of the specific structure             [24–26]
      2.          Data acquisition techniques      Gather real-time data that help to track structural integrity      [24,25]
      3.             Signal processing tools           Help to analyse data collected in the previous step              [27]
      4.                Damage detection                            Assist in damage detection                        [24,27]
      5.               Remote monitoring                     Help in monitoring structures remotely                   [24,26]
                                                        Detect and locate different damage in reinforced
      6.                Acoustic emission                                                                               [26]
                                                                       concrete structure


                                       Bridges are affected either by man-made or natural elements that cause deterioration
                                  with time [28]. Most bridges are expected to remain in service for long timespans; thus, any
                                  damage can propagate with time and eventually cause catastrophic failure. This makes it
                                  mandatory to have regular inspections of the bridges to determine the structural stability,
                                  potential hazards, and progression of defects over time [28]. A SHM system is used to diag-
                                  nose damage, identify the spread of damage, and determine the health status of any bridge;
                                  however, either assumption or development of the bridge’s pre-damage state is mandatory
                                  for damage understanding [29]. It is required to know the prior state of the bridge for
                                  accurate estimation of the impact and to determine damage extension and location. The
                                  SHM system is used to analyse and compare a new model of the bridge with an older one
                                  and figure out any discrepancies between the two successive models [30]. Under the broad
                                  category, SHM can be divided into model-driven and data-driven types. Model-driven
                                  SHM is based on a finite element analysis model and sensitivity matrix [31,32]. Major
                                  hindrances to the model-driven SHM model are that it is time-consuming, the calculations
                                  are generally complex, and the model needs validation on an experimental basis [33,34].
                                  Another hindrance includes vibrations in the surrounding environment, which induce
                                  measurement noise and false boundaries. Data-driven SHM reduces ambiguity and unan-
Appl. Sci. 2025, 15, 4855                                                                                          4 of 35



                            ticipated issues attributed to computational intelligence [35]. Data-driven techniques can
                            be applied along with model-driven approaches [36]. Data-driven techniques in SHM
                            offer significant advantages but also face the following limitations, and their solutions are
                            discussed below:
                            1.   Challenges in Dataset Collection: Data-driven techniques require large datasets for
                                 thorough training. The lengthy and costly process of collecting run-to-failure data
                                 makes it impractical for novel systems. Guaranteeing that the data encompasses all
                                 possible future operating scenarios is nearly impossible, resulting in model prediction
                                 efficacy issues [37].
                            2.   Data Quality Issues: The effectiveness of data-driven SHM techniques heavily de-
                                 pends on the quality of the collected data. Elements such as noise, missing data, and
                                 inconsistencies may adversely affect the effectiveness of these methods. Despite the
                                 critical significance of data quality, there has been very limited focus on establishing
                                 comprehensive data quality indicators and metrics within the SHM community [38].
                            3.   High-Dimensional Feature Spaces: Data-driven techniques often analyse several
                                 features, creating high-dimensional feature spaces. Complexity may limit the
                                 model’s generalisation and require dimensionality reduction, which may lose
                                 important information [39].
                            4.   False Positives and Negatives: Image-based SHM methods using computer vision
                                 and Machine Learning (ML) can produce false positives and negatives, especially in
                                 changing environments. This vulnerability can misread structural integrity, especially
                                 when damage events are rare [40].
                                 The challenges in the dataset collection can be tackled using the following approaches:
                            •    Transfer learning and synthetic data generation [41].
                            •    Deploying large-scale sensor networks across multiple infrastructures can help diver-
                                 sify datasets [41].
                            •    Integrating physical knowledge (such as finite element models) with data-driven
                                 approaches reduces dependence on large labelled datasets [42].
                            •    Emphasising data collection for ambiguous cases diminishes the necessity for compre-
                                 hensive data acquisition [43].
                                 The challenges in data quality issues can be solved using the following approaches [44]:
                            •    AI-based imputation methods, such as autoencoders or KNN imputation, may effec-
                                 tively manage missing or noisy data.
                            •    Employing real-time anomaly detection methods, such as statistical outlier detection
                                 and AI-driven validation, can improve data integrity.
                            •    Establishing data quality benchmarks guarantees uniformity in SHM datasets.
                                The challenges associated with high-dimensional feature spaces can be mitigated
                            using the following approaches [45]:
                            •    SHAP (SHapley Additive exPlanations), Principal Component Analysis (PCA), and
                                 autoencoders effectively preserve pertinent features while diminishing dimensionality.
                            •    Developing domain-specific characteristics (e.g., modal frequencies, strain energy
                                 measures) enhances model precision.
                            •    Sparse coding and dictionary learning facilitate the extraction of significant features
                                 while preserving information integrity.
                                 The challenges associated with false positives and negatives can be minimised using
                            the following approaches [46]:
                            •    Integrating physics-based models with AI classifiers can enhance reliability.
                            •    Employing context-sensitive thresholding that adapts according to environmental factors.
Appl. Sci. 2025, 15, 4855                                                                                              5 of 35



                            •    Employing Bayesian Deep Learning (DL) and ensemble techniques (e.g., Random
                                 Forest, XGBoost) to enhance reliability.
                            •    Regular model retraining with updated data mitigates environmental bias.
                                  AI-driven SHM employs ML and DL techniques to evaluate structural integrity. Prin-
                            cipal problems encompass damage identification and categorisation, defect localisation,
                            and the prediction of residual usable life. AI models analyse extensive sensor data, extract
                            features, and identify abnormalities while synthesising multimodal data from accelerom-
                            eters, LiDAR, and computer vision [47]. Real-time SHM utilising edge AI, uncertainty
                            quantification, and transfer learning improves adaptability across various structures. Three-
                            dimensional reconstruction and digital twins facilitate virtual inspections and predictive
                            maintenance. These AI methodologies enhance precision, efficacy, and decision-making
                            in SHM applications. Integrating AI into SHM boosts the reliability of concrete bridge
                            assessments through automated inspections, refined data analysis, and the facilitation of
                            predictive maintenance programmes [48]. Conventional approaches like manual inspec-
                            tions and vibration-based techniques have proved essential in SHM of concrete bridges, but
                            issues with precision and efficacy are frequently encountered. Although specific accuracy
                            percentages for these conventional procedures are not constantly recorded, they are typi-
                            cally regarded as less precise due to human error and environmental impacts. Conversely,
                            AI-driven SHM methodologies have exhibited substantial enhancements in precision. The
                            literature indicated that Machine Learning algorithms can identify cracks and fatigue in
                            bridge structures with over 90% accuracy [49].
                                  Concrete is the construction material most exploited globally in structural and infras-
                            tructure works. It has been a widely used construction material in bridge construction
                            over the past decades, and several bridge structures rely on cement-based materials [50].
                            Concrete offers several possibilities for different types and forms of bridge construction.
                            Most bridges globally consist of concrete or rely on composite solutions with concrete
                            featuring as a primary material; due to its versatility, strength, and durability, it lends itself
                            to different typologies of reinforced and prestressed, including post-tensioned, concrete
                            bridge construction [51]. For instance, a study conducted by Znidaric et al. [52] in six Euro-
                            pean countries showed that there were more concrete-based bridges constructed over the
                            past decade than steel bridges. Similarly, according to the United States (U.S.) Department
                            of Transportation Federal Highway Administration [53], concrete bridges significantly
                            outnumber steel bridges in the U.S. Therefore, this supports the need for robust inspection
                            and assessment methods, justifying the global efforts in inspection and monitoring of
                            concrete bridges. This is especially relevant since, in the case of reinforced concrete, due to
                            the degradation mechanisms involved, early detection and maintenance can support an
                            early intervention and hence extend the lifetime of the asset. Late identification of defects
                            and progressing degradation may require replacement of the asset, besides safety concerns
                            and economic losses.
                                  Conventional SHM of concrete bridges is highly dependent on the skills and knowl-
                            edge of the expert humans involved and is highly susceptible to errors and manipulation.
                            In addition, the process is expensive, laborious, and inconsistent as various parameters
                            should synchronise for a fruitful outcome. Furthermore, during the inspection, the traffic
                            has to be diverted or blocked for several hours, which causes changes, disrupts travel
                            plans, and hinders emergency response in providing services [54]. AI algorithms have
                            markedly enhanced SHM by facilitating the autonomous analysis of large datasets, encom-
                            passing sensor data and images, to identify structural defects such as cracks, corrosion,
                            and deformation. DL techniques, especially CNNs, have proved pivotal in precisely de-
                            tecting and localising damage in real-time [55,56]. Hence, the focus of this review was
                            limited to concrete bridge monitoring and damage detection using AI, mainly ML and DL
Appl. Sci. 2025, 15, 4855                                                                                             6 of 35



                            techniques. For this purpose, a narrative review was conducted to evaluate the available
                            research articles on SHM of concrete bridges through AI. This review provides insight into
                            AI, ML, and DL solutions for inspection processing when detecting cracks and defects in
                            concrete bridges.

                            1.1. Problem Statement
                                  Conventional SHM methods, including visual inspections and fixed sensor monitor-
                            ing, exhibit constraints regarding accessibility, resolution, and dependability. Furthermore,
                            image-based approaches employing conventional computer vision techniques encounter
                            difficulties due to environmental noise, occlusions, and fluctuating illumination conditions,
                            resulting in erroneous positives and negatives in defect identification. The issue is exac-
                            erbated by problems in extensive data gathering, high-dimensional feature spaces, and
                            the limited generalisability of AI models across various bridge architectures and contexts.
                            This work emphasises the need for sophisticated, resilient, and interpretable AI models
                            proficient in detecting, localising, and classifying defects such as cracks, spalling, corrosion,
                            and delamination in concrete bridges. It emphasises the necessity of integrating physical
                            knowledge with data-driven methodologies, utilising edge AI, transfer learning, and digital
                            twins to facilitate predictive maintenance and real-time monitoring, thus guaranteeing
                            bridge infrastructures’ long-term safety and sustainability.

                            1.2. Motivation
                                 Bridges are essential infrastructure that facilitate uninterrupted land connectivity and
                            commercial exchange. Their structural integrity is perpetually jeopardised by overload,
                            corrosion, natural disasters, inadequate maintenance, and environmental degradation,
                            especially in coastal and marine settings. Conventional manual inspection techniques are
                            labour-intensive, expensive, inconsistent, and prone to human mistakes. They frequently
                            necessitate partial or whole bridge closures during assessments, resulting in public in-
                            convenience and economic detriment. Advancements in AI, especially in ML and DL,
                            have created substantial opportunities for automating bridge health monitoring systems.
                            This paper is motivated by these advancements and hence aims to investigate and as-
                            sess the potential of AI-driven methodologies to enhance the accuracy, efficiency, and
                            cost-effectiveness of SHM for concrete bridges.

                            2. Causes of Bridge Failure
                                 There are several parameters that contribute to bridge failure, such as overloading and
                            material degradation [57]. Factors that impact bridge failure closely depend on the bridge’s
                            structural type, user services, and material type. Most bridges are based on reinforced
                            and prestressed concrete with cement-based materials and steel reinforcement. Cracking
                            in concrete structures is a critical parameter and affects their service time. Also, as cracks
                            appear, Young’s modulus of concrete, which is nearly constant at low-stress phases, begins
                            to decline at enhanced stress levels [58]. Cracks result in hardened concrete due to actions
                            acting on the structure or structural elements. Concrete durability performance is important
                            and depends on the material’s intrinsic properties, the environment where the structure is
                            located, and other parameters such as structural detailing and workmanship at the time
                            of construction.
                                 Concrete characteristics such as porosity and permeability are important parameters.
                            Therefore, cracks in concrete result from different stages of the bridge life cycle and can be
                            due to different actions or processes. Concrete is the basic bridge-building material widely
                            applicable to several typologies of bridges or bridge components. Consequently, the cracks,
                            including their size, extent, pattern and location in the structure, the technology used, and
Appl. Sci. 2025, 15, 4855                                                                                         7 of 35



                            the bridge typology, together with the supporting engineering system, provide essential
                            and valuable information concerning the structure’s health. The changing crack pattern
                            over time during the lifetime of the bridge structure is also of fundamental importance and
                            requires monitoring [59].
                                  Although all bridges are exposed to harsh extrinsic environments and unavoidable
                            internal degenerative processes, bridge infrastructure in coastal areas presents more sig-
                            nificant challenges and is more likely to experience degradation. Such bridges can be
                            severely impacted by their external surroundings, e.g., in the marine environment, concrete
                            is primarily degraded due to transport mechanisms in the material with penetrating fluids,
                            leading to damaged reinforcement bars induced by carbonation of concrete or chloride at-
                            tack. Bridges are affected by air-borne salts but are particularly vulnerable to damage when
                            exposed to seawater in a splash zone or an area prone to wetting and drying cycles. Bridge
                            structures may also be exposed to de-icing salts that degrade the material. The primary
                            focus of this work is concrete bridges, which present essential solutions in infrastructure
                            but are also vulnerable to deterioration over time [60].

                            2.1. Historical Bridge Failures
                                 There have been several historical examples reporting damage and losses caused by
                            the disruption of bridges [2–4]. Over 70 people died when the under-construction Quebec
                            Bridge, Levis, Canada, collapsed in 1907 [61]. The Quebec Bridge was the longest cantilever
                            bridge ever attempted until 1907. The final design had a clear span measuring 548.6 metres
                            (1800 feet) in length. In the same vein, in 1967, the Silver Bridge, Ohio, United States,
                            collapsed, taking the lives of around 50 people along with other damage to adjoining
                            structures [5,6]. Another under-construction bridge, the Tuojiang Bridge, Sichuan, China,
                            collapsed in 2007, resulting in a huge economic loss of approximately CNY 40 million and
                            deaths and casualties totalling 200 [7]. A magnificent bridge located in Italy collapsed
                            during service in 2018. This one was the Morandi Polcevera Viaduct, Genoa, Italy and
                            its collapse caused the death and injury of around 50 people and an economic loss of
                            around EUR 12.6 million [62,63]. A bridge supporting a tram line partially collapsed in
                            Dresden, Germany. The Carola Bridge is one of the four structures over the Elbe River.
                            The abrupt shutdown of the 100-metre bridge caused a significant interruption to the
                            city’s transportation, encompassing both the tram and maritime transport. The bridge is
                            a primary transit corridor connecting Dresden’s Old Town and New Town, utilised by
                            vehicles, pedestrians, and bikes [64]. The problem of bridge deterioration is severe even
                            in most advanced countries like the USA and China. For instance, the study conducted
                            by Lee et al. [8] reported 1062 bridge failures in the USA alone from the year 1980 to 2012.
                            Another study that was conducted by Xu et al. [65] reviewed the collapse of more than
                            300 bridges, specifically mentioning location failure causality and bridge type. The above-
                            mentioned statistics highlight the importance of adequate bridge inspection methods to
                            avoid such failures.

                            2.2. Natural Causes of Bridge Failure
                                 Causes of bridge failure can be both internal (construction errors, design errors, poor
                            maintenance) and external (collision, overload, hydraulic) [66]. Earthquakes, floods, and
                            winds can cause bridge failure and collision [57]. The usage of defective material in bridge
                            construction accounted for more than 30% of bridge failures in Colombia [3]. These were
                            some region-specific studies, and when looking at the global platform, it has been reported
                            that 65% of bridge failures happen because of floods, earthquakes, and avalanches [67]. A
                            recent study further confirmed that more than 70% of bridge failures occur due to natural
                                       construction accounted for more than 30% of bridge failures in Colombia [3]. These were
                                       some region-specific studies, and when looking at the global platform, it has been re-
Appl. Sci. 2025, 15, 4855
                                       ported that 65% of bridge failures happen because of floods, earthquakes, and avalanches
                                                                                                                               8 of 35
                                       [67]. A recent study further confirmed that more than 70% of bridge failures occur due to
                                       natural calamities and faulty construction materials. In contrast, other failure factors in-
                                       cluded  design,
                                        calamities andaccidental  load, and durability
                                                         faulty construction materials.[59,68].
                                                                                        In contrast, other failure factors included
                                        design, accidental load, and durability [59,68].
                                       2.3. Failure Due to Poor Maintenance
                                        2.3. Among
                                             Failure Due
                                                      the to Poor Maintenance
                                                          several causes of bridge failure, particularly in the United States, it was
                                       observed
                                              Amongthat the
                                                         most  failures
                                                            several      could
                                                                     causes      have been
                                                                             of bridge         avoided
                                                                                          failure,       throughinregular
                                                                                                   particularly             maintenance.
                                                                                                                    the United               In
                                                                                                                                 States, it was
                                         observedbridges
                                       contrast,    that most   failuresfail
                                                            in China      could
                                                                             duehave     been avoided
                                                                                   to large-scale         through elements
                                                                                                     construction   regular maintenance.
                                                                                                                               [69]. Figure In1
                                         contrast,
                                       shows   thebridges
                                                    global in  China fail due
                                                            classifications  of to  large-scale
                                                                                 bridge   failureconstruction
                                                                                                   causes basedelements
                                                                                                                  on the[69].
                                                                                                                          aboveFigure  1 shows
                                                                                                                                  analysis  by
                                         the global
                                       various       classifications
                                                authors.              of bridge
                                                           Figure 2 shows    the failure
                                                                                  timeline causes  based
                                                                                             of major      on the
                                                                                                       bridge      aboveinanalysis
                                                                                                               failures             by various
                                                                                                                           history from   1907
                                       toauthors.
                                           2024. Figure 2 shows the timeline of major bridge failures in history from 1907 to 2024.




                     Appl. Sci. 2025, 15, 4855                                                                                                         9 of 4
                                                   Globalclassification
                                        Figure1.1.Global
                                       Figure             classificationofofbridge
                                                                             bridgefailure
                                                                                    failuredue
                                                                                            duetotodiﬀerent
                                                                                                    differentcauses.
                                                                                                              causes.




                                        Figure 2. Timeline of major
                                                        Figure       bridgeoffailures.
                                                               2. Timeline     major bridge failures.

                                             Hence, there isHence,
                                                               a needthere
                                                                        to identify  bridge
                                                                             is a need       healthbridge
                                                                                       to identify    usinghealth
                                                                                                              ML and    DLML
                                                                                                                     using  methods
                                                                                                                                and DLsomethods
                                                                                                                                            that theso that th
                                        problem of poor    maintenance
                                                       problem               can be addressed
                                                                  of poor maintenance       can beand    taken care
                                                                                                    addressed     and of to prevent
                                                                                                                       taken  care of tolarge-scale
                                                                                                                                           prevent large-scal
                                        future losses globally.  A study
                                                       future losses         by Zhang
                                                                       globally.         et al.
                                                                                   A study  by [70]
                                                                                                Zhangrevealed    that
                                                                                                        et al. [70]   out of most
                                                                                                                    revealed         field
                                                                                                                              that out      bridges,
                                                                                                                                         of most  field bridge
                                        about 70% were    constructed
                                                       about   70% wereusing      steel and
                                                                            constructed      concrete.
                                                                                          using  steel andMajor   bridge
                                                                                                            concrete.     failures
                                                                                                                        Major       in the
                                                                                                                               bridge        United
                                                                                                                                        failures in the Unite
                                        States occur inStates
                                                         steel occur
                                                                bridges,   followed
                                                                       in steel        by followed
                                                                                 bridges,  concrete bybridges,
                                                                                                          concreteeven  though
                                                                                                                     bridges,     there
                                                                                                                               even       are more
                                                                                                                                      though   there are mor
                                                       concrete
                                        concrete bridges          bridges
                                                          [8]. Poor         [8]. Poor infrastructure
                                                                      infrastructure    knowledge and  knowledge     and lackmaintenance
                                                                                                            lack of annual     of annual maintenance
                                                                                                                                               were        wer
                                                       the two
                                        the two prominent        prominent
                                                              reasons          reasons
                                                                         for major      for major
                                                                                     bridge         bridge
                                                                                             failures        failures
                                                                                                        in the  Unitedin States.
                                                                                                                         the United
                                                                                                                                  ThisStates.  This reinforce
                                                                                                                                         reinforces
                                                       that computer-assisted and ML-initiated bridge inspection should be mandatory even i
                                                       developed nations. Around 80% of bridges in China are made of concrete, so many fai
                                                       ures were observed in their structure [71]. Looking at bridge management and mainte
                                                       nance in developed countries, the situation is much better than in less developed coun
                                                       tries, and bridge safety guarantee plans exist, including long-term bridge programme
Appl. Sci. 2025, 15, 4855                                                                                             9 of 35



                            that computer-assisted and ML-initiated bridge inspection should be mandatory even in
                            developed nations. Around 80% of bridges in China are made of concrete, so many failures
                            were observed in their structure [71]. Looking at bridge management and maintenance
                            in developed countries, the situation is much better than in less developed countries,
                            and bridge safety guarantee plans exist, including long-term bridge programmes and
                            sustainable bridges [69,72].

                            3. Bridge Inspection
                                  Bridges are vital for daily transport and communication across cities and land masses.
                            Regular and close inspections are necessary to ensure their safety, integrity, and service-
                            rendering ability. Bridge inspections ensure the detection of faults/kinks in the preliminary
                            stages and directed maintenance can be planned and executed. Bridge inspections in Europe
                            typically incorporate several types of inspections. The first is a routine or regular visual
                            examination; the other is a significant inspection due to particular events or concerns. There
                            is also a special inspection that involves the microscopic examination of specific components
                            or the conduct of a loading test for the formulation of a diagnosis [73]. Irrespective of the
                            type of inspection carried out, all of them lead to holistic conclusions about the health of the
                            bridge and its functional capability. Alongside this, it also ensures maintenance strategies
                            and solutions for risk mitigation.
                                  NDT techniques enable timely management and maintenance of bridges under a
                            bridge management system without causing damage themselves [74]. Various NDT tech-
                            niques are now readily available, ensuring high-intensity inspections to conduct structural
                            monitoring and detailed inspections [75]. One such technique at the network level is the
                            Interferometric Synthetic Aperture Radar (InSAR), which is self-sufficient for continuous
                            bridge monitoring. Its major characteristics include the microscopic detection of surface
                            changes with good precision [76]. As a constant monitoring system, it surpasses conven-
                            tional inspection methods. It might, however, overlook some upcoming deterioration
                            changes or changes in dormant periods (the time lapse between two scheduled periodic
                            inspections) [77].
                                  Among the technologies that can be applied during the inspection phase are LiDAR (light
                            detection and ranging) and GPR (ground penetrating radar). Both effectively work at the surface
                            and sub-surface levels to give a grounded assessment of bridge conditions [78]. They both
                            provide baseline data related to bridge condition and reference points for future inspections to
                            enable the assessment of the deterioration rate. The only shortcoming is differentiating gathered
                            data from data integration and visualisation aspects. This shortcoming can be mitigated if the
                            bridge management system functions as a unified unit combining high-resolution point clouds
                            provided by LiDAR and sub-surface information made available by GPR. These data, with
                            visual and structural inspection information, provide a comprehensive overview of the bridge
                            condition, thereby enhancing the accuracy of condition assessment and facilitating precise
                            decision-making for the maintenance of the bridge.

                            Structural Health Monitoring
                                 The SHM of bridges is neither predictable nor monotonic. Certain uncertainties while
                            the bridge is being constructed create structural behaviour changes that were not included
                            in the bridge’s design. After completion and being put to active use, bridges are subjected
                            to evolving patterns of loads and other actions. Integrated SHM systems have enhanced
                            bridges’ maintenance, management, and decision-making processes through continuous
                            monitoring and assessment of operational conditions [79]. The uncertainties created during
                            design and construction or while the bridge is in active use all bring unexpected challenges
                            to the engineers and institutions in charge of the bridge’s safety, maintenance, and operation.
Appl. Sci. 2025, 15, 4855                                                                                         10 of 35



                            Superficial maintenance by only surface observation and relying on the type of model of
                            the bridge is risky and will also hamper efficient resource utilisation. However, regular
                            inspection can be highly beneficial in deciding and detecting uncertainties, although this
                            also has limitations. The observation of the structure surface is performed for a short time,
                            and then a long inactive phase occurs, with damages that go unnoticed in the manual
                            inspection. SHM aims to render reliable data on the actual conditions of the bridge,
                            scrutinise its evolution, and detect any appearance of new degradation [80]. Different
                            types of sensors can be installed according to the relevance of the structural condition and
                            other environmental factors, which will render a clear and detailed picture of the state
                            and evolution of the bridge. When this observation is carried out with the help of digital
                            technology and devices, it is known as digital health monitoring and can perform better
                            than modelling and visual inspection [19].
                                  Having healthy bridges is a prominent need everywhere, including in coastal regions.
                            The appearance and presence of cracks are typical in bridges, which can be due to many
                            factors like weathering, ageing, improper loading, and, in the case of coastal bridges,
                            constant proximity to saline water. Several methods have facilitated crack detection in
                            civil infrastructures like bridges, roads, buildings, dams, tunnels, walls, etc., including
                            hiring human visual inspection [81]. To overcome human error, several studies are now
                            being conducted to replace human detection with scientific and computer-aided techniques
                            that include image processing [82], computer vision [83], and classical ML [84]. None
                            of the methods are absolute and all have their respective limitations [85]. Nowadays,
                            AI has marked its presence in several types of fields, including AI-powered disruptive
                            technology [86], CNNs [87,88], and many other object detection techniques [9].
                                  The role of AI-powered technologies can be better understood by looking at a few
                            examples, like Chen et al. [89], who applied CNN to reinforced concrete bridges in China for
                            multi-category damage detection and recognition. Li et al. [90] conducted a study on cracks
                            on bridges using drones and Faster-RCNN. The results of this study indicate that automated
                            bridge fracture detection with UAVs and Faster R-CNN can achieve good efficiency while
                            preserving high accuracy. CNN-based crack detection has encountered two pivotal issues:
                            complex network architecture and a high number of training parameters [91]. The CNN
                            model consists of millions of parameters (weights and biases) that must be learned during
                            training. Thus, it is right to say that the optimisation problem is adjusting the model’s
                            internal parameters (e.g., weights) and the associated computational cost.
                                  These pivotal issues can be solved by applying an object detection method broadly
                            classified as a one-stage or two-stage object detection model. There is a simple differenti-
                            ation between these two types of models, where the one-stage model consists of a single
                            shot-multibox detector (SSD) [92] along with a series of You Only Look Once (YOLO)
                            architectures [93]. The one-stage model does not incorporate a Region Proposal Network
                            (RPN) and does not deliver end-to-end object detection, which is why they are fast. Still,
                            the level of precision achieved is limited. The two-stage model contains architectures like
                            Faster R-CNN [94] and Spatial Pyramid Pooling Network, SPP-NET [95]. These models’
                            object region detection networks are trained as per the RPN [96]. The two-stage models
                            are slower, but the degree of precision achieved is generally higher than that of the one-
                            stage counterparts. Object detection capacity depends on the accuracy and speed of the
                            algorithms applied [97]. YOLOv5 is an efficient object detection example, giving excellent
                            detection accuracy and inference speed compared to YOLOv3 and YOLOv4. YOLOv5 ex-
                            hibited a mean average precision (mAP) enhancement of 5% to 16% compared to YOLOv4
                            across diverse evaluation settings utilising the Common Object in Context (COCO) dataset.
                            YOLOv5 can process the data at 38.4 Frames Per Second (FPS), in contrast to YOLOv4’s
                            23.5 FPS, signifying a 63% enhancement [98].
Appl. Sci. 2025, 15, 4855                                                                                                              11 of 35



                                          There can be two methods for damage detection in infrastructure. The first method is
                                    destructive models that deploy the removal of structural sample masses for damage assess-
                                    ment. Another is NDT, which can predict the presence or absence of damage without any
                                    impact on the structure [99]. The signal-based techniques are built on the latest innovative
                                    computing algorithms and sensors [100]. Three signal-based techniques are reported in the
                                    literature, viz. time domain techniques [101,102], frequency domain techniques [103,104],
                                    and time–frequency domain techniques [105,106]. Under the class of frequency domain
                                    methods, there are several NDT, including natural frequency, model curvature [107,108],
                                    frequency response function [109,110], power spectral density [111,112], and model strain
                                    energy [107,113]. Among these, power spectral density finds wide application in damage
                                    detection, where a sensitive non-linear function of structural factors is used to create a
                                    transfer function of the second order [114]. Structural damage identification is achieved
                                    using the model update approach. Increasing the frequency points utilised for damage
                                    identification can diminish the selection of measurement sites. The results are derived from
                                    modifying the impaired parameters utilising the sensitivity of power spectral density. It
                                    not only diminishes the size of the analytical model required for model updating but also
                                    reduces the uncertain parameters necessitating updates, facilitating a swift convergence
                                    of the iterative process [111]. Several recent studies have been conducted based on this
                                    power spectral density technique, such as Hadizadeh-Bazaz et al. [112], which evaluated
                                    corrosion-induced damage on coastal bridges. Bayat et al. [115] conducted failure detec-
                                    tion tests in concrete bridges using least squares. A Spanish study [116] examined the
                                    environmental impact of chloride on a coastal reinforced concrete bridge (Arosa, Span-
                                    ish region of Galicia) using the power spectral density method. The type chosen was a
                                    reinforced concrete bridge constantly eroded by chloride ions. According to this study,
                                    chloride corrosion can be subdivided into different levels. The partial spectral density
                                    method was compared with conventional techniques. It was concluded that the method
                                    applied could diminish the probable harmful effects on the environment by around 14%
                                    in the deck and by around 30% in the columns of the bridge in the state of bridge repair
                                    and maintenance. In the initial phase, the quantity of chloride ions is below the chloride
                                    threshold. Then follows the propagation phase, which includes corrosion followed by
                                    structure cover cracking leading to the serviceability state and, finally, the limit state [117].
                                    Table 2 shows a few region-specific case studies using these techniques in crack detection
                                    and SHM of concrete bridges.

                                    Table 2. AI- and ML-based crack detection and SHM techniques.

 Reference       Objective        Place of       Technique         Dataset             Special          Outcome         Limitations/Future
                                   Study                                              Highlight                             Direction
                                                                                                         The study
                                                                                                      deployed local
                                                                                                      measurement        An extensive focus
                                                   Vibration-                        Fibre optic       sensors, train    on vibration-based
                                                     based                                                  and         analysis was laid out,
    [118]           SHM         United States                        NA           system for harsh    displacement
                                                 mechanisms,                                                            but no attention was
                                                along with ML                     cold conditions.     sensors, and        paid to feature
                                                                                                         Artificial          extraction.
                                                                                                        Intelligence
                                                                                                        algorithms.
                                                                  SDNET2018                                              Proposed that the
                                                                     [120],
                                                                 Hetrogenious         Extensive                         Atrous convolution
                    Crack                                                          training time, a       Crack         method permits the
                 detection in                                    (308 images),
                                                                Homogeneous          multitude of     identification    usage of a sizeable
    [119]        UAV-based        Norway            CNN                              parameters
                    bridge                                       (400 images)                          accuracy of        receptive field
                  inspection                                                         RCNN,    and     CNN is 81%.            without
                                                                  UAV-based             YOLO.
                                                                   images of                                            compromising the
                                                                3000 × 4000 pixels                                          resolution.
Appl. Sci. 2025, 15, 4855                                                                                                                    12 of 35



                                    Table 2. Cont.

 Reference       Objective         Place of      Technique          Dataset             Special            Outcome           Limitations/Future
                                    Study                                              Highlight                                 Direction
                                                   A fully                          BN layer amidst                             Although high
                                                 connected       2000 images of     convolution and                              accuracy was
                Identification                      layer           224 × 224        pooling layers                           achieved, practical
                      and                       comprising                                              Achieved more
                                                256 neurons        pixels were         normalised          than 90%              application is
    [121]      classification of    China                                                gradient        training and
                  cracks in                          was           used in 4:1                                               attainable only with
                   concrete                    placed ahead          ratio of           depression.         testing                  CNN.
                   bridges                                        training and       TL reduced the       accuracies.          Overfitting was
                                               of the Softmax        testing
                                                layer in the                            network’s                                 successfully
                                               VGG network                            training time.                               managed.
                                                                                                           Twin fold
                                               A model based                                            improvement
                                                    on FCN                                                     viz.
                                                  pixel-level                         A pre-trained          the SPP
                  Cracks,                       identification                         model was            module
               spallings, and                    was used to     1647 images of      utilised for TL     showcased a           The pre-training
    [122]      water erosion        China      study concrete      224 × 224          and tested on        1.3% mAP          sample deployed was
                detection in                                         pixels          data exhibiting    improvement,
                 concrete                            bridge                                                                    relatively small.
                  bridges                       delamination                           damage to            and 21%
                                                      and                           concrete bridges.    (20.9%) mAP
                                               reinforcement                                            improvement
                                                   exposure                                              was attained
                                                                                                          through TL.
                                               A model based
                                                on YOLO v3          Structural                              After the
                  Structural                                                         It also works in      sensitivity        Achieved results
                                               with the help        ImageNet        emergencies, like                         included 88% for
                   damage           New         of the Spatial                                            analysis, an        damage detection,
    [123]                          Zealand                          [124], and          just after an
                 detection in                     Pyramid         330 images of            active         accuracy of        while for spalling, it
                   bridges                                                             earthquake.         84.7% was              was 63%.
                                               Pooling (SPP)     high resolution                           obtained.
                                                   module
                                                                                                        Despite using a
                                                                                                         large dataset,
                                                    FCN                                                 an accuracy of        A large dataset was
                                                 pixel-level                           FCN surface          89.7% for         assembled to justify
                                               identification                            damage          delamination        the proposed model
                  Damage                                         734 images of
                segmentation                    for concrete                          detection was     was achieved.            on regions of
    [125]                           Japan          bridge          very low           accomplished
                of the bridge                                                                           Reinforcement         agreement, thereby
                                               delamination      resolution of         (automated       exposure was
                 using FCN                                          1 Mpx                                                    diminishing the risks
                                                     and                                 semantic          just 78.4%;              of highly
                                               reinforcement                         segmentation).      however, the        unpredictable in-field
                                                  exposure                                               weighted F1              inspections.
                                                                                                            score was
                                                                                                        around 81.9%.
                                                                                    An end-to-end
                                                                                   CNN model was        No pre-trained
                                                                                   used, with a total     model but
                                                Bridges were                        of 28 layers (16      achieved
                                                                                         were                                  Developed CNN
                                                 studied for                                                96.37%              outperformed
                                                   damage                            convolutional       accuracy in
                Bridge crack                                     6069 images of     layers, while 3                          conventional models.
    [90]                            China         detection                                                  crack           The adaptable model
               detection with                    induced by      224 × 224 pixels were max-pooling      identification.
                    UAV                                                                 layers)              Data             can be ingrained in
                                                earthquakes
                                                  and other                         10 CNN layers       augmentation         any CNN for feature
                                               seismic events                     were attributed to     was used to              extraction.
                                                                                  the Atrous Spatial       fulfil the
                                                                                   Pyramid Pooling      required data.
                                                                                   (ASPP) module.
                                                                                                             It was a
                                                                                                            two-step
                                                                                                             process:
                                                                                     With the help of   initially, a basic
                                                 UAVs and                                                 background
                                                R-CNN were                           extracted crack
                                                                                      image blocks,           model
                Bridge crack                      applied to                                              formulated         It was based on CNN.
                                                 expose and       384 images of      both area-based
    [126]      detection with       Korea                                                                using a point        The Cifar-10 dataset
                    UAV                        pinpoint cracks   256 × 256 pixels      and width-                                  was used.
                                                                                       dependent          cloud-based
                                                  in bridge                         crack parameters      method was
                                                   surfaces                                              made. Surface
                                                                                     were exhibited.      cracks were
                                                                                                        later identified
                                                                                                         using R-CNN
                                                                                                             and TL.
Appl. Sci. 2025, 15, 4855                                                                                                                      13 of 35



                                        4. Al and ML in Bridge Inspection
                                             AI and ML are new tools that are being adopted in construction to improve pro-
                                        ductivity. They enhance the project’s evaluation and contribute to the monitoring and
                                        inspection of infrastructure. Nowadays, AI and ML are becoming common in bridge in-
                                        spection. Hence, this section is further categorised into NN-based techniques, YOLO-based
                                        techniques, and other techniques used for bridge inspection.

                                        4.1. Neural Network-Based Bridge Inspection Techniques
                                             Table 3 gives a summary of recent research on CNN- and ANN-based bridge inspection.

                                        Table 3. Description of recent studies based on neural networks.

  Reference            Objective                Technique                   Dataset                  Outcome                Feature/Limitations
                                           Image augmentation
                   To develop a crack       was achieved using         A total of 167 RGB     Enhanced accuracy and        5% enhancement in
                                                                           images of                                            accuracy.
     [127]          detection model         rotation, offset, flip,                           robustness, along with a
                       using TL.                                       1024 × 768 pixels.                                 Model was trained on a
                                            fill, clip, and zoom.                               stupendous F1 score.       very small dataset.
                                             CNN and VGG16
                                                                                                                         Emphasis was placed only
                                                                                              Data processing achieved
                 Reviewed ML-based                                                                                        on using fog devices to
                                                                                                by the Hilbert–Huang
                 algorithms used for         ANN, CNN, and                                                               minimise noise filtering and
     [128]                                                                    NA              transform or the wavelet
                     the SHM of                  SVM                                                                     enhance data compression
                      buildings.                                                              packet transform yielded
                                                                                                     good results.          and data fusion after
                                                                                                                              seismic events.
                                                                                                                           Learning outcomes of
                                                                                                                          pre-developed networks
                                                                                                  ICA and GA were         improved along with the
                   To investigate the                                                             intermingled with       prediction error with the
                      link between                ANN,                                        pre-developed ANN and       help of advancements in
                        enhanced            Hybrid ANN- ICA,                                                                        ANN.
     [129]           computational                                            NA              hybrid ANN to formulate
                                            Hybrid ANN-GA                                                                 The study used vibration
                 intelligence and SHM                                                            two hybrid models.
                                                                                                                            data from controlled
                        solutions.                                                              Improved prediction        laboratory conditions.
                                                                                                        error.
                                                                                                                           No explicit comparison
                                                                                                                          with real-world damage
                                                                                                                                  scenarios.
                                                                                                                         Besides cracks, other types
                                                                                               The results were better     of damage, like spalling
                                                                                                 than those of faster    and exposed reinforcement,
                                                                       Canon EOS 5DS R        R-CNN with predefined
                    To Improve the                                      camera captured                                       were also detected.
     [130]                                        R-CNN                                            anchor points.        Damage quantification was
                         mAP.                                          1000 digital images
                                                                                              84.56% was the average            not conducted.
                                                                      of 8688 × 5792 pixels
                                                                                               identification accuracy       No consideration of
                                                                                                      achieved.               environmental and
                                                                                                                            operational variations.
                                                                                                                          The proposed model has
                                                                      The training dataset                                     already surpassed
                                                                         (75%) contains                                       ML-based GPR data
                                                                        17,388 CNN data                                             networks.
                                                                              points.                                     The dependability of the
                 To detect sub-surface                                 The testing dataset       A high accuracy of
                   damage in bridges                                                                                      1D-CNN is dependent on
     [131]            using NDT                    CNN                 featured 2898 GPR      around 84% was obtained    the quality and uniformity
                 technology and GPR.                                         signals.         with the proposed model.
                                                                                                                         of GPR data. Disparities in
                                                                         The validation
                                                                      dataset uses a sample                              data gathering techniques,
                                                                         with the same                                      climatic conditions, and
                                                                       amount of samples.                                    device calibration may
                                                                                                                           influence model efficacy.
                  To explore several
                  ML techniques in                                                             ANN is best suited for    Reinforced concrete bridges
                  structural design,                                                             classification and
                                                   ANN                                            regression tasks.           were explored in
     [132]       construction quality              CNN                        NA
                                                                                               CNN is best suited for         microscopic detail;
                 management, bridge                SVM
                                                                                                image information,       however, feature extraction
                   engineering, and                                                                                        techniques are missing.
                 reinforced concrete                                                                processing.
                  bridge inspection.
Appl. Sci. 2025, 15, 4855                                                                                                                       14 of 35



                                         Table 3. Cont.

  Reference            Objective                 Technique               Dataset                    Outcome                  Feature/Limitations
                                                                                                                           The combination approach
                                                                     A dataset of 36 3D                                   (vision and infrared images)
                                                                   CbCr-IR images. The       Promising results were        enhanced the reliability of
                  Identify and classify                              training included       obtained: 88.64% mAP               damage detection.
     [133]            surface and              Faster R-CNN        72 images, including     for surface corrosion and
                 sub-surface corrosion                                                                                    The model was trained and
                    in steel bridges.                               36 rotated versions      88.59% for sub-surface        tested on only two bridges’
                                                                    (180 degrees) of the            corrosion.               data (First Jindo Grand
                                                                      original images.                                       Bridge and Deung-Sun
                                                                                                                             Bridge in South Korea).
                                                                                                Maximum effective
                                                                                                 results in terms of         Not only cracks were
                                                                                            accuracy were attained by     detected, but other damage
                                                                     The testing dataset        the proposed Faster              types, such as
                     To propose a                                  was divided into 300,           R-CNN when                   reflection cracks,
                                                                     500, and 900 MHz         there were 0.3 anchors        water damage pits, and
                    deep-learning                                       transmission
     [134]          system, Faster             Faster R- CNN                                       and a 0.7 ratio.        uneven settlements, were
                                                                   frequencies. The ratio   Results in accuracy were              also detected.
                 R-ConvNet, to detect                              of GPR images in the
                  pavement distress.                                                        reflection cracks (88.31%),        GPR’s data lower
                                                                     three transmitting          water-damage pits          resolution or unsuitable
                                                                   frequencies was 1:1:1.      (90.56%) and uneven           frequency ranges can
                                                                                               settlements (88.51%);       reduce detection accuracy
                                                                                                  While IoU was-            due to image detail loss.
                                                                                            reflection cracks (86.53%).
                                                                                                                          The combination approach
                                                                                                                               delivered enhanced
                                                                   Cellular phones and                                       damage detection and
                     An automated                                   FLIR 6.8 mm f/1.3       Inception V2 was applied      accuracy. The post-training
                 computerised system                                 thermal imaging                     to                   model displayed 98%
     [135]          can reduce time,               CNN               drones captured          a faster R-CNN model                  accuracy.
                 faulty inspection, and                               2086 crack and           and exhibited about         The dataset was collected
                    inspection cost.                               non-crack images of           80.35% accuracy.            from the University of
                                                                     838 × 638 pixels.                                    Tennessee at Chattanooga’s
                                                                                                                           old library parking garage
                                                                                                                                     ceiling.
                                                                      Out of 332 raw                                      Extravagant crack detection
                                                                                               A comparison of the
                   The vision-based                                images, 277 images of                                      of minute cracks was
                  solution uses deep                                                          proposed model with         achieved despite of limiting
                                                                    4928 × 3264 pixels
                 convolutional neural                                                         Canny and Sobel edge           environmental factors.
                                                                     were utilised for
     [136]       networks (CNNs) to                CNN                  training and            detection methods          The study lacks specifics
                 detect concrete cracks                                                       revealed better results.       regarding the model’s
                                                                     validation, while        The designed CNN is
                  without calculating                                  55 images of                                       performance across various
                    fault attributes.                                5888 × 3584 were       trained achieving around
                                                                                                  98% accuracy.           cracking types, widths, and
                                                                      used for testing.                                           orientations.
                                                                                                                             Detected five types of
                                                                                                                                 bridge damage:
                   Multiple damage                                                          Xception was better, with
                                                   CNN                                          94.95% accuracy.                cracks, corrosion,
     [137]            detection in                                  CODEBRIM [138].                                       efflorescence, spalling, and
                  reinforced concrete       Xception and Vanilla                            Vanilla rendered 85.71%
                     (RC) bridges.                                                                  accuracy.             exposed steel reinforcement.
                                                                                                                           Real-world validation of
                                                                                                                              the model is missing.
                                                                                                                            Different types of crack
                                                                                                                          families, viz. longitudinal/
                                                                   A total of 637 images,                                   transverse/turtle cracks
                                                                                             Promising corollaries             could be identified.
                  Detect cracks at the       Faster R-CNN and      each 512 × 512 pixels,
     [139]                                                                                  were attained, viz. 96.54%    The study fails to consider
                  bottom of bridges.                BIM            were captured using         recall and 92.03%
                                                                     a DJI M210-RTK                                          potential difficulties in
                                                                                                    accuracy.
                                                                            UAV.                                               synchronising and
                                                                                                                          updating BIM models with
                                                                                                                           real-time inspection data.
                                                                                                                             Stable GPU memory
                                                                                                                           occupancy while training.
                                                                                                                             Remarkable real-time
                                                                                                                          performance, accuracy, and
                                                                                            The improved CenterNet             robustness were
                 Drone photography                                 3000 Images having a      model reduced FPS by                encountered.
     [140]        of concrete cracks               CNN               size of 512 × 512       123.7 Hz, with 62 MB          The study lacks sufficient
                 was studied in detail                              pixels are captured          GPU memory
                   using ML tools.                                      using UAV.                                           details regarding the
                                                                                                 enhancement.                   dataset utilised,
                                                                                                                               encompassing its
                                                                                                                              provenance, image
                                                                                                                          dimensions, and collection
                                                                                                                                methodologies.
Appl. Sci. 2025, 15, 4855                                                                                                                     15 of 35



                                         Table 3. Cont.

  Reference            Objective                 Technique                Dataset                  Outcome                Feature/Limitations
                                                                                                                       Unremitting real-time crack,
                                                                                                                         especially, was possible
                                                                                                                       within a reasonable budget.
                                                                                                 The proposed
                                                                        1000 images of                                    The investigation may
                  Assessing cracks on          A combination                                combination model gave
     [141]                                   version of FRCNN          640 × 480 pixels      a 93.3% precision rate      inadequately assess the
                   concrete surfaces
                     using UAVs.             and ResNet model       from diverse datasets     and a quick inference        model’s capacity to
                                                                          were used.                                    generalise across diverse
                                                                                                time of 59.7 ms.
                                                                                                                       concrete constructions with
                                                                                                                        varying textures, colours,
                                                                                                                           and compositions.
                                                                                                                            Crack detection in
                                                                                               Attained accuracy          millimetres rather than
                  To detect cracks in                                                           of 99.22% for the      pixels is more accurate and
     [142]       millimetre units (not        Custom CNN and          NYA-Crack-Data                                      practically applicable.
                                               U-Net models               [143].            classification model and
                      in pixels).                                                                96.54% for the         The study is dependent on
                                                                                              segmentation model.      laser calibration to measure
                                                                                                                         the crack in millimetres.
                                                                                                                       A combination model was
                                                                                                                         developed using vision
                   Crack detection in                                                        About 92.81% accuracy       transformers and CNN.
                  structures including             CNN               SDNET2018 [120]
     [144]                                          ViT                 dataset.             was achieved in bridge    The model’s effectiveness in
                        bridges.                                                                crack detection.           detecting very fine or
                                                                                                                           hairline cracks is not
                                                                                                                          thoroughly evaluated.
                                                                                                                       All examined models had a
                                                                          A total of                                   minimum of 99.1% G-mean
                                                                      20,000 images of                                           values.
                                                                                              A 99% accuracy was       The model’s performance
                   Crack detection in                                227 × 227 pixels in
     [145]                                         CNN                                      featured with moderate            across varied
                   concrete bridges.                                  each category of                                 environmental conditions,
                                                                                                  expenditure.
                                                                        cracked and                                     such as different lighting
                                                                    non-cracked dataset.                               scenarios, surface textures,
                                                                                                                        and crack morphologies.
                                                                                                                       The technical changes made
                                                                          A total of                                        the proposed model
                                                                      6000 images with                                        suitable for local
                                                                    image resolution of       The model exhibited
                                              Lightweight deep                              97.42% accuracy, 97.62%      cross-channel interaction,
     [146]         Crack detection in                                 200 × 200 pixels       precision, and 97.23%     securing the dimensionality
                   concrete bridges.        CNN and unmanned
                                            aircraft system (UAS)       were used for          recall and attained                element.
                                                                    training, validation          93.25% IOU.             The effectiveness of the
                                                                     and testing in 7:2:1                                 model in detecting very
                                                                            ratio.                                     fine or hairline cracks is not
                                                                                                                           thoroughly evaluated.
                                                                                                                          Performed better than
                                                                                                                           CNNs as they fail in
                                                                                                                         background noises and
                                                                                                                        long-range dependencies
                                                                                               Precision: 73.74%,         between crack regions;
                                                   CNN               BlurredCrack [148],
                   Crack detection in           Square/strip                                     recall: 77.04%,           background noises.
     [147]          concrete bridge.                                  CrackLS315 [149],            F1: 75.30%,
                                                convolution              CFD [150].                                        The study does not
                                                                                                  IoU: 60.48%.              elaborate on how
                                                                                                                       MFSA-Net’s outputs can be
                                                                                                                         integrated into broader
                                                                                                                             structural health
                                                                                                                        monitoring frameworks.
                                                                                                                       Effective and accurate crack
                                                                                                                       identification was possible.
                                                                                                                        The study fail to perceive
                  Crack detection on                                                                                    long-range dependencies
                                                                                              The proposed model       between crack regions, and
                     the surface of           TensorFlow CNN           6000 images of
     [151]             concrete             and image processing                            exhibited an accuracy of
                                                                      227 × 227 pixels.                                   has weak suppression
                    infrastructure.                                                         97.11% and 97% F1 score.      ability for background
                                                                                                                          noises, leading to low
                                                                                                                          detection precision of
                                                                                                                               bridge cracks.



                                              Dung et al. [127] conducted a comparative study for the preliminary detection of
                                         fatigue cracks (three types) by inputting relevant data into a shallow CNN and VGG16.
                                         Gomez-Cabrera and Escamilla-Ambrosio [128] explored CNN, ANN, and SVM techniques
                                         and compared them for their applicability to concrete bridge crack detection. The basis of
Appl. Sci. 2025, 15, 4855                                                                                           16 of 35



                            comparison was input data, type of feature selection applied, data size, stage of damage
                            under consideration, and achieved accuracy of the deployed ML model. It was observed
                            that several combination techniques rendered promising results, such as when data are
                            generated by fusing multi-sensor information. Also, data processing achieved by Hilbert–
                            Huang transform or wavelet packet transform (both damage-sensitive feature extraction
                            methods) yielded good results. Emphasis was laid on using fog devices to minimise
                            noise filtering and enhance data compression and fusion after seismic events. Hybrid
                            approaches (physics- and data-based) were explored to overcome the bottlenecks of stand-
                            alone modelling. Studies revealed that accuracy can improve if anomalous sensor data
                            are combined with real-time monitoring. Gordan et al. [129] stated that conventional
                            human detection methods and normal statistical actions must be more accurate for damage
                            detection, besides being hefty and expensive. To overcome these, the MAE of various
                            models was compared. The learning outcomes of the pre-developed networks improved
                            along with the prediction error with the help of advancements made in ANN. Vibrational
                            information extracted from models under testing was utilised to arrive at the results.
                                 Yu et al. [130] used an algorithm based on k-means clustering to obtain anchor sizes
                            corresponding to damages. Fixed focal length and shooting distance were maintained
                            throughout the data acquisition phase to secure an explicit visual of damage size. The opti-
                            mised solution developed by the authors was better than Faster R-CNN, improving mean
                            average precision (mAP). Besides cracks, other types of damage, like spalling and exposed
                            reinforcement, were also detected. It was applied to the Anzac Bridge in Christchurch
                            to study various structural damages, and the results outmatched those of faster R-CNN
                            with predefined anchor points. Cracks, spalling, and exposed reinforcement had an 84.56%
                            average identification accuracy.
                                 Ahmadvand et al. [131] deployed a 1D CNN neural network and ground penetrating
                            radar (GPR) system to detect bridge decks. GPR data were obtained from human-generated
                            damage on eight experimental samples. The efficiency of GPR was augmented using a few
                            pre-extracted features. The type of CNN used was a one-dimensional type (1D) to discover
                            concrete bridge decks. Laboratory-based GPR consisted of artificially created sub-surface
                            defects and defect-free samples to classify the entire collection. A thoroughly investigative
                            study deploying ML algorithms for SHM in bridges, paying special attention to reinforced
                            concrete bridges, was carried out by Fan et al. [132]. Many aspects, like design, construction,
                            quality management, and bridge engineering work, were explored. The study supported
                            the idea that ANN is best suited for classification and regression tasks. ML algorithms like
                            SVM and Random Forest (RF) are easy to use and find the optimal parameters related to
                            the problem because of their smaller number of hyperparameters. CNN is best suited for
                            image information, processing, and establishing a connection between the dependent and
                            independent variables of high dimensions.
                                 Lim et al. [133] explored reinforced concrete bridges using vision and infrared ther-
                            mography. The hybrid image combines images captured with RGB cameras with infrared
                            camera data. The hybrid images were input into Faster R-CNN, which yielded details
                            about the corrosion-induced damage of bridges on the surface and also sub-surface damage.
                            Faster CNN led to automated corrosion detection. Practical application and sub-surface
                            corrosion, often missed in single modalities, were easily pinpointed.
                                 Gao et al. [134] input more than 3750 scanned images into a Faster R-CNN to identify
                            structural faults in concrete bridges. The proposed Faster R-CNN attained better results
                            in terms of accuracy when there were 0.3 anchors and a 0.7 ratio. Qurishee et al. [135]
                            performed bridge crack detection using a combination of Faster R-CNN and infrared
                            thermography. By applying Inception V2 to execute feature extraction for Faster R-CNN, a
                            model was developed that exhibited about 80.35% accuracy. The combination approach
Appl. Sci. 2025, 15, 4855                                                                                           17 of 35



                            delivered enhanced damage detection and accuracy. Cracks on the surface were identified
                            using a shallow CNN proposed by Cha et al. [136]. Comparative studies were conducted
                            to examine the performance of the proposed CNN using traditional Canny and Sobel edge
                            detection methods. The results reported show that the proposed method performs better
                            and can find concrete cracks in realistic situations like strong light, spots, and shadows.
                            Image processing techniques can be obstructed in real-world situations, and this study
                            proves a practical and applicable solution to these by detecting extremely minuscule cracks
                            up to 1.5 mm.
                                  Abubakr et al. [137] researched different damages, including cracks on reinforced
                            concrete bridges, to analyse their safety levels, plan maintenance, and understand service-
                            ability capacity. The image classification process detected five defects, including cracks,
                            using a combination of CNN’s Xception and Vanilla models. Gan et al. [139] conducted
                            a study to detect cracks at the bridges’ bottom portion using faster R-CNN and build-
                            ing information modelling (BIM) techniques. Crack images correlate with a BIM model
                            designed for the selected bridge and the box girder family exhibiting cracks, along with
                            three categories of cracks: transverse, longitudinal, and turtle. This unique combination of
                            bridge crack detection, consisting of UAVs and modelling techniques, helped detect remote
                            cracks, which are otherwise difficult to detect in manual inspection, and thus has practical
                            applicability in civil engineering.
                                  Kang et al. [140] carried out drone photography of concrete cracks and evaluated the
                            gathered information using ML tools like CNN; also, a model called the CenterNet model
                            based on CNN was proposed. In the first step, the conventional CNN model introduced a
                            channel-space attention mechanism, imparting the ability to analyse the image closely. After
                            that, a feature selection module was incorporated to scale the feature map. This module
                            served a dual purpose; in the downsampling stage, it combines images of similar sizes in
                            the channel dimension. On the other hand, in the upsampling stage, this module figures out
                            combined features and allows their fusion with the output features of upsampling. In the
                            final stage, target size loss is balanced through a smooth L1 loss to IoU loss. This is carried
                            out to diminish its inefficacy in adapting according to target size. Outcomes from this
                            study showcased a reduction in FPS by 123.7 Hz, enhancement in GPU memory by 62 MB,
                            increment in FLOPs by 3.81 times/sec, and increase in the AP by 15.4% when viewed in
                            contrast to the primordial (original) model. The collateral advantage of CenterNet was
                            that real-time performance and robustness were attained while GPU memory stability was
                            maintained throughout the entire operation, making the model practicable.
                                  Kim Bubryur et al. [141] undertook safe and practical experimentation to detect
                            surface cracks in concrete structures, allowing real-time assessment with the help of a
                            combination deep neural network and an autonomous UAV. The study used Fast Region-
                            based CNN (FRCNN) and Residual Network (ResNet), which permitted the real-time and
                            accurate detection of cracks through the ongoing live-video feeds. The study was based
                            on real videos transmitted by the UAV to a computer platform equipped with tools for
                            spotting surface cracks. About 1000 images from a diverse dataset were used to train the
                            FRCNN-ResNet model. The reported precession rate is 93.9% with a 59.7 ms inference
                            time. The model allows for improved safety and cost savings of civil infrastructures made
                            of concrete, including bridges. Sermet and Ishak [144] conducted a crack detection study
                            on bridges, roads, and concrete walls. A combination of vision transformers and CNN
                            was used to diagnose cracks in these three structures automatically. The performance of
                            the combination model was improved through various strategies like transfer learning,
                            optimised hyperparameters, and data augmentation.
                                  A study conducted by Shahin et al. [145] aimed towards the crack detection of concrete
                            bridges across the USA with the help of a combination model consisting of a visual trans-
Appl. Sci. 2025, 15, 4855                                                                                         18 of 35



                            former (ViT) having image enhancement detector algorithms. Traditional crack detection
                            techniques frequently prove inadequate due to their substantial dependence on time and
                            resources for implementation. Thus, the proposed model was a solution because combining
                            ViT with diverse image enhancer techniques led to better accuracy when detecting cracks
                            in concrete bridges. The CNN model achieved around 99% accuracy, and the proposed
                            model was per the Industry 4.0 rubric; it also exhibited automatic manual inspection at
                            low cost, allowing accurate and timely crack detection. Negative results can be obtained
                            for normal concrete if extra sophisticated specific tests are applied for crack detection.
                            Therefore, it is important to determine what type of test should be applied under what
                            occurrence and type of concrete. These innovations ensure safety through dependable
                            detection and prompt maintenance while aligning with Industry 4.0 goals by automating
                            manual inspections, lowering costs, and promoting technological integration in public
                            infrastructure management.
                                  Song et al. [146] conducted a study using unmanned aircraft images and a lightweight
                            deep CNN to detect concrete bridge damage to achieve pixel-level crack segmentation.
                            Along with the conventional encoder–decoder unit architecture, an hourglass-shaped
                            depthwise separable convolution structure was used to reduce the model parameters.
                            This was followed by introducing a lightweight channel attention module to enhance the
                            model’s fuzzy ability and segmentation accuracy. Local cross-channel interaction could be
                            achieved irrespective of dimensionality reduction, and there was a significant improvement
                            in the segmentation performance of the model because it was based on lightweight and
                            efficient attention modules.
                                  According to Zhang et al. [147], many methods based on square kernel struggle to
                            view and capture crack features efficiently; they also fail to reveal long-range probability,
                            and background noises become a limiting feature because of their restricted suppression
                            ability. All of these elements lead to reduced efficiency of bridge crack detection. To
                            overcome this problem, a multi-stage feature aggregation and structure awareness network
                            (MFSA-NeT) was proposed to detect concrete bridge cracks at the pixel-level. In the coding
                            stage, square and strip convolutions were combined to perceive a linear picture of cracks in
                            the concrete. Square convolution helped gather microscopic-level information. In contrast,
                            strip convolution interacted with local features to maintain the long-range dependent
                            relationship between various crack areas. Strip convolution also achieves suppression
                            of the immediate background around the crack region. Sharpened edges of the concrete
                            bridge crack were achieved using a feature attention fusion block that allowed for fusing
                            features from the encoder and decoder at the same stage. To fully utilise shallow detail
                            features and deep semantic features, the mix-up of features obtained from different stages
                            was conducted to extract fine-grained segmentation outcomes. Shashidhar et al. [151]
                            developed a method for crack detection in concrete structures. The method was based
                            on TensorFlow CNN and image processing tools, and thousands of cracked and non-
                            cracked images obtained from the structure surface dataset were used to develop the model.
                            Training efficiency was enhanced by extracting image features in the pre-processing stage.

                            4.2. YOLO-Based Bridge Inspection Techniques
                                 Many researchers have focused their work on the YOLO architecture for bridge
                            inspection techniques, which is described in Table 4. The main advantages of YOLO-based
                            solutions are that they are fast, allow near real-time object detection, and achieve high
                            accuracy in several applications. This subsection reviews studies using this architecture.
Appl. Sci. 2025, 15, 4855                                                                                                                        19 of 35



                                        Table 4. Description of recent studies based on YOLO.

  Reference            Objective                Technique                 Dataset                  Outcome                  Features/Limitations
                                                                                                                       Besides CNN, other methods
                                               The extracted                                 Accuracy obtained in      usually used, like ANN, were
                    To accurately and         thickness range                                sand pit experiments
                     autonomously                                    EMI data for 1D                                            overlooked.
                                             became the input         CNN training.             was 96.8% for          The models were trained and
     [152]        calculate reinforcing     data for a 1D CNN,                               overburden thickness      validated on a limited dataset.
                                                                      GPR data for
                   bar cover thickness          besides EMI         YOLOv3 training.            and 90.3% for          Pre-processing data from GPR
                      and diameter.         (electromechanical                                  reinforcement            and EMI in all fields is not
                                             impedance) data                                       diameter.                     possible.
                                                                       A total of 2068
                                                                     images of 1024 ×
                                                                      1024 pixels with                                  U-Net is used for semantic
                 Coarse and fine crack       Object detection                                                                  segmentation.
                  analysis of concrete                             various disturbances,
                                             network model         including mud stains,        U-Net model’s          Detecting cracks that occupy a
     [153]         bridges based on             (ODNM);                                      accuracy was 98.37%.      very small area relative to the
                                                YOLOv5;            water spots, shadows,
                 double detection and                                                                                     overall image remains
                 single segmentation.            U-Net              and blurriness were
                                                                    used in 8:1:1 ratio of                                      challenging.
                                                                   training, testing, and
                                                                        validation.
                                                                                                 The proposed          Efficiency was better than other
                        Detecting                                    SDNET2018 [120],                                      normally used methods.
                                                                      METU Campus            method was better in
                 fine-grained concrete                                                          mAP by around              The proposed approach
                                                                     Buildings dataset
     [154]            cracks using              STL-ELM                                        2.62%, and the F1         erroneously identified some
                                                                    [155], 28309 images       value improved by
                    pseudo-labelling                                                                                      samples from the no-crack
                                                                    of 450 × 450 pixels
                       techniques.                                                            4.40% compared to         category as images depicting
                                                                            [156].              existing studies.                  cracks.
                                                                                                                       Three types of YOLOV8 models
                                                                                                                       were compared, with YOLOv8x
                                                                                                                        giving the best results with a
                                                                                               The study reports        precision of 93.13%, recall of
                                                                    A total of 6315 crack    89.62% precision and         91%, and mAP of 90.13%.
                   Automatic and                                         images of             0.88 scores for IoU.        These are better results
                     robust crack                                  450 × 450 pixels with         The minimum            compared to the U-NET and
     [157]       detection in concrete       YOLOv8 models                                                                    U-NET++ models.
                                                                   labels derived from a     inference time/image
                     installations.                                 crack segmentation        was 27 milliseconds,      Combining inference results
                                                                          dataset.           representing at least a   with IoU thresholding may not
                                                                                               5% improvement.           consistently yield the most
                                                                                                                        effective fusion, particularly
                                                                                                                        when overlapping or unclear
                                                                                                                             cracks are present.
                                                                                                                         Not only concrete cracks but
                                                                                                                         nine different types of bridge
                                                                                                                            damage were identified
                                                                                                The proposed            (including cavity, leakage, and
                                            Different types of        A total of 7009         model’s efficiency            reticular/single crack).
                 Crack detection using     YOLO and YOLOR                images of           was enhanced, with              The model’s testing in
     [158]        YOLO in concrete          are used for crack      3264 × 2448 pixels       an accuracy of 97.5%      real-world circumstances, such
                       bridges.            detection in concrete   from concrete bridge          and an mAP            as on-site bridge inspections, is
                                                 bridges.          defect (CBD) dataset.       improvement of                    not addressed.
                                                                                                    2.7 %.                  The model’s efficacy in
                                                                                                                       identifying subtle or early-stage
                                                                                                                              defects that are less
                                                                                                                        conspicuous is not addressed.
                                                                                                                       Several types of concrete bridge
                                                                       A dataset was          94.2% mAP for all        damage, including cracks, were
                     Multidamage                                   created having cracks     classes was attained;          successfully identified.
                    identification in                                                        other values were as
     [159]          high-resolution        YOLOv5 and AWCM           (4980), spallation        high as spallation      Fluctuations in light, shadows,
                    concrete bridge.                                (5225), holes (5211),       98.1% and rebar          and image resolutions can
                                                                     and rebar (5020).              99.4%.              influence detection precision
                                                                                                                                and accuracy.
                                                                                                                       Superordinate flexibility so that
                                                                       A total of 3960                                 one can grapple with disparate
                                           YOLOv8, with slight     images (3320 images
                   Concrete damage            modification, a                                                                         tasks.
                                                                     of 224 × 224 from       A precision of around        The model may encounter
     [160]            detection in         decoupled head with     BSD dataset and 640
                 reinforced bridges in     two components, viz.                              97% and almost 95%        difficulties detecting minute or
                                                                    images from Hong         recall was obtained.
                     Hong Kong.             Detection head and      Kong bridge crack                                      faint cracks, especially in
                                            classification head.                                                         intricate backdrops or when
                                                                     dataset (HKBCD).
                                                                                                                        cracks are partially concealed.
Appl. Sci. 2025, 15, 4855                                                                                                                       20 of 35



                                         Table 4. Cont.

  Reference            Objective                 Technique                 Dataset                 Outcome                 Features/Limitations
                                                                                                  Four types of       Twin benefits were achieved by
                                                                                               mechanical cracks              using transposed
                                            YOLOv5-TS with the                                were distinguished      convolution–enhanced network
                                             following output                                viz. horizontal cracks      capacity that enabled it to
     [161]        Identified cracks in            features-             ZJU SYG [162].        (0◦ –20◦ ), low-angle   self-learn weights and minimise
                   concrete bridges.         mAP@0.5 (0.752),                                   cracks (20◦ –45◦ ),    characteristic information loss.
                                            mAP@0.5:0.95 (0.518),                                vertical cracks      Although DCGAN is utilised to
                                             and recall (0.794)                                  (70◦ –90◦ ), and      enhance the dataset, the initial
                                                                                               high-angle cracks        deficiency of authentic crack
                                                                                                    (45◦ –70◦ ).        images presents difficulties.
                                                                                                                        A generalised investigation
                                                                     The authors created a                             takes care of detecting cracks
                                              A combination of           multi-source,       Outcomes surpassed         across various domains and
                  Crack detection in         U-Net, Gabor filters,     annotated crack        Intersection over
     [163]        concrete bridges at        and Convolutional                                  Union (IoU) of                 backgrounds.
                                                                        dataset of 1200                                The integration of UNet with
                     pixel-level.              Block Attention       images of 200 × 200      60.62% and an F1
                                                  Modules.                                     score of 74.49%.           Gabor filters and CBAM
                                                                            pixels,                                        increases the model’s
                                                                                                                                complexity.



                                               YOLOv3 was chosen by Li et al. [152] to study scanned images and their reflected
                                         signals of bridges, especially reinforcement types. An overall idea of the thickness range
                                         of the reinforcement bar was thus estimated. Ma et al. [153] studied double detection
                                         and single segmentation preliminary detection of crack images using a Deep Learning-
                                         based initial crack detection network. A few rectangular boxes that contained cracks
                                         were obtained. Then, in each rectangular box, a Deep Learning-based fine crack detection
                                         network was employed to identify and locate the actual detected crack region to extract the
                                         accurate location of the crack. The detected cracks were then put through image semantic
                                         segmentation to segment the identified cracks. There were two detection stages. In the
                                         course detection stage, the complex background was excluded, leading to the identification
                                         of regions that contain cracks. The results from this stage were further processed during
                                         the fine detection stage, reducing false detection and enhancing detection accuracy. In
                                         the segmentation stage, the detected cracks were scrutinised in detail to quantify the
                                         crack width. Sohaib et al. [154] pinpointed that generalising infrastructure inspection is
                                         equally important despite of the enormous data available on measuring cracks in concrete
                                         using deep learning methods; only some models can be used without re-training. So, this
                                         study was executed with the help of step transfer learning (STL) and extreme learning
                                         machines (ELMs) to create an automated mechanism to figure out surface cracks in concrete
                                         infrastructure. From a diverse set of source images, STL can meaningfully generalise
                                         abstract features while ELM enables the proposed model to overlook the limitations of the
                                         optimisation of conventional ANNs. Hence, the model achieved automatic inspection and
                                         provided generalisation ability. Fine-grained crack detection in concrete buildings was
                                         conducted by Sohaib et al. [157]. Due to pseudo-labelling, the model can be effectively
                                         used on a limited data size. This model allows real-time implementation because of the
                                         integration of quantised YOLOv8 models. The integration deployed in this study provides
                                         good crack detection performance, mitigates overfitting, and reduces inference time. Three
                                         different YOLOv8 models were used, and each model exhibited promising results. During
                                         the training phase, YOLOv8x exhibited maximum precision, recall, and mAP values. Three-
                                         fourths of the images were used to train the three YOLOv8 models, and the leftover images
                                         were deployed as inference data to evaluate each model’s performance. The training dataset
                                         images were subdivided into three subsets for three models. The incongruous and complex
                                         background did not present any bottlenecks when working on the proposed models.
                                               A multi-apparent detection of damage on concrete bridges based on YOLOR was
                                         proposed by Sun et al. [158]. A concrete bridge defect (CBD) dataset comprising more than
                                         7000 images was chosen to distinguish as many as nine bridge defects, including cavity,
Appl. Sci. 2025, 15, 4855                                                                                             21 of 35



                            single crack, pockmark, reticular crack, rust expansion, leakage, whitening, spalling, and
                            exposed rebar. Using the CBD dataset, comparison experiments on performance were
                            conducted among YOLOv3, YOLOv4, YOLOR-640, and YOLOR-1280 to finally choose the
                            best model. A model called YOLOR-BDIM was developed, and it was selected after taking
                            care of defects in bridges, choosing suitable anchor boxes, and localising loss function.
                                  Tang et al. [159] conducted a Deep Learning analysis for multi-damage identification
                            in high-resolution concrete bridge component imagery. For efficient and better learning of
                            damage features by the network, the high-resolution images are converted into sub-images
                            using the help of the Auto-adaptive Window Cropping Method (AWCM) proposed in
                            this study. The advantage of such a cropping method is that cropped images justify their
                            label information, and damaged features are protected from destruction during cropping.
                            A balance in the volume of different types of damage had to be maintained to prevent
                            overfitting. This balanced dataset can be applied to train the DL network and prepare a
                            multi-damage identification model. The restoration of sub-images into their actual high-
                            resolution image and prediction boxes of damage can be achieved after identification. The
                            results show that this model performed better than the other three conventional models
                            (direct input of original images, sliding window cropping method, along with random
                            centroid cropping process) tested.
                                  Xiong et al. [160] conducted a study in Hong Kong, one of the most populated cities
                            globally that witnesses jam-packed traffic all year round. This makes automated bridge
                            inspections more desirable. A modified version of YOLOv8 was proposed along with
                            added features of a global attention module and Intersection over Union loss function to
                            accomplish correct determination of cracks and also ameliorate the generalisation ability of
                            the proposed model, which was named YOLOv8-GAM-Wise-IoU. The proposed model was
                            highly economically effective because it maintained a modest size of 93.20M parameters
                            and cut down the cost of training and inference processes. The model exhibited a high
                            success rate in maintaining the safety and integration of reinforced concrete bridges in the
                            Hong Kong environment.
                                  Zhang et al. [161] identified cracks in concrete using YOLOv5-TS (this initial model
                            was deployed in combination with SPPCSPC) to achieve better adaptive image output
                            and extract multiple-size receptive fields. Four types of mechanical cracks (based on crack
                            inclination) were distinguished, viz., horizontal cracks (0◦ –20◦ ), low-angle cracks (20◦ –45◦ ),
                            vertical cracks (70◦ –90◦ ), and high-angle cracks (45◦ –70◦ ). An applicable and practical
                            model was the end product of the study, which was YOLOv5-TS with the following output
                            features: mAP@0.5 (0.752), mAP@0.5:0.95 (0.518), and recall (0.794). Experiments were
                            executed on the ZJU SYG crack dataset. Twin benefits were achieved using transposed
                            convolution–enhanced network capacity that enabled it to self-learn weights and minimise
                            characteristic information loss. According to Zoubir Hajar et al. [163], cracks on bridge
                            surfaces can severely hamper their safety and serviceability properties. Typically, available
                            manual bridge inspection methods are restricted because of the severe workload of data
                            processing and are also highly dependent on the subjective judgement of the inspecting
                            professionals. This study was based on crack segmentation methods that involved U-Net,
                            Gabor filters, and convolutional block attention modules. Hence, both spatial and frequency
                            domains were focused so that ameliorated crack detection could be obtained and the impact
                            of image disturbances could be reduced. The authors created a multi-source annotated
                            crack dataset to train and evaluate their proposed model. The entire setup was designed to
                            expose the model to different types of crack appearances and complex backgrounds that
                            honed the model’s generalisation capacity. A few important results achieved by the model
                            are an IoU of 60.62% and an F1 score of 74.49%, transcending benchmark segmentation
Appl. Sci. 2025, 15, 4855                                                                                                                     22 of 35



                                      networks. The model allows cross-domain feature fusion and multi-source data utilisation
                                      in crack segmentation in situations with multiple patterns and diverse backgrounds.

                                      4.3. Other Techniques for Bridge Inspection
                                           This subsection presents another set of studies that have emphasised the use of general
                                      techniques in SHM for bridge inspection, and they are summarised in Table 5.

                                      Table 5. Description of recent studies based on other techniques.

 Reference         Objective               Technique                Dataset                 Outcome                   Features/Limitations
                                         The mask branch
                                        ProtoC1 keeps the                                                       Training cost was minimised, and
                                           quality of the                                                      enhanced robustness was achieved.
                                        instance masks the     The 600 underwater         Accuracy was         Model volume can be achieved by
                                       same as the original   concrete crack images    achieved at 0.945 at
              Develop real-time,                                                                                   replacing the backbone with
                                          branch, reduces      of 704 × 480 pixels           129 FPS.
   [164]       pixel-level crack                                                      Reduction in volume;        LCANet, slightly altering the
                                          parameters and         include uneven                                              accuracy.
                  detection.                                    cracks of varying     suitable for low-lying
                                          complexity, and                                                           Compared to the baseline
                                                                     degrees.                devices.
                                           speeds up the                                                       YOLOv8n-seg model, there is a 3%
                                       processing speed of                                                       reduction in detection accuracy.
                                      the prototype branch.
                                                                                        Urged to replace        Along with several AI tools, other
                                                                                        visual inspection       methods of drone technology and
             Advancements in AI        Drone technology                                 with drone-aided         3D printers were also discussed.
   [24]      and new technologies                                     NA                   technology.
               for bridge SHM.         and 3D printers.                                 Drones can fly at       The performance of SHM systems
                                                                                       high altitudes and      using AI, drones, and sensors is not
                                                                                      have hi-tech cameras.       deeply analysed in this study.

                                                                                                                  Poor bridge condition was held
                                                               800 high-resolution                              responsible for the false indication.
                                                                                       Only actual damage
                                                              (HR) images and 100                              Identifying very fine or propagating
                  Develop an           Sub-surface bridge                             (cracks) was detected.
                                                               low-resolution (LR)      False results were          cracks remains challenging.
              automated bridge            damage and               images were              efficiently
   [165]                                                                                                         Fluctuations in light and surface
               crack evaluation        delamination were        randomly picked       diminished (accuracy
                   method.                 detected.             from the DIV2 K                                  conditions might influence the
                                                                                       by 49.91% and recall       precision of crack identification
                                                               dataset for training
                                                                                           by 13.31%).          algorithms, resulting in either false
                                                                  and validation.
                                                                                                                       positives or negatives.
                                                                                                                 The combination of STDC-Net
                                                                                                                     creates a new DBR-Net.
                                                                                                                In the case of real-time, the crack
                                                                                                                  detection rate was as good as
                                                                                         The proposed                     37.0 images/sec.
                                                              The training dataset                                 The technique may exhibit
               Prioritise bridge                               has 28,800 images,     DBR-Net was tested
                                                                                       on three datasets,      diminished efficacy in identifying
   [166]      safety maintenance           STDC-Net.           the testing set has     rendering 97.54%            minute cracks owing to the
               due to noise and                                  9600, and the          accuracy on the        resolution constraints of the input
                 hazy images.                                  validation set has                                              images.
                                                                                      authors’ self-made
                                                                      9600.                 dataset.             The model may have difficulty
                                                                                                                    differentiating cracks from
                                                                                                                 background noise, resulting in
                                                                                                                 either false positives or missed
                                                                                                                             detections.
                                                                                                               A study on infrared thermography
                                                                                                                 and the VGG 16 model and its
             Detect different types                                                                             applicability in concrete damage
                                                                                          MobileNetV2
               of defects in both                                                       detected several       detection; however, other ML tools
                  regular and                                                           damage types in         were overlooked. The chances of
   [167]        thermographic           VGG 16 model.                 NA                                          false detection were minimal.
                                                                                        thermal images,           The study focuses on severely
              images in a timely                                                           identifying
               and cost-effective                                                                               compromised concrete structures,
                                                                                         79.7% damage.         potentially restricting the relevance
                    manner.
                                                                                                                   of the findings to those with
                                                                                                                          milder damage.
Appl. Sci. 2025, 15, 4855                                                                                                                        23 of 35



                                      Table 5. Cont.

 Reference         Objective               Technique                  Dataset                  Outcome                    Features/Limitations
                                                                                                                   With the assistance of this extracted
                                                                 Trained on 10316 B                                    reinforcement information, a
             Automatic corrosive                                   Scan images of                                     contour map could be created
                 environment                                                                SSD was able to
   [168]                                      SSD.              300 × 300 pixels and      figure out 677 bars;      displaying bridge deck corrosion.
              detection of bridge
                                                                   tested on 2578           accuracy—98%.           Establishing precise ground truth
             decks from GPR data.
                                                                       images.                                      for model training and validation
                                                                                                                                is difficult.
                                                                                           HR images were
                                                                   The data were         compressed into the
                                                                    collected by                                    The second method was better for
                                                                                               network.            large damage (corrosion), while the
               Perform damage                                    manually labelling      In the next step, the
               segmentation by        Pre-trained VGG was                                                             first method was successful for
   [169]                                used to pre-train        200 steel corrosion        HR image was
             entering varying data                                                                                        large damage (corrosion).
                                              U-Net.                 images and               cropped to
                     sizes.                                                                                        Relatively small and specific dataset
                                                                 500 rubber-bearing        224 × 224 pixels,
                                                                                                                     used for training and evaluation.
                                                                   crack images.         which was also input
                                                                                          into the network.
                                                                                                                             Cracks as small as
                                                                                                                         0.1 mm was also detected.
                                                                 This study collected      Performance was          The system used performed well
                                                                  images of concrete       determined using        compared to conventional Otsu and
                                       Median Absolute            cracks between 0.1         probability of                   Niblack methods.
               Pixel-level crack       Deviation (MAD);         and 1.5 mm. An AF-s         detection (POD)          Overestimated the width of the
   [170]     detection in concrete.    Median Absolute             Nikon 24–70 mm        curves that displayed       cracks due to selection of higher
                                      Deviation (for edges).     f/2.8 G ED lens and        94% success in                        k-value.
                                                                  Nikon D810 digital         narrow crack              Some noise is still detected as
                                                                camera were used for      detection and 100%          cracks, which may lead to false
                                                                       imaging.            for wider cracks.
                                                                                                                     positives due to the detection of
                                                                                                                             cracks up to 1 mm.
                                                                                                                     The practical application of the
                                                                                                                    proposed model on a real bridge
                                           Cracks were            A total of 15298           The spawned            delivered accurate and relevant
              Crack detection in         segmented and              images were
               concrete bridges                                                           framework gave a                      outcomes.
   [171]                              identified as per their    extracted from the                                Environmental variables, including
              using drones, Deep                                 11 existing public       precision of 77.5%
                                          georeferenced                                                             light fluctuations, shadows, and
             Learning geofencing.                                     datasets.            and 76.5% recall.
                                           coordinates.                                                             surface reflections, can affect the
                                                                                                                   accuracy of crack detection during
                                                                                                                            drone operations.
                                                                                                                     Cost-effective and user-friendly
                                                                A subset of the public                             model adept in crack exploration on
                                       Varied image (taken                                The result for crack
                Concrete crack                                         dataset                                      discriminable concrete structures.
                 detection on         by Nikon camera and         SDNET2018 [120],       detection in terms of     No large training data were sought.
   [172]     structures, including        iPhone 7 Plus)           along with the          the F1 score was        Furthermore, images were captured
                                       processing methods                                98.87% in the case of
                   bridges.                                         experimental               bridges.                       using iPhone.
                                            were used.           laboratory sample.                                  Poor image quality can lead to
                                                                                                                       inaccurate detection results.
                                                                                           The loss function of    The model performed well even in
                                                                                          the presented model      diffused/dim light and a complex
              Crack detection in                                  A self-prepared                                              background.
              concrete bridges at                                    dataset of           confirmed a smooth
   [173]      pixel-level with the    Computer vision and         2500 images of                 decline.            The research fails to address the
                                        Deep Learning.                                      Real-time efficient    issue of perspective distortion that
              help of drones and                                   600 × 400 and           crack detection was      may arise when UAV cameras are
                Deep Learning.                                   1200 × 800 pixels.      justified by 35.04 FPS    not perpendicular to the inspected
                                                                                           detection efficiency.                 surface.
                                                                                                                    Pixel-level quantitative analysis of
                                                                                                                    the exigent geometric parameters,
                                                                                                                    including crack area, crack length,
                                                                                                                       crack mean width, and crack
                                                                                                                          max-width, was applied.
                                                                                                                   The current dataset is self-made and
                                                                A large-scale concrete      Segmentation                       relatively small.
             Pixel-level concrete                               crack image dataset        performance was            The existing dataset comprises
   [174]     crack identification          ResNet-50.                consists of          better than regular          pictures taken using standard
             with quantification.                                  1242 images of         models, giving an          cameras, constrained by ambient
                                                                  227 × 227 pixels.          83.07% IoU.
                                                                                                                   factors like lighting. These cameras
                                                                                                                          are limited to capturing
                                                                                                                    two-dimensional images and lack
                                                                                                                      the capability to convey further
                                                                                                                   spatial information such as distance
                                                                                                                                   or depth.
Appl. Sci. 2025, 15, 4855                                                                                           24 of 35



                                 Wu et al. [164] proposed a lightweight, real-time, pixel-level crack detection method
                            based on an improved instance segmentation model. The new prototype mask branch
                            ProtoC1 keeps the instance mask quality identical to the original branch, significantly
                            reduces the parameters and complexity in the prototype mask branch, and speeds up
                            the processing speed of the prototype branch. The reduction in volume, with minimal
                            computational prerequisites makes it practically suitable for low-lying devices. Training
                            cost was minimised, and enhanced robustness was achieved by applying a cross-domain
                            transfer learning strategy. Zinno et al. [24] conducted a unique study deploying AI tools
                            with the most trending techniques of drone technology and 3D printers to carry out SHM
                            for bridges. They emphasised replacing visual inspection with added technology because
                            they could study the condition of bridges from all possible angles and figure out specific
                            damage caused by their high flight altitude. They can fly in different weather conditions,
                            are equipped with high-tech cameras, and can take pictures continuously while monitoring
                            bridges, which can later be processed by ML, DL, and the Internet of Things.
                                 Jang et al. [165] detected bridge cracks using an ML system based on deep super-
                            resolution segmentation. Accurate crack identification was achieved at 100µm by com-
                            bining images of two forms. Sub-surface bridge damage and delamination were detected
                            with less input effort and costs. Poor bridge condition was held responsible for such a
                            false indication. Along with a unique ML method, infrared images were also combined to
                            obtain good-quality results. Li et al. [166] garnered a fruitful and effective combination of a
                            Short-Term Dense Concatenate Network (STDC-Net) and a refinement network developed
                            to explore and study cracks using bridge surface crack segmentation. It improved the crack
                            detection rate and fully harnessed information obtained from binary cross-entropy loss
                            and dice loss. The entire setup was used to observe and unravel segmentation results by
                            refining the segmentation results provided by the offset map based on the training and test
                            stages. The STDC-Net and a refinement network were combined to create a new dense
                            boundary refinement network (DBR-Net). In the case of real-time, the crack detection rate
                            was as good as 37.0 images/s.
                                 The work of Pozzer et al. [167] considered that damage in dark or internal places
                            often goes unnoticed by conventional images. This study tried to overcome this using
                            thermal (infrared) images and ML models. These images were fed to a VGG 16 model
                            and exhibited enhanced righteousness as chances of false detections were minimal. The
                            results from two concrete bridge decks proved that many varied damage types could
                            be detected by MobileNetV2 in thermal images, identifying 79.7% of damage, including
                            patches, delamination, cracks, and spalling on concrete. Zhang et al. [168] conducted
                            extensive and detailed research on the most recent available trends and limitations, where
                            DL algorithms can be utilised for SHM in the case of bridges. The study showed that
                            vibration-based and vision-based processes can be used for damage detection/diagnosis.
                            With the assistance of this extracted reinforcement information, a contour map displaying
                            bridge deck corrosion could be created.
                                 Shi et al. [169] directed their study to explore the application of a U-Net to find bridge
                            corrosion and cracks. This study used a pre-trained VGG architecture to pre-train the U-Net,
                            using compressed high-resolution input images. Two image input methods were covered
                            to obtain the segmentation results. One approach is Squashing Segmentation, which inputs
                            compressed high-resolution images straight into the VGG-UNet model, whereas Cropping
                            Segmentation uses cropped images sized 224 × 224 as input. The second method was
                            better for large damage (corrosion). In contrast, the first method was successful for large
                            damage (like corrosion). Avendano et al. [170] developed a bridge crack detection model
                            that outperformed the traditional Otsu and Niblack methods in achieving better accuracy,
                            precision, and F1 score values. This model was developed on Median Absolute Deviation in
Appl. Sci. 2025, 15, 4855                                                                                           25 of 35



                            images, and the pre-processing steps were highly restricted. Crack edges were determined
                            using Laplace as the detection method, while width was obtained for each centreline
                            point. The structure’s performance was calculated using the probability of detection curves
                            that revealed actual crack size, and the model was efficient in detecting cracks of 0.1 mm
                            narrowness with 94% probability. In contrast, cracks of larger width were 100% detected.
                                 Hu et al. [171] proposed the combination of drones and DL methods for automatic
                            crack detection of bridge decks. A three-tier framework that embodied orthomosaic map
                            generation, crack detection oriented on DL, and georeferencing and visualisation in a
                            geographic information system (GIS) platform was proposed. Georeferencing coordinates
                            were vital in segmenting, identifying, and extracting lateral impregnated cracks into a GIS
                            platform. This step enabled magnified visualisation and spatial crack analysis. The model
                            was applied to a real bridge, and the outcomes revealed that it can detect and analyse
                            cracks accurately and efficiently. Also, this framework is adaptable and can be applied to
                            diverse infrastructure types.
                                 To counterbalance the obstacles of traditional image processing that conduct crack
                            detection based on pixels, [68] used more practical units of measurement (millimetres) to
                            measure concrete cracks in bridges. The investigation followed three steps that harnessed
                            DL and image processing methods for conducting crack classification, segmentation, and its
                            measurement. Custom CNN and U-Net were used for crack classification and segmentation
                            in the first two stages. The final module used a laser calibration method that facilitated the
                            measurement of a crack in millimetres. The main absolute error for crack was described
                            to be 0.16 mm. This showed that combining Deep Learning with laser calibration is a
                            promising solution. Also, because the measurement is carried out in millimetre units, it
                            provides details of structural damage better than the conventional pixel-based methods,
                            making this type of experimentation more practical in the field.
                                 Shalaby et al. [172] conducted a crack detection study on bridge decks, concrete cubes,
                            and walls. The proposed algorithm was randomly tested on 825 images extracted from
                            two random datasets, viz., the authors themselves obtained 225 concrete cube samples,
                            and 600 images were obtained from the open dataset SDNET2018 [120]. The dataset had
                            images with crack sizes ranging between 0.06 mm (narrow) and 25 mm (wide). A 16 MP
                            Nikon camera was used to take these images from a distance of 500 mm without zoom.
                            The 225 images taken by the authors of concrete cubes were captured with an iPhone 7
                            Plus, consisting of dual 12 MP wide-angle and telephoto cameras.
                                 Song et al. [173] investigated the efficacy of combining DL and UAV photography in
                            the pixel-level crack detection of concrete bridges. The model used a ResNet-18 and the
                            pyramid scene praising network (PSPNet). The study was aware that cracks on the surface
                            of the bridge can have a variety of shapes and backgrounds; therefore, a spatial position self-
                            attention module was introduced in PSPNet to improve its detection accuracy. The model
                            performed well in most common UAV-detected problems in scenarios of improper light,
                            background roughness, different crack types, and heterogeneous background conditions.
                            Yuan et al. [174] carried out an automatic pixel-level crack detection study using deep
                            CNN and, in parallel, also executed quantification of crack morphology at the pixel-level.
                            Various crack parameters like crack area, crack length, crack mean width, and crack max
                            width at the pixel-level were studied using the applied model. Images were carefully
                            labelled at the pixel-level, which was used to train the model. This value illustrates that
                            crack quantification results were closer to reality and that this method has enhanced
                            segmentation performance compared to other contemporary models. RestNet-50 was used
                            as a backbone to extract features from images. The model had a feature pyramid network
                            with dense blocks that permitted the fusion of shallow and deep features, also permitting
                            feature reuse. On the other hand, the channel and position attention modules helped
Appl. Sci. 2025, 15, 4855                                                                                         26 of 35



                            strengthen dependency between features. The entire setup enabled the model to analyse
                            vital geometric parameters at a pixel-level quantitatively.

                            5. Discussion
                                  AI-driven SHM has significantly increased bridge inspection efficiency, precision,
                            and automation, alleviating many manual restrictions. Despite these advances, several
                            challenges and research gaps remain to improve the robustness and practicality of AI-based
                            structural health monitoring methods.
                                  The identification, categorisation, and quantification of concrete bridge cracks and
                            other structural flaws have significantly improved because of AI-driven methods like
                            DL and CNNs. UAVs and AI-driven image processing have permitted broad and rapid
                            inspections, reducing manual work and traffic disruptions [56]. In addition, advanced
                            image processing methods together with YOLO [153,158], Faster R-CNN [133,139,141,142],
                            and U-Net [142,153,157,169] can detect cracks and damage with a high precision and
                            accuracy of 95%. AI-driven predictive maintenance allows authorities to eliminate likely
                            structural flaws before they escalate, enhancing bridge safety and longevity.
                                  AI-driven SHM techniques remain limited in practice despite these advancements.
                            Training dataset quality and diversity are major issues. AI models need large, high-quality
                            annotated datasets to generalise across climates, structural materials, and bridge types.
                            Many datasets that train these models lack diversity and fail to simulate real-world un-
                            predictability, affecting model resilience and adaptability. Image quality, including illumi-
                            nation, weather, occlusions, and structural details, greatly impacts defect detection in AI
                            models [175]. A major limitation is false positives and negatives. AI models are accurate
                            but can make mistakes, especially when distinguishing cracks from surface defects or
                            shadows [176]. Misclassification might lead to unnecessary maintenance or undetected
                            significant damages that pose a safety risk.
                                  Real-time SHM techniques also face processing challenges. Advanced Deep Learning
                            models require large computational resources for training and inference, making them
                            difficult to execute on edge devices or real-time processing systems. The lack of explain-
                            ability and interpretability in AI models, especially Deep Learning-based ones, limits their
                            use in SHM. Engineers and decision-makers need explicit and interpretable AI models to
                            understand fault discovery and evaluation.
                                  AI-driven SHM has many research gaps. First, standardised benchmark datasets
                            with different bridge structures, weather conditions, and structural defects are needed.
                            Current datasets are often regional or narrow, making constructing AI models that can
                            generalise across numerous geographies and bridge designs challenging. Multimodal
                            data fusion is a new field with little research. Failure identification may be improved
                            by combining infrared thermography, LiDAR, GPR, and acoustic emission sensors with
                            Artificial Intelligence models [177]. Together, sensor and optical data can better assess
                            bridge health. AI model practicality is a major research need. Most AI models are developed
                            on curated datasets and may perform poorly in complex field scenarios. Domain adaptation
                            and transfer learning can increase AI models’ flexibility to innovative bridge architectures
                            without costly retraining.
                                  Numerous aspects will shape AI-driven SHM. Developing self-supervised and un-
                            supervised learning methods is promising. These methods allow models to learn from
                            unannotated data, making AI-driven SHM more scalable and cost-effective. Another trend
                            is using Explainable AI (XAI) to create DL models that are more interpretable. Transparency
                            in AI decision-making helps engineers and stakeholders understand fault evaluations and
                            trust AI-driven structural health monitoring solutions. Additionally, edge AI- and IoT-
                            based SHM systems are growing [56]. AI models on low-power edge devices provide
Appl. Sci. 2025, 15, 4855                                                                                          27 of 35



                            rapid defect identification and monitoring without centralised computer infrastructure,
                            which can significantly reduce latency and increase bridge inspection system responsive-
                            ness. SHM, with digital twin technology, has a bright future. Digital twins of bridge
                            structures are updated with real-time sensor data for predictive maintenance and structural
                            evaluations with unmatched precision [178].
                                 Large-scale bridges are essential for social and economic development. If they are not
                            adequately monitored and maintained, they can be subject to precarious breakdowns and
                            catastrophes. The causes of such failures can be complex, including safety issues, material
                            degradation, corrosion, structural damage, cracks on the surface and in the sub-surface,
                            performance ignominy, functional failure, and several other damages or diseases induced
                            by load, erosion, and natural disasters. All these listed bottlenecks, damages, and faults
                            affect bridges’ regular and normal functioning and reduce the safety parameters that can
                            pose paramount security risks to the bridge itself and the surrounding environment. This
                            makes checking the bridge’s structural health mandatory in real-time. Visual inspection
                            has several restrictions, which are time- and skill-dependent. Therefore, conducting SHM
                            with the help of technology is a promising option that can help assess civil infrastructures.
                            SHM primarily depends on three basic steps. The initial step is the close monitoring of
                            structures through the information collected by the sensors, which is followed by extracting
                            the damaged features and finally analysing the damaged features to evaluate the actual
                            condition of the structures. This is why many new bridges are installed with real-time SHM
                            systems. A large amount of data related to the management and maintenance of bridges
                            accumulate, which is otherwise difficult to manage. Techniques like data processing,
                            computing algorithms, and Machine Learning tools used for data analysis have smoothed
                            the data analysis path and incorporated processes like data pre-processing, data fusion,
                            pattern recognition, and data visualisation.

                            6. Conclusions and Future Scope
                                  This study has reviewed the AI-driven strategies for SHM of concrete bridges due to
                            their necessity in today’s world. A narrative review was conducted, and several relevant
                            studies were explored. It was observed that AI-based SHM methodologies, such as CNNs
                            and Faster R-CNN integrated with UAVs and LiDAR systems, have demonstrated superior
                            accuracy in identifying critical structural defects. However, AI-driven SHM still faces
                            significant challenges, including false positive detections, data quality and environmental
                            variations, high-dimensional data complexity, and limited generalisability of models. These
                            challenges underline the necessity for further research and the development of advanced
                            AI methods. This review is crucial because it identifies explicit gaps in conventional SHM
                            and highlights how AI-driven methodologies significantly enhance inspection accuracy, re-
                            liability, and decision-making, thus improving overall structural integrity and public safety.
                            Such AI-driven solutions are necessary for the proactive and precise assessment of concrete
                            bridges, leading to improved reliability and extended service life of bridge infrastructures
                            worldwide. Data analysis has become an important part of SHM in bridge engineering and
                            is expected to remain a fundamental part of infrastructure maintenance in the future. AI
                            and ML are transforming SHM, so future research should focus on the following:
                            •    Integrating multimodal data sources like LiDAR, infrared thermography, and ground
                                 penetrating radar into AI-driven bridge inspection models. Integrating these data
                                 sources improves fault detection, damage categorisation, and bridge integrity evalua-
                                 tion. For resilient, real-time monitoring solutions, self-learning models that adapt to
                                 changing structural conditions without manual retraining are essential.
                            •    Examine how temperature, humidity, and air pollutants affect AI-driven fault detection
                                 systems to improve model generalisation across many climates.
Appl. Sci. 2025, 15, 4855                                                                                                     28 of 35



                            •    Autonomous UAV-based bridge inspection systems can be used with real-time AI
                                 analytics. UAVs could automate bridge inspections. However, flight stability, data
                                 processing latency, and problem localisation remain issues. Future advances should
                                 concentrate on edge computing with UAV-based SHM systems to enable onboard AI in-
                                 ference, reduce cloud-based post-processing, and improve real-time decision-making.
                            •    Adding XAI methods to SHM models to increase transparency and regulatory accep-
                                 tance of defect assessment. Standardised AI frameworks and benchmarking datasets
                                 are needed to scale and replicate AI-driven structural health monitoring solutions
                                 across infrastructure systems.


                            Author Contributions: Conceptualization, V.P. and C.J.D.; methodology, V.P., C.J.D. and M.A.M.;
                            validation, C.J.D., R.P.B., D.S., W.D. and J.S.; formal analysis, V.P., C.J.D. and M.A.M.; investigation,
                            V.P., C.J.D. and M.A.M.; resources, V.P., C.J.D., M.A.M., R.P.B. and D.S.; data curation, V.P., C.J.D. and
                            M.A.M.; writing—original draft preparation, V.P., C.J.D., M.A.M., J.S. and R.P.B.; writing—review and
                            editing, C.J.D., R.P.B., D.S., W.D. and J.S.; visualization V.P., C.J.D. and M.A.M.; supervision, C.J.D.
                            and J.S.; project administration, C.J.D. and J.S.; funding acquisition, C.J.D. and J.S. All authors have
                            read and agreed to the published version of the manuscript.

                            Funding: The project (DiHICs) received funding from Xjenza Malta, grant number SINO-MALTA2023-
                            16, and the Ministry for Science and Technology of the People’s Republic of China (MOST) through
                            the SINO-MALTA Fund 2023 Call (Science and Technology Cooperation). The APC was funded by
                            Xjenza Malta.

                            Conflicts of Interest: The authors declare no conflict of interest.

                            Abbreviation
                            Abbreviation      Full Form
                            AI                Artificial Intelligence
                            ANN               Artificial Neural Network
                            ASPP              Atrous Spatial Pyramid Pooling
                            AWCM              Auto-adaptive Window Cropping Method
                            BIM               Building information modelling
                            BN                Batch Normalisation
                            CBD               Concrete Bridge Defect
                            CNN               Convolutional neural network
                            COCO              Common Objects in COntext
                            DBRNet            Dense boundary refinement network
                            DL                Deep Learning
                            ELMs              Extreme learning machines
                            FCNs              Fully Convolutional Networks
                            FRCNN             Fast Region-based CNN
                            FPS               Frames Per Second
                            GA                Genetic Algorithm
                            GIS               Geographic information system
                            GLCM              Grey-Level Co-occurrence Matrix
                            GPR               Ground penetrating radar
                            ICA               Imperial Competitive Algorithm
                            IoU               Intersection over Union
                            InSAR             Interferometric Synthetic Aperture Radar
                            LiDAR             Light detection and ranging
                            MAE               Mean Absolute Error
                            mAP               Mean average precision
                            ML                Machine Learning
                            NDT               Non-Destructive Testing
Appl. Sci. 2025, 15, 4855                                                                                                           29 of 35



                                   PCA              Pricipal Component Analysis
                                   PSPNet           Pyramid scene praising Nntwork
                                   ResNet           Residual Network
                                   RF               Random Forest
                                   RPN              Region Proposal Network
                                   SHM              Structural health monitoring
                                   SHAP             SHapley Additive exPlanations
                                   SPP              Spatial Pyramid Pooling
                                   SSD              Single Shot-multibox Detector
                                   STDCNet          Short-Term Dense Concatenate Network
                                   STL              Step transfer learning
                                   SVM              Support Vector Machine
                                   TL               Transfer learning
                                   UAV              Unmanned Aerial Vehicle
                                   VGG              Visual Geometry Group
                                   ViT              Visual transformer
                                   XAI              Explainable AI
                                   YOLO             You Only Look Once


References
1.    Brownjohn, J.M.; Kripakaran, P.; Harvey, B.; Kromanis, R.; Jones, P.; Huseynov, F. Structural health monitoring of short to medium
      span bridges in the United Kingdom. Struct. Monit. Maint. 2016, 3, 259. [CrossRef]
2.    Cook, W.; Barr, P.J.; Halling, M.W. Bridge Failure Rate. J. Perform. Constr. Facil. 2015, 29, 04014080. [CrossRef]
3.    Diaz, E.E.M.; Moreno, F.N.; Mohammadi, J. Investigation of Common Causes of Bridge Collapse in Colombia. Pract. Period.
      Struct. Des. Constr. 2009, 14, 194–200. [CrossRef]
4.    Smith, D.W. Bridge Failures. In Proceedings of the Institution of Civil Engineers; ASCE Library: Reston, VA, USA, 1976; pp. 367–382.
      [CrossRef]
5.    Harik, I.E.; Shaaban, A.M.; Gesund, H.; Valli, G.Y.S.; Wang, S.T. United States Bridge Failures, 1951–1988. J. Perform. Constr. Facil.
      1990, 4, 272–277. [CrossRef]
6.    Lichtenstein, A.G. The Silver Bridge Collapse Recounted. J. Perform. Constr. Facil. 1993, 7, 249–261. [CrossRef]
7.    Peng, W.B.; Shen, J.D.; Tang, X.; Zhang, Y. Review, Analysis, and Insights on Recent Typical Bridge Accidents. Zhongguo Gonglu
      Xuebao/China J. Highw. Transp. 2019, 32, 132–144. [CrossRef]
8.    Lee, G.C.; Mohan, S.B.; Huang, C.; Fard, B.N. A Study of U.S. Bridge Failures. MCEER Earthq. Eng. Extrem. Events 2013. Available
      online: https://www.researchgate.net/profile/Chao_Huang25/publication/321385530_A_Study_of_US_Bridge_Failures_19
      80-2012/links/5a200434458515341c8382ff/A-Study-of-US-Bridge-Failures-1980-2012.pdf (accessed on 10 February 2025).
9.    Hu, W.; Wang, W.; Ai, C.; Wang, J.; Wang, W.; Meng, X.; Liu, J.; Tao, H.; Qiu, S. Machine vision-based surface crack analysis for
      transportation infrastructure. Autom. Constr. 2021, 132, 103973. [CrossRef]
10.   An, Y.; Chatzi, E.; Sim, S.H.; Laflamme, S.; Blachowski, B.; Ou, J. Recent progress and future trends on damage identification
      methods for bridge structures. Struct. Control Health Monit. 2019, 26, e2416. [CrossRef]
11.   Hoult, N.A.; Fidler, P.R.A.; Hill, P.G.; Middleton, C.R. Long-Term Wireless Structural Health Monitoring of the Ferriby Road
      Bridge. J. Bridg. Eng. 2010, 15, 153–159. [CrossRef]
12.   Kijewski-Correa, T.; Kwon, D.K.; Kareem, A.; Bentz, A.; Guo, Y.; Bobby, S.; Abdelrazaq, A. SmartSync: An Integrated Real-Time
      Structural Health Monitoring and Structural Identification System for Tall Buildings. J. Struct. Eng. 2013, 139, 1675–1687.
      [CrossRef]
13.   Dayan, V.; Chileshe, N.; Hassanli, R. A Scoping Review of Information-Modeling Development in Bridge Management Systems.
      J. Constr. Eng. Manag. 2022, 148, 03122006. [CrossRef]
14.   Deng, Z.; Huang, M.; Wan, N.; Zhang, J. The Current Development of Structural Health Monitoring for Bridges: A Review.
      Buildings 2023, 13, 1360. [CrossRef]
15.   Ryall, M.J.; Parke, G.a.R.; Harding, J.E. The Manual of Bridge Engineering; Emerald Publishing Limited: Leeds, England, 2000.
16.   Zhao, R.; Yuan, Y.; Wei, X.; Shen, R.; Zheng, K.; Qian, Y.; Pu, Q.; Zhang, Q.; Liao, H.; Li, X.; et al. Review of annual progress of
      bridge engineering in 2019. Adv. Bridg. Eng. 2020, 1, 1–57. [CrossRef]
17.   Koch, C.; Georgieva, K.; Kasireddy, V.; Akinci, B.; Fieguth, P. A review on computer vision based defect detection and condition
      assessment of concrete and asphalt civil infrastructure. Adv. Eng. Inform. 2015, 29, 196–210. [CrossRef]
Appl. Sci. 2025, 15, 4855                                                                                                           30 of 35



18.   Mishra, M.; Lourenço, P.B.; Ramana, G.V. Structural health monitoring of civil engineering structures by using the internet of
      things: A review. J. Build. Eng. 2022, 48, 103954. [CrossRef]
19.   Chen, H.; Ni, Y. Structural Health Monitoring of Large Civil Engineering Structures; Wiley: Hoboken, NJ, USA, 2018.
20.   Rao, A.S.; Radanovic, M.; Liu, Y.; Hu, S.; Fang, Y.; Khoshelham, K.; Palaniswami, M.; Ngo, T. Real-time monitoring of construction
      sites: Sensors, methods, and applications. Autom. Constr. 2022, 136, 104099. [CrossRef]
21.   Wang, J.; Kang, H.; Li, K. Research on health monitoring of concrete structure based on G-S-G. Sci. Rep. 2025, 15, 1393. [CrossRef]
22.   Hassani, S.; Mousavi, M.; Gandomi, A.H. Structural health monitoring in composite structures: A comprehensive review. Sensors
      2022, 22, 153. [CrossRef]
23.   A.-440. 1.-15 Committee. Guide for the Design and Construction of Structural Concrete Reinforced with Fiber-Reinforced
      Polymer (FRP) Bars. 2015. Available online: https://basalt-fibers.com/wp-content/uploads/2021/05/Standart_ACI-4401R15.
      pdf (accessed on 10 February 2025).
24.   Zinno, R.; Haghshenas, S.S.; Guido, G.; Rashvand, K.; Vitale, A.; Sarhadi, A. The State of the Art of Artificial Intelligence
      Approaches and New Technologies in Structural Health Monitoring of Bridges. Appl. Sci. 2023, 13, 11609. [CrossRef]
25.   Mardanshahi, A.; Sreekumar, A.; Yang, X.; Barman, S.K.; Chronopoulos, D. Sensing Techniques for Structural Health Monitoring:
      A State-of-the-Art Review on Performance Criteria and New-Generation Technologies. Sensors 2025, 25, 1424. [CrossRef]
26.   Sofi, A.; Jane Regita, J.; Rane, B.; Lau, H.H. Structural health monitoring using wireless smart sensor network—An overview.
      Mech. Syst. Signal Process. 2022, 163, 108113. [CrossRef]
27.   Zhang, B.; Ren, Y.; He, S.; Gao, Z.; Li, B.; Song, J. A review of methods and applications in structural health monitoring (SHM) for
      bridges. Meas. J. Int. Meas. Confed. 2025, 245, 116575. [CrossRef]
28.   Williams, C. Origins of Form: The Shape of Natural and Man-Made Things—Why They Came to Be the Way They Are and How
      They Change. 2013. Available online: https://books.google.com/books?hl=en&lr=&id=fOlJKg58o2oC&pgis=1 (accessed on 22
      September 2024).
29.   Ezzat, A.A.; Tang, J.; Ding, Y. A model-based calibration approach for structural fault diagnosis using piezoelectric impedance
      measurements and a finite element model. Struct. Health Monit. 2020, 19, 1839–1855. [CrossRef]
30.   Caicedo, J.M.; Dyke, S.J. Experimental validation of structural health monitoring for flexible bridge structures. Struct. Control.
      Health Monit. 2005, 12, 425–443. [CrossRef]
31.   Xu, L.; Wang, K.; Yang, X.; Su, Y.; Yang, J.; Liao, Y.; Zhou, P.; Su, Z. Model-driven fatigue crack characterization and growth
      prediction: A two-step, 3-D fatigue damage modeling framework for structural health monitoring. Int. J. Mech. Sci. 2021, 195,
      106226. [CrossRef]
32.   Moallemi, A.; Burrello, A.; Brunelli, D.; Benini, L. Model-based vs. Data-driven Approaches for Anomaly Detection in Structural
      Health Monitoring: A Case Study. In Proceedings of the Conference Record—IEEE Instrumentation and Measurement Technology
      Conference, Glasgow, UK, 17–20 May 2021. [CrossRef]
33.   Torti, M.; Venanzi, I.; Laflamme, S.; Ubertini, F. Life-cycle management cost analysis of transportation bridges equipped with
      seismic structural health monitoring systems. Struct. Health Monit. 2022, 21, 100–117. [CrossRef]
34.   Barthorpe, R.J.; Hughes, A.J.; Gardner, P. A Forward Model Driven Structural Health Monitoring Paradigm: Damage Detection.
      Conf. Proc. Soc. Exp. Mech. Ser. 2022, 3, 119–126. [CrossRef]
35.   Jahan, S.; Hoseinzadeh, Y.; Mojtahedi, A. Steel bridges structural health monitoring based on operational modal analysis
      accommodating evaluation of uncertainty. J. Struct. Constr. Eng. 2017, 4, 5–17.
36.   Wang, T.; Noori, M.; Altabey, W.A.; Wu, Z.; Ghiasi, R.; Kuok, S.C.; Silik, A.; Farhan, N.S.D.; Sarhosis, V.; Farsangi, E.N. From
      model-driven to data-driven: A review of hysteresis modeling in structural and mechanical systems. Mech. Syst. Signal Process.
      2023, 204, 110785. [CrossRef]
37.   Bull, L.A.; Gardner, P.; Rogers, T.J.; Cross, E.J.; Dervilis, N.; Worden, K. Probabilistic Inference for Structural Health Monitoring:
      New Modes of Learning from Data. ASCE-ASME J. Risk Uncertain. Eng. Syst. Part A Civ. Eng. 2021, 7, 03120003. [CrossRef]
38.   Makhoul, N. Review of data quality indicators and metrics, and suggestions for indicators and metrics for structural health
      monitoring. Adv. Bridg. Eng. 2022, 3, 17. [CrossRef]
39.   Svendsen, B.T.; Frøseth, G.T.; Øiseth, O.; Rønnquist, A. A data-based structural health monitoring approach for damage detection
      in steel bridges using experimental data. J. Civ. Struct. Health Monit. 2022, 12, 101–115. [CrossRef]
40.   Plevris, V. Assessing uncertainty in image-based monitoring: Addressing false positives, false negatives, and base rate bias in
      structural health evaluation. Stoch. Environ. Res. Risk Assess. 2025, 39, 959–972. [CrossRef]
41.   Noel, A.B.; Abdaoui, A.; Elfouly, T.; Ahmed, M.H.; Badawy, A.; Shehata, M.S. Structural Health Monitoring Using Wireless Sensor
      Networks: A Comprehensive Survey. IEEE Commun. Surv. Tutorials 2017, 19, 1403–1423. [CrossRef]
42.   Kalina, K.A.; Linden, L.; Brummund, J.; Kästner, M. FE ANN: An efficient data-driven multiscale approach based on physics-
      constrained neural networks and automated data mining. Comput. Mech. 2023, 71, 827–851. [CrossRef]
43.   Messaoudi, K.; Oubbati, O.S.; Rachedi, A.; Lakas, A.; Bendouma, T.; Chaib, N. A survey of UAV-based data collection: Challenges,
      solutions and future perspectives. J. Netw. Comput. Appl. 2023, 216, 103670. [CrossRef]
Appl. Sci. 2025, 15, 4855                                                                                                                 31 of 35



44.   Corrales, D.C.; Corrales, J.C.; Ledezma, A. How to address the data quality issues in regression models: A guided process for
      data cleaning. Symmetry 2018, 10, 99. [CrossRef]
45.   Subbiah, S.S.; Chinnappan, J. Opportunities and challenges of feature selection methods for high dimensional data: A review. Ing.
      des Syst. D’information 2021, 26, 67–77. [CrossRef]
46.   Ohlson, J.A. Researchers’ data analysis choices: An excess of false positives? Rev. Account. Stud. 2022, 27, 649–667. [CrossRef]
47.   Mengesha, G. Integrating AI in Structural Health Monitoring (SHM): A Systematic Review on Advances, Challenges, and Future
      Directions. Available online: https://ssrn.com/abstract=5004977 (accessed on 30 October 2024).
48.   Hosen, M.M.; Sabbir, M.M.U.; Hossain, M.I.; Sunny, M.A.U. Leveraging AI And Sensor Technologies For Real-Time Structural
      Health Monitoring Of In-Service Bridges. Front. Appl. Eng. Technol. 2025, 2, 135–163.
49.   Sonbul, O.S.; Rashid, M. Algorithms and Techniques for the Structural Health Monitoring of Bridges: Systematic Literature
      Review. Sensors 2023, 23, 4230. [CrossRef]
50.   Lantsoght, E.O.L. Advanced Structural Concrete Materials in Bridges. Materials 2022, 15, 8346. [CrossRef]
51.   Wai-Fah, C.; Lian, D. Bridge Engineering Handbook, Construction and Maintenance; CRC Press: Boca Raton, FL, USA, 2014.
52.   Žnidarič, A.; Pakrashi, V.; O’Brien, E.; O’Connor, A. A review of road structure data in six European countries. Proc. Inst. Civ. Eng.
      Urban Des. Plan. 2011, 164, 225–232. [CrossRef]
53.   Federal Highway Administration Archived: Deficient Bridges by Superstructure Material 2016. Available online: https://www.
      fhwa.dot.gov/bridge/nbi/no10/mat16.cfm (accessed on 15 April 2025).
54.   Rizzo, P.; Enshaeian, A. Challenges in bridge health monitoring: A review. Sensors 2021, 21, 4336. [CrossRef]
55.   Di Mucci, V.M.; Cardellicchio, A.; Ruggieri, S.; Nettis, A.; Renò, V.; Uva, G. Artificial intelligence in structural health management
      of existing bridges. Autom. Constr. 2024, 167, 105719. [CrossRef]
56.   Plevris, V.; Papazafeiropoulos, G. AI in Structural Health Monitoring for Infrastructure Maintenance and Safety. Infrastructures
      2024, 9, 225. [CrossRef]
57.   Deng, L.; Wang, W.; Yu, Y. State-of-The-Art Review on the Causes and Mechanisms of Bridge Collapse. J. Perform. Constr. Facil.
      2016, 30, 04015005. [CrossRef]
58.   Lin, W.; Yoda, T. Materials for Bridge Constructions Author links open overlay panel. In Bridge Engineering Classifications, Design
      Loading, and Analysis Methods; Elsevier: Amsterdam, The Netherlands, 2017; pp. 59–69.
59.   Peng, W.; Zhao, H.; Dai, F.; Taciroglu, E. Analytical Method for Overturning Limit Analysis of Single-Column Pier Bridges.
      J. Perform. Constr. Facil. 2017, 31, 04017007. [CrossRef]
60.   Artus, M.; Koch, C. State of the art in damage information modeling for RC bridges—A literature review. Adv. Eng. Informatics
      2020, 46, 101171. [CrossRef]
61.   Pearson, C.; Delatte, N. Collapse of the Quebec Bridge, 1907. J. Perform. Constr. Facil. 2006, 20, 84–91. [CrossRef]
62.   Morgese, M.; Ansari, F.; Domaneschi, M.; Cimellaro, G.P. Post-collapse analysis of Morandi’s Polcevera viaduct in Genoa Italy. J.
      Civ. Struct. Health Monit. 2020, 10, 69–85. [CrossRef]
63.   Nuti, C.; Briseghella, B.; Chen, A.; Lavorato, D.; Iori, T.; Vanzi, I. Relevant outcomes from the history of Polcevera Viaduct in
      Genova, from design to nowadays failure. J. Civ. Struct. Health Monit. 2020, 10, 87–107. [CrossRef]
64.   Major Bridge Partially Collapses into River in German City of Dresden. 2024. Available online: https://www.euronews.com/my-
      europe/2024/09/12/major-bridge-partially-collapses-into-river-in-dresden (accessed on 10 February 2025).
65.   Xu, F.Y.; Zhang, M.J.; Wang, L.; Zhang, J.R. Recent Highway Bridge Collapses in China: Review and Discussion. J. Perform. Constr.
      Facil. 2016, 30, 04016030. [CrossRef]
66.   Wardhana, K.; Hadipriono, F.C. Analysis of Recent Bridge Failures in the United States. J. Perform. Constr. Facil. 2003, 17, 144–150.
      [CrossRef]
67.   Biezma, M.V.; Schanack, F. Collapse of Steel Bridges. J. Perform. Constr. Facil. 2007, 21, 398–405. [CrossRef]
68.   Scheer, J. Failed Bridges: Case Studies, Causes and Consequences; Wiley: Hoboken, NJ, USA, 2010. [CrossRef]
69.   Li, Y.D.; Wang, C.J. Research Advances in Long-Life of Worldwide Bridges and Corresponding Reflections. Bridg. Constr. 2019, 49,
      17–23.
70.   Zhang, G.; Liu, Y.; Liu, J.; Lan, S.; Yang, J. ScienceDirect Causes and statistical characteristics of bridge failures: A review. J. Traffic
      Transp. Eng. 2022, 9, 388–406. [CrossRef]
71.   Liu, Y.J.; Gao, Y.M.; Zhou, X.H.; Zhang, Z.J.; Zhang, Z.F. Technical and Economic Analysis in Steel-concrete Composite Girder
      Bridges with Small and Medium Span. Zhongguo Gonglu Xuebao/China J. Highw. Transp. 2017, 30, 1–13.
72.   Ge, Y.; Xiang, H. Concept and requirements of sustainable development in bridge engineering. Front. Archit. Civ. Eng. China 2011,
      5, 432–450. [CrossRef]
73.   Martí-Vargas, J.R.; Castro-Bugallo, C.; Navarro-Gregori, J.; Mateu-Sánchez, J.A. Spanish guides and code specifications on
      concrete bridges inspection and maintenance: An overview. Ce/Papers 2023, 6, 833–839. [CrossRef]
74.   Elseicy, A.; Alonso-Díaz, A.; Solla, M.; Rasol, M.; Santos-Assunçao, S. Combined Use of GPR and Other NDTs for Road Pavement
      Assessment: An Overview. Remote Sens. 2022, 14, 4336. [CrossRef]
Appl. Sci. 2025, 15, 4855                                                                                                        32 of 35



75.  Mugnai, F.; Bonora, V.; Tucci, G. Integration, harmonization, and processing of geomatic data for bridge health assessment: The
     Lastra a Signa case study. Appl. Geomat. 2023, 15, 533–550. [CrossRef]
76. Tosti, F.; Gagliardi, V.; D’Amico, F.; Alani, A.M. Transport infrastructure monitoring by data fusion of GPR and SAR imagery
     information. Transp. Res. Procedia 2020, 45, 771–778. [CrossRef]
77. Selvakumaran, S.; Rossi, C.; Marinoni, A.; Webb, G.; Bennetts, J.; Barton, E.; Plank, S.; Middleton, C. Combined InSAR and
     Terrestrial Structural Monitoring of Bridges. IEEE Trans. Geosci. Remote Sens. 2020, 58, 7141–7153. [CrossRef]
78. Cafiso, S.; Di Graziano, A.; Goulias, D.G.; Pappalardo, G. Data Fusion of Non-destructive Testing Methods for Bridge Deck
     Condition Assessment. Open Transp. J. 2022, 16, e187444782211210. [CrossRef]
79. He, Z.; Li, W.; Salehi, H.; Zhang, H.; Zhou, H.; Jiao, P. Integrated structural health monitoring in bridge engineering. Autom.
     Constr. 2022, 136, 104168. [CrossRef]
80. Comisu, C.C.; Taranu, N.; Boaca, G.; Scutaru, M.C. Structural health monitoring system of bridges. Procedia Eng. 2017, 199,
     2054–2059. [CrossRef]
81. Munawar, H.S.; Ullah, F.; Shahzad, D.; Heravi, A.; Qayyum, S.; Akram, J. Civil Infrastructure Damage and Corrosion Detection:
     An Application of Machine Learning. Buildings 2022, 12, 156. [CrossRef]
82. Islam, N.U.; Lee, S. Cross domain image transformation using effective latent space association. In Intelligent Autonomous Systems
     15; Springer: Cham, Swizerland, 2019; Volume 867, pp. 706–716.
83. Munawar, H.S.; Ullah, F.; Heravi, A.; Thaheem, M.J.; Maqsoom, A. Inspecting buildings using drones and computer vision: A
     machine learning approach to detect cracks and damages. Drones 2022, 6, 5. [CrossRef]
84. Maqsoom, A.; Aslam, B.; Yousafzai, A.; Ullah, F.; Ullah, S.; Imran, M. Extracting built-up areas from spectro-textural information
     using machine learning. Soft Comput. 2022, 26, 7789–7808. [CrossRef]
85. Qiao, W.; Ma, B.; Liu, Q.; Wu, X.; Li, G. Computer vision-based bridge damage detection using deep convolutional networks with
     expectation maximum attention module. Sensors 2021, 21, 824. [CrossRef] [PubMed]
86. Ullah, F. Smart Tech 4.0 in the Built Environment: Applications of Disruptive Digital Technologies in Smart Cities, Construction,
     and Real Estate. Buildings 2022, 12, 1516. [CrossRef]
87. Sirshar, M.; Paracha, M.F.K.; Akram, M.U.; Alghamdi, N.S.; Zaidi, S.Z.Y.; Fatima, T. Attention based automated radiology report
     generation using CNN and LSTM. PLoS ONE 2022, 17, e0262209. [CrossRef] [PubMed]
88. Islam, N.U.; Lee, S. Interpretation of Deep CNN Based on Learning Feature Reconstruction with Feedback Weights. IEEE Access
     2019, 7, 25195–25208. [CrossRef]
89. Chen, L.; Chen, W.; Wang, L.; Zhai, C.; Hu, X.; Sun, L.; Tian, Y.; Huang, X.; Jiang, L. Convolutional neural networks (CNNs)-based
     multi-category damage detection and recognition of high-speed rail (HSR) reinforced concrete (RC) bridges using test images.
     Eng. Struct. 2023, 276, 115306. [CrossRef]
90. Li, R.; Yu, J.; Li, F.; Yang, R.; Wang, Y.; Peng, Z. Automatic bridge crack detection using Unmanned aerial vehicle and Faster
     R-CNN. Constr. Build. Mater. 2023, 362, 129659. [CrossRef]
91. Islam, N.U.; Lee, S.; Park, J. Accurate and consistent image-to-image conditional adversarial network. Electronic 2020, 9, 395.
     [CrossRef]
92. Liu, W.; Anguelov, D.; Erhan, D.; Szegedy, C.; Reed, S.; Fu, C.-Y.; Berg, A.C. SSD: Single shot multibox detector. In Proceedings of
     the Computer Vision—ECCV 2016, Amsterdam, The Netherlands, 11–14 October 2016.
93. Liu, C.; Tao, Y.; Liang, J.; Li, K.; Chen, Y. Object detection based on YOLO network. In Proceedings of the 2018 IEEE 4th Information
     Technology and Mechatronics Engineering Conference (ITOEC), Chongqing, China, 14–16 December 2018; pp. 799–803.
94. Ren, S.; He, K.; Girshick, R.; Sun, J. Faster R-CNN: Towards real-time object detection with region proposal networks. Adv. Neural
     Inf. Process. Syst. 2015, 2015, 91–99. [CrossRef]
95. He, K.; Zhang, X.; Ren, S.; Sun, J. Spatial Pyramid Pooling in Deep Convolutional Networks for Visual Recognition. IEEE Trans.
     Pattern Anal. Mach. Intell. 2015, 37, 1904–1916. [CrossRef]
96. Fatima, J.; Mohsan, M.; Jameel, A.; Akram, M.U.; Muzaffar Syed, A. Vertebrae localization and spine segmentation on radiographic
     images for feature-based curvature classification for scoliosis. Concurr. Comput. Pract. Exp. 2022, 34, e7300. [CrossRef]
97. Bochkovskiy, A.; Wang, C.-Y.; Liao, H.-Y.M. YOLOv4: Optimal Speed and Accuracy of Object Detection. arXiv 2020,
     arXiv:2004.10934.
98. Alhassan, M.A.M.; Yılmaz, E. Evaluating YOLOv4 and YOLOv5 for Enhanced Object Detection in UAV-Based Surveillance.
     Processes 2025, 13, 254. [CrossRef]
99. Rathod, H.; Gupta, R. Sub-surface simulated damage detection using Non-Destructive Testing Techniques in reinforced-concrete
     slabs. Constr. Build. Mater. 2019, 215, 754–764. [CrossRef]
100. Yang, Y.; Zhang, Y.; Tan, X. Review on vibration-based structural health monitoring techniques and technical codes. Symmetry
     2021, 13, 1998. [CrossRef]
101. Baybordi, S.; Esfandiari, A. Model updating and damage detection of jacket type platform using explicit and exact time domain
     sensitivity equation. Ocean Eng. 2023, 269, 113551. [CrossRef]
Appl. Sci. 2025, 15, 4855                                                                                                         33 of 35



102. Yao, J.; Zeng, B.; Zhou, Z.; Zhang, Q. Damage identification analysis of Cable-stayed arch-truss based on multi-node time-domain
     data fusion. Lat. Am. J. Solids Struct. 2023, 20, e473. [CrossRef]
103. Li, Z.; Lan, Y.; Lin, W. Investigation of Frequency-Domain Dimension Reduction for A2M-Based Bridge Damage Detection Using
     Accelerations of Moving Vehicles. Materials 2023, 16, 1872. [CrossRef]
104. Chen, M.J.; Sivakumar, K.; Banyay, G.A.; Golchert, B.M.; Walsh, T.F.; Zavlanos, M.M.; Aquino, W. Bayesian Optimal Sensor
     Placement for Damage Detection in Frequency-Domain Dynamics. J. Eng. Mech. 2022, 148, 04022078. [CrossRef]
105. Liu, N.; Schumacher, T.; Li, Y.; Xu, L.; Wang, B. Damage Detection in Reinforced Concrete Member Using Local Time-Frequency
     Transform Applied to Vibration Measurements. Buildings 2023, 13, 148. [CrossRef]
106. Yang, Y.B.; Li, Z.; Wang, Z.L.; Liu, Z.; Mo, X.Q.; Qiu, F.Q. Closely spaced modes of bridges estimated by a hybrid time–frequency
     method using a multi-sensor scanning vehicle: Theory and practice. Mech. Syst. Signal Process. 2023, 192, 110236. [CrossRef]
107. Alavinezhad, M.; Hassanabad, M.G.; Ketabdari, M.J.; Nekooei, M. Numerical and experimental structural damage detection in an
     offshore flare bridge using a proposed modal strain energy method. Ocean Eng. 2022, 252, 111055. [CrossRef]
108. Ganguli, R. Modal Curvature Based Damage Detection. In Structural Health Monitoring; Springer: Berlin/Heidelberg, Germany,
     2020; pp. 37–78. [CrossRef]
109. Zhang, Q.; Hou, J.; An, X.; Jankowski, Ł.; Duan, Z.; Hu, X. Vehicle parameter identification based on vehicle frequency response
     function. J. Sound Vib. 2023, 542, 117375. [CrossRef]
110. Kurent, B.; Brank, B.; Ao, W.K. Model updating of seven-storey cross-laminated timber building designed on frequency-response-
     functions-based modal testing. Struct. Infrastruct. Eng. 2023, 19, 178–196. [CrossRef]
111. Fang, Y.; Liu, X.; Xing, J.; Li, Z.; Zhang, Y. Substructure damage identification based on sensitivity of Power Spectral Density.
     J. Sound Vib. 2023, 545, 117451. [CrossRef]
112. Hadizadeh-Bazaz, M.; Navarro, I.J.; Yepes, V. Performance Comparison of Structural Damage Detection Based on Frequency
     Response Function and Power Spectral Density. Dyna 2022, 97, 493–500. [CrossRef] [PubMed]
113. Le, T.C.; Ho, D.D. Structural Damage Identification of Plates Using Two-Stage Approach Combining Modal Strain Energy Method
     and Genetic Algorithm. In Lecture Notes in Mechanical Engineering; Springer: Berlin/Heidelberg, Germany, 2022; pp. 1004–1017.
     [CrossRef]
114. Nilsson, A.; Liu, B. frequency domain. In SpringerReference; Springer: Berlin/Heidelberg, Germany, 2011; Volume 1, pp. 31–36.
     [CrossRef]
115. Bayat, M.; Ahmadi, H.R.; Mahdavi, N. Application of power spectral density function for damage diagnosis of bridge piers.
     Struct. Eng. Mech. 2019, 71, 57–63. [CrossRef]
116. Hadizadeh-Bazaz, M.; Navarro, I.J.; Yepes, V. Life Cycle Assessment of a Coastal Concrete Bridge Aided by Non-Destructive
     Damage Detection Methods. J. Mar. Sci. Eng. 2023, 11, 1656. [CrossRef]
117. Zhang, D.; Zeng, Y.; Fang, M.; Jin, W. Service life prediction of precast concrete structures exposed to chloride environment. Adv.
     Civ. Eng. 2019, 2019, 3216328. [CrossRef]
118. Xiao, F.; LeroyHulsey, J.; Chen, G. Structural health monitoring of the klehini river bridge. J. Vib. Eng. Technol. 2016, 4, 309–318.
119. Aliyari, M.; Droguett, E.L.; Ayele, Y.Z. Uav-based bridge inspection via transfer learning. Sustainability 2021, 13, 1359. [CrossRef]
120. Dorafshan, S.; Thomas, R.J.; Maguire, M. SDNET2018: An annotated image dataset for non-contact concrete crack detection using
     deep convolutional neural networks. Data Br. 2018, 21, 1664–1668. [CrossRef] [PubMed]
121. Chen, R. Migration Learning-Based Bridge Structure Damage Detection Algorithm. Sci. Program. 2021, 2021, 1102521. [CrossRef]
122. Yang, J.; Li, H.; Huang, D.; Jiang, S. Concrete Bridge Damage Detection Based on Transfer Learning with Small Training Samples.
     In Proceedings of the ICSAI 2021—7th International Conference on Systems and Informatics, Chongqing, China, 13–15 November
     2021. [CrossRef]
123. Ma, Z.; Zhao, E.; Granello, G.; Loporcaro, G. Drone aided machinelearning tool for post-earthquake bridge damage reconnaissance.
     In Proceedings of the 17th World Conference on Earthquake Engineering, Earthquake Engineering Association, Sendai, Japan,
     27 September–2 October 2020; pp. 1–12.
124. Gao, Y.; Mosalam, K.M. Deep Transfer Learning for Image-Based Structural Damage Recognition. Comput. Civ. Infrastruct. Eng.
     2018, 33, 748–768. [CrossRef]
125. Rubio, J.J.; Kashiwa, T.; Laiteerapong, T.; Deng, W.; Nagai, K.; Escalera, S.; Nakayama, K.; Matsuo, Y.; Prendinger, H. Multi-class
     structural damage segmentation using fully convolutional networks. Comput. Ind. 2019, 112, 103121. [CrossRef]
126. Kim, I.H.; Jeon, H.; Baek, S.C.; Hong, W.H.; Jung, H.J. Application of crack identification techniques for an aging concrete bridge
     inspection using an unmanned aerial vehicle. Sensors 2018, 18, 1881. [CrossRef]
127. Dung, C.V.; Sekiya, H.; Hirano, S.; Okatani, T.; Miki, C. A vision-based method for crack detection in gusset plate welded joints of
     steel bridges using deep convolutional neural networks. Autom. Constr. 2019, 102, 217–229. [CrossRef]
128. Gomez-Cabrera, A.; Escamilla-Ambrosio, P.J. Review of Machine-Learning Techniques Applied to Structural Health Monitoring
     Systems for Building and Bridge Structures. Appl. Sci. 2022, 12, 754. [CrossRef]
Appl. Sci. 2025, 15, 4855                                                                                                       34 of 35



129. Gordan, M.; Chao, O.Z.; Sabbagh-Yazdi, S.R.; Wee, L.K.; Ghaedi, K.; Ismail, Z. From Cognitive Bias Toward Advanced Computa-
     tional Intelligence for Smart Infrastructure Monitoring. Front. Psychol. 2022, 13, 846610. [CrossRef]
130. Yu, L.; He, S.; Liu, X.; Ma, M.; Xiang, S. Engineering-oriented bridge multiple-damage detection with damage integrity using
     modified faster region-based convolutional neural network. Multimed. Tools Appl. 2022, 81, 18279–18304. [CrossRef]
131. Ahmadvand, M.; Dorafshan, S.; Azari, H.; Shams, S. 1D-CNNs for autonomous defect detection in bridge decks using ground
     penetrating radar. In Proceedings of the SPIE Smart Structures + Nondestructive Evaluation, Online, 22–27 March 2021; p. 18.
     [CrossRef]
132. Fan, W.; Chen, Y.; Li, J.; Sun, Y.; Feng, J.; Hassanin, H.; Sareh, P. Machine learning applied to the design and inspection of
     reinforced concrete bridges: Resilient methods and emerging applications. Structures 2021, 33, 3954–3963. [CrossRef]
133. Jin Lim, H.; Hwang, S.; Kim, H.; Sohn, H. Steel bridge corrosion inspection with combined vision and thermographic images.
     Struct. Health Monit. 2021, 20, 3424–3435. [CrossRef]
134. Gao, J.; Yuan, D.; Tong, Z.; Yang, J.; Yu, D. Autonomous pavement distress detection using ground penetrating radar and
     region-based deep learning. Meas. J. Int. Meas. Confed. 2020, 164, 108077. [CrossRef]
135. Al Qurishee, M.; Wu, W.; Atolagbe, B.; Owino, J.; Fomunung, I.; Said, S.E.; Tareq, S.M. Bridge Girder Crack Assessment Using
     Faster RCNN Inception V2 and Infrared Thermography. J. Transp. Technol. 2020, 10, 110–127. [CrossRef]
136. Cha, Y.-J.; Choi, W.; Büyüköztürk, O. Deep learning-based crack damage detection using convolutional neural networks. Comput.
     Civ. Infrastruct. Eng. 2017, 32, 361–378. [CrossRef]
137. Abubakr, M.; Rady, M.; Badran, K.; Mahfouz, S.Y. Application of deep learning in damage classification of reinforced concrete
     bridges. Ain Shams Eng. J. 2024, 15, 102297. [CrossRef]
138. Mundt, M.; Majumder, S.; Murali, S.; Panetsos, P.; Ramesh, V. Meta-learning convolutional neural architectures for multi-target
     concrete defect classification with the concrete defect bridge image dataset. In Proceedings of the 2019 IEEE/CVF Conference on
     Computer Vision and Pattern Recognition (CVPR), Long Beach, CA, USA, 15–20 June 2019; pp. 11188–11197. [CrossRef]
139. Gan, L.; Liu, H.; Yan, Y.; Chen, A. Bridge bottom crack detection and modeling based on faster R-CNN and BIM. IET Image Process.
     2024, 18, 664–677. [CrossRef]
140. Kang, H.; Zhou, F.; Gao, S.; Xu, Q. Crack Detection of Concrete Based on Improved CenterNet Model. Appl. Sci. 2024, 14, 2527.
     [CrossRef]
141. Kim, B.; Natarajan, Y.; Preethaa, K.R.S.; Song, S.; An, J.; Mohan, S. Real-time assessment of surface cracks in concrete structures
     using integrated deep neural networks with autonomous unmanned aerial vehicle. Eng. Appl. Artif. Intell. 2024, 129, 107537.
     [CrossRef]
142. Nyathi, M.A.; Bai, J.; Wilson, I.D. Deep Learning for Concrete Crack Detection and Measurement. Metrology 2024, 4, 66–81.
     [CrossRef]
143. Nyathi, M.A.; Bai, J.; Wilson, I.D. NYA-Crack-Data: A High Variability Concrete Crack Dataset for Enhanced Model Generalisation.
     2024, Volume 1. Available online: https://data.mendeley.com/datasets/z93rb2m4fk/1 (accessed on 10 February 2025).
144. Şermet, F.; Pacal, I. Deep learning approaches for autonomous crack detection in concrete wall, brick deck and pavement. DÜMF
     Mühendislik Derg. 2024, 15, 503–513. [CrossRef]
145. Shahin, M.; Chen, F.F.; Maghanaki, M.; Hosseinzadeh, A.; Zand, N.; Khodadadi Koodiani, H. Improving the Concrete Crack
     Detection Process via a Hybrid Visual Transformer Algorithm. Sensors 2024, 24, 3247. [CrossRef]
146. Song, F.; Sun, Y.; Yuan, G. Autonomous Identification of Bridge Concrete Cracks Using Unmanned Aircraft Images and Improved
     Lightweight Deep Convolutional Networks. Struct. Control Health Monit. 2024, 2024, 7857012. [CrossRef]
147. Zhang, E.; Jiang, T.; Duan, J. A Multi-Stage Feature Aggregation and Structure Awareness Network for Concrete Bridge Crack
     Detection. Sensors 2024, 24, 1542. [CrossRef] [PubMed]
148. Jiang, W.; Liu, M.; Peng, Y.; Wu, L.; Wang, Y. HDCB-Net: A Neural Network with the Hybrid Dilated Convolution for Pixel-Level
     Crack Detection on Concrete Bridges. IEEE Trans. Ind. Informatics 2021, 17, 5485–5494. [CrossRef]
149. Zou, Q.; Zhang, Z.; Li, Q.; Qi, X.; Wang, Q.; Wang, S. DeepCrack: Learning hierarchical convolutional features for crack detection.
     IEEE Trans. Image Process. 2019, 28, 1498–1512. [CrossRef] [PubMed]
150. Shi, Y.; Cui, L.; Qi, Z.; Meng, F.; Chen, Z. Automatic road crack detection using random structured forests. IEEE Trans. Intell.
     Transp. Syst. 2016, 17, 3434–3445. [CrossRef]
151. Shashidhar, R.; Manjunath, D.; Shanmukha, S.M. CrackSpot: Deep learning for automated detection of structural cracks in
     concrete infrastructure. Asian J. Civ. Eng. 2024, 25, 1079–1090. [CrossRef]
152. Li, X.; Liu, H.; Zhou, F.; Chen, Z.; Giannakis, I.; Slob, E. Deep learning–based nondestructive evaluation of reinforcement bars
     using ground-penetrating radar and electromagnetic induction data. Comput. Civ. Infrastruct. Eng. 2022, 37, 1834–1853. [CrossRef]
153. Ma, K.; Hao, M.; Meng, X.; Liu, J.; Meng, J.; Xuan, Y. Coarse–Fine Combined Bridge Crack Detection Based on Deep Learning.
     Appl. Sci. 2024, 14, 5004. [CrossRef]
154. Sohaib, M.; Hasan, M.J.; Chen, J.; Zheng, Z. Generalizing infrastructure inspection: Step transfer learning aided extreme learning
     machine for automated crack detection in concrete structures. Meas. Sci. Technol. 2024, 35, 055402. [CrossRef]
Appl. Sci. 2025, 15, 4855                                                                                                           35 of 35



155. Özgenel, F.; Gönenç Sorguç, A. Performance comparison of pretrained convolutional neural networks on crack detection in
     buildings. In Proceedings of the 35th ISARC, Berlin, Germany, 20–25 July 2018. [CrossRef]
156. Liu, K.; Chen, B.M. Industrial UAV-Based Unsupervised Domain Adaptive Crack Recognitions: From Database Towards Real-Site
     Infrastructural Inspections. IEEE Trans. Ind. Electron. 2023, 70, 9410–9420. [CrossRef]
157. Sohaib, M.; Jamil, S.; Kim, J.M. An Ensemble Approach for Robust Automated Crack Detection and Segmentation in Concrete
     Structures. Sensors 2024, 24, 257. [CrossRef]
158. Sun, H.; Lu, D.; Li, X.; Tan, J.; Zhao, J.; Hou, D. Research on multi-apparent defects detection of concrete bridges based on YOLOR.
     Structures 2024, 65, 106735. [CrossRef]
159. Tang, H.-E.; Yi, T.-H.; Zhang, S.-H.; Li, C. Multidamage Identification in High-Resolution Concrete Bridge Component Imagery
     Based on Deep Learning. J. Perform. Constr. Facil. 2024, 38, 04024026. [CrossRef]
160. Xiong, C.; Zayed, T.; Abdelkader, E.M. A novel YOLOv8-GAM-Wise-IoU model for automated detection of bridge surface cracks.
     Constr. Build. Mater. 2024, 414, 135025. [CrossRef]
161. Zhang, X.; Luo, Z.; Ji, J.; Sun, Y.; Tang, H.; Li, Y. Intelligent Surface Cracks Detection in Bridges Using Deep Neural Network. Int.
     J. Struct. Stab. Dyn. 2024, 24, 24500469. [CrossRef]
162. Shen, Y. ZJU SYG Crack Data Set. 2020, Volume 3. Available online: https://data.mendeley.com/datasets/y749944ddt/3
     (accessed on 10 February 2025).
163. Zoubir, H.; Rguig, M.; El Aroussi, M.; Saadane, R.; Chehri, A. Pixel-level concrete bridge crack detection using Convolutional
     Neural Networks, gabor filters, and attention mechanisms. Eng. Struct. 2024, 314, 118343. [CrossRef]
164. Wu, Y.; Han, Q.; Jin, Q.; Li, J.; Zhang, Y. LCA-YOLOv8-Seg: An Improved Lightweight YOLOv8-Seg for Real-Time Pixel-Level
     Crack Detection of Dams and Bridges. Appl. Sci. 2023, 13, 583. [CrossRef]
165. Jang, K.; Jung, H.; An, Y.K. Automated bridge crack evaluation through deep super resolution network-based hybrid image
     matching. Autom. Constr. 2022, 137, 104229. [CrossRef]
166. Li, G.; Liu, T.; Fang, Z.; Shen, Q.; Ali, J. Automatic bridge crack detection using boundary refinement based on real-time
     segmentation network. Struct. Control Health Monit. 2022, 29, e2991. [CrossRef]
167. Pozzer, S.; Rezazadeh Azar, E.; Dalla Rosa, F.; Chamberlain Pravia, Z.M. Semantic Segmentation of Defects in Infrared Thermo-
     graphic Images of Highly Damaged Concrete Structures. J. Perform. Constr. Facil. 2021, 35, 04020131. [CrossRef]
168. Zhang, Y.-C.; Yi, T.-H.; Lin, S.; Li, H.-N.; Lv, S. Automatic Corrosive Environment Detection of RC Bridge Decks from Ground-
     Penetrating Radar Data Based on Deep Learning. J. Perform. Constr. Facil. 2022, 36, 04022011. [CrossRef]
169. Shi, J.; Dang, J.; Cui, M.; Zuo, R.; Shimizu, K.; Tsunoda, A.; Suzuki, Y. Improvement of damage segmentation based on pixel-level
     data balance using vgg-unet. Appl. Sci. 2021, 11, 518. [CrossRef]
170. Avendaño, J.C.; Leander, J.; Karoumi, R. Image-Based Concrete Crack Detection Method Using the Median Absolute Deviation.
     Sensors 2024, 24, 2736. [CrossRef]
171. Hu, D.; Yee, T.; Goff, D. Automated crack detection and mapping of bridge decks using deep learning and drones. J. Civ. Struct.
     Health Monit. 2024, 14, 729–743. [CrossRef]
172. Shalaby, Y.M.; Badawy, M.; Ebrahim, G.A.; Abdelalim, A.M. Condition Assessment of Concrete Structures using Automated
     Crack Detection Method for Different Concrete Surface Types Based on Image Processing. Discov. Civ. Eng. 2024, 1, 81. [CrossRef]
173. Song, F.; Liu, B.; Yuan, G. Pixel-Level Crack Identification for Bridge Concrete Structures Using Unmanned Aerial Vehicle
     Photography and Deep Learning. Struct. Control Health Monit. 2024, 2024, 1299095. [CrossRef]
174. Yuan, J.; Ren, Q.; Jia, C.; Zhang, J.; Fu, J.; Li, M. Automated pixel-level crack detection and quantification using deep convolutional
     neural networks for structural condition assessment. Structures 2024, 59, 105780. [CrossRef]
175. Ren, Z.; Fang, F.; Yan, N.; Wu, Y. State of the Art in Defect Detection Based on Machine Vision. Int. J. Precis. Eng. Manuf.—Green
     Technol. 2022, 9, 661–691. [CrossRef]
176. Pal, M.; Palevičius, P.; Landauskas, M.; Orinaitė, U.; Timofejeva, I.; Ragulskis, M. An overview of challenges associated with
     automatic detection of concrete cracks in the presence of shadows. Appl. Sci. 2021, 11, 11396. [CrossRef]
177. Omidi, Z. Enhancing Concrete Infrastructure Integrity: Integrating Active Thermography and Ground Penetrating Radar for
     Delamination Detection. 2024. Available online: https://corpus.ulaval.ca/server/api/core/bitstreams/23eb757c-10e1-4e3e-9e1
     c-ef1e76117264/content (accessed on 10 February 2025).
178. Rainieri, C.; Rosati, I.; Cieri, L.; Fabbrocino, G. Development of the Digital Twin of a Historical Structure for SHM Purposes. Lect.
     Notes Civ. Eng. 2023, 254, 639–646. [CrossRef]


Disclaimer/Publisher’s Note: The statements, opinions and data contained in all publications are solely those of the individual
author(s) and contributor(s) and not of MDPI and/or the editor(s). MDPI and/or the editor(s) disclaim responsibility for any injury to
people or property resulting from any ideas, methods, instructions or products referred to in the content.
