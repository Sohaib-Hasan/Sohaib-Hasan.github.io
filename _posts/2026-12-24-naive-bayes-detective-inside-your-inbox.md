---
layout: post
title: "The Naive Detective Inside Your Inbox (Naive Bayes)"
thumbnail: /images/blog/Blog-dec24.jpg
---

A new email lands. Before you can blink, a machine must answer one question: junk or not?

It cannot phone the sender. It does not know your friends. All it has are the words inside, and a way of thinking that is more than 260 years old.

On 23 December 1763, a paper was read to the Royal Society, London's famous club of scientists. Its author, a church minister named Thomas Bayes, had died in 1761. His friend Richard Price presented it for him. It opened the door to a quiet question: when new evidence arrives, how much should you change your mind?

![A sealed envelope with a question mark on its seal and a magnifying glass over it, tied by dotted threads to three clue cards reading free, winner and prize](/images/naive-bayes-1-case-file.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*One sealed envelope, three words, and a very old rule.*

A quick honesty note. Inspector Noor, whom you meet now, is made up, and so are her emails and word counts. They are the example numbers from my video. The history is real.

## Case file: the sealed envelope

Noor runs a tiny mail room. She has checked 100 old emails by hand. 20 were junk. 80 were genuine.

A new envelope arrives, still sealed. What is the chance it is junk?

Noor does not say "no idea". She says 20 out of 100, so 20%. This starting guess has a name, the **prior**: what you believe before the new clue.

That is her first rule. Never start from zero. Start from what usually happens.

Then she tears it open and spots one word: **free**.

## One word shrinks the world

Noor digs through her old mail and lights up every email that says "free". Among the 20 junk emails, 12 say it. Among the 80 genuine ones, only 4 do.

Now comes the key move. Her new email says "free", so the 84 old emails without that word stop mattering. Only 16 envelopes are left, and 12 of them were junk.

12 out of 16 is **75%**.

With one word, Noor's suspicion jumped from 20% to 75%. This new belief is called the **posterior**: your guess after the clue.

> A clue does not hand you the answer. It shrinks the world you need to look at.

![On the left, 100 envelopes with 20 junk and 80 genuine, where the 16 that say free glow gold. On the right, only those 16 remain: 12 junk and 4 genuine, so 75 percent junk](/images/naive-bayes-2-shrinking-world.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*Sixteen envelopes become the whole world. Twelve of them are junk.*

## No envelopes allowed

Real life rarely hands you a neat pile to count. Often you only get percentages:

- 20% of mail is junk.
- 60% of junk says "free".
- 5% of genuine mail says "free".

Can Noor still reach 75%? Picture all her mail as one square. Cut a thin strip for junk, 20% of the width. The rest is genuine. Now paint gold wherever the word "free" appears.

The junk gold is 20% × 60% = **12%** of all mail. The genuine gold is 80% × 5% = **4%**. So 16% of all mail says "free". Junk owns 12 of those 16 parts. That is 75% again.

![A square split into a thin junk strip and a wide genuine strip. Gold fills 60 percent of the junk strip and 5 percent of the genuine strip. The two gold blocks join into a bar with 12 junk parts and 4 genuine parts](/images/naive-bayes-3-mail-square.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*Same answer, no counting. Only the gold still matters.*

You just used **Bayes' theorem** (a theorem is a statement proven true). In words:

**posterior = likelihood × prior ÷ evidence**

The **likelihood** is how often junk says "free" (60%). The **prior** is the share of junk (20%). The **evidence** is how often any email says "free" (16%).

And here is a detective's secret: the same clue can mean different things. If only 2% of mail were junk, "free" would mean about a 20% chance of junk. If half of all mail were junk, it would mean about 92%. A wet street in London probably means rain. In a desert, look for a leaking pipe.

## Three clues at once

A real email does not whisper one word. It shouts **free**, **winner** and **prize**.

To be exact, Noor would need to count how often each mix of these words appears. Three words make 8 possible mixes. Ten words make 1,024. Thirty make more than a billion. No inbox is big enough.

So she takes a shortcut. She pretends that, inside junk mail, each word shows up on its own and ignores the others. She does the same for genuine mail.

This is called **conditional independence**: once you know the group, one word tells you nothing about another. It is a rather trusting thing to believe, and naive means just that. So the method is called **naive Bayes**.

Now each side needs only simple counting:

- "winner" appears in 40% of junk and 5% of genuine mail.
- "prize" appears in 50% of junk and 10% of genuine mail.

Then the two sides race. Each starts at its prior and multiplies by one rate for each word.

- Junk: 0.2 × 0.6 × 0.4 × 0.5 = **0.024**
- Genuine: 0.8 × 0.05 × 0.05 × 0.1 = **0.0002**

Junk's score is 120 times bigger. Share the total between them, and junk takes about **99.2%**.

![Four dials showing the chance of junk climbing from 20 percent before opening, to 75 percent after the word free, 96 percent after winner and 99.2 percent after prize](/images/naive-bayes-4-suspicion-meter.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*20%, then 75%, then 96%, then 99.2%. Each word pushes the needle.*

On its own, each word says 75%, 67% or 56% junk. Not one of them could close the case. Together, they are very sure.

## The flaw: a rumour told three times

The shortcut has a price. In real mail, "winner" and "prize" often travel together. Noor counts them as two witnesses, but they may be one story told twice.

Push this to the extreme. Count only the word "winner" and you get 67% junk. Count that same word twice, as if it were new, and you get 94%. Count it three times and you get 99%.

Nothing new was learned. The machine heard one rumour again and again, and grew more sure.

![One person saying winner three times, beside three bars showing how sure the machine gets: 67 percent once, 94 percent twice and 99 percent three times](/images/naive-bayes-5-rumour-repeated.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*Not a new clue, only an echo.*

So handle the percentage with care. Yet the verdict can still be right. In 1997, Pedro Domingos and Michael Pazzani showed that naive Bayes can pick the best answer even when its assumption is badly wrong. To choose a winner, the scores only need to land in the right order.

## The witness who vetoes everything

Now an email arrives with four words: free, winner, prize and **meeting**.

In Noor's 20 junk emails, "meeting" never appeared. So its junk rate is 0 out of 20. Anything multiplied by zero is zero. One silent witness cancels all the others.

That is too harsh. Never having seen something does not prove it cannot happen. So in each group, Noor imagines two extra emails: one with the word and one without. Now 0 out of 20 becomes 1 out of 22.

This fix is called **Laplace smoothing**, after the French mathematician Pierre-Simon Laplace.

She applies it to all four words and runs the race again. Junk scores about 0.0011. Genuine scores about 0.0001. The verdict is **92% junk**. "Meeting" spoke for the defence and lowered the suspicion, but it could not clear the email alone.

![Two multiplication chains. With raw counts, the word meeting gives 0 out of 20 and junk is vetoed at 0 percent. With one pretend email with the word and one without, the chain gives about 0.0011 and junk takes 92 percent](/images/naive-bayes-6-zero-veto.webp){: width="1600" height="900" loading="lazy" decoding="async"}
*One zero vetoes the case. Two pretend emails lift the veto.*

One last trick is for computers. A real email can have hundreds of words, and multiplying hundreds of small numbers breaks things. Multiply 0.05 by itself 249 times, and Python (a popular programming language) stores exactly zero. So we add **logarithms** instead (numbers that turn multiplying into adding). The same side still wins.

## Watch Noor solve the case

A needle climbing and a square splitting are hard to feel on a still page. So I animated the whole case in Manim, a free tool that draws maths as moving pictures.

<https://www.youtube.com/watch?v=ICtEVm8BOtE>

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:100%;"><iframe src="https://www.youtube.com/embed/ICtEVm8BOtE" title="Animation of Naive Bayes deciding whether an email is junk" loading="lazy" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe></div>

## What this detective cannot do

- It ignores word order. "Dog bites man" and "man bites dog" look the same to it.
- It learns from the past. A new junk trick can slip through.
- Its percentages can sound far too sure.

Still, it is a fast, simple first try for sorting text, and junk mail is its famous case. In 1998, Mehran Sahami and three colleagues studied a Bayesian junk filter. In 2002, programmer Paul Graham reported that his own Bayes-based filter missed fewer than 5 in 1,000 spam emails in his mail, and blocked no good ones. Today's filters use many more signals.

## Back to Inspector Noor

Noor never had the full picture. She had a starting guess, honest counting and one naive shortcut. That was enough to close the case.

Maybe this is the real gift of Bayes. You do not need to know everything to be sensible. Start with what usually happens. Listen to the clues. Then change your mind, by the right amount.

## Words used in this post

- **Prior:** your belief before a new clue.
- **Likelihood:** how often the clue appears inside one group.
- **Evidence:** how often the clue appears overall.
- **Posterior:** your belief after the clue.
- **Bayes' theorem:** the rule that turns the first three into the fourth.
- **Naive Bayes:** Bayes' theorem plus the shortcut that clues do not affect each other inside a group.
- **Laplace smoothing:** adding pretend counts so nothing is stuck at zero.
- **Logarithm:** a number that turns multiplying into adding.

## Can your idea move like this?

A slide struggles to show a belief changing. If your class, paper or video has an idea like that, I can build it as a clear Manim animation in the PlotLab style. You can see my work for Stanford's course in this [Probability for AI playlist](https://www.youtube.com/playlist?list=PLUR1g6hiXfoQ). Tell me the idea, who will watch it and where you will show it, on my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page.

## About the author

I'm Sohaib Hasan. I have 9+ years of teaching experience in advanced mathematics and statistics, and I was a section leader for Stanford's Probability for AI course, selected out of more than 2,700 participants from over 70 countries to teach students from around the world. After each class, I explained the same ideas again through Manim animations, and I'm glad that Stanford professors and fellow section leaders appreciated them.

I share these animations on my YouTube channel, [PlotLab Algorithms](https://www.youtube.com/@PlotLabAlgorithms), where I teach data science, machine learning, cryptography, math, DSA and statistics visually, in the style made popular by 3Blue1Brown. Shorter clips live on [Facebook](https://web.facebook.com/plotlab1/reels/) (85K+ followers) and [Instagram](https://www.instagram.com/plotlab01/) (15K+ followers).

**Want an animation like this for your own work?** If you have a project, a research article, a thesis defense, a YouTube video, or any idea that is hard to explain with slides alone, I can turn it into a clear, professional animation. Reach out through my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page and tell me what you are working on. If you would rather learn to build animations yourself, start with my [Manim CE Beginner's Handbook](https://plotlab1.gumroad.com/l/manim_guide_handbook). And I'd like to hear what you think of this post: leave a comment under the video.
