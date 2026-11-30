# National Park Deaths Analysis
Helena Tjahjadi

# Introduction

For this project, I will be using mortality data published by the
National Park Service (NPS). The dataset contains information about
reported deaths in national parks and other NPS sites from 2007 to
February 2026.

The questions I will be answering in this analysis are:

1.  What is the leading cause of death in national parks?
2.  Which national park has the highest number of deaths?
3.  What is the leading cause of death at each national park?
4.  Are people of a certain age group or sex more likely to die from
    medical related causes in national parks?

# Data

``` python
import pandas as pd

data = pd.read_csv("nps_data.csv")

data.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | ID | Incident Date | Park Name | Cause of Death | Cause of Death Group \n(Used in the NPS Mortality Dashboard) | Intent | Outcome | Sex | AgeRange | Activity |
|----|----|----|----|----|----|----|----|----|----|----|
| 0 | 1654 | 1/1/2007 | Glen Canyon National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal injury | Male | 65+ | Not Reported |
| 1 | 1812 | 1/22/2007 | Golden Gate National Recreation Area | Drowning | Drowning | Unintentional | Fatal injury | Male | Not Reported | Vessel Related |
| 2 | 1813 | 1/22/2007 | Golden Gate National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal injury | Male | Not Reported | Vessel Related |
| 3 | NaN | 1/29/2007 | Natchez Trace Parkway | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal injury | Female | 15-24 | Driving |
| 4 | NaN | 1/29/2007 | Natchez Trace Parkway | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal injury | Female | 45-54 | Driving |

</div>

``` python
data.shape
```

    (4931, 10)

``` python
data.info()
```

    <class 'pandas.DataFrame'>
    RangeIndex: 4931 entries, 0 to 4930
    Data columns (total 10 columns):
     #   Column                                                        Non-Null Count  Dtype
    ---  ------                                                        --------------  -----
     0   ID                                                            2235 non-null   str  
     1   Incident Date                                                 4931 non-null   str  
     2   Park Name                                                     4931 non-null   str  
     3   Cause of Death                                                4931 non-null   str  
     4   Cause of Death Group 
    (Used in the NPS Mortality Dashboard)   4931 non-null   str  
     5   Intent                                                        4931 non-null   str  
     6   Outcome                                                       4931 non-null   str  
     7   Sex                                                           4931 non-null   str  
     8   AgeRange                                                      4931 non-null   str  
     9   Activity                                                      4931 non-null   str  
    dtypes: str(10)
    memory usage: 920.7 KB

``` python
data.describe()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | ID | Incident Date | Park Name | Cause of Death | Cause of Death Group \n(Used in the NPS Mortality Dashboard) | Intent | Outcome | Sex | AgeRange | Activity |
|----|----|----|----|----|----|----|----|----|----|----|
| count | 2235 | 4931 | 4931 | 4931 | 4931 | 4931 | 4931 | 4931 | 4931 | 4931 |
| unique | 2021 | 3028 | 206 | 47 | 15 | 4 | 2 | 3 | 8 | 40 |
| top | LNT | 6/14/2012 | Lake Mead National Recreation Area | Drowning | Drowning | Unintentional | Fatal Injury | Male | 65+ | Not Reported |
| freq | 215 | 13 | 380 | 876 | 877 | 2746 | 3580 | 3667 | 862 | 962 |

</div>

``` python
data.isna().sum()
```

    ID                                                               2696
    Incident Date                                                       0
    Park Name                                                           0
    Cause of Death                                                      0
    Cause of Death Group \n(Used in the NPS Mortality Dashboard)        0
    Intent                                                              0
    Outcome                                                             0
    Sex                                                                 0
    AgeRange                                                            0
    Activity                                                            0
    dtype: int64

Immediately, the biggest issue I noticed is the large number of null
values in the ID column. Given that the ID column is supposedly the
unique identifier for the row, this presents a challenge to fix during
cleaning.

``` python
data.nunique(dropna = False)
```

    ID                                                               2022
    Incident Date                                                    3028
    Park Name                                                         206
    Cause of Death                                                     47
    Cause of Death Group \n(Used in the NPS Mortality Dashboard)       15
    Intent                                                              4
    Outcome                                                             2
    Sex                                                                 3
    AgeRange                                                            8
    Activity                                                           40
    dtype: int64

``` python
data.columns.tolist()
```

    ['ID',
     'Incident Date',
     'Park Name',
     'Cause of Death',
     'Cause of Death Group \n(Used in the NPS Mortality Dashboard) ',
     'Intent',
     'Outcome',
     'Sex',
     'AgeRange',
     'Activity']

``` python
data['ID'].value_counts(dropna = False)
```

    ID
    NaN     2696
    LNT      215
    1654       1
    1812       1
    1813       1
            ... 
    1480       1
    189        1
    1409       1
    168        1
    860        1
    Name: count, Length: 2022, dtype: int64

``` python
data['Incident Date'].value_counts(dropna = False)
```

    Incident Date
    6/14/2012    13
    7/8/2021      8
    1/29/2009     7
    9/14/2015     7
    7/30/2017     7
                 ..
    1/28/2026     1
    1/31/2026     1
    2/6/2026      1
    2/9/2026      1
    2/17/2026     1
    Name: count, Length: 3028, dtype: int64

``` python
data['Park Name'].value_counts(dropna = False)
```

    Park Name
    Lake Mead National Recreation Area                380
    Grand Canyon National Park                        227
    Yosemite National Park                            204
    Blue Ridge Parkway                                195
    Natchez Trace Parkway                             189
                                                     ... 
    Monocacy National Battlefield                       1
    Vicksburg National Military Park                    1
    San Juan National Historic Site                     1
    Martin Luther King Jr National Historical Park      1
    Tule Springs Fossil Beds National Monument          1
    Name: count, Length: 206, dtype: int64

