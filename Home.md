Welcome to the social-media-elites wiki!
# Introduction and Background
In recent years, the widespread usage of online social platforms has enriched our lives and enabled people more paths to approach information. The social platforms, however, contain a lot of misinformation that disguises the truth, deceives the users, and creates rumors. The misinformation that spreads online will cause misunderstanding, discrimination, disrupt democracies, and move societies away from wisdom of crowds and towards the madness of mobs. One can see a large number of fake news reporting the president’s scandal (causing political polarization), mismatches between pictures and passages (causing culture misunderstanding), and deliberately smearing a group of people (causing discrimination). Consequently, researchers are focusing on methods to find out abnormal user behavior on platforms, such as robots sending misinformation on the platform, or malign influence campaigns creating polarized news on the Internet. In addition, the transformations and changes of people’s opinions are studied to find out whether and to what extent polarization will occur, and how much time it takes to spread. The purpose of this research is to identify what factors are important in polarization of opinions on social media with special focus on the bidirectional relationship between polarization of beliefs and the spread of mis/disinformation online.
# Model
## Network Structures
In the independent study, two main structures are being simulated. Generally, there are two groups of agents, people from one group have some positive opinions on a specific idea, while others have negative ideas. To study the effect of network structure, this study considers different types of the network model to connect these two groups together in one network.

The first one is called the stochastic block model, which is one of the most generic and basic models. In this model, two clusters of agents are in the network, and there are probabilities that represent the chance that one agent is connected to another agent (different probabilities for those who are in the same cluster and for those who are in different ones). Since people with concordant opinions tend to be connected with each other, the probability of the with-in cluster is generally larger than the between clusters. Here, I choose 0.5 for within-cluster probability and 0.05 for between probability. (This means there are 50% chance that people in the same cluster connect to each other, and 5% chance that people between different clusters connect to each other)

The second one is called the elites model, which means there is an extremely influential agent in each group and is connected to all the agents in that group. To make sure that the number of edges and other irrelevant factors does not make noise, some random edges with probabilities between those who are not elites are also simulated, to ensure that the expected value of the number of edges between groups and within groups is the same.

