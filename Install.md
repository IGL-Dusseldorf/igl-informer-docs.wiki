# Installation
I dont like calling this a installation guide as at this point its "here are some scripts and commands, have fun" but as a lack for a better description it has to do.

Also because of limitations in pi-gen the project currently only supports building on debian (based) systems that are (relatively) new.

## preparing the environment
As any other project this one also has dependencies. To make it easier i wrote a script to automate this which can be run like this:

```
git clone https://github.com/IGL-Dusseldorf/IGL-Informer.git
cd IGL-Informer
bash ./setup.sh --install-deps --run-config --build-64bit
```
* `--install-deps` is to actually install the dependencies
* `--run-config` is to create a config for the building of the actual image
* `--build-64bit` pretty self explanatory but the initial version had an oversight where the image would build 32bit as a default.

## Building the image
Now that we have the base we can build the actual image like this:
```
cd pi-gen
sudo ./build.sh -c piklsconfig
```
## Post build steps
After the build finishes the image file is located in the `pi-gen/deploy/` directory. Unfortunately the image is owned by root so to prevent errors when burning the image we have to change this.
```
sudo chown -R "$(id -u):$(id -g)" deploy/
```

## Burning the image
To burn the image i recommend balena etcher but you can use any image burning tool you want.
And then your done! All other things that need to happen will be explained in the future.