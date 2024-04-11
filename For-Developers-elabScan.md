Abstract:


**Table of contents:**

- [Requirements](#requirements)
  * [Miniconda environment](#miniconda-environment)
  * [Convert the Resourcefile](#convert-the-resourcefile)
  * [Convert UI to Python file](#convert-ui-to-python-file)
  * [Python packages](#python-packages)
    + [Requirements.txt (needs to be updated)](#requirementstxt--needs-to-be-updated-)
    + [Problems with Windows](#problems-with-windows)
    + [LabelPrinter connection.](#labelprinter-connection)
- [UI](#ui)
  * [UI Object description](#ui-object-description)
    + [Home](#home)
    + [Create SampleID](#create-sampleid)
    + [Search a SampleID/UserID](#search-a-sampleid-userid)
    + [Scan a QR-code](#scan-a-qr-code)
    + [Logs](#logs)
    + [About](#about)
- [Main program](#main-program)
  * [Python files](#python-files)
  * [Global folders](#global-folders)
  * [Classes](#classes)
    + [Ui_MainWindow](#ui-mainwindow)
    + [Gui](#gui)
    + [Gui_GetSet](#gui-getset)

# Requirements

## Miniconda environment

* To create a new environment to work with:
`conda create --name elabScan_v1_xxx python=3.9` 

* To activate the new environment:
`conda activate elabScan_v1_xxx`

* To start VSCode:
`code`

## Convert the Resourcefile

* `pip install pyqt6rc`
* `pyside6-rcc -o Resourcefile_rc.py Resourcefile.qrc`

## Convert UI to Python file

* `pyside6-uic MainWindow.ui -o main_window.py`  

## Convert the project to an executable

* `pip install auto-py-to-exe`
* `auto-py-to-exe`
* Script location: Main python file
* Onefile: "One directory"
* Icon: Leave blank
* Additional Files:
	* Output folder with errorlog.txt
	* config.txt
	* Ui_MainWindow.py
	* Gui_GetSet.py
	* Resourcefile_rc.py
* Settings:
	* Output Directory: Whatever you want
* Convert

## Python packages

**Python version 3.9 is working, 3.10 and above has some issues with Pillow 9.5**

* **PyQT5 (elabScan version 1.61 or lower)**  
Working version: PyQt5-5.15.9-cp37-abi3-win_amd64.whl  
`pip install pyqt5`

* **PySide6(elabScan version 1.618 or higher)**  
Working version: PySide6_Addons-6.4.2-cp37-abi3-win_amd64.whl  
`pip install PySide6`

* **Pillow/PIL: For writing on images etc.**  
Working version: Pillow-9.5.0  
`pip install Pillow==9.5.0`

* **Pandas**  
Working version: pandas-1.3.5-cp37-cp37m-win_amd64.whl  
`pip install pandas`

* **qrcode: QRcode manipulation**  
Working version: qrcode-7.4.2-py3-none-any.whl  
`pip install qrcode`

* **CV2: Powerful library for qrcode detection and other things.**  
Working version: opencv_python-4.7.0.68-cp37-abi3-win_amd64.whl  
`pip install opencv-python`

* **Pyzbar**  
Working version: pyzbar-0.1.9-py2.py3-none-win_amd64.whl  
`pip install pyzbar`

* **Openpyxl**  
Working version: openpyxl-3.1.1-py2.py3-none-any.whl  
`pip install openpyxl`

* **Docx (elabScan version 1.61 or lower)**  
Working version: filename=python_docx-0.8.11-py3-none-any.whl  
`pip install python-docx`

* **elabapy: API for elabFTW (elabScan version 1.61 or lower)**  
Working version: elabapy-1.0.0-py3-none-any.whl  
`pip install elabapy`

* **elabapi: API for elabFTW (elabScan version 1.618 or higher)**  
Working version: elabapi_python-0.5.1-py3-none-any.whl  
`pip install elabapi-python`

* **brother_ql: Brother API (elabScan version 1.618 or higher)**  
Working version: brother_ql-0.9.4 future-0.18.3 packbits-0.6 pyusb-1.2.1  
`pip install --upgrade brother_ql`  

* **Cairosvg: Convert SVG to PNG (elabScan version 1.618 or higher)**  
Working version: cairoSVG-2.7.1-py3-none-any.whl    
`pip install cairosvg`  

* **requests: Needed for getting the info from PubchemID (elabScan version 1.6180 or higher)**  
Working version: requests-2.31.0-py3-none-any.whl    
`pip install requests`  

### Summary

```
pip install PySide6 Pillow==9.5.0 pandas qrcode opencv-python pyzbar openpyxl elabapi-python cairosvg
pip install --upgrade brother_ql
```

### Requirements.txt (needs to be updated)

```
PySide6
Pillow
pandas
qrcode
opencv-python
pyzbar
openpyxl
python-docx
elabapy
brother_ql
```

`pip install -r requirements.txt`

### Problems with Windows

The following message might appear:
```
OSError: no library called "cairo-2" was found
no library called "cairo" was found
no library called "libcairo-2" was found
cannot load library 'libcairo.so.2': error 0x7e.  Additionally, ctypes.util.find_library() did not manage to locate a library called
 'libcairo.so.2'
cannot load library 'libcairo.2.dylib': error 0x7e.  Additionally, ctypes.util.find_library() did not manage to locate a library cal
led 'libcairo.2.dylib'
cannot load library 'libcairo-2.dll': error 0x7e.  Additionally, ctypes.util.find_library() did not manage to locate a library calle
d 'libcairo-2.dll'
```

`pip install pipwin`

`pipwin install cairocffi`

Might fix the problem.

### LabelPrinter connection.

The python package brother_ql can be used for printing with our LabelPrinter.  
> https://github.com/pklaus/brother_ql/issues/89  
`brother_ql --printer tcp://XXX.XXX.XX.XX:9100 --model QL-1050 print -l 62 myQR.png`  

A working example of the print functionality in a python program (resizing seems to not work.. but, is also not really necessary).  
```
from PIL import Image
from brother_ql.conversion import convert
from brother_ql.backends.helpers import send
from brother_ql.raster import BrotherQLRaster

im = Image.open(r'D:\...\myQR.png')
#im.resize((620, 620)) 


def get_concat_h(im1, im2):
    dst = Image.new('RGB', (im1.width + im2.width, im1.height))
    dst.paste(im1, (0, 0))
    dst.paste(im2, (im1.width, 0))
    return dst

combimg = get_concat_h(im, im)

combimg.show()



backend = 'network' 
model = 'QL-1050' # your printer model.
printer = 'tcp://XXX.XXX.XX.XX:9100'    # Get these values from the Windows usb driver filter.  Linux/Raspberry Pi uses '/dev/usb/lp0'.

qlr = BrotherQLRaster(model)
qlr.exception_on_warning = True

instructions = convert(

        qlr=qlr, 
        images=[combimg],    #  Takes a list of file names or PIL objects.
        label='62', 
        rotate='0',    # 'Auto', '0', '90', '270'
        threshold=70.0,    # Black and white threshold in percent.
        dither=False, 
        compress=False, 
        red=False,    # Only True if using Red/Black 62 mm label tape.
        dpi_600=False, 
        hq=True,    # False for low quality.
        cut=True

)

send(instructions=instructions, printer_identifier=printer, backend_identifier=backend, blocking=True)
```



# UI

## UI Object description

### Home

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/0b7337ed-7fbe-4d35-8033-fae06a64641f" width="500">


1. `QPushButton HomeCreate_button`
2. `QPushButton HomeSearch_button`
3. `QPushButton HomeScan_button`
4. `QTabWidget Home_tab` - `QWidget Home_Home_tab`
5. `QTabWidget Home_tab` - `QWidget Advanced_Home_tab`
6. `QTabWidget Main_tab` - `QWidget Home_Main_tab`
7. `QTabWidget Main_tab` - `QWidget Create_Main_tab`
8. `QTabWidget Main_tab` - `QWidget Search_Main_tab`
9. `QTabWidget Main_tab` - `QWidget Scan_Main_tab`
10. `QTabWidget Main_tab` - `QWidget Log_Main_tab`
11. `QTabWidget Main_tab` - `QWidget About_Main_tab`

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/d3d10c68-cfdb-4c17-871d-cd72658fbaeb" width="500">

12. `QPushButton  HomeLog_button`
13. `QPushButton  HomeAbout_button`
14. `QPushButton  HomeAddChemical_button`
15. `QPushButton  HomeAddEquipment_button`

### Create SampleID

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/d2b8c92f-3dfa-4e52-816b-506145242a01" width="500">

1. `QLineEdit Decrypt_lineEdit`
2. `QPushButton Decrypt_button`
3. `QLabel DecryptResponse_label`
4. `QPushButton SampleidBack1_button`
5. `QPushButton SampleidForward1_button`
6. `QTabWidget SampleID_tab` - `QWidget IDdecryption_SampleID_tab`
7. `QTabWidget SampleID_tab` - `QWidget MandInfo_SampleID_tab`
8. `QTabWidget SampleID_tab` - `QWidget SampleNumber_SampleID_tab`
9. `QTabWidget SampleID_tab` - `QWidget GHS_SampleID_tab`
10. `QTabWidget SampleID_tab` - `QWidget Disposal_SampleID_tab`
11. `QTabWidget SampleID_tab` - `QWidget AddInformation_SampleID_tab`
12. `QTabWidget SampleID_tab` - `QWidget ElabFTW_SampleID_tab`
13. `QTabWidget SampleID_tab` - `QWidget Finish_SampleID_tab`

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/a87b783c-f2c9-45a8-9fc8-22923caae416" width="500">

14. `QLineEdit FirstName_lineEdit`
15. `QLineEdit LastName_lineEdit`
16. `QLineEdit Supervisor_lineEdit`
17. `QDateEdit Current_dateEdit`
18. `QDateEdit Expiration_dateEdit`
19. `QPushButton SampleidBack2_button`
20. `QPushButton SampleidForward2_button`

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/81252524-cdb4-4551-ad0e-2ccbe67302dd" width="500">

21. `QRadioButton Single_radioButton`
22. `QRadioButton Batch_radioButton`
23. `QCheckBox SubSample1_checkBox`
24. `QCheckBox SubSample2_checkBox`
25. `QSpinBox Samplenumber1_spinBox`
26. QSpinBox Subsample1_spinBox
27. QSpinBox Samplenumber2_spinBox
28. QSpinBox Samplenumber3_spinBox
29. QSpinBox Subsample2_spinBox
30. QSpinBox Subsample3_spinBox
31. `QPushButton SampleidBack3_button`
32. `QPushButton SampleidForward3_button`

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/bf6ccb1d-121d-43b8-8785-304af0b31387" width="500">

33. `QCheckBox Explos_checkBox`
34. `QCheckBox Flamme_checkBox`
35. `QCheckBox Rondflam_checkBox`
36. `QCheckBox Acid_checkBox`
37. `QCheckBox Skull_checkBox`
38. `QCheckBox Exclam_checkBox`
39. `QCheckBox Silhouette_checkBox`
40. `QCheckBox Pollu_checkBox`
41. `QPushButton SampleidBack4_button`
42. `QPushButton SampleidForward4_button`

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/d07717a4-c214-4de1-aead-8c6f2b025ff6" width="500">

43. `RadioButton NoIdea_radioButton`
44. `RadioButton NonHarzardous_radioButton`
45. `RadioButton ContaminatedSolids_radioButton`
46. `RadioButton HalogenatedSolvents_radioButton`
47. `RadioButton HalogenFreeSolvents_radioButton`
48. `RadioButton SpecialPrecautions_radioButton`
49. `QPushButton SampleidBack5_button`
50. `QPushButton SampleidForward5_button`

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/36002a88-6a73-4e66-9cfe-484164ab15b7" width="500">

51. `QTableWidget AddInformation_tableWidget`
52. `QPushButton SampleidBack6_button`
53. `QPushButton SampleidForward6_button`

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/41917dc4-c844-4cd0-a950-423e3dbc53e5" width="500">

54. `QPushButton ElabFTW_button`
55. `QPushButton Foldersave_button`
56. `QPushButton Save_button`
57. `QComboBox PrintLayout_comboBox`
58. `QPushButton Print_button`
59. `QPushButton SampleidBack7_button`
60. `QPushButton SampleidForward7_button`
61. `QLabel ElabFTWOutput1_label`
62. `QLabel ElabFTWOutput2_label`

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/95f3939d-3d59-4ee3-bc39-aec8d35b7115" width="500">

63. `QPushButton Reset_button`
64. `QPushButton SampleidBack8_button`
65. `QPushButton SampleidForward8_button`

### Search a SampleID/UserID

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/d6ec0397-49fb-4591-b410-c019a67e03aa" width="500">

1. `QLineEdit SearchID_lineEdit`
2. `QPushButton SearchID_pushButton`
3. `QTextBrowser SearchID_textBrowser`

### Scan a QR-code

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/57e0120f-74ed-462e-85d7-a87d8ceb6023" width="500">

1. `QPushButton ScanQR_button`
2. `QPushButton ShowQR_button`
3. `QPushButton ScanToCreate_button`
4. `QTextBrowser ScanResult_textBrowser`

### Logs

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/54351c92-78e7-4a92-8ace-9b9a003d4acb" width="500">

1. `QTextBrowser Log_textBrowser`

### About

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/be5cb1af-1b28-4c90-b5db-b4664523c903" width="500">

1. `QLabel About_label`


# Main program

## Python files

* `elabScan_v161xx.py`: The main python file which will be executed. Imports:
    * `Ui_MainWindow.py`: The GUI of the Main window. Imports:
        * `Resourcefile_rc.py`: The resource file with all images.
    * `StandardFunctionalities.py`: Standard functionalities that are used by many of the other classes.
    * `Gui_GetSet.py`: Gets and sets parameters of the GUI, changes also the tabs with a lambda function.
        
## Global folders

* `pythonfolder`: The main directory where the program is executed.
* `outputfolder`: The Output folder in the `pythonfolder`. Files:
    * `errorlog.txt`: If the program would not start, a logfile will be produced.


## Classes

<img src="https://github.com/FabianZemke/elabScan/assets/164162841/3c69a145-c058-4647-bbcf-5b4592b607f1" width="1000">

### Ui_MainWindow
> This is the class that was created from the .ui file.

### Gui
> Inherits: QMainWindow, Ui_MainWindow, Gui_GetSet

- **get_allselfs(self):**
    ```python
    """
    Prints all the current values of instance variables (self attributes).

    Attributes:
    - self.is_initial (bool): Flag indicating if initials are available.
    - self.initial (str): User abbreviation generated from first and last names.
    - self.is_singlesubsample (bool): Flag indicating the presence of single subsamples.
    - self.is_batchsubsample (bool): Flag indicating the presence of batch subsamples.
    - self.is_batch (bool): Flag indicating if in batch sample mode.
    - self.ghsdict (dict): Dictionary containing GHS values.
    - self.disposal (str): Disposal information.
    - self.shortday (str): Abbreviation of the current day.
    - self.shortmonth (str): Abbreviation of the current month.
    - self.shortyear (str): Abbreviation of the current year.
    """
    ```

- **decrypt_abbr(self, userid):**
    ```python
    """
    Translates an abbreviation of a user or sample ID to the lineedits.

    Parameters:
    - userid (pd.DataFrame): DataFrame containing user or sample ID information.

    Raises:
    - Exception: If the input is too short to be interpreted.

    Returns:
    None
    """
    ```

- **encrypt_abbr(self, userid):**
    ```python
    """
    Translate the name to a user abbreviation.

    This method takes the first name and last name entered by the user, looks
    up the corresponding user ID in the provided 'userid' DataFrame, and returns
    the user abbreviation. If the user is found in the DataFrame, it returns
    the uppercase user ID. Otherwise, it generates an abbreviation using the
    first letters of the first and last names.

    Args:
    userid (pd.DataFrame): DataFrame containing user information.

    Returns:
    str: User abbreviation.
    """
    ```

- **encrypt_date(self):**
    ```python
    """
    Translate the date to its abbreviation.

    This method extracts the year, month, and day from the current date and
    translates each component to its corresponding abbreviation. It returns a
    tuple containing the abbreviated year, month, and day.

    Returns:
    Tuple[str, str, str]: A tuple containing the abbreviated year, month, and day.
    """
    ```

- **namedate_update(self, userid):**
    ```python
    """
    Update the Initial and date by any change of any of the fields.

    Args:
    userid (str): The user ID for encryption.

    Returns:
    None.
    """
    ```

- **subsamplesingle_change(self):**
    ```python
    """
    Change the state of single subsamples.

    This method toggles the state of single subsamples based on the visibility
    of certain UI elements. It updates the 'self.is_singlesubsample' attribute
    and adjusts the visibility of related UI elements accordingly.

    Returns:
    None.
    """
    ```

- **subsamplebatch_change(self):**
    ```python
    """
    Change the state of batch subsamples.

    This method toggles the state of batch subsamples based on the visibility
    of certain UI elements. It updates the 'self.is_batchsubsample' attribute
    and adjusts the visibility of related UI elements accordingly.

    Returns:
    None.
    """
    ```

- **switch_singlebatch(self):**
    ```python
    """
    Switch between single and batch sample modes.

    This method toggles between single and batch sample modes based on the
    selection of the corresponding radio button. It updates the 'self.is_batch'
    attribute and logs the mode change.

    Returns:
    None.
    """        
    ```

- **ghs_change(self, ghsdictkey, checkboxobject):**
    ```python
    """
    Change a GHS value in the GHS dictionary.

    Args:
    ghsdictkey (str): The key corresponding to the GHS value.
    checkboxobject (QCheckBox): The checkbox object representing the GHS value.

    Returns:
    None.
    """
    ```

- **disposal_change(self, disposalstring):**
    ```python
    """
    Change the disposal string.

    Args:
    disposalstring (str): The new disposal string.

    Returns:
    None.
    """
    ```

- **encrypt_samplenumber(self):**
    ```python
    """
    Get the samplenumber(s) with potentially its subsamplenumber(s).

    This method retrieves sample numbers and subsample numbers based on user input.
    It ensures that the entered values are within a valid range and handles batch
    and single sample scenarios accordingly. The resulting sample numbers and
    subsample numbers are stored in 'self.samplenumberlist' and 'self.subsamplenumberlist'.

    Returns:
    None.
    """
    ```

- **create_sampletable(self):**
    ```python
    """
    Create the sampleID table with buttons.

    This method populates the sampleID table in the GUI with sample information.
    It retrieves necessary data using 'get_allselfs()' and iterates over the sample
    numbers to create labels with short names and numbers. The information is then
    added to the 'AddInformation_tableWidget'.

    Returns:
    None.
    """
    ```

- **get_pdsamples(self):**
    ```python
    """
    Generate a pandas DataFrame for all samples.

    This method collects information from the GUI elements and creates a DataFrame
    containing sample-related information. It extracts data such as sample IDs,
    custom sample names, additional comments, and boolean values for ElabFTW, Save PNG,
    and Print. The DataFrame is then populated with this information.

    Returns:
    None. The method updates the 'df' attribute with the generated DataFrame.
    """
    ```

- **save_folder(self):**
    ```python
    """
    Select a folder for saving the QR code images.

    This method opens a dialog for selecting a folder and sets the 'savefolder' attribute
    to the chosen path. It also logs the changes and updates labels in the GUI accordingly.

    Raises:
    - If an error occurs during the folder selection, an error message is logged,
    and error labels are updated in the GUI.

    Note:
    - If the folder selection is canceled, the method does not change the 'savefolder' attribute.
    - If the selected folder is empty, the default output folder is used.

    Returns:
    None. The method updates the 'savefolder' attribute based on the user's choice and logs the changes.
    """
    ```

- **qr_create(self):**
    ```python
    """
    Generate QR code images with additional labels.

    This method performs the following steps:
    1. Retrieves sample data using the 'get_pdsamples' method.
    2. Iterates through the sample data and creates a QR code for each entry.
    3. Adds labels to the QR code, including Shortname, Username, and GHS symbols.
    4. Combines all components into a single image and appends it to the 'qrlist' attribute.

    Note:
    - The Shortname and Username labels are rotated 90 degrees for better layout.
    - GHS symbols are added based on the hazard information in the sample data.

    Returns:
    None. The method generates QR codes and updates the 'qrlist' attribute, and there is no explicit return value.
    """
    ```

- **save_qrcodes(self):**
    ```python
    """
    Save QR codes based on the 'SaveList' in the DataFrame.

    This method performs the following steps:
    1. Calls the 'qr_create' method to generate QR codes.
    2. Iterates through the generated QR codes and saves them based on the 'SaveList' in the DataFrame.
    3. Logs the saved QR codes and updates labels in the GUI.

    Returns:
    None. The method saves QR codes to the specified folder and updates log information.
    """
    ```

- **elabftwbody_create(self):**
    ```python
    """
    Process sample data and create a list of dictionaries for eLabFTW.

    This method performs the following steps:
    1. Retrieves sample data using the 'get_pdsamples' method.
    2. Initializes an empty list 'elablist' to store dictionaries for eLabFTW.
    3. Iterates through the sample data and creates dictionaries for each sample.
    4. Each dictionary contains tags, title, body, and metadata fields for eLabFTW.
    5. Appends each dictionary to 'elablist'.

    Note:
        - The sample data is expected to be available in the global variable 'df'.
        - The list of sub-sample numbers is expected to be available in the global variable 'subsamplenumberlist'.
        - The list of sample numbers is expected to be available in the global variable 'samplenumberlist'.

    Returns:
    None. The method processes the sample data and populates the 'elablist' variable.
    """
    ```

- **sampleid_to_elabftw(self):**
    ```python
    """
    Upload sample data to eLabFTW.

    This method performs the following steps:
    1. Generates QR codes and saves them as PNG images.
    2. Creates a dictionary for eLabFTW data based on sample information.
    3. Configures the eLabFTW API client using the provided API key and base URL.
    4. Initializes the eLabFTW ItemsApi for working with eLabFTW items.
    5. Iterates through the sample data, creates new items in eLabFTW, and modifies their properties.

    Note:
    - The configuration information, such as API key, base URL, and category ID, is expected to be
    available in the global variable 'configdict'.
    - The sample data is expected to be available in the global variable 'elablist'.
    - QR codes are generated using the 'qr_create' method.
    - eLabFTW data is created using the 'elabftwbody_create' method.

    Returns:
    None. The method performs API requests to create and modify items, 
    and there is no explicit return value.

    Inputs:
    - self: The instance of the class containing this method.
    """
    ```

- **print_qrcodes(self):**
    ```python
    """
    Print QR codes using a Brother QL label printer.

    This method performs the following steps:
    1. Generates QR codes using the 'qr_create' method.
    2. Combines the generated QR codes based on the selected layout.
    3. Resizes the combined image to the specified target width.
    4. Prints the resized image on a Brother QL label printer.

    Note:
    - The layout options include "15 mm", "20 mm", "30 mm", and "60 mm".
    - The target width is set to 62 mm with a DPI of 300.
    - The 'combine_images' function arranges QR codes based on the selected layout.
    - The 'resize_image' function resizes an image while maintaining its aspect ratio.
    - The Brother QL label printer configuration (model, printer address) is specified in the method.

    Returns:
    None. The method performs image processing and printing actions, and there is no explicit return value.
    """
    ```

- **reset_ceram(self):**
    ```python
    """
    Restart the Ceram application.

    This method restarts the Ceram application by replacing the current process with a new
    instance of the Python interpreter running the same script. It effectively terminates
    the current instance and starts a fresh one.

    Usage:
        - Call this method when you want to reset the Ceram application.

    Note:
        - Any unsaved state or context will be lost during the restart.

    Parameters:
        None

    Returns:
        None
    """
    ```

- **create_log(self, logtext):**
    ```python
    """
    Log current time and provided text to the text browser.

    This method performs the following steps:
    1. Retrieves the current date and time using QDateTime.
    2. Formats the current date and time as a string in the format "%Y-%m-%d %H:%M".
    3. Combines the formatted time with the provided log text.
    4. Appends the combined log entry to the text browser.

    Parameters:
        logtext (str): The text to be logged along with the current time.

    Returns:
        None. The method updates the Log_textBrowser with the current time and log text.
    """
    ```


### Gui_GetSet
> Inherits: /
> Is responsible for setting and getting GUI elements and changing the Tabs.  
- **tabchange(self, tabobject, index):**
    ```python
    """
    Set the current index of a tab object.

    Parameters:
    - tabobject: The tab object.
    - index (int): The index to set for the tab.

    Returns:
    None
    """
    ```

- **set_label(self, labelobject, labeltext):**
    ```python
    """
    Sets the text of a label object.

    Parameters:
    - labelobject: The label object.
    - labeltext (str): The text to set for the label.

    Returns:
    None
    """
    ```

- **get_lineedit(self, lineeditobject, upper=True):**
    ```python
    """
    Gets the text of a line edit object. Optionally updates the text to be uppercase.

    Parameters:
    - lineeditobject: The line edit object.
    - upper (bool): If True, converts the text to uppercase.

    Returns:
    str: The text of the line edit object.
    """
    ```

- **set_lineedit(self, lineeditobject, input):**
    ```python
    """
    Sets the text of a line edit object.

    Parameters:
    - lineeditobject: The line edit object.
    - input (str): The text to set for the line edit.

    Returns:
    None
    """
    ```

- **upper_lineedit(self, lineeditobject):**
    ```python
    """
    Sets the text of a line edit object to uppercase.

    Parameters:
    - lineeditobject: The line edit object.

    Returns:
    None
    """
    ```

- **get_date(self, dateobject):**
    ```python
    """
    Gets a date from a date time object and splits it into Year, Month, Day.

    Parameters:
    - dateobject: The date time object.

    Returns:
    Tuple[int, int, int]: Year, Month, Day
    """
    ```

- **set_date(self, dateobject, dateinput):**
    ```python
    """
    Sets the date value in the specific date field.

    Parameters:
    - dateobject: The date object.
    - dateinput: The date to set.

    Returns:
    None
    """
    ```

- **encrypt_year(self, encryptyear, startingyear):**
    ```python
    """
    Translates a year to an alphanumeric character.

    Parameters:
    - encryptyear (int): The year to be translated.
    - startingyear (int): The starting year for translation.

    Returns:
    str: The translated alphanumeric character representing the year.
    """
    ```

- **decrypt_year(self, decryptyear, startingyear):**
    ```python
    """
    Translates alphanumeric characters to a year.

    Parameters:
    - decryptyear (str): The alphanumeric character representing the year.
    - startingyear (int): The starting year for the translation.

    Returns:
    int: The translated year.

    Raises:
    TypeError: If the input is not in the correct format.
    """
    ```

- **encrypt_month(self, encryptmonth):**
    ```python
    """
    Translates a month to an alphanumeric character.

    Parameters:
    - encryptmonth (int): The month to be translated.

    Returns:
    str: The translated alphanumeric character representing the month.
    """
    ```

- **decrypt_month(self, decryptmonth):**
    ```python
    """
    Translates alphanumeric characters to a month.

    Parameters:
    - decryptmonth (str): The alphanumeric character representing the month.

    Returns:
    int: The translated month.

    Raises:
    TypeError: If the input is not in the correct format.
    """ 
    ```

- **encrypt_day(self, encryptday):**
    ```python
    """
    Translates a day to an alphanumeric character.

    Parameters:
    - encryptday (int): The day to be translated.

    Returns:
    str or int: The translated alphanumeric character or integer representing the day.
    """
    ```

- **decrypt_day(self, decryptday):**
    ```python
    """
    Translates alphanumeric characters to a day.

    Parameters:
    - decryptday (str or int): The alphanumeric character or integer representing the day.

    Returns:
    int: The translated day.

    Raises:
    TypeError: If the input is not in the correct format.
    """
    ```

- **getstate_checkbox(self, checkboxobject):**
    ```python
    """
    Get the state of a checkbox.

    Parameters:
    - checkboxobject: The checkbox object.

    Returns:
    bool: True if the checkbox is checked, False otherwise.
    """
    ```

- **checkbox_visibilitychange(self, checkboxobject, visibleobject, inverse=False):**
    ```python
    """
    Set the visibility of an object according to the state of a checkbox object.

    Parameters:
    - checkboxobject: The checkbox object.
    - visibleobject: The object whose visibility is controlled by the checkbox.
    - inverse (bool): If True, the visibility is set inversely to the checkbox state.

    Returns:
    bool: The new visibility state of the object.
	
	Note:
    If inverse is True, the object's visibility will be set to False when the checkbox is checked,
    and vice versa.
    """
    ```

