# Replacing the Existing Music Dataset

---

## Overview

This guide explains how to replace Chris Holstrom's dataset with a personalized CSV file.

## Instructions

1. Stop the application in RStudio if it is currently running.
2. Open the downloaded `MyFavoriteAlbums` folder.
![The MyFavoriteAlbums folder.](media/image9.png)
3. Open the `data` folder.
![The MyFavoriteAlbums folder with data highlighted.](media/image11.png)
4. Rename the original `album-rankings.csv` to `album-rankings-backup.csv` to preserve a backup.
![Renaming the album-rankings.csv file.](media/image10.png)
5. Move the new `album-rankings.csv` that you created into the data folder.
![The folder with album-rankings-backup.csv and album-rankings.csv.](media/image3.png)
6. Return to RStudio.
7. Confirm that your working directory is still the main `MyFavoriteAlbums` folder.
8. Run the application again by typing this in the RStudio Console.
    `shiny::runApp()`

## Expected Result

The application should now use your dataset instead of Chris's original rankings.

To verify the change, open Top Albums by Year, select a year from your dataset, and click Submit. The table should contain the albums you entered.

The available artists and years are generated from the CSV file when the application starts. Restart the application after changing the dataset so that these selections reflect the updated information.