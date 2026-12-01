**https://github.com/governify-next/zoo/tree/main/bluejay/us/psg2/2025-2026/v1.0.0**

## **Changelog**

| **Version** | **Date**       | **Description**                  | **Authors**           |
| ----------- | -------------- | -------------------------------- | --------------------- |
| **v1.0**    | **2026-11-30** | **Complete initial description** | **Antonio Rodríguez** |

## **Introduction and context**

This document provides a detailed explanation on how to correctly interpret the TPA in Bluejay. Some definitions in relation to the Governify ecosystem that will facilitate the understanding of the TPA are explained in the following points:

1. A **TPA (Team Practices Agreement)** is made up of **TPs (Team Practices)**.
2. Each **TP** is made up of one **guarantee.**
3. A **guarantee** defines what a work team must comply with to ensure its proper functioning.
4. Each **guarantee** needs an **objective**, which will be using one or more **metrics** along with a threshold value, and a **period** that defines the time boundary for the compliance of the guarantee.
5. Each **metric** represents a single variable that will be measured from a project.

> **Example**
>
> If we want the work team to make at least one pull request weekly, that will be our **TP**, which will be included in the **TPA**. We will then need to create a **guarantee,** which will have an **objective** that will need a **metric** to represent the variable “number of pull requests created by the team” (we will give it the ID “NUMBER_PR_CREATED”) and a **period**, which will be “weekly” in this case.
>
> Given all the previous context, our **guarantee’s objective** would be “NUMBER_PR_CREATED >= 1” and the **period** would be “weekly”.

The issues are tracked in a **ZenHub** board, whose pipelines are the columns used below ("In Progress", "In Review", "Done" and the closed issues as "Closed"). Branches and pull requests are taken from **GitHub**.

---

# Summary

- TPa: At least 75% of 'In Progress' issues must match creation of a branch. (by Team, Hourly)
- TPb: At least 75% of 'In Progress' issues must have different branches associated. (by Team, Hourly)
- TPc: At least 75% of 'In Review' issues must match creation of a Pull Request. (by Team, Hourly)
- TPd: At least 75% of 'Closed' or 'Done' issues must match merge of a Pull Request. (by Team, Hourly)
- TPe: Number of 'In Progress' issues (by Member, Hourly)
- TPf: Number of 'Closed' or 'Done' issues (by Member, Weekly)
- TPg: Percentage of approved merged PR (by Team, Weekly)
- TPh.1: Percentage of approved merged PR (by Member, Weekly)
- TPh.2: Number of approved merged PR (by Member, Weekly)
- TPi.1: Percentage of PR from others commented or reviewed (by Member, Weekly)
- TPi.2: Number of PR from others commented or reviewed (by Member, Weekly)

---

# **TPa: At least 75% of 'In Progress' issues must match creation of a branch. (by Team, Hourly)**

> **Rule:** When an issue is moved to "In Progress", a branch associated to this issue must be created.

<div align="center">

| Specification |                                          |
| :------------ | :--------------------------------------- |
| **Guarantee** | `GT_CORRELATION_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_BRANCHES_IN_PROGRESS_COLUMN_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_PROGRESS_COLUMN` |
| **Scope**     | Team                                     |
| **Period**    | Hourly                                   |

</div>

### Application steps

1. An **issue** in the "Todo" column is moved to the "In Progress" column.
2. A new branch is created from the "In Progress" issue using the **Development** section to link it automatically.

<div align="center">

|                                        Objective                                        |
| :-------------------------------------------------------------------------------------: |
| `MT_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_BRANCHES_IN_PROGRESS_COLUMN / MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_PROGRESS_COLUMN × 100 ≥ 75` |

</div>

**Where:**

- **MT_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_BRANCHES_IN_PROGRESS_COLUMN**: Number of "In Progress" issues with associated branches.
- **MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_PROGRESS_COLUMN**: Number of "In Progress" issues.

### Workflow example

1. The issue called “Creation of pets for vets” is moved from the "Todo" column to the "In Progress" column.
2. The branch called "pets-form" is created inside the issue's **Development** section.

### Evaluation example

If the team has **5** "In Progress" issues and **4** of them have an associated branch:

<div align="center">

