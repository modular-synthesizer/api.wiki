# Tools

Tools are templates used to describe the structure of a type of modules. They describe the ports and parameters the module should have when created, as well as its internal structure consisting of Web Audio Api nodes and the links between these nodes.

## Tools Creation

__verb :__ `POST`  
__URL :__ `/tools`  
__body example :__

```json
{
  "name": "VCA",
  "slots": 3,
  "innerNodes": [
    {
      "name": "gain",
      "generator": "GainNode",
    },
    {
      "name": "voltage_control",
      "generator": "GainNode"
    }
  ],
  "innerLinks": [
    {
      "from": {
        "endpoint": "voltage_control",
        "index": "0"
      },
      "to": {
        "endpoint": "gain.gain",
        "index": 0
      }
    }
  ],
  "inputs": [
    {
      "name": "input"
      "targets": ["gain"]
      "index": 0
    }
  ],
  "outputs": [
    {
      "name": "output"
      "targets": ["gain"]
      "index": 0
    }
  ]
}
```

This example will create a typical VCA (voltage-controlled amplifier) with an input and an output on a gain node. Another gain node is added as voltage control to show how connections can be made internally between Web Audio API nodes.

### Constraints

* Indexes __MUST__ be comprised between 0 (included) and the number of the inputs or outputs of the concerned node (excluded as lists start at 0).
* Targets __SHOULD__ reference nodes in the `innerNodes` list by their names, as if the targets does not exist the corresponding element is rendered useless.
* generators __SHOULD__ already be existing frontend-side for the moment. This is planned to be evolving and stored server-side in the future. If the generator does not exist, the node won't be created and anything targetting him won't be rendered.