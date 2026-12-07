# Input Transforms

You can change the value of an input when it's set by specifying a `transform` function in the options object.

```ts
@Component({
  selector: 'custom-slider',
})
export class CustomSlider {
  label = input('', { transform: trimString });
}

function trimString(value: string | undefined) {
  return value?.trim() ?? '';
}
```

Input transform functions must be _pure functions_.

The parameter of the input transform function determines the types of values that can be set to that input in the template.

```ts
@Component({
  selector: 'custom-slider',
})
export class CustomSlider {
  widthPx = input('', { transform: appendPx });
}

function appendPx(value: number) {
  return `${value}px`;
}
```

In this example, `widthPx` only accepts a `number` in the template, but it returns a `string`.
