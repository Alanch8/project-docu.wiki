```bash
npm i primeng
```
Inside styles.scss import:

```scss
@import "primeng/resources/themes/lara-light-blue/theme.css";
@import "primeng/resources/primeng.css";
@import "primeicons/primeicons.css";
@import "animate.css/animate.min";
```
Import breadcrumbModule inside app.module.ts:

```typescript
import { BreadcrumbModule } from "primeng/breadcrumb";
```
```typescript
imports: [
    BreadcrumbModule
]
```
Definition of the routes in the app-routing.module.ts

```typescript
const routes: Routes = [
  {
    path: "",
    redirectTo: "/",
    pathMatch: "full",
  },
  {
    path: "",
    data: {
      breadcrumb: "Home",
    },
    children: [
      {
        path: "",
        component: LandingComponent,
        data: {
          breadcrumb: null,
        },
      },
      {
        path: ":id/stats",
        data: {
          breadcrumb: "Stats",
        },
        children: [
          {
            path: "",
            component: StatsComponent,
            data: {
              breadcrumb: null,
            },
          },
          {
            path: "media",
            data: {
              breadcrumb: "Media",
            },
            children: [
              {
                path: "",
                component: MediaComponent,
                data: {
                  breadcrumb: null,
                },
              },
              {
                path: "clubs",
                component: ClubsComponent,
                data: {
                  breadcrumb: "Clubs",
                },
              },
            ],
          },
        ],
      },
    ],
  },
  {
    path: "**",
    redirectTo: "/pageNotFound"
  },
  {
    path: "**",
    pathMatch: "full",
    component: PageNotFoundComponent,
  }
];
```
Create a breadcrumb component with "ng g c breadcrumb" and import it to app.module.

```html
<p-breadcrumb
  (onItemClick)="resetHistory()"
  [home]="home"
  [model]="menuItems"
></p-breadcrumb>
```
```typescript
import { Component } from "@angular/core";
import { NavigationService } from "src/app/shared/services/navigation.service";
import { MenuItem } from "primeng/api";
import { ActivatedRoute, NavigationEnd, Router } from "@angular/router";
import { filter } from "rxjs/operators";

@Component({
  selector: "app-breadcrumbs",
  templateUrl: "./breadcrumbs.component.html",
  styleUrls: ["./breadcrumbs.component.scss"],
})
export class BreadcrumbsComponent {
  static readonly ROUTE_DATA_BREADCRUMB = "breadcrumb";
  readonly home = { icon: "pi pi-home", routerLink: "/" };
  menuItems: MenuItem[] = [];

  constructor(
    private router: Router,
    private activatedRoute: ActivatedRoute,
    private navigation: NavigationService
  ) {}

  ngOnInit(): void {
    this.router.events
      .pipe(filter((event) => event instanceof NavigationEnd))
      .subscribe(
        () =>
          (this.menuItems = this.createBreadcrumbs(this.activatedRoute.root))
      );
  }

  private createBreadcrumbs(
    route: ActivatedRoute,
    url = "",
    breadcrumbs: MenuItem[] = []
  ): MenuItem[] {
    const children: ActivatedRoute[] = route.children;

    if (children.length !== 0) {
      for (const child of children) {
        const routeURL: string = child.snapshot.url
          .map((segment) => segment.path)
          .join("/");
        if (routeURL !== "") {
          url += `/${routeURL}`;
        }

        const label =
          child.snapshot.data[BreadcrumbsComponent.ROUTE_DATA_BREADCRUMB];
        if (label) {
          if (url === "") {
            url = "/";
          }
          breadcrumbs.push({ label, routerLink: url });
        }
        return this.createBreadcrumbs(child, url, breadcrumbs);
      }
    }

    return breadcrumbs;
  }

  public resetHistory() {
    this.navigation.resetHistoryFromBreadcrumb();
  }
}
```
