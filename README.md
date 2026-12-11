# NBA Rookie of the Year Prediction Model (2025--26)

A data-driven exploration of the 2025--26 NBA Rookie of the Year race,
combining historical rookie performance profiles with current-season
statistics and Google Trends interest.

The project uses Python to compare the statistical profiles of current
rookies against historical Rookie of the Year (ROTY) seasons, then
incorporates a measure of public interest to produce a blended
prediction score.

> **Project focus:** Explore how on-court production and public
> attention can be combined to evaluate the NBA Rookie of the Year race.
> Model scores are analytical estimates, not definitive predictions of
> award voting.

## Project Overview

The model is built around two dimensions:

-   **On-court performance (80%)** --- statistical similarity between a
    current rookie's season and historical ROTY-winning rookie profiles.
-   **Public interest (20%)** --- Google Trends search interest,
    represented through average interest and momentum.

The final score combines these components using an 80/20 weighting,
giving basketball performance the larger influence while allowing public
attention to contribute to the overall evaluation.

## Methodology

### 1. Historical ROTY profile

A historical reference dataset was assembled from six NBA Rookie of the
Year winners. Their rookie-season statistics form the
`ROTY_Profile_Blueprint.csv` reference profile.

This blueprint provides a statistical baseline against which the current
rookie class can be compared.

### 2. Current rookie data

The 2025--26 rookie dataset was collected using the `nba_api` package
and saved as `rookie_stats_2025_26.csv`.

The dataset provides the current-season statistical profiles used in the
model. Player eligibility and the available statistics are determined by
the source data and collection process.

### 3. Statistical similarity

Current rookie profiles are compared with the historical ROTY blueprint
using Euclidean distance.

A smaller distance indicates that a player's statistical profile is more
similar to the historical reference profile. The distance is converted
into a model score for comparison and ranking.

This is a similarity-based approach: it does not estimate an individual
player's probability of winning the award.

### 4. Google Trends analysis

Google Trends data is used as a proxy for public search interest. The
social-interest component includes:

-   **Trend average:** average search interest over the selected
    observation period.
-   **Trend momentum:** a measure of the direction or change in search
    interest.

The earlier `trend_peak` measure was excluded from the final social
component. The resulting social data is stored in `social_trends.csv`.

Search interest is not a direct measure of fan sentiment, media
coverage, or award voting. It is included as a supplementary indicator
of public attention.

### 5. Combined prediction score

The final model blends the on-court and social components:

\[ `\text{Final Score}`{=tex} = (0.80
`\times `{=tex}`\text{On-Court Score}`{=tex}) + (0.20
`\times `{=tex}`\text{Social Score}`{=tex}) \]

The 80% / 20% weighting prioritizes statistical performance while
accounting for public interest. The resulting scores are used to compare
and rank players within the analyzed rookie class.

## Project Files

  ------------------------------------------------------------------------
  File                                 Description
  ------------------------------------ -----------------------------------
  `ROTY_Profile_Blueprint.csv`         Historical rookie-season reference
                                       profile built from six ROTY
                                       winners.

  `rookie_stats_2025_26.csv`           Current-season rookie statistics
                                       collected for the 2025--26 season.

  `social_trends.csv`                  Google Trends metrics, including
                                       average interest and momentum.

  `roty_model_scores.csv`              Player-level model scores and
                                       similarity results.

  `predictions.csv`                    Final prediction output.

  `ROTY_Data_Modeling_Overview.pdf`    Written overview of the modeling
                                       approach.

  `ROTY_Data_Modeling_Overview.pptx`   Presentation summarizing the
                                       project.
  ------------------------------------------------------------------------

## Tools & Technologies

-   **Python** --- data collection, processing, and modeling
-   **nba_api** --- NBA player and statistics data
-   **Pandas** --- data manipulation and feature preparation
-   **NumPy** --- numerical calculations
-   **Google Trends / pytrends** --- public search-interest data
-   **Jupyter Notebook** --- exploratory analysis and model development
-   **Euclidean distance** --- statistical profile similarity

## Reproducibility

The repository currently contains the datasets, model outputs, and
project documentation listed above. To make the full analysis
independently reproducible, the data-collection and modeling notebooks
or scripts, dependency versions, and any required API/query settings
should also be included.

A typical local environment can be prepared with:

``` bash
python -m venv .venv
```

Activate the environment, then install the project dependencies:

``` bash
pip install nba_api pandas numpy pytrends jupyter
```

The exact collection and processing steps depend on the notebook/script
versions used to generate the committed CSV files. NBA data availability
and Google Trends results may change over time, so rerunning the
workflow may not reproduce identical outputs.

## Important Considerations & Limitations

-   **Small historical reference set:** The historical blueprint is
    based on six ROTY winners. It is a useful starting point, but it
    does not represent every possible path to winning the award.
-   **Distance-based comparison:** Euclidean distance measures
    similarity across the selected statistical features. It does not
    capture every aspect of player impact, role, team context, or
    performance.
-   **Feature scaling matters:** Distance calculations can be influenced
    by differences in feature scale. Comparisons should use consistently
    prepared and scaled inputs.
-   **Public interest is an imperfect proxy:** Google Trends reflects
    search activity, not actual award votes or a player's overall
    popularity.
-   **Weighting is a modeling choice:** The 80% on-court and 20% social
    split is an intentional design decision, not a statistically proven
    optimal weighting.
-   **Award outcomes involve context:** Team performance, availability,
    narrative, media coverage, and voter preferences can affect the
    final result but are not fully represented in this model.

The project is intended as an exploratory sports analytics model and a
demonstration of data collection, feature comparison, and model design.

## Future Improvements

Potential next steps include:

-   Expand the historical reference dataset to include more seasons and
    a broader range of rookie profiles.
-   Evaluate alternative similarity methods and feature-weighting
    strategies.
-   Standardize and document all input features and preprocessing steps.
-   Compare model rankings with historical award voting results.
-   Add team context, games played, availability, and other relevant
    variables.
-   Track model scores over the season to examine how player profiles
    and public interest change over time.
-   Publish reproducible notebooks and a clear dependency file.

## Author

**Natalia Wilson**\
Computer Engineering graduate interested in sports analytics,
basketball, data analysis, and software development.

-   GitHub: [@natwilson21](https://github.com/natwilson21)
-   Project repository:
    [2025_ROTY_NBA_Prediction](https://github.com/natwilson21/2025_ROTY_NBA_Prediction)

------------------------------------------------------------------------

*This project was developed as an exploration of NBA analytics and the
use of statistical methods to evaluate the Rookie of the Year race.*
