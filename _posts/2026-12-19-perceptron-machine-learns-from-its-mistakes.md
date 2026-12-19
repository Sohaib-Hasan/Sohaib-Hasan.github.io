---
layout: post
title: "How a Machine Learns Only When It Is Wrong (The Perceptron)"
thumbnail: /images/blog/Blog-dec19.jpg
---

On 8 July 1958, a newspaper told its readers about a new Navy device. One day, it said, the machine would walk, talk, see, write, copy itself and know that it exists.

So what did it actually do? A five-ton IBM 704 computer learned to tell cards marked on the left from cards marked on the right. It needed 50 tries.

That sounds tiny. Yet it was an ancestor of the neural networks (software built from many small learning units) behind much of today's AI. And you can understand the whole idea with a crate of mangoes.

![The year 1958 built from hundreds of gold dots, with the headline "New Navy Device Learns by Doing" above it and a note that the machine told left-marked cards from right-marked cards after 50 tries](/images/perceptron-1-year-1958-dots.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*The headline is real: The New York Times, 8 July 1958. What the machine really did was much smaller than what was promised.*

A quick honesty note. Hamza, whom you meet next, is made up, and so are his mangoes. The 200-mango run later is a simulation: a computer acting out a real experiment. The history and the maths are real.

## Meet Hamza and his two clues

Hamza runs a juice stall. Every morning a farmer drops a crate of mangoes at his feet. For each one he must decide in two seconds: buy it or skip it?

He looks at two clues. How sweet does it smell, from 0 to 5? How bruised is it, from 0 to 5?

Sweetness says buy. Bruises say skip. But Hamza fears bruises more than he loves sweetness. So each sweetness point counts +2 and each bruise point counts −3. These trust levels are called **weights**. Hamza is also a little strict, so he takes 1 point off every mango. That built-in strictness is called the **bias**.

Now test two mangoes:

- A sweet one (sweetness 4, bruises 1): 2 × 4 − 3 × 1 − 1 = **+4**. Plus means buy.
- A battered one (sweetness 2, bruises 3): 2 × 2 − 3 × 3 − 1 = **−6**. Minus means skip.

Only the sign matters. A tiny switch that weighs clues and answers yes or no is called a **perceptron**. That is the whole machine.

![Two mangoes side by side. A sweet one with sweetness 4 and 1 bruise scores plus 4 and is accepted. A battered one with sweetness 2 and 3 bruises scores minus 6 and is rejected](/images/perceptron-2-hamza-two-clues.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*Same two clues, two verdicts. Only the sign of the score decides.*

## One arrow runs the whole machine

Picture every possible mango as a dot on a map. Sweeter mangoes sit further right. More bruised ones sit higher up. Hamza's weights draw an arrow on this map, like a compass needle that points toward good mangoes.

Now lay a fence across the map at right angles to the arrow. Dots on the arrow's side get a yes. The rest get a no. Turn the arrow, and the fence turns with it.

Drop a shadow from any dot onto the arrow. A forward shadow means yes, a backward one means no, and its length is the score. So the entire machine is one arrow. (Hamza's strictness only slides the fence sideways, so I will skip it from here.)

But nobody hands Hamza the right arrow. What if he starts with no opinion, and has only his own mistakes to learn from?

![A map of mango dots, teal on the buy side and purple on the skip side, with a gold arrow pointing toward buy, a white fence at right angles to it, and two dots whose shadows on the arrow point forward and backward](/images/perceptron-3-one-arrow-decides.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*The arrow points toward "buy". A dot's shadow on the arrow is its score.*

## The rule: change nothing unless you are wrong

Start with an arrow of length zero. Then check the mangoes one at a time:

- Judged right? **Change nothing.**
- A good mango rejected? **Pull** the arrow toward it (add that mango's clues to the arrow).
- A bad mango accepted? **Push** the arrow away (subtract its clues).

That is the whole learning rule. Being right teaches the machine nothing. Being wrong is the entire lesson.

Why does a pull help? Say the arrow is (2, −1) and a good mango sits at (−1, 2). Its score is −4, so it is rejected. Pull, and the arrow becomes (1, 1). The same mango now scores **+1**. The score rose by 5, exactly the mango's own squared length, (−1)² + 2². A squared length is never negative, so a pull always lifts the mango that caused it.

One warning. A lift may not be enough, and it can spoil a different mango.

## Watch it learn: 12 fixes, 200 mangoes

Now the experiment. I made 200 pretend mangoes, 100 to buy and 100 to skip. The machine began with no opinion, so all 200 counted as wrong. Then it fixed its mistakes one at a time.

After fix 1, 95 mangoes were still wrong. After fix 5, only 8. Then fix 6 made things worse: 19 wrong. It felt like straightening a crooked picture frame. You fix one corner and the other side drops.

After fix 12, zero were wrong. All 200 mangoes were judged correctly, and nobody had ever shown the machine the answer.

![Four circles showing the machine's fence after fix 1, 5, 6 and 12, with 95, 8, 19 and 0 mangoes wrong, above a bar chart of the mistakes remaining after each of the 12 fixes](/images/perceptron-4-learning-run.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*Simulated: 200 pretend mangoes and a real perceptron run. Fixes 6 and 9 (gold) made the count go up before it fell to zero.*

## Was that luck? No, it was a promise

A **theorem** (a statement proven true in every case, not only the cases we tried) says the machine had to stop. Albert Novikoff wrote the clean proof in 1962. Two numbers decide everything:

- The **margin**, written γ (the Greek letter gamma), is the width of the empty road between the two crowds.
- The **radius**, written R, is the size of the smallest circle that holds every mango.

The promise: at most (R ÷ γ)² fixes. In our crate γ is about 0.25 and R is about 2.6, so the promise is 112 fixes. The machine used 12.

Why can it never run past 112? Two facts about the perfect arrow, the one that splits the crowds.

**Fact one: a staircase.** Every fix turns our arrow toward the perfect one by at least γ. Call this "alignment": how much two arrows point the same way. After k fixes it is at least k × γ. Every step is the same height.

**Fact two: a flattening hill.** Every fix also lengthens our arrow, but only a little. A fix happens only when the arrow is wrong, and then the arrow and the mango meet at a right angle or wider. Pythagoras says the squared length grows by at most R². After k fixes the length is at most R × √k, a hill that keeps flattening.

Now squeeze. An arrow can never be better aligned than it is long, so the staircase can never climb above the hill.

> A staircase always overtakes a hill that flattens.

They meet at k = (R ÷ γ)². Past that point the rule would break, so the fixes must stop before it. I checked both facts on our run, at every one of the 12 fixes. Both held every time.

![Two charts. The left shows alignment growing at least like k times gamma and length growing at most like R times the square root of k, with the real 12 fixes between them. The right shows the two curves crossing at about 112 mistakes](/images/perceptron-5-the-squeeze.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*Exact curves, real dots. On the right, the staircase and the hill cross at k ≈ 112, and our machine stopped at 12.*

## See it move

A line overtaking a curve is hard to feel on a still page. So I animated the whole story in Manim, a free Python tool that draws maths as moving pictures.

<https://youtu.be/74rzz2-vwxg>

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:100%;"><iframe src="https://www.youtube.com/embed/74rzz2-vwxg" title="Animation of the perceptron learning from its mistakes" loading="lazy" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe></div>

## When one arrow is not enough

The promise has fine print.

**First, a perfect arrow must exist.** Take four points: two "yes" points on one diagonal and two "no" points on the other. This famous pattern is called **XOR**. No single line splits it, and the best a line can do is 3 of the 4 points right. Let the perceptron try anyway and its arrow keeps falling back to zero. The theorem promised nothing here, because its first condition failed.

In 1969, Marvin Minsky and Seymour Papert published a book, *Perceptrons*, that spelled out limits like this. Many retellings say it cooled interest in the idea for years. Historians still argue about how much.

**Second, it stops at the first arrow that works, not the one with the widest road.** Finding the widest road is the idea behind another famous method, the support vector machine.

**The way out is layers.** Use two perceptrons, each drawing one line. Together they cut a strip, with one diagonal pair inside it and the other pair outside. A third perceptron reads both answers: "inside the strip?" Stack perceptrons in layers like this, and you have a neural network.

![Three panels. One line gets only 3 of the 4 XOR points right. Two lines make a strip that gets all 4 right. A small network shows a third perceptron combining the two lines](/images/perceptron-6-limits-and-layers.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*Exact geometry, not a simulation. One arrow gets stuck on XOR. Two arrows and a third to read them do not.*

## Back to Hamza

Hamza never needed a teacher who knew the perfect arrow. He needed a crate, one rule, and a theorem that promised the lessons would end. Guess. Check. Fix only what was wrong. Today's networks are far bigger and learn with a smarter rule, but they belong to the same family of idea.

The 1958 headline promised a machine that would walk and talk. What it got was a machine that could say, "I was wrong, let me fix that." That turned out to be the part worth keeping.

## Words used in this post

- **Perceptron:** a tiny switch that weighs clues and answers yes or no.
- **Weight:** how much you trust one clue.
- **Bias:** built-in strictness that slides the fence sideways.
- **Margin (γ):** the width of the empty road between the two crowds.
- **Radius (R):** the size of the smallest circle that holds every point.
- **Theorem:** a statement proven true in every case.
- **XOR:** a famous pattern of four points that no single line can split.
- **Neural network:** many small learning units stacked in layers.
- **Simulation:** a computer acting out a real experiment.

## Want a picture like this for your own idea?

If you teach machine learning, you know the trouble: a slide cannot show an arrow swinging toward a mango. I can turn exactly this kind of idea into a clear Manim animation in the PlotLab style, like the ones I made for Stanford's [Probability for AI playlist](https://www.youtube.com/playlist?list=PLUR1g6hiXfoQ). Tell me the idea, who will watch, and where it will be shown through my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page, and we can take it from there.

## About the author

I'm Sohaib Hasan. I have 9+ years of teaching experience in advanced mathematics and statistics, and I was a section leader for Stanford's Probability for AI course, selected out of more than 2,700 participants from over 70 countries to teach students from around the world. After each class, I explained the same ideas again through Manim animations, and I'm glad that Stanford professors and fellow section leaders appreciated them.

I share these animations on my YouTube channel, [PlotLab Algorithms](https://www.youtube.com/@PlotLabAlgorithms), where I teach data science, machine learning, cryptography, math, DSA and statistics visually, in the style made popular by 3Blue1Brown. Shorter clips live on [Facebook](https://web.facebook.com/plotlab1/reels/) (85K+ followers) and [Instagram](https://www.instagram.com/plotlab01/) (15K+ followers).

**Want an animation like this for your own work?** If you have a project, a research article, a thesis defense, a YouTube video, or any idea that is hard to explain with slides alone, I can turn it into a clear, professional animation. Reach out through my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page and tell me what you are working on. If you would rather learn to build animations yourself, start with my [Manim CE Beginner's Handbook](https://plotlab1.gumroad.com/l/manim_guide_handbook). And I'd like to hear what you think of this post, drop a comment.
