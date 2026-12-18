---
layout: default
title: Home
---

<script>
  document.documentElement.classList.add('js-reveal');
  document.addEventListener('DOMContentLoaded', function () {
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (e) {
        if (e.isIntersecting) {
          e.target.classList.add('is-visible');
          io.unobserve(e.target);
        }
      });
    }, { threshold: 0.15 });
    document.querySelectorAll('.main-content > *').forEach(function (el) {
      io.observe(el);
    });
  });
</script>

---
---


# World Happiness and Human Development

There are different ways to measure how well a country is performing and what needs to change. Therefore, different organizations created distinct indicators to record changes in a country. For example, there is GDP, which measures the value of all final goods and services produced within a country over a specific time period, usually a year. So, GDP tells us how much a country produces, but not how people are living. Therefore, there have been a variety of indices created to address that gap and find a way to collect data to show a bigger picture. 

One of the indices that came as a result to oppose only measuring the monetary aspects of a country is the Happiness Index, which is a self-reported survey where people rank how happy they are from 0-10, given how they feel about human well-being and social support rather than only relying on GDP. Another indicator that challenges the idea of measuring only economic indicators is the Human Development Index (HDI) measured by UNDP, which includes life expectancy, average schooling years, and gross national income per capita. They measure different things, but they share a common goal: collecting data on happiness and development to understand how people live in specific countries, what areas of public life they do well in, and where they need improvement. As Economics students, Sol and I have been taught how to use economic data and understand it to interpret the conditions of different countries; often, HDI and the Happiness Index stay outside of the picture. Therefore, we wanted to move away from purely economic data and explore different indices and discover the story behind them and how well they reveal the living standards in different countries. 

## Now that you got an idea of how happiness is measured, what do you think is the happiest country in the world? Give it a try :) 
<iframe src="globe_game (5).html" width="100%" height="700" frameborder="0"></iframe>

## Explanatory Data Anlysis
For our project, we collected data from two main sources: the World Bank, from which we selected 15 socioeconomic indicators, and Our World in Data, which we obtained happiness scores from the World Happiness Report and the Human Development Index (HDI) from UNDP. Using the data cleaning and merging techniques we learned in class, we created a final dataset covering 2012–2025, with 218 economies, 3,051 rows, and 22 columns. It is important to note that the 218 economies represent entities classified by the World Bank, including countries and territories, rather than exclusively independent countries. Since some economies have incomplete data, we excluded observations with missing or insufficient information depending on each research question to ensure more meaningful and reliable comparisons in some questions.

![Happiness across geographical regions](eda_1.png)

Our analysis then shows noticeable differences in both happiness levels and their distributions across regions. Some regions, particularly North America, tend to have higher happiness scores with relatively little variation. In contrast, regions such as the Middle East, North Africa, Afghanistan, and Pakistan exhibit a much wider distribution of happiness scores. This suggests that countries within the same geographical region do not necessarily experience similar levels of well-being.

![Happiness across income groups](eda_2.png)
For happiness score group by income group, the low income countries suggests lower happiness score while the high income countries experiences higher happiness score. However, the overlapping distributions might suggest that income alone does not determine happiness, and other economic and social factors may also play an important role.

## Q1: What is the relationship between HDI and Happiness Index?


Since HDI and the Happiness Score are similar on different levels, we wanted to understand whether there is any relationship between them. We hypothesize that countries with a higher Human Development Index will have a higher happiness score, and most of the countries with higher happiness levels will be high-income countries. 

To understand this relationship, we conducted a correlation analysis between these two indices and recorded it as a scatterplot that shows the correlation over the years. We can see that throughout the years, the Pearson correlation coefficient between HDI and Happiness Index was high and positive, around 0.80.

- The correlation line
![Correlation between HDI and Happiness](hdi_happiness_correlation.png)


Even though this correlation is strong, we cannot imply that development causes more happiness, which is why we want to further investigate this relationship. We were curious to see whether this relationship holds within groups of similar income level countries? That is why we wanted to break it down by income level. 

- By income level
![Correlation by Income Group](hdi_happiness_income.png)

Now, we can see that the relationship changes if we compare countries with different income levels. From the further analysis, we can see that the richer countries tend to score higher on both HDI and Happiness Score. Upper- and middle- income countries show no relationship at all. Once countries reach a similar level of income, higher HDI does not immediately mean higher happiness. 

## Q2: Which countries are becoming happier and which ones are becoming worse?
Because happiness is not constant over time and the improvements in the global living standards do not necessarily mean that every country is becoming happier so we want to examine how happiness has changed across countries between 2012 and 2025, identify countries with largest improvements and largest declines. To make the comparison consistent, we only include countries with reported scores in both years and drop the countries that did not have the scores for this two years.

