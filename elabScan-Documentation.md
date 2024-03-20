> Current release:  CeramScan_v1.618  

**Abstract:**  
elabScan is being used to create QR-codes which can be attached to your samples. Further, it allows to create SampleID entries in the elabFTW electronic notebook. The location and password of the distribution will be provided. The distribution has to be downloaded and saved locally (somewhere). No Installation is needed. Just run the ".exe" in the main folder. Alternatively, you can install all Python dependencies and use the ".py" file.

**Table of contents:**  

- [Home](#home)
- [Create a SampleID](#create-a-sampleid)
  * [ID decryption](#id-decryption)
  * [Mandatory information](#mandatory-information)
  * [Single/Batch sample(s)](#single-batch-sample-s-)
  * [GHS information](#ghs-information)
  * [Disposal of the samples](#disposal-of-the-samples)
  * [Additional information and overview](#additional-information-and-overview)
  * [ElabFTW connection / Saving images / Printing QR-codes](#elabftw-connection---saving-images---printing-qr-codes)
  * [Finish and start over](#finish-and-start-over)
- [Search a SampleID/UserID](#search-a-sampleid-userid)
- [Scan a QR-code](#scan-a-qr-code)
- [Show the log](#show-the-log)
- [About](#about)
- [Add Chemical (admin only)](#add-chemical--admin-only-)
- [Add Equipment (admin only)](#add-equipment--admin-only-)
- [Change the config.txt](#change-the-configtxt)

# Home

When first starting the elabScan program, you will see the home screen.  
Here, you can either decide to:  
* "Create a SampleID",
* "Search a SampleID/UserID",
* "Scan a QR-code".

Or in the advanced tab:  
* "Show the log",
* "About" section,
* "Add Chemical" (admin only),
* "Add Equipment" (admin only).

These Section may also be reached by pressing on the according icon on the left side.

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/b1af6ccd-d742-45d8-b0d3-d4a47d1febf9" width = "500">

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/cee5138f-d91a-451c-b922-6fbb2c9e2739" width = "500">


# Create a SampleID

## ID decryption

* First, you will have the possibility of automatically filling some information.
    * If you input your ID (e.g., "FZ" for "Fabian Zemke") and click the button on the right, it will fill the fields.
    * Similarly, if you provide a sample ID or part of it, it will fill the fields.
* Hit the arrow on the bottom right to proceed.

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/bf997b94-dbdc-43e4-be33-52da172973a5" width = "500">

## Mandatory information

* All of this information is mandatory, please fill the appropriate fields with information.
* If your SampleID (e.g. FZMK4) has a dash in front, your name is not registered in the employee/guest excel table. Please add the name to the excel table.
* The Expiration date should most of the times be set to 10 years in the future. If the samples expire or they are very important, it can be set to a previous or even later date. 
* Hit the arrow on the bottom right to proceed.

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/0ddad63f-835e-4714-bacd-e2cd01fbcca3" width="500">

## Single/Batch sample(s)

* Decide if you want to create a single sample or multiple samples at once.
* In the appropriate field, you can put the sample number.
* If you want to create a sub-sample tick the box.
* At most 20 samples can be created at once.
* Hit the arrow on the bottom right to proceed.

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/de36e05b-fe10-43b4-9299-36359026d51b" width="500">

## GHS information

* If you know that some danger is coming from your sample, please tick the boxes accordingly.
* Hit the arrow on the bottom right to proceed.

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/48edf5b0-7d08-463c-874f-3db870f1218e" width="500">

## Disposal of the samples

* Only if you know how to dispose your sample, hit the box accordingly.
* Hit the arrow on the bottom right to proceed.

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/57c5564a-70ab-4c65-8578-c6a19ce2c9a7" width="500">

## Additional information and overview

* Here, you can provide an additional custom sample name (e.g. if it is an external sample which already has an ID provided).
* Furthermore, you can leave as many additional comments for each sample as you like.
* If you want to exclude a sample from being uploaded into elabFTW, saved as a PNG or printed, please uncheck the boxes. The upload, saving or printing will only be done if you hit the button on the next page --> You do not have to uncheck all "Print" checkmarks in case you do not want to print. You just do not hit the print button on the next page.
* Hit the arrow on the bottom right to proceed.

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/5e1c8fd9-449e-45ba-bb45-57bd0446e9fe" width="500">

## ElabFTW connection / Saving images / Printing QR-codes

* Here you can upload all samples that have the "ElabFTW" checkmark on the previous page to ElabFTW. You must be at the IP range of the elabFTW server.
* Similarly, you can select a folder and save all QR codes to this folder for all samples that have the "Save PNG" checkmark.
* Additionally, you can print the QR codes which have the "Print" checkmark in the determined size. They will be printed with a label printer, meaning you must be in the IP range to do so.
* Hit the arrow on the bottom right to proceed.

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/da8c3951-fe7b-426e-8a8a-77e2afa0abe7" width="500">

## Finish and start over

* If you want to start all over, just hit the "Reset" button.

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/63b50f12-bd43-4e23-ab8f-cb9f27d8b292" width="500">

# Search a SampleID/UserID

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/5a604e61-1907-4a15-902b-35c6b1d6016e" width="500">

# Scan a QR-code

> Under development.

# Show the log

Whenever you have a problem, or face an error, please take a look into this section. For Troubleshooting, please copy the complete log as a .txt file and attach it to the issue on Github. This section does not only display errors, and warnings, but visualizes what happens in the back of the program.

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/5712a88e-c8a8-4a2c-9352-77ffa929b978" width="500">

# About

The about section describes the authorship of the program and who you should contact in case of troubleshooting.  

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/2ce0268c-1410-44b1-8f77-ed6aa8fe72eb" width="500">

> Authors: Fabian Zemke.  
> For bug reports open an issue.

# Add Chemical (admin only)

> Under development.

# Add Equipment (admin only)

> Under development.

# Change the config.txt

> Under development.