``` python
data['Cause of Death'].value_counts()
```

    Cause of Death
    Drowning                                  876
    Motor Vehicle Crash                       843
    Undetermined                              834
    Suicide                                   658
    Fall                                      514
    Medical - During physical activity        321
    Medical - Not during physical activity    242
    Medical - Unknown                          85
    Hyperthermia                               83
    Aircraft incident                          77
    Homicide                                   52
    Vessel Incident                            47
    Hypothermia                                46
    Avalanche                                  41
    Poisoning - drugs                          24
    Bicycle only crash                         23
    Falling tree/branch                        22
    Poisoning - Drugs                          21
    Rockfall                                   20
    Flash flood                                14
    Widlife incident                           10
    Asphyxiation                                8
    Poisoning - Carbon monoxide                 6
    Lightning strike                            6
    Other                                       6
    Firearm                                     5
    Skiing Incident                             5
    Electrocution                               4
    Train crash                                 4
    Lightning Strike                            4
    Poisoning - alcohol                         4
    Horseback riding incident                   3
    Fire/Burn                                   3
    Falling Ice                                 2
    Skateboard Incident                         2
    Collapsing earth/sand                       2
    Fire/burn                                   2
    Legal Intervention                          2
    Struck by/against                           2
    Poisoning - other                           1
    Trolly crash                                1
    Snowboard Incident                          1
    Snowmobile Incident                         1
    Water diving incident                       1
    Altitude                                    1
    Horseback riding Incident                   1
    Drowning (water vessel)                     1
    Name: count, dtype: int64

``` python
data['Cause of Death Group \n(Used in the NPS Mortality Dashboard) '].value_counts(dropna = False)
```

    Cause of Death Group \n(Used in the NPS Mortality Dashboard) 
    Drowning                                  877
    Motor Vehicle Crash                       843
    Undetermined                              834
    Suicide                                   658
    Fall                                      514
    Medical - During physical activity        321
    Medical - Not during physical activity    242
    Environmental                             240
    Other Transportation                      165
    Medical - Unknown                          85
    Poisoning                                  56
    Homicide                                   52
    Other                                      32
    Wildlife Incident                          10
    Legal Intervention                          2
    Name: count, dtype: int64

``` python
data['Intent'].value_counts(dropna = False)
```

    Intent
    Unintentional    2746
    Undetermined      824
    Intentional       713
    Medical           648
    Name: count, dtype: int64

``` python
data['Outcome'].value_counts(dropna = False)
```

    Outcome
    Fatal Injury    3580
    Fatal injury    1351
    Name: count, dtype: int64

``` python
data['Sex'].value_counts(dropna = False)
```

    Sex
    Male            3667
    Female           892
    Not Reported     372
    Name: count, dtype: int64

``` python
data['AgeRange'].value_counts(dropna = False)
```

    AgeRange
    65+             862
    Not Reported    773
    55-64           701
    45-54           654
    25-34           645
    15-24           616
    35-44           564
    0-14            116
    Name: count, dtype: int64

``` python
data['Activity'].value_counts(dropna = False)
```

    Activity
    Not Reported                  962
    Driving                       851
    Suicide                       660
    Hiking                        510
    Swimming                      455
    Vessel Related                342
    Other                         200
    Climbing                      151
    Walking                       125
    Flying                         78
    Bicycling                      64
    Illegal activity               57
    Homicide                       51
    Sleeping                       47
    Fishing                        44
    Camping                        43
    Snorkeling                     37
    Sitting                        32
    Photographing                  27
    Wading                         24
    Skiing                         23
    Diving (Land)                  23
    Canyoneering                   20
    Playing Sports                 20
    Diving - Scuba                 15
    Illegal Activity                9
    Base jumping                    8
    Eating                          7
    Crossing River                  7
    Hunting                         6
    Rock Scrambling                 6
    Snowmobiling                    5
    Diving - Free                   5
    Snowshoeing                     4
    Horseback (or mule) riding      4
    Skateboarding                   2
    Snowboarding                    2
    Wildlife watching               2
    Base Jumping                    2
    Caving                          1
    Name: count, dtype: int64

By going through the value counts of each column, I noticed that some
columns contain missing values under different labels, such as “Not
Reported” or “Undetermined”.

Additionally, some column values contain inconsistencies in
capitalization and spacing, resulting in the same category being
recorded as multiple different values (e.g. “Fatal Injury” and “Fatal
injury”).

Next, I wanted to check for duplicate records in the dataset.

``` python
data.duplicated().sum()
```

    np.int64(86)

``` python
data[data.duplicated(keep = False)]
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | ID | Incident Date | Park Name | Cause of Death | Cause of Death Group \n(Used in the NPS Mortality Dashboard) | Intent | Outcome | Sex | AgeRange | Activity |
|----|----|----|----|----|----|----|----|----|----|----|
| 34 | NaN | 5/3/2007 | Lake Mead National Recreation Area | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal injury | Not Reported | Not Reported | Driving |
| 35 | NaN | 5/3/2007 | Lake Mead National Recreation Area | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal injury | Not Reported | Not Reported | Driving |
| 105 | NaN | 9/7/2007 | Yellowstone National Park | Drowning | Drowning | Unintentional | Fatal injury | Male | 65+ | Vessel Related |
| 106 | NaN | 9/7/2007 | Yellowstone National Park | Drowning | Drowning | Unintentional | Fatal injury | Male | 65+ | Vessel Related |
| 118 | NaN | 9/30/2007 | Katmai National Park & Preserve | Aircraft incident | Other Transportation | Unintentional | Fatal injury | Not Reported | Not Reported | Flying |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 4787 | LNT | 6/30/2025 | Delaware Water Gap National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal Injury | Male | 45-54 | Not Reported |
| 4818 | LNT | 7/17/2025 | Chattahoochee River National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal Injury | Male | 25-34 | Not Reported |
| 4819 | LNT | 7/17/2025 | Chattahoochee River National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal Injury | Male | 25-34 | Not Reported |
| 4923 | LNT | 2/15/2026 | Everglades National Park | Undetermined | Undetermined | Undetermined | Fatal Injury | Not Reported | Not Reported | Not Reported |
| 4924 | LNT | 2/15/2026 | Everglades National Park | Undetermined | Undetermined | Undetermined | Fatal Injury | Not Reported | Not Reported | Not Reported |

<p>147 rows × 10 columns</p>
</div>

Because the ID column (unique identifier) contains many missing values,
I cannot automatically assume that rows flagged as duplicates are
actually errors.

Since each row represents a reported death, it is possible for two
different people to have identical recorded information, especially if
they died in the same incident.

Therefore, next, I wanted to investigate the ID column further.

``` python
data['ID'].is_unique
```

    False

``` python
data['ID'].isna().sum()
```

    np.int64(2696)

``` python
data['ID'].value_counts().head(15)
```

    ID
    LNT     215
    1654      1
    1812      1
    1813      1
    1390      1
    317       1
    259       1
    298       1
    1150      1
    1346      1
    923       1
    1598      1
    1558      1
    1956      1
    1599      1
    Name: count, dtype: int64

From the analysis above, I can see that 215 rows have ‘LNT’ as their ID,
which doesn’t prepresent a unique ID number.

Finally, I wanted to examine the Incident Date column.

``` python
data['Incident Date'].dtype
```

    <StringDtype(na_value=nan)>

Since the ‘Incident Date’ column is a string type, it will have to be
converted into a datetime object during cleaning.

# Data Cleaning

To avoid messing with the original dataset, I created a copy so that I
can make changes without affecting the raw data.

``` python
data_clean = data.copy()
```

Firstly, for ease of further analysis, I wanted to change the column
names to remove spaces and shorten unnecessarily long headings.

``` python
data_clean.columns = [
    "ID", "Incident_Date", "Park_Name", "Cause_of_Death",
    "Cause_of_Death_Group", "Intent", "Outcome",
    "Sex", "AgeRange", "Activity"
]

