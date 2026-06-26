# Cholesterol & Coronary Heart Disease Risk: A Framingham Heart Study Analysis

A statistical analysis examining whether total serum cholesterol is an independent predictor of coronary heart disease (CHD) risk, using the publicly available Framingham Heart Study teaching dataset.

## Research Question

Does elevated total serum cholesterol independently predict CHD risk after adjusting for age, sex, smoking status, systolic blood pressure, and diabetes status?

## Data Source

Framingham Longitudinal Heart Study Dataset (https://framinghamheartstudy.org/) teaching subset

## Analytics

imputation, exploratory analysis, bivariate tests, multicollinearity check, logistic regression, model evaluation


## Repository Structure

```
.
├── data/
│   └── framingham.csv
├── output/
│   ├── data/
│   ├── tables/
│   └── figures/
├── framingham_anychd_risk_analysis.Rmd
├── framingham_anychd_risk_analysis.html   (render report on knit)
├── README.md
├── LICENSE
└── .gitignore
```

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

## Limitation
Results here are for learning/portfolio purposes rather than clinical inference.
