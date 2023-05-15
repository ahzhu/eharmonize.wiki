## Inputs

The input CSV should have columns for `subjectID`, `Age` and `Sex`. `Sex` should be coded numerically with `0` denoting females and `1` denoting males. Optional columns include `SITE` and `Dx`. If `SITE` is not included, all data will be assumed to have come from a single site/scanner. If `Dx` is not included, all data will be assumed to have come from controls. In the `Dx` column, subjects should be denoted as either `case` or `control`. The harmonization parameters will be calculated based on the control group and then applied to the cases.

N.B. We currently do not support harmonization for case-only studies. If such data is detected, the program will self-quit.

Also, at some point during processing, `subjectID` gets set as the index, so if there are duplicate entries (e.g., for longitudinal studies), please ensure that each row is given a unique `subjectID` value.

## Outputs

* CSV with harmonized values 

`harmonized_{metric}_{version}.csv`

* Model file (python pickle) 

`harmonized_{metric}_{version}.model`

* Log files (text and JSON) 

`harmonized_{metric}_{version}.log` is the more human readable log file.

`harmonized_{metric}_{version}.json` is the more computer readable log file.

* QC Images `QC_images`

Directory with a QC image per ROI. Each image shows an ROI measure plotted against age pre- and post-harmonization. The lifespan reference curve for the region is included for visual reference.