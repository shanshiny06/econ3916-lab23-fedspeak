# econ3916-lab23-fedspeak
# Reading the Fed: FOMC Minutes as Data

## Objective
I wanted to find out what the Federal Reserve's meeting minutes say about its
mood and its uncertainty over time, by treating the minutes as text data.

## Methodology
- I loaded the minutes of 243 FOMC meetings, from 2 February 2000 to
  29 July 2026.
- I cleaned the text by making it lowercase, keeping only letters, removing
  stop words, and reducing each word to its dictionary form.
- I built a TF-IDF matrix of 243 documents by 5,000 terms (the 5,000 most
  frequent words and two-word phrases) and ranked the terms by their average
  TF-IDF score.
- I scored each meeting's net sentiment and uncertainty using short word lists
  in the style of Loughran-McDonald.
- I plotted both scores over time and marked four events on the chart to see
  how the language changed around them.
- I wrote my own function, `tfidf_score()`, that computes the TF-IDF score of a
  word in a document directly from the formula.
- For the Challenge, I split the meetings at March 2020 and compared the two
  periods with overlaid histograms of net sentiment and box plots of uncertainty.

## Key Findings
- The top terms by average TF-IDF were messrs (0.0548), july, loan, january
  and october. Apart from "loan", these come from the minutes' fixed format
  (the attendance list and meeting dates) rather than from economic content,
  so average TF-IDF alone does not surface the Fed's main topics.
- The mean net sentiment across all meetings was 0.0070. The most
  negative meeting was 16 December 2008 (net sentiment −0.0192), when the Fed
  cut rates to zero during the financial crisis.
- Net sentiment and uncertainty measure different things: in the crises of
  2008–09 and 2020 sentiment turned negative while uncertainty fell below its
  average, whereas the highest uncertainty came just before the crisis, on
  28 June 2007 (0.0392).
- My `tfidf_score()` function gave a score of 0.01852 for "coronavirus"
  in the 15 March 2020 minutes.
- After March 2020, mean net sentiment fell from 0.008107 (190 meetings) to
  0.003127 (53 meetings), while mean uncertainty barely changed (0.021894 to
  0.021087), so the minutes became more negative but not more uncertain.
