# Summary
The [multi-view mapping toolkit](https://github.com/open-forest-observatory/multiview-mapping-toolkit) (MVMT) is used for making predictions about a landscape using multi-view drone data along with field reference surveys. 

# Workflow
The common workflow I've used is as follows.

## Photogrammetry
MVMT requires that the drone survey data is pre-processed using photogrammetry. This processing can be done graphically using `Agisoft Metashape` or can be scripted with [automate-metashape](https://github.com/open-forest-observatory/automate-metashape). For tasks using the raw images, the camera poses and mesh must be provided. A DTM is optional, but helpful in many applications for identifying the ground points. For the workflows using the orthomosaic, it is the only product that is required. 

## Standardizing field reference data
MVMT expects that the field reference data will be standardized before it can be used. Currently, this means that the data should be in a geospatial format that can be read by `geopandas`, has a `Polygon/MultiPolygon` geometry, and a has single column that contains the label you want to predict. For example, in a species classification problem, the user could provide a file with one `MultiPolygon` per species, with a column called `species` identifying what species each region corresponds to. Alternatively, they could provide `Polygon` data per tree, with one entry per tree, and a column called `species` identifying what species each tree is. 

Standardizing the field reference data can take many forms, but it problem-specific and can usually be accomplished with standard geospatial tools, either graphical ones such as `QGIS` or scripts relying on libraries such `geopandas`. Precise geo-referencing relative to the photogrammetry products is critical, and this may required manual alignment using a graphical tool or scripted corrections based on RTK measurements. The format of the data may not exactly match the required specification. For example, `Point` data with an associated `radius` should be transformed into a `Polygon`-typed circle. Often the label you want to classify is not directly present in the raw field reference data. For example, if you want to both classify species and whether it is alive or dead, you may have to concatenate the information from the two columns to provide a unique label for each situation. Alternatively, you may want to merge labels before prediction, drop a subset of them, or override some labels using another column. All of these operations are easy to do using `geopandas`, and presumably possible in other tools.

## Creating training data
MVMT can process the data from the first two steps and produce a folder of labels that can be used for training. These workflows are implemented in [`render_mesh.py`](https://github.com/open-forest-observatory/multiview-mapping-toolkit/blob/main/multiview_mapping_toolkit/entrypoints/render_mesh.py) and [`render_labels.ipynb`](https://github.com/open-forest-observatory/multiview-mapping-toolkit/blob/main/examples/render_labels.ipynb) for the image-based workflows and [`orthomosaic_predictions.py`](https://github.com/open-forest-observatory/multiview-mapping-toolkit/blob/main/multiview_mapping_toolkit/entrypoints/orthomosaic_predictions.py) for orthomosiacs.

