---
layout: post
title: "Why the Bell Curve Is Everywhere: The Central Limit Theorem"
thumbnail: /images/blog/Blog-dec10.jpg
---

Picture a wooden board covered in rows of pegs. A student named Hira drops a ball in at the top. At every peg, the ball bounces left or right, purely by chance. Where will it land? Nobody on earth can say.

Now she drops 1,000 balls. They pile up in a smooth hill, tall in the middle and thin at both ends. She clears the board and tries again. The same hill appears.

How can a thousand unpredictable balls make something so predictable? By the end of this post you will know why, and you will use the idea to work out one real chance.

![A triangle of pegs with one golden ball bouncing down it, above a pile of 1,000 balls that forms a bell-shaped hill](/images/clt-1-bean-machine.webp){: width="1440" height="1316" loading="lazy" decoding="async"}
*One golden ball takes a random path. A thousand balls form the same hill every time.*

A quick honesty note. Hira is made up, and so is this board. A computer dropped 1,000 pretend balls through 10 rows of pegs. That is called a **simulation**: a computer acting out a real experiment. Real boards like this are called Galton boards, after the scientist Francis Galton, who invented one to show exactly this idea.

Here is a board you can run yourself. Drop a few balls, then a thousand, and watch which slots win.

<style>
.gb{margin:2.2rem 0;padding:1.15rem 1.15rem 1.25rem;border:1px solid var(--line);border-radius:var(--r);background:linear-gradient(180deg,rgba(243,238,226,.05),rgba(243,238,226,.018));color:var(--chalk-dim);font-size:1rem;line-height:1.5}
.gb-title{font:400 1.12rem/1.2 var(--f-caps);text-transform:lowercase;letter-spacing:.07em;color:var(--ink);margin-bottom:.2rem}
.gb-sub{font-size:.93rem;color:var(--chalk-faint);margin-bottom:.85rem}
.gb canvas{display:block;width:100%;border-radius:8px;background:var(--bg-deep);border:1px solid var(--line)}
.gb-row{display:flex;flex-wrap:wrap;gap:.55rem;margin-top:.95rem}
.gb button{min-height:44px;padding:.65rem .9rem;border:1px solid var(--line-strong);border-radius:7px;background:transparent;color:var(--chalk);font:500 .9rem/1 var(--f-body);cursor:pointer;transition:border-color .2s,color .2s,background-color .2s}
.gb button:hover{border-color:var(--gold);color:var(--gold)}
.gb button.go{border-color:var(--gold);background:linear-gradient(180deg,var(--gold-hi),var(--gold));color:#1a1405}
.gb button.go:hover{color:#1a1405;filter:brightness(1.06)}
.gb button[aria-pressed="true"]{border-color:var(--blue);color:var(--blue);background:rgba(88,196,221,.1)}
.gb-read{min-height:6.2em;margin-top:.95rem;font-size:.97rem;color:var(--chalk-dim)}
.gb-read b{color:var(--chalk);font-weight:600}
</style>
<div class="gb" id="gb">
<div class="gb-title">Drop the balls yourself</div>
<div class="gb-sub">A pretend board with 10 rows of pegs. At every peg a ball goes left or right, with equal chance. Slots are numbered 0 to 10.</div>
<canvas id="gb-cv" role="img" aria-label="A board of pegs above eleven numbered slots. Balls fall through the pegs, bouncing left or right at random, and pile up into a hill that is tallest in the middle slots."></canvas>
<div class="gb-row"><button type="button" data-n="1">Drop 1 ball</button><button type="button" data-n="100">Drop 100</button><button type="button" class="go" data-n="1000">Drop 1,000</button><button type="button" id="gb-exp" aria-pressed="false">Expected pile</button><button type="button" id="gb-clear">Clear board</button></div>
<div class="gb-read" id="gb-read" role="status" aria-live="polite"></div>
</div>
<script>
(function(){
  var cv=document.getElementById('gb-cv');
  if(!cv||!cv.getContext)return;
  var box=document.getElementById('gb'),read=document.getElementById('gb-read'),ctx=cv.getContext('2d');
  var ROWS=10,SL=ROWS+1,BIN=[1,10,45,120,210,252,210,120,45,10,1],DEN=1024,TOP=16;
  var counts=[],total=0,queue=0,rate=1,balls=[],showExp=false,raf=0,last=0,W=0,H=0,sw=0,rh=0,pegBot=0,pileBot=0,br=3;
  var css=getComputedStyle(document.documentElement);
  function tok(k,d){return (css.getPropertyValue(k)||'').trim()||d;}
  var GOLD=tok('--gold','#ecb44e'),BLUE=tok('--blue','#58c4dd'),DIM=tok('--chalk-faint','#97a89d'),FONT=getComputedStyle(box).fontFamily;
  var still=window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches;
  function reset(){var i;counts=[];for(i=0;i<SL;i++)counts.push(0);total=0;queue=0;rate=1;balls=[];}
  function fmt(x){return Math.round(x).toString().replace(/\B(?=(\d{3})+(?!\d))/g,',');}
  function size(){
    var d=window.devicePixelRatio||1;
    W=Math.round(cv.getBoundingClientRect().width)||320;
    H=Math.max(300,Math.round(W*.92));
    cv.style.height=H+'px';cv.width=Math.round(W*d);cv.height=Math.round(H*d);ctx.setTransform(d,0,0,d,0,0);
    sw=(W-24)/SL;pegBot=TOP+Math.round(H*.5);rh=(pegBot-TOP)/(ROWS+1);pileBot=H-24;br=Math.min(5,Math.max(3,sw*.1));
  }
  function sx(k,r){return W/2+(k-r/2)*sw;}
  function maxv(){var m=8,i,e=total*BIN[5]/DEN;for(i=0;i<SL;i++){if(counts[i]>m)m=counts[i];}if(showExp&&e>m)m=e;return m;}
  function bx(k,n){return n===0?W/2:n<=ROWS?sx(k[n-1],n-1):sx(k[ROWS],ROWS);}
  function by(k,n,m,ph){return n<=ROWS?TOP+n*rh:pileBot-counts[k[ROWS]]/m*ph-br;}
  function draw(){
    var i,j,x,h,b,t,f,n,m=maxv(),ph=pileBot-pegBot-16;
    ctx.clearRect(0,0,W,H);
    ctx.fillStyle='rgba(243,238,226,.45)';
    for(i=0;i<ROWS;i++){for(j=0;j<=i;j++){ctx.beginPath();ctx.arc(sx(j,i),TOP+(i+1)*rh,2.6,0,6.2832);ctx.fill();}}
    ctx.strokeStyle='rgba(243,238,226,.14)';ctx.lineWidth=1;ctx.beginPath();
    for(i=0;i<=SL;i++){x=Math.round(W/2+(i-SL/2)*sw)+.5;ctx.moveTo(x,pegBot+8);ctx.lineTo(x,pileBot);}
    ctx.moveTo(W/2-SL/2*sw,pileBot+.5);ctx.lineTo(W/2+SL/2*sw,pileBot+.5);ctx.stroke();
    ctx.font='12px '+FONT;ctx.textAlign='center';
    for(i=0;i<SL;i++){
      x=sx(i,ROWS);h=counts[i]/m*ph;
      ctx.textBaseline='top';ctx.fillStyle=DIM;ctx.fillText(i,x,pileBot+6);
      if(h>0){
        ctx.fillStyle='rgba(236,180,78,.88)';ctx.fillRect(x-sw*.4,pileBot-h,sw*.8,h);
        if(sw>34){ctx.textBaseline='bottom';ctx.fillStyle=DIM;ctx.fillText(counts[i],x,pileBot-h-3);}
      }
    }
    if(showExp&&total){
      ctx.strokeStyle=BLUE;ctx.fillStyle=BLUE;ctx.lineWidth=2;ctx.setLineDash([5,4]);ctx.beginPath();
      for(i=0;i<SL;i++){h=total*BIN[i]/DEN/m*ph;if(i)ctx.lineTo(sx(i,ROWS),pileBot-h);else ctx.moveTo(sx(i,ROWS),pileBot-h);}
      ctx.stroke();ctx.setLineDash([]);
      for(i=0;i<SL;i++){h=total*BIN[i]/DEN/m*ph;ctx.beginPath();ctx.arc(sx(i,ROWS),pileBot-h,3,0,6.2832);ctx.fill();}
    }
    ctx.fillStyle=GOLD;
    for(j=0;j<balls.length;j++){
      b=balls[j];t=b.t;n=Math.floor(t);f=t-n;
      x=bx(b.k,n)+(bx(b.k,n+1)-bx(b.k,n))*(f*f*(3-2*f));
      h=by(b.k,n,m,ph);h+=(by(b.k,n+1,m,ph)-h)*f-Math.sin(Math.PI*f)*rh*.22;
      ctx.beginPath();ctx.arc(x,h,br,0,6.2832);ctx.fill();
    }
  }
  function say(){
    if(!total){read.textContent='No balls yet. Press a button to drop some.';return;}
    read.innerHTML='<b>'+fmt(total)+'</b> balls dropped. The middle slot (5) holds <b>'+fmt(counts[5])+'</b> of them, or <b>'+(100*counts[5]/total).toFixed(1)+'%</b>. The two end slots (0 and 10) together hold <b>'+fmt(counts[0]+counts[10])+'</b>. A fair board is expected to put about 24.6% of the balls in the middle slot and about 0.2% in the two end slots.'+(showExp?' The blue dashed line is the pile a fair board is expected to make.':'');
  }
  function path(){var k=[0],s;for(s=0;s<ROWS;s++)k.push(k[s]+(Math.random()<.5?1:0));return k;}
  function frame(now){
    raf=0;
    var dt=last?Math.min(48,now-last)/16.7:1,q=Math.min(queue,rate),i,b;last=now;
    for(i=0;i<q;i++)balls.push({t:0,k:path()});
    queue-=q;
    for(i=balls.length-1;i>=0;i--){b=balls[i];b.t+=.2*dt;if(b.t>=ROWS+1){counts[b.k[ROWS]]++;total++;balls.splice(i,1);}}
    draw();
    if(queue>0||balls.length){raf=requestAnimationFrame(frame);}else{last=0;rate=1;say();}
  }
  function drop(n){
    var i,k;
    if(still){for(i=0;i<n;i++){k=path();counts[k[ROWS]]++;total++;}draw();say();return;}
    queue+=n;rate=Math.max(rate,Math.ceil(queue/80));
    if(!raf)raf=requestAnimationFrame(frame);
  }
  var btns=box.querySelectorAll('button[data-n]'),b;
  for(b=0;b<btns.length;b++)btns[b].addEventListener('click',function(){drop(+this.getAttribute('data-n'));});
  document.getElementById('gb-exp').addEventListener('click',function(){showExp=!showExp;this.setAttribute('aria-pressed',showExp?'true':'false');draw();say();});
  document.getElementById('gb-clear').addEventListener('click',function(){if(raf){cancelAnimationFrame(raf);raf=0;}last=0;reset();draw();say();});
  function resize(){size();draw();}
  if('ResizeObserver' in window)new ResizeObserver(resize).observe(cv);else window.addEventListener('resize',resize);
  reset();size();draw();say();
})();
</script>

The hill has a name: the **bell curve**, which mathematicians call the normal distribution. The rule that explains why it keeps appearing is the **Central Limit Theorem**. Do not worry about the name. We only need dice and a lopsided machine.

## Why do the middle slots win?

Start smaller than the board. Roll one die, and each number from 1 to 6 is equally likely. The picture is flat.

Now roll two dice and add them. Totals are no longer equal. A total of 7 can happen six ways (1+6, 2+5, 3+4 and their reverses), but a total of 2 happens only one way (1+1). The picture becomes a triangle.

Roll ten dice. There are 6 × 6 × 6 and so on, ten times, which is 60,466,176 possible outcomes. A total of 10 happens exactly one way: every die shows a 1. The middle total, 35, happens 4,395,456 ways. The picture is a bell.

The middle simply has more routes. The board works the same way: a ball can reach the middle slot by many mixtures of lefts and rights, and the edge slots by almost none.

![Three charts of dice totals: one die is flat, two dice form a triangle, ten dice form a bell](/images/clt-2-dice-to-bell.webp){: width="1440" height="1480" loading="lazy" decoding="async"}
*Exact counts of every dice total. Adding more dice turns a flat shape into a bell.*

But dice are friendly. What if the thing we add up is lopsided?

## What if the machine is lopsided?

Imagine a machine that deals a number from 1 to 9, but unfairly. The number 1 comes up about 30% of the time, and the number 9 only about 1%. If you dealt from it forever, the numbers would average out at 2.81. That is its **true average**.

One draw looks lopsided: a tall tower at 1 and a long thin tail. Now deal two draws and take their **average** (add them up, divide by how many). The lean softens. Take five draws, then thirty, and the lean fades away. The average melts into a bell, centred on 2.81.

![Four charts: one draw from a lopsided machine, then the average of 2, 5 and 30 draws, becoming a narrow bell around 2.81](/images/clt-3-averages-melt.webp){: width="1440" height="1686" loading="lazy" decoding="async"}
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
