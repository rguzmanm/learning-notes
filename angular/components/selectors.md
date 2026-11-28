# Selectors

Every component defines a CSS Selector that determines how the component is used. Angular supports a subset of basic CSS selector types in component selectors:

## Type Selector

Matches elements based on their _HTML tag name_, or node name.

```ts
@Component({
  selector: "profile-photo",
})
export class ProfilePhoto {}
```

The vast majority of components use this selector type.

## Attribute Selector

Matches elements based on the presence of an _HTML attribute_, and optionally an exact value.

```ts
@Component({
    selector: 'button[app-favorite-btn]'
    template: `
    <span class="icon" aria-hidden="true">★</span>
    <ng-content />
  `,
})
export class FavoriteButton {
    itemName = input.required<string>();
}
```

When a consumer uses this component in a template, they can pass standard native atributes like `aria-label`, `disabled`, etc., directly onto the element.

```html
<button
  type="button"
  app-favorite-btn
  [itemName]="Manchester Derbi"
  [attr.aria-label]="'Add the Manchester Derbi to favorites'"
  [disabled]="isSaving()"
>
  Save
</button>
```

If `FavoriteButton` used `selector: 'app-favorite-btn'`, `<app-favorite-btn>` would not natively be a button in the DOM, meaning you'd loose native button behavior and wouldn't be able to pass the standard native attributes, unless you explicitly wired them yourself.

Although this may seem exactly what a _directive_ does (attaching behavior to an existing DOM element), the key difference is that the **attribute selector** brings its own template, while the **directive** doesn't.

## Class Selector

Matches element based on the presence of a _CSS class_.
Rarely used, still exist when dealing with legacy or third-party HTML you can't edit, or to incrementally migrate older templates.
