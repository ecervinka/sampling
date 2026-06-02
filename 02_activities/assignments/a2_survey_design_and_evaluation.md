# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `1`

Describe the purpose of your survey:
```
To investigate factors that may be contributing to a high turnover rate in entry-level and lower-level positions at this tech company. This survey will collect data directly from current employees to provide actionable insights for HR policy changes to improve working conditions, and hopefully increase retention.

```

Describe your target population, sampling frame, sampling units, and observational units:
```
The overall sampling strategy is a stratified random sample, stratified by department. This should ensure that every department, including smaller ones, contributes  to the sample. Within each stratum, employees would be selected using simple random sampling.

Target population: all current lower and entry level employees 
Sampling frame: employees on the company email list
Sampling units: employees of the company that are drawn to take the survey
Observational units: employees that are selected and complete the survey

```

Your 5-10 question survey:
```
1. How long have you been working at this company? (give fillable range, less than one year, 1-2 years, 2-5 years, 5-10 years, 10+ years)

2. How would you rank your job satisfaction overall? (Likert-type scale of 1-5, with 1 = dissatisfied, 5 = highly satisfied)

3. How would you describe your working environment overall? (Likert-type scale)

4. How would you describe your working relationship with your coworkers? (Likert-type scale)

5. How would you describe your working relationship with your direct superior? (Likert-type scale)

6. How aligned do you feel with the company's purpose? (Likert-type scale, not at all aligned to highly aligned)

7. How comfortable do you feel asking questions when you are unsure about how to proceed? (Likert-type scale)

8. How effective do you think tyour work training was in preparing you to complete your work roles? (Likert-type scale)

9. If you could change one thing about your role, what would it be? (pick the most important - compensation, training, working relationships, benefits, supervisory structure, team bonding, or other, with a fillable box)

10. Do you have any additional feedback or comments regarding your working environment or this survey? **optional question** (fillable text box) 
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```

1. Sample type
sample survey, cross-sectional design, using stratified design employing probability sampling. Stratified at the province/census metropolitan area (CMA) level, with data collected from one randomly selected household member aged 15 or older.

2. Sample size
50 000 surveys sent out, response rate of 41.9%, n = 20 950 (respondents)

3. Target population
 all persons 15 years of age and older living in the ten provinces of Canada, excluding full-time (residing for more than six months) residents of institutions.

4. Sampling frame
"persons aged 15 years and over living in private households in Canada, excluding residents of the Yukon, Northwest Territories and Nunavut and full time residents of institutions" (StatsCan, 2026) 

5. Survey mode(s) 
 electronic questionnaire, CATI (computer assisted telephone interviewing)

6. Timeline
September to Decemebr, 2018; average of 44 minutes to complete

7. Response rate
41.9%

8. Weights
USed WGHT_PER: as the basic weighting factor for analysis at the person level, and bootstrap weights for the purpose of design-based variance estimation.

9. Data processing
Data was collected directly from respondents. Responses were linked to personal tax records and key household information. 

Used SSPE set of generalized processing steps to process the survey in a timely fashion with high quality outputs. Edits were performed aboth utomatically and manually, at various stages of processing at macro and micro levels (including checking of family relationships, flow edits).

10. Cleaning, imputation, etc
Almost all imputations were made using donor records selected through a score function. Imputation was carried out in 9 steps, including imputing personal and family income, then formal, then informal volunteering variables, and finally variables in the donation file and the solicitation methods in the master file.

11. Sources of error
Imperfect coverage introducing coverage error (households without telephones, citizens of territories) and non-response bias.

12. Limitations, known biases, etc
May not be appropriate to compare this iterationof the survey to previous versions because it was the first year to use an online format, which may have an effect on estimates. It also excludes territoties and households that do not have telephone access, which can bias the sample. Furthermore, participation is voluntary, which may bias the sample towards people who value volunteering. 

13. Link to documentation and any additional sources used
Statscan. (2026) Survey on Giving, Volunteering and Participating (SGVP) .https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&SDDS=4430 

Statscan. (2026) General Social Survey - Giving, Volunteering and Participating - General Information. https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234

Statscan. (2026) Summary of Changes - General Social Survey https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getMainChange&Id=143876


```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
