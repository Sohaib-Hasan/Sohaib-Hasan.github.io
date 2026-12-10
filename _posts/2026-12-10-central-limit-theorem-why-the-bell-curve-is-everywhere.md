---
layout: post
title: "Why the Bell Curve Is Everywhere: The Central Limit Theorem"
---

Picture a wooden board covered in rows of pegs. A student named Hira drops a ball in at the top. At every peg, the ball bounces left or right, purely by chance. Where will it land? Nobody on earth can say.

Now she drops 1,000 balls. They pile up in a smooth hill, tall in the middle and thin at both ends. She clears the board and tries again. The same hill appears.

How can a thousand unpredictable balls make something so predictable? By the end of this post you will know why, and you will use the idea to work out one real chance.

![A triangle of pegs with one golden ball bouncing down it, above a pile of 1,000 balls that forms a bell-shaped hill](/images/clt-1-bean-machine.png)
*One golden ball takes a random path. A thousand balls form the same hill every time.*

A quick honesty note. Hira is made up, and so is this board. A computer dropped 1,000 pretend balls through 10 rows of pegs. That is called a **simulation**: a computer acting out a real experiment. Real boards like this are called Galton boards, after the scientist Francis Galton, who invented one to show exactly this idea.

The hill has a name: the **bell curve**, which mathematicians call the normal distribution. The rule that explains why it keeps appearing is the **Central Limit Theorem**. Do not worry about the name. We only need dice and a lopsided machine.

## Why do the middle slots win?

Start smaller than the board. Roll one die, and each number from 1 to 6 is equally likely. The picture is flat.

Now roll two dice and add them. Totals are no longer equal. A total of 7 can happen six ways (1+6, 2+5, 3+4 and their reverses), but a total of 2 happens only one way (1+1). The picture becomes a triangle.

Roll ten dice. There are 6 × 6 × 6 and so on, ten times, which is 60,466,176 possible outcomes. A total of 10 happens exactly one way: every die shows a 1. The middle total, 35, happens 4,395,456 ways. The picture is a bell.

The middle simply has more routes. The board works the same way: a ball can reach the middle slot by many mixtures of lefts and rights, and the edge slots by almost none.

![Three charts of dice totals: one die is flat, two dice form a triangle, ten dice form a bell](/images/clt-2-dice-to-bell.png)
*Exact counts of every dice total. Adding more dice turns a flat shape into a bell.*

But dice are friendly. What if the thing we add up is lopsided?

## What if the machine is lopsided?

Imagine a machine that deals a number from 1 to 9, but unfairly. The number 1 comes up about 30% of the time, and the number 9 only about 1%. If you dealt from it forever, the numbers would average out at 2.81. That is its **true average**.

One draw looks lopsided: a tall tower at 1 and a long thin tail. Now deal two draws and take their **average** (add them up, divide by how many). The lean softens. Take five draws, then thirty, and the lean fades away. The average melts into a bell, centred on 2.81.

![Four charts: one draw from a lopsided machine, then the average of 2, 5 and 30 draws, becoming a narrow bell around 2.81](/images/clt-3-averages-melt.png)
*Exact calculations, not a simulation. The more draws we average, the narrower and rounder the shape.*

The bell also gets narrower, and it does so by a rule. Call the **spread** how far a typical result lands from the average (statisticians call it the standard deviation). For this machine:

- One draw: spread 1.86.
- Average of 2 draws: 1.32.
- Average of 5 draws: 0.83.
- Average of 30 draws: 0.34.

The rule is: spread of the average = spread of one draw ÷ √n. Here n is the number of draws, and √n is its square root, the number that multiplies by itself to give n (√100 = 10). Check it: 1.86 ÷ √30 is 0.34.

This hides a price. To halve the spread you need four times the draws. Going from 5 draws to 20 only moves the spread from 0.83 to 0.42. Precision is expensive.

## The Central Limit Theorem in one sentence

Take many **independent** draws from almost any source (independent means one result does not change the chances of the next). Average them. Those averages form a bell curve, centred on the true average, with spread equal to one draw's spread ÷ √n.
## Using the bell: one real number