data_clean.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | ID | Incident_Date | Park_Name | Cause_of_Death | Cause_of_Death_Group | Intent | Outcome | Sex | AgeRange | Activity |
|----|----|----|----|----|----|----|----|----|----|----|
| 0 | 1654 | 1/1/2007 | Glen Canyon National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal injury | Male | 65+ | Not Reported |
| 1 | 1812 | 1/22/2007 | Golden Gate National Recreation Area | Drowning | Drowning | Unintentional | Fatal injury | Male | Not Reported | Vessel Related |
| 2 | 1813 | 1/22/2007 | Golden Gate National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal injury | Male | Not Reported | Vessel Related |
| 3 | NaN | 1/29/2007 | Natchez Trace Parkway | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal injury | Female | 15-24 | Driving |
| 4 | NaN | 1/29/2007 | Natchez Trace Parkway | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal injury | Female | 45-54 | Driving |

</div>

Next, as observed in the data analysis above, some column values contain
inconsistencies in capitalization and spacing. Therefore, I decided to
strip the column values to get rid of any spaces before or after the
text.

``` python
for col in data_clean.columns:
    data_clean[col] = data_clean[col].str.strip()
```

Then, to tackle the inconsistent capitalization, I replaced value names
to be consistent across their column.

``` python
data_clean['Outcome'] = data_clean['Outcome'].replace({
    'Fatal injury': 'Fatal Injury'
})

data_clean['Outcome'].value_counts()
```

    Outcome
    Fatal Injury    4931
    Name: count, dtype: int64

``` python
data_clean['Cause_of_Death'] = data_clean['Cause_of_Death'].replace({
    'Poisoning - drugs': 'Poisoning - Drugs',
    'Lightning strike': 'Lightning Strike',
    'Fire/burn': 'Fire/Burn',
    'Horseback riding Incident': 'Horseback riding incident',
    'Widlife incident': 'Wildlife Incident'
})

data_clean['Cause_of_Death'].value_counts()
```

    Cause_of_Death
    Drowning                                  876
    Motor Vehicle Crash                       843
    Undetermined                              834
    Suicide                                   658
    Fall                                      514
    Medical - During physical activity        321
    Medical - Not during physical activity    242
    Medical - Unknown                          85
    Hyperthermia                               83
    Aircraft incident                          77
    Homicide                                   52
    Vessel Incident                            47
    Hypothermia                                46
    Poisoning - Drugs                          45
    Avalanche                                  41
    Bicycle only crash                         23
    Falling tree/branch                        22
    Rockfall                                   20
    Flash flood                                14
    Lightning Strike                           10
    Wildlife Incident                          10
    Asphyxiation                                8
    Poisoning - Carbon monoxide                 6
    Other                                       6
    Firearm                                     5
    Fire/Burn                                   5
    Skiing Incident                             5
    Horseback riding incident                   4
    Electrocution                               4
    Train crash                                 4
    Poisoning - alcohol                         4
    Falling Ice                                 2
    Skateboard Incident                         2
    Collapsing earth/sand                       2
    Legal Intervention                          2
    Struck by/against                           2
    Poisoning - other                           1
    Trolly crash                                1
    Snowboard Incident                          1
    Snowmobile Incident                         1
    Water diving incident                       1
    Altitude                                    1
    Drowning (water vessel)                     1
    Name: count, dtype: int64

``` python
data_clean['Activity'] = data_clean['Activity'].replace({
    'Illegal activity': 'Illegal Activity',
    'Base jumping': 'Base Jumping'
})

data_clean['Activity'].value_counts()
```

    Activity
    Not Reported                  962
    Driving                       851
    Suicide                       660
    Hiking                        510
    Swimming                      455
    Vessel Related                342
    Other                         200
    Climbing                      151
    Walking                       125
    Flying                         78
    Illegal Activity               66
    Bicycling                      64
    Homicide                       51
    Sleeping                       47
    Fishing                        44
    Camping                        43
    Snorkeling                     37
    Sitting                        32
    Photographing                  27
    Wading                         24
    Skiing                         23
    Diving (Land)                  23
    Canyoneering                   20
    Playing Sports                 20
    Diving - Scuba                 15
    Base Jumping                   10
    Eating                          7
    Crossing River                  7
    Hunting                         6
    Rock Scrambling                 6
    Snowmobiling                    5
    Diving - Free                   5
    Snowshoeing                     4
    Horseback (or mule) riding      4
    Skateboarding                   2
    Snowboarding                    2
    Wildlife watching               2
    Caving                          1
    Name: count, dtype: int64

