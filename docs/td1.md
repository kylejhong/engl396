# Downloading and Running MyFavoriteAlbums

---

## Overview

This tutorial explains how to download the MyFavoriteAlbums source code, install the required tools, and run the application locally using RStudio, so the reader can eventually run the app with their own music rankings.

## Download the Source Code
1. Open the [MyFavoriteAlbums GitHub repository](https://github.com/UW-Example-Student/MyFavoriteAlbums).
2. Click the green **Code** button.
![Image showing where to find green Code button.](media/image13.png)

3. Select **Download ZIP**.
![Image showing where to click to Download ZIP.](media/image5.png)
4. If you wish, move the ZIP file to where you want the project to be on your computer, and extract it.

The extracted folder contains the R source files and a data folder containing the music dataset.

## Install R and RStudio

R is the programming language used to analyze the music data. RStudio provides an environment for editing and running R code.

1. Download and install [R](https://cran.r-project.org/).
2. Download and install [RStudio Desktop](https://docs.posit.co/ide/user/?ref=rstudio-legacy#rstudio-ide-oss-downloads).
3. Open RStudio.

## Run the Application
1. In RStudio, select **File -> Open File** and open app.R from the extracted MyFavoriteAlbums folder.
![Image showing where to click to select app.R.](media/image16.png)
2. In the RStudio Console, set the working directory to the main application folder using this command: 

    `setwd("<folderPath>")`

    Replace the example path with your actual folder path, in quotes.

    ![Image showing where to type.](media/image6.png)
3. Install the required R packages by running this in the RStudio Console:
    ```
    install.packages(c(
        "shiny",
        "dplyr",
        "ggplot2",
        "plotly"
        ))
    ```
    ![Image showing where to click to select app.R.](media/image12.png)
4. Run the application by running this command in the RStudio Console:

    `shiny::runApp()`

---

## Expected Result

The application should open in RStudio's viewer or your web browser. You should see the My Favorite Albums title and its navigation tabs.

If the application cannot find data/album-rankings.csv, check that your working directory is the main application folder.