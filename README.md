[README.md](https://github.com/user-attachments/files/27053356/README.md)
# Quiz Leaderboard System

A Java solution for the SRM Internship Assignment — polls a quiz validator API 10 times, deduplicates events, aggregates scores, and submits the final leaderboard.

---

## Problem Summary

- Poll `/quiz/messages` 10 times (poll 0–9) with a 5-second delay between each.
- The API may return duplicate events across polls.
- Deduplicate using the composite key: `roundId + participant`.
- Aggregate total scores per participant.
- Submit the sorted leaderboard once to `/quiz/submit`.

---

## Project Structure

```
QuizLeaderboard/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── com/quiz/
                ├── Main.java              # Entry point
                ├── QuizClient.java        # Core logic: polling, dedup, aggregation, submit
                ├── QuizEvent.java         # Model: roundId, participant, score
                ├── PollResponse.java      # Model: API poll response
                └── LeaderboardEntry.java  # Model: participant + totalScore (sortable)
```

---

## How It Works

### 1. Polling
`QuizClient` sends 10 GET requests:
```
GET /quiz/messages?regNo=<YOUR_REG_NO>&poll=0
GET /quiz/messages?regNo=<YOUR_REG_NO>&poll=1
...
GET /quiz/messages?regNo=<YOUR_REG_NO>&poll=9
```
Each poll waits **5 seconds** before the next (as required).

### 2. Deduplication
Each event is identified by the key:
```
roundId + "::" + participant
```
A `HashSet<String>` tracks seen keys. If a key has already been processed, the event is skipped — preventing double-counting.

### 3. Score Aggregation
A `Map<String, Integer>` accumulates scores per participant across all unique events.

### 4. Leaderboard Generation
Participants are sorted in **descending order** of `totalScore`.

### 5. Single Submission
The leaderboard is submitted exactly once to `POST /quiz/submit`.

---

## Requirements

- Java 11 or higher
- Maven 3.6+

---

## Build & Run

### Build (creates fat JAR)
```bash
cd QuizLeaderboard
mvn clean package
```
This produces: `target/quiz-leaderboard.jar`

### Run
```bash
java -jar target/quiz-leaderboard.jar YOUR_REG_NO
```

Example:
```bash
java -jar target/quiz-leaderboard.jar 2024CS101
```

### Alternative: set environment variable
```bash
export REG_NO=2024CS101
java -jar target/quiz-leaderboard.jar
```

---

## Sample Output

```
=== Quiz Leaderboard System ===
Starting polls for regNo: 2024CS101

--- Poll 0 ---
Response [200]: {"regNo":"2024CS101","setId":"SET_1","pollIndex":0,"events":[...]}
  NEW event: QuizEvent{roundId='R1', participant='Alice', score=10}
  NEW event: QuizEvent{roundId='R1', participant='Bob', score=20}
  -> 2 new, 0 duplicates.
Waiting 5 seconds before next poll...

--- Poll 1 ---
...
  DUPLICATE skipped: QuizEvent{roundId='R1', participant='Alice', score=10}
  -> 0 new, 1 duplicates.
...

=== FINAL LEADERBOARD ===
#1  Bob                   120
#2  Alice                 100
-------------------------
Combined Total Score: 220

Submitting to: https://devapigw.vidalhealthtpa.com/srm-quiz-task/quiz/submit
...

=== SUBMISSION RESULT ===
Status: 200
Response: {"isCorrect":true,"isIdempotent":true,"submittedTotal":220,"expectedTotal":220,"message":"Correct!"}
```

---

## Key Design Decisions

| Concern | Approach |
|---|---|
| Deduplication | `HashSet` with composite key `roundId::participant` |
| Score aggregation | `Map.merge()` with `Integer::sum` |
| Sorting | `Comparable<LeaderboardEntry>` descending by `totalScore` |
| No external deps | Built-in `java.net.http.HttpClient` (Java 11+), manual JSON parsing |
| Single submission | `submitLeaderboard()` called exactly once after all polls |

---

## No External Dependencies

This project uses **zero third-party libraries**. All JSON parsing is done manually using string operations, and HTTP calls use the built-in `java.net.http.HttpClient` (available since Java 11).
