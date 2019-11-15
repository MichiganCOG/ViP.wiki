## Add a New Dataset

To add a new dataset:
1. Convert annotation data to our JSON format
	* The JSON skeleton templates can be found [here](https://github.com/MichiganCOG/ViP/tree/master/datasets/templates)
	* Existing scripts for datasets can be found [here](https://github.com/MichiganCOG/ViP/tree/master/datasets/scripts)
2. Create a dataset class in `ViP/datasets/custom_dataset_name.py`.
	* Inherit `DetectionDataset` or `RecognitionDataset` from `ViP/abstract_dataset.py`
	* Complete `__init__` and `__getitem__` functions
	* Example skeleton dataset can be found [here](https://github.com/MichiganCOG/ViP/blob/master/datasets/templates/dataset_template.py)