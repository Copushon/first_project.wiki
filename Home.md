Welcome to the first_project wiki!
<!DOCTYPE html>
<html>
<head>
	<title>COVID-19 Statistics in Ukraine</title>
</head>
<body>
	<h1>COVID-19 Statistics in Ukraine</h1>
	
	<?php
		// Set up API endpoint URL and fetch data
		$endpoint_url = "https://api.covid19api.com/country/ukraine";
		$data = file_get_contents($endpoint_url);
		
		// Convert JSON data to PHP array
		$data_array = json_decode($data, true);
		
		// Get the latest statistics from the array
		$latest_stats = end($data_array);
		
		// Display the statistics
		echo "<p><strong>Total Confirmed Cases:</strong> " . $latest_stats['Confirmed'] . "</p>";
		echo "<p><strong>Total Deaths:</strong> " . $latest_stats['Deaths'] . "</p>";
		echo "<p><strong>Total Recovered:</strong> " . $latest_stats['Recovered'] . "</p>";
	?>
	
</body>
</html>