Suppose we deal 50 draws from the machine and average them. How likely is an average above 3.2?

1. The spread of the average is 1.86 ÷ √50, about 0.26.
2. The number 3.2 is 0.39 above 2.81. That is about 1.5 spreads above the centre.
3. A bell curve puts about 7.1% of its weight that far out.

To test the shortcut, I had a computer count every possible way the 50 draws can combine. The exact answer is 7.0%. The two differ by less than a tenth of a percentage point. A quick bell estimate matched a very long count.

## Seeing it move

A bell forming is hard to feel on a still page, so I animated it with Manim, a free Python tool for math animations. The video follows this post: the board, the dice, the lopsided machine and the 50-draw example. [Watch it on YouTube](https://youtu.be/5Uy1I7jOWsg).

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:100%;">
<iframe src="https://www.youtube.com/embed/5Uy1I7jOWsg" title="The Central Limit Theorem, animated with Manim" loading="lazy" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe>
</div>

## When the bell lets you down

- **Giant surprises.** Some sources now and then throw out huge values. The Cauchy shape is the famous case, because its tails are so long that giants keep appearing. Its averages are no calmer than a single draw, however many you take.
- **Draws that affect each other.** If results copy one another, like friends copying answers, the bell is not guaranteed.
- **"30 draws" is a rule of thumb, not a law.** With only two draws, the bell estimate for our 3.2 question is 38.5%, while the exact answer is 32.4%. A source that is very lopsided may need more than 30.

## Back to Hira

The same hill rises every time because each ball adds up many small pushes, and the middle has more routes than the edges. The same idea lets pollsters learn about thousands of people from a few, lets scientists average repeated measurements to shrink errors, and lets factories judge a batch from a handful of items.

Every ball was a mystery. Yet together, they draw the same bell, again and again.

**Words used in this post**

- **Simulation:** a computer acting out a real experiment so we can repeat it many times quickly.
- **Bell curve (normal distribution):** a smooth hill that is tall in the middle and thin at both ends.
- **Central Limit Theorem:** the rule that averages of many independent draws form a bell curve around the true average.
- **True average:** the number the results settle around if you repeat the experiment forever.
- **Spread (standard deviation):** how far a typical result lands from the average.
- **Square root (√):** the number that multiplies by itself to give the original. √100 = 10.
- **Independent:** describes draws where one result does not change the chances of the next.
- **Cauchy shape:** a shape with such long tails that huge values keep appearing.

**Does a statistics idea lose your audience on a static slide?** The Central Limit Theorem sits behind polls, error bars and quality checks, yet it is hard to see in a table of numbers. I build clear Manim animations like the one above. If you are preparing a thesis defense, a research talk, a course or a YouTube video, send me the idea, who will watch it, and where it will be shown, through my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page, and I will tell you how I would animate it. More of my work is on [PlotLab Algorithms](https://www.youtube.com/@PlotLabAlgorithms) on YouTube.

---

**About the author**

I'm Sohaib Hasan. I have 9+ years of teaching experience in advanced mathematics and statistics, and I was a section leader for Stanford's Probability for AI course, selected out of more than 2,700 participants from over 70 countries to teach students from around the world. After each class, I explained the same ideas again through Manim animations, and I'm glad that Stanford professors and fellow section leaders appreciated them.

I share these animations on my YouTube channel, [PlotLab Algorithms](https://www.youtube.com/@PlotLabAlgorithms), where I teach data science, machine learning, cryptography, math, DSA and statistics visually, in the style made popular by 3Blue1Brown. Shorter clips live on [Facebook](https://web.facebook.com/plotlab1/reels/) (85K+ followers) and [Instagram](https://www.instagram.com/plotlab01/) (15K+ followers).

**Want an animation like this for your own work?** If you have a project, a research article, a thesis defense, a YouTube video, or any idea that is hard to explain with slides alone, I can turn it into a clear, professional animation. Reach out through my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page and tell me what you are working on. If you would rather learn to build animations yourself, start with my [Manim CE Beginner's Handbook](https://plotlab1.gumroad.com/l/manim_guide_handbook).