Then, as observed in the initial analysis above, some columns contain
missing values under different labels, such as “Not Reported” or
“Undetermined”. In this dataset, an “Undetermined” is not equivalent to
a null. For example, an undetermined cause of death just means that they
were unable to pinpoint what the cause was, and that itself is useful
information.

Therefore, I decided to replace just the “Not Reported” values with
nulls for consistency.

``` python
import numpy as np

missing_cols = ['Park_Name', 'Intent', 'Outcome', 'Sex', 'AgeRange', 'Activity']

data_clean[missing_cols] = data_clean[missing_cols].replace('Not Reported', np.nan)

data_clean[missing_cols].isna().sum()
```

    Park_Name      5
    Intent         0
    Outcome        0
    Sex          372
    AgeRange     773
    Activity     962
    dtype: int64

Next, I converted the ‘Incident Date’ column into datetime format.

``` python
data_clean['Incident_Date'] = pd.to_datetime(data_clean['Incident_Date'])

data_clean['Incident_Date'].info()
```

    <class 'pandas.Series'>
    RangeIndex: 4931 entries, 0 to 4930
    Series name: Incident_Date
    Non-Null Count  Dtype         
    --------------  -----         
    4931 non-null   datetime64[us]
    dtypes: datetime64[us](1)
    memory usage: 38.7 KB

``` python
data_clean['Incident_Date'].min()
```

    Timestamp('2007-01-01 00:00:00')

``` python
data_clean['Incident_Date'].max()
```

    Timestamp('2026-02-20 00:00:00')

For ease of analysis, I also created 2 new columns representing the year
and month extracted from the ‘Incident Date’ column.

``` python
data_clean['Year'] = data_clean['Incident_Date'].dt.year

data_clean['Month'] = data_clean['Incident_Date'].dt.month

data_clean.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | ID | Incident_Date | Park_Name | Cause_of_Death | Cause_of_Death_Group | Intent | Outcome | Sex | AgeRange | Activity | Year | Month |
|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 0 | 1654 | 2007-01-01 | Glen Canyon National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal Injury | Male | 65+ | NaN | 2007 | 1 |
| 1 | 1812 | 2007-01-22 | Golden Gate National Recreation Area | Drowning | Drowning | Unintentional | Fatal Injury | Male | NaN | Vessel Related | 2007 | 1 |
| 2 | 1813 | 2007-01-22 | Golden Gate National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal Injury | Male | NaN | Vessel Related | 2007 | 1 |
| 3 | NaN | 2007-01-29 | Natchez Trace Parkway | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Female | 15-24 | Driving | 2007 | 1 |
| 4 | NaN | 2007-01-29 | Natchez Trace Parkway | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Female | 45-54 | Driving | 2007 | 1 |

</div>

``` python
data_clean.info()
```

    <class 'pandas.DataFrame'>
    RangeIndex: 4931 entries, 0 to 4930
    Data columns (total 12 columns):
     #   Column                Non-Null Count  Dtype         
    ---  ------                --------------  -----         
     0   ID                    2235 non-null   str           
     1   Incident_Date         4931 non-null   datetime64[us]
     2   Park_Name             4926 non-null   str           
     3   Cause_of_Death        4931 non-null   str           
     4   Cause_of_Death_Group  4931 non-null   str           
     5   Intent                4931 non-null   str           
     6   Outcome               4931 non-null   str           
     7   Sex                   4559 non-null   str           
     8   AgeRange              4158 non-null   str           
     9   Activity              3969 non-null   str           
     10  Year                  4931 non-null   int32         
     11  Month                 4931 non-null   int32         
    dtypes: datetime64[us](1), int32(2), str(9)
    memory usage: 894.6 KB

``` python
data_clean['ID'].value_counts()
```

    ID
    LNT     215
    1654      1
    1812      1
    1813      1
    1390      1
           ... 
    1480      1
    189       1
    1409      1
    168       1
    860       1
    Name: count, Length: 2021, dtype: int64

I decided not to remove the potential duplicates we flagged earlier.
This is because we don’t have enough information on whether or not they
are actual duplicate information, or if multiple people traveled and
died together at the national parks.

# Analysis

``` python
data_clean
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | ID | Incident_Date | Park_Name | Cause_of_Death | Cause_of_Death_Group | Intent | Outcome | Sex | AgeRange | Activity | Year | Month |
|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 0 | 1654 | 2007-01-01 | Glen Canyon National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal Injury | Male | 65+ | NaN | 2007 | 1 |
| 1 | 1812 | 2007-01-22 | Golden Gate National Recreation Area | Drowning | Drowning | Unintentional | Fatal Injury | Male | NaN | Vessel Related | 2007 | 1 |
| 2 | 1813 | 2007-01-22 | Golden Gate National Recreation Area | Undetermined | Undetermined | Undetermined | Fatal Injury | Male | NaN | Vessel Related | 2007 | 1 |
| 3 | NaN | 2007-01-29 | Natchez Trace Parkway | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Female | 15-24 | Driving | 2007 | 1 |
| 4 | NaN | 2007-01-29 | Natchez Trace Parkway | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Female | 45-54 | Driving | 2007 | 1 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 4926 | LNT | 2026-02-19 | Grand Canyon National Park | Undetermined | Undetermined | Undetermined | Fatal Injury | Male | 25-34 | NaN | 2026 | 2 |
| 4927 | LNT | 2026-02-19 | Grand Canyon National Park | Undetermined | Undetermined | Undetermined | Fatal Injury | NaN | NaN | NaN | 2026 | 2 |
| 4928 | LNT | 2026-02-19 | New River Gorge National Park & Preserve | Undetermined | Undetermined | Undetermined | Fatal Injury | NaN | NaN | NaN | 2026 | 2 |
| 4929 | LNT | 2026-02-20 | Manassas National Battlefield Park | Undetermined | Undetermined | Undetermined | Fatal Injury | NaN | NaN | NaN | 2026 | 2 |
| 4930 | LNT | 2026-02-20 | Chickamauga & Chattanooga National Military Park | Undetermined | Undetermined | Undetermined | Fatal Injury | Female | NaN | NaN | 2026 | 2 |

