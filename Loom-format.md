# About Loom files
The [Loom format](http://loompy.org/) is a file format developed by the Linnarsson Lab and made specifically to store scRNA-seq data and associated metadata. An [R version](https://satijalab.org/loomr/loomr_tutorial) was also developed by the Satija Lab. Examples present on this page use the Loompy syntax (Python).

# Compatibility requirements
To ensure compatibility with our viewers, Loom files storing datasets must be configured a certain way and contain key elements. We present our requirements below.


```python
# Open and close a Loom file
# Don't forget to close the file connection properly when done

df = loompy.connect(loom_path)
# do something
df.close() 
```

## Global attributes
Global attributes provide information regarding the overall dataset. Mandatory global attributes are:
* `LOOM_SPEC_VERSION` Loom version
* `Species` Dataset species
* `Classes` Coma-separated string of column attributes of interest (will be available as colors in viewer)
* `reductions` JSON of dimensionality reductions (key) and associated coordinate labels (value, list of X and Y labels)
* `most_variable_genes` Coma-separated string of most variable genes for the dataset
* `relevant_genes` Coma-separated string of hand-picked relevant genes

For Spatial Transcriptomics datasets:
* `spatial_img_url` A server path or URL to a slice image
* `spot_diameter_fullres` The spot_diameter_fullres value from the scale_factors JSON file

A global attribute value can be set easily
```python
df.attrs['key'] = 'value'
```
We recommend creating a dictionary that will be used with `loompy.create()`
```python
global_attrs = {
    'Species' : 'Human',
    'LOOM_SPEC_VERSION' : loompy.__version__,
    'Classes' : 'cell_type,cluster,sample',
    'reductions' : {"umap": ["X", "Y"], "tsne": ["X2", "Y2"], "pca": ["XPCA", "YPCA"]}
}
```

## Column attributes
Column attributes store metadata for cells. Each column attribute must be an array with a size matching the number of cells in the dataset. Our requirements are:
* `Sample` An array of cell IDs (barcodes)
* Two column attributes for X and Y coordinates from a dimensionality reduction for visualization purposes, matching the `reductions` global attribute

Users can add any metadata array that they want. A column attribute value can be set easily
```python
df.ca['key'] = my_array
```
We recommend creating a dictionary that will be used with `loompy.create()`. All values must be arrays of matching size
```python
col_attrs = {
    'Sample' = barcodes,
    'X' = X,
    'Y' = Y,
    'cell_types' = celltypes
}
```

## Row attributes
Similar to column attributes. Our requirement is
* `Symbol` Array of gene symbols matching dataset size

Users can add any metadata array that they want. A row attribute value can be set easily
```python
df.ra['key'] = my_array
```
We recommend creating a dictionary that will be used with `loompy.create()`. All values must be arrays of matching size
```python
row_attrs = {
    'Symbol' = symbols,
    'Synonyms' = synonyms,
    'Strand' = strand
}
```

## Expression matrix
An expression matrix is required to create a Loom file. It enables gene querying in the viewer

## Creating Loom
Having created attribute dictionaries individually makes the Loom creation process very easy
```python
loompy.create('my_dataset.loom', M, row_attrs=row_attrs, col_attrs=col_attrs, file_attrs=global_attrs)
```