$\displaystyle \text{Value} = \left(\frac{4}{5}\right) \times 100 = 80\text{％}$

</div>

Since 80% ≥ 75%, compliance is satisfied.

---

# **TPb: At least 75% of 'In Progress' issues must have different branches associated. (by Team, Hourly)**

> **Rule:** Each issue in "In Progress" must have a different branch associated with it.

<div align="center">

| Specification |                                                   |
| :------------ | :------------------------------------------------ |
| **Guarantee** | `GT_CORRELATION_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_DIFFERENT_BRANCHES_IN_PROGRESS_COLUMN_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_PROGRESS_COLUMN` |
| **Scope**     | Team                                              |
| **Period**    | Hourly                                            |

</div>

### Application steps

1. An issue in the "Todo" column is moved to the "In Progress" column.
2. A new branch is created from the "In Progress" issue using the **Development** section, and will not be associated with any other issue.

<div align="center">

|                                       Objective                                       |
| :-----------------------------------------------------------------------------------: |
| `MT_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_DIFFERENT_BRANCHES_IN_PROGRESS_COLUMN / MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_PROGRESS_COLUMN × 100 ≥ 75` |

</div>

**Where:**

- **MT_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_DIFFERENT_BRANCHES_IN_PROGRESS_COLUMN**: Number of "In Progress" issues that link a branch not linked by another issue.
- **MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_PROGRESS_COLUMN**: Number of "In Progress" issues.

### Workflow example

1. The issue called “Creation of pets for vets” is moved from the "Todo" column to the "In Progress" column.
2. The branch called "pets-form" is created inside the issue's **Development** section, and will not be associated with any other issue.

### Evaluation example

If the team has **4** "In Progress" issues and **3** of them link a branch not linked by another issue:

<div align="center">

$\displaystyle \text{Value} = \left(\frac{3}{4}\right) \times 100 = 75\text{％}$

</div>

Since 75% ≥ 75%, compliance is satisfied.

---

# **TPc: At least 75% of 'In Review' issues must match creation of a Pull Request. (by Team, Hourly)**

> **Rule:** When an issue is moved to "In Review", a Pull Request associated to that issue must be created.

<div align="center">

| Specification |                                     |
| :------------ | :---------------------------------- |
| **Guarantee** | `GT_CORRELATION_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_PULL_REQUESTS_OPEN_STATUS_IN_REVIEW_COLUMN_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_REVIEW_COLUMN` |
| **Scope**     | Team                                |
| **Period**    | Hourly                              |

</div>

### Application steps

1. An issue in the "In Progress" column is moved to the "In Review" column.
2. A **pull request** is created.
3. The new open pull request is associated to the "In Review" issue using the **Development** section, either from the pull request or from the issue itself.

<div align="center">

|                                     Objective                                      |
| :--------------------------------------------------------------------------------: |
| `MT_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_PULL_REQUESTS_OPEN_STATUS_IN_REVIEW_COLUMN / MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_REVIEW_COLUMN × 100 ≥ 75` |

</div>

**Where:**

- **MT_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_PULL_REQUESTS_OPEN_STATUS_IN_REVIEW_COLUMN**: Number of "In Review" issues with an associated open pull request.
- **MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_REVIEW_COLUMN**: Number of "In Review" issues.

### Workflow example

1. The issue called "Creation of user" is moved from the "In Progress" column to the "In Review" column.
2. The pull request called "user-form" is created.
3. The open pull request called "user-form" is associated to the issue called “Creation of user” located in the "In Review" column.

### Evaluation example

If the team has **4** "In Review" issues and **3** of them have an associated open pull request:

<div align="center">

$\displaystyle \text{Value} = \left(\frac{3}{4}\right) \times 100 = 75\text{％}$

</div>

Since 75% ≥ 75%, compliance is satisfied.

---

# **TPd: At least 75% of 'Closed' or 'Done' issues must match merge of a Pull Request. (by Team, Hourly)**

> **Rule:** When an issue is moved to "Done" or closed, the Pull Request associated to the issue must be merged.

<div align="center">

| Specification |                                   |
| :------------ | :-------------------------------- |
| **Guarantee** | `GT_CORRELATION_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_PULL_REQUESTS_MERGED_STATUS_CLOSED_DONE_COLUMN_COUNT_SNAP_GQL_ZENHUB_ISSUES_CLOSED_DONE_COLUMN` |
| **Scope**     | Team                              |
| **Period**    | Hourly                            |

