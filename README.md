# Supplementary Material for Embodied-Agent Collaboration in Virtual Spatial Design

**CAADRIA 2027** · [A. Measures and scoring](#appendix-a-representative-measurement-items-and-scoring-procedures) · [B. Statistical results](#appendix-b-statistical-procedures-and-core-results) · [C. System and code](#appendix-c-system-configuration-selected-code-excerpts-and-software-environment) · [Interaction excerpts](#selected-interaction-excerpts)

These supplementary materials provide representative measurement items, scoring and analytical procedures, and core statistical results for the manuscript. Six participants were followed within the same course context as they sequentially completed structural layout (T1), spatial narrative (T2) and systemic design (T3) tasks. Results were summarised and analysed separately for each task.

## Appendix A. Representative Measurement Items and Scoring Procedures

### Self-Report Measures

After each task, participants completed a questionnaire on a **seven-point Likert scale**, from 1 (strongly disagree) to 7 (strongly agree). PEU used two items on interface clarity and learnability, PU used two items on practical design support and iteration efficiency, P_soc used one item on partner-like communication, and CE used four items covering concentration, creative stimulation, feelings about the collaborative process and exploration of agent suggestions. These items were shared across tasks. Design performance (DP) used three task-specific self-report items in each task. Table A1 presents representative items rather than the full questionnaire.

**Table A1. Representative items for the questionnaire measures**

<table width="100%">
  <thead>
    <tr>
      <th width="240" align="left">Construct</th>
      <th width="960" align="left">Definition in this study</th>
      <th width="1500" align="left">Representative item</th>
      <th width="300" align="left">Scale</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">PEU</td>
      <td align="left">Perceived ease of interacting with the Convai AI collaboration system</td>
      <td align="left">“I found the interface of the Convai AI collaboration system clear and easy to understand.”</td>
      <td align="left">1–7 Likert</td>
    </tr>
    <tr>
      <td align="left">PU</td>
      <td align="left">Perceived functional usefulness of the agent for task progression and design iteration</td>
      <td align="left">“Using the AI collaborator improved my design iteration efficiency.”</td>
      <td align="left">1–7 Likert</td>
    </tr>
    <tr>
      <td align="left">P_soc</td>
      <td align="left">Perceived social presence of the agent as a partner-like collaborator</td>
      <td align="left">“My communication with the AI felt more like interacting with a partner than operating a piece of software.”</td>
      <td align="left">1–7 Likert</td>
    </tr>
    <tr>
      <td align="left">CE</td>
      <td align="left">Cognitive engagement during reasoning, review, and design iteration</td>
      <td align="left">“I actively explored multiple possibilities suggested by the AI.”</td>
      <td align="left">1–7 Likert</td>
    </tr>
    <tr>
      <td align="left">DP (T1)</td>
      <td align="left">Self-reported design performance in structural layout</td>
      <td align="left">“The AI helped me organise exhibition, office and support zones more appropriately.”</td>
      <td align="left">1–7 Likert</td>
    </tr>
    <tr>
      <td align="left">DP (T2)</td>
      <td align="left">Self-reported design performance in spatial narrative</td>
      <td align="left">“The AI’s suggestions strengthened the logical progression of the spatial narrative.”</td>
      <td align="left">1–7 Likert</td>
    </tr>
    <tr>
      <td align="left">DP (T3)</td>
      <td align="left">Self-reported design performance in systemic design</td>
      <td align="left">“The AI helped create more natural visual connections between the terrace and exhibition halls.”</td>
      <td align="left">1–7 Likert</td>
    </tr>
  </tbody>
</table>

For multi-item measures, scores were calculated as the mean of the included item responses for each participant within each task. Single-item measures used the item response directly. P_soc was measured using a single item capturing perceptions of partner-like communication. Let $i$ denote the participant, $t$ the task, $I_X$ the set of items included in measure $X$, $k_X$ the number of included items and $x_{itq}$ the response to item $q$. The score for the measure was calculated as follows:

$$
X_{it}=\frac{1}{k_X}\sum_{q\in I_X}x_{itq}
$$

DP reflects designers’ evaluations of task-specific design improvements and judgement during collaboration. Its three items addressed zoning, accessibility and emergency egress in T1; circulation, narrative progression and anticipation of visitor movement in T2; and indoor–outdoor visual relationships, interaction installations and coordinated environmental design in T3. DP was calculated as the mean of the three items for the corresponding task, using the formula above with $k_X=3$.

### Expert Review of Design Revisions

Three associate professors with design teaching experience independently reviewed the drawings before and after collaboration, together with relevant dialogue and operation logs, against criteria provided beforehand. The review examined whether revisions addressed spatial issues raised by the agent and improved the design. Scores ranged from 1 to 5, with increments of 0.5 permitted. Experts did not see participants’ questionnaire scores.

**Table A2. Focus of expert assessment in each task**

<table width="100%">
  <thead>
    <tr>
      <th width="360" align="left">Task</th>
      <th width="2640" align="left">Assessment focus</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">T1</td>
      <td align="left">Functional appropriateness, spatial organisation, accessibility and constraint compliance</td>
    </tr>
    <tr>
      <td align="left">T2</td>
      <td align="left">Spatial narrative, atmosphere, circulation experience and narrative coherence</td>
    </tr>
    <tr>
      <td align="left">T3</td>
      <td align="left">Spatial well-being, indoor–outdoor coordination, accessibility and integrated optimisation</td>
    </tr>
  </tbody>
</table>

Let $E_{itj}$ denote the score assigned by expert $j$ to the design outcome of participant $i$ in task $t$. The supplementary expert rating was calculated as the mean of the three experts’ scores:

$$
\bar E_{it}=\frac{E_{it1}+E_{it2}+E_{it3}}{3}
$$

Questionnaire DP and expert ratings were scored and summarised separately. The DP scores used in the Spearman correlations and relational paths came from the task-specific self-report items, not the expert ratings. Expert assessment criteria varied by task, so differences in expert-rating means are interpreted in relation to the corresponding assessment objectives.

## Appendix B. Statistical Procedures and Core Results

### Descriptive Statistics

After calculating each participant’s score for each measure within each task, the mean and sample standard deviation were calculated across the six participants in that task. The standard deviation was calculated from participant-level scores for the measure. Table 2 in the manuscript reports the descriptive statistics for all five questionnaire measures.

All five questionnaire measures, including DP, retain their 1–7 scale. Supplementary expert ratings retain their 1–5 scale. These two sources are summarised separately and are not combined into a common mean.

$$
\bar X_t=\frac{1}{n}\sum_{i=1}^{n}X_{it},\qquad
s_t=\sqrt{\frac{\sum_{i=1}^{n}(X_{it}-\bar X_t)^2}{n-1}},\qquad n=6
$$

### Within-Task Spearman Rank Correlations

Each correlation was calculated from paired scores for the six participants within the same task. The two variables were ranked separately, with tied values assigned average ranks. Let the two sets of ranks be $u_i$ and $v_i$, with means $\bar u$ and $\bar v$. Spearman’s coefficient was then calculated as the Pearson correlation between these ranks:

$$
\rho_s=\frac{\sum_{i=1}^{n}(u_i-\bar u)(v_i-\bar v)}{\sqrt{\sum_{i=1}^{n}(u_i-\bar u)^2\sum_{i=1}^{n}(v_i-\bar v)^2}},\qquad n=6
$$

The six predefined variable relationships were analysed separately for each task; the scores were not pooled as 18 independent observations. The direction and magnitude of the coefficients were reported as exploratory descriptions of a small sample.

### Expert Ranking Concordance

For each task, Kendall’s W describes concordance among the three experts’ rankings of the six design outcomes. Each expert’s scores were ranked separately across the six outcomes, with tied scores assigned average ranks. Let $R_i$ be the sum of the ranks assigned to outcome $i$ across experts, $m$ the number of experts and $n$ the number of outcomes:

$$
S=\sum_{i=1}^{n}\left[R_i-\frac{m(n+1)}{2}\right]^2
$$

When tied scores were present, $T_j$ was the tie-correction term for expert $j$, and $t_{jg}$ was the size of group $g$ of tied scores for that expert. The tie-corrected form was:

$$
T_j=\sum_g(t_{jg}^{3}-t_{jg}),\qquad
W=\frac{12S}{m^2(n^3-n)-m\sum_{j=1}^{m}T_j},\qquad m=3,\ n=6
$$

W reflects ranking concordance and needs to be interpreted in relation to the sample size and assessment materials.

### Directional Continuity of Relational Paths

The three paths follow the analytical framework in the manuscript:

- Path A: PEU → PU → CE → DP.
- Path B: P_soc → PEU → CE → DP.
- Path C: P_soc → PU → CE → DP.

Arrows indicate the predefined ordering of relational comparisons. A path was described as showing positive directional continuity when all its constituent correlation coefficients were positive (ρ > 0). The magnitude of each coefficient was also considered; a positive coefficient close to zero was not interpreted as evidence of a substantively strong association. Directional continuity is an interpretive summary of the within-task correlations, not a validation of causal chains or mediation effects.

### Core Summary Results

The following values reproduce those reported in the manuscript. Each task involved $n = 6$ participants and $m = 3$ experts. Table B3 summarises Table B2 using the rule defined above.

**Table B1. Self-reported design performance and supplementary expert ratings**

<table width="100%">
  <thead>
    <tr>
      <th width="300" align="left">Task</th>
      <th width="1050" align="center">Self-reported DP, mean (SD), 1–7 scale</th>
      <th width="1050" align="center">Mean expert rating, 1–5 scale</th>
      <th width="600" align="center">Kendall’s W</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">T1</td>
      <td align="center">4.78 (1.47)</td>
      <td align="center">2.83</td>
      <td align="center">0.322</td>
    </tr>
    <tr>
      <td align="left">T2</td>
      <td align="center">4.28 (1.14)</td>
      <td align="center">3.25</td>
      <td align="center">0.333</td>
    </tr>
    <tr>
      <td align="left">T3</td>
      <td align="center">4.67 (0.94)</td>
      <td align="center">3.47</td>
      <td align="center">0.355</td>
    </tr>
  </tbody>
</table>

Kendall’s W describes concordance among the experts’ rankings. Expert ratings provide a supplementary assessment of design revisions and remain separate from the questionnaire DP scores used in the relational paths.

**Table B2. Within-task Spearman rank correlations for the six predefined variable relationships**

<table width="100%">
  <thead>
    <tr>
      <th width="360" align="left">Task</th>
      <th width="440" align="center">PEU–PU</th>
      <th width="440" align="center">P_soc–PEU</th>
      <th width="440" align="center">P_soc–PU</th>
      <th width="440" align="center">PU–CE</th>
      <th width="440" align="center">PEU–CE</th>
      <th width="440" align="center">CE–DP</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">T1</td>
      <td align="center">0.20</td>
      <td align="center">−0.15</td>
      <td align="center">−0.07</td>
      <td align="center">0.31</td>
      <td align="center">0.03</td>
      <td align="center">−0.24</td>
    </tr>
    <tr>
      <td align="left">T2</td>
      <td align="center">0.71</td>
      <td align="center">0.76</td>
      <td align="center">0.56</td>
      <td align="center">0.55</td>
      <td align="center">0.65</td>
      <td align="center">0.62</td>
    </tr>
    <tr>
      <td align="left">T3</td>
      <td align="center">−0.60</td>
      <td align="center">−0.43</td>
      <td align="center">0.81</td>
      <td align="center">0.70</td>
      <td align="center">−0.03</td>
      <td align="center">0.81</td>
    </tr>
  </tbody>
</table>

This table summarises the six predefined relationships rather than all possible variable pairs. It is not a complete correlation matrix; the coefficients are presented as exploratory associational evidence.

**Table B3. Positive directional continuity of the predefined relational paths**

<table width="100%">
  <thead>
    <tr>
      <th width="360" align="left">Task</th>
      <th width="880" align="center">Path A</th>
      <th width="880" align="center">Path B</th>
      <th width="880" align="center">Path C</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">T1</td>
      <td align="center">No</td>
      <td align="center">No</td>
      <td align="center">No</td>
    </tr>
    <tr>
      <td align="left">T2</td>
      <td align="center">Yes</td>
      <td align="center">Yes</td>
      <td align="center">Yes</td>
    </tr>
    <tr>
      <td align="left">T3</td>
      <td align="center">No</td>
      <td align="center">No</td>
      <td align="center">Yes</td>
    </tr>
  </tbody>
</table>

“Yes” indicates only that all correlation coefficients within the path were positive. As the three paths share some variable relationships, Table B3 does not provide an additional, independent source of evidence.

### Leave-One-Out Sensitivity Analysis

Within each task, one questionnaire response was omitted at a time. The five remaining scores for each measure were ranked again, with ties assigned average ranks, and all six Spearman correlations were recalculated.

**Table B4. Leave-one-out sensitivity analysis of within-task Spearman rank correlations**

| Relationship | T1 | T2 | T3 |
| :--- | :---: | :---: | :---: |
| PEU–PU | −0.103 to 0.462 | 0.574 to 0.816 | −0.821 to −0.289 |
| P_soc–PEU | −0.580 to 0.359 | 0.632 to 0.892 | −0.763 to 0.026 |
| P_soc–PU | −0.460 to 0.526 | 0.287 to 0.892 | 0.658 to 0.872 |
| PU–CE | −0.026 to 0.658 | 0.125 to 0.918 | 0.564 to 0.900 |
| PEU–CE | −0.359 to 0.410 | 0.344 to 0.763 | −0.410 to 0.359 |
| CE–DP | −0.684 to 0.368 | 0.287 to 0.947 | 0.667 to 0.975 |

*Note.* Each cell gives the minimum and maximum Spearman ρ across six leave-one-out estimates (five participants per estimate). These ranges describe sensitivity to individual responses. They are not confidence intervals.

## Appendix C. System Configuration, Selected Code Excerpts and Software Environment

### System Configuration

<table width="100%">
  <thead>
    <tr>
      <th width="750" align="left">Component</th>
      <th width="2250" align="left">Study configuration</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">Platform and model</td>
      <td align="left">Unity and the Convai interaction platform, with the Gemini 3.0 language model configured through Convai.</td>
    </tr>
    <tr>
      <td align="left">Character background</td>
      <td align="left">The underlying system, agent appearance, professional role definition and background knowledge remained consistent across tasks; task-specific design descriptions were updated separately.</td>
    </tr>
    <tr>
      <td align="left">Task context</td>
      <td align="left">Designers updated descriptions of spatial uses, atmosphere, target users and design concepts for each task.</td>
    </tr>
    <tr>
      <td align="left">Spatial information</td>
      <td align="left">The model contained named zones and manually configured waypoints. In T3, scripted distances, zone-entry counts and dwell-time proportions were submitted as textual summaries.</td>
    </tr>
    <tr>
      <td align="left">Long-term memory</td>
      <td align="left">Long-term memory was disabled.</td>
    </tr>
    <tr>
      <td align="left">Simulation roles</td>
      <td align="left">Teacher, student and visitor roles were used in T3 to represent different spatial needs.</td>
    </tr>
    <tr>
      <td align="left">Feedback and design control</td>
      <td align="left">The language model generated spatial interpretations and dialogue-based feedback; designers evaluated suggestions and revised their models. Responses to the same numerical summary could differ in wording and emphasis.</td>
    </tr>
  </tbody>
</table>

### Code Excerpts

The following excerpts are taken from a single T3-related simulation project. They illustrate the implementation of the sequence: manually configured spatial information → role-based roaming and sampling → text summary → agent feedback. Only the relevant logic is shown; initialisation, checks and debugging output are omitted. These excerpts do not constitute a complete runnable project.

### 1. Waypoint Configuration and Role-Based Roaming

The operator configures waypoints for spatial zones in `WaypointManager.cs`. `RoleBasedNPC.cs` selects permitted destinations according to the role and uses Unity’s navigation system to move. The excerpt below shows role-based destination selection.

```csharp
if (myIdentity == Identity.Teacher) {
    allowedDestinations.AddRange(wm.officeZones);
    allowedDestinations.AddRange(wm.academicZones);
    allowedDestinations.AddRange(wm.serviceZones);
    allowedDestinations.AddRange(wm.outdoorZones);
}
else if (myIdentity == Identity.Student) {
    allowedDestinations.AddRange(wm.academicZones);
    allowedDestinations.AddRange(wm.exhibitZones);
    allowedDestinations.AddRange(wm.outdoorZones);
    allowedDestinations.AddRange(wm.serviceZones);
}
else if (myIdentity == Identity.Visitor) {
    allowedDestinations.AddRange(wm.exhibitZones);
    allowedDestinations.AddRange(wm.outdoorZones);
    allowedDestinations.AddRange(wm.serviceZones);
}
```

### 2. Spatial State Sampling

`WellbeingTracker.cs` samples the Euclidean distance to the nearest outdoor waypoint approximately once per second and tracks entry counts and dwell time within predefined detection ranges. The excerpt below shows the nearest-distance calculation.

```csharp
float minDist = Mathf.Infinity;
foreach (Transform t in WaypointManager.Instance.outdoorZones)
{
    if (t == null) continue;
    float d = Vector3.Distance(transform.position, t.position);
    if (d < minDist) minDist = d;
}
if (minDist != Mathf.Infinity) distanceSamples.Add(minDist);
```

### 3. Text Summaries and Agent Feedback

The script compiles the mean distance, entry count, dwell-time proportion and accumulated duration into a text summary. This is submitted through the Convai interface to the agent, which uses its existing background knowledge to generate spatial feedback.

```csharp
void GenerateReport()
{
    float sum = 0;
    foreach (float d in distanceSamples) sum += d;
    if (distanceSamples.Count > 0) avgDistToOutdoor = sum / distanceSamples.Count;

    float dwellRatio = (totalOutdoorTime / totalSimulationTime) * 100f;

    string prompt = 
        $"[Data Report for {roleName}]: " +
        $"1. Accessibility: Average distance to outdoors is {avgDistToOutdoor:F1} meters. " +
        $"2. Frequency: Entered outdoors {outdoorEntryCount} times. " +
        $"3. Quality: Spent {dwellRatio:F1}% of total time outdoors. " +
        $"4. Total Sim Time: {totalSimulationTime:F0} seconds. " +
        $"Please evaluate the 'Spatial Well-being' of this design scheme based on these numbers.";

    var playerManager = FindObjectOfType<ConvaiPlayerInteractionManager>();
    if (playerManager != null) playerManager.HandleInputSubmission(prompt);
}
```

In the report template, `Accessibility` denotes the mean of the sampled Euclidean distances to the nearest predefined outdoor waypoint, and `Quality` denotes time spent within the detection range as a proportion of the total duration accumulated by the script. Both serve as input cues for the agent’s spatial feedback.

### Selected Interaction Excerpts

<table>
  <thead>
    <tr>
      <th align="left" width="20%">Design context</th>
      <th align="left" width="40%">Information input</th>
      <th align="left" width="40%">Agent feedback</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><strong>Exhibition circulation</strong><br>Visitor pacing and pause points</td>
      <td valign="top">“IF THE EXHIBITION NEEDS A MOMENT OF DECELERATION, IN WHICH SEGMENT OF YOUR WALKING PATH DO YOU THINK WE SHOULD PLACE IT? […]”</td>
      <td valign="top">“[…] I would suggest the transition into Hall C, or perhaps within Hall C itself. This segment, moving from the raw energy of A Hall to the more functional clarity of C Hall, offers an opportune pause. […] It is a natural point to introduce seating arrangements or a reflective installation that encourages a slower pace […]”</td>
    </tr>
    <tr>
      <td valign="top"><strong>Spatial well-being</strong><br>Simulated visitor</td>
      <td valign="top">“[…] 1. Accessibility: Average distance to outdoors is 7.1 meters. 2. Frequency: Entered outdoors 12 times. 3. Quality: Spent 33.3% of total time outdoors. […]”</td>
      <td valign="top">“The "Spatial Well-being" for a visitor, […] should encourage a deeper, more sustained engagement, a gentle lingering that allows for reflection and connection.”</td>
    </tr>
  </tbody>
</table>

*Note.* The first input is a designer’s question. The second is a script-generated report for a simulated visitor in T3, paired with one corresponding response. The excerpts retain the original wording. […] marks omitted text.

### Software and Dependencies

The example project uses Unity `2022.3.62f2c1` and Unity AI Navigation `1.1.6`, and depends on the Convai Unity SDK, a baked navigation mesh and configured scene waypoints.

## Scope of the Shared Materials

The representative items illustrate the meaning of the measures. Full questionnaires, raw responses, individual participant scores and individual expert ratings are outside the scope of the shared materials. Results reproduce the version reported in the manuscript; correlations and path continuity are interpreted as exploratory descriptions.

The calculation notes explain parameter definitions and analysis steps. Because individual-level data are not shared, these materials do not support independent recalculation of all reported empirical statistics.
