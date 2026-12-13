Data includes three folders:
 
1) processed: This contains the data needed to create the COCO format annotation training data. 
2) tiled_raster: This contains the 504 tiles that the original raster that covered the whole AOI was split into,
		 These tiles are neccessary to run the inference and also to later recreate the origianl RGB raster if you want to visualize the resutls.
3) final_tile_predicitons: These are the predicitve tiles the model creates after inference. They are needed to extract the results. 