# Creating a Music Dataset

---

## Overview

This tutorial explains how to create a CSV file containing music rankings in the format required by MyFavoriteAlbums.

## Understanding the CSV Format

MyFavoriteAlbums reads its music data from `data/album-rankings.csv`.

It uses eight columns: Year, Ranking, Album, Artist, Rating, Vinyl, EP, and Live. To learn what each one means, read [Music Taste CSV Format](r2.md).

## Create the Dataset

1. Open a spreadsheet editor like Microsoft Excel or Google Sheets.
2. Create a new spreadsheet.
3. Enter the eight column names exactly as shown above (case-sensitive).
![Image showing the eight column names entered into a spreadsheet.](media/image14.png)
4. Add one row for each album you want to include, following the column requirements and value formats in [Music Taste CSV Format](r2.md).
5. Export the spreadsheet as a CSV file named `album-rankings.csv`.

## Expected Result

You should now have a CSV file named `album-rankings.csv` containing your music rankings. 

Some views may display limited or empty results when the dataset contains only a few records. For example, **Favorite Artists** defaults to showing artists with at least ten albums.