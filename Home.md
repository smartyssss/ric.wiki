https://github.com/NinadKarlekar/Practical_BscIT_MscIT_Ninad/tree/main/MscIT/Semester%201/Research_In_Computing

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Practical 1A >> Write a python program on descriptive statistics analysis.

import pandas as pd
#Create a Dictionary of series
d = {'Age':pd.Series([25,26,25,23,30,29,23,34,40,30,51,46]),
'Rating':pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8,3.78,2.98,4.80,4.10,3.65])}
#Create a DataFrame
df = pd.DataFrame(d)
print(df)
print('############ Sum ########## ')
print (df.sum())
print('############ Mean ########## ')
print (df.mean())
print('############ Standard Deviation ########## ')
print (df.std())

~~~~~~~~~~~~~~~~~~

Practical 1A (Excel) >> Write a program for obtaining descriptive statistics of data. In Excel
Go to File -> Options -> Add-ins -> Click on Analysis Toolpack -> click on Go
Tick mark Analysis toolpack -> click on OK -> The Data Analysis option will be added in Data tab
Now click on Data analysis -> Descriptive Statistiscs (available under Data Menu) -> click on OK

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac1B-1 >> Import data from different data sources (from Excel, csv, mysql, sql server, oracle to R/Python/Excel) >>>> this requires dataset (file name: IP_DATA_C_VKHCG.csv) >>>> to be run in Python

import sqlite3 as sq
import pandas as pd
#Drive Path
Base='G:/MScIT'
sDatabaseName=Base + '/rk.db'
conn = sq.connect(sDatabaseName)
#update the path where .csv is stored
sFileName='G:/MScIT/MScIT-SEM_I/Research in Computing/Practical 26082023/prac_02.csv'
print('Loading :',sFileName)
IP_DATA_ALL_FIX=pd.read_csv(sFileName,header=0,low_memory=False)
IP_DATA_ALL_FIX.index.names = ['RowIDCSV']
sTable='IP_DATA_ALL'
print('Storing :',sDatabaseName,' Table:',sTable)
IP_DATA_ALL_FIX.to_sql(sTable, conn, if_exists="replace")
print('Loading :',sDatabaseName,' Table:',sTable)
TestData=pd.read_sql_query("select * from IP_DATA_ALL;", conn)
print('## Data Values')
print(TestData)
print('################')
print('## Data Profile')
print('################')
print('Rows :',TestData.shape[0])
print('Columns :',TestData.shape[1])
print('### Done!! ############################################')

~~~~~~~~~~~~~~~~~~

Prac1B-1(Excel) >> Steps(Excel) & OUTPUT

    In Data tab, Click on Get Data.

    Select From file -> Select From Text/CSV


Select the csv file and Click on Import

Preview window will open -> click on Load

The File will be Imported and will be shown.

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac1B-2 >> Import data from different data sources (from Excel, csv, mysql, sql server, oracle to R/Python/Excel) >>>> this requires dataset (file name: Country_Currency) >>>> for Excel Import

import os
import pandas as pd
Base='F:/tmp/practical-data-science/VKHCG'
sFileDir=Base + '/01-Vermeulen/01-Retrieve/01-EDS/02-Python'

CurrencyRawData = pd.read_excel('F:/tmp/practical-data-science/VKHCG/01-Vermeulen/00-RawData/Country_Currency.xlsx')
sColumns = ['Country or territory', 'Currency', 'ISO-4217']
CurrencyData = CurrencyRawData[sColumns]
CurrencyData.rename(columns={'Country or territory': 'Country', 'ISO-4217': 'CurrencyCode'}, inplace=True)
CurrencyData.dropna(subset=['Currency'],inplace=True)
CurrencyData['Country'] = CurrencyData['Country'].map(lambda x: x.strip())
CurrencyData['Currency'] = CurrencyData['Currency'].map(lambda x: x.strip())
CurrencyData['CurrencyCode'] = CurrencyData['CurrencyCode'].map(lambda x: x.strip())
print(CurrencyData)

print('~~~~~~ Data from Excel Sheet Retrived Successfully ~~~~~~~ ')

~~~~~~~~~~~~~~~~~~


Prac1B-2 Excel
In Data tab, Click on Get Data

Select From file -> Select From Excel Workbook.



Select the Excel worksheet to import -> click on OK

Navigator Window will open -> Select the sheets you want to import -> Click on Load

