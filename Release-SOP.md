
Releases take advantage of the [Flybase Ontologies Jenkins server](https://heidi.gen.cam.ac.uk:8443/).

## Preparing for a release

Note - releases are always made from the trunk and use the relevant Jenkins job (fbcv\_Jenkins\_trunk).

There are two separate -edit files which make up FBcv: dpo-edit.owl and fbcv-edit.obo.

 
Prior to making a release:
 
1. [Update external ontologies](https://github.com/mmc46/flybase-controlled-vocabulary/wiki/FBcv-import-updates).
2. Fix anything causing Jenkins to fail, with corrections done in dpo-edit.owl or fbcv-edit.obo.  The cause of a build failure should be apparent from the very chatty console output of the build.
   i. Work through all name and ID changes described in obo\_track\_out.txt. (Note, dropped IDs will cause a build fail with error "Dropped IDs!")
   ii. Are there any name obsolete terms for which no replacement has been suggested?  - Please fix __ALL__ of these
   iii. Are there any name changes not retained as synonyms?  If so - are they justified in that keeping them would cause confusion (this should be rare!).
3. Fix __all__ problems listed in chado\_load\_checks\_out.txt
4. Check the -simple.obo for changes to the ontology since the last update using Emacs (Tools>Compare>Two files) 
   Compare to the current one in trunk/fbcv-simple.obo, going through every change.
5. [Spell check](https://github.com/mmc46/flybase-controlled-vocabulary/wiki/Spell-check)
6. Manually edit the OBO file to update the header:
     i. data-version should be changed to the current date as YYYY-MM-DD.  If there are 2 releases in a day, append an 'a' to this, a 'b' if there are 3 etc.
     ii. Update the remark text to include the data-versions and date-stamps of external ontologies whose terms have been imported.
     iv. Check that the -simple.obo file from the build loads OK in OBO-Edit (This really shouldn't be necessary!  But provides a final paranoid check.)
  
## Making a release
  
__Note - running this requires ssh access to Jenkins CI server.__

Checkout or update the repo:

svn checkout --username=blah svn+ssh://djs93@svn.code.sf.net/p/fbcv/code-0/ fbcv


Notes:

 1. naming the repo fbcv is critical here!
 2. At the time of writing, it was important to use the svn protocol for checkout as a sourceforge bug was intermittently screwing up combined commit of large numbers of files when using https.
 

Navigate to folder 

and run 

    tools/release_and_checking_scripts/releases/onto_release.pl fbcv $FBCV_OORT
    
fbcv is the ontology name; $FBCV\_OORT is the path to the oort directory in the _workspace_ of the  FBbt\_SF\_trunk build on Jenkins.  (These should be stored as environmental variables in the account on the Jenkins server used for running releases.

If everything has run without warnings, run an svn commit manually.

That's it!  

Please note, onto\_release.pl performs quite a few final checks: 

 1. it won't run if oort has failed, if it has not produced a -simple.obo file, or the data-version tag value does not follow the standard described above.
 2. It won't run if oort and releases folders do not match files on a whitelist:

src/trunk/tools/fbcv_release_files_whitelist

All files on this whitelist must be present in the oort folder.
The releases folder must only contain files from the whitelist, and all whitelist files must be present in the releases folder and under version control.