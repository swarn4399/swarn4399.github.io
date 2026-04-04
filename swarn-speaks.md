---
layout: page
title: Swarn Speaks
permalink: /swarn-speaks/
---

Thoughts on technology, life, and everything in between.

## Food for your Brain

<p class="section-desc">Ideas and insights from my LinkedIn — on AI, data, and the future of tech.</p>

<div class="bubble-grid">

  <details class="bubble">
    <summary>Agentic Memory</summary>
    <div class="post-content">
      <p>As we live in the hype of 𝗔𝗴𝗲𝗻𝘁𝗶𝗰 𝗔𝗜, understanding memory types is crucial for robust agents. Here is what I have uncovered so far:</p>

      <p><strong>Foundational Memories</strong></p>
      <p>✅ <strong>Semantic:</strong> Long-term knowledge (facts/relationships) storage (vectorDBs/knowledge graphs). Uses <em>collections</em> (discrete records) or <em>profiles</em> (compressed user schemas) and implements <em>eager memory</em> search to pre-fetch context.</p>
      <p>✅ <strong>Procedural:</strong> Encodes rules/behaviors (e.g., prompt-optimized instructions). Updates via feedback loops to refine how agents act.</p>
      <p>✅ <strong>Episodic:</strong> Stores past experiences (trajectories + outcomes) as few-shot examples. Retrieved semantically to guide responses.</p>

      <p><strong>Specialized Memories</strong></p>
      <p>✅ <strong>Sensory:</strong> Buffers raw perceptual data (audio/images) for real-time processing.<br>
      ✅ <strong>Working:</strong> Maintains transient task context during complex reasoning.<br>
      ✅ <strong>Collective:</strong> Syncs knowledge across multi-agent networks.<br>
      ✅ <strong>Emotional:</strong> Adapts interaction styles using sentiment analysis.</p>

      <p>These memories interconnect dynamically: Sensory feeds Episodic; Working informs Procedural decisions; Collective enriches Semantic; Emotional conditions Procedural responses.</p>

      <p>We can think of them as:<br>
      - <em>Low-level (Sensory/Working):</em> Handles real-time streams.<br>
      - <em>Mid-level (Episodic/Emotional):</em> Contextualizes experiences.<br>
      - <em>High-level (Semantic/Procedural/Collective):</em> Drives strategy.</p>

      <p>As we uncover more use cases for agents, some other types of memory have emerged:</p>
      <p>✅ <strong>Prospective:</strong> Event/time-triggered future actions (e.g., "alert at 3 PM").<br>
      ✅ <strong>Meta-Memory:</strong> Tracks memory confidence/source/freshness for self-correction.<br>
      ✅ <strong>Spatial:</strong> 3D environment mapping for embodied agents (SLAM/NeRFs).</p>

      <p><strong>Example — customer service agent at a hospital:</strong><br>
      ▶️ Sensory: Process voice tone &nbsp;|&nbsp; ▶️ Working: Track conversation state<br>
      ▶️ Episodic: Recall similar cases &nbsp;|&nbsp; ▶️ Procedural: Apply company policies<br>
      ▶️ Semantic: Query product databases &nbsp;|&nbsp; ▶️ Collective: Sync solutions with team agents<br>
      ▶️ Prospective: Triggers medication alerts &nbsp;|&nbsp; ▶️ Semantic: Queries patient records<br>
      ▶️ Meta: Validates data freshness ("Allergy updated 2hr ago → high confidence")<br>
      ▶️ Emotional: Adjust empathy based on sentiment analysis</p>

      <p>This unified framework enables agents to:<br>
      ✔️ Ground responses in real-time &amp; historical data<br>
      ✔️ Continuously self-improve (Procedural/Meta)<br>
      ✔️ Collaborate at scale (Collective)<br>
      ✔️ Anticipate needs (Prospective/Spatial)<br>
      ✔️ Adapt emotionally (Emotional)</p>

      <p>The future of intelligent, self-improving agents is being written now, and exploring how agents remember, learn, and evolve has been eye-opening.</p>

      <a href="https://www.linkedin.com/posts/swarnabharoy_agenticai-aimemory-selfimprovingsystems-activity-7337294858056859649-ExpY" class="post-link" target="_blank">View on LinkedIn ↗</a>
    </div>
  </details>

  <details class="bubble">
    <summary>Model Context Protocol</summary>
    <div class="post-content">
      <p>Recently, I came across a paper that provides a comprehensive overview of the 𝗠𝗼𝗱𝗲𝗹 𝗖𝗼𝗻𝘁𝗲𝘅𝘁 𝗣𝗿𝗼𝘁𝗼𝗰𝗼𝗹.</p>

      <p><strong>tl;dr</strong></p>
      <p>👉 MCP is an <em>open-source standard</em> used to connect models to tools, data, and resources.</p>
      <p>👉 Previous approaches — <em>manual API wiring</em>, <em>plugin interfaces</em>, and <em>agent frameworks</em> — were often fragmented, complex, and difficult to scale. MCP enables more autonomous and intelligent agent workflows.</p>
      <p>👉 The MCP architecture: the <em>MCP host</em> (execution environment) has 1+ <em>MCP client(s)</em> (mediates communication between host and servers). The host connects to <em>MCP server(s)</em> (access to resources) via the <em>transport layer</em>.</p>
      <p>👉 The MCP server lifecycle: <em>Creation</em> (server registration, installer deployment, code integrity verification), <em>Operation</em> (tool execution, slash command handling, sandboxed security enforcement), <em>Update</em> (authorization checks, version control, deprecation of outdated versions to mitigate risks).</p>
      <p>👉 The authors cover MCP's adoption across a wide domain of products and use cases, the collaborative MCP server ecosystem, and the various tools and SDKs available.</p>
      <p>👉 <strong>Security &amp; privacy risks:</strong> During creation — registration of servers with similar names, distribution of malicious installers, embedding of hidden code. During operation — conflicting tool names/commands, attackers breaking out of isolated execution environments. During update — old privileges remaining active, users re-deploying vulnerable older versions, and unintended changes accumulating in server configurations.</p>
      <p>👉 The lack of centralized security oversight, authentication gaps, difficulties in debugging and monitoring, and complexities in managing multi-step workflows across systems are some of the key challenges to be addressed.</p>

      <a href="https://www.linkedin.com/posts/swarnabharoy_aiagents-mcp-llmtooluse-activity-7338401423853858816-vy2f" class="post-link" target="_blank">View on LinkedIn ↗</a>
    </div>
  </details>

</div>

## Food for your Heart

<p class="section-desc">Poetry — written in quiet moments between the noise.</p>

<div class="bubble-grid">

  <details class="bubble poem-bubble">
    <summary>Dreamer</summary>
    <div class="poem-content">
      <div class="poem-byline">By Swarnabha Roy</div>
      <div class="poem-divider"></div>
      <pre class="poem-text">Not every day such thoughts come to mind,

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
Smiling through it all, cherishing each phase!</pre>
    </div>
  </details>

  <details class="bubble poem-bubble">
    <summary>Win some, lose some</summary>
    <div class="poem-content">
      <div class="poem-byline">By Swarnabha Roy</div>
      <div class="poem-divider"></div>
      <pre class="poem-text">With careful hands we chart our days,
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
Live for what is, and worry not for what may!</pre>
    </div>
  </details>

</div>
