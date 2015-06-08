Schwa is created in a context of research therefore, we must validate our hypothesis with data. There are two main Research Questions:
* RQ1: What are the most important features and their importance (weights)?
* RQ2: Can we decrease the diagnostic cost of Crowbar by using Schwa defect probabilities?

# Learning Features (RQ1)
Considering that Schwa outputs a rank, our goal is to compute a probability from Revisions, Fixes and Authors tracked information, so that faulty components have more defect probability that non-faulty components. We call this the distance. By using, Genetic Algorithms, we encoded an individual as {RevisionsWeight, FixesWeight, AuthorsWeight} and the fitness function is distance({RevisionsWeight, FixesWeight, AuthorsWeight}}.

## Results
The bits precision is 3 and the number of generations is 40.

### git/schwa
| Commits | Revisions | Fixes | Authors | Fitnesss |
|---------|-----------|-------|---------|----------|
|5        |0.2857     |0.2857 |0.4286   |0         |
|50       |0.7143|0.1429|0.1429  |1.0699        |
|100      |0.7143    |0.1429 |0.1429   |1.1875         |

### git/libcrowbar
| Commits | Revisions | Fixes | Authors | Fitnesss |
|---------|-----------|-------|---------|----------|
|5        |0.1429     |0.1429|0.7143   |0.3486        |
|50       |0.7143|0.1429|0.1429  |1.3639        |
|100      |0.7143    |0.1429 |0.1429   |0.3387       |

### git/joda-time
| Commits | Revisions | Fixes | Authors | Fitnesss |
|---------|-----------|-------|---------|----------|
|5        |0.1429    |0.2857|0.5714   |0        |
|50       |0.1429|0.7143|0.1429  |-2.1874        |
|100      |0.1429    |0.7143 |0.1429   |0.3893      |

### git/feup-cmov-meoarena
| Commits | Revisions | Fixes | Authors | Fitnesss |
|---------|-----------|-------|---------|----------|
|5        |0.2857    |0.4286|0.2857   |0        |
|50       |0.7143|0.1429|0.1429  |1.6712       |
|100      |0.7143    |0.1429 |0.1429   |0.7368     |

### git/mongo-java-driver
| Commits | Revisions | Fixes | Authors | Fitnesss |
|---------|-----------|-------|---------|----------|
|5        |0.7143    |0.1429|0.1429  |0.3486        |
|50       |0.7143|0.1429|0.1429  |0.1685      |
|100      |0.1429    |0.7143 |0.1429   |1.4666     |

