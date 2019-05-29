Development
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