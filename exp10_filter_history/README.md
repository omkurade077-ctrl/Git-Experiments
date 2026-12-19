# Experiment 10: Analysing and Changing Git History

## Aim
Display all commits made by JohnDoe between January 1, 2025 and December 31, 2025.

## Commands

git log --author="JohnDoe" --since="2025-01-01" --until="2025-12-31"

git log --author="JohnDoe" --since="2025-01-01" --until="2025-12-31" --pretty=format:"%h - %an (%ad): %s" --date=short

## Output

2c90a07 - JohnDoe (2025-11-05): JohnDoe commit in November 2025
2908d56 - JohnDoe (2025-03-20): JohnDoe commit in March 2025

## Result
Successfully displayed commits made by JohnDoe during 2025.
