---
layout: post
title: Introducing neet2leet
tags: pet-project
date: "2026-11-01 10:33:12 +0530"
---

neet2leet is an add-on for Firefox browser which helps to navigate from a NeetCode problem to a LeetCode problem via a
button click. Without this add-on, it would have taken an additional *8.76 hours* to just manually map **1126** NeetCode
problems to a respective LeetCode problems. In this post I will share analysis that helped me to derive a solution.

## Problem statement

NeetCode is great for defining and tracking roadmaps, but their online code editor is not as good as LeetCode's code
editor. I wanted to execute NeetCode's roadmap, but wanted to leverage LeetCode so that a) I keep my DSA history at a
single place and b) I can leverage LeetCode premium features. Everytime I solve a problem at NeetCode, I manually map
each NeetCode problem to respective LeetCode problem by executing a manual workflow [*](Appendix-A). I needed a solution
to automate this manual workflow so that I avoid performing repeated steps.

## Impact analysis

It takes ~28 seconds on average to find an exact LeetCode question against a NeetCode question [*](Appendix-B). There
are 4 roadmaps at NeetCode. Below is a cost analysis in terms of time investment per NeetCode roadmap. Number of
questions on NeetCode can grow in the future.

| Roadmap name   | Number of problems (a) | Time per question (b) | Total savings (c = a x b) | Converted to hours unit (d = c / 3600) |
|----------------|------------------------|-----------------------|---------------------------|----------------------------------------|
| Blind 75       | 75                     | 28 seconds            | 2,100 seconds             | 0.58 hours                             |
| NeetCode 150   | 150                    | 28 seconds            | 4,200 seconds             | 1.16 hours                             |
| NeetCode 250   | 250                    | 28 seconds            | 7,000 seconds             | 1.94 hours                             |
| NeetCode All   | 1126                   | 28 seconds            | 31,528 seconds            | 8.76 hours                             |

## Approach analysis

I evaluated below approaches to automate mentioned manual workflow.

### Browser add-on (Preferred)

Since I was using a browser to solve these problems, an add-ons would make sense can perform XHR

### Script


Manual workflow can be automated via lots of approaches, but I have chosen to automate it via a browser add-on based on
below reasons.

* Problems at respective platforms are solved at their online portal via a browser.
* Browser

## Demo

## Alternate approaches evaluated


## Links

* [Firefox add-on](https://addons.mozilla.org/en-US/firefox/addon/neet2leet/)
* [GitHub repository](https://github.com/ultimatecoder/neet2leet)

## Appendix-A

I performed below manual workflow to map respective NeetCode problem to a LeetCode problem.

* **Step-1:** Open respective NeetCode problem.
* **Step-2:** Copy title.
* **Step-3:** Open LeetCode
* **Step-4:** Paste copied title into search bar
* **Step-5:** Navigate to respective searched problem matching exact title

## TODO: Attach GIF demonstrating automation

## Appendix-B

I calculated an average time that took to execute manual workflow defined at Appendix-A by executing it 5 times.

| Number    | Time took (in seconds) |
|-----------|------------------------|
| 1.        | 30.26 seconds          |
| 2.        | 27.92 seconds          |
| 3.        | 26.48 seconds          |
| 4.        | 28.96 seconds          |
| 5.        | 24.74 seconds          |
| **Total** | 138.36 seconds         |

Average = Sum of time took for all samples / number of samples
        = 138.36 / 5
        = 27.67 seconds
        = ~28 seconds (rounding up)