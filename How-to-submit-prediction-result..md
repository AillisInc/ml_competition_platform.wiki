## How to submit prediction result.
- To submit prediction result, all the results should be saved as JSON format.
- In each competition type, the JSON schema for submission is defined strictly.

## Example of JSON format

### AUC competition

```json
[
  {
    "item_id": "0001",
    "probability": 0.3235298655783375
  },
  {
    "item_id": "0002",
    "probability": 0.85590449562403781
  },
  {
    "item_id": "0003",
    "probability": 0
  },
  {
    "item_id": "0004",
    "probability": 0.14092035910723721
  },
  {
    "item_id": "0005",
    "probability": 0.9804300644869242
  },
  {
    "item_id": "0006",
    "probability": 0.914899699619688
  },
  {
    "item_id": "0007",
    "probability": 0.864730439996237
  },
  {
    "item_id": "0008",
    "probability": 0.7806685940126118
  },
  {
    "item_id": "0009",
    "probability": 0.5728933039984874
  },
  {
    "item_id": "0010",
    "probability": 0.5408474294869257
  }
]

```

### mAP competition

```json
[
  {
    "image_file_name": "0001.jpg",
    "annotations": [
      {
        "class": "dog",
        "conf": 0.7,
        "xmin": 105,
        "ymin": 105,
        "xmax": 205,
        "ymax": 205
      },
      {
        "class": "dog",
        "conf": 0.6,
        "xmin": 125,
        "ymin": 125,
        "xmax": 225,
        "ymax": 225
      }
    ]
  },
  {
    "image_file_name": "0002.jpg",
    "annotations": [
      {
        "class": "cat",
        "conf": 0.8,
        "xmin": 102,
        "ymin": 102,
        "xmax": 202,
        "ymax": 202
      },
      {
        "class": "flower",
        "conf": 0.78,
        "xmin": 124,
        "ymin": 124,
        "xmax": 224,
        "ymax": 224
      }
    ]
  }
]
```

## JSON Schema Definition
JSON Schema for each metrics is defined at the following code.
- [AUC](https://github.com/AillisInc/ml_competition_platform/blob/3c83dc8122c204cf1b5fbc4b03f7592242bfd55a/app/services/auc_service.rb#L26-L40)
- [mAP](https://github.com/AillisInc/ml_competition_platform/blob/3c83dc8122c204cf1b5fbc4b03f7592242bfd55a/app/services/map_service.rb#L63-L102)

## Steps to submit prediction result.



