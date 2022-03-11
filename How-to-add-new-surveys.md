## Adding new surveys to `surveys_data`

Before [`dcpo_setup`](https://github.com/fsolt/DCPOtools/blob/master/R/dcpo_setup.R) can generate marginals from a survey, that survey needs to be included in the [`surveys_data.csv` spreadsheet](https://github.com/fsolt/DCPOtools/blob/master/data/surveys_data.csv).[^1]. To make additions to the `surveys_data.csv` spreadsheet, start with the `survey_additions_template.csv` file.  Like `surveys_data`, it includes the following columns:

* `survey`: this is a short, arbitrary code that uniquely identifies the survey.  Ideally, it will have at most, say 8 lowercase letters---but enough to easily bring the project to mind---followed by a four-digit year and, if the survey house is prolific (e.g., Pew), the two-digit month.[^2]

Then we've got a bunch of columns that aim to identify the country of the survey respondents.
* `cy_var`: in a big cross-national, multi-wave survey, a variable that identifies the country and year of the respondent.  I'm looking at you WVS `S025`.  In fact, `s025` is the only entry in this column.  Note: all variable names should appear here in lowercase, even if they are capitalized in the original file.
* `country_var`: In multi-country surveys, the variable that identifies the respondents' countries.  In single-country surveys, the name of that single country. 
* `cc_origin`: In some multi-country surveys, `country_var` does not include the full country name, either as a string or in its value labels, instead using some common ISO code, e.g., `iso2c`.  Consult [`countrycode`](https://vincentarelbundock.github.io/countrycode/) for all of the possibilities, but I haven't run into anything besides `iso2c` and `iso3c`.
* `cc_dict`: 
* cc_match 
* year 
* year_var 
* year_dict 
* wt 
* archive 
* surv_program 
* file_id 
* subfile 
* data_link 
* cb_link 
* read_ascii_args  
* link



[^1]: Actually, it really needs to be in [`surveys_data.rda`](https://github.com/fsolt/DCPOtools/blob/master/data/surveys_data.rda), but [it gets there _there_ via the spreadsheet](https://github.com/fsolt/DCPOtools/blob/master/data-raw/surveys_data.R).  TMI, I know.  Sorry.
[^2]  Not all surveys already in `surveys_data` follow this pattern.  Surveys with their own well-known numbering schemes are entered with those schemes: e.g., Eurobarometer 43.1 is `eb431`.  Surveys with fairly comprehensive integrated files end with `_combo`: e.g., the multi-wave World Values Survey file is `wvs_combo`.  These abbreviations are arbitrary, so no big deal, really.  Keeping them fairly consistent will help make things a bit easier when working with them later, though.