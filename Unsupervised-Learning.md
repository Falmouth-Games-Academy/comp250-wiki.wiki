## What Is Unsupervised Learning?
Unsupervised learning is a type of machine learning algorithm which attempts to discover associations of inputs by searching for patterns among the input data. Instead of attempting to imitate or predict target values it focuses on intrinsic structure and association in the data. They mainly use clustering and frequent pattern mining for unsupervised learning and their pair them with algorithms [1]. When it receives data goes through different outcomes and learns from how it gets there and remembers it for the future.

## Clustering
Clustering is a way of unsupervised learning. It explores data to find hidden patterns that humans couldn't find or would take too long. You get different types of clustering eg K-Means clustering & hierarchical clustering [1].

## K-Means Clustering
K-Means clustering is the most popular method of clustering, it uses a vector quantization method which has a good balance between simplicity & effectiveness. It splits the data down into k clusters based on the distance to the centre of a cluster [3].
Unfortunately, there are a few drawbacks. First, it means it is only applicable to use this method with data objects, second you must define k yourself, it won't calculate it for you, third it only works with hyper-spherical cluster and last numbers too small or large will affect the outcome [1].

## Referenced From Paper Artificial Intelligence and Games
Given k
1. Randomly partition the data points into k nonempty clusters.
2. Compute the position of the centroids of the clusters of the current partitioning.
Centroids are the centres (mean points) of the clusters.
3. Assign each data point to the cluster with the nearest centroid.
4. Stop when the assignment does not change; otherwise, go to step 2.
[1]

## Hierarchical Clustering
Hierarchical clustering is when a cluster tree is built using a multilevel hierarchy of clusters. It merges data as it builds clusters. It is very maths heavy [3][1].

## Frequent Pattern Mining 
Frequent pattern mining is a set of techniques when the AI learns certain sets of data frequently belong together and builds it into a structure and forms rules [1][2].

## Neural Networks
From MarI/O - Machine Learning for Video Games it shows off a program someone wrote which user neural networks to learn how to play Mario from scratch knowing nothing about the game. It is very interesting as it shows off how it started off knowing nothing and managed to become one of the best players in the world. It did this by mapping out the squares where it could go and it had the eight buttons it could press and just kept on going through different combinations and figuring out what worked for the optimal time. It evolved just like humans do but at a much quicker rate [4].

## Apriori Algorithm
This is a type of algorithm for frequent item set mining. It looks for "anomalies, correlations, patterns, and trends to predict outcomes" [5]. This is useful for example when data analysts are trying to predict sales and what else customers might be interested in. It produces rules which help it with it's decision making [5].

## Uses of unsupervised Learning
This book lists a few examples of how unsupervised learning can be applied to Ms Pac Man [Artificial Intelligence and Games](http://gameaibook.org/book.pdf)

## Sources

http://gameaibook.org/book.pdf - Artificial Intelligence and Games [1]

http://www.kdd.org/kdd2016/topics/view/frequent-pattern-mining - Frequent Pattern Mining [2]

https://www.mathworks.com/discovery/unsupervised-learning.html - Unsupervised Learning [3]

https://www.youtube.com/watch?v=qv6UVOQ0F44 - MarI/O - Machine Learning for Video Games [4]

https://www.hackerearth.com/blog/machine-learning/beginners-tutorial-apriori-algorithm-data-mining-r-implementation/ - A beginner's tutorial on the apriori algorithm in data mining with R implementation [5]


* [[Home]]