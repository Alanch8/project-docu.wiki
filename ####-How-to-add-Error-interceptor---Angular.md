Inside the folder Core/Interceptors will create a core.module.ts and a services folder with a error.interceptor.service.ts file.

We will have to import the core.module.ts inside app.module.ts


core.module.ts:
```typescript
import { NgModule } from "@angular/core";
import { HttpClientModule } from "@angular/common/http";
import { HTTP_INTERCEPTORS } from "@angular/common/http";
import { ErrorInterceptor } from "./interceptors/services/error.interceptor.service";



@NgModule({
    imports: [
        HttpClientModule
    ],
    providers: [
        {
            provide: HTTP_INTERCEPTORS,
            useClass: ErrorInterceptor,
            multi: true
        }
    ]
})

export class CoreModule { }
```

error.interceptor.service.ts:
```typescript
import {
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest,
} from "@angular/common/http";
import { Injectable } from "@angular/core";
import { Observable, catchError, throwError } from "rxjs";

@Injectable()
export class ErrorInterceptor implements HttpInterceptor {
  constructor() {
  }
  intercept(
    req: HttpRequest<unknown>,
    next: HttpHandler
  ): Observable<HttpEvent<unknown>> {
    return next.handle(req).pipe(
      catchError((err) => {
        alert("Error sttus: " + err.status + " - " + err.statusText + ".");
        if ([401, 403, 404].indexOf(err.status) !== -1) {
          console.log("Error " + err.status + " - " + err.statusText + ".");
        }
        return throwError(() => "Error " + err.status + " - " + err.statusText + ".");
      })
    );
  }
}


```

In this interceptor we are looking for 401, 403 and 404 error to make an alert and console. If the erro is other we only show this in natively with console.