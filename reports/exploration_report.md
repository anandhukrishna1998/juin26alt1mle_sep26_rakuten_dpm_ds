# Data exploration report: Rakuten product classification

## Goal

Predict the category of a product from its title, description and image. This helps search and recommendations.

## Data

- Source: [Rakuten challenge](https://challengedata.ens.fr/challenges/35)
- Train: 84,916 products, 27 categories. Test: 13,812 products.
- 35% have no description. 47% of products have HTML in the description.
- 35 identical texts have different categories.

## Figures

### 1. Category distribution

![Category distribution](figures/01_category_distribution.png)

**Finding:** Very uneven. The largest category has 13 times more products than the smallest.

**Test:** Chi-square, p < 0.001.

**Business view:** Small categories may be missed. Use class weights and check F1 per category.

### 2. Missing descriptions

![Missing descriptions](figures/02_missing_descriptions.png)

**Finding:** 35% have no description. It ranges from 0% to 97% by category.

**Test:** Chi-square, Cramér's V = 0.72 (strong).

**Business view:** The model must work with a title only.

### 3. Text length

![Text length](figures/03_text_length.png)

**Finding:** Median length goes from 8 to 322 words.

**Test:** Kruskal-Wallis, epsilon² = 0.41 (strong).

**Business view:** Cut long texts. Images can help when text is short.

### 4. Languages

![Languages](figures/04_languages.png)

**Finding:** About 76% French, 14% English, 4% German (6,000 products).

**Test:** Chi-square, Cramér's V = 0.27 (medium).

**Business view:** Try a multilingual model.

### 5. Category similarity

![Category similarity](figures/05_category_similarity.png)

**Finding:** Some categories use similar words, such as indoor and garden furniture.

**Test:** 69% of products are closest to their own category. Wilcoxon, p < 0.001.

**Business view:** These pairs may be confused.

### 6. Image content

![Image content](figures/06_image_content.png)

**Finding:** A third of sampled images are more than half white border.

**Test:** Kruskal-Wallis, epsilon² = 0.15 (medium).

**Business view:** Try cropping the borders.

## Next steps (pre-processing)

1. Remove HTML.
2. Join title and description.
3. Check duplicates.
4. Split train and validation by category.
5. Test image cropping.

## Example images

![Example images](figures/00_example_images.png)

| Code | Name |
|---|---|
| 10 | Used books |
| 40 | Video games |
| 50 | Gaming accessories |
| 60 | Game consoles |
| 1140 | Figurines and merchandise |
| 1160 | Trading cards |
| 1180 | Miniatures and role-playing games |
| 1280 | Children's toys |
| 1281 | Board and educational games |
| 1300 | Models and drones |
| 1301 | Baby socks and indoor games |
| 1302 | Outdoor games and sport |
| 1320 | Baby care |
| 1560 | Furniture and bedding |
| 1920 | Home textiles |
| 1940 | Food |
| 2060 | Decoration |
| 2220 | Pet supplies |
| 2280 | Magazines and newspapers |
| 2403 | Books and comics bundles |
| 2462 | Used game bundles |
| 2522 | Stationery |
| 2582 | Garden furniture and equipment |
| 2583 | Pool and spa |
| 2585 | Tools and DIY |
| 2705 | Books |
| 2905 | Downloadable PC games |