<iframe src="top_10_countries.html" width="100%" height="650" style="border:0"></iframe>

We are then looking at the horizontal bar graph for the top countries that become happier and less happy by using increase (>0), decrease (<0), and no change (=0). The horizontal bar graph shows the 10 countries with the largest improvements and the 10 with the largest declines. Serbia (+1.878), Bulgaria (+1.722), and Kosovo (+1.688) experienced the greatest improvements, while Afghanistan (−2.594), Zimbabwe (−1.481), and Venezuela (−1.283) experienced the greatest declines. One interesting thing is that most countries with the largest improvements are located in Eastern Europe. This makes us curious about whether changes in happiness follow broader geographical patterns rather than occurring independently across countries.

Before examining geographical patterns, we wanted to distinguish substantial changes from relatively small fluctuations. A country whose happiness increased by only 0.01 points should not necessarily be considered happier in a meaningful way. Therefore, we chose half of the sample standard deviation of happiness changes as my threshold, which resulted in a value of 0.356 points.
- Happier: Change greater than 0.356.
- Unhappier: Change below −0.356.
- Small change: Change between −0.356 and 0.356.
We chose this approach because the threshold reflects the actual distribution of our data rather than selecting an arbitrary fixed number. However, this is a descriptive classification and does not establish statistical significance. Later, among 142 countries, 54 countries are happier, 59 countries are small change, and 29 countries are unhappier.

<iframe src="happiness_over_time.html" width="100%" height="600" style="border:0"></iframe>

The map reveals noticeable geographical patterns. Eastern Europe experienced considerable improvements, while several countries in Sub-Saharan Africa and the Middle East experienced declines. Interestingly, even within the same region, countries can experience very different changes. This suggests that geographical location alone cannot fully explain changes in happiness.

## Q3: Is the happiness gap shrinking?

We were curious to see whether the happiness gap between the happiest and the least happy country changed and how. Therefore, we created a fan-shaped diagram, where the line in the middle shows the average happiness score, and the light blue area shows the range of happiness scores reported by all countries. The darker blue area in the middle is 50% of the countries (25th to 75th percentile of happiness score). We can see that the gap is widening in the first diagram, but we notice that the gap became wider after 2020, so we wanted to further investigate our dataset. 

![Happiness Gap With and Without Outliers](happiness_gap_comparison.png)

We discovered that Afghanistan was an outlier in our data, as after the Taliban came to power in 2021, the living standards significantly decreased, which skewed our results. Therefore, we created another diagram by removing data from Afghanistan, so that we can see if there have been any changes in the happiness gap. The second visualization shows that the happiness gap is actually shrinking, as countries that were less happy are becoming happier, meaning living standards are increasing.   

![Happiness Gap With and Without Outliers](happiness_gap_without_outliers.png)


However, it is still important to acknowledge that the sharpest decline comes from  countries where political instability, financial crisis, and internal conflicts, such as Afghanistan, Ukraine, and Lebanon. It is important to keep these contexts in mind when looking at the global data and talking about happiness and development. 

## Q4: What factors associated with happiness and human development for countries? 
Next, we compare 15 socioeconomic indicators with both happiness and HDI. Looking at the distribution above, we decided to perform transformation for my data. GDP per capita is log transformed to allow for diminishing returns and reduce skew. CO₂ emissions and unemployment use log1p, which accommodates zero values. Inflation uses the inverse hyperbolic sine transformation (arcsinh), which can accommodate negative values as well as large positive values.

![Correlation with Happiness and HDI](correlation_happiness_hdi.png)

Life expectancy (0.75), internet access (0.74), education (0.73), and corruption control (0.68) are strongly positively associated with happiness. Inflation (−0.25) and income inequality measured by Gini (−0.19) have weaker negative associations.
Interestingly,log GDP per capita is strongly associated with happiness (r = 0.80) and HDI (r = 0.95), whereas GDP growth (r = −0.05 with happiness) and GDP per capita growth (r = 0.03) have very weak associations. 
It can suggest that the countries with higher GDP per capita can be happier, countries with higher GDP per capita tend to be happier, but faster-growing economies are not necessarily happier.

Lastly, GDP per capita, life expectancy, and internet access are the three strongest positive correlates of happiness and also rank among the strongest for HDI (internet access and education both round to 0.87 for HDI). However, these relationships are descriptive: they do not show that increasing any particular indicator would cause an increase in happiness.

## Q5: Which countries  are happier (or less happy) than their development predicts? 

We wanted to test whether we can predict happiness based on development and see how accurately our predictions would be. We used each country's HDI to predict how happy it "should" be, then compared that prediction with how happy its people actually say they are. 

![Expected vs Actual Happiness](expected_actual_happiness.png)

