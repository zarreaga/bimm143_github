# Class19
Zarina Arreaga

# Background

Pertussis (more commonly known as whooping cough) is a highly contagious
respiratory disease caused by the bacterium Bordetella pertussis. People
of all ages can be infected leading to violent coughing fits followed by
a characteristic high-pitched “whoop” like intake of breath. Children
have the highest risk for severe complications and death. Recent
estimates from the WHO indicate that ~16 million cases and 200,000
infant deaths are due to pertussis annually (Black et al. 2010).

# Investigating pertussis cases by year

> Q1. Using either the archival file (pertussis.csv) or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time. To this plot add a line for the introduction of the first
> pertussis vaccine in 1946. You can use the geom_vline() function to
> add this line.

``` r
cdc <- read.csv("pertussis.csv")

cdc$Cases <- as.numeric(gsub(",", "", cdc$Cases))

library(ggplot2)

ggplot(cdc) +
  aes(x = Year, y = Cases) +
  geom_point() +
  geom_line() +
  geom_vline(xintercept = 1946, col = "blue", linetype = "dashed") +
  scale_y_continuous(labels = scales::label_comma()) +
  labs(
    title = "Pertussis Cases by Year (1922-2025)",
    x = "Year",
    y = "Number of cases"
  )
```

![](Class19_files/figure-commonmark/unnamed-chunk-1-1.png)

# A tale of two vaccines (wP & aP)

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1992 switch to the aP vaccine (DTaP), along with the
> roll-out of “booster shots” in 2005 (Tdap). You can also add a line
> for your birthday or any other notable event that you think might be
> relevant. See example in the hint below. What do you notice about case
> numbers around these events?

After the introduction of the first pertussis vaccine in 1946, there was
a significant decrease in the number of cases. However, after the switch
to the aP vaccine in 1992, there was a noticeable increase in cases that
continued until the booster shots came out in 2005.There was a slight
decrease in cases with the booster shots, but they still remained high
compared to the period before 1992. This suggests that while vaccines
have been effective in reducing cases, changes in vaccine formulations
and schedules can impact disease prevalence.

``` r
library(ggplot2)

ggplot(cdc) +
  aes(x = Year, y = Cases) +
  geom_point() +
  geom_line() +
 
  geom_vline(xintercept = 1946, col = "blue", linetype = "dashed") +
  annotate("text", x = 1946, y = max(cdc$Cases, na.rm = TRUE), label = "wP (1946)", hjust = -0.1, col = "blue") +
  geom_vline(xintercept = 1992, col = "red", linetype = "dashed") +
  annotate("text", x = 1992, y = max(cdc$Cases, na.rm = TRUE), label = "aP (1992)", hjust = -0.1, col = "red") +
  geom_vline(xintercept = 2005, col = "darkgreen", linetype = "dashed") +
  annotate("text", x = 2005, y = max(cdc$Cases, na.rm = TRUE), label = "Tdap (2005)", hjust = -0.1, col = "darkgreen") +
  geom_vline(xintercept = 2004, col = "magenta", linetype = "dashed") +
  annotate("text", x = 2004, y = max(cdc$Cases, na.rm = TRUE), label = "Birth year(2004)", hjust = 1.1, col = "magenta") +
  scale_y_continuous(labels = scales::label_comma()) +
  labs(
    title = "Pertussis Cases by Year (1922-2025)",
    x = "Year",
    y = "Number of cases"
  ) 
```

