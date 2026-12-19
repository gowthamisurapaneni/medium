---
layout: post
title: "My First Medium Post"
date: 2026-12-19 10:00:00 -0500
categories: [blog]
tags: [medium]
canonical_url: "https://medium.com/@Gowthamikakarla/your-post-slug"
---

Bias and Variance, Untangled
Spoiler alert: These are basic ML concepts. But they're also concepts that even experienced ML engineers sometimes revisit to make sure they've got them right. If you're confused or a section doesn't click on the first read, congratulations! You're in good company.
And don't worry about remembering every formula. First, let's understand what's actually happening. By the end, you’ll be able to look at a model and say which kind of bad it is and what to do about it.
1.	Bias: wrong in the same direction
Let’s start with classic ML example of house prices prediction. Train the model on two different batches and record its answer each time. For house i, our model predicted $1000K. For house j, it predicted $0K. Both actually sold for $500K. One prediction is ridiculously high, while the other is ridiculously low. The errors are +$500K and −$500K.Yet their errors cancel each other out. 
Yes, this is how we calculate bias. In statistical terms, bias measures how far that average is from the truth: The average of a column is called the expected prediction, written E[ŷ] from true value y. Bias = E[ŷ] – y.
So by the “average error” view, this model has zero bias. Sit with that for a second. A model that was off by half a million dollars, twice, scores a perfect zero. Does that feel right to you? It shouldn’t. Hold that thought, because we’ll solve it in the variance section.
Now a second model. It predicted $490K and $510K. Both sold for $500K. Errors: −$10K and +$10K. Same score as the first model, yet this one is clearly far better. 

Training batch	Model 1 says	Model 2 says
Batch A	$1000K	$490K
Batch B	$0K	$510K
Average	$500K	$500K

So both models are aimed correctly on average.  Both have true value $500k and average $500k. 
Bias= 500 − 500 = 0 (for both models). That’s all zero bias means. It does not mean the model makes small errors. That's our first observation:An unbiased model doesn't necessarily mean an accurate model.


2.	When does a model become biased?
Let's make our house-price example a little more interesting. Imagine our model sees two features: built-up area (sqft) and locality. Now imagine we build a model that considers only the built-up area. What happens?
In the real world, a small apartment in Manhattan can cost as much as a house eight times bigger in Pittsburgh. If the model learns only from square footage, it misses a major part of the actual pricing pattern. It might overestimate prices in Pittsburgh or underestimate prices in Manhattan. The model isn't learning the complete relationship between the input features and house prices. A model that can’t see locality can’t even fit the houses it has already seen. That’s underfitting, and it’s the signature of high bias: poor performance on both training and test data. It usually means the model is too simple, or is missing an important feature.
How to fix it: give the model more power. Add the missing feature (locality!) or use a more flexible model. As complexity goes up, bias goes down, because the model can finally represent the true pattern.
 
3.	Variance: Does your model change its mind every time?
Go back to Model 1, the one that said $1000K on one batch and $0K on another, for the same house. Its bias was zero. Just compare the answers with each other. How much do they swing? The model is extremely sensitive to the training data. A small change in the data produces a large change in its predictions. That's high prediction variance.
In simple terms: Variance tells us how much our model's predictions change when we train it on different datasets. Let’s look at the same example but from different perspective. Instead of focusing on how far the average prediction is from the actual value, let's see how much individual predictions deviate from their average.
Training batch	Model 1 says	Model 2 says
Batch A	$1000K	$490K
Batch B	$0K	$510K
Swing from Average $500K	$500K (HUGE)	$10K (TINY)
Notice that we got bias and variance from the very same experiment: retrain many times, look at the column of predictions for one house. We only asked different questions of it. Which model has high variance? Model1 or Model2?
So Model 1 was never fine. It had zero bias but enormous variance. Try guessing this one before reading on: would a model with high variance look good or bad on its training data?
A model with high variance often learns the training data too closely, including patterns that don't generalize well. Instead of learning the underlying relationship, it starts memorizing the training examples. Then it meets new houses and falls apart. 
And that brings us to another familiar ML concept: overfitting. A model that performs very well on training data but poorly on unseen data is typically overfitting.
 
A small note on terms: there are other things called “variance” in ML. Error variance is the noise in the data itself (a seller’s mood, a bidding war), which no model can remove. Variance of residuals is just how spread out your model’s mistakes are. When we say bias-variance trade-off, we always mean prediction variance, the one we just built.
How to fix high variance
There are two main moves, and a learning curve tells us which one to try. Train on 30%, 60% and 90% of your data and watch the test score.
•	Test score keeps climbing as data grows? The model just needs more examples. Add more data.
•	Test score has flattened? More of the same data won’t help. Simplify the model or add regularization.
4.	The elephant in the room
Here's where things get interesting. Making a model more complex lowers bias but raises variance. Making it simpler does the opposite. So how do you pick?
This is the famous Bias–Variance Trade-off.
Let's visualize this. The bias curve you saw earlier slopes down. The variance curve slopes up. Add them together and you get a U shape. The bottom of the U is the sweet spot.
 
Look at the graph. As model complexity increases, the bias-squared curve generally decreases, while prediction variance generally increases. Neither extreme is ideal. So, where should we stop increasing complexity?
At a point where the overall expected prediction error is minimized. That's what we call the optimal bias–variance trade-off. 
What does “complexity” mean in practice?
•	Linear regression → higher-degree polynomial
•	k-NN → a smaller k (k = 1 is the most flexible)
•	SVM → a larger C
•	Decision trees and random forests → greater depth
What is “error” on the y-axis? Test error, using whatever metric fits your problem: MSE for regression, error rate or log loss for classification. Just make sure lower means better, otherwise your U flips upside down.
•	For the curious: for regression with squared error, the total can be written exactly as Test MSE = Bias² + Variance + Noise. The noise term is a floor you can never get under. This exact formula belongs to squared error. Classification follows the same pattern (a flexible model has low bias and high variance), but the math doesn’t split as neatly.
Also, a model can have both problems at once, for example missing a key feature and being too flexible. The trade-off describes how the two tend to move as you change complexity. It doesn’t say you can only have one problem at a time.
Your turn: diagnose the model
Cover the last two columns and guess what each row means before you look.
Bias	Variance	What’s happening	What to do
High	High	Both underfit and overfit	Add features, add data, improve the model
High	Low	Underfitting	Add complexity or better features
Low	High	Overfitting	Add data or reduce complexity
Low	Low	Best fit	You found the sweet spot
A quick way to remember it: if training score is low, think bias. If training score is great but test score is poor, think variance.
Final thoughts
I had to untangle quite a bit of theory to arrive at this understanding. Hopefully, this explanation saves you some of that effort! If any part of this felt fuzzy, you now know what to do: read it again from the top. Bias and variance rarely click on the first pass, and that’s normal.
Happy learning! Found this useful? Follow along for the next one.
