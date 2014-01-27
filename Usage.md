# How-to use and run Pat

Once Pat has been setup, following the instructions [here](https://github.com/IPNL-CMS/PatTopProduction), you can start using the tool as indicated below.

## Specify the datasets you want to run on

```bash
src> cd PatTopProduction/configs
```
First create a JSON file containing the list of the datasets you want to run on and the corresponding working directory for crab:

**For MC:**
```json
{
    "/myDataset1": "myWorkingDirName1", 
    "/myDataset2": "myWorkingDirName2"
}
```

**For data:**
You also have to specify the [globalTag](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideFrontierConditions) and the [run range](https://twiki.cern.ch/twiki/bin/view/CMS/PdmV2012Analysis):
```json
{
  "/myDataset1": {
    "name": "myWorkingDirName1",
    "global_tag": "myGlobalTag1",
    "run_range": [low1, up1]
  },
  "/myDataset2": {
    "name": "myWorkingDirName2",
    "global_tag": "myGlobalTag2",
    "run_range": [low2, up2]
  },
}
```

## Run your code with crab

```bash
configs> cd ..
```

Create your crab configuration files `.cfg` and submit your jobs by running the following command:

**for MC:**
```
./createAndRunMCCrab.py /configs/myMCJSONFile.json --run
```

**for data:**
```
./createAndRunDataCrab.py /configs/myDataJSONFile.json --run
```
