**This document is still WIP**

## Class diagram
Class diagram related to the definition of competition metrics is as follows.

![image](https://camo.githubusercontent.com/3cefba890e74041f3b3908be67ab56d85c795281/68747470733a2f2f696d672e6573612e696f2f75706c6f6164732f70726f64756374696f6e2f6174746163686d656e74732f393736362f323032302f30332f31352f34303837382f63653136663937392d323062652d343661612d393331362d6432383337636236383963302e6a7067)


## How to add original metrics


### Define service class
In order to add original competition metrics, developer should define service class called by [MetricServiceFactoryClass](https://github.com/AillisInc/ml_competition_platform/blob/master/app/services/metric_service_factory.rb)

### Naming rule of service class
The name of service class should be `<metric_type_name> + Service`.

For example, in case metric type is `auc`, Service class name become `AucService`.
In case of `mAP`, Service class name become `MapService`.


### Interface of service class
Each service class should own common interface methods because it is called from various controllers or models via `MetricServiceFactoryClass`

To implement the actual content of these interface, it is recommended for developer to create original service class by copying he default service class (such as [AUC](https://github.com/AillisInc/ml_competition_platform/blob/master/app/services/auc_service.rb) or [mAP](https://github.com/AillisInc/ml_competition_platform/blob/master/app/services/map_service.rb)).


### Interface definition
Common methods which should be defined at each service class is as follows

- `request_data(answer_json, prediction_json)`
	- method to create the request data sent to API server for metrics calculation.
	- This method is called at [here](https://github.com/AillisInc/ml_competition_platform/blob/11c2be70ef39083c27244b20b23585110064a1fd/app/services/metrics_service.rb#L28)
- `metric_keys()`
	- WIP
- `metric_for_sota()`
	- WIP
- `unique_key`
	- WIP
- `prediction_json_schema`
	- WIP
- `answer_json_schema`
	- WIP

### API Endpoint definition
- Endpoint(URI) to calculate  in API Server should be defined at Flask API Server
- The endpoint of default metrics is defined at [here](https://github.com/AillisInc/ml_competition_api_server/blob/master/main.py#L21-L41)