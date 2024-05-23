This page details the data pulled from the `schedule-quality` endpoint and relates it to the frontend.

## GET: Schedule Quality
_Retrieve the schedule quality for a particular scenario_

<details><summary>See More</summary>
<hr>

### Response
An example response from this endpoint is shown below and more detail is provided below regarding the outer keys: `metrics`, `grade`, and `qualityProfileId`.

```json
{
  "metrics": [
    {
      "name": "ACTIVITIES_TOTAL",
      "message": "string",
      "value": 0,
      "normalizedValue": 0,
      "indicator": "GOOD"
    }
  ],
  "grade": {
      "mark": "C",
      "indicator": "FINE",
      "score": 73.5068493150685
    },
  "qualityProfileId": 446
}
```

#### `metrics`
The `metrics` key contains a list of schedule quality metrics which are described in some detail in the API Documentation [here](https://developers.smartpmtech.com/#operation/get-schedule-quality). Below are tables for each of the `.json` structures within the list of `metrics`. These metrics are also displayed on the schedule quality page in tiles (see example below):

![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/3fa943c5-5484-41ee-ba6c-769adcd8c610)

##### BACKDATED ACTIVITIES
| Variable | Type | Example | Relationship to Frontend | Screenshot |
| --- | --- | --- | --- | :-: |
| `name` | `str` | "BACKDATED_ACTIVITIES" | Information regarding back-dated activities | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/b53f2d47-5f64-4416-b6a0-8b692421a20f) | 
| `message` | `str` | "Activities that are backdated are those activities where the initial start date falls before the previous schedules data date." | Tooltip message | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/0eb93627-b2e7-4373-97d9-7bdc7a788a17) |
| `value` | `int` | 0 | _Number_ of backdated activities | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/4e090f06-555c-4868-b463-68ea13f1be68) |
| `normalizedValue` | `float` | 0.0392156862745098 | _Percent_ of activities that are backdated | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/6f0422a8-9b9f-4879-94ca-b00c18645048) |
| `impact` | `float` | null | Numerical impact on the schedule quality score | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/0eff712f-5625-431e-a9a3-98158fbd8ed1) |
| `indicator` | `str` | null | Color and direction (add or subtract) of the value | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/0eff712f-5625-431e-a9a3-98158fbd8ed1) |

##### CRITICAL_PATH_PERCENT
| Variable | Type | Example | Relationship to Frontend | Screenshot |
| --- | --- | --- | --- | :-: |
| `name` | `str` | "CRITICAL_PATH_PERCENT" | Metrics related to the activities on the critical path | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/97a99da2-2d75-4868-82bb-a257fb86bae9) | 
| `message` | `str` | "A schedule with too few activities on the critical path is a sign that the schedule does not contain enough detail and/or accurately reflect the true critical path of the job. Similarly, a schedule with a high percentage of activities on the critical path indicates either too little detail or a higher likelihood of the project being in a compressed state." | Tooltip message | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/0eb93627-b2e7-4373-97d9-7bdc7a788a17) |
| `value` | `int` | 6 | _Number_ of activities on the critical path | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/d8bbb3b5-9b77-419b-97a9-647e85da1e5f) |
| `normalizedValue` | `float` | 0.0392156862745098 | Percent of activities on the critical path | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/eb9ce79e-8e0a-4b8a-ad51-6b9e35e0460b) |
| `impact` | `float` | 5.0 | Numerical impact on the schedule quality score | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/acfd70ce-cf64-48d7-a5f6-699bfa874758) |
| `indicator` | `str` | "GOOD" | Color and direction (add or subtract) of the value | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/acfd70ce-cf64-48d7-a5f6-699bfa874758) |


#### `grade`

| Variable | Type | Example | Relationship to Frontend | Screenshot |
| --- | --- | --- | --- | :-: |
| `mark` | `str` | "C" | The letter grade assigned to the schedule | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/ca288c3f-f2da-4835-8e07-035e8cce27f6) | 
| `indicator` | `str` | "FINE" | Qualifier assigned to the schedule - likely used to assign a color | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/ac99137d-1768-432a-a7ff-e37e29e0023e) |
| `score` | `float` | 73.5068 | The health indicator value | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/809aee28-e825-424d-9548-355f5acbff6c) |

<hr>
</details>

## GET: Schedule Compression
_Retrieve the schedule compression for a particular schedule_

<details><summary>See More</summary>
<hr>

### Response
An example response from this endpoint is shown below and more detail is provided below regarding each key-value pair.

```json
{
    "dataDate": "2024-05-02T00:00:00Z",
    "scheduleCompression": 1.9558823529411764,
    "scheduleCompressionIndex": 96,
    "indicator": "BAD"
}
```

| Variable | Type | Example | Relationship to Frontend | Screenshot |
| --- | --- | --- | --- | :-: |
| `dataDate` | `datetime` as `str` | "2024-05-02T00:00:00Z" | Date the schedule was updated | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/8f66f849-ebc7-4bfe-9452-1137c0101e5b) |
| `scheduleCompression` | `float` | 1.9558823529411764 | Compression value - decimal point used as index if value between 1 and 2 | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/eeb2e853-a0e3-4994-826d-9dc5d82173cb) |
| `scheduleCompressionIndex` | `int` | 96 | Decimal point as percent from `scheduleCompression` value up to 100% (if compression is 2) | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/8f66f849-ebc7-4bfe-9452-1137c0101e5b) |
| `indicator` | `str` | "BAD" | Quality indicator - likely used for color on frontend | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/47629e33-ce97-4b9f-8a0f-a786d2216e54) |

<hr>
</details>

## Resources
* [API Documentation](https://developers.smartpmtech.com/#operation/get-schedule-quality)
* [SDK Wrapper]()