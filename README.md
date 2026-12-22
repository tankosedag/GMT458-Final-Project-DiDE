# DiDE Ankara

## 1. Project Aim

This project adapts the existing DiDE application to Ankara as part of the GMT458 final project. The aim is to collect location-based information about everyday urban and environmental conditions. The main changes concern the study area, report categories, location restrictions, weather information and access to personal contributions.

Original project: [GMT458-Final-Project-DiDE](https://github.com/banbar/GMT458-Final-Project-DiDE)

## 2. Study Area

The map was restricted to the administrative boundaries of Ankara Province. A GeoJSON boundary file defines the study area. The map outside the boundary is masked and zooming out is limited to keep the view focused on Ankara. New reports outside the study area are rejected.

![Ankara boundary](images/ss/ankara-boundary.webp)

## 3. Report Types

Five report categories were selected for the Ankara version. These cover everyday observations related to waste, pedestrian infrastructure and street animals.

| Report type | Purpose |
| --- | --- |
| Trash Bin | Record the locations of public trash bins. |
| Recycling Bin | Record the locations of recycling bins. |
| Waste Pile | Report accumulated waste in public areas. |
| Damaged Sidewalk | Report damaged pavement or sidewalk sections. |
| Cat Shelter | Record the locations of shelters for street cats. |

![Report categories](images/ss/report-categories.webp)

## 4. Updates and New Features

### 4.1. Location-Based Reporting

In the original workflow, users could select a point on the map without being physically near it. The reporting area is now limited to a radius of 25 metres around the location provided by the browser. A circle on the map shows the area in which a user can place a new point.

The same distance limit applies when users contribute to an existing report. The distance is checked on both the client and the server. Access to the device location is required for these operations.

![Reporting radius](images/ss/report-radius-25m.webp)

### 4.2. Weather Information

Current temperature is displayed in the upper-right corner of the application, between the profile and logout buttons. The temperature and weather icon are obtained from the free Open-Meteo API using the user's location and are refreshed automatically.

![Weather in the header](images/ss/header-weather.webp)

A separate weather layer was added to the map to show weather conditions across Ankara. When enabled from the layer menu, it displays weather information at different locations within the province. This allows users to view the spatial distribution of weather conditions rather than checking only their current location.

![Ankara weather layer](images/ss/ankara-weather-layer.webp)

### 4.3. Personal Photo Gallery

Users can access their own uploaded photographs from the profile menu. The photographs appear together in a gallery without having to open each report on the map.

![Personal photo gallery](images/ss/photo-gallery.webp)

Selecting a photograph opens a detail view containing the report type, date and time of the report and its coordinates.

![Photo details](images/ss/photo-details.webp)

### 4.4. CSV Export

A download button was added next to the user's score in the profile. Users can export all reports they have created as a CSV file. The export includes both active and inactive reports and does not require users to be within the 25-metre reporting area.

The exported fields are:

| Field | Description |
| --- | --- |
| event_id | Identification number of the report |
| event_type_name | Report category |
| description | Description entered by the user |
| latitude | Latitude of the reported location |
| longitude | Longitude of the reported location |
| created_at | Date and time of the report |
| active | Current status of the report |
| num_agrees | Number of supporting contributions |

The CSV file can be opened in spreadsheet software or imported into QGIS as a point layer using the latitude and longitude columns.

### 4.5. Interface Changes

The profile menu was simplified to display the user's score, CSV download button, personal map reports and photo gallery. The leaderboard was moved from the profile menu to the main navigation bar.

![Updated user profile](images/ss/user-profile.webp)

The report form, profile, gallery and leaderboard can be closed by clicking outside the open window. These clicks no longer interact with the map or change the selected reporting location.

### 4.6. Language Support

The language selector was updated to provide Turkish (TR) and English (EN) options for the Ankara version.

## 5. Technologies

| Technology | Use in the project |
| --- | --- |
| HTML, CSS and JavaScript | Web interface and user interactions |
| Node.js and Express | Server-side application and API endpoints |
| Leaflet | Interactive web map |
| PostgreSQL and PostGIS | Storage of reports and spatial data |
| GeoJSON | Ankara administrative boundary |
| OpenStreetMap | Basemap |
| Open-Meteo API | Current weather information and weather layer |
| Docker and Docker Compose | Local application deployment |
| Git and GitHub | Version control and project repository |

## 6. Running the Application with Docker

The application runs locally through Docker Compose. The web application and the PostgreSQL/PostGIS database run in separate containers (`dide-web` and `dide-db`).

![Running Docker containers](images/ss/docker-containers.webp)

Docker Desktop must be running before starting the application on Windows. Configure the local environment variables required by the project, then open a terminal in the project root and run:

```bash
docker compose -f docker-compose.local.yml up --build -d
```

Once the containers are running, the application can be opened at [http://localhost:3000](http://localhost:3000).

To stop the containers:

```bash
docker compose -f docker-compose.local.yml down
```

## 7. Related Research

Three studies were considered when identifying possible improvements to the application.

- Tavra et al. (2024) examine the quality of volunteered geographic information in disaster management. Although this project deals with everyday urban conditions rather than disasters, the same concern about the quality of user-submitted spatial data applies. This was relevant to the decision to restrict the reporting distance.
- Matthews et al. (2022) examine public-space maintenance reports collected through FixMyStreet. Their study shows that the distribution of citizen reports depends on factors such as neighbourhood characteristics and participation. A lack of reports in part of Ankara should therefore not be interpreted as proof that no problems exist there.
- Kako et al. (2024) combine smartphone-based litter reporting with automated image analysis. Their method is relevant to the waste-related report categories and provides an example of how photograph classification could be added to the application in the future.

## 8. Limitations and Possible Improvements

| Limitation | Possible improvement |
| --- | --- |
| Uploaded photographs are not automatically checked against the selected report category. | Use image classification to flag photographs that do not match the report. |
| Photo quality is not automatically assessed. | Check resolution, blur and exposure before accepting photographs. |
| Repeated reports at the same location are not automatically detected. | Compare nearby reports of the same type and warn users about potential duplicates. |
| Browser-based positioning can have limited accuracy, particularly on desktop computers. | Test the location restriction with more accurate mobile positioning and account for reported location uncertainty. |
| Users cannot generally add new photographs to reports created by other ordinary users. | Allow nearby users to attach updated photographs to existing reports while keeping the original report and its history. |

## 9. References

1. Tavra, M., Lisec, A., Galešić Divić, M. & Cetl, V. (2024). Unpacking the role of volunteered geographic information in disaster management: focus on data quality. *Geomatics, Natural Hazards and Risk*, 15(1), 2300825. [https://doi.org/10.1080/19475705.2023.2300825](https://www.tandfonline.com/doi/full/10.1080/19475705.2023.2300825)

2. Matthews, P., Parsons, A., Nyanzu, E. & Rae, A. (2022). Dog fouling and potholes: understanding the role of coproducing ‘citizen sensors’ in local governance. *Local Government Studies*. [https://doi.org/10.1080/03003930.2022.2116575](https://www.tandfonline.com/doi/full/10.1080/03003930.2022.2116575)

3. Kako, S., Muroya, R., Matsuoka, D. & Isobe, A. (2024). Quantification of litter in cities using a smartphone application and citizen science in conjunction with deep learning-based image processing. *Waste Management*, 186, 271–279. [https://doi.org/10.1016/j.wasman.2024.06.026](https://www.sciencedirect.com/science/article/pii/S0956053X24003817?via%3Dihub)
