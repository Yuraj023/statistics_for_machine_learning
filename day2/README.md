# Central Tendency

## Overview

**Central tendency** refers to statistical measures that describe the
**center or typical value** of a dataset or probability distribution.

The three primary measures are:

1.  **Mean** --- the average
2.  **Median** --- the middle value
3.  **Mode** --- the most frequent value

------------------------------------------------------------------------

# 1. Mean --- The Average

## What it is

The **mean** is the arithmetic average of a set of values.

## Formula

**Mean = Sum of all observations / Number of observations**

In notation:

`Mean = Σxᵢ / n`

where `xᵢ` is each observation and `n` is the number of observations.

## Example

Dataset:

`2, 4, 6, 8, 10`

`Mean = (2 + 4 + 6 + 8 + 10) / 5`

`Mean = 30 / 5 = 6`

**Mean = 6**

## Key characteristic

The mean uses **every observation**, so it is sensitive to extreme
values and outliers.

Example:

`10, 12, 13, 15, 100`

The `100` pulls the mean upward significantly.

## Mean in Probability

For a discrete probability distribution, the mean is the **expected
value**:

`E[X] = Σ x P(X = x)`

This is a probability-weighted average of possible outcomes.

### What to learn

-   Arithmetic mean
-   Mean formula
-   Calculating mean
-   Weighted mean
-   Effect of outliers
-   Expected value

------------------------------------------------------------------------

# 2. Median --- The Middle Value

## What it is

The **median** is the middle value after the data has been arranged in
sorted order.

## Odd Number of Values

Dataset:

`7, 2, 9, 4, 5`

Sort it:

`2, 4, 5, 7, 9`

**Median = 5**

## Even Number of Values

Dataset:

`2, 4, 6, 8`

The two middle values are `4` and `6`.

`Median = (4 + 6) / 2 = 5`

**Median = 5**

## Key characteristic

The median is relatively **robust to outliers**.

Example:

`10, 12, 13, 15, 100`

**Median = 13**

The extreme value `100` does not change the middle position.

## Median in Probability

For a continuous distribution, the median `m` satisfies:

`P(X ≤ m) = 0.5`

Equivalently:

`F(m) = 0.5`

where `F` is the cumulative distribution function (CDF).

### What to learn

-   Sorting data
-   Finding the middle
-   Odd-sized datasets
-   Even-sized datasets
-   Why median resists outliers
-   Median in skewed data
-   Median and the CDF

------------------------------------------------------------------------

# 3. Mode --- The Most Frequent Value

## What it is

The **mode** is the value that occurs most frequently.

## Example

Dataset:

`2, 3, 3, 4, 5`

`3` occurs most often.

**Mode = 3**

## Types of Mode

### Unimodal

One distinct mode.

`1, 2, 2, 3, 4`

Mode = `2`

### Bimodal

Two modes.

`1, 2, 2, 3, 3, 4`

Modes = `2` and `3`

### Multimodal

More than two modes.

### No Distinct Mode

Example:

`1, 2, 3, 4, 5`

No value occurs more frequently than another.

## Mode in Probability

For discrete data, the mode is the value with the highest probability.

For a continuous distribution, the mode corresponds to the **peak of the
probability density function (PDF)**.

### What to learn

-   Frequency
-   Finding the most frequent value
-   Unimodal data
-   Bimodal data
-   Multimodal data
-   No distinct mode
-   Mode in probability distributions

------------------------------------------------------------------------

# Mean vs Median vs Mode

  -------------------------------------------------------------------------
  Measure           Meaning           Main Strength       Outlier
                                                          Sensitivity
  ----------------- ----------------- ------------------- -----------------
  **Mean**          Arithmetic        Uses every          High
                    average           observation         

  **Median**        Middle value      Robust to extreme   Low
                                      values              

  **Mode**          Most frequent     Useful for common   Usually low
                    value             values/categories   
  -------------------------------------------------------------------------

------------------------------------------------------------------------

# One Dataset --- All Three

Dataset:

`2, 3, 3, 4, 8`

### Mean

`(2 + 3 + 3 + 4 + 8) / 5 = 4`

**Mean = 4**

### Median

Sorted data:

`2, 3, 3, 4, 8`

**Median = 3**

### Mode

`3` occurs twice.

**Mode = 3**

Therefore:

-   **Mean = 4**
-   **Median = 3**
-   **Mode = 3**

------------------------------------------------------------------------

# When to Use Each

## Mean

Use the mean when:

-   Data is reasonably symmetric.
-   There are few or no extreme outliers.
-   Every observation should contribute to the average.

## Median

Use the median when:

-   Data is skewed.
-   Outliers are present.
-   You want a robust measure of a typical value.

## Mode

Use the mode when:

-   You want the most common value.
-   Data is categorical.
-   Frequency is important.
-   Multiple peaks may be meaningful.

------------------------------------------------------------------------

# Symmetric Distributions

For a perfectly symmetric, bell-shaped distribution such as the standard
normal distribution:

**Mean = Median = Mode**

All three measures occur at the center.

------------------------------------------------------------------------

# Skewness and Central Tendency

### Right-Skewed Data

A long tail extends toward larger values.

Typically:

**Mode \< Median \< Mean**

### Left-Skewed Data

A long tail extends toward smaller values.

Typically:

**Mean \< Median \< Mode**

These are useful rules of thumb rather than universal laws.

------------------------------------------------------------------------

# Connection to Machine Learning

Central tendency is useful when:

-   Exploring datasets
-   Summarizing features
-   Detecting outliers
-   Handling missing values
-   Understanding feature distributions
-   Comparing groups
-   Preprocessing data
-   Evaluating prediction errors

## Example: Missing Values

Suppose a feature contains:

`10, 12, 13, 15, NaN`

A missing value may sometimes be replaced using the **mean or median**,
depending on the distribution and context.

When strong outliers are present, the **median** can be a safer summary.

------------------------------------------------------------------------

# What You Should Learn

Before moving on, you should be able to:

-   [ ] Define central tendency
-   [ ] Calculate the mean
-   [ ] Calculate the median for odd-sized datasets
-   [ ] Calculate the median for even-sized datasets
-   [ ] Find the mode
-   [ ] Identify unimodal, bimodal, and multimodal data
-   [ ] Explain why outliers affect the mean
-   [ ] Explain why the median is more robust to outliers
-   [ ] Compare mean, median, and mode
-   [ ] Understand expected value as a probability-weighted mean
-   [ ] Understand the median using the CDF
-   [ ] Understand the mode as the peak of a continuous PDF
-   [ ] Recognize how skewness affects mean and median
-   [ ] Recognize practical uses in Machine Learning

------------------------------------------------------------------------

# Quick Summary

  | Concept                         | Remember                                      |
|--------------------------------|-----------------------------------------------|
| **Mean**                       | Add values and divide by the count            |
| **Median**                     | Sort and find the middle                      |
| **Mode**                       | Find the most frequent value                  |
| **Mean + outliers**            | Strongly affected                             |
| **Median + outliers**          | Relatively robust                             |
| **Mode**                       | Can be unimodal, bimodal, or multimodal      |
| **Symmetric bell-shaped data** | Mean = Median = Mode                          |
| **Expected value**             | Probability-weighted average                 |
| **Median in continuous data**  | CDF = 0.5                                     |
> **Core idea:** Mean tells you the mathematical average, median tells
> you the middle of the ordered data, and mode tells you what occurs
> most often.
