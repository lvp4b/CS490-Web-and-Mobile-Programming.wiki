## Overview
Introduction to routers, services, HTTP, and RESTful APIs in Angular.
We will be using 2 APIs called Foursquare and EDAMAM in our application.

* Foursquare API
  * Sign-up an account to use API (https://foursquare.com/developers/apps)

* EDAMAM API
  * Sign-up an account to use API (https://developer.edamam.com/edamam-docs-recipe-api)
  * Use Recipe Search API

* To run application, navigate through source folder in command prompt and run ng-serve
* Application will open browser to http://localhost:4200/ where you can view page

## Task 1
* Create another application in Angular using EDAMAM API to search and display recipes
  * UI displays recipes name, serving size, calories, diet type, and list of ingredients

## Task 2 
* Create an application in Angular using Foursquare API to display nearby restaurants
  * UI displays restaurant name, location and link to map

## GitHub Repository
* https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP6/Source

## Screenshot
## Task 1
### Home page view 
<img src="https://i.imgur.com/i0IZpDP.png" width="75%">

### Recipe Search page where you can enter the recipe and view it's content
* Code Snippet
```
interface RecipeSearchResponse {
  count: number;
  from: number;
  hits: Hit[];
  more: boolean;
  q: string;
  to: number;
}

interface Hit {
  recipe: Recipe;
}

interface Recipe {
  calories: number;
  dietLabels: string[];
  healthLabels: string[];
  image: string | null;
  ingredientLines: string[];
  ingredients: {
    image: string | null;
    text: string;
    weight: number;
  }[];
  label: string;
  source: string;
  totalTime: number;
  uri: string;
  url: string;
  yield: number;
}
```
```
  recipes: Recipe[];

  constructor(private _http: HttpClient) {
  }

  getRecipes() {

    this.recipeValue = this.recipesRef.nativeElement.value;

    if (this.recipeValue) {
      this._http.get(`https://api.edamam.com/search?app_id={}` +
        `&app_key={}`,
        {params: {
          q: this.recipeValue
        }})
        .subscribe(({hits}: RecipeSearchResponse) => {
          this.isLoading = false;
          this.recipes = hits.map(hit => hit.recipe);
        });
    }
  }
```
<img src="https://i.imgur.com/7e5JqxO.png" width="75%">

### Recipes include name, serving, calories, diet type, and list of ingredients
<img src="https://i.imgur.com/N4QuDlW.png" width="75%">


## Task 2
### Search venue page, search by restaurant, grocery, and etc. Will display nearby venue based on location allow by browser 
<img src="https://i.imgur.com/X4zCJ51.png" width="75%">

* Code Snippet
```
interface VenueSearchResponse {
  meta: {};
  response: {
    venues: Venue[];
    confident: boolean;
  };
}

interface Venue {
  id: string;
  name: string;
  location: {
    address: string;
    postalCode: string;
    city: string;
    state: string;
    country: string;
    formattedAddress: string[];
  };
  categories: {
    name: string;
  };
  referralId: string;
  hasPerk: boolean;
}
```
```
 constructor(private _http: HttpClient) {
  }

  ngOnInit() {

    window.navigator.geolocation.getCurrentPosition(
      position => {
        this.geolocationPosition = position;
        this.currentLat = position.coords.latitude;
        this.currentLong = position.coords.longitude;
      });
  }

  getVenues() {
    this.placeValue = this.placesRef.nativeElement.value;
    if (this.placeValue) {
      if (this.placeValue) {
        this._http.get(`https://api.foursquare.com/v2/venues/search?client_id={}` + `
        &client_secret={}`,
          {params: {
            ll: `${this.currentLat},${this.currentLong}`,
              query: this.placeValue
            }
          })
          .subscribe(({response}: VenueSearchResponse) => {
            this.isLoading = false;
            this.venueList = response.venues;
          });
      }
    }
  }
```


## Source
* https://nodejs.org/en/
* https://cli.angular.io/
* Source code provided lesson
* https://angular.io/cli/serve
* https://docs.angularjs.org/api/ng/directive/ngIf
* https://developer.edamam.com/edamam-docs-recipe-api
* https://foursquare.com/developers/apps