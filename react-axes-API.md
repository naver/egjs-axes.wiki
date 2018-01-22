
## API
### props
|name|type|description|
|---|---------------|---|
|axis|Object(string, [AxisOption](AxisOptionObject))|The key of the axis specifies the name to use as the logical virtual coordinate system.|
|inputs|Array(InputType), InputType| The inputType instance to associate with the axis of eg.Axes|
|other props||[AxesOption](https://naver.github.io/egjs-axes/release/latest/doc/global.html#AxesOption)|

### inputs
* [MoveKeyInput](https://naver.github.io/egjs-axes/release/latest/doc/global.html#MoveKeyInputOption)
* [PanInput](https://naver.github.io/egjs-axes/release/latest/doc/global.html#PanInputOption)
* [PinchInput](https://naver.github.io/egjs-axes/release/latest/doc/global.html#PinchInputOption)
* [WheelInput](https://naver.github.io/egjs-axes/release/latest/doc/global.html#WheelInputOption)

### axis format
#### simple format(only range)
```jsx
<Axes axis={{x: [0, 100], y: [0, 100], z: [0, 50]}}>
...
</Axes>
```
#### complex format(with bounce)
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

### inputs format
#### single format
```jsx
<Axes inputs={new MoveKeyInput({axis: "x y", scale: [1, -1]})}>
...
</Axes>
```
#### multiple format
```jsx
<Axes inputs={[
    new MoveKeyInput({axis: "x y", scale: [10, -10]}),
    new PanInput({axis: "x y"})
]}>
...
</Axes>
```
