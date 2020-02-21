##### NativeScript
```cmd
npm install -g nativescript
tns create MyApp
cd MyApp
tns preview
```

* `tns create foo` and then from prompt, choose Angular as style and "Hello World" as template; or enter directly `tns create foo --template tns-template-blank-ng`
* `tns preview`

Or
* `ng new --collection=@nativescript/schematics foo --shared`

We still need to do the following package in order to use commands like `ng g component`
* `npm i -D @angular/cli`
* `npm i -D @nativescript/schematics`

For details, see https://docs.nativescript.org/angular/tooling/angular-cli.

Otherwise we would have the following error when execute `ng g component`
> An unhandled exception occurred: Cannot find module '@schematics/angular/utility/parse-name'

> On Windows and Linux systems you can only use the tns command to develop Android apps. This is because the NativeScript CLI uses Xcode to build iOS apps, which is only available on macOS.
 
Resources
* https://docs.nativescript.org/angular/start/introduction
* https://www.nativescript.org/blog/life-is-easier-with-nativescript-playground
* https://docs.nativescript.org/angular/code-sharing/creating-a-new-project
* https://play.nativescript.org
* https://docs.nativescript.org/ns-framework-modules/http

