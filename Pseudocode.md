# Pseudocode: Hybrid Rule–LLM Agent-Based Model

This document describes the manuscript-aligned simulation procedure. It is methodological pseudocode, rather than a line-by-line transcription of an executable script. Equation references refer to the manuscript.

## Inputs and outputs

| Setting | Specification |
| --- | --- |
| Households | 550 |
| Discussion rounds | 20 |
| Replications per setting | 30 |
| Original dwelling areas | 65, 80, and 90 m² |
| Proposed dwelling options | 65, 80, 90, and 105 m² |
| Existing-housing market price | 20,000 CNY/m² |
| New-build housing market price | 40,000 CNY/m² |
| Saving horizon | 10 years |
| Living-expense share | 0.65 |
| Project savings share | 1/3 |
| Initial thresholds | Normal(0.5, 0.15²), truncated to [0, 1] |
| Threshold reduction | 0.3 per round for both social types |
| Subsidy rate | 0.15, conditional on agreement ≥ 90% |
| Project success | Agreement ≥ 90% and funding coverage ≥ 90% |

Policy prices, household distributions, risk-preference and loss-aversion parameters, and LLM settings follow the corresponding experimental specifications in the manuscript and Supplementary Information.

Outputs include agreement and funding trajectories, final household states, valid LLM responses, error records, and summaries across replications. Household-level validation is outside the scope of this pseudocode.

## Integrated simulation procedure

