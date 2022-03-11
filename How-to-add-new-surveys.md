## Adding new surveys to `surveys_data`

Before [`dcpo_setup`](https://github.com/fsolt/DCPOtools/blob/master/R/dcpo_setup.R) can generate marginals from a survey, that survey needs to be included in the [`surveys_data.csv` spreadsheet](https://github.com/fsolt/DCPOtools/blob/master/data/surveys_data.csv).[^1]. To make additions to the `surveys_data.csv` spreadsheet, start with the `survey_additions_template.csv` file.  Like `surveys_data`, it includes the following columns:

* `survey`: this is a short, arbitrary code that uniquely identifies the survey.  Ideally, it will have at most, say 8 lowercase letters---but enough to easily bring the project to mind---followed by a four-digit year and, if the survey project is prolific (e.g., Pew), the two-digit month.[^2]

Then we've got a bunch of columns that work to identify the country of the survey respondents.
* `cy_var`: in a big cross-national, multi-wave survey, a variable that identifies the country and year of the respondent.  I'm looking at you WVS `S025`.  In fact, `s025` is the only entry in this column.  Note: all variable names should appear in this file in lowercase, even if they are capitalized in the original dataset.
* `country_var`: In _multi-country_ surveys, the variable that identifies the respondents' countries.  In _single-country_ surveys, the name of that single country. In the vast majority of cases, `country_var` is all you will need to enter.
* `cc_origin`: In some multi-country surveys, `country_var` does not include the full country name, either as variable's values themselves or in its value labels, instead using some common ISO code, e.g., `iso2c`.  Consult [`countrycode`](https://vincentarelbundock.github.io/countrycode/) for all of the possibilities, but I haven't run into anything besides `iso2c` and `iso3c`.
* `cc_dict`: In some multi-country surveys, `country_var` does not include the full country name, either as variable's values themselves or in its value labels, instead using some arbitrary code.  In this case `cc_dict` takes a two-column `tibble` of these codes (labeled `orig`) and country names (`dest`) which gets passed to [`countrycode`'s `custom_dict` argument](https://github.com/vincentarelbundock/countrycode#custom_dict-american-states). Take `issp1985` as an example: `tibble(orig=c("aus", "d", "gb", "usa", "a", "i"), dest = c("Australia", "Germany", "United Kingdom", "United States", "Austria", "Italy"))`.  Note that the `orig` codes must be entered as they appear in the dataset, that is, with capital letters if they are indeed capitalized.[^3]
* `cc_match`: In some multi-country surveys, there will be one or more country names in `country_var` (with or without `cc_origin`) that aren't correctly identified by `countrycode`.  For example, the European Social Survey's `cntry` variable identifies countries in `iso2c` format, but uses `XK` for Kosovo, which isn't really an `iso2c` code.  `cc_match` takes a named vector to pass to [`countrycode`'s `custom_match` argument](https://github.com/vincentarelbundock/countrycode#custom_match-override-default-values) to account for such cases: `c("XK"="Kosovo")`.  The Eurobarometer is another common `cc_match` use case: it splits Northern Ireland from the rest of the UK, and the former East and West Germany, but includes weights that allow us to put these states back together as we prefer (contra the WVS, which just sticks us with a Northern Ireland sample because it provides no way to correctly weight those respondents within the UK).  So for `eb931`, for example, we need to enter `c("GB-NIR Northern Ireland"="United Kingdom", "DE-E Germany East"="Germany", "DE-W - Germany - West"="Germany")` under `cc_match` to take care of this issue.
 

Then there are the columns to identify the year in which the respondents were surveyed:
* `year`: when all respondents were surveyed in a single year, that year.
* `year_var`: in a multi-year survey, the variable that identifies the year in which the respondents were surveyed.
* `year_dict`: This is useful in two situations.  First, in some single-year multi-country surveys (*cough* ISSP), the actual year a particular country was surveyed doesn't always line up with the survey's nominal year, and there is not always a variable that indicates when respondents were surveyed.[^4] Second, in some single-country multi-wave surveys, there is a variable that indicates the wave but not the actual year as either a string or a label.  In both cases, we solve this with a two-column `tibble` where `orig` indicates the country _as it appears in `country_var`_ and `dest` indicates the year of the survey.  In the first, multi-country survey case, that's all that needs to be done.  In the second, single-country multi-wave case, the trick is to put the dataset's wave variable into `country_var`, then create a `cc_dict` that assigns _all_ of the values to the single country.  Then the `year_dict` can use the values of `country_var` (the wave variable) in `orig` and the years in `dest` just like in the multi-country case.  Take the two-wave Portuguese Voter Survey `ptvs2016` as an example.  Its `wave` variable goes into `country_var`, `cc_dict` gets `tibble(orig = c(1:2), dest = c("Portugal", "Portugal"))`, and `year_dict` gets `tibble(orig = c("1", "2"), year = c("2016", "2018"))`.

The weight variable:
* `wt`: if the survey includes a weight variable, put it here, all in lowercase as usual.  Eurobarometers are tricky because their weight variables rarely include one for both the united UK and united Germany, and sometimes do weird things with included non-member states as well; look at the existing ones for examples of how to manage.  If the survey _doesn't_ include a weight variable, just leave it blank, and `dcpo_setup` will treat the survey as self-weighted (i.e., give every respondent a weight of 1).

Finally, we have the variables that locate the survey in the filesystem and provide information on how to get it:
* archive 
* surv_program 
* file_id 
* subfile 
* data_link 
* cb_link 
* read_ascii_args  
* link



[^1]: Actually, it really needs to be in [`surveys_data.rda`](https://github.com/fsolt/DCPOtools/blob/master/data/surveys_data.rda), but [it gets there _there_ via the spreadsheet](https://github.com/fsolt/DCPOtools/blob/master/data-raw/surveys_data.R).  TMI, I know.  Sorry.
[^2]: Not all surveys already in `surveys_data` follow this pattern.  Surveys with their own well-known numbering schemes are entered with those schemes: e.g., Eurobarometer 43.1 is `eb431`.  Surveys with fairly comprehensive integrated files end with `_combo`: e.g., the multi-wave World Values Survey file is `wvs_combo`.  These abbreviations are arbitrary, so no big deal, really.  Keeping them fairly consistent will help make things a bit easier when working with them later, though.
[^3]: `cc_dict` also needs to be used sometimes with multiwave single-country surveys.  More on this under `year_dict`.
[^4]: Don't worry, when there _is_ such a variable and a single national survey was conducted across years (e.g., from December to February) `dcpo_setup` doesn't split the sample; instead it automatically assigns the entire sample to the modal year.