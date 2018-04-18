## d3Timeline

`d3Timeline` is a `timeline` implementation of `d3.js` which helps us to watch all the events during a period. 

## Feature

- `zoom`
- `pan`
- `symbol`
- `tooltip`
- `label`
- `class`

## Data

In general, `d3Timeline` supports two types of data, they are `Point` and `Interval`, the difference is that if it's a period or not.


`data example of Point`
```javascript
[{
  group: 'Name', 
  at: new Date().valueOf(),
  title: "I'am a point which use symbol diamond and the class primary, this will be shown in tooltip",
  symbol: 'symbolDiamond',
  className: 'primary'
  // you need to define a class whose name is primary
}]
```

`data example of Interval`
```javascript
[{
  group: 'Name', 
  from: new Date().valueOf() - 1000 * 60 * 60,
  to: new Date().valueOf(),
  title: "I'am a interval which has a label and a tooltip, this will be shown in tooltip",
  label: "this is my label content",
  className: 'primary'
  // you need to define a class whose name is primary
}]
```


## Options
```
    // interval config
    intervalCornerRadius : 4,

    // circle config
    circleRadius : 8,

    // group config
    groupLabelFontSize : 14,
    groupLabelFontWeight : 400,

    // group label config
    groupLaneWidth : 80,

    // axisX config
    axisXHeight : 30,
    axisXFontSize : 12,
    axisXFontWeight : 400,

    // axisX Label config
    axisXLabel : 'Key',
    axisXLabelHeight : 30,
    axisXLabelFontSize : 14,
    axisXLabelFontWeight : 600,

    // background config
    backgroundColor : 'rgba(192, 192, 192, 0.125)',
    borderRadius : 10,
    borderWidth : 2,
    borderColor : '#ccc',

    // lines config
    boundingLineWidth : 2,
    boundingLineColor : '#ccc',

    // current time line reference
    currentTimeLineWidth : 2,
    currentTimeLineColor : 'red'
```






