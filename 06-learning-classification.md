# Learning, classification and clustering

[Contents](README.md) | [Previous: computer vision](05-computer-vision.md) | [Next: practice and answers](07-practice.md)

## 1. Supervised and unsupervised learning

**Supervised learning** learns from labelled examples. Classification predicts a category (cat or dog); regression predicts a numerical value (distance). A typical pipeline is labelled examples -> feature selection or learned features -> model training -> validation/test -> prediction for new data. Splitting data prevents testing only on examples used for fitting. Data quality, class balance and representative examples matter.

**Unsupervised learning** looks for patterns in unlabelled data. Clustering groups similar points; the groups need not automatically correspond to human labels. Applications include exploring image features and segmentation.

| Supervised                        | Unsupervised                  |
| --------------------------------- | ----------------------------- |
| Labelled data                     | Unlabelled data               |
| Learns to predict a target        | Finds patterns or structure   |
| Classification or regression      | Clustering, among other tasks |
| Known examples can guide training | Groups require interpretation |

## 2. Features and classification

A feature vector `x=[x₁,x₂,…]` collects object measurements. Feature space contains possible vectors. A classifier assigns vectors to classes. A **decision region** is the part assigned to one class; a **decision boundary** separates regions. In two dimensions a linear boundary is a line, in three dimensions a plane, and in general a hyperplane. A nonlinear boundary may form a curved hypersurface.

## 3. Bayes theorem and Bayesian classification

`P(C|X) = P(X|C)P(C)/P(X)`.

`P(C)` is the prior, `P(X|C)` the likelihood, `P(C|X)` the posterior and `P(X)` the evidence. With equal classification error costs, the maximum-a-posteriori decision chooses the class with largest posterior; compare `P(X|C)P(C)` because the denominator is common across classes. More general Bayes decisions minimize expected loss and can account for unequal error costs.

**Example:** 60% cats, 40% dogs. Half of cats and one quarter of dogs have pointed ears. `P(ears)=0.5×0.6 + 0.25×0.4=0.4`. Thus `P(cat|ears)=0.3/0.4=0.75`. A Bayesian classifier with equal error costs chooses cat. The answer depends on the assumed probabilities and their quality.

Under correct model probabilities and equal error costs, the MAP decision minimizes expected classification error. In practice probabilities are estimated, so model errors can change the result.

## 4. Distance and discriminants

Euclidean distance between vectors is `d(x,y)=√Σᵢ(xᵢ-yᵢ)²`. A minimum-distance classifier can assign a vector to the class with the closest mean. Feature scaling matters: a large numerical scale can dominate distance.

With equal priors and class-conditional Gaussian distributions sharing the same spherical covariance, the optimal Bayesian rule is equivalent to the nearest-mean Euclidean rule. Unequal priors or different covariances can alter the boundary.

A discriminant function gives a class score; choose the class with the highest score. A linear two-class discriminant is `g(x)=wᵀx+w₀`; classify by its sign and the boundary is `g(x)=0`. For `g=x₁+x₂-5`, `(4,3)` has score 2, `(1,2)` has -2, and the boundary is `x₁+x₂=5`.

Quadratic discriminants may include squared and cross terms and yield curved boundaries, such as `x₁²+x₂²=25`. A piecewise-linear boundary combines multiple linear segments. Linear discriminant analysis (LDA) commonly refers to a classification model with class-dependent means and shared covariance; its decision boundary is linear. Do not conflate that model with every possible linear discriminant function.

## 5. Clustering and distances

Clustering groups similar vectors. Common distances include Euclidean, Manhattan `Σ|xᵢ-yᵢ|`, and other task-specific measures. Similarity depends on chosen features and scaling.

### K-means

1. Choose K initial centroids.
2. Assign each point to the nearest centroid.
3. Recalculate each centroid as the mean of its assigned points.
4. Repeat until assignments stabilize or another stopping criterion is met.

Example: points `1,2,8,9`, K=2, starting centroids 1 and 8. Assign `{1,2}` and `{8,9}`; means become 1.5 and 8.5. Assignments remain unchanged, so stop. K-means minimizes within-cluster squared Euclidean distance locally; it depends on initialization and K, is sensitive to outliers and is best suited to clusters reasonably described by means. Empty clusters need a specified handling rule.

**Forgy initialization** selects K initial centroids from distinct data points; K-means then alternates assignment and mean updates. A December 2024 paper calls this “Frogy's algorithm”; the spelling may refer to Forgy, but check course terminology when writing an answer.

### Hierarchical clustering

Agglomerative clustering starts with individual points and repeatedly merges the closest clusters. Divisive clustering starts with a larger cluster and divides it. A dendrogram shows the hierarchy; choosing where to cut it gives a set of clusters.

