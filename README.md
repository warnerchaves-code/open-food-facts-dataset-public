# Open Food Facts Vector Dataset

Pre-processed dataset for the Pluralsight course **"Purpose-Built Vector Databases"**.

## Download

Download the dataset from the [Releases page](https://github.com/warnerchaves-code/open-food-facts-dataset-public/releases).

```python
# In Google Colab or Jupyter
import urllib.request
import tarfile

DATASET_URL = "https://github.com/warnerchaves-code/open-food-facts-dataset-public/releases/download/v1.0/vector_course_pack_off25k_v1.tar"

urllib.request.urlretrieve(DATASET_URL, "dataset.tar")
with tarfile.open("dataset.tar", "r") as tar:
    tar.extractall(".")
```

## Contents

```
vector_course_pack_off25k_v1/
├── images/                    # 25,000 product images (corpus)
├── queries/                   # 470 query images (holdout)
├── embeddings_corpus.npy      # (25000, 512) float32, L2-normalized
├── embeddings_queries.npy     # (470, 512) float32, L2-normalized
├── metadata_corpus.parquet    # Product metadata
├── metadata_queries.parquet   # Query metadata
├── ground_truth.parquet       # Exact top-10 neighbors for recall
├── ids_corpus.npy             # Product IDs (barcodes)
├── ids_queries.npy            # Query IDs (barcodes)
├── query_sets/                # Curated query lists
│   ├── easy_50.txt
│   ├── hard_50.txt
│   └── filtered_50.txt
├── build_info.json
└── checksums.sha256
```

## Metadata Schema

| Field | Type | Description |
|-------|------|-------------|
| id | string | Product barcode |
| image_relpath | string | Path to image file |
| brand | string | Product brand |
| category | string | One of 11 categories |
| country | string | Primary country |
| labels | string | Pipe-delimited labels (e.g., "organic\|vegan") |

## Categories

- bakery, beverages, breakfast_cereal, chocolate_candy, coffee_tea
- dairy, frozen, produce, ready_meals, sauces_condiments, snacks

## Embeddings

- Model: OpenCLIP ViT-B/32 (laion2b_s34b_b79k)
- Dimensions: 512
- Normalized: L2

## License

Dataset derived from [Open Food Facts](https://world.openfoodfacts.org/) under the Open Database License (ODbL).
