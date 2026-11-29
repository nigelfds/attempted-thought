---
title: WhichSchool — helping parents shortlist a Melbourne high school
date: 2026-11-29
summary: A phone-first site that turns five quick questions into a ranked shortlist of Melbourne high schools, with plain reasons why each one fits. Built for our daughter, and for all the parents we kept meeting who were asking the same questions.
thumb: whichschool.jpg
---

Our daughter starts high school in 2029, which sounds a long way off until you
realise how early the decisions start. Government placement forms, independent
school applications and open days all creep up years before Year 7. So my wife
and I started doing what every parent around us seemed to be doing: a dozen
browser tabs, a spreadsheet, and a lot of half-remembered advice from the
school gate.

The information is all out there, it's just scattered. Fees are on one school's
website, zones are in a government dataset, VCE results are in a VCAA
workbook, and how long the drive actually takes at 8 am is anyone's guess. And
the more parents we talked to, at birthday parties, at sport, at pickup, the
more obvious it was that we weren't the only ones trying to stitch it together.
Lots of families wanted the same thing.

And that's how [WhichSchool](https://whichschool.fyi) was born.

## What it does

You answer five quick questions, and it gives you a ranked shortlist of high
schools, each with plain-language reasons why it fits and anything to watch
out for.

<figure class="post-figure post-figure--phone">
  <img src="{{rel}}posts/whichschool-demo.gif" alt="Recording of WhichSchool on a phone: entering a Greensborough address and drive time, choosing a boy starting Year 7 in 2031, Government then Catholic with a budget, ranking priorities, ticking public transport, then picking three schools from the results to compare side by side" width="360" height="613" loading="lazy" />
  <figcaption>The five steps, the results and a three-school compare, recorded on the live site.</figcaption>
</figure>

The five questions are:

1. **Where you live**, and the longest school run you're willing to do.
2. **Your child**, their year level, and where you sit between strongly
   single-sex and strongly co-ed.
3. **School type and budget**, with Government, Catholic and Independent
   tapped in order of preference.
4. **What matters most**, picked from a fixed set of twelve priorities (strong
   academics, wellbeing, sport, music and arts, STEM, languages and so on) and
   dragged into order.
5. **Practical needs**, like public transport, before and after-school care, or
   a sibling already at a school.

Out comes a list with a match score, a map with your drive-time radius, and a
page for every school with drive and transit times, the true yearly cost, VCE
results over time, enrolment trends and open days where they're known. You can
put two to four schools side by side in a compare table, and share the whole
shortlist as a link.

<figure class="post-figure">
  <img src="{{rel}}posts/whichschool-results.jpg" alt="WhichSchool results on desktop: 38 matches for a girl starting Year 7 in 2028, ranked cards for Viewbank College, Eltham High School and St Helena Secondary College with reasons and drive times, next to a map of numbered schools inside a 20-minute drive radius" width="1440" height="900" loading="lazy" />
  <figcaption>On desktop, the ranked list sits next to a map of every match.</figcaption>
</figure>

## The bits I found interesting

- **It ranks, it doesn't filter.** Almost nothing gets thrown out. The only
  hard rule is that a boys' school never shows up for a girl, and vice versa.
  Everything else is a weighted score, so a school that misses on one thing
  still appears further down as a near miss, with the reason spelled out.
  That felt much closer to how we were actually thinking about it: "great, but
  it's a long drive" is useful information, not a dealbreaker.
- **True cost, not headline tuition.** The budget is compared against tuition
  plus levies, camps and extras. Where a school doesn't publish those, sensible
  sector estimates fill the gap, and the breakdown is shown so you can see the
  working.
- **Real travel times and real zones.** Drive times come from OpenStreetMap
  roads with an allowance for school-run traffic, public transport from open
  timetable data arriving by 8:40 am, and government schools are checked
  against the official Year 7 zone for your address.
- **The research is done ahead of time, by agents.** Nothing is scraped while
  you use the site. A Claude Code workflow starts one research agent per
  school, which reads official data, annual reports and the school's own
  website, then writes a sourced record with evidence for each priority. Low
  confidence tags go on a short list for a person to check. That's how it went
  from one council to 224 schools across Melbourne in a few days.
- **No accounts, nothing about you stored.** Your answers live in the link,
  and the shortlist is recomputed from current data whenever it's opened. Even
  the address search runs on our own copy of the government's open address
  file, so your street never leaves the site.

Under the hood it's SvelteKit on Cloudflare Pages, with a small SQLite
database (D1) for the schools and addresses, MapLibre for the maps, and a
Python pipeline for the official datasets.

## Try it

It's live at [whichschool.fyi](https://whichschool.fyi) and covers 224
government, Catholic and independent secondary schools across Melbourne. If
you're a parent going through the same thing, have a play, and if a school
you're looking at is missing or something looks off, let me know. As always,
it's a starting point for your own research, not a substitute for visiting the
schools and talking to them.
