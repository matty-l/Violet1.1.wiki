# Appendix B: A Brief Study in Neural Networking

I do not think that it is self-evident that our Neural Network is successful. We conducted the following informal study of its results. Unfortunately, it was not possible to introduce randomness to the studies samples, which many be considered a technical flaw of the evaluation but is hardly avoidable.

We sampled 50 instances of “elegant” classes, some from Skrien’s CPUSim, some from case studies in Bloch and Skrien, some from non-standard Java libraries (FX, e.g.), and others from reputable web sources

For “inelegant” code, we took samples from online repositories that self-identified as novice but were not of negligible length.

The null hypothesis of this investigation was that there would be that the difference between the average magnitude of the difference vectors of the elegant code and the average magnitude of the difference vectors of the inelegant code would be zero. More concisely, if E is the set of elegant programs, I is the set of inelegant programs, and v ⃗(p) is the difference vector of program p, then

1/|E|  ∑_(i=0)^|E|▒|v ⃗(E_i )| -1/|I|  ∑_(i=0)^|I|▒|v ⃗(I_i )| =0

We find that the p value associated with this null hypothesis is 0.012. Thus, we must reject the null hypothesis, and conclude that there is a statistically significant difference between the evaluation of elegant code and inelegant code, suggesting that our network can distinguish the two.
