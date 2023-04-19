# eharmonize subcommands

## harmonize-fa

The **harmonize-fa** subcommand takes in FA spreadsheets from the ENIGMA-DTI pipeline and exports FA values harmonized to the included reference curves.

The input CSV should have columns for `Age` and `Sex`. Optional columns include `SITE` and `Dx`. If `SITE` is not included, all data will be assumed to have come from a single site/scanner. If `Dx` is not included, all data will be assumed to have come from controls. In the `Dx` column, subjects should be denoted as either `case` or `control`. The harmonization parameters will be calculated based on the control group and then applied to the cases. 

N.B. We currently do not support harmonization for case-only studies. If such data is detected, the program will self-quit.

Required Inputs:
* `--incsv CSV`             File path of the CSV with the necessary covariates
                            and FA measures 
* `--outdir DIR`            Directory to write out outputs to

Optional Inputs:
* `--reference version`    Version number of desired reference 
                           [default: v0.1] 
* `--rerun`                If used, will overwrite previous outputs 

Example usage:
 
`eharmonize harmonize-fa --incsv enigma_FA_spreadsheet.csv --outdir /path/to/write/to`

`eharmonize harmonize-fa --incsv enigma_FA_spreadsheet.csv --outdir /path/to/write/to --reference v0.0 --rerun`

## apply-harmonization

The **apply-harmonization** subcommand will apply an existing harmonization model to new data. The input CSV should follow the same requirements as in **harmonize-fa**. The `--model` and `--log` inputs are outputs from **harmonize-fa**. 

Required Inputs:
* `--incsv CSV`            File path of the CSV file with the necessary covariates 
                           and FA measures 
* `--model MODEL`          Model file as output by initial harmonization 
* `--log JSON`             JSON file from initial harmonization pant IDs to include
* `--outdir DIR`           Directory to write out outputs to

Optional Inputs: 
* `--metric`               [default: FA]

Example usage:

`eharmonize apply-harmonization --incsv enigma_FA_new_spreadsheet.csv --model --log --outdir`

`eharmonize apply-harmonization --incsv enigma_FA_new_spreadsheet.csv --model --log --outdir --metric FA`

## harmonize-dti

In Development

# model2csv

Extracts location (gamma_star) and scale (delta_star) parameters from model pickle file and saves them to CSV. 

N.B. Column (ROI/metric) names are not saved in the pickle file. 

* `--model MODEL`
* `--outcsv OUTCSV`

Example usage:

`model2csv --model harmonized_FA_v0.1.model --outcsv study_LS_parameters.csv`