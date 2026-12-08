---
layout: default
title: International Student Enrollment Trends in the United States
---

**2005/06 – 2025/26**

Evita Joshi | CS 215: Introduction to Data Science

Whitman College | Fall 2026

---

## Introduction

Over the past 20 years, the international student population in the United States has changed significantly. However, looking at the total number of students alone does not tell us the whole story. Where students come from and what they pursue in the U.S. have also changed over time.

As an international student from Nepal, this topic is particularly interesting to me. I wanted to see how international student enrollment has changed over the years and how countries like Nepal compare to other countries.

Through this project, I explored three main questions:

1. How has overall international student enrollment changed over the past 20 years?
2. Which countries have experienced the largest increases and decreases in international student numbers, and how has the geographic distribution changed?
3. How has the distribution of international students across different academic categories changed over time?

## About the Data

For this project, I used three publicly available datasets from the Institute of International Education (IIE) Open Doors.

- **Overall Enrollment:** The total number of international students in the U.S. over time.
- **Places of Origin:** The number of international students coming from different countries and places.
- **Academic Level:** The distribution of international students across undergraduate, graduate, non-degree and Optional Practical Training (OPT) categories.

Although the original datasets cover a longer period, I focused on the academic years from 2005/06 to 2025/26 so that I could compare trends consistently across all three datasets.

It is also important to note that the total international student population reported by Open Doors includes students participating in OPT, not just students currently enrolled in classes.

## My Process

Before analyzing the data, I had to clean and reorganize the three datasets because they were structured differently. This involved removing unnecessary rows and columns, standardizing academic years, checking for missing values and making sure the datasets could be compared.

I then used Python to explore changes in student numbers, calculate growth rates and compare patterns across countries and academic categories. I created visualizations to make these patterns easier to understand.

I also learned a new technique called change-point detection, which helped me explore when noticeable shifts in enrollment growth occurred.

