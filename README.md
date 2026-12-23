# Student Performance Analysis

**A beginner-friendly notebook that turns marks into answers.** It finds each student's average, the top student and who needs help, then draws a chart.

![Bar chart of the average score of four students](docs/screenshots/average-scores.png)

## What it does

1. Puts marks for maths, English and history into a pandas table
2. Works out the average for each student
3. Finds the student with the highest score
4. Lists students with an average below 80
5. Draws a bar chart with Matplotlib

The four students in it (Alice, Bob, Charlie and David) are made up.

| Student | Average | Needs help? |
|---|---|---|
| Alice | 46.67 | Yes |
| Bob | 56.67 | Yes |
| Charlie | 66.67 | Yes |
| David | 90.00 | No, top student |

## Run it

Read it on GitHub: [student_performance_analysis.ipynb](student_performance_analysis.ipynb). To run it yourself:

```bash
git clone https://github.com/bhavishyasingla1/Student-Performance-Analysis.git
cd Student-Performance-Analysis
pip install -r requirements.txt
jupyter notebook student_performance_analysis.ipynb
```

To use your own class, change the names and marks in the `data` table in the first cell.

---

Made by [Bhavishya Singla](https://bhavishyasingla.com). I build things with AI and show you how. [GitHub](https://github.com/bhavishyasingla1) · [LinkedIn](https://www.linkedin.com/in/bhavishyasingla1/)