![](Class19_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q3. Describe in your own words what happened after the introduction of
> the aP vaccine? Do you have a possible explanation for the observed
> trend? Discuss this with your classmates and/or instructor.

After the introduction of the acellular (aP) vaccine, there was a
noticeable increase in pertussis cases where cases stopped declining and
began to rise again leading to major outbreaks. A possible explanation
for this observed trend is shorter lasting immunity, leading to an
increase in susceptibility among older children and adults that can then
transmit the disease to infants who are too young to be fully
vaccinated. Changes in diagnostic practices and increased awareness of
pertussis may have also contributed to higher reported case numbers.

# Exploring CMI-PB data

``` r
library(jsonlite)

subject <- read_json("https://www.cmi-pb.org/api/subject", simplifyVector = TRUE) 
head(subject, 3)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

There are 87 aP-vaccinated subjects and 85 wP-vaccinated subjects in the
dataset.

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

> Q5. How many Male and Female subjects/patients are in the dataset?

There are 112 Female and 60 Male subjects/patients in the dataset.

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

There is 0 Female American Indian/Alaska Native, 1 Male American
Indian/Alaska Native, 32 Asian Females, 12 Asian Males, 2 Black or
African American Females, 3 Black or African American Males, 15 Females
more than one race, 4 Males more than one race, 1 Native Hawaiian or
Other Pacific Islander Females, 1 Native Hawaiian or Other Pacific
Islander Males, 48 White Females, 32 White Males, 14 Unknown/ Not
reported Females and 7 Unknown or Not Reported Males.

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

> Q7. Using this approach determine (i) the average age of wP
> individuals, (ii) the average age of aP individuals; and (iii) are
> they significantly different?

The average age of wP-vaccinated individuals is 37.57 years and 28.82
years for aP-vaccinated individuals. Yes, they are significantly
different because the wP vaccine was used before 1992, meaning wP-primed
individuals are older than aP-primed individuals.

``` r
library(lubridate)
```

    Attaching package: 'lubridate'

    The following objects are masked from 'package:base':

        date, intersect, setdiff, union

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
subject$age <- today() - ymd(subject$year_of_birth)

ap <- subject |> filter(infancy_vac == "aP")
round(summary(time_length(ap$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      28      29      29      30      36 

``` r
wp <- subject |> filter(infancy_vac == "wP")
round(summary(time_length(wp$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      34      36      38      41      59 

``` r
t.test(time_length(wp$age, "years"), time_length(ap$age, "years"))
```

        Welch Two Sample t-test

    data:  time_length(wp$age, "years") and time_length(ap$age, "years")
    t = 12.918, df = 104.03, p-value < 2.2e-16
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
      7.407351 10.094058
    sample estimates:
    mean of x mean of y 
     37.57555  28.82485 

> Q8. Determine the age of all individuals at time of boost?

``` r
int <- ymd(subject$date_of_boost) - ymd(subject$year_of_birth)
age_at_boost <- time_length(int, "year")
head(age_at_boost)
```

    [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481

``` r
summary(age_at_boost)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      18.83   21.03   25.75   26.09   29.56   51.07 

> Q9. With the help of a faceted boxplot or histogram (see below), do
> you think these two groups are significantly different?

Yes, these two groups are significantly different. The wP-vaccinated
individuals are older than the aP-vaccinated individuals, which is
consistent with the historical timeline of vaccine usage.

``` r
ggplot(subject) +
  aes(time_length(age, "year"), fill = as.factor(infancy_vac)) +
  geom_histogram(show.legend = FALSE) +
  facet_wrap(vars(infancy_vac), nrow = 2) +
  xlab("Age in years")
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](Class19_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
# Complete the API URLs...
specimen <- read_json("https://www.cmi-pb.org/api/specimen", simplifyVector = TRUE)
titer <- read_json("https://www.cmi-pb.org/api/plasma_ab_titer", simplifyVector = TRUE)
```

``` r
meta <- left_join(specimen, subject)
```

    Joining with `by = join_by(subject_id)`

``` r
dim(meta)
```

    [1] 1503   14

``` r
head(meta)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             1         Blood     2          wP         Female
    3                             3         Blood     3          wP         Female
    4                             7         Blood     4          wP         Female
    5                            14         Blood     5          wP         Female
    6                            30         Blood     6          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
             age
    1 14949 days
    2 14949 days
    3 14949 days
    4 14949 days
    5 14949 days
    6 14949 days

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
abdata <- inner_join(titer, meta)
```

    Joining with `by = join_by(specimen_id)`

``` r
dim(abdata)
```

    [1] 52576    21

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  5389 10117 10124 10124 10124 

# Examine IgG Ab titer levels

``` r
igg <- abdata |> filter(isotype == "IgG")
head(igg)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgG                TRUE      PT   68.56614       3.736992
    2           1     IgG                TRUE     PRN  332.12718       2.602350
    3           1     IgG                TRUE     FHA 1887.12263      34.050956
    4          19     IgG                TRUE      PT   20.11607       1.096366
    5          19     IgG                TRUE     PRN  976.67419       7.652635
    6          19     IgG                TRUE     FHA   60.76626       1.096457
       unit lower_limit_of_detection subject_id actual_day_relative_to_boost
    1 IU/ML                 0.530000          1                           -3
    2 IU/ML                 6.205949          1                           -3
    3 IU/ML                 4.679535          1                           -3
    4 IU/ML                 0.530000          3                           -3
    5 IU/ML                 6.205949          3                           -3
    6 IU/ML                 4.679535          3                           -3
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             0         Blood     1          wP         Female
    3                             0         Blood     1          wP         Female
    4                             0         Blood     1          wP         Female
    5                             0         Blood     1          wP         Female
    6                             0         Blood     1          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4                Unknown White    1983-01-01    2016-10-10 2020_dataset
    5                Unknown White    1983-01-01    2016-10-10 2020_dataset
    6                Unknown White    1983-01-01    2016-10-10 2020_dataset
             age
    1 14949 days
    2 14949 days
    3 14949 days
    4 16045 days
    5 16045 days
    6 16045 days

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
ggplot(igg) +
  aes(MFI, antigen) +
  geom_boxplot()
```

![](Class19_files/figure-commonmark/unnamed-chunk-15-1.png)

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others? To help
> address this question you can modify your simple boxplot code above to
> facet by visit (i.e. a proxy for the time of sample collection) and
> limit the x-axis to 0-75 MFI units.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() +
  xlim(0, 75) +
  facet_wrap(vars(visit), nrow = 2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-16-1.png)

The antigens that show differences in the level of IgG antibody titers
recognizing them over time are PT, FHA, and PRN. These antigens are
components of the pertussis bacterium and are known to elicit strong
immune responses. The differences in antibody titers over time may be
due to variations in individual immune responses, the timing of
vaccination, and the waning of immunity. Other antigens may not show
significant differences because they may not be as immunogenic or may
not be present in the same quantities in the vaccine formulations, and
control antigens such as OVA (ovalbumin) and measles do not show
significant changes over time because they are not present in the
pertussis booster vaccine.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  facet_wrap(vars(visit), nrow=2) +
  xlim(0,75) +
  theme_bw()
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
igg |>
ggplot() +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  xlim(0,75) +
  facet_wrap(vars(infancy_vac, visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-18-1.png)

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like. Below I picked
> a “control” antigen (“OVA”, that is not in our vaccines) and a clear
> antigen of interest (“FIM2/3”, one of the key virulence factors
> produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
  aes(x = MFI_normalised,
      y = antigen,
      col = antigen) +
  geom_boxplot(show.legend = FALSE) +
  facet_wrap(vars(visit), nrow = 2) +
  theme_bw()
```

![](Class19_files/figure-commonmark/unnamed-chunk-19-1.png)

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of FIM2/3 and why?

FIM2/3 antibody levels rise after vaccination and then gradually decline
over time, indicating a typical immune response to vaccination. In
contrast, OVA levels remain low and stable, as it is not part of the
pertussis vaccine. Other antigens that follow the trend of FIM2/3
include PT, FHA, and PRN, which are also components of the pertussis
bacterium and elicit strong immune responses. These antigens show
similar patterns of antibody production and waning over time due to
their presence in the vaccine formulations.

> Q17. Do you see any clear difference in aP vs. wP responses?

No, there is no clear difference between the aP and wP responses. Both
groups show a very similar pattern of IgG antibody levels rising after
the booster vaccination which peaks around visit 5 and then gradually
declines over time, with overlapping distributions at each visit.

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Class19_files/figure-commonmark/unnamed-chunk-20-1.png)

# Obtaining CMI-PB RNASeq data

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE) 
```

``` r
#meta <- inner_join(specimen, subject)
ssrna <- inner_join(rna, meta)
```

    Joining with `by = join_by(specimen_id)`

> Q18. Make a plot of the time course of gene expression for IGHG1 gene
> (i.e. a plot of visit vs. tpm).

``` r
ggplot(ssrna) +
  aes(visit, tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](Class19_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q19.: Change your last plot to use x axis of
> planned_day_relative_to_boost and filter to include only days less
> than 100. What do you notice about the expression of this gene
> (i.e. when is it at it’s maximum level)?

IGHG1 gene expression rises sharply after the booster shot, reaches its
maximum level around day 7 post-boost, and then quickly drops back down
toward baseline levels.

``` r
ssrna |>
  filter(planned_day_relative_to_boost < 100) |>
  ggplot() +
  aes(planned_day_relative_to_boost, tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](Class19_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q20. Does this pattern in time match the trend of antibody titer data?
> If not, why not? What peaks first gene expression or antibody levels?

No, the pattern in time does not match the trend of antibody titer data.
Gene expression peaks first around day 7 post-boost, while antibody
levels peak later at day 14 post-boost. This is because gene expression
is an early response to vaccination which leads to the production of
antibodies. Antibodies take additional time to accumulate and remain
elevated longer in the bloodstream because they are long lived.
