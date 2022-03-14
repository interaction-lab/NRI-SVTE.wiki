# Wiki for reproducibility of the NRI-SVTE signal design study

- [Study Details](#MTurk)
- [Survey](#Survey)
- [Signal Visualization Videos](#Videos)
- [Annotation scheme](#AnnotationScheme)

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

Signal visualization videos are available on youtube at this [link](https://www.youtube.com/channel/UCWm8p0-0aYYnvEBvP6cHOKQ).

## <a name=AnnotationScheme>Annotation Scheme</a>

Annotation scheme utilized to evaluate the correctess of the answers to the question: 
> What capability of the robot do you think is visualized in the videos above?

### Audio Localization: 
*Correct Response Criteria*:
- Robot can detect sound, AND tell where that sound is coming from
- Ex: “To detect where sound comes from.”
*Incorrect Responses*:
- Only stating that robot can hear sound
- Robot can hear sound from any direction: this answer sounds correct, but does not specify that the robot can determine where the sound is coming from
- Ex: “It detects sound from 360 degrees?”

### Natural Language Understanding
*Correct Response Criteria*:
- Understanding/categorizing/interpreting human speech
*Incorrect Responses*:
- Talk/speak to human
- Comparing the robot to another conversational agent (e.g. “alexa”) without elaborating
- Ex: “An alexa-type robot”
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
- Other related depth sensing: Sonar, radar, etc…

*Incorrect Responses*:
- “Seeing” the environment, unless it specifically mentions avoiding obstacles
- Navigation, path-planning, unless they specifically mentioned avoiding obstacles
- “Sensing” the environment without elaborating
- Ex: “Scanning the area for dangerous things”

### Navigation: 
*Correct Response Criteria*:
One of the following:
- Robot can follow/plan a path
- Robot goes through waypoints to get to destination
- Navigating in environment
- Mentions movement with start and goal locations
- Ex: ability to move from room to room 
*Incorrect Responses*:
- Anything about the robot deliberately not following the path
- Anything about the “Remembering” it’s steps or having any knowledge of the past
- Mentions of motion without directly stating that it follows the path
- EX: The movement capability of the robot.
