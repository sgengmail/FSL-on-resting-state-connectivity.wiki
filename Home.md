# Workflow of analysis
## Preprocessing
### structual T1
1.luanch freesurfer and do MRI_convert from nii.gz to nii multifiles
> > for f in .nii.gz; do mri_convert $f.nii; done

2.skullstripping removing non-brain tissues will improve normalization and segmentation 
3.fieldmap processing
#!/bin/bash


