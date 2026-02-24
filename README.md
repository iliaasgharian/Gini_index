# Decision Tree from Scratch (Gini Index)

#### This project implements a simple Decision Tree classifier from scratch using NumPy, based on the Gini impurity metric for splitting.


## 📌 What does this code do?
- Manual categorical encoding

- Gini impurity calculation

- Feature selection based on minimum Gini

- Recursive dataset splitting

## 📂 Dataset

#### The dataset represents medical-related categorical features:

| Feature   | Description    |
| --------- | -------------- |
| `bp`      | Blood pressure |
| `gender`  | Gender         |
| `diabets` | Diabetes (0/1) |
| `drug`    | Target label   |

## ⚙️ How It Works

### 1️⃣ Encoder Function

 ```python
    def encoder(data):
        .
        .
        .
        return data1.astype(int).T
```
- This function takes the original data and converts it into calculable numbers :

### 2️⃣ Gini Function
 
 ```python
    def gini(x,y):
        .
        .
        .
        return weighted 

```
- Computes weighted Gini impurity

- Used to measure split quality

- Lower value = better split

### 3️⃣ Split Function

 ```python
    def split(x,y):
        .
        .
        .
        return mainlist,nname

```

#### Calculates Gini for each feature

#### Selects feature with minimum impurity

#### Splits dataset based on that feature

#### Returns:

- Sub-datasets

- Updated feature names

## Requirements
- Python 3.x

- NumPy
### insstall numpy :
 ```python
 pip install numpy
 ```