I have decided to create a pipe to change the "cat" to "Cat" in multilanguage.

I know there are more optimal ways to do it, but it seemed like a good idea to implement a pipe.

```typescript
import { Pipe, PipeTransform } from "@angular/core";

@Pipe({
  name: "countryCap",
})
export class CountryCap implements PipeTransform {
  transform(value: string): string {
    let emoji = "";

    switch (value) {
      case "es":
        emoji = "Es";
        break;

      case "en":
        emoji = "En";
        break;

      case "cat":
        emoji = "Cat";
        break;
    }

    return emoji;
  }
}
```

We import it in the multilanguage component and in app.module.ts