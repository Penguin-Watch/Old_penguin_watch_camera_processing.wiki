##Pre Zooniverse processing workflow

1) rename images with camera ID

2) resizing to 1000 x 750

3) extract metadata using exif tool - create .csv with metadata

4) create time lapse - use NOON images from each day and create movie 

5) submit to zooniverse

####NOTE: should have renamed images, zooniverse images, and csv files

##Post Zooniverse processing workflow

1) zooniverse out consensus data

2) grep one site at a time

3) calculate NND to determine correct time to look at nests

4) subset point of interest to just that specified in Step 3

5) orthorectify image (with scalar)

6) density threshold

7) filter for points only in high density areas

8) click tool - human specifies nest with high density clicks overlaid on image

9) run tesselation on nests specified in Step 7

10) create time series for each nest using consensus data


####NOTE: 3 free parameters

- the 'obliquen-ess' of the camera
- density threshold
- number of nests



####For METHODS paper:

- as above, but use k-means instead of Step 8