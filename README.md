# What makes a music artist successful?

Group project for **Programming for Data Science 2026/2027, Group 5**.

We analyse a dataset of 500 music artists and their streaming numbers to understand what drives an artist's success. The work goes from cleaning and exploring the data, to scraping each artist's birthplace from Wikipedia and mapping it, to a small recommender that finds a user's "artist twin".

Everything lives in one Jupyter notebook, [`Group05_PDS_2627.ipynb`](Group05_PDS_2627.ipynb). The project brief is in [`PDS Project 2026 2027.pdf`](PDS%20Project%202026%202027.pdf).

## Group members

| Name | Student number |
|------|----------------|
| Akshay Anand | 20250010 |
| Francesco Turchetto | 20261138 |
| Glib Kastner | 20261084 |
| John Martin | 20250012 |

## Repository structure

```
.
├── Group05_PDS_2627.ipynb          # the full analysis
├── PDS Project 2026 2027.pdf       # project brief
└── Dataset/
    ├── artist_streams.csv          # raw data, as provided (511 rows)
    ├── artists_streams_cleaned.csv # output of 4.1.1 (500 artists)
    ├── artists_with_coordinates.csv# output of 4.2.1 (cleaned data + scraped birthplace/origin and coordinates)
    └── tracks.zip                  # tracks.csv from Kaggle, used in 4.3
```

### Datasets

| File | Produced by | Description |
|------|-------------|-------------|
| `artist_streams.csv` | given | One row per artist: name, sex, country of origin, primary language, primary genre, artist type (solo/group), debut year, total / lead / feature / solo / collaborative streams, and the date the stream counts were last updated. Contains duplicates, an empty row, misspelled labels and missing values. |
| `artists_streams_cleaned.csv` | Section 4.1.1 | The cleaned version: 500 unique artists indexed by `Artist ID`, with consistent labels and correct data types. |
| `artists_with_coordinates.csv` | Section 4.2.1 | The cleaned data plus the columns added along the way (`Career Length`, `Collab %`, `Mainly a guest`) and the scraped `Birthplace/Origin`, `Latitude` and `Longitude`. 12 artists could not be located. |
| `tracks.zip` | external | `tracks.csv` from the Kaggle dataset [Spotify Dataset 1921-2020, 600k+ Tracks](https://www.kaggle.com/datasets/yamaerenay/spotify-dataset-19212020-600k-tracks). It provides audio features (danceability, energy, valence, etc.) for tracks released up to April 2021. pandas reads it straight from the zip, so there is no need to extract it. |

## How the project flows

```mermaid
flowchart TD
    A[("artist_streams.csv<br/>raw data, 511 rows")] --> B["4.1.1 Data Cleaning<br/>duplicates, missing values, labels, types"]
    B --> C[("artists_streams_cleaned.csv<br/>500 artists")]
    C --> D["4.1.2 to 4.1.5 Exploration<br/>genres, countries, timeliness,<br/>career length, collaborations"]
    D --> E["4.2.1 Web Scraping<br/>Wikipedia: birthplace / origin<br/>and coordinates"]
    E --> F[("artists_with_coordinates.csv")]
    F --> G["4.2.2 Interactive Maps<br/>world map, density map,<br/>GeoPandas music hubs"]
    F --> H["4.3 Career Score<br/>total streams, streams per year, lead %"]
    T[("tracks.zip<br/>Spotify tracks, Kaggle")] --> I["4.3 Sound profile<br/>per artist"]
    H --> J["4.3 Match with the user's profile"]
    I --> J
    U[/"User input<br/>genre, language, origin,<br/>collabs, favourite song"/] --> J
    J --> K["Artist twin, sound comparison<br/>and 10 track suggestions"]
```

The scraping step (4.2.1) is commented out in the notebook, so a normal run loads `artists_with_coordinates.csv` directly.

## Notebook contents

**4.1 Data cleaning and exploration**
- **4.1.1 Data Cleaning:** removing the empty row and duplicates, filling missing `Sex` values, fixing inconsistent labels, handling missing stream counts, setting `Artist ID` as the index, converting types, and exporting the cleaned file.
- **4.1.2 Basic Exploration:** unique and pop artists, the most common genre and country, and the top 3 languages.
- **4.1.3 Dataset timeliness:** the most recent and oldest updates, and artists whose stream counts are out of date.
- **4.1.4 Career length and collaborations:** whether a longer career means more streams, and whether collaborating pays off.
- **4.1.5 Additional insights:** bands versus solo artists, which genres rely most on collaborations, and artists who get more streams as a guest than as a lead.

**4.2 Web scraping and maps**
- **4.2.1 Web Scraping:** starting from the Wikipedia Main Page, Selenium searches each artist and BeautifulSoup reads the `Born` or `Origin` row of the infobox, then follows the place's link to get its coordinates. A second loop retries the artists that failed the first time.
- **4.2.2 Interactive Maps:** a Plotly world map with one marker per artist sized by total streams, a density map of streams by birthplace/origin, and an extra GeoPandas analysis that groups nearby artists into "music hubs".

**4.3 Data Science in Action: find your artist twin**
- Introduces a **Career Score** (0 to 100) that combines total streams, streams per year and the share of streams as lead artist.
- Builds a sound profile for each artist from the Spotify tracks dataset.
- The user describes themselves (genre, language, solo or group, origin, how much they collaborate, and their sound, optionally taken from a favourite song). The notebook returns the most similar artist, a chart comparing the two sounds, and 10 track suggestions from the top 5 twins.
- This section is marked as the version before feedback, so it may still change.

## How to run

1. Clone the repository:
   ```bash
   git clone https://github.com/akshayananp/Programming-for-datascience-group-5.git
   cd Programming-for-datascience-group-5
   ```
2. Install the packages listed below, for example:
   ```bash
   pip install numpy pandas matplotlib seaborn plotly beautifulsoup4 selenium geopandas shapely folium mapclassify jupyter
   ```
3. Open `Group05_PDS_2627.ipynb` in Jupyter and run all cells from top to bottom. All paths are relative to the repository root, so start Jupyter from there.

Notes:
- **The web scraping cells in 4.2.1 are commented out.** Scraping takes about 25 to 30 minutes, so the notebook loads the results from `artists_with_coordinates.csv` instead. To run the scraping again, uncomment those cells; you will need Firefox installed, since Selenium uses the Firefox driver.
- **The `input()` prompts in 4.3 are commented out** so the notebook runs end to end without waiting for answers. To try your own profile, either edit `my_profile` and `FAVOURITE_SONG`, or uncomment the `input()` block.

## Requirements

The notebook was last run with Python 3.14 and these package versions:

| Package | Version |
|---------|---------|
| numpy | 2.5.2 |
| pandas | 3.0.5 |
| matplotlib | 3.11.2 |
| seaborn | 0.13.2 |
| plotly | 7.1.0 |
| beautifulsoup4 | 4.15.0 |
| selenium | 4.53.0 |
| geopandas | 1.2.1 |

GeoPandas also needs `shapely` (installed with it), and the interactive hub map (`GeoDataFrame.explore`) needs `folium` and `mapclassify`. Firefox is only needed if you rerun the scraping.

## License

The code and analysis in this repository are released under the [MIT License](LICENSE).

The license covers our own code only. It does **not** cover the data:
- `artist_streams.csv` was provided for the course, and its terms are set by the course and its original source.
- The birthplaces and coordinates in `artists_with_coordinates.csv` were scraped from Wikipedia, whose content is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- `tracks.csv` (in `tracks.zip`) comes from the Kaggle dataset linked above and is subject to the license shown on its Kaggle page.
