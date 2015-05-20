# Features weights learning
In Schwa we use fixes, authors and revisions metrics to estimate defect probabilities in Software components(files, classes, methods). The problem is that we need to find the weights of these features.

## We need your help!
Using Genetic Algorithms, we found a way of computing these weights. The problem is that we need more computational power and diversity in repositories. A good way is doing "crowdsourcing". Please do the following:
* [Install Schwa by reading the install instructions](https://github.com/andrefreitas/schwa) 
* [Download this script](https://gist.github.com/andrefreitas/123925f545c2f4e11d98#file-schwa_learning-sh) and run by giving a path of a Git repository you have: 
```shell
chmod +x ./schwa_learning.sh
./schwa_learning.sh git/repository
```
We do not collect any sensitive information.

This will take a while and we will be thankful for your help :)