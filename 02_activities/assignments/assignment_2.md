# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
    - How could this data visualization have been improved?  
- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

---

## GOOD Visualization: World Cup Penalty Shootouts (Athan Mavrantonis)

Link: https://public.tableau.com/app/profile/athan.mavrantonis/viz/WorldCupPenaltyShoot-outs/WorldCupPenaltyShoot-outs

### Why I classified this as GOOD:

```
This visualization is a good example of effective design because it satisfies multiple aesthetic, substantive, and perceptual criteria introduced in the course. First, the small multiples grid encodes each penalty's outcome through its physical position on a goal. This is position-based encoding, which Slide 42 of deck 04 identifies as the most accurate visual encoding as it is easily interpreted and can reduce the cognitive load of viewer. Second, displaying all 34 World Cup shootouts side-by-side (1982-2022) enables comparison across tournaments without relying on the viewer's memory, applying the "cognition over memory" principle. Third, the design satisfies three of the four trust conventions identified by Kennedy et al. (2016) in Slide 45 of deck 04: it is two-dimensional throughout, uses a clean layout with a restrained palette, relies on geometric shapes (circles, rectangles), and includes explicit creator attribution at the bottom right, this somewhat satisfies the provenance rhetoric principle as the dataset used could be downloaded and the sources can be traced through reaching out to the author. Finally, there is no biased language used, and the the framing is honest: the "Winner Shoots First" panel deliberately displays 50%, debunking a popular myth without editorialising- this is in accordance to the "blank page" approach.
```

### How could this visualization have been improved:

```
Three improvements would strengthen accessibility. 
1. The design should add a non-colour encoding for scored, saved, and missed outcomes (e.g., distinct shapes such as crosses or squares), since the red/yellow pairing can be difficult to distinguish for certain viewer.

2. A major flaw of this visualization is that it fails to include the data source. This is a key element for the preceived objectivity and factual basis of the data presented. However, this is salvaged as the author provided the full dataset he collected and the year/ game of each record, which can be easily traced. 

3. The inclusion of the "winner shoots first" panel could introduce "Germane" cognitive load to viewer as it adds a layer of information (which team shot first) that isn't explicitly entailed in the other figures. The figure legend also fail to clearly explain the message that the figure is attempting to convey.
```

---

## BAD Visualization: Depth Perception — The 50 Greatest Scorers in NBA History (Jeff Plattner)

Link: https://public.tableau.com/app/profile/jeff.plattner4532/viz/NBAScoring/Print

### Why I classified this as BAD:

```
This visualization is classified as poor because the design  prioritises aesthetic impact over substantive and perceptual clarity.  First, the design presents as an exploratory rather than explanatory mode of viewing. Each player is represented as a radial cluster of dots, where each dot is one game (revealed via hover-tooltip showing date, age, points scored, and team played against). While the interactivity exposes individual game-level information, the at-a-glance design provides no axis labels, no overall trend lines, and no comparative summary across players. Slide 42 of deck 04 identifies exploratory compositions, in which the audience navigates alone, as substantially higher in cognitive load than explanatory designs that guide the viewer to a takeaway. The angular position appears to encode the player's career time chronologically, and density reflects game frequency. Both choices fail Slide 42 of deck 04's "accurate vs. approximate" criterion: time is a linear quantity that maps naturally to an x-axis rather than a polar angle, and density is an area-based perception that Slide 42 classifies as approximate and high in cognitive load. Without axis labels explaining what angle or radius mean, viewers cannot read out which dots correspond to early vs. late career, peak vs. decline, or how scoring distributions actually differ between players. The visual density is additionally redundant, since precise game counts already appear in the text header. The radial dot cluster is also a "rare" chart type (Slide 42 deck 04), further increasing cognitive load without delivering a corresponding payoff in readability. Acronyms are also not explained (gms, pts, ppg) which can introduce cognitive load to viewers.

Second, the design relies entirely on colour to distinguish the  scoring tiers (0-9, 10-29, 30-49, 50+ points) with no additional non-color encoding. There is also no data source/ author cited anywhere on the dashboard, which undermines the perceived factual basis and reproducibility. However, the dataset is provided for download. The methodology is also opaque: it is unclear whether the "games" reflect regular season only, include  playoffs, or how "greatest" is defined beyond raw point totals,  which biases the ranking toward longevity over peak performance.

Third, there is bias in the language used as the title states "The 50 Greatest Scorers in NBA History", but the visualization ranks players by the total points scored scored through 2017-2018 regular seasons, which might not be very accurate. This is not a linear argument that can simply denoded by total points scored "so far" as some of these players are already retied while others are still actively playing, this creates a strong bias towards those who have played more years in the league versus those who are still active. Also, the players are ranked by total points scored so far in their careers but there is also argument for judging a scorer by their efficiency (points per game/ ppg), which will drastically change the order of the ranking. 


```

### How could this visualization have been improved:

```
Two improvements would substantially strengthen this visualization. 

First, the radial dot cluster should be replaced with a familiar, position-based explanatory chart — for example, a scatter plot of points-per-game across game number. This would shift the design from exploratory to explanatory, which Slide 42 of deck 04 identifies as lower in cognitive load, and would replace area- and angle-based perception with position-based encoding (Slide 42). 

Second, the design should add full provenance — data source, author attribution, a methodology note (regular season vs. playoffs), and a key explaining acronyms (gms, pts, ppg). This addresses provenance rhetoric (Slide 46 of deck 04) and reproducibility (deck 03). It should offer an alternative ranking by points-per-game alongside total points, or simply changing the wording of the title to, for instance, "Top Scorers in NBA History (1970-2018)", for a more objective and neutral representation of the data. 

The visualization can also include a redundant encoding using size or shape to improve perceptauality.
```

---

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-09`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