<p>4931 rows × 12 columns</p>
</div>

The online documentation for this dataset shares that the data from
years 2014-2019 is the most recently validated, which ensures the
accuracy of the data. Therefore, my analysis will be focused on this
time period.

``` python
data_analysis = data_clean[
    (data_clean['Year'] >= 2014) & (data_clean['Year'] <= 2019)
].copy()

data_analysis.shape
```

    (2149, 12)

``` python
data_analysis.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | ID | Incident_Date | Park_Name | Cause_of_Death | Cause_of_Death_Group | Intent | Outcome | Sex | AgeRange | Activity | Year | Month |
|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 1113 | 427 | 2014-01-02 | Blue Ridge Parkway | Suicide | Suicide | Intentional | Fatal Injury | Male | 55-64 | Suicide | 2014 | 1 |
| 1114 | NaN | 2014-01-07 | Rocky Mountain National Park | Medical - Not during physical activity | Medical - Not during physical activity | Medical | Fatal Injury | Male | 65+ | Other | 2014 | 1 |
| 1115 | 1349 | 2014-01-08 | Gateway National Recreation Area | Suicide | Suicide | Intentional | Fatal Injury | Female | 35-44 | Suicide | 2014 | 1 |
| 1116 | NaN | 2014-01-10 | Lake Mead National Recreation Area | Suicide | Suicide | Intentional | Fatal Injury | Female | 35-44 | Suicide | 2014 | 1 |
| 1117 | 1966 | 2014-01-11 | Grand Canyon National Park | Medical - Not during physical activity | Medical - Not during physical activity | Medical | Fatal Injury | Male | 55-64 | Other | 2014 | 1 |

</div>

``` python
data_analysis.tail()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | ID | Incident_Date | Park_Name | Cause_of_Death | Cause_of_Death_Group | Intent | Outcome | Sex | AgeRange | Activity | Year | Month |
|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 3257 | 68 | 2019-12-27 | Apostle Islands National Lakeshore | Suicide | Suicide | Intentional | Fatal Injury | Male | 45-54 | Suicide | 2019 | 12 |
| 3258 | NaN | 2019-12-28 | Suitland | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Female | 25-34 | Driving | 2019 | 12 |
| 3259 | NaN | 2019-12-28 | Suitland | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Female | 35-44 | Driving | 2019 | 12 |
| 3260 | 1144 | 2019-12-30 | Delaware Water Gap National Recreation Area | Suicide | Suicide | Intentional | Fatal Injury | Male | 45-54 | Suicide | 2019 | 12 |
| 3261 | 558 | 2019-12-31 | Buffalo National River | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Male | 45-54 | Driving | 2019 | 12 |

</div>

``` python
data_analysis.duplicated().sum()
```

    np.int64(17)

