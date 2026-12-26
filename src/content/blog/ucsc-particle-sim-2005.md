---
title: "Fluid Dynamics Modeling with Particles (UCSC CMPS 161, 2005)"
subtitle: "Winter 2005 undergrad visualization & animation project — awarded 'Next Best' in Prof. Alex Pang's CMPS 161"
description: "Restored verbatim from UCSC CMPS 161 (Winter 2005): exact look-ahead sphere collision physics, spatial hash buckets, quadratic Hooke's-law viscosity springs, comet-tail rendering, and all 4 wave/airfoil simulations."
pubDate: 2005-03-18
category: "Archive"
tags: ["Archive", "2005", "UCSC", "Fluid Simulation", "Particles", "CMPS 161"]
featured: false
---

*Restored verbatim from [Prof. Alex Pang's UCSC CMPS 161 Winter 2005 Final Projects archive](https://users.soe.ucsc.edu/~pang/161/w05/submit/projects/tduerig/) — where it won a **Project Awards: Next Best** nod (`Waves with particles — Tom Duerig`). Original 37 MB of animated GIFs have been transcoded into lightweight looping videos below.*

<figure>
  <img src="/images/archive/ucsc2005/thumbnail.gif" alt="Original 2005 CMPS 161 particle wave thumbnail" style="width: 192px; image-rendering: pixelated;" />
  <figcaption>Original 128×96 CMPS 161 project thumbnail.</figcaption>
</figure>

I wanted to use the numeric analysis methods with the scientific visualization methods I learned in class to not only create a fluid analyzer, but to make it able to simulate both air and water for interesting effects.

## The Gist

Every particle has perfect collision detection and resolution with every other particle (aside from wing to wing or ocean floor to ocean floor). Particles are then sent in to do my bidding to model various fun things. Viscosity is simulated by creating a Hooke-style bond between every particle when a collision occurs. Right now every particle is maxed out at 10 bonds. At a given distance the particle bond breaks and the two are free to remarry.

## Animated Simulations (Converted from 2005 GIFs)

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 18px; margin: 24px 0;">
  <figure style="margin: 0;">
    <video autoplay loop muted playsinline controls style="width: 100%; border-radius: 8px; border: 1px solid var(--border); background: #000;">
      <source src="/videos/archive/ucsc2005/fullWave.mp4" type="video/mp4" />
    </video>
    <figcaption>Wave crashing (<a href="https://users.soe.ucsc.edu/~pang/161/w05/submit/projects/tduerig/fullWave.gif" target="_blank" rel="noreferrer">original GIF</a>)</figcaption>
  </figure>

  <figure style="margin: 0;">
    <video autoplay loop muted playsinline controls style="width: 100%; border-radius: 8px; border: 1px solid var(--border); background: #000;">
      <source src="/videos/archive/ucsc2005/fullWing.mp4" type="video/mp4" />
    </video>
    <figcaption>Wing showing Bernoulli (<a href="https://users.soe.ucsc.edu/~pang/161/w05/submit/projects/tduerig/fullWing.gif" target="_blank" rel="noreferrer">original GIF</a>)</figcaption>
  </figure>

  <figure style="margin: 0;">
    <video autoplay loop muted playsinline controls style="width: 100%; border-radius: 8px; border: 1px solid var(--border); background: #000;">
      <source src="/videos/archive/ucsc2005/highVelWing.mp4" type="video/mp4" />
    </video>
    <figcaption>Higher Velocity 24,000-particle wing (<a href="https://users.soe.ucsc.edu/~pang/161/w05/submit/projects/tduerig/highVelWing.gif" target="_blank" rel="noreferrer">original GIF</a>)</figcaption>
  </figure>

  <figure style="margin: 0;">
    <video autoplay loop muted playsinline controls style="width: 100%; border-radius: 8px; border: 1px solid var(--border); background: #000;">
      <source src="/videos/archive/ucsc2005/bigWaveFile.mp4" type="video/mp4" />
    </video>
    <figcaption>VERY large particle count wave (<a href="https://users.soe.ucsc.edu/~pang/161/w05/submit/projects/tduerig/bigWaveFile.gif" target="_blank" rel="noreferrer">original GIF</a>)</figcaption>
  </figure>
</div>

## More Details Than You Wanted

### Collision Detection

During this project I tried 4 main styles of collision detection. There was an obviously right answer that I started with but was far too slow for my impatience, and I tried everything down to the obviously fastest answer which was way, way too ugly to stand. So, to list in order from ugliest to prettiest:

1. Particle asks all particles in its collision domain (more to come) how close they are. If they're closer than they should be they go to appropriate distances and trade energy. This would be fine if my ocean floor didn't leak like a sieve or if my wing wasn't made of Swiss cheese.
2. Particle does a parametric look-ahead at all particles in its collision domain to determine who it will collide with. Then it moves itself to that collision and does its energy exchange. This is problematic as the particles gain time by doing their little time warps. Also, they have a nasty tendency to decide they're always colliding with something if they're in between two objects and they can literally send themselves straight to my personal little particle graveyard.
3. Every time movement is called every particle reports its nearest collision if it's within the time elapsed. Then those collisions reported are sorted and gone through in order. Time is advanced to the first collision in the list, every particle is moved, then the pair that collided get an opportunity to look ahead and add to the list again. This holds an advantage over the perfect algorithm as it's order `n + n log n + c` as opposed to just `nc` which might very well be much larger. Unfortunately residual collisions remain unless you are willing to check each collision for validity after pulling it off the list — and those residual collisions created really amusing amoeba-like emergent behavior that just wasn't what I was going for.
4. **The style I eventually went with and slept thinking about every night for the last month.** Everyone looks ahead and reports their next collision. Then time and particles advance to that first collision. Energy gets exchanged and everyone looks ahead again. This produces no real artifacts (aside from unrelated errors produced by me like starting particles inside of each other and stupid things like that).  
   *Note:* I started with style 4 being implemented recursively and went to an iterative method with no benefit — you know you're optimizing the wrong thing when you change a function that's getting called 20,000 times a tick to only get called once and it makes no noticeable difference to performance. I did however turn 12 arithmetic operations into 3 (most of the time) in a spot that was being called just as often and that helped hugely.

### Collision Domains

The universe is partitioned into tiny buckets — each bucket larger than twice the size of a particle, but no larger. Then when a particle wants to establish its collision domain it carves a little parametrically produced path through the domains looking for friends.

### The Collision Lookahead & Physics

Simple vector math can determine at what time particles will be at a given distance (since we're dealing with spheres that's all we'll need). Unfortunately, this whole look-ahead thing is happening a huge amount of times and a lot of the time it's doing it to no avail (i.e. negative or irrational `NaN` solutions). To solve this I simply check ahead to see if it's trying to do a `sqrt` of a negative and say the collision isn't going to happen.

Collisions simply change the universe into a 2-dimensional one by negating friction and realizing the velocities along the collision won't change, then energy and momentum are conserved (except in the case of immobile particles cuz those don't really exist ;)).

