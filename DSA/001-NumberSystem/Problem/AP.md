
---

# Arithmetic Progression (AP)

## What is AP?

An Arithmetic Progression is a sequence of numbers where the difference between consecutive numbers is always constant.

**Example:**

`2, 4, 6, 8, 10`

Common difference (d) = 2.

## Important Formulas

**Finding the nth term:**

$$  
a_n = a + (n-1)d  
$$

**Finding the sum of AP:**

$$  
S = \frac{n}{2}(a+l)  
$$

**Alternative sum formula:**

$$  
S = \frac{n}{2}[2a+(n-1)d]  
$$

## Formula Variables

|Symbol|Meaning|
|---|---|
|a|First term|
|l|Last term|
|n|Number of terms|
|d|Common difference|
|S|Sum of all terms|

## Application – LeetCode 1716

Weekly totals form an AP:

`28, 35, 42, 49, 56, …`

- First term (a) = 28
    
- Common difference (d) = 7
    
- Number of terms = Complete weeks (w)

**Complete weeks sum:**

$$  
S = \frac{w}{2}[56+(w-1)\times 7]  
$$

**Remaining days sum:**

$$  
R = r(w+1)+\frac{r(r-1)}{2}  
$$

Where:

- `w = n / 7`
    
- `r = n % 7`

**Complexity:** O(1) Time | O(1) Space