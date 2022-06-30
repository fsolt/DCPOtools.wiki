The first step of a DCPO project like [the Public Gender Egalitarianism dataset](https://dcpo.org/data/pge/) is to identify the survey questions that are relevant.  This is maybe not a really difficult task, but it is crucial, and it does take a lot of work.  Below are the steps to follow.

1.  The first step is to choose a survey to work on.  Download the [`surveys_data` spreadsheet](https://github.com/fsolt/DCPOtools/raw/master/data/surveys_data.csv (option-click [this link](https://github.com/fsolt/DCPOtools/raw/master/data/surveys_data.csv) to download the file) if you do not have it already. Open this file in Excel, highlight the second row, and select "Freeze Panes" from the "Window Menu" (this is to keep the column labels at the top of your window).  Each of the rows numbered along the left side of this spreadsheet represents a public-opinion survey.  Start with the cross-national surveys, that is, the ones that do not have the name of a particular country in the `country_var` column (it's column C as you read across the top of the spreadsheet).  Once you've chosen a survey (it's okay to pick at random), it's time to move on to the next step.

1.  Once you made a preliminary choice of which survey to work on, you need to find that survey online.  Look at the entry in the column labeled `archive` (it's column K).  Concentrate first on the surveys that have `dataverse`, [`gesis`](https://search.gesis.org/), [`icpsr`](https://www.icpsr.umich.edu/), [`roper`](https://ropercenter.cornell.edu), or [`ukds`](https://ukdataservice.ac.uk) here (that is, save the surveys that have `misc` or `pew` for later and choose another one for now).  Each of these represents an online archive that houses surveys; click on the name of the archive you want in the previous sentence to go to its homepage (except for `dataverse`, which I will talk about in a moment).  Then use the archive's search box to find the exact survey we want by searching for what is listed as the `file_id` of the survey in the spreadsheet's column M.  As you look at the results, depending on the archive, you may have to click on a tab for "Studies" (`icpsr`) or "Studies/Datasets" (`roper`) to see the surveys (rather than the questions) that match.  If the entire `file_id` does not give any hits, type in only its numeric part and try again.  Still nothing, or the top hit just does not seem like the right thing?  Make a note to yourself that you tried and move on to another survey for now.  What about those `dataverse` surveys?  Look in column O, labelled `data_link`.  Navigate to that address in your browser to get to the survey's page.

1. After clicking on the survey's link in the search results, you need to find and download the survey's cookbook.  It will be a PDF file.  

The codebooks at `gesis` are in the right sidebar, under "Downloads":
<img width="1497" alt="Untitled" src="https://user-images.githubusercontent.com/6536645/176613073-9ad54d37-4dfb-4c7e-8cf2-62922753c296.png">

On the websites of `icpsr` datasets, first click the "Data & Documentation" tab, then the download button for the dataset, to see its codebook:
<img width="1497" alt="Untitled" src="https://user-images.githubusercontent.com/6536645/176614051-718abc19-40b8-4537-b9c6-af21f9f87ed8.png">

At `roper`, the codebooks are in the "Downloads" tab, listed under "Study Documentation":
![Untitled](https://user-images.githubusercontent.com/6536645/176612653-d88f891a-6f15-42c2-a0bc-452b32f97fd5.png)

At `ukds`, you will find it under the "Documentation" tab:
<img width="1497" alt="Untitled" src="https://user-images.githubusercontent.com/6536645/176611725-1ca78fdc-5767-4b4b-8365-4a4ade08a047.png">