</div>

### Application steps

1. An issue in the "In Review" column is moved to the "Done" column or closed.
2. The pull request associated to the issue is merged.

<div align="center">

|                                  Objective                                   |
| :--------------------------------------------------------------------------: |
| `MT_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_PULL_REQUESTS_MERGED_STATUS_CLOSED_DONE_COLUMN / MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_CLOSED_DONE_COLUMN × 100 ≥ 75` |

</div>

**Where:**

- **MT_COUNT_SNAP_GQL_ZENHUB_SNAP_GQL_GITHUB_ISSUES_WITH_PULL_REQUESTS_MERGED_STATUS_CLOSED_DONE_COLUMN**: Number of "Closed" or "Done" issues with an associated merged pull request.
- **MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_CLOSED_DONE_COLUMN**: Number of "Closed" or "Done" issues.

### Workflow example

1. The issue called “Creation of admin” is moved from the "In Review" column to the "Done" column.
2. The open pull request called "admin-form" is merged.

### Evaluation example

If the team has **4** "Closed" or "Done" issues and **3** of them have an associated merged pull request:

<div align="center">

$\displaystyle \text{Value} = \left(\frac{3}{4}\right) \times 100 = 75\text{％}$

</div>

Since 75% ≥ 75%, compliance is satisfied.

---

# **TPe: Number of 'In Progress' issues (by Member, Hourly)**

> **Rule:** A developer should only be working on one issue at a time.

<div align="center">

| Specification |                                          |
| :------------ | :--------------------------------------- |
| **Guarantee** | `GT_NUMBER_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_PROGRESS_COLUMN_ASSIGNED_TO_MEMBER` |
| **Scope**     | Member                                   |
| **Period**    | Hourly                                   |

</div>

### Application steps

1. An issue is moved to the "In Progress" column only if we are not working on another issue.

<div align="center">

|              Objective              |
| :---------------------------------: |
| `MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_PROGRESS_COLUMN_ASSIGNED_TO_MEMBER ≤ 1` |

</div>

**Where:**

- **MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_IN_PROGRESS_COLUMN_ASSIGNED_TO_MEMBER**: Number of "In Progress" issues assigned to each member.

### Workflow example

1. The member Alexander does not have any issues "In Progress".
2. He decides to move an issue that is assigned to him into the "In Progress" column.
3. He wants to take on a new issue, but prior to moving it into "In Progress", he must move the issue that is already "In Progress" into the "In Review" column. Then, he will be able to start a new issue.

### Evaluation example

If Alexander has **2** "In Progress" issues, the value is **2**. Since $2 \nleq 1$, compliance is not satisfied.

---

# **TPf: Number of 'Closed' or 'Done' issues (by Member, Weekly)**

> **Rule:** Each developer should be finishing at least 1 issue per week.

<div align="center">

| Specification |                                   |
| :------------ | :-------------------------------- |
| **Guarantee** | `GT_NUMBER_COUNT_SNAP_GQL_ZENHUB_ISSUES_UPDATED_IN_PERIOD_CLOSED_DONE_COLUMN_ASSIGNED_TO_MEMBER` |
| **Scope**     | Member                            |
| **Period**    | Weekly                            |

</div>

### Application steps

1. An issue is moved to the "Done" column or closed.

<div align="center">

|           Objective           |
| :---------------------------: |
| `MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_UPDATED_IN_PERIOD_CLOSED_DONE_COLUMN_ASSIGNED_TO_MEMBER ≥ 1` |

</div>

**Where:**

- **MT_COUNT_SNAP_GQL_ZENHUB_ISSUES_UPDATED_IN_PERIOD_CLOSED_DONE_COLUMN_ASSIGNED_TO_MEMBER**: Number of "Closed" or "Done" issues assigned to each member and updated in the last week.

### Workflow example

1. The member Paul has not put any issues into the "Done" column this week yet. So he must finish an issue before the weekend in order to comply with the established team practice.
2. Paul has a pull request approved by his team, so he proceeds to move the issue related to that pull request from the "In Review" column to the "Done" column, thus complying with the team practice.

