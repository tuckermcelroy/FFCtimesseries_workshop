---
title: "FFC 2027 Time Series Workshop"
author: "Tucker S. McElroy"
date: "3/22/2027"
output:
  html_document:
    df_print: paged
---
 
##  **Time Series Forecasting: An Introduction in R**

### Abstract: 
The proposed workshop will cover the classical methods of time series forecasting, including ARIMA models, linear projections in Hilbert space, and uncertainty quantification. The treatment begins with univariate time series, and finishes with multivariate time series forecasting, nowcasting, and nonlinear forecasting. Much of the material is drawn from the book *Time Series: A First Course with Bootstrap Starter*, as well as papers supporting the *Ecce Signum* R package. The workshop will be delivered to registered students attending the 2027 Federal Forecasters Conference, held at George Washington University. The intended audience includes statisticians, economists, demographers, et al. with little or no knowledge of time series, but a general knowledge of statistics. Prerequisites include a course on linear models, a course on mathematical statistics (such concepts as bias, variance, and the Gaussian distribution), and a familiarity with linear algebra (the transpose and inverse of a matrix). The aim is to cover basic concepts of time series forecasting at a level suitable for those with a bachelor's or master's degree in statistics, while including a few advanced concepts such as nowcasting and quadratic forecasting. A second aim is to incorporate coding in R of all concepts, methods, and examples.

## Instructor: Tucker S. McElroy

### Contact
 Research and Methodology Directorate, U.S. Census Bureau  
 4600 Silver Hill Road, Washington, D.C. 20233-9100  
 tucker.s.mcelroy@census.gov   
 Phone: 240-695-3610  

### Biography 
Tucker S. McElroy is Senior Time Series Mathematical Statistician at the U.S. Census Bureau, where he has contributed to developing time series research and software for the last 23 years. He has published more than 120 peer-reviewed articles, is a fellow of the American Statistical Association, and is a recipient of the Arthur S. Flemming award (2011).
 
## Outline

The course will emphasize the methodological and computational aspects of classical forecasting methods. The following outline provides the main topics; in *italics* are topics not typically covered in a time series forecasting course.

1. **Introduction:** time series data, gasoline sales, airline passengers
2. **Stochastic Processes:** stationarity, autocovariance, autoregression, moving averages, white noise, integrated processes
3. **Projections:** prediction, normal equations, iterative forecasting, multi-step ahead forecasting, finite versus infinite past
4. **ARMA:** ARMA process, SARMA process, *RegARIMA process* -- forecasting illustrations of each of these cases
5. **Multivariate Forecasting:** extending univariate formulas, the role of cross-sectional dependence, VAR process forecasting, Granger causality, *nowcasting*
6. **Nonlinear Forecasting:** lognormal prediction, *GARCH volatiliy forecasting*, *quadratic forecasting via higher-order cumulants*
 
## Format

The teaching format is live and hybrid. A single 4-hour workshop, separated by short breaks into smaller sessions, will cover the outline in real-time, allowing for questions and discussion. The workshop will utilize R notebooks customized for each lesson of the material, and available from the associated GitHub repo. There will be 6 such lessons, organized according to the syllabus, each covering a half hour of teaching content. The teacher will review the material in each of the 6 lessons, explaining the main concepts and demonstrating data analyses in R. Students can execute the code on their own laptop if they wish, and then during instruction the instructor may modify the code; students can follow along and modify the code, or rewrite it, and in real-time see the new results. 
  
  
  
## Learning Outcomes

### Performance Objectives 

Students will obtain a basic knowledge of time series theory and methodology. They will be able to analyze time series data by exploratory analysis, by model identification and fitting, and by making applications such as forecasting. Students will know how to use R to perform these tasks: not only to apply common time series functions appropriately, but also to write R scripts that capture time series methodology. In addition to learning basic time series topics, including ARMA modeling, students will learn how to use entropy, frequency domain methods, and time series bootstraps.
 
### Content and Instructional Methods

The course will be drawn from the textbook's material, but presentations will be primarily rendered through R Notebooks. The instructional strategy will be to briefly discuss a new topic, and then demonstrate through R code the computational and empirical facets of the topic. Short exercises can then be given, where the teacher asks the students to modify the R code to generate a different result. Through the technology of the virtual format, the instruction can be paused to address student questions.
 
