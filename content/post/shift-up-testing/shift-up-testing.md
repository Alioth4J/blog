---
title: Shift-up Testing
description: 
date: 2026-12-16
slug: shift-up-testing
image: 
categories:
    - Testing
---

In the age of vibe coding, viewed through the testing pyramid, more of the lower-level tests are written by AI, while the scope of human testing moves upward.  

## Tests humans still have to do
1. Current AI is not yet capable of performing higher-level testing well.
2. When something goes wrong, a human has to take the blame.
3. Humans want to retain “control” over system quality.

## The only testing scope left to humans
The business complexity, variety of forms, and domain specificity of higher-level testing (e2e testing) make current AI unable to perform them well.  

Humans are left to scrape by.  

Manual testing remains the main approach (and may not even be automated testing).  

## Challenges vibe coding brings to testing
Because the code is written by AI, humans don’t know what is going on in its various branches. Once these branches are combined in different ways, they form a messy, state-exploding codebase whose logic nobody understands or knows. E2e testing needs to cover all kinds of paths and branches, making manual testing difficult.  

The cause could be described as a lack of context, or as the difficulty of black-box testing (testing hallucinations in llms / testing a pile of crap).  

## What will testing look like in the future?
- case 1: AI completes the entire software development lifecycle.
- Case 2: Responsible human software engineers fully understand the logics, and test engineers do too. Everything is built on human understanding, because the product’s intended behavior is what humans want.
- Case 3: A slapdash operation, with everything allowed to become however it will.

