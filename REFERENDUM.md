# Referendum inputs and public results

[Revised edition](https://doi.org/10.5281/zenodo.25341914) · [Interactive map](https://maps.tristanhotham.com/civil-war-leave/) · 2026

The analysis and findings are unchanged. The interactive vote layer shows the arithmetic mean of constituency Leave percentages in each region, rounded to one decimal place. Each constituency has the same weight regardless of turnout. The mean describes a typical seat and may differ from the share of all ballots cast. The smallest region has 29 seats. See [the regional summary](data/regional_summary.csv).

The regional layer covers 573 seats in England and Wales. The source flags 112 seats as known. The other 461 selected figures match the model estimates. The county file omits vote averages because six counties had only one seat. Where either side of the Danelaw has fewer than five seats in a region, both subgroup means are omitted. The Civil War analysis used the Beeching file as input. To rerun it from that stage, run the Beeching helper first and point CW_BL to the resulting private folder. Long Parliament data and fields adapted from Wikipedia remain CC BY-SA 4.0.

## Source and method

Chris Hanretty (2017), [Areal interpolation and the UK’s referendum on EU membership](https://doi.org/10.1080/17457289.2017.1287081), and [reported local results](https://www.bbc.co.uk/news/uk-politics-38762034), compiled in the [source sheet](https://docs.google.com/spreadsheets/d/1b71SDKPFbk-ktmUTXmDpUP5PT299qq24orEA0_TOpmw/edit) and distributed through Evan Odell’s [parlitools, leave_votes_west](https://github.com/EvanOdell/parlitools/blob/master/man/leave_votes_west.Rd). The archived analysis establishes the input fields. The exact package revision is uncertain.

The public table omits leave, leave_ch, leave_known and party_2016. The map polygons carry the regional mean and local information from other sources. The paper’s figures illustrate the original analysis.

## Private replication

If authorised to use leave_votes_west, export it as CSV with its original names, fractional shares and Yes or No flags. From the study folder run

    python join_votes.py /path/to/leave_votes_west.csv /path/to/new-private-folder

The script matches ons_const_id to code, multiplies figure_to_use and ch_leave_vote by 100 and retains the original known_leave_vote flag. Use the resulting analysis.csv in a separate working copy. The original pipeline needs additional inputs listed in code/common.py. An updated export may differ. Keep local data and regenerated outputs outside public releases.

## Reuse

Original writing, figures and original statistical summaries are CC BY 4.0. Code is MIT. Source licences and required credits remain in force for third-party material. No right to redistribute the source vote series is offered. Retain this note with the public files.
