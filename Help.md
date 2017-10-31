### When running `npm start` on Ubuntu I get the error `sh: 1: node: not found`.
The node binary has been renamed to `nodejs` by Ubuntu, because it conflicts with another program. You can run the following to use the name `node` as a binary for `nodejs`:

```
sudo update-alternatives --install /usr/bin/node node /usr/bin/nodejs 10
```