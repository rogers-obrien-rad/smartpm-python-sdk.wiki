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
The `metrics` key contains a list of schedule quality metrics which are described in some detail in the API Documentation [here](https://developers.smartpmtech.com/#operation/get-schedule-quality). 

#### `grade`

| Variable | Type | Example | Relationship to Frontend | Screenshot |
| --- | --- | --- | --- | :-: |
| `mark` | `str` | "C" | The letter grade assigned to the schedule | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/ca288c3f-f2da-4835-8e07-035e8cce27f6) | 
| `indicator` | `str` | "FINE" | Qualifier assigned to the schedule - likely used to assign a color | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/ac99137d-1768-432a-a7ff-e37e29e0023e) |
| `score` | `float` | 73.5068 | The health indicator value | ![image](https://github.com/rogers-obrien-rad/smartpm-python-sdk/assets/33231914/809aee28-e825-424d-9548-355f5acbff6c) |

<hr>
</details>



## Resources
* [API Documentation](https://developers.smartpmtech.com/#operation/get-schedule-quality)
* [SDK Wrapper]()