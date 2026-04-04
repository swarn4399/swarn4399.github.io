---
layout: page
title: Swarn Speaks
permalink: /swarn-speaks/
---

Thoughts on technology, life, and everything in between.

## Food for your Brain

<p class="section-desc">Ideas and insights from my LinkedIn — on AI, data, and the future of tech.</p>

<div class="project-grid">

  <div class="project-card">
    <h3><a href="https://www.linkedin.com/posts/swarnabharoy_agenticai-aimemory-selfimprovingsystems-activity-7337294858056859649-ExpY" target="_blank">Agentic Memory ↗</a></h3>
    <p>A breakdown of memory types in agentic AI systems — from Semantic and Episodic to emerging Prospective and Meta-Memory — and how they interconnect to enable self-improving, context-aware agents.</p>
  </div>

  <div class="project-card">
    <h3><a href="https://www.linkedin.com/posts/swarnabharoy_aiagents-mcp-llmtooluse-activity-7338401423853858816-vy2f" target="_blank">Model Context Protocol ↗</a></h3>
    <p>An overview of MCP, the open-source standard connecting LLMs to tools and data. Covers its architecture, server lifecycle, adoption landscape, and the security risks that come with rapid growth.</p>
  </div>

</div>

## Food for your Heart

<p class="section-desc">Poetry — written in quiet moments between the noise.</p>

<div class="project-grid">

  <div class="project-card poem-preview-card" onclick="openPoem('dreamer')">
    <h3 class="poem-card-title">Dreamer</h3>
    <p>Not every day such thoughts come to mind,<br>Yet sometimes, in moments sublime,<br>I yearn for freedom, freedom from the daily grind...</p>
    <span class="read-poem-link">Read poem →</span>
  </div>

  <div class="project-card poem-preview-card" onclick="openPoem('win-some')">
    <h3 class="poem-card-title">Win some, lose some</h3>
    <p>With careful hands we chart our days,<br>Set our goals through time's maze,<br>The clock ticks on, we race, we grind...</p>
    <span class="read-poem-link">Read poem →</span>
  </div>

  <div class="project-card poem-preview-card" onclick="openPoem('9k-miles')">
    <h3 class="poem-card-title">Nine Thousand Miles</h3>
    <p>Armed with a dream, deep in me sown<br>Nine thousand miles away from home I had flown;<br>Met many new people...</p>
    <span class="read-poem-link">Read poem →</span>
  </div>

</div>

<!-- Poem Modal -->
<div id="poem-modal" class="poem-modal" onclick="closePoemModal(event)">
  <div class="poem-modal-inner">
    <button class="poem-modal-close" onclick="closePoemModal()">✕</button>
    <h2 id="poem-modal-title" class="poem-modal-title"></h2>
    <div class="poem-byline">By Swarnabha Roy</div>
    <div class="poem-divider"></div>
    <pre id="poem-modal-text" class="poem-text"></pre>
  </div>
</div>

<script>
const poems = {
  'dreamer': {
    title: 'Dreamer',
    text: `Not every day such thoughts come to mind,

Yet sometimes, in moments sublime,
I yearn for freedom, freedom from the daily grind.

Off to distant lands, where shores meet the sea,
Beneath the sunset's golden decree;
Amidst lush foliage, the mighty redwood tree,
Dancing daffodils, full of life and energy;

Snowy mountains, their peaks kiss the sky,
Under the stars, countless nights to lie,
On green grasslands roam vigorous forces,
Hooves pounding earth in rhythmic courses.

A dreamer trapped in this worldly embrace,
Longing for moments where realities efface,
Like a diver in the ocean vast, not knowing what challenges nature might hurl, yet
Seeking rare treasures, a luminescent pearl.

Amidst chaos, simple joys light the way,
While in their flurry, the dark shadows play;
Life's bouquet, diverse blooms in one vase,
Smiling through it all, cherishing each phase!`
  },
  'win-some': {
    title: 'Win some, lose some',
    text: `With careful hands we chart our days,
Set our goals through time's maze,
The clock ticks on, we race, we grind,
Chasing our dreams until the top we find.

Prepared and loaded we set sail,
With courageous hearts we shall prevail,
Tempests test the steady hand,
Pushing the limits of what we can withstand.

Shore is found by those who dare,
Who draft new routes with grit and care.
Twinkling stars, they shine so bright,
The core's ablaze though out of sight.

Pause, take a look, and see what's clear —
Not all we crave will linger near,
What truly matters will come to light,
It's a new day that follows the darkest night.

For every dream we leave behind,
New ones bloom within our mind,
Measure not life by what's missed,
But by the joys that your fate kissed.

We win some, we lose some — so do they all say,
Live for what is, and worry not for what may!`
  },
  '9k-miles': {
    title: 'Nine Thousand Miles',
    text: `Armed with a dream, deep in me sown
Nine thousand miles away from home I had flown;
Met many new people who are now my friends,
Awaiting new adventures at our lives’ bends.

Uncertainty lingered, what lay beyond?
Support from each other, our magic wand!
Through trials by fire, tests we would ace;
And miraculously at last, things fell in place!

Together we learned, in harmony we'd strive
In this distant land, where our souls come alive;
A tapestry of cultures, a rainbow of faces
Our differences celebrated in these serene spaces.

Time passes swiftly, yet we remain steadfast
For these moments we share, are treasures unsurpassed;
Upon the new horizons, our dreams interlace
Writing our stories, in this foreign place.`
  }
};

function openPoem(key) {
  const poem = poems[key];
  document.getElementById('poem-modal-title').textContent = poem.title;
  document.getElementById('poem-modal-text').textContent = poem.text;
  const modal = document.getElementById('poem-modal');
  modal.classList.add('open');
  document.body.style.overflow = 'hidden';
}

function closePoemModal(event) {
  const modal = document.getElementById('poem-modal');
  if (!event || event.target === modal || event.target.classList.contains('poem-modal-close')) {
    modal.classList.remove('open');
    document.body.style.overflow = '';
  }
}

document.addEventListener('keydown', function(e) {
  if (e.key === 'Escape') closePoemModal();
});
</script>
