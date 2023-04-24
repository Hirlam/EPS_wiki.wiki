The basic steps to setup and run an experiment on Atos is described in the Harmonie documentation under [RunningHarmonieOnAtos](https://hirlam.github.io/HarmonieSystemDocumentation/dev/System/ECMWF/RunningHarmonieOnAtos/). As there we will not maintain a common local version of the EPS branch on Atos you need to clone a copy of the repositry yourself. Either follow the option 2 in the documentation above or do 

```
mkdir -p $PERM/git && cd $PERM/git
git clone -b dev-CY46h1_eps git@github.com:Hirlam/Harmonie.git  dev-CY46h1_eps
```
and follow the instructions under option 1 and use the path to your local clone of the repository