``` python
data_analysis[data_analysis.duplicated(keep = False)]
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | ID | Incident_Date | Park_Name | Cause_of_Death | Cause_of_Death_Group | Intent | Outcome | Sex | AgeRange | Activity | Year | Month |
|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 1221 | NaN | 2014-05-28 | Mount Rainier National Park | Fall | Fall | Unintentional | Fatal Injury | Male | 25-34 | Climbing | 2014 | 5 |
| 1222 | NaN | 2014-05-28 | Mount Rainier National Park | Fall | Fall | Unintentional | Fatal Injury | Male | 25-34 | Climbing | 2014 | 5 |
| 1223 | NaN | 2014-05-28 | Mount Rainier National Park | Fall | Fall | Unintentional | Fatal Injury | Male | 25-34 | Climbing | 2014 | 5 |
| 1224 | NaN | 2014-05-28 | Mount Rainier National Park | Fall | Fall | Unintentional | Fatal Injury | Male | 35-44 | Climbing | 2014 | 5 |
| 1225 | NaN | 2014-05-28 | Mount Rainier National Park | Fall | Fall | Unintentional | Fatal Injury | Male | 35-44 | Climbing | 2014 | 5 |
| 1226 | NaN | 2014-05-28 | Mount Rainier National Park | Fall | Fall | Unintentional | Fatal Injury | Male | 35-44 | Climbing | 2014 | 5 |
| 1350 | NaN | 2014-09-03 | Lake Clark National Park & Preserve | Undetermined | Undetermined | Undetermined | Fatal Injury | Male | 25-34 | Hiking | 2014 | 9 |
| 1351 | NaN | 2014-09-03 | Lake Clark National Park & Preserve | Undetermined | Undetermined | Undetermined | Fatal Injury | Male | 25-34 | Hiking | 2014 | 9 |
| 1511 | NaN | 2015-05-17 | Grand Teton National Park | Avalanche | Environmental | Unintentional | Fatal Injury | Male | 35-44 | Hiking | 2015 | 5 |
| 1512 | NaN | 2015-05-17 | Grand Teton National Park | Avalanche | Environmental | Unintentional | Fatal Injury | Male | 35-44 | Hiking | 2015 | 5 |
| 1573 | NaN | 2015-06-28 | San Antonio Missions National Historical Park | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Male | 15-24 | Driving | 2015 | 6 |
| 1574 | NaN | 2015-06-28 | San Antonio Missions National Historical Park | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Male | 15-24 | Driving | 2015 | 6 |
| 1640 | NaN | 2015-08-14 | Yosemite National Park | Falling tree/branch | Environmental | Unintentional | Fatal Injury | Male | 15-24 | Camping | 2015 | 8 |
| 1641 | NaN | 2015-08-14 | Yosemite National Park | Falling tree/branch | Environmental | Unintentional | Fatal Injury | Male | 15-24 | Camping | 2015 | 8 |
| 1653 | NaN | 2015-08-22 | Grand Teton National Park | Fall | Fall | Unintentional | Fatal Injury | Female | 25-34 | Climbing | 2015 | 8 |
| 1654 | NaN | 2015-08-22 | Grand Teton National Park | Fall | Fall | Unintentional | Fatal Injury | Female | 25-34 | Climbing | 2015 | 8 |
| 1683 | NaN | 2015-09-14 | Zion National Park | Flash flood | Environmental | Unintentional | Fatal Injury | Male | 55-64 | Canyoneering | 2015 | 9 |
| 1684 | NaN | 2015-09-14 | Zion National Park | Flash flood | Environmental | Unintentional | Fatal Injury | Male | 55-64 | Canyoneering | 2015 | 9 |
| 1686 | NaN | 2015-09-14 | Zion National Park | Flash flood | Environmental | Unintentional | Fatal Injury | Male | 55-64 | Canyoneering | 2015 | 9 |
| 1687 | NaN | 2015-09-14 | Zion National Park | Flash flood | Environmental | Unintentional | Fatal Injury | Male | 55-64 | Canyoneering | 2015 | 9 |
| 1826 | NaN | 2016-04-29 | Natchez Trace Parkway | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Male | 65+ | Driving | 2016 | 4 |
| 1827 | NaN | 2016-04-29 | Natchez Trace Parkway | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Male | 65+ | Driving | 2016 | 4 |
| 2205 | NaN | 2017-05-15 | Suitland | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Male | 15-24 | Driving | 2017 | 5 |
| 2207 | NaN | 2017-05-15 | Suitland | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Male | 15-24 | Driving | 2017 | 5 |
| 2732 | NaN | 2018-08-14 | Lake Mead National Recreation Area | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | NaN | NaN | Driving | 2018 | 8 |
| 2733 | NaN | 2018-08-14 | Lake Mead National Recreation Area | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | NaN | NaN | Driving | 2018 | 8 |
| 2776 | NaN | 2018-09-17 | Great Smoky Mountains National Park | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Female | 45-54 | Driving | 2018 | 9 |
| 2777 | NaN | 2018-09-17 | Great Smoky Mountains National Park | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Female | 45-54 | Driving | 2018 | 9 |
| 3093 | NaN | 2019-07-16 | Grand Teton National Park | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Female | 65+ | Driving | 2019 | 7 |
| 3094 | NaN | 2019-07-16 | Grand Teton National Park | Motor Vehicle Crash | Motor Vehicle Crash | Unintentional | Fatal Injury | Female | 65+ | Driving | 2019 | 7 |

</div>

1.  What is the leading cause of death in national parks?

``` python
data_analysis['Cause_of_Death_Group'].value_counts()
```

    Cause_of_Death_Group
    Suicide                                   381
    Motor Vehicle Crash                       354
    Drowning                                  314
    Undetermined                              223
    Medical - During physical activity        220
    Fall                                      205
    Medical - Not during physical activity    179
    Environmental                              98
    Other Transportation                       67
    Medical - Unknown                          39
    Poisoning                                  30
    Homicide                                   25
    Other                                       9
    Wildlife Incident                           3
    Legal Intervention                          2
    Name: count, dtype: int64

``` python
data_analysis['Cause_of_Death'].value_counts()
```

    Cause_of_Death
    Suicide                                   381
    Motor Vehicle Crash                       354
    Drowning                                  314
    Undetermined                              223
    Medical - During physical activity        220
    Fall                                      205
    Medical - Not during physical activity    179
    Hyperthermia                               41
    Medical - Unknown                          39
    Aircraft incident                          28
    Homicide                                   25
    Poisoning - Drugs                          24
    Hypothermia                                19
    Vessel Incident                            19
    Falling tree/branch                        11
    Bicycle only crash                         10
    Rockfall                                    9
    Flash flood                                 7
    Avalanche                                   5
    Lightning Strike                            4
    Poisoning - alcohol                         4
    Electrocution                               3
    Wildlife Incident                           3
    Skateboard Incident                         2
    Train crash                                 2
    Other                                       2
    Poisoning - Carbon monoxide                 2
    Skiing Incident                             2
    Horseback riding incident                   2
    Legal Intervention                          2
    Snowboard Incident                          1
    Collapsing earth/sand                       1
    Fire/Burn                                   1
    Snowmobile Incident                         1
    Water diving incident                       1
    Asphyxiation                                1
    Altitude                                    1
    Struck by/against                           1
    Name: count, dtype: int64

``` python
from plotnine import *

g_1 = (
    ggplot(data_analysis, aes(x="Cause_of_Death_Group"))
    + geom_bar(fill = "steelblue")
    + coord_flip()
    + scale_y_continuous(expand=(0.0, 0.0))
    + theme_bw()
    + labs(title="Causes of Death in National Parks (2014–2019)",
           x="Cause of Death",
           y="Number of Deaths")
)
g_1
```

<img
src="national_park_deaths_files/figure-commonmark/cell-46-output-1.png"
width="336" height="240" />

As shown above, the single leading cause of death in national parks is
Suicide, followed by Motor Vehicle Crash, and Drowning. However, Medical
deaths in this dataset are split across 3 categories. Put together,
Medical causes would be the leading cause of death in national parks.

2.  Which national park has the highest number of deaths?

``` python
data_analysis['Park_Name'].value_counts()
```

    Park_Name
    Lake Mead National Recreation Area      123
    Grand Canyon National Park              103
    Yosemite National Park                   98
    Blue Ridge Parkway                       95
    Natchez Trace Parkway                    91
                                           ... 
    First State National Historical Park      1
    Isle Royale National Park                 1
    Eisenhower National Historic Site         1
    Pecos National Historical Park            1
    Muir Woods National Monument              1
    Name: count, Length: 177, dtype: int64

``` python
top_parks = data_analysis['Park_Name'].value_counts().head(15).reset_index()

top_parks
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|     | Park_Name                             | count |
|-----|---------------------------------------|-------|
| 0   | Lake Mead National Recreation Area    | 123   |
| 1   | Grand Canyon National Park            | 103   |
| 2   | Yosemite National Park                | 98    |
| 3   | Blue Ridge Parkway                    | 95    |
| 4   | Natchez Trace Parkway                 | 91    |
| 5   | Golden Gate National Recreation Area  | 77    |
| 6   | Great Smoky Mountains National Park   | 65    |
| 7   | Gateway National Recreation Area      | 56    |
| 8   | Organ Pipe Cactus National Monument   | 55    |
| 9   | Glen Canyon National Recreation Area  | 51    |
| 10  | Sequoia & Kings Canyon National Parks | 49    |
| 11  | Yellowstone National Park             | 44    |
| 12  | New River Gorge National River        | 42    |
| 13  | Rocky Mountain National Park          | 35    |
| 14  | Cape Hatteras National Seashore       | 34    |

