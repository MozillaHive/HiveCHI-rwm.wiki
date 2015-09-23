###Tips and gotchas for developers
* Never manually edit `db/schema.rb`. Always create a migration instead.
* Think twice before creating a new controller action (or a new controller). The standard [RESTful routes](http://guides.rubyonrails.org/routing.html#crud-verbs-and-actions) are usually enough. If you need to modify the behavior of an action, try passing parameters to it.