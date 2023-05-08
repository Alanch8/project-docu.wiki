To install ngx-lottie, run the following command:

```bash
npm i lottie-web ngx-lottie
```

First, import the LottieModule into the AppModule:

```typescript
import { NgModule } from '@angular/core';
import { LottieModule } from 'ngx-lottie';
import player from 'lottie-web';

// Note we need a separate function as it's required
// by the AOT compiler.
export function playerFactory() {
  return player;
}

@NgModule({
  imports: [LottieModule.forRoot({ player: playerFactory })],
})
export class AppModule {}
```

errorview.component.ts

```typescript
import { Component } from "@angular/core";
import { AnimationOptions } from "ngx-lottie";

@Component({
  templateUrl: "./errorview.component.html",
})
export class ErrorviewComponent {
  options: AnimationOptions = {
    path: "/assets/animations/errorView.json",
  };

  styles: Partial<CSSStyleDeclaration> = {
    maxWidth: "300px",
    margin: "0 auto",
    position: "abosolute",
    top: "50%",
    left: "50%",
    transform: "translate(-50%, -50%)",
    zIndex: "1",
  };
}
```

errorview.component.html

```html
<a routerLink="/home">
  <ng-lottie containerClass="error-view" [options]="options">
    [styles]="styles"
  </ng-lottie>
</a>
```

