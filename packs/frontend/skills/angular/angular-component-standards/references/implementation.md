# Angular component standards: examples

## Folder layout
```text
src/app/features/orders/
  data-access/order.service.ts          # service: no component folder
  domain/order.ts                       # model/type
  guards/order-exists.guard.ts
  wire/order.dto.ts
  styles/order-controls.scss            # shared by several components
  order-list/
    order-list.component.ts
    order-list.component.html
    order-list.component.scss
    order-list.component.spec.ts        # only when tests exist
  order-detail-page/
    order-detail-page.component.ts
    order-detail-page.component.html
    order-detail-page.component.scss
```

## Component file
```ts
import { Component, computed, inject, input, output } from '@angular/core';
import { OrderService } from '../data-access/order.service';

@Component({
  selector: 'app-order-list',
  templateUrl: './order-list.component.html',
  styleUrls: ['./order-list.component.scss', '../styles/order-controls.scss'],
  host: { class: 'order-list' },
})
export class OrderListComponent {
  private readonly orders = inject(OrderService);
  readonly status = input.required<string>();
  readonly selected = output<string>();
  readonly visible = computed(() => this.orders.all().filter((o) => o.status === this.status()));
}
```
No `standalone: true`, no `CommonModule`, no inline `template`/`styles`.

## Template
```html
@for (order of visible(); track order.id) {
  <button type="button" class="order-list__item" (click)="selected.emit(order.id)">{{ order.title }}</button>
} @empty {
  <p>No orders.</p>
}
```

## Local calendar date
```ts
const d = new Date();
const local = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
```

## Verify after structural changes
```powershell
npx ng build --configuration development --output-path $env:TEMP/ng-check
```
