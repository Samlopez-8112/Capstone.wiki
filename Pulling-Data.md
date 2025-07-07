To be able to pull the data, first you need to pin a location.

To pin a location, I chose to hold a press that would capture longitude and latitude. 

Within a function, the logic needed to collect the data is:
await FirebaseFirestore.instance
      .collection('users')
      .doc(user.uid)
      .collection('pinned_locations')
      .add({
        'lat': lat.toDouble(),
        'lng': lng.toDouble(),
        'timestamp': FieldValue.serverTimestamp(),
      });

To show it, I needed to display the list
final snapshot = await FirebaseFirestore.instance
      .collection('users')
      .doc(user.uid)
      .collection('pinned_locations')
      .orderBy('timestamp', descending: true)
      .limit(5)
      .get();

Then to display the data in the list
children: snapshot.docs.map((doc) {
          final lat = doc['lat'];
          final lng = doc['lng'];
          final time = doc['timestamp']?.toDate().toString() ?? 'Unknown time';
          return ListTile(
            leading: Icon(Icons.location_pin),
            title: Text('Lat: $lat, Lng: $lng'),
            subtitle: Text('Pinned at $time'),