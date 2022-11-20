# Dataset
We used the provided DrugBank dataset for adding features to the graphs nodes. This dataset contains the following fields:

- *drugbank_id*: id for the drug
- *name*: the name of the drug
- *type*: either biotech or small molecule
- *groups*: the group that the drug is in. There are 47 different groups in the dataset
- *atc_codes*: Anatomical Therapeutic Chemical codes. This code can be broken down, as seen later.
- *categories*: The categories that the drug is in.
- *inchi*: The International Chemical Identifier is a textual identifier for chemical substances, designed to provide a standard way to encode molecular information and to facilitate the search for such information in databases and on the web
- *inchikey*: inchi key
- *description*: textual description of the drug.
- *aliases*: aliases to the drug.


# Fields used for training
### Drugbank id
Ids are usually worthless for training models, so we ignore this field.
### Name
The name field doesn't contain any valuable information to us, so we ignore this field.
### Type
The drug's type can provide valuable information, so we use this value for training. We transformed the string values to integers (biotech → 0, small molecule → 1), so the model can interpret them.
### Groups
We use this information for training, after transforming the string values to integers.
### ATC codes
As [described by WHO](https://www.who.int/tools/atc-ddd-toolkit/atc-classification), this code is a concatenation of 5 different codes. We split the code into its components, and transform them to integers. We then use the 5 codes during training.
### Categories
This field is very tricky to interpret, as there are ~6500 different values in the dataset. However, some values are very similar to each other, like `Antibodies`, `Antibodies, Monoclonal` and `Antibodies, Monoclonal, Humanized`. At first, we chose to ignore this field in the dataset, because it is very challenging to extract meaningful information out of these categories (doing so would involve understanding these categories. For example, is `Antibodies, Monoclonal` a subcategory of `Antibodies`, or `Monoclonal` is a different category). In future development, we plan to utilize this field as well!
### Inchi and Inchikey
We don't think that these values contain valuable information for the model.
### Description
Textual description of the drug is not a valuable information for the model.
### Aliases
We don't plan on using this field for training.