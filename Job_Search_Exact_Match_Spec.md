# Spec: Exact title match in Job Description Searcher

## Goal

When a manager's search is an exact title match, the flow should return only that job. Today it also returns similar titles, so the agent asks the manager to choose even after they typed the exact title.

Example: searching "client services lead" returns both Client Services Lead and Client Services Team Lead.

## Who you're helping

I'm not a coder. If you can edit the flow directly, make the change and show me what you changed. If you can't, give me click-by-click steps with the exact expressions to paste. Read the live flow first. If any step name or expression doesn't match this spec, stop and tell me.

## Current behavior

Flow: **Job Description Searcher** (called by a Copilot Studio agent).

The relevant steps, all at the top level near the end of the flow:

1. `Filter_Agent_Matches` (Filter array) keeps items in `varMatches` with a score of 80 or higher.
2. `Set_variable` sets `varMatches` to `@body('Filter_Agent_Matches')`.
3. `Top_Score`, `Second_score`, and `Any_matches` set `varStatus` to single, multiple, or none.
4. `Respond_to_the_agent` returns `status`, `count`, `matchesjson`, and `source`.

Each item in `varMatches` has `jobCode`, `jobTitle`, `score`, and `matchedTerms`. Scores run from 0 to 100. Nothing gives an exact title priority over similar titles.

## Required behavior

Check in this order:

1. If any job's title equals the search text, return only that job. Ignore capitalization, extra spaces at either end, and the words "jd" or "job description" in the search text.
2. Otherwise, if exactly one job scored 99.9 or higher, return only that job.
3. Otherwise, return the same list as today.

If two or more jobs share the exact same title, return all of them.

## Changes

Add two steps between `Filter_Agent_Matches` and `Set_variable`, then edit `Set_variable`.

### 1. New Filter array: `Exact title match`

- Runs after: `Filter_Agent_Matches`
- From:

```text
@body('Filter_Agent_Matches')
```

- Condition (advanced mode):

```text
@equals(toLower(trim(coalesce(item()?['jobTitle'], ''))), trim(replace(replace(toLower(coalesce(triggerBody()?['text'], '')), ' job description', ''), ' jd', '')))
```

### 2. New Filter array: `Perfect score match`

- Runs after: `Exact_title_match`
- From:

```text
@body('Filter_Agent_Matches')
```

- Condition (advanced mode):

```text
@greaterOrEquals(float(coalesce(item()?['score'], 0)), 99.9)
```

### 3. Edit `Set_variable`

- Runs after: `Perfect_score_match` (was `Filter_Agent_Matches`)
- Variable: `varMatches` (no change)
- Current value: `@body('Filter_Agent_Matches')`
- New value:

```text
@if(greater(length(body('Exact_title_match')), 0), body('Exact_title_match'), if(equals(length(body('Perfect_score_match')), 1), body('Perfect_score_match'), body('Filter_Agent_Matches')))
```

When pasting into the designer's expression editor (fx), leave off the leading `@`. In a Filter array's advanced mode, keep it.

`Top_Score`, `Second_score`, and `Any_matches` don't need changes. With one item in the list, the status is already set to single.

## Don't change

- The flow's inputs (`text`, `text_1`) or outputs (`status`, `count`, `matchesjson`, `source`)
- Existing step or variable names
- The two Office Scripts
- The score settings: `varTitleAcceptScore` (0.85), `varTitleMinScore` (0.6), `varConfidentScore` (0.8), and `varConfidentGap` (0.15). They look like they were written for a 0 to 1 scale, but changing them affects when the description search runs. That's a separate fix.

## Tests

Run these after saving, and check `status`, `count`, and `matchesjson` in the run history.

| Search text | Expected result |
|---|---|
| client services lead | Single, count 1, Client Services Lead |
| Client Services Lead JD | Single, count 1, Client Services Lead |
| client services team lead | Single, count 1, Client Services Team Lead |
| client service lead (missing an "s") | Same list as before the change |
| universal banker 2 | Only Universal Banker II if it's the one job scoring 99.9 or higher; otherwise the same list as before |
| A title that doesn't exist | Same result as before the change |

Then publish the flow and test in a new chat with the agent: "can I update the client services lead jd?" should go straight to the full job description.

## Undo

Set `Set_variable` back to `@body('Filter_Agent_Matches')`. The two new steps can stay or be deleted.

## Report back

1. The steps you changed, with the before and after values
2. The result of each test
3. Anything in the live flow that didn't match this spec
