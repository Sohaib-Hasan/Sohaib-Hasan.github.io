---
layout: post
title: "Why Calculus Needs Limits: Escaping the 0 ÷ 0 Trap"
thumbnail: /images/blog/Blog-dec13.jpg
---

A car's dashboard says 6. Not "about 6". The needle sits right on 6 metres per second, at this very moment.

Now freeze that moment. The clock stops. The car moves zero metres in zero seconds. Speed is distance divided by time, so the dashboard should show zero ÷ zero. And that is not a number at all.

So how does the needle know it is 6? By the end of this post you will see the trick that saves it. You will also see why every part of calculus stands on that trick.

Meet Ayesha. It is her first week as an engineer at a road-testing company. Her boss gives her a long straight track, a test car and a camera that takes one photo every second. The job sounds simple: "Tell me the car's speed at exactly 3 seconds after it starts."

![A road with five cars drawn at 0, 1, 4, 9 and 16 metres, photographed at 0, 1, 2, 3 and 4 seconds, with pink brackets showing gaps of 1, 3, 5 and 7 metres](/images/limits-1-strobe-camera.webp){: width="1440" height="1029" loading="lazy" decoding="async"}
*The camera clicks once a second. The car is farther along each time, and the gaps keep growing.*

A quick honesty note. Ayesha is made up, and so is her car. I gave the car one simple rule, distance = t × t (t is the time in seconds), so the numbers stay friendly. Nothing here is a computer simulation. Every number is an exact calculation that you can check by hand.

## What can a camera actually see?

The photos show the car at 0, 1, 4, 9 and 16 metres after 0, 1, 2, 3 and 4 seconds. The time between photos never changes. The gaps do: 1, 3, 5 and 7 metres. Growing gaps mean the car is speeding up.

A camera can answer only one kind of question: how far did the car go, and how long did it take? Divide the two and you get the **average speed**. This is the steady speed that would cover the same distance in the same time. We measure it in **metres per second**, written m/s.

From 3 seconds to 4 seconds the car goes from 9 metres to 16 metres. That is 7 metres in 1 second, so the average speed is 7 m/s.

Is that the speed at 3 seconds? No. During that second the car kept speeding up. It started slower than 7 and finished faster. An average hides the changes, the way a class average hides both the topper and the student who is struggling.

## Ayesha's squeeze

Ayesha has an idea. Do not use a whole second. Use half a second. Then a tenth. Then smaller still.

She calls the gap in time **h**. It is only a name for "how many seconds later". For each gap she asks one question: what is the average speed between 3 seconds and 3 + h seconds? Here are the exact answers:

- Gap of 1 second: 7 m/s
- Gap of 0.5 seconds: 6.5 m/s
- Gap of 0.1 seconds: 6.1 m/s
- Gap of 0.01 seconds: 6.01 m/s
- Gap of 0.001 seconds: 6.001 m/s

The averages are walking toward 6. Each pink line below joins the car's position at 3 seconds to its position h seconds later. As h shrinks, the line turns toward the gold one.

![A curve of distance against time with four lines through the point at 3 seconds, which turn toward a gold line as the gap shrinks, and a number line showing the averages 7, 6.5, 6.1 closing in on 6](/images/limits-2-shrinking-gap.webp){: width="1440" height="1933" loading="lazy" decoding="async"}
*The pink lines are the averages. The gold line is the speed at the exact instant, the number they are heading to.*

Here is the same squeeze, live. Drag the slider and watch the pink line swing toward the gold one.

