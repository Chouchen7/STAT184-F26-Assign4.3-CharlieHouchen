## Introduction

This repository has my COVID Vaccine Study for STAT 184. I turned my R analysis into a Quarto report to compare COVID-19 mortality rates by age group and vaccination status. The dataset records each case’s age group, vaccination status, and outcome.

## Implementation

I started by importing the CSV into R Studio and checked the first few rows and summary output to understand how age group, vaccination status, and outcome were recorded. I used dplyr to group all the cases, count how many records in each group had a death outcome, and divide that count by the total number of cases in the group. Then I summarized mortality by vaccination status alone, by age group alone, and then by both of them together.

The overall comparison showed higher mortality among vaccinated cases, but the comparison of each age group showed lower mortalty among vaccinated cases. To find this difference, I ploted the number of cases in each group. A larger share of vaccinated cases were 50 or older, and that age group had higher mortality overall. I then used a bar chart to show the mortality rates within each age group.

## Results

Vaccinated cases had lower observed mortality in both age groups. For cases aged 50 or older, mortality was 1.68% among vaccinated cases and 5.96% among unvaccinated cases. For cases under 50, the rates were 0.023% and 0.033% respectively.

![Bar chart comparing COVID-19 mortality rates by age group and vaccination status](covid-mortality-by-age.png)

## Contact

My Penn State email: ceh6017@psu.edu
