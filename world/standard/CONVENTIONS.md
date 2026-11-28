# Optional standard-world conventions

These names are suggestions for creators who want their libraries to work
together. They are not reserved, required, or given special behavior by Python.

| Name | Suggested meaning |
| --- | --- |
| gold | Counted currency |
| silver | Counted currency |
| golden_key | Counted key for the standard door |
| hp | Integer property representing health, if the world chooses |
| opened | Boolean property for a container |

A world can use petals, oxygen, reputation, or anything else instead.
No automatic damage, death, exchange rate, scoring or inventory rules are
attached to these names. Authors define their behavior through configuration
and scripts. Libraries should document their expected resource names and units.