```text
FOR each experimental setting:
    Set policy prices and household-attribute distributions.
    Hold non-focal parameters at their specified baseline values.
    Enable the social mechanisms required by the experiment.

    Select network specification:
        Small-world: Watts–Strogatz, k = 2, rewiring probability = 0.2
        Scale-free: Barabási–Albert, one attachment per new node
        Random: Erdős–Rényi, connection probability = 2 / (N − 1)

    FOR replication r = 1, ..., 30:
        Assign a distinct simulation seed.
        Generate the social network.

        FOR each household i:
            Assign original dwelling area and monthly income.
            Assign one dominant psychosocial type:
                self-interested, conformity, or social comparison.
            Budget[i] ← Income[i] × 12 × 10 × (1 − 0.65) × (1/3)
            Threshold[i] ← draw from TruncatedNormal(0.5, 0.15², 0, 1)
            Decision[i] ← disagree
            SelectedOption[i] ← none
            HousingPayment[i] ← 0

        Initialize outcome trajectories.

        FOR discussion round t = 1, ..., 20:

            ECONOMIC DECISION UPDATE
            FOR each household i:
                FOR each permitted housing option j:
                    Payment[i,j] ←
                        OriginalArea[i] × OriginalAreaPrice
                        + (NewArea[j] − OriginalArea[i]) × AdditionalAreaPrice
                    Gain[i,j] ←
                        NewArea[j] × NewHousingMarketPrice
                        − OriginalArea[i] × ExistingHousingMarketPrice
                        − Payment[i,j]
                    Calculate perceived gain or loss using Equation (2),
                    incorporating risk preference and loss aversion.

                Apply the manuscript's profit-maximization rule.
                Examine options in descending order of payoff.
                Select the highest-ranked beneficial option satisfying:
                    Payment[i,j] ≤ Budget[i]

                IF such an option exists:
                    Decision[i] ← agree
                    SelectedOption[i] ← selected option
                    HousingPayment[i] ← selected option's payment
                ELSE:
                    Decision[i] ← disagree
                    SelectedOption[i] ← none
                    HousingPayment[i] ← 0

            SOCIAL DECISION UPDATE
            FOR mechanism IN {conformity, social comparison}:
                IF mechanism is disabled:
                    Continue to the next mechanism.

                CurrentAgreement ← agreeing households / N
                Requests ← empty list

                FOR each household assigned to this mechanism:
                    Threshold[i] ← max(0, Threshold[i] − 0.3)
                    IF CurrentAgreement < Threshold[i]:
                        Retain the current decision.
                        Continue to the next household.

                    Rank direct neighbors by network degree.
                    Select the three highest-degree neighbors,
                    or all available neighbors if fewer than three exist.
                    IF no neighbor information is available:
                        Retain the current decision.
                        Continue to the next household.

                    IF the household currently agrees:
                        DiscussionOption[i] ← selected housing option
                    ELSE:
                        DiscussionOption[i] ← original-size dwelling

                    Supply own attributes, income, budget, current decision,
                    housing option, and required payment.
                    Supply neighbors' attributes, decisions, original areas,
                    and selected or candidate dwelling areas.
                    Allow discussion even when payment exceeds budget.
                    Add the interaction to Requests.

                FOR each request:
                    CONFORMITY
                        Stage 1 — Focal resident inquiry:
                            Describe the resident as getting along well with neighbors
                            and considering their views when making decisions.
                            Supply original area, household income, available budget,
                            required payment, and current decision.
                            Generate an inquiry asking neighbors for decisions and reasons.

                        Stage 2 — Neighbor responses:
                            Supply selected neighbors' attributes and current decisions.
                            Generate first-person responses with decisions and brief reasons.
                            Represent supportive and opposing views faithfully.

                        Stage 3 — Focal resident decision:
                            Reassess participation using own attributes and neighbor responses.
                            Economic feasibility does not require agreement.
                            Moderate financial constraints do not necessarily exclude support.
                            Potential financing may be considered, while current resources
                            remain the primary basis for the decision.
                            Generate a binary decision and brief explanation.

                    SOCIAL COMPARISON
                        Stage 1 — Focal resident inquiry:
                            Describe a somewhat competitive relationship with neighbors
                            and concern about relative circumstances.
                            Supply original area, candidate option, and required payment.
                            Generate an inquiry about neighbors' original dwellings
                            and housing choices.

                        Stage 2 — Neighbor responses:
                            Supply attributes, decisions, original areas, and candidate areas.
                            Agreeing neighbors describe original and selected dwellings.
                            Disagreeing neighbors describe original and available dwellings,
                            making clear that they have not agreed to participate.
                            Allow a brief reason for each current decision.

                        Stage 3 — Focal resident decision:
                            Supply original-area and additional-area prices,
                            and existing- and new-build housing market prices.
                            Ask the resident to estimate and compare potential gains.
                            For agreeing residents, use selected dwelling options.
                            For disagreeing residents, use original-size dwellings.
                            Apply the same financial guidance used for conformity.
                            Generate a binary decision and brief explanation.

                    Assemble the completed interaction as JSON:
                        neighbors: neighbor responses
                        decision: "agree" or "disagree"
                        reason: focal resident's explanation

                    IF a valid saved response exists:
                        Load it without repeating the completed task.
                    ELSE:
                        Allow up to four attempts.
                        Between unsuccessful attempts, wait 4, 8, and 16 seconds.

                        Accept a JSON object or a single-object JSON array
                        containing a valid binary decision and no truncation flag.
                        Retain the explanation when available.

                        Exclude malformed JSON, missing or invalid decision fields,
                        contradictory decision values, and incomplete or truncated
                        outputs that cannot provide a valid decision.

                        Use the explicit decision field; do not automatically assess
                        semantic consistency between the decision and its explanation.

                        Record API failures and invalid responses separately.
                        Stop further requests for non-retryable errors,
                        including authentication or insufficient-balance errors.
                        Save valid responses to support resumption.

                    IF no valid response is available:
                        Retain the household's current decision.
                        Do not classify a failed response as disagreement.

                FOR each valid final LLM decision:
                    IF decision = disagree:
                        Decision[i] ← disagree
                        SelectedOption[i] ← none
                        HousingPayment[i] ← 0
                    ELSE:
                        Decision[i] ← agree
                        Retain the selected housing option if available;
                        otherwise adopt the discussion option.
                        HousingPayment[i] ← adopted option's payment

    
            COLLECTIVE OUTCOMES
            AgreementRate[t] ← agreeing households / N
            ResidentContributions[t] ←
                sum of participating households' housing payments

            TotalFloorArea[t] ←
                sum of floor areas of all residents' selected housing schemes
            ProjectCost[t] ← TotalFloorArea[t] × UnitConstructionCost

            IF AgreementRate[t] ≥ 0.90:
                GovernmentSubsidy[t] ← 0.15 × ProjectCost[t]
            ELSE:
                GovernmentSubsidy[t] ← 0

            FundingCoverage[t] ←
                (ResidentContributions[t] + GovernmentSubsidy[t])
                / ProjectCost[t]
            Success[t] ← AgreementRate[t] ≥ 0.90
                         AND FundingCoverage[t] ≥ 0.90
            Record outcomes and household states.

        Save replication-level final outcomes and trajectories.

    Calculate mean trajectories and final-outcome means.
    Calculate sample standard deviations across replications.
    Calculate confidence intervals where required.
    Define shaded intervals explicitly in figure captions.

    For aggregate outcome validation:
        Compare simulated means with observed aggregate values.
        AbsoluteError ← |SimulatedMean − ObservedValue|
        RelativeAbsoluteError ← AbsoluteError / ObservedValue
        AgreementScore ← 1 − RelativeAbsoluteError
        Calculate 95% confidence intervals for simulated means.

    For network comparisons:
        Perform tests separately for each scenario and outcome.
        Assess normality with Shapiro–Wilk tests.
        Assess variance homogeneity with the Levene test.
        IF both assumptions are satisfied:
            Apply one-way ANOVA.
        ELSE:
            Apply the Kruskal–Wallis test.
        Report means, sample standard deviations, and p-values.

    Export replication-level results, summary tables, and figures.

END FOR experimental settings
```
