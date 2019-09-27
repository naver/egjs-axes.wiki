**RotatePanInput** is a circular version of PanInput, an Axes input type that returns the angle moved by a touch.

> For reference, Input Type is Axes Plugin. It delivers the change value according to user input to Axes. Axes accumulates the change and gets the final coordinate value. Axes sends an event to the user of the change.
>
> ![](https://user-images.githubusercontent.com/1383952/29151855-e0f4b216-7dbe-11e7-918d-35298eb577aa.png)
>
> See the documentation below for more details.
>
> - [How to create an ui that responds to user actions using eg.axes](https://medium.com/@sculove/how-to-create-a-ui-that-responds-to-user-actions-using-eg-axes-5037d180d5ab)
> - [How to create a custom InputType](https://github.com/naver/egjs-axes/wiki/How-to-create-a-custom-InputType) ([Korean](https://github.com/naver/egjs-axes/wiki/%EC%9E%90%EC%8B%A0%EB%A7%8C%EC%9D%98-eg.Axes-InputType%EC%9D%80-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%A7%8C%EB%93%9C%EB%8A%94%EA%B0%80%3F))

PanInput can tell you how much the x and y coordinates have moved. But if you want to know how many degrees are rotated around a specific axis, you can use **RotatePanInput**.

A representative example is the home screen of the NAVER Green Dot Project.
> https://m.naver.com/
>
> You can see the UI on mobile phone.

![](https://user-images.githubusercontent.com/3255471/65751514-c247f700-e145-11e9-836c-8fa670dedf7c.gif)

## How to use


HTML

```html
<div id="area" class="axes-target"></div>
```



JS

```js
var input = new eg.Axes.RotatePanInput("#area");

// create eg.Axes with option
var axes = new eg.Axes({
  // property name('angle') could be anything you want (eg. x, y, z...)
  angle: {
    range: [-720, 720] /* from 720 deg to 720 deg */
  }
}).on("change", function(e) {
  console.log("Current angle is", e.pos.angle + "deg";)
});

// Important thing: you need to connect axes with input.
axes.connect("angle", input);
```

## example

  - [Codepen - RotatePanInput Basic](https://codepen.io/egjs/pen/aboMNmw)

## Precautions

  - The center of the target element is the axis of rotation. Therefore, semicircle shapes, such as green dot projects, need to be positioned so that the element's position is not visible.