</div>

``` python
g_2 = (
    ggplot(top_parks, aes(x="reorder(Park_Name, count)", y="count"))
    + geom_col(fill="steelblue")
    + coord_flip()
    + theme_bw()
    + labs(title="National Parks with the Most Deaths (2014–2019)",
           x="National Park",
           y="Number of Deaths")
)
g_2
```

<img
src="national_park_deaths_files/figure-commonmark/cell-49-output-1.png"
width="336" height="240" />

Lake Mead National Recreation Area, Grand Canyon National Park, and
Yosemite National Park have the highest number of deaths in 2014-2019.

3.  What is the leading cause of death at each national park?

``` python
cause_per_park = data_analysis.groupby('Park_Name')['Cause_of_Death_Group'].value_counts().reset_index(name='Deaths')

cause_per_park
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|     | Park_Name            | Cause_of_Death_Group                   | Deaths |
|-----|----------------------|----------------------------------------|--------|
| 0   | Acadia National Park | Medical - During physical activity     | 4      |
| 1   | Acadia National Park | Motor Vehicle Crash                    | 4      |
| 2   | Acadia National Park | Suicide                                | 3      |
| 3   | Acadia National Park | Fall                                   | 1      |
| 4   | Acadia National Park | Drowning                               | 1      |
| ... | ...                  | ...                                    | ...    |
| 646 | Zion National Park   | Environmental                          | 7      |
| 647 | Zion National Park   | Medical - During physical activity     | 3      |
| 648 | Zion National Park   | Medical - Not during physical activity | 2      |
| 649 | Zion National Park   | Drowning                               | 1      |
| 650 | Zion National Park   | Suicide                                | 1      |

<p>651 rows × 3 columns</p>
</div>

``` python
cause_per_park = cause_per_park.sort_values(by = 'Deaths', ascending = False).drop_duplicates(subset='Park_Name')

cause_per_park
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | Park_Name | Cause_of_Death_Group | Deaths |
|----|----|----|----|
| 437 | Natchez Trace Parkway | Motor Vehicle Crash | 54 |
| 483 | Organ Pipe Cactus National Monument | Undetermined | 49 |
| 378 | Lake Mead National Recreation Area | Drowning | 39 |
| 70 | Blue Ridge Parkway | Motor Vehicle Crash | 38 |
| 283 | Grand Canyon National Park | Medical - Not during physical activity | 37 |
| ... | ... | ... | ... |
| 609 | Walnut Canyon National Monument | Suicide | 1 |
| 5 | Allegheny Portage Railroad National Historic Site | Suicide | 1 |
| 590 | Statue Of Liberty National Monument | Undetermined | 1 |
| 594 | Theodore Roosevelt National Park | Suicide | 1 |
| 164 | Craters Of The Moon National Monument & Preserve | Other Transportation | 1 |

<p>177 rows × 3 columns</p>
</div>

``` python
cause_per_park.head(15)
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | Park_Name | Cause_of_Death_Group | Deaths |
|----|----|----|----|
| 437 | Natchez Trace Parkway | Motor Vehicle Crash | 54 |
| 483 | Organ Pipe Cactus National Monument | Undetermined | 49 |
| 378 | Lake Mead National Recreation Area | Drowning | 39 |
| 70 | Blue Ridge Parkway | Motor Vehicle Crash | 38 |
| 283 | Grand Canyon National Park | Medical - Not during physical activity | 37 |
| 270 | Golden Gate National Recreation Area | Suicide | 30 |
| 634 | Yosemite National Park | Fall | 30 |
| 455 | New River Gorge National River | Suicide | 29 |
| 36 | Baltimore-Washington Parkway | Motor Vehicle Crash | 26 |
| 311 | Great Smoky Mountains National Park | Motor Vehicle Crash | 25 |
| 591 | Suitland | Motor Vehicle Crash | 23 |
| 570 | Sequoia & Kings Canyon National Parks | Fall | 23 |
| 106 | Cape Hatteras National Seashore | Drowning | 22 |
| 229 | Gateway National Recreation Area | Suicide | 16 |
| 124 | Chattahoochee River National Recreation Area | Drowning | 15 |

</div>

As seen above, the leading cause of death at Natchez Trace Parkway is
Motor Vehicle Crash, and the leading cause of death at Organ Pipe Cactus
National Monument is undetermined.

``` python
lake_mead = cause_per_park[cause_per_park['Park_Name'] == 'Lake Mead National Recreation Area']

lake_mead
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|     | Park_Name                          | Cause_of_Death_Group | Deaths |
|-----|------------------------------------|----------------------|--------|
| 378 | Lake Mead National Recreation Area | Drowning             | 39     |

</div>

Lake Mead National Recreation Area, which was our National Park with the
highest number of deaths, has Drowning as its leading cause of death.
This makes sense given that it is a large body of water.

``` python
grand_canyon = cause_per_park[cause_per_park['Park_Name'] == 'Grand Canyon National Park']

grand_canyon
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | Park_Name | Cause_of_Death_Group | Deaths |
|----|----|----|----|
| 283 | Grand Canyon National Park | Medical - Not during physical activity | 37 |

</div>

The leading cause of death at Grand Canyon National Park, which was the
National Park with the second highest number of deaths, is Medical - Not
during physical activity. This means that the most common cause of death
was related to medical conditions rather than accidents or injuries.

Considering the park has reasonably dangerous terrain and steep falls, I
found this rather interesting.

Therefore, for my last question, I wanted to investigate medical related
deaths further.

4.  Are people of a certain age group or sex more lkely to die from
    medical related causes in national parks?

``` python
import statsmodels.api as sm
```

``` python
data_analysis['Intent'].value_counts()
```

    Intent
    Unintentional    1080
    Medical           438
    Intentional       408
    Undetermined      223
    Name: count, dtype: int64

First, I created a new column ‘Medical’ that contains binary information
on whether or not the ‘Intent’ column value was ‘Medical’.

``` python
data_analysis['Medical'] = (data_analysis['Intent'] == 'Medical').astype(int)

