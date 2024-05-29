This page details the data pulled from the `scenarios` endpoint and relates it to the frontend.

❗ "Milestones" on the SmartPM UI are equivalent to "scenarios" on the backend ❗ 

![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/ddcf212f-75e2-4e37-8f57-52c05258f1c2)

## GET: Scenarios for Project
_Retrieve all the scenarios and their related meta data for a given project_

<details><summary>See More</summary>
<hr>

### Response
An example response from this endpoint is shown below and more detail is provided below regarding the key-value pairs.

```json
[
    {
        "id": 306,
        "modelId": 91,
        "name": "Full Schedule",
        "description": null,
        "dataDate": "2024-05-02",
        "scenarioType": "COMPLETE",
        "activityId": null
    },
    {
        "id": 307,
        "modelId": 91,
        "name": "SUBSTANTIAL COMPLETION / TCO",
        "description": "Auto-generated from import, tracking to SUBSTANTIAL COMPLETION / TCO (CMS.1100)",
        "dataDate": "2024-05-02",
        "scenarioType": "PARTIAL",
        "activityId": 120127
    },
    {
        "id": 392,
        "modelId": 91,
        "name": "STAIR PRESSURIZATION / FIRE INSPECTIONS",
        "description": "STAIR PRESSURIZATION / FIRE INSPECTIONS",
        "dataDate": "2024-05-02",
        "scenarioType": "PARTIAL",
        "activityId": 120126
    }
]
```

| Variable | Type | Example | Relationship to Frontend | Screenshot |
| --- | --- | --- | --- | :-: |
| `id` | `int` | 306 | Numeric identifier for the scenario | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/3f247875-f6a7-4fb8-8812-9f13d020f248) | 
| `modelId` | `int` | 91 | Numeric identifier for a collection of schedules used for an analysis - see [here](https://help.smartpmtech.com/modeling-scenarios) | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/faeb536d-6467-4084-8486-c65b2625db2f) |
| `name` | `str` | "Full Schedule" | Name of the scenario - typically based on the selected activity from schedule | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/d41686a1-4fd7-47c8-8835-c3124066cc5f) |
| `description` | `str` | "Auto-generated from import, tracking to Milestones - Substantial Completion (includes Weat" | Description of scenario set when creating | |
| `dataDate` | `datetime` as `str` | "2024-05-21" | Last date a schedule was uploaded to the project/model | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/813fc92d-bda5-4fd5-ac56-d58a56a01048) |
| `scenarioType` | `str` (enum) | "PARTIAL" or "COMPLETE" | "PARTIAL" indicates that the scenario is tracking to an activity while "COMPLETE" tracks to end of schedule |  |
| `activityId` | `int` | 110868 | ID of activity the scenario is tracking to - will be `null` if `scenarioType` == "COMPLETE" | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/dd2aafa0-ff4b-4cdb-8f0f-8432a0f9919a) |

<hr>
</details>

## GET: Scenario Details
_Retrieve details for a specific scenario on a project_

<details><summary>See More</summary>
<hr>

### Response
An example response from this endpoint is shown below and more detail is provided below regarding the key-value pairs.

```json
{
    "id": 307,
    "modelId": 91,
    "name": "SUBSTANTIAL COMPLETION / TCO",
    "description": "Auto-generated from import, tracking to SUBSTANTIAL COMPLETION / TCO (CMS.1100)",
    "dataDate": "2024-05-02",
    "scenarioType": "PARTIAL",
    "activityId": 120127,
    "plannedPercentComplete": 95.95141700404858,
    "actualPercentComplete": 86.89396709134054,
    "forecastedCompletion": "2024-07-10",
    "scheduledCompletion": "2024-07-02",
    "scheduleCompression": 2.0,
    "scheduleQualityGrade": "B",
    "criticalPathDelay": 228,
    "endDateVariance": 11,
    "futureRecovery": 217,
    "health": 64,
    "schedulePerformanceIndex": 0.8969045257903977,
    "baselineEndDate": "2024-06-21",
    "contractualEndDate": null
}
```

