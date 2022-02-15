### Roadmap for Dytejs v1-alpha

New methods has been added 

``defineStore``,``connect``,``map(State|Actions|Getters)``

- ``getters`` options has been added

 Global ``Store.install(Dative)`` has been deprecated in favor of ``Store.prototype.install({ instance, Dative })``


##### Usage

```htmlbars
  <div>
    <h1>Hello {{$store.state.msg}}</h1>
  </div>
```

```js
// store.js
 import { defineStore } from 'dytejs';

export default defineStore({
  state(){
    return { message: "World" }
  }
})
```


```ts
 import Dative from 'dativejs';
 import { connect } from  'dytejs';
 import store from "./store";

 var app = new Dative({
   el: "app-root",
   ...,
   use: [store]
 });
  connect()(app)
 window.app = app;
 export default app;
```


- ``plugins`` options has been deprecated in favor of ``use``
```ts
  export default defineStore({
   ...,
   use: [function(store){
    // store is the store instance
 }]
  })
```
- ``mutations`` has been deprecated