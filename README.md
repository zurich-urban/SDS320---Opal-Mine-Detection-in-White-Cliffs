# Opal Mine Detection in White Cliffs, Australia

---
## Short summary

This project attempts to estimate the number and rough location of opal mines in the opal fields outside the town of White Cliffs, New South Wales, Australia. 

It does this by using georeferenced aerial imagery of the area as input for a GeoAI Object Detection Model. 

The model output is later evaluated for accuracy and used for estimating the number of opal mines. 

---
## Research question

This project aims to answer two research questions:
1.	How accurately can a GeoAI Object Detection Model recognize opal mines in White Cliffs opal fields, using historic aerial imagery as both training and inference data?
2.	How many opal mines exist approximately in the area?
---
## Data sources

The raw data comes from the New South Wales Spatial Services, which provide historical aerial imagery via their Historical Imagery platform. 

From the 12 - 13/04/2005 aerial photography captured a number of RGB film images of White Cliffs and the surroundings, at a scale of 1:16 000 and an approximate resolution of 0.6m/pixel. 

Two images were selected as data for the project, covering an area of around 22 km2. The images are available as JPGs here:

New South Wales Spatial Services – Department of Customer Service (pub) (2005) [1]: Historic Aerial Photos: WHITE CLIFFS. Image Tile: 4906_12_059. 13/04/2005. Sheetname – WHITE CLIFFS, sheetnum – 7536, film – 4906, run – 12, frame – 59. Available at (as of 10.12.2026): https://portal.spatial.nsw.gov.au/client/services?id=f7c215b873864d44bccddda8075238cb

New South Wales Spatial Services – Department of Customer Service (pub) (2005) [2]:  Historic Aerial Photos: WHITE CLIFFS. Image Tile: 4906_12_057. 13/04/2005. Sheetname – WHITE CLIFFS, sheetnum – 7536, film – 4906, run – 12, frame – 57. Available at (as of 10.12.2026): https://portal.spatial.nsw.gov.au/client/services?id=f7c215b873864d44bccddda8075238cb

---
## Methods

The raw data was manually georeferenced in QGIS and then merged into a raster covering the whole AOI. 

From this raster a training area was extracted with which annotated training data in a COCO format was created. 

This training data was used to train a multi-class fasterrcnn_resnet50_fpn_v2 Object Detection model using the GeoAI python suite.

This model is suited for this task, because it has high accuracy when detecting small object like opal mines. 

The raster was then split into 504 smaller tiles. These tiles were then fed into the trained model in order to infer opal mine objects in the AOI.

For each a tile a predictive tile was generated. In post-processing the predictive tiles were merged back together into a predictive raster that covers the whole AOI.

From this predictive raster the bounding boxes for each detected opal mine in the opal fields were extracted, and then their accuracy evaluated. 

---
## Repository structure

This repository has four major folders:

1)	Data has all the data needed to: create the COCO training data, run inference, post-process and evaluate the results
2)	Models contains the training data as well as the training history, class summary and training summary of the multi-class model used in the project. The model itself is not present because its file size is too large to upload but it can be recreated with the Notebook.
3)	Notebooks contains “project_wprkflow.ipynb” a JuptyerNotebook. It documents the entire project and enables you to reproduce all needed files and results.
4)	Results contains files necessary for post-processing and extraction of the opal mine bounding boxes. It is also the folder where the recreated RGB raster and predictive raster that cover the whole AOI are saved. They are not present by default, because their file sizes are too large. 
---
## How to run

In order to run the notebook included in this project you will need (on Windows OS) to:
1) Install VSCODE
2) Install miniconda.
3) Open a terminal in the folder, where the course environment.yml file is saved.
4) Then create the environment: “conda env create -f environment.yml”
5) This creates an environment called sds320
6) Activate it with: conda activate sds320
7) Your terminal prompt should now include: (sds320)
8) This means that Python commands run from this terminal use the SDS320 environment.
9) To deactivate the environment later, use: conda deactivate
10) Then open project_wprkflow.ipynb and chose the sds320 kernel

This project includes only one Jupyter Notebook: project_wprkflow.ipynb. 

This Notebook contains all code necessary to replicate the train the model, run inference, complete post-processing and evaluate the results. 

---
## Results

The model achieved high accuracy in recognizing opal mines, at least in the opal fields, with a Precision of 85.12% and Recall of 83.78%. 

Using these statistics an estimate of 19 761 opal mines was calculated as being present in the opal fields. 

This is only an estimate at a particular point in time and doesn’t represent the true number of mines present. 

Instead, it provides a lower boundary for the number of mines and can be a starting point for future works

---
## Limitations

Attempting to load the entire AOI raster into the model for inference was not possible, due to a lack of RAM. 

Instead, the raster was split into 504 tiles each of which was fed into the model for inference, reducing the RAM load. 

There is no official ground truth data for the number and location of opal mines in White Cliffs, evaluation of the results was done manually by counting True Positives, False Positives and False Negatives in a randomly selected tile of the opal fields. 

Evaluating the entirety of the opal fields was not possible due to the size of the area. 

Originally, single-class models that only detected mines were deployed, which often failed to distinguish mines and structures/vegetation. 

To solve this issue, multi-class models were adopted, which improved mine detection by filtering out the other classes. 

The final model is better at separating mines and vegetation than prior ones, but still struggles at identifying structures.

---
## AI use

I used the Open AI ChatGPT (GPT-6 Luna) large language model as a tool during the preparation of this project to assist in debugging code and researching Python error messages as well as Jupyter-Kernel crash error messages. 

All AI-assisted content was reviewed, edited and validated by me. Apart from the uses listed above, no AI tools were used in the preparation of this submission.

---
## Licence and citation

This project is licensed under CC BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/).

You are free to:
1.	Share — copy and redistribute the material in any medium or format 
2.	Adapt — remix, transform, and build upon the material 
3.	The licensor cannot revoke these freedoms as long as you follow the license terms. 

Under the following terms:
1.	Attribution — You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use. 
2.	NonCommercial — You may not use the material for commercial purposes. 
3.	ShareAlike — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original. 
4.	No additional restrictions — You may not apply legal terms or technological measures that legally restrict others from doing anything the license permits. 

