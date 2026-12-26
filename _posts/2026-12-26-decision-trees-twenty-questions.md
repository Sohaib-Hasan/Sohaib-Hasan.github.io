---
layout: post
title: "Twenty Questions Can Beat a Million: Meet the Decision Tree"
thumbnail: /images/blog/Blog-dec26.jpg
---

Think of any one thing: a city, a person, a fruit from your grandmother's garden. I get twenty questions, and you may answer only yes or no.

Twenty sounds tiny. It is not. If every question cuts the options exactly in half, twenty of them can pick out one thing among **1,048,576**.

![A large rectangle cut in half again and again, spiralling down to one gold dot, beside a countdown from 1,048,576 to 1 in twenty steps](/images/decision-tree-1-twenty-cuts.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*Twenty halvings turn a million into one.*

Computers use this trick to make decisions. The shape it takes is called a **decision tree**: a set of questions where each answer leads you to the next one. But which question should come first? To find out, meet Hamza. He is made up. His 14 days of notes are a famous practice table that the researcher Ross Quinlan [printed in 1986](https://link.springer.com/article/10.1007/BF00116251). His version never names the activity, so I made it cricket.

## Should Hamza call the team?

Hamza captains a street cricket team. Every evening he faces the same problem: should he tell everyone to come tomorrow?

So he keeps a notebook. For 14 days he writes down four things: the **outlook** (sunny, overcast, which means fully cloudy, or rain), the temperature, the **humidity** (how much water is in the air) and the wind. Then one answer: did we play?

![Fourteen weather cards, one for each day, nine marked played with a cricket ball and five marked home with a small house](/images/decision-tree-2-hamza-notebook.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*Nine days of cricket, five days at home.*

Tomorrow looks sunny, cool, humid and windy. Will they play? Take a guess before you read on.

A tree would not stare at all 14 cards. It asks one question, splits the days into groups, then asks again inside each group. The first question is the **root**, each answer is a **branch**, and a final answer is a **leaf**.

A good first question leaves clean groups behind: mostly "play" or mostly "home". So we need a number for how messy a group is.

## Put your hand in the bag

Picture a group of days as a bag of balls. Green means play, violet means home. Close your eyes and pull one out.

If every ball is green, you already know what you will get. No surprise. If one violet ball hides among many green ones and you pull it, you are very surprised. So the rarer the event, the bigger the surprise.

We count surprise in **bits**. A fair coin flip is worth 1 bit. A one-in-four chance is worth 2 bits, and one-in-eight is worth 3. The rule is log₂(1 ÷ chance), where log₂ asks: "how many times must I double 1 to reach this number?" For 4, the answer is 2.

Hamza's bag has 9 green and 5 violet:

- Surprise of a play day: log₂(14 ÷ 9) = 0.637
- Surprise of a home day: log₂(14 ÷ 5) = 1.485
- Average, counting the common one more often: (9/14 × 0.637) + (5/14 × 1.485) = **0.940 bits**

That average surprise is called **entropy**. Claude Shannon gave the idea its name in information theory in 1948. You can simply call it the mess.

![A hill shaped entropy curve with a bag of violet balls at the left foot, a mixed bag under the peak and a bag of green balls at the right foot](/images/decision-tree-3-hill-of-doubt.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*No mess at the two ends, the most mess in the middle.*

Hamza's 0.940 is near the top of the hill. Right now, guessing is hard.

## Four questions race for the top

Ask about the sky, and the one big bag breaks into three smaller ones:

- **Sunny:** 5 days, 2 played. Mess 0.971.
- **Overcast:** 4 days, all 4 played. Mess 0.
- **Rain:** 5 days, 3 played. Mess 0.971.

Bigger groups get a bigger say. So the mess left over is (5/14 × 0.971) + (4/14 × 0) + (5/14 × 0.971) = 0.694.

We started with 0.940 and kept 0.694. The part that vanished is the **information gain**: 0.9403 − 0.6935 ≈ 0.247 bits.

Now run the same sum for the other three questions.

![Four racing lanes with cricket balls: Outlook wins with 0.247 bits, then Humidity 0.152, Wind 0.048 and Temperature 0.029](/images/decision-tree-4-question-race.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*The sky wins, so it sits at the top of the tree.*

> A good question is not the one that sounds clever. It is the one that leaves the least mess behind.

## Then the tree grows

Overcast days are already clean: play. Sunny days are still mixed, so we repeat the race using only those 5 days. Humidity wins and removes all the mess. For the 5 rainy days, wind does the same.

This "pick the best, split, repeat" recipe is called **ID3**, and Quinlan built it. It grew from a challenge set by the researcher Donald Michie: can a computer learn to judge a tricky chess ending?

![A drawn tree with signboards asking Outlook, Humidity and Wind, leaf clusters saying play or stay home, and a gold path from Outlook through sunny and high humidity to stay home](/images/decision-tree-5-cricket-tree.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*Follow the gold path to find tomorrow's answer.*

Back to your guess. Sunny, so go left. Humid, so **stay home**. Two questions were enough, and the tree never asked about temperature.

Trees can also work as a team, called a **random forest**, where many different trees vote. Microsoft's Kinect game camera used [a forest of decision trees](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ks_book_2012.pdf) to work out which body part it was seeing.

## The question that cheats

Now suppose Hamza also wrote down the day number. Ask "which day is it?" and you get 14 groups with one day each. Every group is perfectly clean. The gain is 0.940, the highest possible.

![Fourteen thin branches fanning out from the question Which day is it, each ending in one numbered leaf, while Day 15 stands alone with no branch](/images/decision-tree-6-cheating-question.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*A perfect score on the past, nothing to say about tomorrow.*

And it is useless, because tomorrow is Day 15. Quinlan warned about this in the same paper: information gain likes questions with many answers. One fix, the **gain ratio**, cuts the score of a question that scatters the days into tiny groups. It helps, but on this tiny notebook the day number would still beat the sky (0.247 against 0.156). So the safest fix is simple: never hand the tree a column that is only a name tag.

## What a tree cannot promise

**It looks only one step ahead.** Picture a staircase lamp with two switches that shines only when they point different ways. Ask about one switch alone and the lamp is still on half the time. Gain: zero. The same for the other switch. Yet the two together give a perfect answer. A tree builder that stops at zero gain would give up too early.

**It can memorise.** Keep splitting on noisy data (records full of flukes and mistakes) and the tree learns every odd accident, like a student who memorises last year's paper, printing mistakes included. This is **overfitting**. The cure is to stop early, or to cut weak branches, which is called **pruning**.

**It knows only what it saw.** "Sunny and humid means home" rests on just 3 days. More days could change the tree.

## Watch it grow

A tree is easier to understand when you can see the days slide down its branches. So I animated this story in Manim, a free Python tool for math animations: the twenty questions, the sorting of the days and the race between questions. [Watch it on YouTube](https://youtu.be/M9YBsWCSzs4) or right here:

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:100%;"><iframe src="https://www.youtube.com/embed/M9YBsWCSzs4" title="Animation of decision trees, entropy and information gain" loading="lazy" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe></div>

## Back to Hamza

It is evening. The sky forecast says sunny, the air feels sticky, and his thumb hovers over the team chat. This time he does not scroll through his notebook. He asks two questions and types: "No match tomorrow."

Hamza never needed more weather. He needed a better first question.

## Words used in this post

- **Decision tree:** questions arranged so each answer leads to the next.
- **Root, branch, leaf:** first question, one answer, final decision.
- **Bit:** the surprise in one fair coin flip.
- **Entropy:** the average surprise, or mess, in a group.
- **Information gain:** how much mess a question removes.
- **Overfitting:** memorising old examples and failing on new ones.
- **Pruning:** cutting branches that do not help.

## Want your idea to grow like this?

A still slide struggles to show data moving down a tree. If your project, class or paper has an algorithm (a step by step recipe) that makes choices, I can build it as a clear Manim animation in the PlotLab style. You can see my work for Stanford's course in this [Probability for AI playlist](https://www.youtube.com/playlist?list=PLUR1g6hiXfoQ). Tell me the idea, who will watch it and where you will show it, on my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page.

## About the author

I'm Sohaib Hasan. I have 9+ years of teaching experience in advanced mathematics and statistics, and I was a section leader for Stanford's Probability for AI course, selected out of more than 2,700 participants from over 70 countries to teach students from around the world. After each class, I explained the same ideas again through Manim animations, and I'm glad that Stanford professors and fellow section leaders appreciated them.

I share these animations on my YouTube channel, [PlotLab Algorithms](https://www.youtube.com/@PlotLabAlgorithms), where I teach data science, machine learning, cryptography, math, DSA and statistics visually, in the style made popular by 3Blue1Brown. Shorter clips live on [Facebook](https://web.facebook.com/plotlab1/reels/) (85K+ followers) and [Instagram](https://www.instagram.com/plotlab01/) (15K+ followers).

**Want an animation like this for your own work?** If you have a project, a research article, a thesis defense, a YouTube video, or any idea that is hard to explain with slides alone, I can turn it into a clear, professional animation. Reach out through my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page and tell me what you are working on. You can also write to me there if you want to learn math, statistics or machine learning. If you would rather learn to build animations yourself, start with my [Manim CE Beginner's Handbook](https://plotlab1.gumroad.com/l/manim_guide_handbook). And I'd like to hear what you think of this post: leave a comment under the video.
