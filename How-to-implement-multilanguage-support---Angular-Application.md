I have decided to create this Gist to explain how I have done the installation and configuration of the translation module. I do it as an update of the original post since I have found errors due to the fact that it is from 2020. To do so, I will simply describe how I have done it from the previous tutorial.

Original post from 2020: https://www.alphabold.com/how-to-implement-multilanguage-support-in-an-angular-application/

1. CREATE AN ANGULAR APPLICATION Let us create an angular application for this implementation. Make sure you have npm install in the project directory, if not run ‘npm install’ in the project directory. After you have installed npm, let’s create a new angular application using ‘ng new . Once created cd

2. INSTALLING NGX-TRANSLATE PACKAGE Now we will install the ngx-translate/core package in our Angular application. The ngx-translate library helps us in achieving internationalization/multilingual support for our application.

We will also install ngx-translate/http-loader service for fetching translations from a file or a server.

3. CREATING TRANSLATION FILES Now we will create required translation files. For this blog, we are only going to provide support for English & Spanish language. For this purpose, create the i18n folder in the assets folder and create two language files, 1 for English and 1 for Spanish files.

```json
{
    "title":"FC Barcelona - First Team",
    "subtitle":"FC Barcelona First Team",
    "goalkeepers":"Goalkeepers",
    "defenders":"Defenders",
    "midfielders":"Midfielders",
    "forwards":"Forwards",
    "coaching":"Coaching Staff",
    "appearance":"Barça Appearance",
    "clean":"Barça Clean Sheets",
    "saves":"Barça Saves",
    "season":"2022/2023 Season",
    "goals":"Barça Goals",
    "assists":"Barça Assists"
}
```

```json
{
    "title":"FC Barcelona - Primer Equipo",
    "subtitle":"FC Barcelona Primer Equipo",
    "goalkeepers":"Porteros",
    "defenders":"Defensas",
    "midfielders":"Centrocampistas",
    "forwards":"Delanteros",
    "coaching":"Cuerpo técnico",
    "appearance":"Partidos",
    "clean":"Portería a cero",
    "saves":"Paradas",
    "season":"Temporada 2022/2023",
    "goals":"Goles",
    "assists":"Asistencias"
}
```

We can add all the keywords which we want to translate in our application. We will add the same keywords in the en.json file.

4. MAKING REQUIRED CHANGES IN OTHER FILES Now we will go and make the required changes in the following files.
i) app.module.ts

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppRoutingModule } from './app-routing.module';
import { NgbModule } from '@ng-bootstrap/ng-bootstrap';

import { TranslateLoader, TranslateModule } from "@ngx-translate/core";
import { TranslateHttpLoader } from "@ngx-translate/http-loader";
import { HttpClient, HttpClientModule } from "@angular/common/http";

import { AppComponent } from './app.component';
import { PlayersContainerComponent } from './players-container/players-container.component';
import { CardPlayerComponent } from './card-player/card-player.component';
import { CardOthersComponent } from './card-others/card-others.component';
import { CardCoachComponent } from './card-coach/card-coach.component';

@NgModule({
  declarations: [
    AppComponent,
    PlayersContainerComponent,
    CardPlayerComponent,
    CardOthersComponent,
    CardCoachComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    NgbModule,

    HttpClientModule,
    TranslateModule.forRoot({
      loader: {
        provide: TranslateLoader,
        useFactory: httpTranslateLoader,
        deps: [HttpClient]
      }
    })
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

export function httpTranslateLoader(http: HttpClient) {
  return new TranslateHttpLoader(http, './assets/i18n/', '.json');
}
```

ii) app.component.ts

We will inject the TranslateService in the constructor. We are also stating the languages we want to use in our application and setting default application language. We will also use this service

```typescript
import { TranslateService } from "@ngx-translate/core";
```
```typescript	
export class PlayersContainerComponent {

  goalkeepers = players.slice(0,2);
  defenders = players.slice(2,8);
  midfielders = players.slice(8,14);
  forwards = players.slice(14,19);
  coach = players.slice(19,21);

  constructor(
    public translate: TranslateService
  ){
    translate.addLangs(['en','es']);
    translate.setDefaultLang('en');
  }

  switchLanguage(lang: string) {
    this.translate.use(lang);
  }
}
```
iii) app.component.html In the html file, we will make changes to all the text where we’d want to translate it. We’d do it using a translate pipe.

```html
<span> {{ 'Welcome' | translate }} </span>
```

Here’s how we translated ‘Welcome’ text using a translate pipe.

5. ADDING A FEATURE TO SWITCH BETWEEN LANGUAGES Back in step four, we defined switchLanguage() function in our app.component.ts file. We will make use of that function in our app.component.html to switch between languages.

```html
<span class="form">
  <select class="form-control" #selectedLang (change)="switchLanguage(selectedLang.value)">
    <option *ngFor="let language of translate.getLangs()"
     [value]="language"
     [selected]="language === translate.currentLang">
     {{ language }}
    </option>
  </select>
</span>
```