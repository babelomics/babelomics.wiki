#### GenePix raw data files: GPR files

  * .**GPR** is the extension used by GenePix for the files containing microarray spot scanned intensities.

  * Information about the array design characteristics such as spot location or _block layout_ is generally stored by GenePix in [[GAL]] files. Most often this information is also within GPR files so, in general, GPR are self sufficient. Thus, Babelomics should not need such layout information and indeed, GAL files **cannot** be used in Babelomics.

  * Hence, if your GPR files do not contain the array layout information you will not be able to normalize them using Babelomics normalization tools.

  * In an experiment carried out using GenePix technology you will have one GPR file for each of the arrays or slides you hybridized. If you are doing a **one-color** hybridization the GPR file will contain information just for _one channel_ signal. If you are doing a **two-color** hybridization the GPR file will contain information for _two channel_ signals.

  * In Babelomics, GPR files are considered to be the raw data files of the GenePix platform.

  * GPR files are generally **text** format files so you can open them using a text editor or an spreadsheet.

  * [Here](http://mdc.custhelp.com/app/answers/detail/a_id/17120/~/genepix%3A-gpr-file) you can find more information about GenePix GPR file format.

  * Information about some other GenePix data files can be found [here](http://mdc.custhelp.com/app/answers/detail/a_id/18883/related/1/session/L2F2LzEvdGltZS8xNDI2NzEyMjA3L3NpZC9jdVVBREVobQ%3D%3D).

  * From this  [link](Example-data) you can download some examples data.
