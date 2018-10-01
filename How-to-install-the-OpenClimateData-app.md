This app can be installed on a local machine (Linux) or a R shiny-server so that it generates a web solution to present climate station data. 

To install: 

```r
git clone https://github.com/metno/OpenClimateData.git
```

You may have to install some libraries before you can set up this app:

```r
sudo apt-get install -f
sudo apt-get install libnetcdf-dev
sudo apt-get install liblapack-dev
```

Then to set up on the local machine, try:

```r
OpenClimateData/set-up.sh
```

Notice that the app is set up to allow google analytics to keeps statistics of the visits to the app if it's run on a server. This is done in the file `ui.R`, and needs to be changed if run through a web-site (for help on setting up the app on a shiny-server, see [tips on setting up a shiny-server](https://github.com/metno/OpenClimateData/wiki/Setting-up-a-shiny-server)).

If everything worked, you should be able to run the app in a test-mode by typing:
```r
./launch.sh
```

A [demo video](https://youtu.be/RHwznAzMp1g) providing a screencast of the process is available at YouTube (Linux)
