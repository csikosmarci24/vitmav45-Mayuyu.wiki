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
- *logP*: the predicted partition coefficient
- *logS*: the predicted solubility of the molecule
- *psa*: a descriptor, based on the polarized atoms of the molecule, that allows estimation of transport properties and of the passive molecular transport through membranes of the drug
- *refractivity*: the predicted molar refractivity of the molecule, which is strongly related to the volume of the molecules and to London dispersive forces that play crucial part in drug-receptor interactions
- *polarizability*: the predicted relative tendency of the electron cloud (charge distribution) of the molecule to be distorted by an external electric field
- *pKa (strongest acidic)*: the strongest acidic pka value of the molecule
- *pKa (strongest basic)*: the strongest basic pka value of the molecule
- *Number of Rings*: a calculation of the number of rings in the molecule


# Fields used for training
## Categorical fields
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
This field is very tricky to interpret, as there are ~6500 different values in the dataset. However, some values are very similar to each other, like `Antibodies`, `Antibodies, Monoclonal` and `Antibodies, Monoclonal, Humanized`. At first, we chose to ignore this field in the dataset, because it is very challenging to extract meaningful information out of these categories (doing so would involve understanding these categories. For example, is `Antibodies, Monoclonal` a subcategory of `Antibodies`, or `Monoclonal` is a different category).
### Inchi and Inchikey
We don't think that these values contain valuable information for the model.
### Description
Textual description of the drug is not a valuable information for the model.
### Aliases
We don't plan on using this field for training.

## Numerical fields
We chose to use the fields logP, logS, psa, refractivity, polarizability, pKa_acidic, pKa_basic and num_rings as numerical fields for training. However, a considerable amount of data was missing from these values (for example only 9500 entries contained pKa values, out of the 14594 samples). To solve this problem, we looked for missing data imputation methods.

# Missing data imputation
For missing data imputation, we used the GAIN algorithm, as described [here](http://proceedings.mlr.press/v80/yoon18a/yoon18a.pdf). This method uses the well-known GAN (Generative Adversarial Nets) framework. We examined the implementation of the algorithm on the UCI letter dataset [here](https://github.com/jsyoon0823/GAIN), and adapted it to work on our missing numerical data. 