The complete code and more detailed explanations of my analysis are available in my [GitHub repository](https://github.com/Evitajoshi/-cs215-portfolio).

---

## 1. How Has International Student Enrollment Changed Over Time?

Over the past 20 years, the international student population in the U.S. has more than doubled, increasing from 564,766 in 2005/06 to 1,146,163 in 2025/26. This represents an overall increase of approximately **103%**.

![International student enrollment over time](images/enrollment_trends.png)

The graph shows that although the overall trend has been upward, growth has not always been consistent. One of the most noticeable declines occurred during the COVID-19 pandemic, followed by a strong recovery in the following years.

The international student population reached its highest point in 2024/25, before experiencing a slight decline in 2025/26.

### When Did Enrollment Change the Most?

Looking at the total number of students tells us how the population has changed, but looking at annual growth rates helps us understand how quickly these changes happened.

![Annual international student enrollment growth](images/annual_growth.png)

The largest annual decrease occurred in 2020/21, when international student numbers dropped by approximately **15%**. In contrast, the largest percentage increase occurred in 2022/23, with growth of around **11.46%**.

What I found interesting was how quickly the international student population recovered after the pandemic. However, the decline in the most recent academic year raises questions about whether this growth will continue in the future.

---

## 2. Where Are International Students Coming From?

While the overall number of international students in the U.S. has increased, this growth has not been equally distributed across countries. Some countries have experienced significant increases, while others have seen a decline.

![Countries with the largest increases and decreases](images/country_changes.png)

India experienced the largest increase in international student numbers, followed by China. Nepal had the third-largest increase among the places compared, with Vietnam and Bangladesh also experiencing considerable growth. On the other hand, Japan and South Korea experienced the largest decreases.

As someone from Nepal, I found this particularly interesting. The number of Nepali students increased from **6,061 in 2005/06 to 29,058 in 2025/26**. I expected this number to have increased, but I was surprised to see Nepal among the countries with the largest increases.

### The Growing Share of India and China

After looking at individual countries, I wanted to understand how much of the overall international student population comes from India and China.

![Changing share of students from India, China and other places](images/geographic_distribution.png)

In 2005/06, India and China together accounted for approximately **24.63%** of the international student population in the U.S. By 2025/26, their combined share had increased to **51.82%**.

This means that more than half of the international student population now comes from these two countries alone.

One of my main takeaways from this analysis was that the international student population has not only grown but has also become more geographically concentrated. Looking at overall enrollment numbers alone would not have revealed this change.

---

## 3. How Have Academic Categories Changed Over Time?

Another aspect I wanted to explore was what international students are pursuing in the U.S. Has the overall growth mainly come from undergraduate students, graduate students, or students participating in practical training?

![International students by academic category over time](images/academic_categories.png)

Both undergraduate and graduate student numbers increased over the past 20 years, while the non-degree category experienced relatively little overall growth. However, the most noticeable change was in Optional Practical Training (OPT).

OPT allows eligible international students to gain work experience related to their field of study in the United States.

The number of students participating in OPT increased from 38,096 in 2005/06 to 335,785 in 2025/26. This represents an increase of approximately **781%**.

### Why Is the Growth of OPT Important?

In 2005/06, OPT participants made up only 6.75% of the total international student population. By 2025/26, this had increased to 29.30%.

What I found particularly interesting was that OPT alone accounted for approximately **51% of the overall increase in international student numbers** over the past 20 years.

This shows that the growth of the international student population is not just about more students attending universities. Practical training has also become a much larger part of the international student experience in the U.S.

This was one of the most interesting findings from my project because it changed how I understood the overall enrollment numbers.

---

## 4. Identifying Shifts in Enrollment Growth

While looking at the annual growth rates, I noticed that some periods had more consistent growth than others. I wanted to see if there was a way to identify these shifts using the data rather than just visually inspecting the graph.

For this part of the project, I learned a new technique called **change-point detection** using a Python library called ruptures.

Change-point detection helps identify points in a dataset where the overall pattern changes. In my case, I used it to identify changes in the average annual growth rate of international student enrollment.

![Change-point detection in international student enrollment growth](images/change_points.png)

The analysis identified two change points, separating the data into three periods:

| Period | Average Annual Growth |
| --- | ---: |
| 2006/07 – 2017/18 | 5.70% |
| 2018/19 – 2020/21 | -5.59% |
| 2021/22 – 2025/26 | 4.73% |

The first period shows positive average growth, followed by a period of negative average growth and then a return to positive growth.

What I found interesting was that the first shift was identified before the COVID-19 pandemic. This suggests that the slowdown in enrollment growth may have started before the pandemic, although more research would be needed to understand why.

I learned this technique by exploring the ruptures documentation and experimenting with different settings to understand how they affected the results.

Although this technique helped me identify patterns that were not as obvious from looking at the original graph, it does not explain what caused these changes.

---

## Conclusion

Going into this project, I knew that the international student population in the U.S. had grown over time, but I did not realize how much its composition had changed.

The number of international students has more than doubled over the past 20 years, but this growth has not been evenly distributed across countries or academic categories. India and China now account for more than half of the international student population, while OPT has contributed to more than half of the overall growth.

As an international student from Nepal, it was also interesting to see how much the number of Nepali students has increased and how Nepal compares to other countries.

Overall, this project helped me understand why it is important to look beyond total numbers. Breaking down the data by country, academic category and time period revealed patterns that I would not have noticed otherwise.

## Limitations and Future Directions

Although this analysis helped me identify several interesting trends, the datasets do not explain why these changes occurred. Factors such as visa policies, economic conditions, education costs and employment opportunities could all influence international students' decisions.

Another limitation is that the data is reported annually and at an aggregate level, which makes it difficult to understand individual student experiences. The change-point analysis is also based on only 20 annual growth observations, so its results should be interpreted as exploratory rather than definitive.

If I had more time, I would be interested in exploring how changes in immigration policies, tuition costs and employment opportunities relate to international student enrollment. I would also like to look more closely at the growth of Nepali students and explore what factors may have contributed to this increase.

---

## Data Sources and Project Materials

All three datasets used in this project are from the Institute of International Education (IIE) Open Doors.

- [Overall Enrollment](https://opendoorsdata.org/data/international-students/enrollment-trends/)
- [All Places of Origin](https://opendoorsdata.org/data/international-students/all-places-of-origin/)
- [Academic Level](https://opendoorsdata.org/data/international-students/academic-level/)

### Additional Resources

- [Ruptures Documentation](https://centre-borelli.github.io/ruptures-docs/)
- [Complete Project Notebook](https://github.com/Evitajoshi/-cs215-portfolio/blob/main/Final_project_EvitaJoshi.ipynb)
- [GitHub Repository](https://github.com/Evitajoshi/-cs215-portfolio)

The complete notebook includes my Python code, data cleaning process, detailed analysis, reflections and acknowledgments of outside resources.

---

*Evita Joshi | CS 215: Introduction to Data Science | Whitman College | Fall 2026*
