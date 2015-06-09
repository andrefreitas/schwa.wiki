# Rationale
When predicting defects, the components with the most recent changes are more bug-prone. Therefore, Schwa uses the Time Weighted Risk(TWR) instead of counters, to track metrics (Revisions, Authors, Fixes). But TWR seems to be not enough due its growth rate: component with most recent changes still have only low probabilities of defect (e.g 30%). Here we propose a method to change the TWR curve using a parameter called Time Range.

# Parameterized TWR
The original TWR expression is
<img src="images/twr_equation.gif" height="48"> and have the following curve:

<img src="images/twr_graph.png" height="400">

The problem, is that when ti <= 0.8, TWR is low. We want the curve to start growing sooner so therefore we modify the TWR equation with the Time Range (TR) parameter: <img src="images/twr_modified.gif" height="48">


TR varies from 0 to 1 and the more we increase it, the more the curve goes to the left:

<img src="images/twr_modified_graph.png" height="400">