### Making Springs Faster

Springs are expensive little things computationally to do right. They have this whole desire to know their length which requires `sqrt()`s. And I don't like `sqrt()`s, so... I made the springs have quadratic response instead of linear, cuz they're frigging modeling viscosity anyway so who cares.

### Fluid Resistance in a Changing Political Landscape

For some of my little models I wanted the entire universe to have real fluid resistance as if it was in standing air (the wave model) and in some of the models I wanted it to actually have effective wind. So all fluid resistance is relative to my defined fluid motion, which makes wing simulations more realistic with fewer particles. (Note that both wing movie simulations are done in standing air as it better demonstrated turbulent areas and whatnots.)

### Comet Tails Make the Rendering Usable

I started all of my rendering with nice little quadrics (low slice count) but realized quickly that at particle counts over 100 that was quickly becoming my bottleneck. Thank you GlowCode, the single best profiler I've used. So I went to points. Unfortunately points simply sucked for screenshots, so I did a tiny little tail on each particle to indicate its velocity.

## The Stages of Development Visually

### 1) A simple stream of particles falling over a single immobile particle to get a feel for viscosity

<figure>
  <img src="/images/archive/ucsc2005/fluidNight1.jpg" alt="Initial particle stream falling over a single immobile red particle" />
</figure>

### 2) Slightly more advanced simulations as time progressed

<figure><img src="/images/archive/ucsc2005/fluidNight2.jpg" alt="Early particle fluid test 2" /></figure>
<figure><img src="/images/archive/ucsc2005/fluidNight3.jpg" alt="Early particle fluid test 3" /></figure>
<figure><img src="/images/archive/ucsc2005/fluidNight4.jpg" alt="Early particle fluid test 4" /></figure>
<figure><img src="/images/archive/ucsc2005/fluidNight4.5.jpg" alt="Particle fluid test 4.5" /></figure>
<figure>
  <img src="/images/archive/ucsc2005/fluidNight4.9.jpg" alt="Annotated comet-tail particle simulation showing high-collision region" />
  <figcaption>Comet-tail velocity rendering with performance annotations (~100 collisions / ~100 sqrt's).</figcaption>
</figure>

### 3) None of this impresses family or friends, so we needed to start rendering recognizable things

<figure><img src="/images/archive/ucsc2005/fluidWing.jpg" alt="Airfoil wing in blue-green particle flow" /></figure>
<figure><img src="/images/archive/ucsc2005/fluidWing2.jpg" alt="Wing turbulence and wake visualization" /></figure>
<figure><img src="/images/archive/ucsc2005/fluidDay6.jpg" alt="Day 6 wave simulation screenshot" /></figure>
<figure>
  <img src="/images/archive/ucsc2005/fluidVW.jpg" alt="VW Beetle-style profile in particle airflow annotated 'The reason you shouldn't drive a VW over 100!!!'" />
  <figcaption>And if you don't get the subtitles: imagine you're going through the air and you have a pocket with significantly fewer particles — that is a vacuum and it will try to be filled. So your little VW will want its tail to lift, which will exaggerate the nasty tendency those things have to swing their tails out normally.</figcaption>
</figure>

### Bonus Archive Clip: Particle Diffusion Experiment

<figure>
  <video autoplay loop muted playsinline controls style="width: 100%; max-width: 560px; border-radius: 8px; border: 1px solid var(--border); background: #000;">
    <source src="/videos/archive/ucsc2005/diffusion.mp4" type="video/mp4" />
  </video>
  <figcaption>Bonus <code>diffusion.gif</code> recovered from the original UCSC Particle project backup.</figcaption>
</figure>
