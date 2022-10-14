Doing the same (cleaning data using google sheets, Then visualizing the data with help of tableau)

1. Converting Date in Text Format to Date Format


2. Created new column to find whether that date is weekday or weekend(using formulae =WEEKDAY(Date cell))(1 -Sunday.........,7-Saturday)
3. We get a number column which day of week it is, we are creating a new column(WEEKEND), so using formulae to change Saturday or Sunday as Weekend, which is True(1), remaining days are Weekdays(0)(Ex: =IF(OR(D2=7,D2=1),1,0))

![image](https://user-images.githubusercontent.com/31557847/195683097-35b35b70-7871-4643-b0c3-4d27846d2e27.png)

4. Clustering same offence descriptions to single group(Ex: INTOXICATED/IMPAIRED DRIVING is same as INTOXICATED & IMPAIRED DRIVING, so clustering INTOXICATED/IMPAIRED DRIVING into INTOXICATED & IMPAIRED DRIVING )(Using Find & Replace)

5. Finding incorrect representation of age like(negative ages) -43 to unknown
![image](https://user-images.githubusercontent.com/31557847/195692202-de532ce0-25b9-4944-aebf-12479510d8e6.png)

6.Created New column Time of Day to get at what time of day crime occured(using =HOUR(F2))
![image](https://user-images.githubusercontent.com/31557847/195696233-0d8b5bd7-7182-4f7f-87d2-57b81283d934.png)

7. Removed unnecessary columns like CMPLNT_TO_DT, CMPLNT_TO_TM,HADEVELOPT, HOUSING_PSA ,PARKS_NM, etc

8.Using Data-> Colum Stats
we found that 




