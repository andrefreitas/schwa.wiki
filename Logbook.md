# 16th October 2014
Today we started the journey! Professor Rui Maranhão shared with me some links that I should read:
- [Bug Prediction at Google](http://google-engtools.blogspot.pt/2011/12/bug-prediction-at-google.html)
- [The 11th Working Conference on Mining Software Repositories](http://2014.msrconf.org)
- [36th International Conference on Software Engineering](http://2014.icse-conferences.org)

I found any interesting paper too: [Does Bug Prediction Support Human Developers? Findings From a Google Case Study](http://static.googleusercontent.com/media/research.google.com/pt-PT//pubs/archive/41145.pdf)

We were talking about the name and Professor Rui suggested that we use "Schwa", that were the first characters of the Turing Machine. Yeap, we have very creative people :)

David Lo will help us defining the models of the repositories http://scholar.google.com/citations?user=Ra4bt-oAAAAJ.

Alexandre Perez gave me more useful links to read:
- ASE: http://ase2014.org/
- FSE: http://fse22.gatech.edu/
- TSE: http://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=32
- TOSEM: http://tosem.acm.org/

Tomorrow I need really to start reading this sources and see what people are doing in Mining Software Repositories and Bug Prediction.

# 17th October 2014
I have started reading "Bug prediction at Google". They use machine learning and statistical analysis to guess if a component is buggy. The algorithm is a very cheap one: the bugs should be in the files that have most commits related to bug fixing. The problem was that if we fixed a file, the algorithm was giving too much attention to the older commits. Therefore, a fixed file was still appearing as a buggy one due the ammount of bug fixing commits. Considering this, they changed the formula of the score:
![](https://lh6.googleusercontent.com/AJBBJJXgQZ4q0PFyrddaLssDM7Dxal2Ls2wb23rvDiQZAj_R2tcGgtb-Dl1s1lhFJPBRAG0vyPC1BOTmrdovMxyHQaoRDJmeXwz2OfXKQLWxu1GfqbE)

Ti is the time stamp of the bug fixing commit and is normalized from 0 (project start) to 1 (now).
One can simply say "why we don't consider the ratio non-fixing commits / bug-fixing commits" Well, they tried this but found the results unsatisfying.

So I just wanted to start playing and I implemented the Google algorithm to score files. I created the core package to represent the Repository model (this model was temporary). Since the code needs to scale, I used maps to access files instead of doing loops to find them: "main.java" -> File Instance

While I was driving home I was thinking in another metrics we can use. For an instance, when people code at night usually the next day in the morning the code that they thaught that was perfect and amazing, doesn't work. If a commit changed a lot of code, like the programmer coded too much fast, it may be faulty.


