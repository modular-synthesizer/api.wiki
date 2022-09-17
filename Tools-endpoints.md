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
      "generator": "Gainnode",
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