| Variable | Type | Example | Relationship to Frontend | Screenshot |
| --- | --- | --- | --- | :-: |
| `id` | `int` | 307 | Numeric identifier for the scenario | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/76cd251a-950f-4535-9d6c-cef595239a0d) | 
| `modelId` | `int` | 91 | Numeric identifier for a collection of schedules used for an analysis - see [here](https://help.smartpmtech.com/modeling-scenarios) | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/bd9a0a55-ee31-4670-983d-61caca298639) |
| `name` | `str` | "SUBSTANTIAL COMPLETION / TCO" | Name of the scenario - typically based on the selected activity from schedule | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/479779a4-d5aa-41bb-b1a9-b556c54c1e3c) |
| `description` | `str` | "Auto-generated from import, tracking to SUBSTANTIAL COMPLETION / TCO (CMS.1100)" | Description of scenario set when creating | |
| `dataDate` | `datetime` as `str` | "2024-05-02" | Last date a schedule was uploaded to the project/model | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/813fc92d-bda5-4fd5-ac56-d58a56a01048) |
| `scenarioType` | `str` (enum) | "PARTIAL" or "COMPLETE" | "PARTIAL" indicates that the scenario is tracking to an activity while "COMPLETE" tracks to end of schedule |  |
| `activityId` | `int` | 110868 | ID of activity the scenario is tracking to - will be `null` if `scenarioType` == "COMPLETE" | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/dd2aafa0-ff4b-4cdb-8f0f-8432a0f9919a) |
| `plannedPercentComplete` | `float` | 95.95141700404858 | Percentage of the scenario that should be completed | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/2b444337-236e-4606-a852-7472603fbf2d) |
| `actualPercentComplete` | `float` | 86.89396709134054 | Percentage of the scenario that has been completed | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/30679f88-6220-476a-8eb2-bc2e01168f89) |
| `forecastedCompletion` | `datetime` as `str` | "2024-07-10" | SmartPM's predicted scenario completion | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/3fd63f83-acef-4384-a843-04783ac8410c) |
| `scheduledCompletion` | `datetime` as `str` | "2024-07-02" | The end date of the most recent schedule in the primary/default scenario | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/05974958-305e-4d33-b066-1c6c0f9c9f27) |
| `scheduleCompression` | `float` | 2.0 | Effort required on an average day to meet scheduled completion compared to the baseline. `value - 1` provides the compression percentage. | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/93cae9ef-e564-4681-ae8e-9c9d645d6998) |
| `scheduleQualityGrade` | `str` | "B" | Letter grade assigned to the scenario schedule quality | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/95af1166-68b9-405b-a08c-a60c16795f0f) |
| `criticalPathDelay` | `int` | 228 | Number of calendar days of delay due to activities on the critical path | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/360ffe4d-9210-43e5-9325-d4c3f47e73d3) |
| `endDateVariance` | `int` | 11 | Difference between baseline end date and current end date or `criticalPathDelay` minus `futureRecovery` | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/20be2d1a-7aa1-46b3-9cfa-3b8dd7c9ce06) |
| `futureRecovery` | `int` | 217 | Calendar days that have been made up due to schedule changes | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/e7d90832-3b1b-41ca-a7a4-b6a22abd9734) |
| `health` | `int` | 64 | Dynamic, weighted calculation based on SPI, delay, acceleration, compression, quality, etc. | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/c34c70a9-ed51-4165-a06b-1577261c2c86) |
| `schedulePerformanceIndex` | `float` | 0.8969045257903977 | Actual rate of progress achieved to date compared to the plan or `actualPercentComplete` divided by `plannedPercentComplete` | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/ee4208c6-d6bb-4c4b-9d93-36eee6b0f9b4) |
| `baselineEndDate` | `datetime` as `str` | "2024-06-21" | The date of the last activity in the primary scenario of the very first schedule in your project that you are measuring to | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/7dc32b3a-0546-459f-9979-282fd7a7b2fb) |
| `contractualEndDate` | `datetime` as `str` | `null` | The contract end date as entered by the user when creating a scenario | |

<hr>
</details>

## Resources
* [API Documentation](https://developers.smartpmtech.com/#tag/Scenario)
* [SDK Wrapper]()