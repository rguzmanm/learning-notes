# Directives

Directives are classes that **add behavior to elements in the HTML template**. They allow you to modify how an element behaves, how it looks, or even whether it exists in the DOM.

Use directives to **encapsulate reusable behavior** that you need to apply to an existing element. For example to:

- Automatically focus an input
- Open or close a native HTML dialog
- Change an element's appearance based on some condition

Use the `@Directive()` decorator to tell Angular a class is a directive, and `selector` property in to tell Angular where to apply the directive.
Angular has three types of directives:

## Attribute Directives

They change the **appearance or behavior** of an existing DOM element. They do **NOT** add or remove elements from the DOM.
The following example changes the background color of an element on hover.

```ts
@Directive({
  selector: "[appHighlight]",
  standalone: true,
  host: {
    "(mouseenter)": "isHighlighted = true",
    "(mouseleave)": "isHighlighted = false",
    "[style.background-color]": 'isHighlighted ? "yellow" : null',
  },
})
export class HighlightDirective {
  isHighlighted = false;
}
```

It then can be used like this:

```html
<button appHighlight>Hover over me</button>
```

The selector matches an element containing an attribute named `appHighlight`
In this case, the button is the directive's host element

## Structural Directives

Structural directives alter the layout of the DOM. That means they can **add, remove, or replace elements**. They are prefixed with `*`, which acts as a syntactic sugar that wraps the element inside an `<ng-template>` tag. In that way, Angular can control when and how the element is rendered.

You can apply only one structural directive to an element, whereas you can stack multiple attribute directives on the same element.

The `*ngIf` syntax is an example of a structural directive.

```html
<div *ngIf="isLoggedIn">Welcome back!</div>
```

This is internally transformed to:

```html
<ng-template [ngIf]="isLoggedIn">
  <div>Welcome back!</div>
</ng-template>
```

However, in modern Angular, prefer `@if` and `@for` for ordinary conditional and list rendering.

Custom structural directives are a good fit when you need to **encapsulate rendering rules to avoid repetition.**

For example, this permission check can be encapsulated if it is repeated throughout the application:

```html
@if (authService.hasPermission('admin')) {
<button (click)="deleteUser()">Delete user</button>
}
```

Into this custom structural directive

```ts
@Directive({
  selector: "[hasPermission]",
})
export class HasPermissionDirective {
  private readonly templateRef = inject(TemplateRef);
  private readonly viewContainer = inject(ViewContainerRef);
  private readonly authService = inject(AuthService);

  // Must match the selector so that *hasPermission="..." binds to it
  readonly hasPermission = input.required<string>();

  private readonly isAllowed = computed(() =>
    this.authService.hasPermission(this.hasPermission()),
  );

  constructor() {
    effect(() => {
      if (this.isAllowed()) {
        this.viewContainer.createEmbeddedView(this.templateRef);
      } else {
        this.viewContainer.clear();
      }
    });
  }
}
```

- `TemplateRef` is the content of the `<ng-template>` created by the `*` syntax. It describes **what** to render.
- `ViewContainerRef` is the place in the DOM **where** that template is rendered. `createEmbeddedView()` adds the content and `clear()` removes it.
- `effect()` runs again when `isAllowed` changes. Since `computed()` only notifies when its result changes, the view is not created twice.
- The UI only updates after a permission change if `authService.hasPermission()` reads from a signal.

Usage example (add `HasPermissionDirective` to the `imports` of the component that uses it):

```html
<button *hasPermission="'admin'" (click)="deleteUser()">Delete user</button>
```

Hiding an element is **not** a security measure. The backend must also check the permission.

## Components

A component is technically a special kind of directive that has its own template. The main distinction is that **components define a piece of UI**, while **attribute directives enhance existing UI** and **structural directives manipulate the DOM**

# Directive Composition

https://angular.dev/guide/directives/directive-composition-api
