# QuPath_to_LMD
Galaxy workflow for converting QuPath annotations into laser microdissection coordinates from Zeiss devices. 

## Overview  
This repository provides a Galaxy workflow to connect [QuPath](https://qupath.github.io/) (for digital pathology annotation) with laser microdissection (LMD) systems from Zeiss.  

## Full Workflow  
The diagram below shows the overall experimental workflow:  

![Wet-lab + Computational Workflow](Overview_Workflow_QuPath_LCM.png)  

The tissue is cut into a 5-10µm section and mounted onto PEN glass slides. Staining with hematoxylin or hematoxylin and eosin. Scanning of stained slide with a high resolution (at least 20x) slide scanner. The resulting image is loaded into QuPath. Regions of interest are annotated manually with any QuPath tool or using QuPath machine learning based (semi-)automatic methods. Generate a tissue microarray (TMA) grid and manually adjust the size and position of each core in order to group regions of interest that should be collected in the same reaction tube. Export the QuPath annotations in GeoJSON format using the provided Groovy script (`export_qupath_annotations_to_geojson.groovy`). Use the point annotation option to define at least 3 reference points (teachmarks), those can be small well-visible morphological structures, ideally spanning the entire area with annotations. Export the reference points as tsv file using `save all` option in the point menu. Insert the stained slide into the LMD device and find the same teachmarks, mark them in the same order as in QuPath with the point tool. Export the LMD reference points using `File-export elements-save`. The Galaxy workflow uses the two files with reference point coordinates to calculate the coordinate system transformation and applies it to the QuPath annotations and then exports the LMD coordinates in a txt file, which can directly be loaded into Zeiss LMD devices and used for microdissection. 

## Galaxy Workflow  
The individual steps of the Galaxy workflow are illustrated here:  

![Galaxy Workflow Steps](Overview_Galaxy_Workflow.png)  

- The workflow file (`Galaxy-Workflow-QuPath_annotation_transfer_to_Zeiss_LMD_systems.ga`) is included in this repository and can be uploaded into any Galaxy instance.
- For convenience, you can also access it directly via this [Galaxy Workflow link](https://usegalaxy.eu/u/melanie-gruening/w/qupath-annotation-transfer-to-zeiss-lmd-systems).  

### Running the Workflow  
1. Log in to your Galaxy instance.  
   - Don’t have one? You can [register for free at usegalaxy.eu](https://usegalaxy.eu).  
2. Import the workflow:  
   - Either upload the `QuPath_to_LCM_Galaxy_Workflow.ga` file from this repository.  
   - Or import it directly using the shared Galaxy link above.  
3. Inputs for the workflow:
  - reference point coordinates from QuPath (tsv file exported via the point annotation menu)
  - reference point coordinates from LCM device (txt file exported in LCM software)
  - QuPath annotations as GeoJSON files (the workflow needs them in a Galaxy collection list, even when there is only a single GeoJSON file)
5. Run the workflow to generate a text file containing the annotations as txt file, that can directly be uploaded into Zeiss PALM RoboSoftware. An additional scatterplot showing the coordinates of the annotations is generated for visual control. 

### Proteomic data analysis
Python code for proteomic data analysis of ccRCC, including the computational environment and package requirements are available as `QuPath_LMD.ipynb` and `environment.yml`.

## Citation  
If you use this workflow in your research, please cite this repository, a preprint manuscript will follow soon. 
