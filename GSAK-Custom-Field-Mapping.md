Lab2Gpx provides some structured data in a custom XML namespace. It's possible to import this data into GSAK e.g. for filtering or statistics.

⚠️ This is currently only available in the `GPX` output and not in `GPX with Waypoints`

## Add Custom Fields in GSAK
in GSAK go to Waypoint → Custom Data and press the "Fields" button.

Add the fields you want to import. Make sure you choose the right type for the data.
<img width="630" height="385" alt="grafik" src="https://github.com/user-attachments/assets/93a386df-8372-460b-8e04-88c57a630301" />


## Add GPX custom data mapping
in GSAK go to Tools → Options → Advanced → Page 2

in the text input "GPX custom data mapping" add 
```
gpx~wpt~lab2gpx:adventureLab~lab2gpx:stagesTotal=LabStagesTotal
gpx~wpt~lab2gpx:adventureLab~lab2gpx:stagesCompleted=LabStagesCompleted
gpx~wpt~lab2gpx:adventureLab~lab2gpx:themes=LabThemes
gpx~wpt~lab2gpx:adventureLab~lab2gpx:bonus=LabBonus
gpx~wpt~lab2gpx:adventureLab~lab2gpx:uuid=LabUuid
```
you only need to add the lines for the data you want to import

<img width="675" height="426" alt="grafik" src="https://github.com/user-attachments/assets/11a084ba-32da-41c7-a031-740d254b2f8a" />

## Bonus: make your fields visible in Grid
Tools → Options → Display

<img width="673" height="428" alt="grafik" src="https://github.com/user-attachments/assets/188da1c3-fc11-4419-96a2-34ff892fc418" />

## Example Usage:

Mfilter: `LabStagesCompleted >= 1 AND LabStagesCompleted < LabStagesTotal`
filters for uncompleted labs

