# Design (in flux)

React Fine Uploader will be designed with the following goals/rules in mind:

1. Pull in only the minimal set of Fine Uploader modules. Since we will be essentially building a version of Fine Uploader UI using React here, we will only ever use "Fine Uploader Basic", that is `qq.FineUploaderBasic`.
2. Minimal use of dependencies, that is, dependencies will only be pulled in when absolutely prudent. 
3. Target support for File API browsers only (nothing older than IE10, but possibly even only IE11).
4. Any project components that have obvious use outside of the project will be (eventually) published as standalone packages.
5. React should be a "peer" dependency only. 0.14 and 15.x will be initially supported.


## Components

There will be a few high-level components that correspond to the different Fine Uploader build types distributed via npm. For example:

1. `<FineUploaderTraditional />`
2. `<FineUploaderS3 />`
3. `<FineUploaderAzure />`

These will all be "basic" versions of each endpoint-type-specific build. All [options](http://docs.fineuploader.com/branch/master/api/options.html) must be passed a a single `options` parameter to the appropriate endpoint-type component:

```javascript
const options = {
   request: {
      endpoint: '/my/uploads/'
   }
}

render() {
   return (
      <FineUploaderTraditional options={ options } />
   )
}
```


### Focused UI-specific components

TODO