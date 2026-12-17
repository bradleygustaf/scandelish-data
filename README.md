# Scandelish product data

Scandelish uses these SQLite databases to look up US groceries by barcode, even when the phone is offline.

[Browse releases and download the packs](https://github.com/bradleygustaf/scandelish-data/releases)

## Choose a pack

Each release includes two gzip-compressed files. Choose one, decompress it, then open the resulting file with SQLite.

| File | Coverage |
| --- | --- |
| `us-products-trimmed.sqlite.gz` | The default pack, limited to products with at least one recorded scan in Open Food Facts |
| `us-products.sqlite.gz` | The full pack, including products without recorded scans |

The full pack includes every product in the trimmed pack. Earlier releases remain available at the same link.

## What changed from Open Food Facts

Scandelish selects products listed for sale in the United States that have a usable name. It keeps barcodes, names, brands, category references, serving information and nutrient values where available. It stores category tags once and adds ingredient labels to help match groceries to recipes. Photos are excluded.

| Table | Contents |
| --- | --- |
| `product` | Product details keyed by barcode (`code`). Keep barcodes as text to preserve leading zeros. |
| `category` | Category IDs and their Open Food Facts tags |
| `product_ingredient` | Ingredient decisions keyed by `code`. A row can record a decision without assigning an ingredient. Products without a decision have no row. |
| `meta` | Source export, product count, nutrient order and license information |

Open Food Facts contributors provide the product information. Scandelish uses AI and human review to help label ingredients. Both the source data and the labels can contain mistakes. An ingredient label describes a product for recipe matching. It is not a list of ingredients or allergens.

## Attribution and license

Contains information from [Open Food Facts](https://world.openfoodfacts.org/), which is made available here under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/).

Both databases, including the added labels, are available under the [Open Database License 1.0](LICENSE). Individual contents are available under the [Database Contents License 1.0](LICENSE-CONTENTS) ([official text](https://opendatacommons.org/licenses/dbcl/1-0/)).

Open Food Facts does not endorse Scandelish. The data is provided as is, without warranty.
