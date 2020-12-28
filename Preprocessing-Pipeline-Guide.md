# ECCO-ACCESS Pre-processing Pipeline Guide
Table of Contents
  - [Initial Steps](#initial-steps)
    - [Solr](#solr)
    - [Required Packages](#required-packages)
    - [Repository](#repository)
  - [Running Pipeline](#running-pipeline)
    - [Pipeline Arguments](#pipeline-arguments)
    - [Pipeline Prompts](#pipeline-prompts)
    - [Options](#options)
<hr>

##  Initial Steps

###  Solr 

*   Solr Download and Setup
    *   [Download](https://lucene.apache.org/solr/downloads.html) and [install](https://lucene.apache.org/solr/guide/8_5/installing-solr.html#installing-solr) Solr from Apache 
*   Start Solr and create a collection named **ecco_datasets**:
    *   Start Solr:
        * `bin/solr start`
    *   Create a collection called ecco_datasets:
        * `bin/solr create -c ecco_datasets`
*   More Information
    *   To view more information on how to use Solr, see the “ECCO Access Documentation” document.


### Required Packages

<table>
  <tr>
   <td>
<strong>python </strong>(v3.7.7)
   </td>
   <td><strong>numpy </strong>(v1.18.1)
   </td>
   <td><strong>pyyaml </strong>(v5.3.1)
   </td>
   <td><strong>netcdf4 </strong>(v1.5.3)
   </td>
  </tr>
  <tr>
   <td><strong>python-dateutil</strong> (v2.8.1)
   </td>
   <td><strong>requests </strong>(v2.23.0)
   </td>
   <td><strong>xarray </strong>(v0.16.2)
   </td>
   <td>
<strong>pyresample </strong>(v1.15.0)
   </td>
  </tr>
</table>

*   You can also run the below command to use the provided **package.yaml** file in ECCO-ACCESS/ecco-pipeline/src/tools/ to automatically create a conda environment with the necessary packages and versions.
    *   `conda env create -f ecco-pipeline/src/tools/package.yaml -n ecco_pipeline_env`

### Repository

*   Clone the [ECCO-ACCESS repo](https://github.com/ECCO-GROUP/ECCO-ACCESS) in order to run the pipeline.

## Running Pipeline

- Run **run_pipeline.py** in ECCO-ACCESS/ecco-pipeline/src/tools/

- Following sections will guide you through the pipeline arguments and prompts.


### Pipeline Arguments

*   “--grids_to_solr”
    *   Runs the “grids_to_solr.py” script to update Solr with the grids listed in “grids_config.yaml” and available in the grids folder.
    *   Default is set to False
*   “--output_dir”
    *   Allows the user to choose the output directory via a prompt
    *   Default output directory is set to the “output_dir” variable defined at the top of the “run_pipeline.py” script.
    *   If the “output_dir” variable is blank and this argument is NOT given, the prompt will ask the user for a valid directory.
    *   See the section “output_dir” section under “Pipeline Prompts” for more information.
*   “--add_dataset”
    *   Allows the user to add a new dataset
        *   This creates the dataset directory and configuration files ready to be updated with the necessary information.
    *   User is prompted for the following information
        *   “ds_name” -- Used for the name of the folder and dataset in Solr
        *   “Harvester type” -- Used to generate the proper harvesting configuration file
    *   See the section “add_dataset” section under “Pipeline Prompts” for more information.
*   “--single_processing”
    *   Turns off the use of multiprocessing during transformation.
*   “--multiprocesses”
    *   Sets the number of multiprocesses to be used during transformation.
    *   Default is set to half of the system CPU maximum.
    *   Expects a number between 0 and the system CPU maximum.
*   “--harvested_entry_validation”
    *   Verifies that each Solr harvester entry points to a valid, locally stored, file.
    *   Expects two arguments, Solr host URL and collection name, in that order.
    *   If no args are given, it defaults to a hard coded Solr address “http://localhost:8983/solr/” and collection name “ecco_datasets”.
*   “--wipe_transformations”
    *   Deletes transformations with a version number different that what is currently set to in the transformation configuration file.
    *   This argument is sent into the transformation script where the files’ version numbers are compared and handled.
    *   This will be done for every dataset run after including this argument.
*   “--developer-solr”
    *   Uses a different Solr database for the pipeline.
    *   Expects two arguments, a Solr host URL and a collection name, in that order.
    *   Used when the user does not want to run the pipeline with the default or provided (via the configuration files) Solr URL and collection.
*   “--grids_to_use”
    *   Runs the pipeline with the grids passed to this argument, instead of those set within the grids_config.yaml configuration file.
    *   Expects one or more grid names. These names should match the name from within the grid file itself, not the file name.
    *   This list is passed, along with a verify_grids boolean, to grids_to_solr.py where each grid is checked to be on Solr. If a provided grid name does not exist on Solr, an error is returned and execution of the pipeline ends.


### Pipeline Prompts

*   The following prompts are given if the corresponding argument is passed in from the command line.
*   output_dir
    *   What this means
        *   All harvested, transformed and aggregated files are saved locally and as such an output directory needs to be present for the code to use.
    *   What it does
        *   There is a field at the top of run_pipeline.py labeled “output_dir”, which is called the hardcoded output directory. Should this not contain a valid directory, the user will be prompted to provide one.
    *   What you need to do
        *   If you want to define the output directory, change the “output_dir” variable at the top of run_pipeline.py to your chosen directory. Otherwise, be prepared to select an output directory via a file explorer UI.
*   add_dataset
    *   What this means
        *   The code supports datasets through configuration files that contain unique information for that dataset. This prompt will lead you through the steps to create these files and any necessary directories.
    *   What it does
        *   This prompt creates a new directory and configuration files for a new dataset. It first asks you for a name to use for this dataset, then asks what kind of harvester to use for this dataset. Then it creates the dataset directory and default configuration files within. These configuration files need to be updated with the unique information required.
    *   What you need to do
        *   Provide a dataset name that will be used in Solr and in the file directories, and provide a harvester type to use. Then to use this dataset in the pipeline you need to update the configuration files as necessary.


### Options 

*   Regardless of the arguments passed via the command line, the user is prompted with the following list of options to choose from to run the pipeline.
    * 1) Run all
        *   Runs all steps of the pipeline for each available datasets in the “datasets” folder. This option runs through the whole pipeline one dataset at a time.
        *   Respond with “1” to select this option.

    * 2) Harvesters only
        *   Runs only the harvesting step of the pipeline for every dataset available in the “datasets” folder. This option runs the harvesting step one dataset at a time.
        *   Respond with a “2” to select this option.

    * 3) Up to aggregation
        *   Runs the harvesting and transformation steps of the pipeline for every dataset available in the “datasets” folder. This option runs the two steps one dataset at a time.
        *   Respond with a “3” to select this option.

    * 4) Dataset input
        *   Allows the user to input a dataset and pipeline steps to run.
        *   Respond with a “4” to select this option.
        *   This option first lists the available datasets and a corresponding number. Respond with the number corresponding to your wanted dataset to select it.
        *   Then, the available steps to run for this dataset is listed with a corresponding number. Respond with the number corresponding to the steps you want to run.

    * 5) Y/N for datasets
        *   This option prompts the user to respond with “Y” or “N” to run the pipeline for each dataset.
        *   Respond with a “5” to select this option.
        *   If “Y” is given for a specific dataset, the entire pipeline will run for that dataset.
        *   If “N” is given for a specific dataset, the pipeline is not run for that dataset and the next dataset is prompted for.
        *   If “E” is given, no more datasets are prompted for and the execution of this option is stopped.