Seven of the ten countries that beat their prediction by the most are in Latin America (Guatemala, Costa Rica, El Salvador, Nicaragua, Mexico, Belize and Suriname). Despite not having a high HDI, their happiness comes close to that of wealthier nations, which can be explained by stronger social network systems and non-measurable factors.  

At the other end, many of the countries that fall furthest short, including Afghanistan, Syria, Ukraine, Lebanon, and Sri Lanka, went through war or economic collapse during these years. Development scores change slowly, but how people feel about their lives can drop quickly in a crisis situation. These factors show that there are still some factors that data alone cannot capture, but they still have an impact on the way people perceive happiness. 


## Q6: Does a country's level of happiness predict the stability of its happiness over time?
After identifying a negative relationship between average happiness and volatility, we wanted to explore whether average happiness could be used to predict how much a country's happiness fluctuates over time. For this, we learn and use pd.qcut() to divide countries into four approximately equal-sized groups according to their average happiness. The mean volatility falls consistently across the four groups: 0.1768, 0.1473, 0.1239, and 0.0750. The lowest-happiness group experiences about 2.36 times the average annual fluctuation of the highest-happiness group. This suggests that happiness inequality may extend beyond levels of happiness to the stability of well-being.

![Happiness Volatility Across Happiness Groups](happiness_volatility_boxplot.png)

We then compare a simple linear model with a quadratic model. The quadratic term increases R² only from 0.3113 to 0.3169, and adjusted R² from 0.3069 to 0.3081. The linear model has a lower BIC (−443.8812 compared with −440.1194), which favors the simpler model when accounting for complexity. I therefore select simple linear regression.

![Predicting Happiness Volatility](happiness_volatility_regression.png)

The regression model explains 31.13% of the variation in happiness volatility with statistically significant p-value <0.001. For every one point increase in average happiness, the predicted annual volatility decreases by 0.0352 points.

Overall, happier countries tend to experience more stable happiness. In particular, the least happy quartile has about 2.36 times the average annual fluctuation of the happiest quartile.However, average happiness alone is not a strong predictor of volatility, as approximately 69% of the variation remains unexplained. Other socioeconomic and political factors may also contribute to happiness stability. Furthermore, the model has not been tested on unseen data, so its predictive accuracy remains uncertain. 

## Limitations
Our analysis has several limitations. First, correlation does not imply causation, so we cannot conclude that one socioeconomic factor directly causes greater happiness. Second, not all countries have complete data for every year, which may affect our comparisons. Happiness is also subjective and may be influenced by cultural differences. Lastly, our analysis covers only 2012–2025, and a longer time period could help us better understand long-term patterns.

## Things that we learnt
Throughout this project, we learned how to create new visualizations, including dumbbell charts, fan charts, and interactive geographical maps. We also learned how to use pd.qcut() to divide data into quartiles and apply data transformations such as log, log1p, and arcsinh. Lastly, we explored linear and quadratic regression using statsmodels in Python and compared models using R-squared and BIC.

## What we would do differently
If we had more time, we would investigate the relationships beyond correlation and explore additional factors that might explain differences in happiness. We would also explore better approaches to handling missing data and outliers, particularly countries like Afghanistan, without losing important information. Lastly, we would evaluate our regression models using unseen data and create more interactive visualizations that allow users to explore the dataset independently.

## Data Sources and Citation
World Happiness Report. “WHR Dashboard.” World Happiness Report, Gallup Analytics, https://data.worldhappiness.report/map.

United Nations Development Programme. “Human Development Index (HDI).” Human Development Reports, https://hdr.undp.org/data-center/human-development-index.

The World Bank Group. “API.” World Bank Data360, https://data360.worldbank.org/en/api.

Our World in Data. “Happiness and Life Satisfaction.” Our World in Data, https://ourworldindata.org/happiness-and-life-satisfaction.

Our World in Data. “Human Development Index (HDI).” Our World in Data, https://ourworldindata.org/human-development-index.

Yin, Remi, et al. “Life Satisfaction and the Human Development Index Across the World.” Journal of Cross-Cultural Psychology, vol. 54, no. 2, 2023, pp. 269–282. https://doi.org/10.1177/00220221211044784.

## Another Sources
We have used in-class lectures, practice notebook coding form CS-215 Class. We seek help from Data Fellow at the Center for Data Discovery in Penrose Library. Lastly, we also seek help from AI through out the project including debugging Python code and learn how to create HTML components for our GitHub website. We take responsibility for all the final turn-in content and making the final decisions for all the steps.

## Time to test yourself!!!!

<iframe src="quiz.html" width="100%" height="600" style="border:0"></iframe>

Created by Sayora Idibekova and Sol Tran

