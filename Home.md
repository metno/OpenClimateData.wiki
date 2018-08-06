Welcome to the OpenClimateData wiki! These pages will hopefully explain what the prototype OpenClimateData application is about and help you to install it on your local computer. 

The prototype is mainly a set of computer code that runs as an R shiny app and extracts information from climate station data stored as netCDF files. The app comes with a set of demonstration data from Met Norway, and is also set up to work with station data from European Climate and assessment Data ([ECA&D](https://www.ecad.eu/dailydata/)) and the Global Historical Climate Network ([GHCN](https://www.ngdc.noaa.gov/docucomp/page?xml=NOAA/NESDIS/NCDC/Geoportal/iso/xml/C00861.xml&view=getDataView&header=none)).

The engine behind the app is the R-package called `esd` which is available from [github.com/metno/esd](https://github.com/metno/esd).

The app is made up of a code part (set-up: global.R; user interface: ui.R; and processing: server.R), a data part, and scripts (*.sh) to update the data and do some house keeping.

Some extra work needs to be done to make this app working with various databases. All that is needed is to read the data from the database into the R environment and use `esd` to save these in the netCDF format (a hybrid CF convention with some extra summary statistics) in the local data folder. This can be set up as a crontab job so that the data is up-to-date on a daily basis. 
