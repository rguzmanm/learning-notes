https://angular.dev/guide/components/queries

## Note --> Find where to put this in the future

The DOM rendered by a component, corresponding to that component's template, is called that component's **view**.
For example, this component:

```ts
@Component({
  selector: "app-user-card",
  template: `
    <div class="card">
      <h2>{{ username }}</h2>
      @if (isOnline) {
        <span class="badge">Online</span>
      }
    </div>
  `,
})
export class UserCard {
  username = "Ana";
  isOnline = true;
}
```

When it is used in a parent template:

```html
<main>
  <app-user-card />
</main>
```

Angular evaluates the template and injects the live HTML into the browser. That is the component's **view**

```html
<main>
  <!-- Host element -->
  <app-user-card>
    <!-- Everything inside here is the component's VIEW -->
    <div class="card">
      <h2>Ana</h2>
      <span class="badge">Online</span>
    </div>
  </app-user-card>
</main>
```
