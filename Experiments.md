Schwa is created in a context of research therefore, we must validate our hypothesis with data. There are two main Research Questions:
* RQ1: What are the most important features and their importance (weights)?
* RQ2: Can we decrease the diagnostic cost of Crowbar by using Schwa defect probabilities?

# Learning Features (RQ1)
Considering that Schwa outputs a rank, our goal is to use Revisions, Fixes and Authors data so that faulty components have more defect probability that non-faulty components. We call this the distance. By using, Genetic Algorithms, we encoded an individual as {RevisionsWeight, FixesWeight, AuthorsWeight} an