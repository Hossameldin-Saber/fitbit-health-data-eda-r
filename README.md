# Fitbit Activity, Sleep, and Wellness EDA

## Question
What patterns appear between daily activity, calories, sleep, and sedentary time in the included Fitbit dataset?

## Method
R workflow imports and parses daily and hourly activity, sleep, intensity, and weight files, summarizes participant-level records, joins daily activity with sleep, and builds scatterplots and an hourly intensity chart.

## Result
In the included daily activity file, there are 940 daily records from 33 IDs. Total steps and calories have a positive association (Pearson r ≈ 0.59, calculated from the included file). This is descriptive, not causal. The included script also contains a sleep-vs-time-in-bed plot and activity/sedentary comparisons.

## Charts
The R script generates the plots, but no rendered chart image is checked in. A clean plot can be exported after visual review.
