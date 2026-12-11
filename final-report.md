Amusement Ride Accident Trends in the Saferparks Dataset
================
Attila Sharipbek, Kaman Chen, and Nerissa Theisen
2026-12-07

- [Background](#background)
  - [Limitations](#limitations)
- [Our Questions](#our-questions)
- [Analysis](#analysis)
  - [Data Set-Up](#data-set-up)
  - [Basic EDA Checks](#basic-eda-checks)
  - [Figures](#figures)
- [Conclusions](#conclusions)
  - [Remaining Questions](#remaining-questions)

## Background

Source: <https://ridesdatabase.org/saferparks/data/>

Amusement park rides are one of the safest options for thrill seekers to
enjoy, as they are heavily regulated in the United States and have
strict safety systems and operating procedures. However, while major
failures are rare, things can still go wrong. It could be due to a
multitude of reasons, including riders not listening to instructions,
lack of training for operators, or a critical mechanical failure.

The amusement ride industry is diverse, including hundreds of different
ride models that all move in unique ways. Many of these rides are
permanently installed at established amusement parks, but some travel
with temporary carnivals and are taken down and rebuilt multiple times
during the year. Unlike permanent parks, where ride operators will work
in their roles for multiple months, some carnivals have a different set
of staff at each location, who will only work for a few days or weeks.

In 2000, a non-profit public service organization called “Saferparks”
was formed to help prevent amusement ride accidents through research,
information sharing, and public policy. The organization is no longer
active, but the data they collected in the past has been uploaded to
RidesDatabase.org for the public to view.

In the United States, amusement rides are primarily regulated at a state
level. As a result, there is no national record of ride accidents. In
2000, 2002, 2004, 2006, 2007, and 2017, Saferparks submitted public
record requests to U.S. state and federal safety agencies that regulate
amusement rides, asking for data on ride-related accidents and injuries.
They compiled the responses into two separate datasets: a 2017 dataset
and a “legacy” dataset. The 2017 dataset includes 8351 reports that
mainly occurred between 2011 and 2016, while the “legacy” dataset
includes 14937 reports that occurred before 2010. For our work, we
looked at the non-random sample of 23,288 reported amusement device
accidents from the combined Saferparks 2017 and legacy datasets.

The variables in the dataset are:

| Variable               | Meaning                                           |
|------------------------|---------------------------------------------------|
| `acc_id`               | Unique accident report ID                         |
| `acc_date`             | Date of the accident                              |
| `acc_state`            | State where the accident happened                 |
| `acc_city`             | City where the accident happened                  |
| `fix_port`             | Fixed-site (F) or portable (P) device             |
| `bus_type`             | Type of business operating the device             |
| `industry_sector`      | Industry sector (e.g. recreation, amusement park) |
| `device_category`      | Broad device group (e.g. inflatable, water ride)  |
| `device_type`          | Specific device type (e.g. inflatable slide)      |
| `tradename_or_generic` | Trade name or generic name of the device          |
| `manufacturer`         | Device manufacturer                               |
| `num_injured`          | Number of people injured in the accident          |
| `age_youngest`         | Age of the youngest injured person                |
| `gender`               | Gender of the injured person(s)                   |
| `acc_desc`             | Description of the accident                       |
| `injury_desc`          | Description of the injuries                       |
| `report`               | The report of the accident, if available          |
| `category`             | Accident category (what went wrong)               |
| `mechanical`           | Mechanical cause                                  |
| `op_error`             | Operator error                                    |
| `employee`             | Employee involved                                 |
| `notes`                | Additional notes about the accident               |

Our main quantities of interest are the number of reported accidents per
ride type and venue type, the share of those accidents that are severe
for each ride type, and the proportion of those accidents caused by
mechanical and operator error.

### Limitations

The information in the database comes from government agencies, but it
is not built as a complete or consistent record of accidents in the
United States. Only half of the U.S. state agencies responded to
requests for records. The agencies that did respond formatted data in
various ways, and in nearly all cases, the accident descriptions were
written by the owners or operators of the amusement rides. Additionally,
state regulations vary, and states with stricter regulations will
naturally maintain more accident records. These inconsistencies lead to
certain accidents not being included in the dataset, missing fields, and
variation in descriptions. Our findings may differ from actual national
trends and they should only be considered within the context of the
Saferparks dataset.

The dataset didn’t include variables regarding the severity of
accidents. We define “serious accident” based on the keywords in the
injury description (`injury_desc`). The key phrases for a “serious
accident” are: “death,” “died,” “fatal,” killed, “paraly,” “brain,”
“skull,” “fractur,” “broken,” “spinal,” “coma,” “amputat,” “hospitaliz,”
“surgery,” “intensive care,” “critical,” “cardiac arrest,” and “drown.”
However, the accident descriptions in the dataset are short, written by
operators, and have not been systematically organized. Some severe
accidents may be missed because their description does not include one
of the above keywords.

Since the dataset only includes accidents that occurred before 2017, it
does not reflect current trends. There are also limitations within the
time period it covers. Most of the information is from either 1999-2007
or 2011-2016, so records from years before or in between those periods
are not properly represented.

## Our Questions

Which types of rides are responsible for the most severe accidents in
the Saferparks dataset, and do accidents caused by mechanical failure
lead to more severe results? Additionally, are the accidents at
carnivals more or less likely to be severe, caused by mechanical
failure, or caused operator error than accidents at permanent parks?

## Analysis

### Data Set-Up

``` r
old_data <- read_csv("./data/ride-data-old.csv")
```

    ## Rows: 14937 Columns: 23
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (17): acc_date, acc_state, acc_city, fix_port, source, bus_type, industr...
    ## dbl  (6): acc_id, num_injured, age_youngest, mechanical, op_error, employee
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
new_data <- read_csv("./data/ride-data-new.csv")
```

    ## Rows: 8351 Columns: 23
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (17): acc_date, acc_state, acc_city, fix_port, source, bus_type, industr...
    ## dbl  (6): acc_id, num_injured, age_youngest, mechanical, op_error, employee
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
df_data <- bind_rows(old_data, new_data) %>%
  mutate(acc_date = as.Date(acc_date, format = "%m/%d/%Y")) 
```

### Basic EDA Checks

``` r
df_data %>%
  glimpse()
```

    ## Rows: 23,288
    ## Columns: 23
    ## $ acc_id               <dbl> 1005755, 1005754, 1005753, 1004578, 1007272, 9189…
    ## $ acc_date             <date> 2009-09-12, 2009-06-28, 2009-05-30, 2009-04-17, …
    ## $ acc_state            <chr> "WI", "WI", "WI", "WA", "CA", "FL", "CA", "CA", "…
    ## $ acc_city             <chr> "Green Bay", "Madison", "Wisconsin Dells", "Puyal…
    ## $ fix_port             <chr> "F", "P", "F", "P", "F", "P", "F", "F", "F", "F",…
    ## $ source               <chr> "Wisconsin Dept. of Commerce, Safety and Building…
    ## $ bus_type             <chr> "Amusement park", "Unknown", "Amusement park", "C…
    ## $ industry_sector      <chr> "recreation", "amusement ride", "recreation", "am…
    ## $ device_category      <chr> "play equipment", "spinning", "go-kart", "spinnin…
    ## $ device_type          <chr> "Slide", "Ferris/gondola wheel", "Go-kart", "Swin…
    ## $ tradename_or_generic <chr> "dry slide", "ferris wheel", "go kart", "Lolli Sw…
    ## $ manufacturer         <chr> "Magic Mountain", NA, NA, "Zamperla", "In-house",…
    ## $ num_injured          <dbl> 1, 2, 1, 14, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, …
    ## $ age_youngest         <dbl> NA, NA, 8, NA, 44, 17, 19, 51, 38, 33, 40, 77, 21…
    ## $ gender               <chr> NA, NA, NA, NA, "F", "F", "M", "F", "F", "F", "U"…
    ## $ acc_desc             <chr> "Rider was riding down slide, stopped, stood up t…
    ## $ injury_desc          <chr> "chin, ribs", "Minor injuries", "Fracture, bruisi…
    ## $ report               <chr> NA, NA, NA, NA, NA, "https://ridesdatabase.org/ac…
    ## $ category             <chr> "Impact: hit something in participatory attractio…
    ## $ mechanical           <dbl> NA, 1, NA, 1, NA, 1, NA, NA, NA, NA, NA, NA, NA, …
    ## $ op_error             <dbl> NA, 1, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA…
    ## $ employee             <dbl> NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, N…
    ## $ notes                <chr> NA, "http://wisinfo.biz/ic/caspio/amusementpark.h…

``` r
df_data %>%
  summary()
```

    ##      acc_id           acc_date              acc_state          acc_city    
    ##  Min.   : 897352   Min.   :1986-01-03   Length   :23288   Length   :23288  
    ##  1st Qu.: 906997   1st Qu.:2001-07-28   N.unique :   43   N.unique : 1041  
    ##  Median : 916946   Median :2005-06-26   N.blank  :    0   N.blank  :    0  
    ##  Mean   : 943926   Mean   :2006-09-04   Min.nchar:    2   Min.nchar:    3  
    ##  3rd Qu.:1002967   3rd Qu.:2013-05-23   Max.nchar:    2   Max.nchar:   20  
    ##  Max.   :1009907   Max.   :2017-07-26                     NAs      : 7045  
    ##                                                                            
    ##       fix_port           source           bus_type      industry_sector 
    ##  Length   :23288   Length   :23288   Length   :23288   Length   :23288  
    ##  N.unique :    3   N.unique :   38   N.unique :   17   N.unique :    4  
    ##  N.blank  :    0   N.blank  :    0   N.blank  :    0   N.blank  :    0  
    ##  Min.nchar:    1   Min.nchar:   12   Min.nchar:    4   Min.nchar:    7  
    ##  Max.nchar:    1   Max.nchar:   57   Max.nchar:   29   Max.nchar:   14  
    ##  NAs      :   74                                                        
    ##                                                                         
    ##   device_category     device_type    tradename_or_generic    manufacturer  
    ##  Length   :23288   Length   :23288   Length   :23288      Length   :23288  
    ##  N.unique :   21   N.unique :   92   N.unique :  545      N.unique :  389  
    ##  N.blank  :    0   N.blank  :    0   N.blank  :    0      N.blank  :    0  
    ##  Min.nchar:    7   Min.nchar:    4   Min.nchar:    3      Min.nchar:    2  
    ##  Max.nchar:   23   Max.nchar:   26   Max.nchar:   32      Max.nchar:   41  
    ##                                                           NAs      : 5980  
    ##                                                                            
    ##   num_injured      age_youngest          gender           acc_desc    
    ##  Min.   : 0.000   Min.   :  0.00   Length   :23288   Length   :23288  
    ##  1st Qu.: 1.000   1st Qu.:  9.00   N.unique :    5   N.unique :21041  
    ##  Median : 1.000   Median : 16.00   N.blank  :    0   N.blank  :    0  
    ##  Mean   : 1.089   Mean   : 22.36   Min.nchar:    1   Min.nchar:   NA  
    ##  3rd Qu.: 1.000   3rd Qu.: 34.00   Max.nchar:    1   Max.nchar:   NA  
    ##  Max.   :99.000   Max.   :110.00   NAs      :  734   NAs      :   21  
    ##  NAs    :2        NAs    :3603                                        
    ##     injury_desc          report           category       mechanical   
    ##  Length   :23288   Length   :23288   Length   :23288   Min.   :1      
    ##  N.unique : 9645   N.unique :  350   N.unique :   50   1st Qu.:1      
    ##  N.blank  :    0   N.blank  :    0   N.blank  :    0   Median :1      
    ##  Min.nchar:    2   Min.nchar:   56   Min.nchar:    5   Mean   :1      
    ##  Max.nchar:  683   Max.nchar:   65   Max.nchar:   54   3rd Qu.:1      
    ##  NAs      : 2216   NAs      :22936                     Max.   :1      
    ##                                                        NAs    :21954  
    ##     op_error        employee           notes      
    ##  Min.   :1       Min.   :0.000   Length   :23288  
    ##  1st Qu.:1       1st Qu.:0.000   N.unique : 1484  
    ##  Median :1       Median :1.000   N.blank  :    0  
    ##  Mean   :1       Mean   :0.685   Min.nchar:   NA  
    ##  3rd Qu.:1       3rd Qu.:1.000   Max.nchar:   NA  
    ##  Max.   :1       Max.   :1.000   NAs      :16188  
    ##  NAs    :22861   NAs    :23161

The Saferparks dataset includes 23,288 ride accidents. Information about
each accident is split up into 23 columns: `acc_id`, `acc_date`,
`acc_state`, `acc_city`, `fix_port`, `source`, `bus_type`,
`industry_sector`, `device_category`, `device_type`,
`tradename_or_generic`, `manufacturer`, `num_injured`, `age_youngest`,
`gender`, `acc_desc`, `injury_desc`, `report`, `category`, `mechanical`,
`op_error`, `employee`, and `notes`. Most of the variables are character
variables. The majority of the actual accident descriptions, stored in
`acc_desc`, are unique.

All of the accidents included occurred between January 3, 1986 and July
26, 2017, and 1041 cities across 43 states are represented. There are
545 different ride models by 389 different manufacturers in the dataset.

Interestingly, although the median number of people injured per accident
is 1, and the average is 1.089, that number can reach up to 99. When we
looked closer at this column, we found that this value applied to 11
incidents. This looks unusual and may indicate a data error. A possible
explanation is that 99 is a cap for amusement ride reports, so the true
number of injured people may have been higher. This needs to be
confirmed in the data documentation before drawing conclusions from
these extreme values.

Something else to note is that many of the columns have NAs. `report`,
`mechanical`, `op_error`, and `employee` all have over 20,000 NAs.
Missing values in the `report` column indicate that there is no public
report available for that accident. For the other columns, missing
values tell us that there was no mechanical failure involved, operator
error involved, or employee injured. If any of those cases are true, it
will be marked with a “1” in the respective column.

### Figures

``` r
severe_words <- "death|died|fatal|kill|paraly|brain|skull|fractur|broken|spinal|coma|amputat|hospitaliz|surgery|intensive care|life-threatening|critical|cardiac arrest|drown|severe"

maxinjured <- 
  quantile(df_data$num_injured, 0.99, na.rm = TRUE)

df_data2 <- 
  df_data %>%
  mutate(severe = str_detect(str_to_lower(injury_desc), severe_words), 
         maxinjured = num_injured > maxinjured)

Deviceacc <- df_data2 %>%
  group_by(device_category) %>%
  summarize(accidents = n(),
            injured   = sum(num_injured, na.rm = TRUE),
            avginjured = injured / accidents,
            severecount = sum(severe),
            maxinjuryc = sum(maxinjured),
            severate = severecount / accidents,
            maxinjuryrate = maxinjuryc / accidents) %>%
  ungroup() %>% 
  arrange(desc(accidents))

accident_counts <- Deviceacc %>%
ggplot(aes(reorder (device_category, accidents), accidents )) +
  geom_col(fill = '#F0E442') +
  geom_text(aes(label = accidents), size = 3, hjust = 1) +
  coord_flip() +
  theme_minimal() +
  labs(
    title = "Accidents by Device Category",
    x = "Device Category",
    y = "Accident Count"
  )

devicese <- df_data2 %>%
  filter(!is.na(device_category)) %>%
  group_by(device_category) %>%
  summarise(n = n(), severecount = sum(severe, na.rm = TRUE), 
            severrate = severecount / n) %>%
  ungroup() %>%
 filter(n >= 30) %>%
  arrange(desc(severecount)) 

severe_counts <- devicese %>%
  ggplot(aes(reorder(device_category, severecount), severecount)) +
  geom_col(fill = '#F0E442') +
  geom_text(aes(label = severecount), size = 3, hjust = 1) +
  coord_flip() +
  theme_minimal() +
  labs(
    x = "Device Category", 
    y = "Severe Accident Count"
  )

accident_counts + severe_counts
```

![](final-report_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

The dataset includes devices in multiple categories, and some have many
more accidents than others. Water slides have the most accidents with
5184 cases, followed by coasters with 3935, spinning rides with 2921, go
karts with 2392, water rides with 1698, and cars/track rides with 1614.
After the top six categories, the gap of accident counts between most of
the device categories becomes much smaller, from over 1000 to under 100.

The reason that certain categories have so many accidents in the dataset
compared to others isn’t necessarily because they are more dangerous. It
may be because they are more popular and common than other categories or
they are less specific and cover a wider set of devices. A higher
proportion of severe accidents is a better indication of safety issues.
In our EDA outside of this report, we found that the device types with
the largest percentages of severe accidents were not traditional
amusement rides, but instead things such as inflatables, challenge
activities, wave devices, and trampolines, all of which give much more
control to the user.

For severe accident counts, the top three categories are far ahead of
the rest. Water slides have the most with 254, followed by spinning
rides with 223, and coasters with 214. The fourth category is
inflatables with 124, which is a large drop. The top three are the same
categories as the overall counts, but the order is different. Spinning
ranks above coasters for severe accidents. Inflatables also jumped from
tenth to fourth.

``` r
device_mech <- df_data %>%
  drop_na(device_category) %>%
  mutate(mechanical = replace_na(mechanical, 0)) %>%   # blank = not mechanical
  group_by(device_category) %>%
  summarise(
    n = n(),
    total_mech_error = sum(mechanical),
    mech_percent = mean(mechanical) * 100,
    mech_lo = (mean(mechanical) - qnorm(0.975) * sd(mechanical) / sqrt(n())) * 100,
    mech_up = (mean(mechanical) + qnorm(0.975) * sd(mechanical) / sqrt(n())) * 100
  ) %>%
  filter(n >= 100) %>%
  mutate(
    mech_lo = pmax(mech_lo, 0),
    label = paste0(device_category, " (n = ", n, ")")
  )

device_mech %>%
  ggplot(aes(x = fct_reorder(label, mech_percent), y = mech_percent)) +
  geom_col(fill = "steelblue") +
  geom_errorbar(aes(ymin = mech_lo, ymax = mech_up), width = 0.3) +
  coord_flip() +
  labs(
    x = "Device Category",
    y = "% of Accidents Caused by Mechanical Failure"
  ) +
  theme_minimal()
```

![](final-report_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

For the device types with the highest number of accidents (over 100),
the estimated percentage of accidents caused by mechanical failure is
always below 20%. However, the confidence interval for the device type
with the highest percentage, vertical drops, includes values over 20%.

Vertical drops, pendulums, and water rides have the highest percentage
of accidents caused by mechanical failure. Interestingly, while water
rides have the fifth highest percentage of severe accidents, vertical
drops and pendulums have some of the lowest.

None of the 95% confidence intervals for the percentages include zero.
However, there is a lot of overlap between categories, so these trends
are not concrete.

``` r
rides_only <- df_data %>%
  filter(bus_type == "Amusement park" | bus_type == "Carnival or rental") %>%
  filter(industry_sector == "amusement ride") 

rides_only %>%
  ggplot(aes(x = bus_type)) + 
  geom_bar(fill="lightblue") + 
  theme_minimal() +
  labs(x = "Venue Type", y = "Accident Count")
```

![](final-report_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

The Saferparks dataset includes information on about 9,700 amusement
ride accidents at amusement parks and about 1,300 amusement ride
accidents at carnivals or rentals. Differing regulations for accident
reports between permanent parks and carnivals in some states and the
fact that permanent parks see more visitors and are open for longer than
carnivals may contribute to the disparity in numbers.

``` r
rides_only <- rides_only %>%
  group_by(bus_type) %>%
  mutate(n = n()) %>%
  mutate(
    median_num_injured = median(num_injured, na.rm = TRUE),
    avg_num_injured = sum(num_injured, na.rm = TRUE) / n,
    mech_error_percent = (sum(mechanical, na.rm = TRUE) / n) * 100,
    op_error_percent = (sum(op_error, na.rm = TRUE) / n) * 100
    ) 

rides_only_severe <- rides_only %>%
  filter(str_detect(
    injury_desc, 
    severe_words
  )) 

amusement_count <- rides_only %>%
  filter(bus_type == "Amusement park") %>%
  nrow()

carnival_count <- rides_only %>%
  filter(bus_type == "Carnival or rental") %>%
  nrow()


rides_only_severe %>%
  group_by(bus_type) %>%
  mutate(severe_percent = case_when(
    bus_type == "Amusement park" ~ (n() / amusement_count) * 100,
    bus_type == "Carnival or rental" ~ (n() / carnival_count) * 100
  )) %>%
  ggplot(aes(x = bus_type, y = severe_percent)) +
  geom_col(position = "dodge", fill = "purple") + 
  theme_minimal() +
  labs(
    x = "Venue Type",
    y = "% of Severe Accidents"
    )
```

![](final-report_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->

The percentage of accidents that we consider to be severe is very low
for both carnivals and amusement parks. It is under 1% for amusement
parks, at about 0.6%. Carnivals have a higher percentage of severe
accidents by about 2%.

``` r
rides_only_zeroes <- rides_only %>%
  mutate(
    mechanical = replace_na(mechanical, 0), 
    op_error = replace_na(op_error, 0)
    )

sev_count_a <- rides_only_severe %>%
  filter(bus_type == "Amusement park") %>%
  nrow()

sev_count_c <- rides_only_severe %>%
  filter(bus_type == "Carnival or rental") %>%
  nrow()

sev_percent_a <- sev_count_a / amusement_count

sev_percent_c <- sev_count_c / carnival_count

sev_se <- sqrt(
  (sev_percent_a * (1 - sev_percent_a) / amusement_count) +
  (sev_percent_c * (1 - sev_percent_c) / amusement_count)
)

rides_only_zeroes %>%
  summarize(
    sev_lo = ((sev_percent_c - sev_percent_a) - qnorm(1 - (1 - 0.95) / 2) * 
      sev_se) * 100,
    sev_up = ((sev_percent_c - sev_percent_a) + qnorm(1 - (1 - 0.95) / 2) * 
      sev_se) * 100,
    estimated_difference = (sev_percent_c - sev_percent_a) * 100
  ) %>%
  select(sev_lo, sev_up, estimated_difference) %>%
  slice(1, )
```

    ## # A tibble: 1 × 3
    ##   sev_lo sev_up estimated_difference
    ##    <dbl>  <dbl>                <dbl>
    ## 1   4.05   5.23                 4.64

The 95% confidence interval for the difference between percentages of
accidents that were severe at amusement parks and carnivals indicates
significant statistical difference, as it does not include zero. It only
encompasses positive numbers, which correlate to a greater percentage
for carnivals. The interval spans from about 1.739 to about 2.446.

``` r
mech_error_plot <- rides_only %>%
  group_by(bus_type) %>%
  ggplot(aes(x = bus_type, y = mech_error_percent)) +
  geom_col(position = "dodge", fill = "lightgreen") + 
  theme_minimal() +
  labs(
    title = "Mechanical Failure",
    x = "Venue Type",
    y = "% of Accidents Caused by Mechanical Failure"
    )

op_error_plot <- rides_only %>%
  group_by(bus_type) %>%
  ggplot(aes(x = bus_type, y = op_error_percent)) +
  geom_col(position = "dodge", fill = "lightpink") +
  theme_minimal() +
  labs(
    title = "Operator Error",
    x = "Venue Type",
    y = "% of Accidents Caused by Operator Error"
    )

mech_error_plot + op_error_plot
```

![](final-report_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

The dataset indicates whether each accident was caused by mechanical or
operator error. If it was not caused by either, it is assumed to be
rider error or, while less likely, another external factor such as
extreme weather. The percentage of ride accidents at amusement parks
caused by mechanical error is about 15% lower than the percentage caused
by mechanical error at carnivals. The percentage caused by operator
error at amusement parks is about 7% lower than the percentage caused by
operator error at carnivals.

``` r
rides_only_zeroes <- rides_only %>%
  mutate(
    mechanical = replace_na(mechanical, 0), 
    op_error = replace_na(op_error, 0)
    )

mech_vals_a <- rides_only_zeroes %>%
  filter(bus_type == "Amusement park") %>%
  summarize(p = mean(mechanical), n = sum(mechanical))

mech_vals_c <- rides_only_zeroes %>%
  filter(bus_type == "Carnival or rental") %>%
  summarize(p = mean(mechanical), n = sum(mechanical))

op_vals_a <- rides_only_zeroes %>%
  filter(bus_type == "Amusement park") %>%
  summarize(p = mean(op_error), n = sum(op_error))

op_vals_c <- rides_only_zeroes %>%
  filter(bus_type == "Carnival or rental") %>%
  summarize(p = mean(op_error), n = sum(op_error))

mech_se <- sqrt(
  (mech_vals_c$p * (1 - mech_vals_c$p) / mech_vals_c$n) +
  (mech_vals_a$p * (1 - mech_vals_a$p) / mech_vals_a$n)
)

op_se <- sqrt(
  (op_vals_c$p * (1 - op_vals_c$p) / op_vals_c$n) +
  (op_vals_a$p * (1 - op_vals_a$p) / op_vals_a$n)
)

mech_percent_a <- rides_only_zeroes %>%
  filter(bus_type == "Amusement park") %>%
  summarize(mech_error_percent = first(mech_error_percent)) %>%
  pull()

mech_percent_c <- rides_only_zeroes %>%
  filter(bus_type == "Carnival or rental") %>%
  summarize(mech_error_percent = first(mech_error_percent)) %>%
  pull()

op_percent_a <- rides_only_zeroes %>%
  filter(bus_type == "Amusement park") %>%
  summarize(mech_error_percent = first(op_error_percent)) %>%
  pull()

op_percent_c <- rides_only_zeroes %>%
  filter(bus_type == "Carnival or rental") %>%
  summarize(mech_error_percent = first(op_error_percent)) %>%
  pull()

rides_only_zeroes %>%
  summarize(
    mech_lo = ((mech_vals_c$p - mech_vals_a$p) - qnorm(1 - (1 - 0.95) / 2) * 
      mech_se) * 100,
    mech_up = ((mech_vals_c$p - mech_vals_a$p) + qnorm(1 - (1 - 0.95) / 2) * 
      mech_se) * 100,
    estimated_difference = mech_percent_c - mech_percent_a
  ) %>%
  select(mech_lo, mech_up, estimated_difference) %>%
  slice(1, )
```

    ## # A tibble: 1 × 3
    ##   mech_lo mech_up estimated_difference
    ##     <dbl>   <dbl>                <dbl>
    ## 1    10.5    20.8                 15.6

``` r
rides_only_zeroes %>%
  summarize(
    op_lo = ((op_vals_c$p - op_vals_a$p) - qnorm(1 - (1 - 0.95) / 2) * 
      op_se) * 100,
    op_up = ((op_vals_c$p - op_vals_a$p) + qnorm(1 - (1 - 0.95) / 2) * 
      op_se) * 100,
    estimated_difference = op_percent_c - op_percent_a
  ) %>%
  select(op_lo, op_up, estimated_difference) %>%
  slice(1, )
```

    ## # A tibble: 1 × 3
    ##   op_lo op_up estimated_difference
    ##   <dbl> <dbl>                <dbl>
    ## 1  1.47  12.5                 7.01

The 95% confidence intervals of the differences between mechanical
failure and operator error percentages at amusement parks and carnivals
indicate significant statistical difference since neither of them
include zero. The confidence interval for mechanical failure spans from
about 10.519 to about 20.754, while the confidence interval for operator
error spans from about 1.472 to about 12.545.

## Conclusions

Water slides, spinning rides, and roller coasters have the highest
amount of severe accidents in the Saferparks dataset, while vertical
drops, alpine activities, and float attractions have the least amount of
severe accidents. Although it may seem like something as serious as a
mechanical failure would lead to worse injuries, we did not find a
correlation. There was a lot of overlap between the 95% confidence
intervals of the percentages of severe accidents by device type, which
makes the trends somewhat unclear, but the two categories with the
highest percentages did not overlap with anything else. We can
confidently assess that vertical drops and pendulums have the highest
rates of mechanical failure, but they had some of the lowest numbers of
severe accidents.

While carnivals have less accidents in the Saferparks dataset, they have
a greater proportion of severe accidents. About 0.6% of the accidents
that occurred at amusement parks were severe, while about 2% of the
accidents that occurred at carnivals were severe. Carnivals also have a
greater proportion of accidents caused by mechanical failure or operator
error, with a 15% and 7% difference from amusement parks, respectively.
This could be explained by greater stress on rides that are constantly
being rebuilt and lack of sufficient training for workers who will only
be operating the rides for a brief period of time. All of the
differences between amusement parks and carnivals were confirmed to be
statistically significant, as their confidence intervals did not include
zero.

### Remaining Questions

The Saferparks dataset contains more information on trends than we
explored in this project. We only looked at differences between device
types, but it would also be interesting to consider the differences
between manufacturers. Which manufacturers represented the most
accidents in the dataset, and how many of those accidents were caused by
mechanical failure? Which manufacturs have the most severe accidents?

The disparities in the data for carnivals and amusement parks also
brings up questions that would not be able to be answered with the
dataset alone. What is actually behind the increase in mechanical
failures and operator error at carnivals? Are certain types of accidents
happening more at carnivals, and is that leading to more severe results?
Are these trends between carnivals and amusement parks still reflected
today?