<style>
.sqz{margin:2.2rem 0;padding:1.15rem 1.15rem 1.25rem;border:1px solid var(--line);border-radius:var(--r);background:linear-gradient(180deg,rgba(243,238,226,.05),rgba(243,238,226,.018));color:var(--chalk-dim);font-size:1rem;line-height:1.5}
.sqz-title{font:400 1.12rem/1.2 var(--f-caps);text-transform:lowercase;letter-spacing:.07em;color:var(--ink);margin-bottom:.2rem}
.sqz-sub{font-size:.93rem;color:var(--chalk-faint);margin-bottom:.85rem}
.sqz canvas{display:block;width:100%;border-radius:8px;background:var(--bg-deep);border:1px solid var(--line)}
.sqz-ctl{margin-top:.95rem}
.sqz-ctl label{display:block;font-size:.93rem;color:var(--chalk);margin-bottom:.15rem}
.sqz input[type=range]{display:block;width:100%;height:44px;margin:0;accent-color:var(--gold);cursor:pointer}
.sqz-row{display:flex;flex-wrap:wrap;gap:.55rem;margin-top:.5rem}
.sqz button{min-height:44px;padding:.65rem .9rem;border:1px solid var(--line-strong);border-radius:7px;background:transparent;color:var(--chalk);font:500 .9rem/1 var(--f-body);cursor:pointer;transition:border-color .2s,color .2s,background-color .2s}
.sqz button:hover{border-color:var(--gold);color:var(--gold)}
.sqz button.zero{border-color:var(--gold);background:linear-gradient(180deg,var(--gold-hi),var(--gold));color:#1a1405}
.sqz button.zero:hover{color:#1a1405;filter:brightness(1.06)}
.sqz-read{min-height:7.2em;margin-top:.95rem;font-size:.97rem;color:var(--chalk-dim)}
.sqz-read b{color:var(--chalk);font-weight:600}
</style>
<div class="sqz" id="sqz">
<div class="sqz-title">Squeeze the gap yourself</div>
<div class="sqz-sub">The car follows distance = t × t. We start at 3 seconds and look h seconds ahead. The pink line joins the two moments. The dashed gold line is the speed at the exact instant.</div>
<canvas id="sqz-cv" role="img" aria-label="A curve of the car's distance against time. A pink line joins the car at 3 seconds to the car a little later. As the gap h shrinks, the pink line turns toward a dashed gold line."></canvas>
<div class="sqz-ctl"><label for="sqz-h">Gap h: drag left for a big gap, right for a tiny one</label><input type="range" id="sqz-h" min="0" max="300" step="1" value="0" aria-valuetext="gap 1 second"></div>
<div class="sqz-row"><button type="button" data-p="0">h = 1</button><button type="button" data-p="100">h = 0.1</button><button type="button" data-p="300">h = 0.001</button><button type="button" class="zero" id="sqz-zero">Try h = 0</button></div>
<div class="sqz-read" id="sqz-read" role="status" aria-live="polite"></div>
</div>
<script>
(function(){
  var cv=document.getElementById('sqz-cv');
  if(!cv||!cv.getContext)return;
  var box=document.getElementById('sqz'),rd=document.getElementById('sqz-read'),sl=document.getElementById('sqz-h'),ctx=cv.getContext('2d');
  var css=getComputedStyle(document.documentElement);
  function tok(k,d){return (css.getPropertyValue(k)||'').trim()||d;}
  var GOLD=tok('--gold','#ecb44e'),BLUE=tok('--blue','#58c4dd'),DIM=tok('--chalk-faint','#97a89d'),FONT=getComputedStyle(box).fontFamily,MAG='#e6396e';
  var X0=2.3,X1=4.3,Y0=3,Y1=19.6,W=0,H=0,hv=1,zero=false;
  function px(x){return (x-X0)/(X1-X0)*W;}
  function py(y){return H-(y-Y0)/(Y1-Y0)*H;}
  function size(){
    var d=window.devicePixelRatio||1;
    W=Math.round(cv.getBoundingClientRect().width)||320;
    H=Math.max(240,Math.round(W*.62));
    cv.style.height=H+'px';cv.width=Math.round(W*d);cv.height=Math.round(H*d);ctx.setTransform(d,0,0,d,0,0);
  }
  function seg(m,col,w,dash){
    ctx.strokeStyle=col;ctx.lineWidth=w;ctx.setLineDash(dash||[]);ctx.beginPath();
    ctx.moveTo(px(X0),py(9+m*(X0-3)));ctx.lineTo(px(X1),py(9+m*(X1-3)));ctx.stroke();ctx.setLineDash([]);
  }
  function dot(x,y,r,col){ctx.fillStyle=col;ctx.beginPath();ctx.arc(px(x),py(y),r,0,6.2832);ctx.fill();}
  function draw(){
    var i,x;
    ctx.clearRect(0,0,W,H);
    ctx.strokeStyle='rgba(243,238,226,.12)';ctx.lineWidth=1;ctx.beginPath();
    ctx.moveTo(px(3)+.5,0);ctx.lineTo(px(3)+.5,H);ctx.moveTo(px(4)+.5,0);ctx.lineTo(px(4)+.5,H);
    ctx.moveTo(0,py(9)+.5);ctx.lineTo(W,py(9)+.5);ctx.moveTo(0,py(16)+.5);ctx.lineTo(W,py(16)+.5);ctx.stroke();
    ctx.font='12px '+FONT;ctx.fillStyle=DIM;ctx.textAlign='center';ctx.textBaseline='bottom';
    ctx.fillText('3 s',px(3),H-4);ctx.fillText('4 s',px(4),H-4);
    ctx.textAlign='left';ctx.textBaseline='bottom';ctx.fillText('9 m',4,py(9)-3);ctx.fillText('16 m',4,py(16)-3);
    if(!zero){
      var wx=px(3),ww=Math.max(2,px(3+hv)-px(3));
      ctx.fillStyle='rgba(230,57,110,.16)';ctx.fillRect(wx,0,ww,H);
    }
    seg(6,GOLD,2.2,[7,5]);
    ctx.strokeStyle=BLUE;ctx.lineWidth=3;ctx.beginPath();
    for(i=0;i<=80;i++){x=X0+(X1-X0)*i/80;if(i)ctx.lineTo(px(x),py(x*x));else ctx.moveTo(px(x),py(x*x));}
    ctx.stroke();
    if(!zero){
      seg(6+hv,MAG,3);
      dot(3+hv,(3+hv)*(3+hv),5,MAG);
    }
    dot(3,9,6.5,GOLD);
    ctx.fillStyle=GOLD;ctx.font='600 13px '+FONT;ctx.textAlign='left';ctx.textBaseline='middle';
    ctx.fillText(zero?'one point: no line to draw':'3 s, 9 m',px(3)+12,py(9)+16);
    if(zero){ctx.font='700 34px '+FONT;ctx.textAlign='center';ctx.fillText('0 ÷ 0 = ?',px(3.12),py(16.6));}
  }
  function fh(h){return String(parseFloat(h.toPrecision(2)));}
  function un(h){return h===1?' second':' seconds';}
  function say(){
    var d,a;
    if(zero){
      rd.innerHTML='Gap <b>h = 0</b>. The car moves <b>9 − 9 = 0 metres</b> in <b>0 seconds</b>. The average speed would be <b>0 ÷ 0</b>, and that has no answer. The averages were heading to <b>6</b>, but the formula cannot say so at the last step.';
      return;
    }
    d=(3+hv)*(3+hv);a=(d-9)/hv;
    rd.innerHTML='Gap <b>h = '+fh(hv)+un(hv)+'</b>. At 3 seconds the car is 9 metres out. At '+(3+hv).toFixed(4)+' seconds it is <b>'+d.toFixed(4)+' metres</b> out. Average speed over this gap: <b>'+a.toFixed(4)+' m/s</b>. The speed we are chasing: <b>6 m/s</b>.';
  }
  function set(p){
    zero=false;sl.value=p;hv=Math.pow(10,-p/100);
    sl.setAttribute('aria-valuetext','gap '+fh(hv)+un(hv));
    draw();say();
  }
  sl.addEventListener('input',function(){set(+sl.value);});
  var bs=box.querySelectorAll('button[data-p]'),i;
  for(i=0;i<bs.length;i++)bs[i].addEventListener('click',function(){set(+this.getAttribute('data-p'));});
  document.getElementById('sqz-zero').addEventListener('click',function(){zero=true;draw();say();});
  function resize(){size();draw();}
  if('ResizeObserver' in window)new ResizeObserver(resize).observe(cv);else window.addEventListener('resize',resize);
  size();set(0);
})();
</script>

## The trap: what if the gap is zero?

So why not shrink the gap all the way to zero? Try it. With h = 0 the car moves 9 − 9 = 0 metres in 0 seconds. We get 0 ÷ 0.

Why is that forbidden? Division is a question. 6 ÷ 2 asks: which number times 2 gives 6? The answer is 3. Now 0 ÷ 0 asks: which number times 0 gives 0? Every number works. 5 × 0 is 0, and so is 100 × 0. When every number is an answer, there is no single answer. Mathematicians say it is **undefined**.

So the formula breaks at the exact spot we care about. We can creep close, but we can never arrive. Is there a way to name the number the averages are heading to, without arriving?

There is. It took people a long time to find it, and the story is worth a minute.

Calculus was first built in the late 1600s. In 1734 the philosopher and bishop George Berkeley published a book called *The Analyst*. He aimed at the same trap Ayesha just fell into. The calculus of his day treated tiny changes as not zero in one step and as zero in the next. He mocked them as ghosts of quantities that had already vanished.

He had a point. The fix took patience. In 1821 the French mathematician Augustin-Louis Cauchy wrote a careful idea of a **limit** in his book *Cours d'analyse* (Course of Analysis). Roughly, a limit is a fixed number that a changing quantity can get as close to as we like. It is the destination, not the last step of the journey.

## The secret: do the algebra before freezing time

Ayesha's real breakthrough was not to plug in h = 0 straight away. First, she looked inside the formula. Here is how it works, with a picture.

At 3 seconds the car is 9 metres out. Think of that as a square with sides of 3. Its area is 3 × 3 = 9.

A moment later the car is at (3 + h)². That is a bigger square, with sides of 3 + h. The extra distance is the border we added: two strips of size 3 by h, and one tiny corner of size h by h. So:

- extra distance = 3h + 3h + h² = 6h + h²

Average speed is extra distance divided by the gap, so we divide by h. Picture the three pieces of the border laid flat in one row, each as tall as h. The pieces are now 3 long, 3 long and h long.

![A square of side 3 plus h split into a 3 by 3 block and a border of two strips and a corner, then the border laid flat into a row of total length 6 plus h](/images/limits-3-square-border.webp){: width="1440" height="1851" loading="lazy" decoding="async"}
*Divide the border by h and it lays flat into one row. The row is 3 + 3 + h long, which is 6 + h.*

Algebra tells the same story: (6h + h²) ÷ h = 6 + h.

Here is the aha. We may cancel h, because h is not zero. We are only ever close to zero, never on it. And look what happened: the trouble is gone before we even get near zero. The average speed is simply 6 + h.

## The hole in the road

Now draw 6 + h against the gap h. It is a straight line, with exactly one point missing: the point at h = 0, where the formula would say 0 ÷ 0. A hole.

Walk toward the hole from the right, with gaps that look forward in time: the speeds are 7, 6.5, 6.25 and so on. Walk from the left, with gaps that look back at the moment just before 3 seconds: the speeds are 5, 5.5, 5.75 and so on. Both roads lead to 6.

![A straight line of average speed against the gap h, with an open circle at h equals 0 and dots approaching 6 from the left and from the right](/images/limits-4-the-hole.webp){: width="1440" height="1214" loading="lazy" decoding="async"}
*The hole can stay empty. The road still points to 6, from both sides.*

When both roads agree on a destination, that destination is the **limit**. In symbols: as h gets closer to 0, 6 + h gets closer to 6. The limit is the destination, not the value at the hole.

So at exactly 3 seconds, the car's speed is 6 metres per second. Mathematicians give this number a name: the **derivative**. It is the speed at one instant, found with a limit. Frozen time never gave it to us. A limit did.

## Seeing it move

A closing gap and a turning line are hard to feel on a still page. So I animated this whole story with Manim, a free Python tool for math animations. The video follows the post: the strobe photos, the swinging line, the square that unrolls, the hole, and the boxes in the next section. [Watch it on YouTube](https://youtu.be/0IW67rHB5jE).

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;max-width:100%;">
<iframe src="https://www.youtube.com/embed/0IW67rHB5jE" title="Animation: why calculus needs limits, made with Manim" loading="lazy" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe>
</div>

## The same trick, on a second problem

Calculus has a second big job: measuring the area under a curve. Take the curve y = x², from 0 to 1. The whole square around it has area 1. How much of that square lies under the curve?

A curve gives us no neat shape. There is no "length times width". So we fill it with boxes, which we can measure. Each box reaches the curve at its top right corner, so every box sticks out a little. That extra is the gold in the picture.

![Four panels: the area under the curve y equals x squared filled with 4 boxes, 10 boxes and 100 boxes, and a table whose totals 0.469, 0.385, 0.338 and 0.334 head toward one third](/images/limits-5-boxes-area.webp){: width="1440" height="1584" loading="lazy" decoding="async"}
*Thinner boxes leave less gold. The totals walk toward one third.*

Four boxes add up to 0.469. Ten boxes give 0.385. A hundred give 0.338, and a thousand give 0.334. Do you see the pattern? Creep closer, never arrive, and a limit names the destination: **one third**. The curve takes up one third of the square.

It is the same story as the speed. One step gives nothing exact. Closer and closer steps point to one number.

**For those who like the math.** For n boxes, the total works out to (n + 1)(2n + 1) ÷ (6n²). Split it into pieces and it becomes (1/6) × (1 + 1/n) × (2 + 1/n). As n grows, 1/n shrinks toward 0. The first bracket heads to 1 and the second heads to 2. So the total heads to (1/6) × 1 × 2 = 1/3. I checked this formula against the box totals above, and they match exactly.

Mathematicians call the first job, speed at an instant, the derivative. They call the second, area under a curve, the integral. Neither can be found in one step. Both ask the same question: where are the closer and closer values heading? That one question is why calculus cannot live without limits.

## What a limit does not promise

- **Both roads must agree.** Imagine a toll that is 100 rupees before midnight and 150 after. Walk toward midnight from the left and you head to 100. Walk from the right and you head to 150. There is no single destination, so there is no limit there.
- **Some lists never settle.** The numbers 1, −1, 1, −1 and so on bounce forever. They head nowhere.
- **Real devices cannot shrink the gap to zero.** A real speedometer uses a very short gap and accepts a tiny error. The limit is the exact answer those short gaps are chasing.

## Back to Ayesha

On Friday, Ayesha showed her boss one page: the five averages, the square with its border, and the hole in the road. "No camera can see a single instant," she said. "But I can show you the number every closer measurement is heading to, and I can prove it is 6."

Her boss nodded. The needle never needed 0 ÷ 0. It only needed to know where the closing gap was heading.

**Words used in this post**

- **Average speed:** distance divided by time. The steady speed that covers the same distance in the same time.
- **Metres per second (m/s):** how many metres a car covers in each second.
- **h:** a name for the gap in time, in seconds.
- **Undefined:** a question with no single answer, such as 0 ÷ 0.
- **Limit:** the number a changing quantity heads toward, as close as we like. The destination, not the last step.
- **Derivative:** the speed at one instant, found with a limit.
- **Integral:** the area under a curve, found with a limit.
- **Calculus:** the maths of change and of totals, built on limits.

**Does calculus lose your students on a static slide?** Limits are easy to say and hard to see: a gap that shrinks, a line that turns, a hole that never matters. I build clear Manim animations like the one above for teachers, course creators and YouTube channels. If you are making a lecture, a course or a video, send me three things: the idea, who will watch it, and where it will be shown. Use my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page, and I will tell you how I would animate it. My animations for Stanford's Probability for AI course, which Prof. Chris Piech and fellow section leaders appreciated, are in [this playlist](https://www.youtube.com/playlist?list=PLUR1g6hiXfoQ), and more of my work is on [PlotLab Algorithms](https://www.youtube.com/@PlotLabAlgorithms) on YouTube.

---

**About the author**

I'm Sohaib Hasan. I have 9+ years of teaching experience in advanced mathematics and statistics, and I was a section leader for Stanford's Probability for AI course, selected out of more than 2,700 participants from over 70 countries to teach students from around the world. After each class, I explained the same ideas again through Manim animations, and I'm glad that Stanford professors and fellow section leaders appreciated them.

I share these animations on my YouTube channel, [PlotLab Algorithms](https://www.youtube.com/@PlotLabAlgorithms), where I teach data science, machine learning, cryptography, math, DSA and statistics visually, in the style made popular by 3Blue1Brown. Shorter clips live on [Facebook](https://web.facebook.com/plotlab1/reels/) (85K+ followers) and [Instagram](https://www.instagram.com/plotlab01/) (15K+ followers).

**Want an animation like this for your own work?** If you have a project, a research article, a thesis defense, a YouTube video, or any idea that is hard to explain with slides alone, I can turn it into a clear, professional animation. Reach out through my [Work With Me](https://sohaib-hasan.github.io/work-with-me.html) page and tell me what you are working on. If you would rather learn to build animations yourself, start with my [Manim CE Beginner's Handbook](https://plotlab1.gumroad.com/l/manim_guide_handbook).
