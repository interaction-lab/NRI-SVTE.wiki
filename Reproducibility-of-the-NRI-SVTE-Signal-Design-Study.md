# Wiki for reproducibility of the NRI-SVTE signal design study

- [Study Details](#MTurk)
- [Survey](#Survey)
- [Signal Visualization Videos](#Videos)
- [Annotation scheme](#AnnotationScheme)


## Citation Diversity Statement
[[Originating Editorial](https://link.springer.com/article/10.1007/s10439-021-02739-6)] Recent work in several fields of science has identified a bias in citation practices such that papers from women and other minority scholars are undercited relative to the number of papers in the field. We recognize this bias and have worked diligently to ensure that we are referencing appropriate papers with fair gender and racial author inclusion.

Here, we sought to proactively consider choosing references that reflect the diversity of the field in thought, form of contribution, gender, race, ethnicity, and other factors. First, we obtained the predicted gender of the first and last author of each reference by using databases that store the probability of a first name being carried by a woman. By this measure (and excluding self-citations to the first and last authors of our current paper), our references contain X% woman(first)/woman(last), Y% man/woman, Z% woman/man, and A% man/man. This method is limited in that a) names, pronouns, and social media profiles used to construct the databases may not, in every case, be indicative of gender identity and b) it cannot account for intersex, non-binary, or transgender people.

We look forward to future work that could help us to better understand how to support equitable practices in science.

## <a name=MTurk>Study details</a>

### Recruitment 

*Ethical Approval*: This study was approved by the University’s Institutional Review Board (IRB #UP-20-00030).

*Recruitment setting*: 
- Study location: Amazon Mechanical Turk (online)
- No. of participants: 150
- Type of participant engagement: [Survey](#Survey)
- Duration: 25 min

*Inclusion criteria*: 
- At least 18 years of age
- In the United States or US Minor Outlying Islands
- Number of MTurk HITs Approved > than 1000.

*Exclusion criteria*: None

### Compensation
Amazon gift card worth $6.25 (calculated as (25min/60min) ∗ 15 $/hr )

## <a name=Survey>Survey</a>

To reproduce the study follow the [instructions](https://www.qualtrics.com/support/survey-platform/survey-module/survey-tools/import-and-export-surveys/) to import the survey using the [qsf file](https://github.com/interaction-lab/NRI-SVTE/blob/main/SVTE_Signals_Final.qsf). 

## <a name=Videos>Signal Visualization Videos</a>

Signal visualization videos are available on youtube at this [link](https://youtu.be/Xw2_kHyN-xA).

## <a name=AnnotationScheme>Annotation Scheme</a>

Annotation scheme utilized to evaluate the correctness of the answers to the question: 
> What capability of the robot do you think is visualized in the videos above?

### Audio Localization: 
*Correct Response Criteria*:
- Robot can detect sound, AND tell where that sound is coming from
- Ex: “To detect where the sound comes from.”
*Incorrect Responses*:
- Only stating that robot can hear a sound
- Robot can hear sound from any direction: this answer sounds correct, but does not specify that the robot can determine where the sound is coming from
- Ex: “It detects a sound from 360 degrees?”

### Natural Language Understanding
*Correct Response Criteria*:
- Understanding/categorizing/interpreting human speech
*Incorrect Responses*:
- Talk/speak to the human
- Comparing the robot to another conversational agent (e.g. “Alexa”) without elaborating
- Ex: “An Alexa-type robot”
- Mentions of “sensing” or “hearing” a voice without specifically mentioning understanding

### Camera: 
*Correct Response Criteria*:
One of the following:
- Robot can “see”
- Mentions camera
- Mentions recording video or taking pictures of the environment
*Incorrect Responses*:
- “Scanning” the environment
- Detecting people/objects

### Face Detection: 
*Correct Response Criteria*:
One of the following
- face/facial detection
- See faces
*Incorrect Responses*:
- Mentions of camera/photo/video without mentioning people or faces

### LiDAR:
*Correct Response Criteria*:
One of the following:
- Object detection/ sensing objects
- Avoiding collision
- Depth perception
- Another related depth sensing: Sonar, radar, etc…

*Incorrect Responses*:
- “Seeing” the environment, unless it specifically mentions avoiding obstacles
- Navigation, path-planning, unless they specifically mentioned avoiding obstacles
- “Sensing” the environment without elaborating
- Ex: “Scanning the area for dangerous things”

### Navigation: 
*Correct Response Criteria*:
One of the following:
- Robot can follow/plan a path
- Robot goes through waypoints to get to the destination
- Navigating in the environment
- Mentions movement with start and goal locations
- Ex: ability to move from room to room 
*Incorrect Responses*:
- Anything about the robot deliberately not following the path
- Anything about the “Remembering” its steps or having any knowledge of the past
- Mentions of motion without directly stating that it follows the path
- EX: The movement capability of the robot.

