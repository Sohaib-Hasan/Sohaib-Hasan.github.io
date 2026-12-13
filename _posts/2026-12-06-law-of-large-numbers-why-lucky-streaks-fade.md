---
layout: post
title: "Why a Lucky Streak Fades: The Law of Large Numbers, Explained"
thumbnail: /images/blog/Blog-dec6.jpg
---

Imagine a student named Bilal tossing a coin ten times. Heads, heads, heads, heads, heads, heads, heads, tails, tails, heads. Eight heads out of ten. He holds up the coin and says, "This coin is rigged!"

Is he right? By the end of this post you will know why the answer is almost certainly no, why his lucky streak is already on its way out, and the one common mistake about luck that has cost real people real money.

![Ten coins in a row showing seven heads, two tails and one more head, with a student saying that the coin is rigged](/images/lln-1-ten-tosses.webp){: width="1440" height="810" loading="lazy" decoding="async"}
*Bilal's ten tosses. Gold coins are heads, blue coins are tails.*

A quick honesty note. Bilal is made up, and so is his coin. I asked a computer to toss a fair coin (one where heads and tails are equally likely) and I kept a run that happened to start with eight heads in ten tosses. That is a form of pretending called a simulation: a computer acting out a real experiment so we can watch it many times.

## Is the coin really rigged?

Not yet. Ten tosses can fall in 1,024 different patterns, because each toss has two outcomes and 2 × 2 × 2 and so on, ten times, makes 1,024. Of those 1,024 patterns, exactly 56 have eight or more heads. That is 56 out of 1,024, or about 5.5%.

In plainer words, a fair coin gives a start like Bilal's about **1 time in 18**. Rare, but if eighteen students each tossed a coin ten times, you would expect about one of them to shout "rigged!"

So ten tosses are simply too few to judge anything. When the crowd is small, luck is loud. The real question is what happens when Bilal keeps going.

## Keep tossing and watch luck get quieter

I let the computer keep tossing the same coin, 100,000 tosses in all. After every toss I wrote down one number: the **share of heads so far**. That is just the number of heads divided by the number of tosses, shown as a percentage. Here is what it did.

- After 10 tosses: 8 heads, so 80%.
- After 100 tosses: 54 heads, so 54%.
- After 1,000 tosses: 525 heads, so 52.5%.
- After 10,000 tosses: 4,948 heads, so 49.48%.
- After 100,000 tosses: 50,057 heads, so 50.057%.

The wild 80% melted into something very close to 50%, and nobody had to fix the coin. Here is the same story as a picture.

![Chart of one coin tossed 100,000 times: a gold line starts at 80 percent and settles near 50 percent, inside a blue funnel that narrows as the number of tosses grows](/images/lln-2-funnel-of-luck.webp){: width="1440" height="1008" loading="lazy" decoding="async"}
*The gold line is the share of heads. The blue funnel is the normal range for a fair coin. It narrows as the tosses pile up.*

This settling has a name: the **Law of Large Numbers**. In plain words, it says that when you repeat the same random thing many times, the average result settles close to the true long-run chance. "Random" means you cannot predict a single result, like one coin toss. "Large numbers" means many repeats. The "true long-run chance" is called the probability: for a fair coin, 50% for heads.

The first version of this law was published in 1713, in a book by the Swiss mathematician Jacob Bernoulli, eight years after he died. He called it his "golden theorem" and said he had worked on it for twenty years.

## The funnel of luck

Look at the blue funnel again. It shows where about 19 out of 20 fair coins sit after any chosen number of tosses. Its width follows a simple rule: about 98 divided by the square root of the number of tosses. (The square root of a number is the number that gives it back when multiplied by itself. The square root of 100 is 10, because 10 × 10 = 100. The 98 comes from some tidy maths I will skip here.)

The width is measured in **percentage points**. One point means one percent of all the tosses. Here is how the funnel narrows around 50%.

- After 10 tosses: about plus or minus 31 points.
- After 100 tosses: about plus or minus 10 points.
- After 1,000 tosses: about plus or minus 3 points.
- After 10,000 tosses: about plus or minus 1 point.
- After 100,000 tosses: about plus or minus 0.3 points.