Data will be imported from the selected file and will be displayed

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac2A (Google Form) >> Design a survey form for a given case study, collect the primary data and analyse it.

Use Google Forms to create Survey
Question:
1.	You use your laptop for which purpose (check box)
2.	Which laptop brand you use currently (radio button)
3.	Which is your preferred laptop brand (check box)
4.	How happy are you with your current laptop brand (radio button)
5.	For what activities do you want to use your laptop at home ? (check box)
6.	Which type of laptop is better (radio button)
7.	What screen size do you prefer (radio button)
8.	What type of storage you prefer (radio button)

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac2B (Excel)
Perform analysis of given secondary data 
>> world population data to be used

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac3A > Perform testing of hypothesis using one sample t-test >>>> this requires data set (ages.csv)

from scipy.stats import ttest_1samp
import numpy as np

ages = np.genfromtxt("G:/MScIT/MScIT-SEM_I/Research in Computing/Practical 26082023/ages.csv")
print(ages)
ages_mean = np.mean(ages)
print(ages_mean)
tset, pval = ttest_1samp(ages, 30)
print("p-values - ", pval)
if pval < 0.05:  # alpha value is 0.05
    print(" we are rejecting null hypothesis")
else:
    print("we are accepting null hypothesis")


~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac3B > Perform testing of hypothesis using two sample t-test

import numpy as np
from scipy import stats
from numpy.random import randn

N = 20
a = 5 * randn(100) + 50
b = 5 * randn(100) + 51
var_a = a.var(ddof=1)
var_b = b.var(ddof=1)
s = np.sqrt((var_a + var_b) / 2)
t = (a.mean() - b.mean()) / (s * np.sqrt(2 / N))
df = 2 * N - 2
# p-value after comparison with the t
p = 1 - stats.t.cdf(t, df=df)
print("t = " + str(t))
print("p = " + str(2 * p))
if t > p:
    print("Mean of two distribution are differnt and significant")
else:
    print("Mean of two distribution are same and not significant")


~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac3B(Excel)

    Write a program for t-test comparing two means for independent samples.

It’s in Excel, refer Ninad 

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac3C

    Perform testing of hypothesis using paired t-test.
This requires blood pressure.csv data set

from scipy import stats
import matplotlib.pyplot as plt
import pandas as pd
df = pd.read_csv("G:/MScIT/MScIT-SEM_I/Research in Computing/Practical 26082023/blood_pressure.csv")
print(df[['bp_before','bp_after']].describe())
#First let’s check for any significant outliers in
#each of the variables.
df[['bp_before', 'bp_after']].plot(kind='box')
# This saves the plot as a png file
plt.savefig('boxplot_outliers.png')
#################**#############################
# make a histogram to differences between the two scores.
df['bp_difference'] = df['bp_before'] - df['bp_after']
df['bp_difference'].plot(kind='hist', title= 'Blood Pressure Difference Histogram')
#Again, this saves the plot as a png file
#################**#############################
plt.savefig('blood pressure difference histogram.png')
stats.probplot(df['bp_difference'], plot= plt)
plt.title('Blood pressure Difference Q-Q Plot')
plt.savefig('blood pressure difference qq plot.png')
stats.shapiro(df['bp_difference'])
stats.ttest_rel(df['bp_before'], df['bp_after'])

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac4A (Excel)
Perform testing of hypothesis using chi-squared goodness-of-fit test.

Refer Ninad

Data Set Ready

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac4B (Excel)
Perform testing of hypothesis using chi-squared test of independence.

Data Set Ready

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac4B
Perform testing of hypothesis using chi-squared

import numpy as np
import pandas as pd
import scipy.stats as stats

np.random.seed(10)
stud_grade = np.random.choice(
    a=["O", "A", "B", "C", "D"], p=[0.20, 0.20, 0.20, 0.20, 0.20], size=100
)
stud_gen = np.random.choice(a=["Male", "Female"], p=[0.5, 0.5], size=100)
mscpart1 = pd.DataFrame({"Grades": stud_grade, "Gender": stud_gen})
print(mscpart1)
stud_tab = pd.crosstab(mscpart1.Grades, mscpart1.Gender, margins=True)
stud_tab.columns = ["Male", "Female", "row_totals"]
stud_tab.index = ["O", "A", "B", "C", "D", "col_totals"]
observed = stud_tab.iloc[0:5, 0:2]
print(observed)
expected = np.outer(stud_tab["row_totals"][0:5], stud_tab.loc["col_totals"][0:2]) / 100
print(expected)
chi_squared_stat = (((observed - expected) ** 2) / expected).sum().sum()
print("Calculated : ", chi_squared_stat)
crit = stats.chi2.ppf(q=0.95, df=4)
print("Table Value : ", crit)
if chi_squared_stat >= crit:
    print("H0 is Accepted ")
