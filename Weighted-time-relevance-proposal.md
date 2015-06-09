# Abstract
When predicting defects, the components with the most recent changes are more bug-prone. Therefore, Schwa uses the Time Weighted Risk(TWR) instead of counters, to track metrics (Revisions, Authors, Fixes). But TWR seems to be not enough due its growth rate: component with most recent changes still have only low probabilities of defect (e.g 30%). Here we propose a method to change the TWR curve using a parameter called TIME_RANGE. 

# Parameterized TWR
The original TWR expression is 