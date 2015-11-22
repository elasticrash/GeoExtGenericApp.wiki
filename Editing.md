Edit Functions
- Select from the dropdown the layer you want to edit
- Pen Creates a New Geometry
- Raster to Vector, Pulls the Geometry from the WFS Service
- Select Geometry makes updating a pulled Geometry of a newly created one possible
- Save button asks for WFS-T service credentials in order to save the new or updated features to the database. In case you use Geoserver the credentials are geoserver's log in credentials. Alternatively you can enable anonymous wfs-t transactions and remove the login window altogether (I guess I should make is a optional through Config.js)