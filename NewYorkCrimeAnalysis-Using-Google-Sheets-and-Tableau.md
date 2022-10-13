Doing the same (cleaning data using google sheets, Then visualizing the data with help of tableau)

1. Converting Date in Text Format to Date Format


2.Created new column to find whether that date is weekday or weekend(using formulae =WEEKDAY(Date cell))(1 -Sunday.........,7-Saturday)
3.We get a number column which day of week it is, we are creating a new column(WEEKEND), so using formulae to change Saturday or Sunday as Weekend, which is True(1), remaining days are Weekdays(0)(Ex: =IF(OR(D2=7,D2=1),1,0))
![image](https://user-images.githubusercontent.com/31557847/195683097-35b35b70-7871-4643-b0c3-4d27846d2e27.png)



