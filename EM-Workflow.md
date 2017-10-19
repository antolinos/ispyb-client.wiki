WSDL can be found on **/ispyb/ispyb-ws/ispybWS/ToolsForEMWebService?wsdl**

# Steps

1. [addMovie](#addMovie)
2. [addMotionCorrection](#addMotionCorrection)
3. [addCFT](#addCFT)

***

## addMovie

### Method Signature

```
public void addMovie(
			@WebParam(name = "proposal") String proposal,
			@WebParam(name = "sampleAcronym") String sampleAcronym,
			@WebParam(name = "movieDirectory") String movieDirectory,
			@WebParam(name = "movieFileName") String movieFileName,
			@WebParam(name = "micrographFullPath") String micrographFullPath,
			@WebParam(name = "thumbnailMicrographFullPath") String thumbnailMicrographFullPath,
			@WebParam(name = "xmlMetaDataFullPath") String xmlMetaDataFullPath
			@WebParam(name = "voltage") String voltage
			@WebParam(name = "sphericalAberration") String sphericalAberration
			@WebParam(name = "amplitudeContrast") String amplitudeContrast
			@WebParam(name = "magnification") String magnification
			@WebParam(name = "scannedPixelSize") String scannedPixelSize
			@WebParam(name = "noImages") String noImages
			@WebParam(name = "dosePerImage") String dosePerImage
			)
```

Fields:
* **proposal**: Proposal type and proposal number of the current experiment. For instance: mx415
* **sampleAcronym**: Acronym of the sample. 
* **movieDirectory**: Directory that contains movies and will identify the gridSquare as a data collection. 
* **movieFileName**: The file name of the movie. 
* **micrographFullPath**: full path of a micrograph produced by instrument
* **thumbnailMicrographFullPath**: full path of a thumbnail of the micrograph
* **xmlMetaDataFullPathl**: full path of a XML file containing movie metadata
* **voltage**: microscope voltage in kV
* **sphericalAberration**: spherical aberration in mm
* **amplitudeContrast**: amplitude contrast
* **magnification**: magnification
* **scannedPixelSize**: scanned pixel size in microns
* **noImages**: number of frames in a movie
* **dosePerImage**: dose per image in e/Å²


## addMotionCorrection

### Method Signature

Proposal by Alex:
```
	@WebParam(name = "proposal") String proposal,
			@WebParam(name = "imageDirectory") String imageDirectory,
			@WebParam(name = "alignedMicrographFullPath") String alignedMicrographFullPath,
			@WebParam(name = "correctedDoseMicrographFullPath") String correctedDoseMicrographFullPath,
			@WebParam(name = "thumbnailMicrographFullPath") String thumbnail,
			@WebParam(name = "globalShifts") String globalShifts,
			@WebParam(name = "logFilePath") String logFilePath
```
or

```
public void addMotionCorrection(
			@WebParam(name = "proposal") String proposal,
			@WebParam(name = "imageDirectory") String imageDirectory,
			@WebParam(name = "alignedMic") String alignedMic,
			@WebParam(name = "alignedMic_DW") String alignedMic_DW,
			@WebParam(name = "thumbnail") String thumbnail,
			@WebParam(name = "globalShifts") String globalShifts,
			@WebParam(name = "logFilePath") String logFilePath
			)
```

Fields:
* **proposal**: Proposal type and proposal number of the current experiment. For instance: mx415
* **imageDirectory**: Directory that will identify the gridSquare as a data collection. 
* **alignedMic**: full path of a MRC file containing micrograph
* **alignedMic_DW**: full path of a MRC file containing micrograph corrected for dose
* **thumbnail**: full path of a PNG file containing thumbnail of micrograph
* **globalShifts**: full path of a PNG file containing plots of global shifts
* **logFilePath**: full path to the log file of motion correction

## addCTF

### Method Signature

```
public void addCTF(
			@WebParam(name = "proposal") String proposal,
			@WebParam(name = "imageDirectory") String imageDirectory,
			@WebParam(name = "jpeg") String jpeg,
			@WebParam(name = "mrc") String mrc,
			@WebParam(name = "defocusU") Float defocusU,
			@WebParam(name = "defocusV") Float defocusV,
			@WebParam(name = "angle") Float angle,
			@WebParam(name = "ccc") Float ccc,
			@WebParam(name = "resolutionLimit") String resolutionLimit,
			@WebParam(name = "estimatedBfactor") String estimatedBfactor,
			@WebParam(name = "logFilePath") String logFilePath
			)
```

Fields:
* **proposal**: Proposal type and proposal number of the current experiment. For instance: mx415
* **imageDirectory**: Directory that will identify the gridSquare as a data collection. 
* **jpeg**: full path of a single movie
* **mrc**: full path of a single movie
* **defocusU**: Defocus_U
* **defocusV**: Defocus_V
* **ccc**: CCC
* **resolutionLimit**: Resolution limit in Å
* **EstimatedBfactor**: Estimated Bfactor
* **logFilePath**: full path to the log file of CTF estimation