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

    create table tematic.sidewalks as 
    SELECT 
    osm_id, 
    z_order, 
    tags -> 'highway'::text as highway,
    tags -> 'footway'::text as footway,
    tags -> 'name'::text as "name",
    tags -> 'surface'::text as surface,
    tags -> 'construction'::text as construction,
    tags -> 'foot'::text as foot,
    tags -> 'layer'::text as layer,
    tags -> 'width'::text as width,
    way 
    FROM public.planet_osm_line
    WHERE  
    tags->'highway' in ('footway', 'pedestrian', 'path')


## Accessibility
### Wheelchair
Any object (point, line, polygon) with tag - `wheelchair`
`yes` — accessible by wheelchair  
`limited` — limited access  
`no` — not accessible  

create table tematic.wheelchair_polygon as 
	SELECT 
	osm_id, 
	z_order, 
	tags -> 'footway'::text as footway,
	tags -> 'name'::text as "name",
	tags -> 'amenity'::text as amenity,
	tags -> 'leisure'::text as leisure,
	tags -> 'tourism'::text as tourism,
	tags -> 'wheelchair'::text as wheelchair,
	way
	FROM public.planet_osm_polygon where  
	tags->'wheelchair' is not null

	create table tematic.wheelchair_polygon as 
	SELECT 
	osm_id, 
	z_order, 
	tags -> 'footway'::text as footway,
	tags -> 'name'::text as "name",
	tags -> 'amenity'::text as amenity,
	tags -> 'leisure'::text as leisure,
	tags -> 'tourism'::text as tourism,
	tags -> 'wheelchair'::text as wheelchair,
	way
	FROM public.planet_osm_polygon where  
	tags->'wheelchair' is not null




### Steps
`highway` = `steps`  
`highway` = `steps` + `ramp` = `yes` — steps with ramps (limited access for strollers and wheelchairs)

    create table tematic.steps as 
    SELECT 
    osm_id, 
    z_order, 
    tags -> 'highway'::text as highway,
    tags -> 'handrail'::text as handrail,
    tags -> 'incline'::text as incline,
    tags -> 'ramp'::text as ramp,
    tags -> 'step_count'::text as step_count,
    tags -> 'surface'::text as surface,
    tags -> 'layer'::text as layer,
    way
    FROM public.planet_osm_line where  tags->'highway' in ('steps')


