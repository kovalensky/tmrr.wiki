Despite the fact that TMRR was conceived as a console application, it is perfectly optimized for the web environment as separate application and capable of giving rich information dumps.

Before including tmrr.php in your code you need to execute **ob_start()** function in the starting area of your code.
This is necessary to get variable based approach.


**$tmrr_process** variable is a simple array of elements, first element is our argument, there are three of them:

**e** — To extract hashes from .torrents. Great if you're running a tracker, DHT indexing service.

**c** — To compare torrents for duplicates files, not recommended to use with big files in production, since finding duplicates inside many files can be time consuming.

**r** — To calculate hashes of raw files.

The rest of all elements are our files' locations.

**$tmrr_error** is our error variable for debugging.

Example:
```
	ob_start(); 

	$tmrr_process = ["e", "file1.torrent", "./somefolder/file2.torrent"];
	
	include("tmrr.php");
	
	if(empty($tmrr_error)){
		echo '<pre>';
		echo $tmrr_result[0];
	}
	else{
		var_dump($tmrr_error);
		die();
	}
```