Notice the pattern. Quiet comes slowly. To make the funnel half as wide, you need four times as many tosses. And Bilal's 80% sat just inside the edge of the funnel at ten tosses. His coin was behaving like a perfectly normal fair coin.

## Try it yourself

Do not take my word for it. Here is a coin that starts with the same eight heads in ten tosses. Press the buttons and watch the gold line fall into the funnel. Press "Start again" to try another run, or "Fresh coin" to begin with no head start at all.

<style>
.tl{margin:2.2rem 0;padding:1.15rem 1.15rem 1.25rem;border:1px solid var(--line);border-radius:var(--r);background:linear-gradient(180deg,rgba(243,238,226,.05),rgba(243,238,226,.018));color:var(--chalk-dim);font-size:1rem;line-height:1.5}
.tl-title{font:400 1.12rem/1.2 var(--f-caps);text-transform:lowercase;letter-spacing:.07em;color:var(--ink);margin-bottom:.2rem}
.tl-sub{font-size:.93rem;color:var(--chalk-faint);margin-bottom:.85rem}
.tl canvas{display:block;width:100%;border-radius:8px;background:var(--bg-deep);border:1px solid var(--line)}
.tl-row{display:flex;flex-wrap:wrap;gap:.55rem;margin-top:.95rem}
.tl button{min-height:44px;padding:.65rem .9rem;border:1px solid var(--line-strong);border-radius:7px;background:transparent;color:var(--chalk);font:500 .9rem/1 var(--f-body);cursor:pointer;transition:border-color .2s,color .2s,background-color .2s}
.tl button:hover{border-color:var(--gold);color:var(--gold)}
.tl button.go{border-color:var(--gold);background:linear-gradient(180deg,var(--gold-hi),var(--gold));color:#1a1405}
.tl button.go:hover{color:#1a1405;filter:brightness(1.06)}
.tl button:disabled{opacity:.45;cursor:default}
.tl-read{min-height:5.6em;margin-top:.95rem;font-size:.97rem;color:var(--chalk-dim)}
.tl-read b{color:var(--chalk);font-weight:600}
</style>
<div class="tl" id="tl">
<div class="tl-title">Toss the coin yourself</div>
<div class="tl-sub">This coin is fair, but its first ten tosses are fixed at 8 heads, just like Bilal's. Every toss after that is random. Press a button and watch the gold line.</div>
<canvas id="tl-cv" role="img" aria-label="A chart of the share of heads against the number of tosses, on a scale that grows ten times at each step. A gold line starts at 80 percent and moves toward 50 percent as you add tosses, inside a funnel that narrows."></canvas>
<div class="tl-row"><button type="button" data-add="10">+10 tosses</button><button type="button" data-add="100">+100</button><button type="button" data-add="1000">+1,000</button><button type="button" class="go" data-add="10000">+10,000</button><button type="button" id="tl-reset">Start again</button><button type="button" id="tl-fresh">Fresh coin</button></div>
<div class="tl-read" id="tl-read" role="status" aria-live="polite"></div>
</div>
<script>
(function(){
  var cv=document.getElementById('tl-cv');
  if(!cv||!cv.getContext)return;
  var box=document.getElementById('tl'),read=document.getElementById('tl-read'),ctx=cv.getContext('2d');
  var adds=box.querySelectorAll('button[data-add]'),MAX=100000,OPEN=[1,1,1,1,1,1,1,0,0,1];
  var cum=new Uint32Array(MAX+1),n=0,W=0,H=0;
  var css=getComputedStyle(document.documentElement);
  function tok(k,d){return (css.getPropertyValue(k)||'').trim()||d;}
  var GOLD=tok('--gold','#ecb44e'),BLUE=tok('--blue','#58c4dd'),DIM=tok('--chalk-faint','#97a89d'),LINE=tok('--line-strong','rgba(243,238,226,.22)'),CHALK=tok('--chalk','#f3eee2'),FONT=getComputedStyle(box).fontFamily;
  var L=44,R=14,T=12,B=30;
  function start(rigged){
    var i;n=0;cum[0]=0;
    if(rigged){for(i=0;i<OPEN.length;i++){cum[i+1]=cum[i]+OPEN[i];}n=OPEN.length;}
  }
  function toss(k){
    var i,room=MAX-n;if(k>room)k=room;
    for(i=0;i<k;i++){cum[n+1]=cum[n]+(Math.random()<0.5?1:0);n++;}
  }
  function fmt(x){return Math.round(x).toString().replace(/\B(?=(\d{3})+(?!\d))/g,',');}
  function size(){
    var d=window.devicePixelRatio||1;
    W=Math.round(cv.getBoundingClientRect().width)||320;
    H=Math.max(240,Math.round(W*.58));
    cv.style.height=H+'px';cv.width=Math.round(W*d);cv.height=Math.round(H*d);ctx.setTransform(d,0,0,d,0,0);
  }
  function px(k){return L+Math.log(Math.max(k,1))/Math.LN10/5*(W-L-R);}
  function py(p){return T+(100-p)/100*(H-T-B);}
  function draw(){
    var i,k,lg,last=0,band=[],p;
    ctx.clearRect(0,0,W,H);
    ctx.font='12px '+FONT;ctx.textAlign='right';ctx.textBaseline='middle';
    var ys=[0,25,50,75,100];
    for(i=0;i<ys.length;i++){
      ctx.strokeStyle=ys[i]===50?LINE:'rgba(243,238,226,.07)';ctx.lineWidth=1;
      ctx.setLineDash(ys[i]===50?[5,4]:[]);
      ctx.beginPath();ctx.moveTo(L,py(ys[i])+.5);ctx.lineTo(W-R,py(ys[i])+.5);ctx.stroke();
      ctx.fillStyle=DIM;ctx.fillText(ys[i]+'%',L-6,py(ys[i]));
    }
    ctx.setLineDash([]);
    ctx.textAlign='center';ctx.textBaseline='top';
    var xs=[1,10,100,1000,10000,100000],xl=W<520?['1','10','100','1k','10k','100k']:['1','10','100','1,000','10,000','100,000'];
    for(i=0;i<xs.length;i++){
      ctx.strokeStyle='rgba(243,238,226,.07)';ctx.beginPath();ctx.moveTo(px(xs[i])+.5,T);ctx.lineTo(px(xs[i])+.5,H-B);ctx.stroke();
      ctx.fillStyle=DIM;ctx.fillText(xl[i],Math.min(Math.max(px(xs[i]),L+6),W-R-14),H-B+8);
    }
    ctx.beginPath();
    for(lg=0;lg<=5.0001;lg+=.05){k=Math.pow(10,lg);p=Math.min(100,50+98/Math.sqrt(k));if(lg===0)ctx.moveTo(px(k),py(p));else ctx.lineTo(px(k),py(p));}
    for(lg=5;lg>=-.0001;lg-=.05){k=Math.pow(10,lg);p=Math.max(0,50-98/Math.sqrt(k));ctx.lineTo(px(k),py(p));}
    ctx.closePath();ctx.fillStyle='rgba(88,196,221,.16)';ctx.fill();
    ctx.strokeStyle='rgba(88,196,221,.75)';ctx.lineWidth=1.2;
    ctx.beginPath();for(lg=0;lg<=5.0001;lg+=.05){k=Math.pow(10,lg);p=Math.min(100,50+98/Math.sqrt(k));if(lg===0)ctx.moveTo(px(k),py(p));else ctx.lineTo(px(k),py(p));}ctx.stroke();
    ctx.beginPath();for(lg=0;lg<=5.0001;lg+=.05){k=Math.pow(10,lg);p=Math.max(0,50-98/Math.sqrt(k));if(lg===0)ctx.moveTo(px(k),py(p));else ctx.lineTo(px(k),py(p));}ctx.stroke();
    if(n<1)return;
    ctx.strokeStyle=GOLD;ctx.lineWidth=2.2;ctx.lineJoin='round';ctx.beginPath();
    for(k=1;k<=n;k++){
      if(k>150){lg=Math.floor(Math.log(k)/Math.LN10*60);if(lg===last&&k!==n)continue;last=lg;}
      p=100*cum[k]/k;if(k===1)ctx.moveTo(px(k),py(p));else ctx.lineTo(px(k),py(p));
    }
    ctx.stroke();
    p=100*cum[n]/n;
    ctx.beginPath();ctx.arc(px(n),py(p),6,0,6.2832);ctx.fillStyle=GOLD;ctx.fill();ctx.strokeStyle='#0a1310';ctx.lineWidth=2;ctx.stroke();
  }
  function note(){
    if(n<1)return 'Press a button to start tossing.';
    if(n<30)return 'With so few tosses, luck is still loud. Keep going.';
    if(n<300)return 'The wild swings are already calming down.';
    if(n<3000)return 'Now the line hugs 50%, but it still wobbles a little.';
    if(n<30000)return 'The funnel is thin now. Big swings have almost disappeared.';
    return 'The funnel is a needle. The share of heads sits very close to 50%.';
  }
  function say(){
    if(n<1){read.innerHTML='No tosses yet. '+note();return;}
    var h=cum[n],p=100*h/n,gap=Math.abs(p-50),s=h-n/2,d=n<100?1:n<1000?2:n<10000?3:n<100000?3:3,sg=(s<0?'−':'+'),sa=Math.abs(s);
    read.innerHTML='After <b>'+fmt(n)+'</b> tosses there are <b>'+fmt(h)+'</b> heads, or <b>'+p.toFixed(d)+'%</b>. That is <b>'+gap.toFixed(d)+'</b> points from 50%. Counted in heads, the gap is <b>'+sg+(sa%1?sa.toFixed(1):fmt(sa))+'</b>. '+note();
  }
  function refresh(){
    var i;for(i=0;i<adds.length;i++)adds[i].disabled=n>=MAX;
    draw();say();
  }
  for(var b=0;b<adds.length;b++)adds[b].addEventListener('click',function(){toss(+this.getAttribute('data-add'));refresh();});
  document.getElementById('tl-reset').addEventListener('click',function(){start(true);refresh();});
  document.getElementById('tl-fresh').addEventListener('click',function(){start(false);refresh();});
  function resize(){size();draw();}
  if('ResizeObserver' in window)new ResizeObserver(resize).observe(cv);else window.addEventListener('resize',resize);
  start(true);size();refresh();
})();
</script>

If you pressed "+10,000" a few times, you probably saw the line stop wobbling. That is the law at work. It does not need a clever coin or a special trick. It only needs many tosses.

## 300 friends, 300 coins

One coin could be a lucky fluke, so let me show you the same law with a crowd. Picture 300 friends. Each one tosses their own fair coin 10 times and writes down the share of heads. Then they all do it again with 100 tosses, then 1,000, then 10,000.

![Four columns of dots showing the share of heads for 300 coins tossed 10, 100, 1,000 and 10,000 times: the dots spread out widely at 10 tosses and squeeze tightly around 50 percent at 10,000 tosses](/images/lln-3-crowd-of-coins.webp){: width="1440" height="1008" loading="lazy" decoding="async"}
*Each dot is one friend's result. The blue band marks anything within 5 points of 50%, that is, between 45% and 55%.*

Count how many friends land inside the blue band.

- With 10 tosses each, only 22% of the friends land inside. Results run from 10% heads all the way to 90%.
- With 100 tosses each, 69% land inside.
- With 1,000 tosses each, 99% land inside.
- With 10,000 tosses each, all 300 land inside.

Same coins, same fairness. Only the number of tosses changed, and the crowd squeezed together like a closing fist.

## The mistake that costs people money

Here is where most people get tricked. After Bilal's eight heads, it feels like the coin now "owes" us some tails to even things out. That feeling has a name, the **gambler's fallacy**: the belief that after a streak, the opposite result must come soon to balance things.

It is a fallacy because a coin has no memory. Every toss starts fresh, 50% heads and 50% tails. Let me show what actually happens to Bilal's early lead. Out of 1,000 tosses, the first 10 are already done, with 8 heads. The other 990 tosses are fair, so we expect about 495 heads from them. In total that is 8 + 495 = 503 heads, or 50.3%.

So the coin never paid anything back. The 3 extra heads from the opening are still there, on average, forever. They just stopped mattering. Think of one cup of muddy water poured into a swimming pool. The mud is still in the pool, but nobody can see it.

![Chart of the same coin counted in heads instead of percent: the gap between heads and half the tosses is plus 3, plus 4, plus 25, minus 52 and plus 57 at 10, 100, 1,000, 10,000 and 100,000 tosses, wandering inside a widening blue trumpet](/images/lln-4-gap-in-heads.webp){: width="1440" height="1008" loading="lazy" decoding="async"}
*Counted in heads, the gap never closed. It wandered. As a share of all the tosses, it shrank to almost nothing.*

This picture holds the most surprising part of the story. Counted in heads, the gap between "heads" and "half the tosses" did not shrink. For my computer's coin it went +3, +4, +25, then −52, then +57. After 100,000 tosses the coin was 57 heads above a perfectly even split. Yet 57 out of 100,000 is only 0.057 points. The gap did not vanish. It drowned.

That is the key sentence of this whole post: **the law is about the share, not the count.**

The most famous example of people forgetting this happened on August 18, 1913, at the casino in Monte Carlo. The ball on a roulette wheel landed on black 26 times in a row. As the streak grew, gamblers piled their chips onto red, sure that red was "due." Many of them lost huge sums of money. The wheel, just like Bilal's coin, had no memory.

## Where this law quietly runs your world

Once you know the law, you start to see it everywhere. Here are four places, each one a close cousin of the same idea.

- **Insurance.** Nobody can say whether your house will have a fire this year. But a company insuring a huge number of houses can predict fairly well how many fires to expect. That steadiness is what lets it set a fair price.
- **Casinos.** Any single bet is a gamble. Across millions of bets, the small advantage built into the game shows up reliably.
- **Opinion polls.** Asking 1,000 people tells you far more about a country than asking 10, for the same reason that 1,000 tosses beat 10.
- **Artificial intelligence.** A model that gets 8 out of 10 test questions right may just be lucky, like Bilal's coin. Engineers test on thousands of examples so that luck has time to fade.

## How do mathematicians know this? (for those who like the math)

This part is optional. If you are happy with "more tosses, quieter luck," you can skip to the next heading. If you are curious how anyone can be sure, there are two beautiful rules, and neither needs heavy equations.

**Markov's rule.** Picture a tea stall with 100 customers who drink 2 cups each on average. Call a customer a "big spender" if they drink 20 or more cups. How many big spenders can there be at most?

The stall sells 100 × 2 = 200 cups in total. Each big spender uses at least 20 of them. So 10 big spenders would use up all 200 cups, and an 11th would need cups that do not exist. At most 10 of the 100 customers, or 10%, can be big spenders. This simple idea is named after the Russian mathematician Andrey Markov. It works for anything that can never be negative, and it says: the chance of a big value is at most the average divided by that big value. Here, 2 ÷ 20 = 10%.

![Ten gold blocks of 20 cups each make up all 200 cups, with a dashed eleventh block that cannot exist, showing that at most 10 of 100 customers can drink 20 or more cups](/images/lln-5-markov-blocks.webp){: width="1440" height="810" loading="lazy" decoding="async"}
*Markov's rule in one picture: 200 cups can only be split into ten blocks of 20.*

**Chebyshev's rule.** Markov's teacher, Pafnuty Chebyshev, took the idea one step further. His rule asks how far a result can stray from the average, and it uses a number called the **variance**, which measures how spread out the results are. For one coin toss, counting heads as 1 and tails as 0, the variance is 0.25. Add one more word: the tosses must be **independent**, which means one toss does not change the next.

With those two facts, Chebyshev's rule gives a promise for n tosses of a fair coin:

> The chance that the share of heads misses 50% by 5 points or more is at most 0.25 ÷ (n × 0.05 × 0.05), which is the same as 100 ÷ n.

At 1,000 tosses, that promise is 100 ÷ 1,000 = 10%. At 10,000 tosses, it is 1%. And notice what happens as n grows: the promise sinks toward zero. Pick any size of miss you like, even a tiny one, and enough tosses will push the chance below any number you name. That is the Law of Large Numbers, proved.

![Horizontal bars comparing Chebyshev's promise with the exact chance for 100, 1,000 and 10,000 tosses: the promise is 100 percent, 10 percent and 1 percent, while the exact chance is 36.8 percent, 0.17 percent and practically zero](/images/lln-6-promise-vs-truth.webp){: width="1440" height="1008" loading="lazy" decoding="async"}
*Chebyshev's rule is cautious. The real coin does much better than the promise.*

Chebyshev's rule is deliberately careful, because it must work for every kind of random thing, not only coins. At 100 tosses it promises "at most 100%," which says nothing at all. At 1,000 tosses it promises at most 10%, while the exact chance for a fair coin is about 0.17%, or 1 in 580. The promise is safe, never wrong, and the truth sits comfortably underneath it.

## Seeing it move

Rules like these are hard to see on a whiteboard, so I animated them. In my video on the Law of Large Numbers, Markov's and Chebyshev's rules are drawn and moved step by step, the way I teach them in class. I build my animations with Manim, the same animation engine behind 3Blue1Brown's videos.

Watch the full animated explanation on [YouTube](https://www.youtube.com/watch?v=z75a-DgXL7Q).

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:100%;">
<iframe src="https://www.youtube.com/embed/z75a-DgXL7Q" title="The Law of Large Numbers, animated with Manim" loading="lazy" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe>
</div>

## What this law does not promise

To keep this honest, here is what the law cannot do.

- **It cannot predict the next toss.** After 10,000 tosses, the next one is still 50-50.
- **It says nothing about short runs.** In ten tosses, anything can happen, and Bilal's start proves it.
- **It needs fair conditions.** The tosses must be independent and have the same chances each time. A coin that gets bent halfway through breaks the deal.
- **It is slow.** Because the funnel shrinks with a square root, cutting the wobble in half costs four times the effort.

## Back to Bilal

So, was Bilal's coin rigged? No. It was just young. Ten tosses are too few to judge a coin, the same way one rainy day is too few to judge a city's weather.

Luck is loud in small crowds and quiet in large ones. The next time someone shouts "this is rigged!" after ten tosses, smile and say: "Toss it ten thousand more times."

**Words used in this post**

- **Fair coin:** a coin where heads and tails are equally likely on every toss.
- **Simulation:** a computer acting out a real experiment so that we can repeat it many times quickly.
- **Share of heads:** the number of heads divided by the number of tosses, shown as a percentage.
- **Law of Large Numbers:** the rule that when you repeat a random experiment many times, the average result settles close to the true long-run chance.
- **Random:** something whose single result cannot be predicted, like one coin toss.
- **Probability:** the chance of something happening, written as a number or a percentage.
- **Square root:** the number that gives you the original number when multiplied by itself. The square root of 100 is 10.
- **Percentage point:** one percent of all the tosses. Going from 50% to 54% is a move of 4 points.
- **Gambler's fallacy:** the mistaken belief that a streak must soon be balanced out by the opposite result.
- **Markov's rule:** a promise that something that can never be negative can reach a big value only so often, at most the average divided by the big value.
- **Variance:** a number that measures how spread out results are around their average.
- **Independent:** describes tosses where one result does not change the chances of the next.
- **Chebyshev's rule:** a promise about how far results can stray from the average, using the variance.

**Have a probability idea that loses people on a static slide?** The Law of Large Numbers, the Central Limit Theorem and similar ideas are easy to say and hard to picture. I build clear Manim animations like the video above, with every step visible and nothing rushed. If you need one for a thesis defense, a research talk, a course or a YouTube video, send me the idea, who will watch it, and where it will be shown, through my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page, and I will tell you how I would animate it. You can see more of my work on [PlotLab Algorithms](https://www.youtube.com/@PlotLabAlgorithms) on YouTube.

---

**About the author**

I'm Sohaib Hasan. I have 9+ years of teaching experience in advanced mathematics and statistics, and I was a section leader for Stanford's Probability for AI course, selected out of more than 2,700 participants from over 70 countries to teach students from around the world. After each class, I explained the same ideas again through Manim animations, and I'm glad that Stanford professors and fellow section leaders appreciated them.

I share these animations on my YouTube channel, [PlotLab Algorithms](https://www.youtube.com/@PlotLabAlgorithms), where I teach data science, machine learning, cryptography, math, DSA and statistics visually, in the style made popular by 3Blue1Brown. Shorter clips live on [Facebook](https://web.facebook.com/plotlab1/reels/) (85K+ followers) and [Instagram](https://www.instagram.com/plotlab01/) (15K+ followers).

**Want an animation like this for your own work?** If you have a project, a research article, a thesis defense, a YouTube video, or any idea that is hard to explain with slides alone, I can turn it into a clear, professional animation. Reach out through my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page and tell me what you are working on. If you would rather learn to build animations yourself, start with my [Manim CE Beginner's Handbook](https://plotlab1.gumroad.com/l/manim_guide_handbook).
