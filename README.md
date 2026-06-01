
# HackerRank Problem Solving Solutions 🚀

A collection of efficient and clean Python 3 solutions for various HackerRank problem-solving challenges. Organized systematically by domain and difficulty, this repository showcases algorithmic thinking and data structure implementations.

---

## Challenge: Find the Runner-Up Score!

### 📝 Problem Description
Given the participants' score sheet for your University Sports Day, you are required to find the runner-up score. You are given $n$ scores. Store them in a list and find the score of the runner-up (the strictly second-highest value).

### Input Format
* The first line contains $n$ (the number of scores).
* The second line contains an array $A[]$ of $n$ integers each separated by a space.

### Constraints
* $2 \le n \le 10$
* $-100 \le A[i] \le 100$

### Output Format
* Print the runner-up score.

---

### 💻 Sample Case

**Sample Input 0**
```text
5
2 3 6 6 5

solution :-
if __name__ == '__main__':
    n = int(input())
    arr = map(int, input().split())
    
    # Remove duplicates by converting to a set
    unique_scores = set(arr)
    
    # Remove the absolute maximum score
    unique_scores.remove(max(unique_scores))
    
    # The new maximum of the remaining elements is the runner-up score
    print(max(unique_scores))
