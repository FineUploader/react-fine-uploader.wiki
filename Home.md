# Design (in flux)

React Fine Uploader will be designed with the following goals/rules in mind:

1. Pull in only the minimal set of Fine Uploader modules. Since we will be essentially building a version of Fine Uploader UI using React here, we will only ever use "Fine Uploader Basic", that is `qq.FineUploaderBasic`.
2. Minimal use of dependencies, that is, dependencies will only be pulled in when absolutely prudent. 
3. Target support for File API browsers only (nothing older than IE10, but possibly even only IE11).
4. Any project components that have obvious use outside of the project will be (eventually) published as standalone packages.
5. React should be a "peer" dependency only. 0.14 and 15.x will be initially supported.


## Wrapper Classes

There will be three "wrapper" classes, one for each type of the three primary Fine Uploader builds - traditional, S3, and Azure. In order to use react-fine-uploader, you will _first_ need to construct the appropriate Fine Uploader instance using one of these three wrappers. This instance will then be passed on to the react-fine-uploader UI components, which may be high-level components that generate a ready-made UI for you, or smaller and more focused components (if you require a more custom UI). The ready-made high-level UI components are discussed in the next section. 

The wrapper classes will each take an object that contains your Fine Uploader Basic [options](http://docs.fineuploader.com/branch/master/api/options.html) and [callback](http://docs.fineuploader.com/branch/master/api/events.html) handlers. An instance of each wrapper class will expose these options, along with standard Fine Uploader methods, and any react-fine-uploader-specific methods and properties. One such react-fine-uploader method will be `on`, which allows you to add a specific type of callback handler at any time.

Internally, the wrapper class will pass proxies for each supported callback type when constructing the underlying Fine Uploader instance. It will likely have to maintain a list of known promissory callbacks for async handling considerations when proxying these callbacks.


## High-Level UI Components

There will be a two initial high-level UI components. These will allow you to render Fine Uploader UI with minimal JSX and effort. These components will likely mirror the existing two templates distributed with Fine Uploader:

1. `<FineUploaderCards />` (gallery view)
2. `<FineUploaderRows />` (row view)

It is expected that some minimal control over these high-level components will be possible via parameters. For example, you will likely be able to specify whether you want to include a drop zone or a file input button. But, for the most part, all styling of the rendered HTML can and should be controlled by the user/integrator via CSS. Internally, each of these two high-level components will import the appropriate CSS file from the fine-uploader project, such that the style will closely match that of the non-React Fine Uploader UI. However, additional CSS will probably be required as some of the underlying HTML element choices may differ.

Each of the high-level components must, at the very least, be supplied a react-fine-uploader wrapper class instance.


## Smaller Focused UI-specific components

If you would like to build a much more custom UI, or a UI that cannot be easily created with an additional stylesheet paired with one of the provided high-level UI components, you can make use of a set of smaller and more focused fine-uploader-react components. The high-level UI components will actually be built from these smaller components, so you can always look at the code of the high-level components for inspiration when building your own highly customized UI. 

Each small component will take, at the very least, a react-fine-uploader wrapper class instance. Some of them may require additional parameters, such as a file ID (for file-related UI components). These focused UI components are outlined in the sub-sections below.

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