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
```bash
PatTopProduction> ./createAndRunMCCrab.py /configs/myMCJSONFile.json --run
```

**for data:**
```bash
PatTopProduction> ./createAndRunDataCrab.py /configs/myDataJSONFile.json --run
```

## Once your crab jobs are done

First, retrieve your jobs:
```bash
PatTopProduction> crab -get -c myWorkingDir
```


Then, publish your datasets:
```bash
PatTopProduction> crab -publish -c myWorkingDir
```

### Especially for MC

You can compute the real number of processed events (which can be different from the number of generated AOD events or the number of events at the end of Pat obtained by the `crab -publish` command) using the following command:
```bash
PatTopProduction> curl -o crabNumberOfProcessedEvents.py https://raw.github.com/blinkseb/cms-utilities/master/crabNumberOfProcessedEvents.py
PatTopProduction> crabNumberOfProcessedEvents.py myWorkingDir
```


### Especially for data

**Luminosity**

You can compute the equivalent luminosity following these [instructions](https://twiki.cern.ch/twiki/bin/viewauth/CMS/LumiCalc). First, you have to generate your `/res/lumiSummary.json` file:
```bash
PatTopProduction> crab -report -c myWorkingDir
```
Then compute the luminosity:
```bash
PatTopProduction> pixelLumiCalc.py -i /<path>/myWorkingDir/res/lumiSummary.json overview
```


***

**Remark**:

Finally, you can merge all the `json` files thus obtained using the `mergeJSON.py` script:

_Usage: mergeJSON.py alpha1.json [alpha2.json:142300-145900]_

_Options:_

_-h, --help show this help message and exit_

_--output=OUTPUT Save output to file OUTPUT_

For example: 
```bash
PatTopProduction> mergedJSON.py myWorkingDir1/res/lumiSummary.json myWorkingDir2/res/lumiSummary.json
```

You can then use the merged json file to compute the prescale factor of a given HLT trigger. For example, if you are interested in HLT_PFJet200 trigger, execute this command:
```bash
PatTopProduction> pixelLumiCalc.py recorded -i mergedLumiSummaryData.json --hltpath "HLT_PFJet200_*"
```

***

**Pileup profile**

You can get the pileup profile from the data PAttuples as follows:
```bash
PatTopProduction> curl -O https://cms-service-dqm.web.cern.ch/cms-service-dqm/CAF/certification/Collisions12/8TeV/PileUp/pileup_latest.txt  
PatTopProduction> pileupCalc.py -i myWorkingDir1/res/lumiSummary.json --inputLumiJSON pileup_latest.txt --calcMode true --minBiasXsec 69400 --maxPileupBin 80 --numPileupBins 80 MyDataPileupHistogram_1.root
```
If you have several datasets, repeat the command for the over working directories and merge all the final histogramms:
```bash
PatTopProduction> hadd MyFinalDataPileupHistogram MyDataPileupHistogram_1.root MyDataPileupHistogram_2.root
```
