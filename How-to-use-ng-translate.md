```html
<select class="form-control" #selectedLang (change)="switchLanguage(selectedLang.value)">
    <option *ngFor="let language of translate.getLangs()" [value]="language"
        [selected]="language === translate.currentLang">
        {{ language }}
    </option>
</select>
```
```typescript
import { TranslateService } from "@ngx-translate/core";

constructor(public translate: TranslateService) {
    translate.addLangs(["en", "es"]);

    if(localStorage.getItem("locale")) {
      translate.setDefaultLang(localStorage.getItem("locale") || "[]");
      translate.use(localStorage.getItem("locale") || "[]");
    } else {
      const browserLang = translate.getBrowserLang();
      translate.setDefaultLang(browserLang || "[]");
      translate.use(browserLang?.match(/en|es/) ? browserLang : "en");
      localStorage.setItem("locale", browserLang || "[]");
    }
  }

  switchLanguage(lang: string) {
    this.translate.use(lang);
    this.translate.setDefaultLang(lang);
    localStorage.setItem("locale", lang);
  }
```