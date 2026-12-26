# Prompt Testing Report

Input: Online learning lets students study anywhere at their own pace. It saves travel time, but students may feel isolated and get distracted.

## V1 basic
**Prompt:** Summarize: {text}

**Output:**
Online learning offers flexible, location-independent study, but can lead to isolation and distractions.

**Score (1-5):** 3
**Remark:** Clear, but misses the travel time benefit.

## V2 limit
**Prompt:** Summarize in under 20 words: {text}

**Output:**
Online learning offers flexible, location-independent studying, but can cause isolation and distractions.

**Score (1-5):** 4
**Remark:** Within 20 words, but misses the travel time benefit.

## V3 role
**Prompt:** You are an editor. Summarize for a student in 2 bullet points: {text}

**Output:**
Here is a 2-bullet point summary for the student:

* **Pros:** You can study anywhere at your own pace and save travel time.
* **Cons:** You might feel isolated and easily distracted.

**Score (1-5):** 5
**Remark:** Covers all points in a student-friendly format; has an extra intro line.

## Conclusion
V3 (role + format) gave the best result.