### Evaluation example

If Paul completed **2** issues this week, the value is **2**. Since $2 \ge 1$, compliance is satisfied.

---

# **TPg: Percentage of approved merged PR (by Team, Weekly)**

> **Rule:** Each Pull Request should be approved before merging.

<div align="center">

| Specification |                                                                     |
| :------------ | :------------------------------------------------------------------ |
| **Guarantee** | `GT_CORRELATION_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_WITH_REVIEWS_APPROVED_STATE_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS` |
| **Scope**     | Team                                                                |
| **Period**    | Weekly                                                              |

</div>

### Application steps

1. A pull request is created by a member.
2. A different member reviews the pull request with an approval review.
3. The pull request is merged.

<div align="center">

|                                   Objective                                    |
| :----------------------------------------------------------------------------: |
| `MT_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_WITH_REVIEWS_APPROVED_STATE / MT_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS × 100 ≥ 75` |

</div>

**Where:**

- **MT_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_WITH_REVIEWS_APPROVED_STATE**: Number of merged pull requests with at least one approved review by the team in the last week.
- **MT_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS**: Number of merged pull requests by the team in the last week.

### Workflow example

1. John creates a new pull request.
2. Elon reviews the pull request and approves it.
3. The pull request can now be merged.

### Evaluation example

If the team has **8** merged pull requests this week and **6** of them have at least one approved review:

<div align="center">

$\displaystyle \text{Value} = \left(\frac{6}{8}\right) \times 100 = 75\text{％}$

</div>

Since 75% ≥ 75%, compliance is satisfied.

---

# **TPh.1: Percentage of approved merged PR (by Member, Weekly)**

> **Rule:** Each developer should only merge a Pull Request if it is approved by his teammates.

<div align="center">

| Specification |                                                                       |
| :------------ | :-------------------------------------------------------------------- |
| **Guarantee** | `GT_CORRELATION_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_WITH_REVIEWS_APPROVED_STATE_MERGED_BY_MEMBER_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_MERGED_BY_MEMBER` |
| **Scope**     | Member                                                                |
| **Period**    | Weekly                                                                |

</div>

### Application steps

1. A pull request is created by a member.
2. A different member reviews the pull request with an approval review.
3. The pull request is merged.

<div align="center">

|                                     Objective                                      |
| :--------------------------------------------------------------------------------: |
| `MT_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_WITH_REVIEWS_APPROVED_STATE_MERGED_BY_MEMBER / MT_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_MERGED_BY_MEMBER × 100 ≥ 75` |

</div>

**Where:**

- **MT_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_WITH_REVIEWS_APPROVED_STATE_MERGED_BY_MEMBER**: Number of pull requests merged by each member with at least one approved review during the last week.
- **MT_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_MERGED_BY_MEMBER**: Number of pull requests merged by the same member during the last week.

### Workflow example

1. John creates a new pull request.
2. Elon reviews the pull request and approves it.
3. The pull request can now be merged.

### Evaluation example

If John merged **4** pull requests this week and **3** of them had approved reviews:

<div align="center">

$\displaystyle \text{Value} = \left(\frac{3}{4}\right) \times 100 = 75\text{％}$

</div>

Since 75% ≥ 75%, compliance is satisfied.

---

# **TPh.2: Number of approved merged PR (by Member, Weekly)**

> **Rule:** Each developer must merge at least one pull request approved by his teammates per week.

<div align="center">

| Specification |                                           |
| :------------ | :---------------------------------------- |
| **Guarantee** | `GT_NUMBER_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_WITH_REVIEWS_APPROVED_STATE_MERGED_BY_MEMBER` |
| **Scope**     | Member                                    |
| **Period**    | Weekly                                    |

</div>

### Application steps

1. A pull request is created by a member.
2. A different member reviews the pull request with an approval review.
3. The pull request is merged.

<div align="center">

|                     Objective                      |
| :------------------------------------------------: |
| `MT_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_WITH_REVIEWS_APPROVED_STATE_MERGED_BY_MEMBER ≥ 1` |

</div>

**Where:**

- **MT_COUNT_HIST_GQL_GITHUB_MERGED_PULL_REQUESTS_WITH_REVIEWS_APPROVED_STATE_MERGED_BY_MEMBER**: Number of pull requests merged by each member with at least one approved review during the last week.

