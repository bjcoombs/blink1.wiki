install latest version of max2play.
```
sudo apt-get update

sudo apt-get install libusb-1.0-0-dev

mkdir blink1
cd blink1
git clone https://github.com/todbot/blink1.git
cd commandline
make 
```
Once installed, copy the files over to /usr/local/bin:
```
sudo mv blink1-tiny-server /usr/local/bin/
sudo mv blink1-tool /usr/local/bin/
```

then, follow instructions to let the light change colour without being root...

```
https://github.com/todbot/blink1/blob/master/linux/51-blink1.rules
```
