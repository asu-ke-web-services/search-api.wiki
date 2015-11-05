## Sandbox
Make a nice sandbox with prepend!
Save following as `prepend.php`
```
<?php

	require __DIR__ . '/vendor/autoload.php';

	$searchEngine = new SearchApi\SearchEngine();
	$request = new SearchApi\Models\SearchRequest();
	$response = $searchEngine->handle_request( $request );

	// Other stuff you want here.
```
To use it, run *in root of project*:

`php -d auto_prepend_file=$PWD/prepend.php -a`