data_analysis['Medical']
```

    1113    0
    1114    1
    1115    0
    1116    0
    1117    1
           ..
    3257    0
    3258    0
    3259    0
    3260    0
    3261    0
    Name: Medical, Length: 2149, dtype: int64

Next, I ran the logistic regression model to see if there is a
relationship between age range and sex with medical related deaths.

``` python
model = sm.formula.logit('Medical ~ AgeRange + Sex', data = data_analysis)
fitted_model = model.fit()

print(fitted_model.summary())
```

    Warning: Maximum number of iterations has been exceeded.
             Current function value: 0.417179
             Iterations: 35
                               Logit Regression Results                           
    ==============================================================================
    Dep. Variable:                Medical   No. Observations:                 2003
    Model:                          Logit   Df Residuals:                     1995
    Method:                           MLE   Df Model:                            7
    Date:                Mon, 30 Nov 2026   Pseudo R-squ.:                  0.1969
    Time:                        15:15:01   Log-Likelihood:                -835.61
    converged:                      False   LL-Null:                       -1040.4
    Covariance Type:            nonrobust   LLR p-value:                 2.019e-84
    =====================================================================================
                            coef    std err          z      P>|z|      [0.025      0.975]
    -------------------------------------------------------------------------------------
    Intercept           -20.1725   3547.028     -0.006      0.995   -6972.219    6931.874
    AgeRange[T.15-24]    15.4653   3547.028      0.004      0.997   -6936.582    6967.512
    AgeRange[T.25-34]    16.5998   3547.028      0.005      0.996   -6935.447    6968.647
    AgeRange[T.35-44]    17.8892   3547.028      0.005      0.996   -6934.158    6969.936
    AgeRange[T.45-54]    18.7022   3547.028      0.005      0.996   -6933.345    6970.749
    AgeRange[T.55-64]    19.3181   3547.028      0.005      0.996   -6932.729    6971.365
    AgeRange[T.65+]      19.9336   3547.028      0.006      0.996   -6932.113    6971.981
    Sex[T.Male]           0.1589      0.157      1.013      0.311      -0.148       0.466
    =====================================================================================

Immediately, I noticed the extraordinarily high standard errors for all
AgeRange variables. This is likely an error, so I decided to investigate
the AgeRange column further.

``` python
data_analysis['AgeRange'].value_counts()
```

    AgeRange
    65+      431
    55-64    371
    45-54    314
    15-24    294
    25-34    292
    35-44    260
    0-14      41
    Name: count, dtype: int64

``` python
pd.crosstab(data_analysis['AgeRange'], data_analysis['Medical'])
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

| Medical  | 0   | 1   |
|----------|-----|-----|
| AgeRange |     |     |
| 0-14     | 41  | 0   |
| 15-24    | 291 | 3   |
| 25-34    | 283 | 9   |
| 35-44    | 233 | 27  |
| 45-54    | 249 | 65  |
| 55-64    | 250 | 121 |
| 65+      | 227 | 204 |

</div>

As shown above, the AgeRange value 0-14 has 0 medical related deaths,
which is likely the cause of the high standard error. To go around this,
I decided to simply remove the 0-14 age range from the dataset.

``` python
data_analysis_new = data_analysis[data_analysis['AgeRange'] != '0-14'].copy()

data_analysis_new['AgeRange'].value_counts()
```

    AgeRange
    65+      431
    55-64    371
    45-54    314
    15-24    294
    25-34    292
    35-44    260
    Name: count, dtype: int64

``` python
model_2 = sm.formula.logit('Medical ~ AgeRange + Sex', data = data_analysis_new)
fitted_model_2 = model_2.fit()

print(fitted_model_2.summary())
```

    Optimization terminated successfully.
             Current function value: 0.425896
             Iterations 9
                               Logit Regression Results                           
    ==============================================================================
    Dep. Variable:                Medical   No. Observations:                 1962
    Model:                          Logit   Df Residuals:                     1955
    Method:                           MLE   Df Model:                            6
    Date:                Mon, 30 Nov 2026   Pseudo R-squ.:                  0.1891
    Time:                        15:15:01   Log-Likelihood:                -835.61
    converged:                       True   LL-Null:                       -1030.4
    Covariance Type:            nonrobust   LLR p-value:                 4.654e-81
    =====================================================================================
                            coef    std err          z      P>|z|      [0.025      0.975]
    -------------------------------------------------------------------------------------
    Intercept            -4.7072      0.595     -7.908      0.000      -5.874      -3.541
    AgeRange[T.25-34]     1.1345      0.672      1.688      0.091      -0.182       2.452
    AgeRange[T.35-44]     2.4239      0.615      3.942      0.000       1.219       3.629
    AgeRange[T.45-54]     3.2370      0.597      5.423      0.000       2.067       4.407
    AgeRange[T.55-64]     3.8528      0.591      6.521      0.000       2.695       5.011
    AgeRange[T.65+]       4.4683      0.588      7.595      0.000       3.315       5.621
    Sex[T.Male]           0.1589      0.157      1.013      0.311      -0.148       0.466
    =====================================================================================

After rerunning the model without the 0-14 age range, we can see that
the standard error problem from earlier is no longer present.

Because every row in this dataset is a death, the model does not tell us
how likely someone is to die in a national park. Instead, it tells us
how likely a death is to be medical-related, given the person’s age
range and sex.

We can see based on the regression coefficients that as the age range
goes up, the coefficients also increase. This means that among people
who died in parks, deaths of older people were much more likely to be
medical related.

As for sex, the coefficient for Male is positive, which means that male
deaths may be more likely to be medical related. However, because the p
value is fairly large (\>0.05), this result is not statistically
significant.

In conclusion, among people aged 15 and older who died in national
parks, age is a strong predictor of whether the death was
medical-related. Generally,the older the person, the more likely their
death was medical related. On the other hand, sex does not have a
significant effect once age is taken into account.
