---
title: CarCalc grows up — a new home, more cars and a fresh look
date: 2026-11-29
summary: CarCalc has moved to carcalc.fyi, with a new logo, a tighter and more professional design, nearly twice as many cars and updated calculations, because it turned out a lot more people than Brad wanted it.
thumb: car-calc-november.jpg
---

When I first wrote about [CarCalc](../car-calc/), it was really a website for
one person. Brad, one of the dads from football, wanted to know how much electric
car he could afford without handing his email to a dozen dealer sites, and the
whole thing was shaped around that conversation.

Then people started using it. Friends passed it on, strangers sent me questions
about novated leases, and a few asked for cars that weren't in the list yet. A
side project for one dad had quietly turned into something other people were
relying on to make a fairly big decision. So in November I gave it the attention
that deserves.

## A new home: carcalc.fyi

First, it's moved. CarCalc now lives at **[carcalc.fyi](https://carcalc.fyi)**,
its own address rather than a corner of my domain. The links on this site all
point there now, and comparison links still work the same way, cars in the URL,
nothing about you.

## A tighter, more professional look

The old design did the job, but it looked like what it was: a weekend project.
The new one has a proper **logo** and a cleaner layout that's built to be read
at a glance.

<figure class="post-figure">
  <img src="{{rel}}posts/car-calc-november-desktop.jpg" alt="CarCalc on desktop: your numbers on the left, and on the right a monthly budget slider, the headline 'Novated lease reaches the most car', and a lease, loan and cash comparison with a chart" width="1440" height="900" loading="lazy" />
  <figcaption>On desktop, your numbers sit on the left and the answer sits on the right.</figcaption>
</figure>

A few things I'm particularly happy with:

- **Three clear sections.** *Find a car*, *All cars* and *Compare* sit across the
  top, with *How it works* a click away, so it's obvious where everything is.
- **One colour per way of paying.** Novated lease, car loan and cash each keep
  the same colour everywhere on the site, in the cards, the chart and the
  comparison table, so you can follow a funding option without reading labels.
- **The answer first.** The headline tells you which way of paying reaches the
  most car, and how far, before you get into any detail. Everything optional is
  folded away until you want it.

It's also been rebuilt properly for phones, which is where most people actually
use it. Your inputs collapse into a single line (salary, term and kilometres,
with an *Edit* button), and the three sections move to a tab bar at the bottom
of the screen, where your thumb already is.

<figure class="post-figure post-figure--phones">
  <img src="{{rel}}posts/car-calc-november-mobile.jpg" alt="CarCalc on a phone, showing your numbers as one line with an Edit button, the headline result, and a tab bar for Find a car, All cars and Compare" width="585" height="996" loading="lazy" />
  <img src="{{rel}}posts/car-calc-november-mobile-compare.jpg" alt="The Compare tab on a phone, with the Kia EV5, BYD Sealion 7 and Leapmotor C10 picked and their novated lease cost per month" width="585" height="996" loading="lazy" />
  <figcaption>On a phone: the headline answer, and three cars compared.</figcaption>
</figure>

## More cars

The dataset has nearly doubled. In July it covered 35 brands, 87 models and 216
variants. It's now **46 brands, 166 models and 382 variants**, all priced for
Victorian buyers and refreshed in November. Each car links to the reviews and
spec sheets its numbers came from, so you can check the working, and the
*All cars* tab lets you browse the whole list rather than only the five picks
around your budget.

## Updated calculations

The numbers underneath have had a going-over too. The Reserve Bank has lifted
the cash rate since mid-year (it's 4.85% after the 4 November decision), so the
**default finance rates** have moved with it:

- the **novated lease** finance rate is now **8.0%**, up from the 6.5–7.5%
  that competitive quotes were sitting at in the middle of the year;
- the **car loan** rate is **6.75%**, a mid-market secured green-car rate for
  November (the best advertised is a little under 6%, if you can get it); and
- the **return on savings** used to weigh up paying cash is now **5%**, in line
  with what high-interest accounts are paying.

**Victorian rego** is updated too. The 2026–27 metro registration, including
the TAC charge, is **$958.80**, and the zero-emissions discount ended on
1 January 2026, so EVs now pay the full amount. Electricity is on the 2026–27
Victorian Default Offer at 27c/kWh, and petrol (only used for plug-in hybrids)
is at November prices.

As before, every one of these is shown with its source and is editable, because
your real quote will differ.

The **Compare** tab also does more than line up specs now: it costs each car you
pick under a novated lease, a loan and cash using the numbers you entered on
*Find a car*, and marks the cheapest.

<figure class="post-figure">
  <img src="{{rel}}posts/car-calc-november-compare.jpg" alt="The Compare tab on desktop: Kia EV5, BYD Sealion 7 and Leapmotor C10 side by side, with monthly lease and loan costs, cash price and a photo of each car" width="1440" height="900" loading="lazy" />
  <figcaption>Compare now shows what each car costs you, not just what it is.</figcaption>
</figure>

A shared comparison link still carries only the cars, never your income. Here's
[Kia EV5 vs BYD Sealion 7 vs Leapmotor C10](https://carcalc.fyi/?tab=compare&compare=kia-ev5-air-long-range%2Cbyd-sealion-7-premium%2Cleapmotor-c10-design-lr)
again. Whoever opens it sees example figures until they put in their own.

## Same principles

What hasn't changed is the part that made it worth building. It still never asks
for your email, nothing in it calls a model, and every number is worked out on
your own device, the same answer for the same inputs every time.

Have a play at [carcalc.fyi](https://carcalc.fyi), and if a car you're looking at
is missing, let me know. As always, it's general information only, not personal
financial or tax advice: check any real decision against a real quote.
