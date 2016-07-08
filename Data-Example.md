<p>Example Format for "places":</p>
<pre>
var places_array = [
	{
		id: 0,
		name: 'Denver',
		link: 'https://www.google.com/?q=denver',
		image: 'https://static.greatbigcanvas.com/images/square/panoramic-images/denver-co,74984.jpg?max=128',
		locations: [
			['39.7392','-104.9903']
		],
		people: [0]
	},
	{
		id: 1,
		name: 'San Francisco',
		link: 'https://www.google.com/?q=san+francisco',
		image: 'http://s4.evcdn.com/images/block/I0-001/028/740/227-5.jpeg_/d10e-san-francisco-celebrating-fearles-27.jpeg',
		locations: [
			['37.7749','-122.4194']
		],
		people: [1,2]
	}
]
</pre>

<p>Example Format for "people":</p>
<pre>
var people_array = [
	{
		id: 0,
		name: 'Johnny Mercer',
		link: 'https://www.google.com/?q=johnny+mercer',
		image: 'http://ichef.bbci.co.uk/images/ic/256x256/p02h3qv2.jpg',
		locations: [
			['32.0835','-81.0998']
		],
		places: [0]
	},
	{
		id: 1,
		name: 'Muddy Waters',
		link: 'https://www.google.com/?q=muddy+waters',
		image: 'https://d1itmove024qgx.cloudfront.net/70f46943863f42a8e49d0096ca9a58e73aaa2c39.jpg',
		locations: [
			['41.8781','-87.6298'],
			['29.9511','-90.0715']
		],
		places: [0,1]
	},
	{
		id: 2,
		name: 'Nirvana',
		link: 'https://www.google.com/?q=nirvana',
		image: 'https://i.guim.co.uk/img/static/sys-images/Guardian/Pix/pictures/2004/12/02/nirvana.jpg?w=620&q=55&auto=format&usm=12&fit=max&s=aa3225921e2b08470ea798f167b9e81c',
		locations: [
			['47.6062','-122.3321']
		],
		places: [1]
	}
]
</pre>

<p>Create your relational map object</p>
<pre>
var rm = new relationalMap('map');
</pre>

<p>Add data to map objects and create the map</p>
<pre>
rm.addOjectType('places','#ff0000',places_array);
rm.addOjectType('people','#00ff00',people_array);
// rm.addOjectType(relationship_key,color_hex_value,data_array);
</pre>

<p>Finally, create your map</p>
<pre>
rm.createMap();
</pre>