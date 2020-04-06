PALP Workspace is a Flask web application that was created to help researchers for the PALP project connect different sources of data to each other. It links [Pompei: pitture e mosaici](https://www.worldcat.org/title/pompei-pitture-e-mosaici/oclc/28254535), [Pitture e pavimenti di Pompei](https://www.worldcat.org/title/pitture-e-pavimenti-di-pompei/oclc/490575255), [PompeiiinPictures](https://pompeiiinpictures.com/pompeiiinpictures/index.htm), and [an ArcGIS Map](https://arcg.is/ivHP0). 

## Workflow
Researchers start by entering an ARC number, which queries the various databases based on location data. Each successive tab walks them through steps like validating OCR data, copying relevant descriptions, and choosing relevant pictures. The Description tab is where that all comes together for them to save this linked data and use it to populate a Google Sheet with more detailed information. 

## Integrations
* [Box API](https://developer.box.com/)
* [Google Sheets API](https://developers.google.com/sheets/api)
* [Google Cloud Translation](https://cloud.google.com/translate/docs)