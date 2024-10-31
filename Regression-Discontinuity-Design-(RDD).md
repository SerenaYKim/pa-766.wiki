We will replicate the results of [Carpenter, Christopher, and Carlos Dobkin. "The effect of alcohol consumption on mortality: regression discontinuity evidence from the minimum drinking age." American Economic Journal: Applied Economics 1, no. 1 (2009): 164-182.](https://drive.google.com/open?id=1-eae5b8CbLQ3YJth-ziZ9VV9Ao0gNFuh&usp=drive_fs)

Replication data are from [Mastering ‘Metrics](https://www.masteringmetrics.com/resources/)

### Install Packages


```
install.packages("dplyr")
install.packages("ggplot2")
install.packages("rddtools")
```

### Import the dataset

`carpenter_dobkin_2009` [data](https://drive.google.com/open?id=17VBPGl9A3etkUC0Uv9XNKuDrNrxG4LaZ&usp=drive_fs)

This data are not the raw data; it's summarized data 

### Plotting

```
library(ggplot2)
```

```
ggplot(carpenter_dobkin_2009, aes(x = agecell)) +
  # Actual values
  geom_point(aes(y = all, shape = "All"), size = 2) +
  geom_point(aes(y = internal, shape = "Internal"), size = 2) +
  geom_point(aes(y = external, shape = "External"), size = 2) +
  geom_point(aes(y = alcohol, shape = "Alcohol"), size = 2) +
  geom_point(aes(y = mva, shape = "MVA"), size = 2) +
  geom_point(aes(y = drugs, shape = "Drugs"), size = 2) +
  geom_point(aes(y = suicide, shape = "Suicide"), size = 2) +
  
  # Fitted values
  geom_line(aes(y = allfitted, linetype = "All Fitted")) +
  geom_line(aes(y = internalfitted, linetype = "Internal Fitted")) +
  geom_line(aes(y = externalfitted, linetype = "External Fitted")) +
  geom_line(aes(y = alcoholfitted, linetype = "Alcohol Fitted")) +
  geom_line(aes(y = mvafitted, linetype = "MVA Fitted")) +
  geom_line(aes(y = drugsfitted, linetype = "Drugs Fitted")) +
  geom_line(aes(y = suicidefitted, linetype = "Suicide Fitted")) +
  
  # Labels and title
  labs(x = "Age", y = "Death rate per 100,000",
       title = "Age Profiles for Death Rates by External Cause") +
  
  # Customize shapes and linetypes for each variable
  scale_shape_manual(name = "Cause", values = c(16, 17, 15, 18, 3, 4, 8)) +
  scale_linetype_manual(name = "Fitted Lines", values = c("solid", "dashed", "dotdash", "twodash", "longdash", "dotted", "dotdash")) +
  
  # Theme adjustments
  theme_minimal() +
  theme(legend.position = "top")
```
![0eafea69-f213-4aaa-a2b5-4438c8efa6ca](https://github.com/user-attachments/assets/2bdd2d77-124f-4ddb-a616-94c4f7966fc1)


### Estimation 

```
library(dplyr)
```


#### 01. Include the treatment variable (`threshold` or `D`)

Create the dummy variable: 
```
carpenter_dobkin_2009$D <- ifelse(carpenter_dobkin_2009$agecell >= 21, 1, 0)
```

Run the linear regression with the running variable and the treatment variable: 
```
rdd_estimation_01 <- lm(suicide ~ agecell + D, data = carpenter_dobkin_2009)
```

#### 02. Use the "centered" running variable instead

Create the centered age variable: 
```
carpenter_dobkin_2009 <- carpenter_dobkin_2009 %>%
mutate(
threshold = ifelse(agecell >= 21, 1, 0),
age_centered = agecell - 21
)
```

Run the linear regression with the centered running variable *INSTEAD*
```
rdd_estimation_02 <- lm(suicide ~ age_centered + D, data = carpenter_dobkin_2009)
```

#### 03. Addressing the problem with nonlinearity by including a interaction variable

Include the interaction variable, `D:I(age_centered)`, which will allow a different coefficients for the observations above the threshold

```
rdd_estimation_03 <- lm(suicide ~ age_centered + D + D:I(age_centered), data = carpenter_dobkin_2009)
```

#### 04. Adressing the problem with nonlinearity by including a quadratic term

```
rdd_estimation_04 <- lm(suicide ~ age_centered + D + D:I(age_centered) + I(age_centered^2), data = carpenter_dobkin_2009)
```