### Workflow example

1. John creates a new pull request.
2. Elon reviews the pull request and approves it.
3. The pull request can now be merged.

### Evaluation example

If John merged **3** pull requests this week and **2** of them had approved reviews, the value is **2**. Since $2 \ge 1$, compliance is satisfied.

---

# **TPi.1: Percentage of PR from others commented or reviewed (by Member, Weekly)**

> **Rule:** Each developer should comment on or review the Pull Requests opened by other teammates.

<div align="center">

| Specification |                                           |
| :------------ | :---------------------------------------- |
| **Guarantee** | `GT_CORRELATION_COUNT_HIST_GQL_GITHUB_REVIEWABLE_PULL_REQUESTS_COMMENTED_OR_REVIEWED_BY_MEMBER_COUNT_HIST_GQL_GITHUB_REVIEWABLE_PULL_REQUESTS_NOT_AUTHORED_BY_MEMBER` |
| **Scope**     | Member                                    |
| **Period**    | Weekly                                    |

</div>

### Application steps

1. A pull request is created by a member.
2. While the pull request is open, a different member leaves a comment or a review with text on it.

<div align="center">

|                     Objective                      |
| :------------------------------------------------: |
| `MT_COUNT_HIST_GQL_GITHUB_REVIEWABLE_PULL_REQUESTS_COMMENTED_OR_REVIEWED_BY_MEMBER / MT_COUNT_HIST_GQL_GITHUB_REVIEWABLE_PULL_REQUESTS_NOT_AUTHORED_BY_MEMBER × 100 ≥ 20` |

</div>

**Where:**

- **MT_COUNT_HIST_GQL_GITHUB_REVIEWABLE_PULL_REQUESTS_COMMENTED_OR_REVIEWED_BY_MEMBER**: Number of pull requests from others, open at some point during the last week, that each member commented on or reviewed with text during the last week.
- **MT_COUNT_HIST_GQL_GITHUB_REVIEWABLE_PULL_REQUESTS_NOT_AUTHORED_BY_MEMBER**: Number of pull requests from others that were open at some point during the last week.

> **Note:** An approval review without text does not count as participation; the review must include a comment.

### Workflow example

1. John creates a new pull request.
2. Elon reads it and leaves a comment asking for a small change.
3. John updates the pull request and Elon approves it with the text "Looks good".

### Evaluation example

If **5** pull requests from others were open for Elon this week and he commented on or reviewed **2** of them:

<div align="center">

$\displaystyle \text{Value} = \left(\frac{2}{5}\right) \times 100 = 40\text{％}$

</div>

Since 40% ≥ 20%, compliance is satisfied.

---

# **TPi.2: Number of PR from others commented or reviewed (by Member, Weekly)**

> **Rule:** Each developer must comment on or review at least one Pull Request from his teammates per week.

<div align="center">

| Specification |                                           |
| :------------ | :---------------------------------------- |
| **Guarantee** | `GT_NUMBER_COUNT_HIST_GQL_GITHUB_REVIEWABLE_PULL_REQUESTS_COMMENTED_OR_REVIEWED_BY_MEMBER` |
| **Scope**     | Member                                    |
| **Period**    | Weekly                                    |

</div>

### Application steps

1. A pull request is created by a member.
2. While the pull request is open, a different member leaves a comment or a review with text on it.

<div align="center">

|                     Objective                      |
| :------------------------------------------------: |
| `MT_COUNT_HIST_GQL_GITHUB_REVIEWABLE_PULL_REQUESTS_COMMENTED_OR_REVIEWED_BY_MEMBER ≥ 1` |

</div>

**Where:**

- **MT_COUNT_HIST_GQL_GITHUB_REVIEWABLE_PULL_REQUESTS_COMMENTED_OR_REVIEWED_BY_MEMBER**: Number of pull requests from others, open at some point during the last week, that each member commented on or reviewed with text during the last week.

### Workflow example

1. John creates a new pull request.
2. Elon leaves a review with text on it.

### Evaluation example

If Elon commented on or reviewed **2** pull requests from others this week, the value is **2**. Since $2 \ge 1$, compliance is satisfied.
