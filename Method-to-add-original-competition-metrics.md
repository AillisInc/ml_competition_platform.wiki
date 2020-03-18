# Method to add original competition metrics 

**Still WIP**

## Class diagram
Class diagram related to the definition of competition metrics is as follows.

![image](https://camo.githubusercontent.com/3cefba890e74041f3b3908be67ab56d85c795281/68747470733a2f2f696d672e6573612e696f2f75706c6f6164732f70726f64756374696f6e2f6174746163686d656e74732f393736362f323032302f30332f31352f34303837382f63653136663937392d323062652d343661612d393331362d6432383337636236383963302e6a7067)


## How to add original metrics

### Define `metrics_type` at Competition model
Define the value of original metrics_type at [Competition model](https://github.com/AillisInc/ml_competition_platform/blob/2975a382f55e49929a8be90aa6f6ad552baa01a4/app/models/competition.rb#L24)
You can define arbitrary name which exhibits the meaning of your metrics.

### Define service class
In order to add original competition metrics, developer should define service class called by [MetricServiceFactoryClass](https://github.com/AillisInc/ml_competition_platform/blob/master/app/services/metric_service_factory.rb)

#### Naming rule of service class
The name of service class should be `<metrics_type> + Service`.  
First Character of `<metrics_type>` should be uppercase and the second and subsequent characters should be lowercase.

For example, in case metric type is `auc`, Service class name become `AucService`.  
In case of `mAP`, Service class name become `MapService`.


### Implement interface of service class
Each service class should own common interface methods because it is called from various controllers or models via `MetricServiceFactoryClass`

To implement the actual content of these interface, it is recommended for developer to create original service class by copying he default service class (such as [AUC](https://github.com/AillisInc/ml_competition_platform/blob/master/app/services/auc_service.rb) or [mAP](https://github.com/AillisInc/ml_competition_platform/blob/master/app/services/map_service.rb)).

#### Interface definition of service class
Common methods which should be defined at each service class is as follows

- `request_data(answer_json, prediction_json)`
	- method to create the request data sent to API server for metrics calculation.
	- This method is called at [here](https://github.com/AillisInc/ml_competition_platform/blob/11c2be70ef39083c27244b20b23585110064a1fd/app/services/metrics_service.rb#L28)
- `metric_keys()`
	- Method to define keys to retrieve metric values from returned JSON from Flask API server.
	- The keys defined at this method should be also defined at JSON data returned from API server.
	- For example, in case of mAP metrics type, `metric_keys()`returns `%w[mAP allAP allAR]`([code](https://github.com/AillisInc/ml_competition_platform/blob/510e41a32be4d529efdb64adb6e5c27b63916c57/app/services/map_service.rb#L8)). And the corresponding JSON values at Flask API is defined like [this](https://github.com/AillisInc/ml_competition_api_server/blob/14714b8a0dba4dbe5c04a63628d438d39a7dda92/metrics_util.py#L17-L21). There are the same keys as `metric_keys()` in return value dictionary.
- `metric_for_sota()`
	- Method to define a key of metrics to determine ranking of prediction result.
	- This method is called at [here](https://github.com/AillisInc/ml_competition_platform/blob/510e41a32be4d529efdb64adb6e5c27b63916c57/app/models/predict_log.rb#L71).
	- If a new record can achieve highest score according to metrics defined by this key, slack notification is sent to the arbitrary channel specified at `SLACK_WEBHOOK_URL` environment variable.
- `unique_key`
	- Define the unique key to judge whether the records between submitted predictions and answer data are matched.
	- This method is called at [here](https://github.com/AillisInc/ml_competition_platform/blob/510e41a32be4d529efdb64adb6e5c27b63916c57/app/models/predict_log.rb#L120)
- `prediction_json_schema`
	- Define the JSON shema of prediction result submitted by user.
	- According to this definition, JSON format of submitted result is validated.
- `answer_json_schema`
	- Define the JSON schema of answer data of each competition.
	- According to this definition, JSON format of answer data is validated.

### API endpoint definition
- Endpoint(URI) to calculate  in API Server should be defined at Flask API Server
- The endpoint of default metrics is defined at [here](https://github.com/AillisInc/ml_competition_api_server/blob/master/main.py#L21-L41)

#### Naming rule of API endpoint
- Name of API endpoint should be `/metrics/<metrics_type>`
- For example, in case `metrics_type` is [`mAP`](https://github.com/AillisInc/ml_competition_platform/blob/1ef538f3985c9e3124bda7812e7b759425cacfc0/app/models/competition.rb#L24), the name of API endpoint become [`/metrics/mAP`](https://github.com/AillisInc/ml_competition_api_server/blob/32a367bc72b3f6f63253c4b80a3bb1eca9ac47d4/main.py#L34)