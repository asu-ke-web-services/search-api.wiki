## Sandbox
Make a nice sandbox with prepend!
Save following as `prepend.php`
```
<?php
	include ('src/search-api/search-engine.php');
	foreach (glob("{src/models/*.php,src/services/*.php,src/providers/*.php}", GLOB_BRACE) as $filename)
	{
	    include $filename;
	}

	$searchEngine = new SearchApi\SearchEngine();
	$request = new SearchApi\Models\SearchRequest();
	$response = $searchEngine->handle_request( $request );
```
To use it, run:
`php -d auto_prepend_file=$PWD/prepend.php -a`