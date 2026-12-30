# Band Rehearsal Scheduler

**Turned a manual scheduling task of several hours into a ~5-minute decision by converting conflicting constraints into a single comparable score.**

[한국어 설명](README.ko.md)

## 1. Problem

As president of a university band (Spring 2025), I had to assign songs to rooms and time slots for every rehearsal. Three constraints were linked, so fixing one often broke another:

| Constraint | Why it was hard |
|---|---|
| **Member conflicts** | Members play in several songs, so moving one song affects others |
| **Absences** | Absentees change from one rehearsal to the next |
| **Practice balance** | Songs with fewer rehearsals need to catch up |

Building even one workable schedule by hand took several hours. So once I had one, I used it as it was, with no time left to look for a better option.

## 2. Approach

I separated what must hold from what can be traded off.

**Fixed rules**
- Must-practice songs are placed first, and songs marked as unnecessary are left out.
- A schedule is rejected if anyone is booked in three or more rooms at once.

**Scored trade-offs** (penalties; closer to 0 is better)

| Criterion | Penalty |
|---|---|
| Member conflicts | Conflict weight × members also booked in another room at that time |
| Absences | (100 − conflict weight) × absent members assigned |
| Practice balance | 0.1 × sum of squared deviations from the average rehearsal count |

One weight (0–100) sets the priority between avoiding conflicts and avoiding absences, so the organizer can adjust it for each rehearsal.

**Decision process**

1. Enter songs, members, absentees and number of rooms
2. Generate random candidate schedules within a time limit
3. Score and rank them
4. Review the top candidates, with conflicts and absences marked, and choose one

This changed the task from **building one workable schedule** to **choosing the best of many**. The tool narrows the options, and the organizer makes the final decision.

## 3. Result

**In actual use:** scheduling time fell from several hours to about 5 minutes, based on my own experience rather than a controlled test.

**In the demo** (fictional data: 20 members, 19 songs, 3 rooms, 12 slots): a 3-second search produced 1,020 valid candidates. The saved run's top two show how the score works:

| Rank | Score | Conflicts | Absent members assigned |
|---|---|---|---|
| 1 | −4.07 | 0 | 0 |
| 2 | −13.87 | 0 | 1 |

Candidate 2 ranks lower mainly because it includes one absent member, a 10-point penalty at the demo's conflict weight of 90. Results vary from run to run because the search is random.

## 4. Limitations and Next Steps

| Limitation | Possible improvement |
|---|---|
| Random search does not guarantee the best schedule | Use an optimization solver and compare the results |
| A member may still be booked in two rooms (penalized, not banned) | Make this rule optional |
| Time saved was not formally measured | Record planning time before and after |
| Four time slots and up to four rooms are fixed in the code | Move them to the input sheet |

## 5. My Role and Use of AI

- **Me:** defined the problem, constraints, scoring criteria and program structure, and ran the tool in practice
- **Claude:** assisted with writing the Python code
- **Codex:** helped prepare the public version (removed personal data, added the fictional demo and documentation)

## 6. Try It

1. Upload `scheduler_demo.ipynb` to Google Colab
2. Run all cells from top to bottom

No sign-in to Google Sheets or input file is needed.

| File | Purpose |
|---|---|
| `scheduler_demo.ipynb` | Demo with fictional data and saved results |
| `scheduler_colab.ipynb` | Original Google Sheets version, with personal data removed |
| `requirements.txt` | Python packages |

To use your own data in Google Sheets, see the [setup guide (Korean)](README.ko.md#7-google-sheets로-직접-사용하기). No real member data is included in this repository.