else:
    print("H0 is Rejected ")


~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac5A
Perform testing of hypothesis using Z-test. >>>> you need to install library “statsmodels” and need data set of >> blood_pressure.csv

rom statsmodels.stats import weightstats as stests
import pandas as pd
from scipy import stats

df = pd.read_csv("G:/MScIT/MScIT-SEM_I/Research in Computing/Practical 26082023/blood_pressure.csv")
df[["bp_before", "bp_after"]].describe()
print(df)
ztest, pval = stests.ztest(df["bp_before"], x2=None, value=156)
print(float(pval))
if pval < 0.05:
    print("reject null hypothesis")
else:
    print("accept null hypothesis")

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac5B > Two-Sample Z test >>>> you need to install library “statsmodels” and need data set of blood_pressure.csv


import pandas as pd
from statsmodels.stats import weightstats as stests

df = pd.read_csv("G:/MScIT/MScIT-SEM_I/Research in Computing/Practical 26082023/blood_pressure.csv")
df[["bp_before", "bp_after"]].describe()
print(df)
ztest, pval = stests.ztest(
    df["bp_before"], x2=df["bp_after"], value=0, alternative="two-sided"
)
print(float(pval))
if pval < 0.05:
    print("reject null hypothesis")
else:
    print("accept null hypothesis")

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac6A (Excel) > Perform testing of hypothesis using one-way ANOVA

Excel Steps
1.	Open scores.csv file

2.	Go to Data analysis -> Anova single factor -> ok

3.	Select input range as all values from [Average Score (SAT Math), Average Score (SAT Reading), Average Score (SAT Writing)] columns {S to V columns}

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac6B (Excel) > Perform testing of hypothesis using two-way ANOVA

Unable to Perform Refer Ninad

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac6C  > Perform testing of hypothesis using multivariate ANOVA (MANOVA) > use data set IRIS

import pandas as pd
from statsmodels.multivariate.manova import MANOVA
df = pd.read_csv('Iris.csv', index_col=0)
df.columns = df.columns.str.replace(".", "_")
df.head()
print('~~~~~~~~ Data Set ~~~~~~~~')
print(df)
maov = MANOVA.from_formula('SepalLengthCm + SepalWidthCm + \
PetalLengthCm + PetalWidthCm ~ Species', data=df)
print('~~~~~~~~ MANOVA Test Result ~~~~~~~~')
print(maov.mv_test())

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac7A(Excel)

    Perform the Random sampling for the given data and analyse it.

Refer Ninad 

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac7B

    Perform the Stratified sampling for the given data and analyse it.

import pandas as pd
import numpy as np
import matplotlib
import matplotlib.pyplot as plt
plt.rcParams['axes.labelsize'] = 14
plt.rcParams['xtick.labelsize'] = 12
plt.rcParams['ytick.labelsize'] = 12
import seaborn as sns
color = sns.color_palette()
sns.set_style('darkgrid')
import sklearn
from sklearn.model_selection import train_test_split
housing =pd.read_csv('housing.csv')
print(housing.head())
print(housing.info())
#creating a heatmap of the attributes in the dataset

correlation_matrix = housing.corr()
plt.subplots(figsize=(8,6))
sns.heatmap(correlation_matrix, center=0, annot=True, linewidths=.3)
corr =housing.corr()
print(corr['median_house_value'].sort_values(ascending=False))
sns.distplot(housing.median_income)
plt.show()

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~
Prac8A
Write a program for computing different correlation

import numpy as np
import matplotlib.pyplot as plt
np.random.seed(1)
# 1000 random integers between 0 and 50
x = np.random.randint(0, 50, 1000)
# Positive Correlation with some noise
y = x + np.random.normal(0, 10, 1000)
np.corrcoef(x, y)
#matplotlib.style.use('ggplot')
plt.scatter(x, y)
plt.show()

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac8B Write a program for computing different correlation


    B. Negative Correlation:

