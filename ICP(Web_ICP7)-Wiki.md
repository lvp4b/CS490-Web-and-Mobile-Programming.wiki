## Overview
Introduction to MEAN stack

* To run application, navigate through source folder in command prompt
* Start Mongo Server (https://www.mongodb.com/)
* Install node modules (npm install in command prompt)
* Application will open browser to http://localhost:3000/ where you can view page

## Task 1
* Implement update and delete functions to source code provided by lesson
  * User should be able update and delete items(books) from database.
  * (I modified some of the code to work with my functions)

## GitHub Repository
* https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP7/Source

## Screenshot
## Task 1
* Main page displaying list of books in database 
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP7/Documentation/main.png?raw=true" width="75%">

* Add/Create book description
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP7/Documentation/create.png?raw=true" width="75%">

* Edit book description
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP7/Documentation/bookdetail2.png?raw=true" width="75%">

* Edit/Update publisher year
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP7/Documentation/book-edit-year.png?raw=true" width="75%">

* Updated view
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP7/Documentation/book-edit-view-change.png?raw=true" width="75%">

* Code Snippet (Edit function)

```
export class BookEditComponent implements OnInit {

  bookForm: FormGroup;
  id = this.route.snapshot.params['id'];

  constructor(private router: Router, private route: ActivatedRoute, private api: ApiService, private formBuilder: FormBuilder) {
  }

  ngOnInit() {
    this.api.getBook(this.id)
      .subscribe(({_id, updated_date, __v, ...data}) => {
        console.log('obtained!', this, data);
        this.bookForm.setValue(data);
      });

    this.bookForm = this.formBuilder.group({
      'isbn': [null, Validators.required],
      'title': [null, Validators.required],
      'description': [null, Validators.required],
      'author': [null, Validators.required],
      'publisher': [null, Validators.required],
      'published_year': [null, Validators.required]
    });
  }

  onFormSubmit(book: Book) {
    this.api.updateBook(this.id, book)
      .subscribe(res => {
        const id = res['_id'];
        this.router.navigate(['/book-edit', id]);
      }, (err) => {
        console.log(err);
      });
  }
}
```

* in book.js

```
router.put('/:id', function (req, res, next) {
  Book.findByIdAndUpdate(req.params.id, req.body, {},function (err, post) {
    if (err) return next(err);
    res.json(post);
  });
});
```

* Editing book description will update data in database
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP7/Documentation/deb-update.png?raw=true" width="75%">

* Delete book from database
<img src="" width="75%">

* Item from list is deleted in database
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP7/Documentation/view-update.png?raw=true" width="75%">

* Before deleting item from database
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP7/Documentation/db-before-update.png?raw=true" width="75%">

* After deleting item from database
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Web_ICP7/Documentation/deb-update.png?raw=true" width="75%">

* Code Snippet (Delete function)

```
 deleteBook(id) {
    this.api.deleteBook(id)
      .subscribe(res => {
          this.router.navigate(['/books']);
        }, (err) => {
          console.log(err);
        }
      );
  }
```

* in book.js

```
router.delete('/:id', function (req, res, next) {
  Book.findByIdAndDelete(req.params.id, req.body,function (err, post) {
    if (err) return next(err);
    res.json(post);
  });
});
```

## Source
* https://nodejs.org/en/
* https://cli.angular.io/
* Source code provided lesson
* https://angular.io/cli/serve
* https://docs.angularjs.org/api/ng/directive/ngIf