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

These will all be "basic" versions of each endpoint-type-specific build.


### Handling the existing Fine Uploader API

The existing options, methods, and callbacks documented on docs.fineuploader.com will be respected. Options should be passed to one of the three high-level components via an `options` property. "Basic" options are the only supported options - Fine Uploader UI-specific options are ignored. Callbacks can be supplied a `callbacks` property. The API methods will be made available via a `methods` property on the high-level component instance. For example:

```javascript
import FineUploaderTraditional from 'react-fine-uploader'
import React from 'react'

export default class MyUploaderWithUi extends React.Component {
   const options = {
      request: {
         endpoint: '/my/uploads/'
      }
   }

   const callbacks = {
      onSubmit: (id, name) => {
         const blob = this.refs.uploader.methods.getFile(id)
         // validate the file ...
      }
   }

   render() {
      return (
         <FineUploaderTraditional callbacks={ callbacks } 
                                  options={ options } 
                                  ref='uploader'
         />
      )
   }
}
```


### Focused UI-specific components

#### file-input

#### progress-bar

#### filename

#### delete-button

#### cancel-button

#### retry-button

#### pause-button

#### resume-button

#### edit-filename-button

#### upload-status

#### drop-zone

#### thumbnail

#### uploading-spinner

#### file-size