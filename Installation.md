# Installation
**LINUX IS REQUIRED!!**
The servers were tested on Debian 10 (Buster)


Open terminal. <br>

If you work with a clean WSL Debian start installation process with:
```Sh
sudo apt-get update
```
and
```Sh
sudo apt-get upgrade
```
to avoid problems during the install process.
If you still get Errors like: "invalid argument update; Invalid argument -y" etc.
run this command:
```Sh
sed -i -e 's/\r$//' install.sh
```

**Then start the installation:**<br>


First you need to install git:
```Sh
sudo apt-get install git
```
Now you need to clone our repository to your desired location. To do this navigate into your desired location with:
```Sh
cd <path>
```
`<path>` has to be replaced with the path to your desired location. Now clone our repository with:
```Sh
git clone https://github.com/lkno0705/ISSTracker.git
```
Once that's done navigate into the created folder with:
```Sh
cd ISSTracker
```
Now execute our installation shellscript. **Attention! Root-privileges will be required for this!**
```Sh
sudo ./install.sh
```
After the script finished you can start our server by executing our start shellscript **You don't need root-privileges!**:
```Sh
./start.sh
```
Our website should now be available at [http://127.0.0.1:8080](http://127.0.0.1:8080)

To stop our servers just hit **ctrl + c** in your terminal