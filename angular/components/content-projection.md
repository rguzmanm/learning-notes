# Content Projection

It is a pattern for **passing template markup from a parent component into** a designated spot using **placeholders**:

- In Angular you use the `<ng-content>` element to mark where content should go.
- It supports **multiple placeholders**. Use the `select` attribute with a selector to determine which projected content goes into each placeholder.
- If you have an `<ng-content/>` without a `select` attribute, **all the remaining content** that didn't match another placeholder will be captured here.
- All `<ng-content>` placeholders support **fallback** content, which is rendered when no matching content was provided.

Example:

1. Parent component

```ts
@Component({
  selector: "custom-card",
  template: "custom-card.html",
})
export class CustomCard {
  /*...*/
}
```

```html
<div>
  <ng-content select="[card-title]"> Default title </ng-content>
  <ng-content select="[card-body]"> Default body </ng-content>

  <ng-content />
</div>
```

2. Using the component

```html
<custom-card>
  <h2 card-title>My Card</h2>

  <p card-boyd>This is the card content</p>

  <button>Learn more</button>
</custom-card>
```
