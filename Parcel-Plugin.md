# Deployment and Confirguration for Parcel Plugin

## Deployment

The plugin resides at `git@github.com:kartoza/parcel_plugin.git`. Clone the repo into the plugin directory in QGIS. The plugin folder is located at `/home/{$USER}/qgis2/python/plugin`

### Usage
The parcel plugin is used for managing parcels, beacons, bearings and distance. Each section contains a list of other configurable options.

## Manage Parcels
Clicking the manage parcel icon loads two layers from the database. The layers that are loaded are:
* Beacons
* Parcels

Manage Parcel Configuration.
![Manage Parcel](https://s1.postimg.org/i03eruphb/parcel.png)

Activate the `beacons and parcels` and choose what actions you need to do.
### Create New Parcel
In order to create a new parcel, you have to join three or more beacons. A parcel defines a polygon. A polygon is any 2-dimensional shape formed by joining lines. A polygon has 3 or more sides.

<a href="http://www.freeimagehosting.net/commercial-photography/"><img src="http://i.imgur.com/qc54hmn.gif" alt="commercial photography locations"></a>

### Editing an existing Parcel
Editing an existing parcel involves changing the sequence of beacons that was used to make the parcel. A user can also create a new beacon and then change the sequence that was used to create the parcel.

<a href="http://www.freeimagehosting.net/commercial-photography/"><img src="http://i.imgur.com/hDTSMAh.gif" alt="commercial photography locations"></a>

### Deleting a Parcel
Deleting a parcel can be done by specifying it's parcel id and then delete or by selecting a parcel and then deleting.

## Managing Beacons

### Creating a new beacon
A beacon defines a surveyed point on the surface and these positions are used to generate parcels. When creating beacons they are mandatory fields which need to be captured.

![Create a Beacon](https://s15.postimg.org/xdyngozbv/beacons.png)

### Editing a beacon

You can edit beacons that you added. All beacons that have been added by using the bearings and distance tool cannot be edited.

![Editing beacons](https://s18.postimg.org/6j8vklz0p/edit_beacon.png)

### Deleting a beacon
![Remove beacon](https://s16.postimg.org/ubrvu3e8l/beacon_remove.png)


## Managing Bearings and distance
* The process involves defining a survey plan

 ![Survey](https://s21.postimg.org/s7ns2vnkn/surveyp.png)

* Define a reference beacon

![Reference beacon](https://s23.postimg.org/j8elqd5aj/image.png)

* Define bearings and distances link

![Define bearings](https://s4.postimg.org/fkm6mcs3h/link.png)