import numpy as np
import matplotlib.pyplot as plt
np.random.seed(1)
# 1000 random integers between 0 and 50
x = np.random.randint(0, 50, 1000)
# Negative Correlation with some noise
y = 100 - x + np.random.normal(0, 5, 1000)
np.corrcoef(x, y)
plt.scatter(x, y)
plt.show()
print("Practical 8-B")

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

8C. No/Weak Correlation: Write a program for computing different correlation

import numpy as np
import matplotlib.pyplot as plt
np.random.seed(1)
x = np.random.randint(0, 50, 1000)
y = np.random.randint(0, 50, 1000)
np.corrcoef(x, y)
plt.scatter(x, y)
plt.show()
print("Practical 8-C")

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac9A

    9A. Write a program to Perform linear regression for prediction.

import quandl, math
import numpy as np
import pandas as pd
#from sklearn.model_selection import train_test_split
#from sklearn import svm
#from sklearn.linear_model import LinearRegression
import matplotlib.pyplot as plt
from matplotlib import style
import datetime

style.use("ggplot")
df = quandl.get("WIKI/GOOGL")
df = df[["Adj. Open", "Adj. High", "Adj. Low", "Adj. Close", "Adj. Volume"]]
df["HL_PCT"] = (df["Adj. High"] - df["Adj. Low"]) / df["Adj. Close"] * 100.0
df["PCT_change"] = (df["Adj. Close"] - df["Adj. Open"]) / df["Adj. Open"] * 100.0
df = df[["Adj. Close", "HL_PCT", "PCT_change", "Adj. Volume"]]
forecast_col = "Adj. Close"
df.fillna(value=-99999, inplace=True)
forecast_out = int(math.ceil(0.01 * len(df)))
df["label"] = df[forecast_col].shift(-forecast_out)
X = np.array(df.drop(["label"], 1))
#X = preprocessing.scale(X)
X_lately = X[-forecast_out:]
X = X[:-forecast_out]
df.dropna(inplace=True)
y = np.array(df["label"])
X_train, X_test, y_train, y_test = sklearn.model_selection.train_test_split(
    X, y, test_size=0.2
)
clf = LinearRegression(n_jobs=-1)
clf.fit(X_train, y_train)
confidence = clf.score(X_test, y_test)
forecast_set = clf.predict(X_lately)
df["Forecast"] = np.nan
last_date = df.iloc[-1].name
last_unix = last_date.timestamp()
one_day = 86400
next_unix = last_unix + one_day
for i in forecast_set:
    next_date = datetime.datetime.fromtimestamp(next_unix)
    next_unix += 86400
df.loc[next_date] = [np.nan for _ in range(len(df.columns) - 1)] + [i]
df["Adj. Close"].plot()
df["Forecast"].plot()
plt.legend(loc=4)
plt.xlabel("Date")
plt.ylabel("Price")
plt.show()

print("Practical 9-A")

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac9B

    9B Perform polynomial regression for prediction.

import numpy as np
import matplotlib.pyplot as plt


def estimate_coef(x, y):
    # number of observations/points
    n = np.size(x)
    # mean of x and y vector
    m_x, m_y = np.mean(x), np.mean(y)
    # calculating cross-deviation and deviation about x
    SS_xy = np.sum(y * x) - n * m_y * m_x
    SS_xx = np.sum(x * x) - n * m_x * m_x
    # calculating regression coefficients
    b_1 = SS_xy / SS_xx
    b_0 = m_y - b_1 * m_x
    return (b_0, b_1)


def plot_regression_line(x, y, b):
    # plotting the actual points as scatter plot
    plt.scatter(x, y, color="m", marker="o", s=30)
    # predicted response vector
    y_pred = b[0] + b[1] * x
    # plotting the regression line
    plt.plot(x, y_pred, color="g")
    # putting labels
    plt.xlabel("x")
    plt.ylabel("y")
    # function to show plot
    plt.show()


def main():
    # observations
    x = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
    y = np.array([1, 3, 2, 5, 7, 8, 8, 9, 10, 12])
    # estimating coefficients
    b = estimate_coef(x, y)
    print("Estimated coefficients:\nb_0 = {} b_1 = {}".format(b[0], b[1]))
    # plotting regression line
    plot_regression_line(x, y, b)


if __name__ == "__main__":
    main()
print("Practical 9-B")

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~

Prac9B (Excel) Perform polynomial regression for prediction.

Refer Ninad

~~~~~~~~~~~~~~~~~~	~~~~~~~~~~~~~~~~~~


