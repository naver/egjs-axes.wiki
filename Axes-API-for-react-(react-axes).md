
## API
### props
|name|type|description|
|---|---------------|---|
|axis|Map(key: string, value: [AxisOption](https://naver.github.io/egjs-axes/release/latest/doc/global.html#AxisOption))|The key of the axis specifies the name to use as the logical virtual coordinate system.|
|inputs|InputType[] or InputType| The inputType instance to associate with the axis of eg.Axes|
|other props||[AxesOption](https://naver.github.io/egjs-axes/release/latest/doc/global.html#AxesOptionObject)|

> #### InputTypes
> All inputTypes provide an `axis` property that represents the axis.
>
> * MoveKeyInput(options: [MoveKeyInputOption](https://naver.github.io/egjs-axes/release/latest/doc/global.html#MoveKeyInputOption))
> * PanInput(options: [PanInputOption](https://naver.github.io/egjs-axes/release/latest/doc/global.html#PanInputOption))
> * PinchInput(options: [PinchInput](https://naver.github.io/egjs-axes/release/latest/doc/global.html#PinchInputOption))
> * WheelInput(options: [WheelInputOption](https://naver.github.io/egjs-axes/release/latest/doc/global.html#WheelInputOption))


### `axis` examples
#### When using the range property
```jsx
<Axes axis={
  {
    x: [0, 100], 
    y: [0, 100], 
    z: [0, 50]
  }
}>
...
</Axes>
```
#### When using the range and bounce properties
```jsx
<Axes axis={{
    x: {
        range: [0, 100],
        bounce: [20, 50],
    },
    y: {
        range: [0, 100],
        bounce: [20, 50],
    },
    z: {
        range: [0, 50],
        bounce: [20, 50],
    },
}}>
...
</Axes>
```

### `inputs` examples
#### Using one inputType
```jsx
<Axes inputs={
   new MoveKeyInput({
      axis: "x y",
      scale: [1, -1]
   })
}>
...
</Axes>
```
#### When using multiple inputTypes
```jsx
<Axes inputs={[
    new MoveKeyInput({axis: "x y", scale: [10, -10]}),
    new PanInput({axis: "x y"})
]}>
...
</Axes>
```
