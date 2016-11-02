# Data layers from OpenStreetMap

## Sidewalks
What data is sidewalks?

This is OSM lines with the folowing tags:  
Foot paths: `highway` = `footway`  
Sidewalks: `highway` = `footway` + `footway` = `sidewalk`  
Pedestrian streets: `highway` = `pedestrian`  

Parameters assumed:  
`surface`  
`width`  
`construction` = `yes` in case the path is under construction

## Accessibility
### Wheelchair
Any object (point, line, polygon) with tag - `wheelchair`
`yes` — accessible by wheelchair  
`limited` — limited access  
`no` — not accessible  

### Steps
`highway` = `steps`  
`highway` = `steps` + `ramp` = `yes` — steps with ramps (limited access for strollers and wheelchairs)


