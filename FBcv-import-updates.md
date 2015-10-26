
A [Jenkins job](https://heidi.gen.cam.ac.uk:8443/view/GitHub/job/FBcv_GH_GO_update/) updates the GO imports into FBcv in the trunk once a week. 
To update GO in the trunk, simply save the file fbcv_go_import.owl produced by this job, over the current one in the trunk/ontologies/imports.

## Technical details:

[FBcv GO import update](https://raw.githubusercontent.com/FlyBase/flybase-controlled-vocabulary/master/src/trunk/tools/fbcv_GO_update.sh) uses OORT to update all terms used in axioms on FBcv terms and pull terms and relationships on all paths to root for these terms.