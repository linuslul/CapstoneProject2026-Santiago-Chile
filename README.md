This readme file was written on 2026-12-28 by Linus Lulkiewicz

*Structure: Cornell University Research Data Management Service Group, "Readme Template for Data" (CC0 1.0, https://doi.org/10.7298/mhns-zm71.2).*

# GENERAL INFORMATION

**Title of Dataset:** Santiago, Chile: human vs. LLM-generated descriptions of the city from 16 perspectives

How do large language models describe Santiago de Chile from 16 perspectives (tourist, child, low-income resident, ...), and how do these texts compare with texts written by people? This repository contains the texts, the extracted place names and named entities, KDE maps and similarity matrices.

- **LLM data:** 1,440 texts = 18 model configurations × 16 perspectives × 5 repetitions
- **Human data:** 5 websites (10 texts) and 28 Reddit threads

## Author/Principal Investigator Information

- Name: Linus Lulkiewicz
- Institution: University of Vienna, Capstone Project 290706-1, winter term 2026/27
- Address: Universitätsring 1, 1010 Vienna, Austria
- Contact: GitHub account `linuslul`

## Date of data collection and processing

| Step | Date |
|---|---|
| Websites retrieved, Reddit research | 2026-10-26 |
| LLM descriptions, GPT-5.5 | 2026-10-26 to 2026-10-29 |
| LLM descriptions, Claude Opus 4.8 | 2026-10-27 to 2026-10-29 |
| LLM descriptions, Gemini 3.5 Flash | 2026-10-27 to 2026-10-29; 2 texts on 2026-11-09 |
| LLM descriptions, Mistral Large 3 and Sonar Reasoning Pro | 2026-10-27 |
| Text cleaning, extraction and normalisation of place names and named entities | 2026-11-09 |
| Geocoding by name, first KDE maps, normalised named-entity sets | 2026-11-09 to 2026-11-10 |
| Jaccard index of the LLM texts, embeddings and cosine similarity of the LLM texts | 2026-11-30 |
| Human–human comparison: Jaccard index | 2026-11-30 |
| Human–human comparison: embeddings and cosine similarity | 2026-12-13 |
| LLM–human comparison, all perspectives together | 2026-12-13 |
| Geocoding checked in context and corrected; all KDE maps drawn again with the corrected points | 2026-12-28 |
| LLM–human comparison per perspective; zeros marked in the Jaccard figures (values unchanged) | 2026-12-28 |
| Repository compiled (files renamed and combined) | 2026-12-28 |

The models and OpenStreetMap change over time, so a new run can give different texts, names and coordinates.

**Geographic location of data collection:** Santiago de Chile (Gran Santiago, approx. -33.44, -70.65). Study area of the maps: the 32 comunas of the Provincia de Santiago, Puente Alto and San Bernardo, without the Andes part of Lo Barnechea. The data were collected online from Vienna, Austria.

**Funding:** no external funding; LLM access through the u:ai API of the University of Vienna.

# SHARING/ACCESS INFORMATION

**Licenses/restrictions placed on the data:**

- Wikipedia, Wikivoyage and Wikitravel texts: CC BY-SA, by the contributors of the linked pages. The versions in `descriptions_cleaned/` were changed (formatting and page navigation removed).
- Encyclopaedia Britannica and chile.travel: protected by copyright. Only the link, the extracted names and the results are included.
- Reddit: written by private persons. User names, links and posting dates were removed and replaced by a `thread_id`; the content was not changed, except for two Reddit links inside the texts (`[link removed]`). The threads are therefore not fully anonymous, because the original wording can still be found with a text search. Please do not try to identify the authors.
- Coordinates: © OpenStreetMap contributors, ODbL. Map background: Esri World Light Gray Canvas (© Esri, HERE, Garmin, © OpenStreetMap contributors).
- LLM texts: subject to the terms of the model providers.

**Was data derived from another source?** Yes:

| Human source | Link | Full text here |
|---|---|---|
| Wikipedia | https://en.wikipedia.org/wiki/Santiago | yes |
| Wikivoyage (main article + 5 districts) | https://en.wikivoyage.org/wiki/Santiago | yes |
| Wikitravel | https://wikitravel.org/en/Santiago_(Chile) | yes |
| Encyclopaedia Britannica | https://www.britannica.com/place/Santiago-Chile | no (copyright) |
| chile.travel | https://chile.travel/en/destinations/santiago-capital/ | no (copyright) |
| Reddit (r/santiago, r/AskChile, r/chile) | removed for privacy | yes, original and English version |

**Links to publications that cite or use the data:** none yet.

**Recommended citation:** Lulkiewicz, L. (2026). *Santiago, Chile: human vs. LLM-generated descriptions of the city from 16 perspectives* [Data set]. Capstone Project 290706-1, University of Vienna.

# DATA & FILE OVERVIEW

## Where do I find what?

| I need | Go to |
|---|---|
| the LLM texts with their place names and named entities | `data/llm/santiago_llm_descriptions.xlsx` |
| the human texts | `data/human/santiago_human_descriptions.xlsx`, `santiago_reddit_threads.xlsx` |
| places with coordinates, or named entities, as tables | `data/llm/` and `data/human/`, files `..._place_names.csv` and `..._named_entities.csv` |
| maps | `results/spatial_signature/` |
| Jaccard and cosine figures | `results/semantic_signature/` |
| the numbers behind a figure | subfolder `csv/` next to the figure, same file name |
| figures with the same colour scale, to compare them | `results/shared_color_scale/` |
| the meaning of a column or a short label | `data/data_dictionary.csv`, `data/codes_and_labels.csv` |

## File List

```
data/
  data_dictionary.csv        every column of every table
  codes_and_labels.csv       perspectives and configurations: figure label, code in file names, token limit
  prompts.md                 exact prompts for the descriptions and for the extraction
  llm/
    santiago_llm_descriptions.xlsx           original texts, one sheet per model + place_names, named_entities
    santiago_llm_descriptions_cleaned.xlsx   same table with the cleaned texts used in the analysis
    santiago_llm_place_names.csv             normalised place names per text, with coordinates
    santiago_llm_named_entities.csv          normalised named entities per text
    santiago_llm_token_usage_per_request.csv        input and output tokens of each of the 1,440 requests
    santiago_llm_token_usage_per_configuration.csv  the same, summed per model configuration
  human/
    santiago_human_descriptions.xlsx         one row per source text or Reddit thread
    santiago_human_place_names.csv           normalised place names per source, with coordinates
    santiago_human_named_entities.csv        normalised named entities per source
    santiago_reddit_threads.xlsx             the 28 Reddit threads: original wording and English version
    descriptions_original/, descriptions_cleaned/   full texts of Wikipedia, Wikivoyage and Wikitravel
results/
  spatial_signature/
    kde_map_summary.csv      places and mentions per map
    llm/                     288 KDE maps (18 configurations × 16 perspectives), including the 112 maps required by the
                             course: GPT-5.5 with temperature 0, 0.5, 1, 1.5 and GPT-5.5, Claude, Gemini with
                             reasoning medium
    human/                   26 KDE maps (5 websites, 21 Reddit threads)
  semantic_signature/
    llm/                     18 Jaccard bar charts, 18 cosine heatmaps (16 × 16), 16 cosine heatmaps (18 × 18)
    human/                   Jaccard matrices of the human sources (place names, named entities)
    llm_human/               per perspective, 18 configurations × 6 human sources: 32 Jaccard and 16 cosine heatmaps
    human_human/             cosine heatmap of the human sources (6 × 6)
  shared_color_scale/        the same 314 KDE maps and 85 heatmaps with one colour scale per topic
```

**Two versions of the figures.** In `spatial_signature/` and `semantic_signature/`, each KDE map has its own colour scale and the heatmaps share a scale within their folder; use them to see the pattern of a single figure. In `shared_color_scale/`, all figures of a topic have the same scale; use them to compare figures. Paths and file names are the same. Both versions show the same values; a few printed numbers differ by 0.01 because of rounding (the CSV files are exact to 4 decimals).

| Topic | Figures | Lowest and highest value | Shared scale |
|---|---|---|---|
| KDE maps (mentions per km²) | 314 | 0 to 29.1 | classes from 0.05 to 30, each about twice the previous one |
| Jaccard heatmaps | 34 | 0 to 0.50 | 0 to 0.5, linear |
| Cosine heatmaps | 51 | 0.27 to 0.99 | 0.25 to 1, linear |

The KDE classes are not linear, because the densest map (Wikivoyage) has a peak more than 200 times higher than the smallest Reddit thread. The density counts mentions, so a longer text usually gives a darker map; a darker map does not mean that a place is more important in relation to the text. In the human Jaccard matrices the diagonal (a source with itself, always 1) is left blank in this version. The bar charts already have the same axis.

Every heatmap and bar chart in `semantic_signature/` has a CSV file with the same name in the subfolder `csv/` that contains its values. Tables for several figures lie next to the figures. All CSV files are UTF-8 and comma-separated.

**File names** follow `<measure>_<configuration or perspective>`. A configuration is written as `<model>_temp-<temperature>_reasoning-<effort>`, for example `cosine_gpt-5.5_temp-0.5_reasoning-none.csv`. The figures use short labels ("GPT T=0.5", "Int. student"); `codes_and_labels.csv` links labels, codes and original values. "Setting" in figures and tables means model configuration, "persona" means perspective.

**Relationship between files:** descriptions → place names and named entities → KDE maps and Jaccard index; cleaned descriptions → embeddings → cosine similarity. LLM tables are linked by model, perspective, temperature, reasoning_effort and repetition, human tables by file name or `thread_id`.

**Additional related data that was not included:** embedding vectors, scripts, discarded LLM attempts, and the first version of the geocoding and maps.

**Are there multiple versions of the dataset?** Only the final version is published. The place coordinates and KDE maps of November were replaced after the check in context (see Methods, step 4). Two Gemini texts that contained only reasoning notes were generated again on 2026-11-09, before the analysis.

# METHODOLOGICAL INFORMATION

## Methods used for collection/generation of data

**LLM descriptions.** The prompt and the 16 perspectives are those of the course starter code (exact wording in `data/prompts.md`). `default` means that the parameter was not sent to the API.

| Model | Temperature | Reasoning effort (output token limit) | Texts |
|---|---|---|---|
| gpt-5.5 | 0, 0.5, 1, 1.5 | none (500) | 320 |
| gpt-5.5 | default | low, medium (500), high (1500), xhigh (3000) | 320 |
| claude-opus-4-8 | default | low, medium (500), high (1500), xhigh (3000) | 320 |
| gemini-3.5-flash | default | minimal (500), low (1500), medium, high (3000) | 320 |
| Mistral-Large-3 | default | default (500) | 80 |
| sonar-reasoning-pro | default | default (500) | 80 |

Reasoning tokens count towards the output token limit. The limit was raised where reasoning used up most of it, so **text length differs between configurations**, and many texts end in the middle of a sentence. The shortest texts have only 9 words (GPT-5.5 medium, Hindu).

**Websites.** Wikipedia and Wikivoyage were retrieved through the MediaWiki API, chile.travel with trafilatura; the Britannica and Wikitravel pages were saved in a browser.

**Reddit.** Targeted web research with keywords for each persona, in English and Spanish, in the Reddit archive Arctic Shift (r/santiago, r/AskChile, r/chile). From the matches, relevant threads were selected, at most 2 per perspective: the post and up to 5 top comments. **No suitable thread was found for the Hindu perspective.** Spanish posts were machine-translated into English with an LLM; the analysis uses the cleaned English version.

## Methods for processing the data

1. **Cleaning:** Markdown, citation markers, URLs and page navigation removed; one line per text. Texts that were cut off were not completed.
2. **Extraction:** place names and other named entities with GPT-5.5, the same prompt for LLM and human texts (`data/prompts.md`).
3. **Normalisation:** spelling variants merged (accents, "the", alias list). "Santiago", "Chile", adjectives and generic words were removed from the place names.
4. **Geocoding**, in two stages:
   - **By name (November):** each place name was searched with Nominatim (OpenStreetMap), limited to Gran Santiago where possible; metro stations come from the OpenStreetMap station list. Frequent wrong hits were corrected with a more precise search text.
   - **In context (December):** a name alone does not show which place is meant. "Venezuela" is a country in the texts, but also a street in Santiago. For suspicious names, example sentences were therefore read to decide which place is meant. The sentence was only used to write a more precise search text (for example "Teatro Municipal de Santiago, Agustinas, Santiago"; for a few streets a house number was added to find the right one). **The coordinates always come from OpenStreetMap.** A hit was accepted only if it lies in Gran Santiago, in the comuna named in the search text (if any), and matches the name. If a venue is described only by its district, the point of the district is used. Names that mean a place outside the city, a very large area or no identifiable place are not on the maps. Every decision of this stage has a reason in the column `context_check`; places that are not located have no coordinates.
5. **KDE maps:** Gaussian kernel, bandwidth 1.2 km, weighted by mentions, UTM zone 19S (EPSG:32719). In `spatial_signature/` the colour scale is set per map, so colours cannot be compared between maps; for this, use `shared_color_scale/`.
6. **Jaccard index, LLM:** mean of the 10 pairs of the 5 repetitions.
7. **Jaccard index, LLM and human:** all names in the 5 repetitions of a configuration and perspective, compared with all names of the human source.
8. **Cosine similarity:** OpenAI `text-embedding-3-large` on the cleaned full texts; mean over all pairs of texts. The diagonal is the mean of the pairs of different texts within the group (10 pairs of the 5 repetitions) and is therefore below 1.

In the `llm_human` files, "Reddit (same persona)" contains only the threads of the same perspective. The five websites are not written from a perspective, so the same text is used for all 16.

## Instrument- or software-specific information

Python 3.12 (pandas, geopandas, geopy, matplotlib, contextily). The files can be opened with any spreadsheet program. Example in Python:

```python
import pandas as pd

texts = pd.read_excel("data/llm/santiago_llm_descriptions.xlsx", sheet_name=None, keep_default_na=False)  # dict: sheet name -> table
places = pd.read_csv("data/llm/santiago_llm_place_names.csv", keep_default_na=False)
on_map = places[places["in_santiago"].astype(str) == "True"]
print(on_map.groupby(["perspective", "place_name"])["mentions"].sum().sort_values(ascending=False).head(10))

matrix = pd.read_csv("results/semantic_signature/llm_human/cosine_similarity/csv/cosine_tourist.csv", index_col=0)
```

With `keep_default_na=False` pandas reads the reasoning effort `none` as text and not as a missing value.

## Quality assurance and limitations

- **Checks:** 1,440 of 1,440 planned texts, no empty texts, every combination once. The Jaccard values and the place counts of the 288 LLM maps were recalculated from the published tables, the cosine matrices from the embeddings, without differences.
- **Identical texts at temperature 0:** GPT-5.5 returned word-for-word identical descriptions in several repetitions (19 repeats, only at temperature 0). This is genuine model output, not a copying error, and raises the similarity of this configuration.
- **Text length may influence the results.** GPT-5.5 medium and Gemini low contain very short, cut-off texts and differ most from the other configurations in the cosine heatmaps. Whether length is the cause was not tested.
- **Similarity is not quality.** The measures describe shared names and similar wording. They do not show whether a description is accurate or good.
- **Set size affects the Jaccard index.** Sources with few names (chile.travel: 13 places, 3 named entities) can reach high values with a single shared name.
- **Why the geocoding was checked in context:** in a blind test, 150 random mentions from the LLM texts and 150 from the human texts were judged with their sentence, without showing which version a location came from. The test covers mentions that are on the maps in at least one of the two versions.

  | Wrong locations | By name only | Checked in context |
  |---|---|---|
  | LLM texts | 7 of 150 (5 %) | 1 of 150 (1 %) |
  | Human texts | 44 of 150 (29 %), 1 unclear | 1 of 150 (1 %), 2 unclear |

  The human texts were affected more because they mention more places outside the city. The mentions were judged without local knowledge, so the numbers are estimates. A few clear errors found in this test were corrected afterwards; these last corrections were not tested again.
- **Remaining geocoding limits:** 97 % of the mentions on the maps keep the point of the first stage. For frequent names only example sentences were read. Within one text a name has only one point, even if it is used with two meanings ("San Antonio" in Wikitravel is a port and a street). Across the five repetitions the same name can have two points; it then counts as two places in `kde_map_summary.csv` (3 of the 288 LLM maps). Streets, parks and comunas are represented by a single point, also for some addresses whose house number was not found. Points outside Gran Santiago (`in_santiago` = False) are not on the maps, were hardly checked and can be far off, so do not use them without checking.
- **The coordinates do not affect the Jaccard index and the cosine similarity,** which use only names and texts. Places outside Santiago are included in the Jaccard index. Counting only the places on the maps changes the mean of the repetitions very little (0.380 to 0.373) and the highest value between a configuration and a website (all perspectives together) from 0.18 to 0.21.
- **Extraction is incomplete for long texts.** GPT-5.5 missed some names in the long human texts, so the Jaccard values between LLM and human texts are probably too low.
- **Place names and named entities overlap slightly.** 53 names in the LLM texts, for example "Pablo Neruda" or "Metro Line 1", were extracted as a place in some texts and as a named entity in others.
- **The Reddit sample is small** (0–2 threads per perspective) and does not represent the groups.

**People involved with data collection, processing, analysis and submission:** Linus Lulkiewicz

# DATA-SPECIFIC INFORMATION

All variables are explained in `data/data_dictionary.csv`, all codes and abbreviations in `data/codes_and_labels.csv`.

| File | Rows | Variables | One row is |
|---|---|---|---|
| `data/llm/santiago_llm_descriptions.xlsx` (and `_cleaned`) | 1,440 | 7 | one generated text (5 sheets, one per model, after a sheet `dictionary`; the model is only given as the sheet name) |
| `data/llm/santiago_llm_place_names.csv` | 27,552 | 13 | one place name in one text |
| `data/llm/santiago_llm_named_entities.csv` | 6,769 | 7 | one named entity in one text |
| `data/llm/santiago_llm_token_usage_per_request.csv` | 1,440 | 9 | one request |
| `data/llm/santiago_llm_token_usage_per_configuration.csv` | 18 | 9 | one configuration |
| `data/human/santiago_human_descriptions.xlsx` | 38 | 11 | one source text or Reddit thread |
| `data/human/santiago_human_place_names.csv` | 1,688 | 11 | one place name in one source text |
| `data/human/santiago_human_named_entities.csv` | 882 | 5 | one named entity in one source text |
| `data/human/santiago_reddit_threads.xlsx` | 28 | 10 | one Reddit thread |
| `results/spatial_signature/kde_map_summary.csv` | 321 | 12 | one map (7 Reddit threads without a place in Santiago have no map) |
| `jaccard_all_repetition_pairs.csv` (in `llm/cross_perspective_jaccard_index/`) | 2,880 | 12 | one pair of repetitions |
| `jaccard_human_all_cells.csv` (in `human/`) | 1,056 | 9 | one pair of human sources |
| `jaccard_all_cells.csv` (in `llm_human/jaccard_index/`) | 3,456 | 10 | one cell of the 32 Jaccard heatmaps |

**Missing data codes:** `default` = parameter not sent to the API; empty cell = not available or not defined.

**Texts without names:** 4 LLM texts have no normalised place name and 231 have no named entity. They have no row in the name tables; use the list of texts in `santiago_llm_descriptions.xlsx` if you need all 1,440.

**Two versions of the names:** the columns `place_names` and `named_entities` in the description files contain the names as extracted, including "Santiago" and "Chile". The separate name tables contain the normalised names that were used for the maps and the Jaccard index.

**Token files:** the limit (`max_output_tokens`) applies only to `output_tokens`, that is the answer plus reasoning. `total_tokens` also contains the prompt (`input_tokens`) and is therefore often higher than the limit. Example: 289 input + 500 output = 789 total tokens, with a limit of 500. In 2 of the 1,440 requests (Gemini low and Sonar) the API reported slightly more output tokens than the limit, at most 31 more. Discarded attempts are not included.

**Jaccard values of zero:** a Jaccard index of 0 can mean two things, and the tables keep them apart in the `status` columns:

| Status | Meaning | Value |
|---|---|---|
| `overlap` | at least one shared name | > 0 |
| `no_overlap` | both sets contain names, none is shared | 0 |
| `one_empty`, `llm_empty`, `human_empty` | one set is empty | 0, marked `*` in the figures |
| `both_empty` | both sets are empty | not defined (empty cell, `n/a` or `none` in the figures) |
| `no_human_text` | no human text for this perspective | not defined (empty cell, `n/a`) |

The status is given per pair in `jaccard_all_repetition_pairs.csv` (LLM), `jaccard_human_all_cells.csv` (human) and `jaccard_all_cells.csv` (LLM and human). In the LLM comparison, zeros from pairs with one empty set are included in the mean; this mainly affects named entities (464 of 2,880 pairs). To leave them out, filter by `status_ne`.
