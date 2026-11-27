---
title: What Does a Football Player Actually See?
project: xsa
order: 1
summary: Using skeletal tracking to estimate what a player could see and what they might remember.
---
An analyst watching a match from above can spot an unmarked teammate behind the ball carrier. The player deciding where to pass has a different view. At the 2026 TUM/DFL Football Analytics Hackathon, my team developed Expected Situational Awareness (xSA) to estimate the information available to each player.

## From a head turn to a belief

We used three-dimensional skeletal tracking to estimate head orientation from the ears and nose. For each surrounding player, we considered the viewing angle, distance and possible occlusion by another player. This gives an estimate of who could be visible at a given moment.

A teammate doesn't disappear from memory the instant the passer looks away. We used a Kalman filter to maintain a belief about that teammate's position. When the teammate is in view, the model updates its estimate. Out of view, it predicts movement from the previous state, with growing uncertainty.

<figure class="article-figure"><a href="https://alpkaraagac.github.io/football-perception/#demo"><img src="{{ '/assets/images/portfolio/xsa-viewer.webp' | relative_url }}" alt="Synthetic match in the xSA viewer with the selected player's field of view and belief markers" width="1260" height="840"></a><figcaption>A frame from our public interactive demo. Select a player to explore their view of the synthetic match.</figcaption></figure>

We also developed an interactive three-dimensional match viewer so analysts could inspect tracking and perception estimates from a player-specific perspective. Our team placed second at the hackathon, and we subsequently presented the project at SportsInnovation 2026.

[Explore the interactive demonstration](https://alpkaraagac.github.io/football-perception/#demo)