In these two models, we can see that the influential power of the elite is in extreme conditions. For the first model, the influential power of the elite is zero, since all the edges are generated in a completely random way, and all the agents in the group are the same. In the second model, in influential power of the elite is the most (Which can be considered to be 1), since the elite is connected to all other agents in that group and has some influence on the neighbors (all the agents). Consequently, one possible factor to be analyzed is the influential power of the elite. (For example, reduce the influential power to 1/2 so that the elite connects to only half of the agents in that group.


## People's opinions and the dynamic of opinions
In the simulation, 100 agents are included in the network, where 50 of them have somewhat positive opinions and others have somewhat negative opinions. To quantify people's opinions, the model generates a random value from -1 to 1, based on their opinion, to assign the value of opinion to be positive or negative. 

The dynamic (changing) of the opinions are based on the Echo-Chamber Model discussed by K. Sasahara, W. Chen, H. Peng, G. L. Ciampaglia, A. Flammini and F. Menczer. ([Social influence and unfollowing accelerate the emergence of echo chambers](https://link.springer.com/article/10.1007/s42001-020-00084-7)) In the model, 100,000 iterations are being considered.

## Polarization Quantification
To quantify the polarization, the study uses Sarle’s Bimodality Coefficient, introduced by C. Musco, I. Ramesh, J. Ugander and R. Teal Witter in the article [How to Quantify Polarization in Models of Opinion Dynamics](https://arxiv.org/abs/2110.11981). It is calculated by skewness and kurtosis. The equation is also introduced in the article.
![1651373051(1)](https://user-images.githubusercontent.com/92605041/166129959-874f2851-57dc-4cc9-856b-8a7911c07e02.png)

# Computing Polarization
## Stochastic Block Model
### Visualization
The code can generate the data of the network and export it to the Gephi software. 
From the visualization, we can see the clear structure of the models. These graphs are generated based on one of the sample created by simulation.

***
In the network, there are 100 agents. The first 50 of them are people with "positive" opinions, and the last 50 are with "negative". 
In the graph, red is the positive opinion, and blue one is the negative. The purple one is considered to be a more neutral opinion compared with the red and the blue ones.

In the beginning, we do not see a very clear polarization within both groups, since there are some opinions that are neutral (in purple)

![stochastic00000](https://user-images.githubusercontent.com/92605041/166131256-1244b4f7-3e71-43fb-ab15-2c2e81f84853.png)

After 100,000 times of iterations, the degree of polarization is obviously increased.

![stochastic99999](https://user-images.githubusercontent.com/92605041/166131363-697b9125-7ffc-480d-8a5a-125c4bf1e05a.png)

The figure below shows the changing of polarization as the times of iteration increased,

![SBM](https://user-images.githubusercontent.com/92605041/166131425-28437a33-6a43-424c-922a-c0888818c1c6.png)

We can see a rapid increase in polarization, around 100 to 1000 times. In the end, the degree of polarization becomes extreme.
### Codes and Files
All codes and files are contained in the folder [stochastic](https://github.com/aminrahimian/social-media-elites/tree/main/stochastic).

## Elites Model (Extreme Condition, k = 1)
### Visualization
In the beginning, we do not see a very clear polarization within both groups, since there are some opinions that are neutral (in purple)


![elites00000](https://user-images.githubusercontent.com/92605041/166173284-6d87cdab-2790-4a0c-8930-8880c1fb390e.png)

After 100,000 times of iterations, the degree of polarization is obviously increased. However, the degree is not serious compared with the sample from SBM.

![elites99999](https://user-images.githubusercontent.com/92605041/166173320-acf27249-0fa3-46e9-b2fa-d68b97de372f.png)

The figure below shows the changing of polarization as the times of iteration increased,

![Elites](https://user-images.githubusercontent.com/92605041/166173350-1b85fb9b-7ea4-4bc2-a774-62850bbeaff2.png)

However, we can not conclude that the elites model is better to avoid polarization, based only on these two samples. More simulations should be generated to make a reasonable conclusion.

## Comparison between two models
By computing the polarization degree 10 times based on 10 samples of each model, the plot is shown as follows:

![Model Comparison](https://user-images.githubusercontent.com/92605041/166467439-ee171a6b-ee10-40be-bc41-998aa453f7f9.png)

In the figure, the red lines are the tendency of polarization degree calculated based on sample data generated by the stochastic block model, and the blue lines are instead the Elites model with an influential power of 1. Based on these 10 samples, we can see a common feature here: the degree of polarization does not increase a lot in the beginning (the model can show that at first the communications between 2 societies do not increase the polarization). However, when the times of iterations increased to 100-500, the degree of polarization increases suddenly. This is an important feature since it can represent the threshold that two societies can switch opinions before the polarization increases a lot. Another feature is that we can find out that the Elites model has a lower polarization degree at the end, which potentially can show that the Elites model is better to prevent polarization. (Due to the limitation of the computing power of the personal computer, this conclusion is not trustable since the number of samples may not be enough)

## Further Thinking
### The Sharp Transition in Both Cases
From the analysis above, we can see a very sudden increase in the degree of polarization in both cases. It is very possible that there is some reasons behind it (For example, mathematical). Thus, the next step is to try another model to see the effects. To be specific, here I tried the stochastic block model with only 1 block there (But, the expected value of the edges and the total number of agents in the network is the same as the previous models). By doing a similar procedure and analysis as the previous two models, here we find out that:

Beginning:

![oneblock00000](https://user-images.githubusercontent.com/92605041/166850503-76f4b73a-10aa-4672-919d-b0e8f0b19152.png)

End:

![oneblock99999](https://user-images.githubusercontent.com/92605041/166850693-0335876a-8376-4dda-91df-471cb37f22e5.png)

For the polarization calculation, it also finds out that the degree of polarization has a rapid increase at the time of 100-1000 iterations. Thus, the number of blocks may not be a significant factor to control the degree of polarization.

![OneBlockPolarization](https://user-images.githubusercontent.com/92605041/166851935-3b83a18f-6c83-4eaf-9616-17a1523dc7c2.png)



***

### The Influential Power of the Elites
As discussed before, the influential power may be a very important factor that could influence the final result of the degree of polarization. To find out a more reliable relationship, one further work to do is to figure out the function between polarization and the influential power (if any), and the confidence interval based on different influential power should also be considered. 

## Further Work
### Simulation
In