For `A={1,2}`, `B={8,9}`, **single-link** distance is the smallest pairwise distance, `|2-8|=6`; **complete-link** distance is the largest, `|1-9|=8`. Standard agglomerative merges are not undone. Single link can create long chains; complete link tends to favour more compact clusters.

## Exam practice

- Explain Bayes theorem and its classifier with a numerical example (June 2023).
- Compare supervised and unsupervised learning (December 2023 and 2025).
- Explain K-means and run the assignment/update steps on a small dataset (June 2024).
- Explain agglomerative clustering, single link and complete link (December 2023 and 2024).
- Define feature vector, feature space, decision region, boundary and hyperplane (June 2024).

## 6. Supervised learning: complete example and exam comparison

Suppose we have pictures of cats and dogs with correct labels. Training uses the labelled images to learn a prediction rule. Validation helps choose a model or settings; a separate test set estimates performance on unseen examples. The trained model then predicts a class for a new image. Mislabelled or unrepresentative training examples can lead to poor results even if there are many of them.

In unsupervised learning, the pictures have no cat/dog labels. A clustering method might group images based on similarity, but the clusters might reflect background or colour instead of animal type. We must examine what the grouping means. For an 8-mark comparison, discuss labels, goal, examples, output and the way results are evaluated. Define **classification** as predicting categories and **regression** as predicting numeric values.

## 7. Bayes theorem: follow every step

Suppose 60% of animals are cats and 40% dogs. Half of the cats have pointed ears, as do one quarter of the dogs. We want the probability an animal is a cat *after observing pointed ears*.

1. Prior: `P(cat)=0.6`.
2. Likelihood: `P(ears|cat)=0.5`.
3. Evidence: `P(ears)=P(ears|cat)P(cat)+P(ears|dog)P(dog)`.
4. Substitute: `P(ears)=0.5×0.6 + 0.25×0.4 = 0.4`.
5. Posterior: `P(cat|ears)=0.5×0.6/0.4 = 0.75`.

Be careful with the direction: `P(ears|cat)=0.5` is not the same quantity as `P(cat|ears)=0.75`. With equal error costs, compare class posteriors: cat has 0.75 and dog 0.25, so predict cat. With unequal costs, the optimal decision depends on expected loss rather than simply selecting the largest posterior.

## 8. Feature space, discriminants and distance

A feature vector might contain an object's weight and a colour measurement: `x=[weight, colour]`. Put one feature on each axis and each object becomes a point in a two-dimensional feature space. A decision region contains the points assigned to one class. A decision boundary separates regions.

For `g(x₁,x₂)=x₁+x₂-5`, use class 1 when `g>0` and class 2 when `g<0`. At `(4,3)`, g=2, so choose class 1. At `(1,2)`, g=-2, so choose class 2. Points with `x₁+x₂=5` are on the straight-line boundary. A quadratic expression may produce a curved boundary, such as `x₁²+x₂²=25`.

A minimum Euclidean-distance classifier compares a vector to class means. For x=`(2,1)` and means `(1,1)` and `(5,5)`, distances are 1 and 5, respectively, so the first class is closer. Rescaling features can change the outcome: a weight measured in grams can dominate a small-range colour feature unless scaling is considered.

## 9. K-means: assignment and update

Let the points be 1, 2, 8 and 9; take K=2 and initial centroids 1 and 8. Calculate distances to each centroid. Points 1 and 2 are closer to 1; points 8 and 9 are closer to 8. The resulting groups are `{1,2}` and `{8,9}`. Their new centroids are `(1+2)/2=1.5` and `(8+9)/2=8.5`. Reassign points to those updated centroids: the groups are unchanged, so stop.

In an exam numerical, show initial centroids, each assignment, centroid updates and the stopping condition. Different initial centres can produce different local outcomes. Choose K beforehand; specify how ties or empty clusters are handled when relevant. Forgy initialization chooses initial centres from data points; it is an initialization step for a partitioning process, not a guarantee of a globally optimal result.

## 10. Hierarchical clustering: linkage example

Agglomerative clustering starts with each point in its own cluster. At each stage, calculate distances between clusters according to a linkage rule and merge the closest. A dendrogram records the merges; cutting the tree at a chosen level gives clusters. Divisive clustering works in the opposite direction, splitting larger clusters.

For A=`{1,2}` and B=`{8,9}`, all cross-cluster distances are 7, 8, 6 and 7. Single link takes the minimum, 6; complete link takes the maximum, 8. Single link can join clusters through a chain of close points; complete link considers the farthest pair and tends to favour compact groups. An exam diagram should show the merges and make the linkage rule explicit.
