Repositories
----
Scratux is built using our custom forked repositories from the upstream [Scratch](https://github.com/LLK/) code. Here is a brief explanation about them:
* [`scratux-gui`](https://github.com/scratux/scratux-gui)
 A set of React components that comprise the interface for creating and running Scratux. This repository is always up to date with its upstream [`scratch-gui`](https://github.com/LLK/scratch-gui) and we just replace the Scratch logo. It contains just one branch, the `scratch-desktop`.

* [`scratux-desktop`](https://github.com/scratux/scratux-desktop)
The [Electron](https://electronjs.org/) wrapper of `scratux-gui`. It uses [Electron Builder](https://github.com/electron-userland/electron-builder) to create the Linux binaries. Generally all the work of Scratux is done here. It contains the following branches:
    * `develop` (stable)
    * `develop-armv7l` (stable for armv7l)
    * `develop-unstable` (unstable)

* [`scratux-i18n`](https://github.com/scratux/scratux-i18n)
Translation of Scratux is managed here. This repository collects translations submitted to the Scratux projects on POEditor platform. **Please do not submit PRs. If you would like to contribute translations, please sign up to translate on POEditor at https://poeditor.com/join/project/ONVBkRVtur**

* [`scratux.github.io`](https://github.com/scratux/scratux.github.io) <br>
This repository contains the source code of the [scratux.org website](https://scratux.org).


## Build process

The website uses [Jekyll](https://jekyllrb.com/), a static website engine that compiles
the jekyll template into a static html website.

Get Started
----
First, download this branch and run the `fetch.sh` script. This will donwload our latest `scratch-desktop` and `scratch-gui` custom repositories and will initialize them.

```sh
$ git clone https://github.com/scratux/scratux.git
$ cd scratux
$ git checkout master
$ chmod +x fetch.sh
$ ./fetch.sh
```
 
 Then you can run Scratux using `yarn` or `npm`:

```sh
$ cd src
$ yarn start // or npm start
```
or build it by:

```sh
$ cd src
$ yarn run dist // or npm run dist
```